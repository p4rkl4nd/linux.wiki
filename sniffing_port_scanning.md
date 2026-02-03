# Port Scanning and Network Sniffing

## Port Scanning

For many reasons its useful to have a tool that allows you to analyze what ports are open on a certain host, to see what services may be potentially running or to check its security. A common tool for this use case is `nmap` (Network Mapper) which is a versatile program that scans a network or host(s) for analysis. For our use case, we will use it to perform port scanning on a specific host, although `nmap` is capable of much more (see `nmap(1)` for more).

By default, `nmap` will scan common ports on the desired host and display open ports and what service may be running on the ports. For example, a simple call of `nmap` looks like:

```bash
$ nmap google.com
```

Here we use `google.com` as the host that `nmap` will scan (note that `nmap` supports targets that are hostnames, IPs, or even entire networks). Since we do not specify which ports to scan, `nmap` will choose to scan the 1000 most common ports for each protocol (UDP and TCP).

The output of this `nmap` call will look like this:

```bash
Starting Nmap 7.95 ( https://nmap.org ) at 2025-04-22 02:43 CDT
Nmap scan report for google.com (142.250.190.78)
Host is up (0.018s latency).
Other addresses for google.com (not scanned): 2607:f8b0:4009:80b::200e
rDNS record for 142.250.190.78: ord37s34-in-f14.1e100.net
Not shown: 997 filtered tcp ports (no-response)
PORT    STATE SERVICE
53/tcp  open  domain
80/tcp  open  http
443/tcp open  https

Nmap done: 1 IP address (1 host up) scanned in 4.80 seconds
```

This output indicates that the DNS resolved host `142.250.190.78` has open ports `53` for DNS, `80` for HTTP, and `443` for HTTPS, which we would expecct for a website.

If I scan my own device:

```bash
$ ip addr show # My local network IP is 192.168.11.86
$ nmap 192.168.11.86
Starting Nmap 7.95 ( https://nmap.org ) at 2025-04-22 02:50 CDT
Nmap scan report for 192.168.11.86
Host is up (0.000034s latency).
Not shown: 999 closed tcp ports (conn-refused)
PORT   STATE SERVICE
22/tcp open  ssh

Nmap done: 1 IP address (1 host up) scanned in 0.03 seconds
```

We can see my device only has port `22` open for SSH.

Port scanning is useful for both security audits to harden a system, but also to discover potential attack vectors on a remote system. Malicious actors may attempt to find open ports they can use to try and access a system, so its always important to be mindful of what services you have exposed to the internet.

A useful note for `nmap` use is that it is common to run into hosts that do not respond to ICMP packets, meaning `nmap`'s initial pinging may result in a false negative. In this case, you can use the `-Pn` option to disable the initial pinging of the host, which may reveal open ports on the scanned target that would otherwise be missed.

## Network Sniffing

Network sniffing is the act of monitoring network traffic to analyze information passing over the network. This can be used to learn about the behaviors of certain hosts, to capture credentials in insecure packets, and more. This is why when accessing a website that only supports HTTP and not HTTPS, your browser will warn you that your connection is insecure. If you attempt to login to the website, your login credentials will be available to anyone who can listen in on your connection with the website, which includes other devices on your local network and your ISP.

A couple of tools used for network sniffing (and network packet analysis, these often go hand in hand) are `tcpdump` and Wireshark.

`tcpdump` is a command line utility for packet analysis for packets sent and recieved over the device's network. Wireshark behaves similarly, but has both a GUI and CLI interface (although it is most commonly used via GUI).

Both `tcpdump` and Wireshark use the `pcap` API to capture network packets, which means when we want to filter packets (networks are often quite noisy) we can use the same syntax that `pcap` expects. (See `pcap-filter(7)` for a full reference).

If we call `tcpdump`, it will start dumping network traffic to stdout until interrupted. 

```bash
$ sudo tcpdump # tcpdump requires elevated permissions
```

If you run this locally, your terminal will likely be inundated with tons of network packets. To make the output more useful, we may wan to filter this traffic. With `pcap-filter`, let's try and filter for just HTTP traffic.

To create a *filter expression*, we construct it out of one or more primitives, which consist of a qualifier and id. Filter expression primitives can specify protocol (e.g. tcp, udp, arp), transfer direction (e.g. from or to a host), and type (host, network, or port(s)). As mentioned, the full reference can be found at `pcap-filter(7)`.

For our example, we want to specify the protocol as `tcp` and the port as `80`. Putting this together, we get:

```bash
$ sudo tcpdump tcp port 80
```

When ran locally, you shouldn't see any packets unless you have an active HTTP connection. I recommend running this `tcpdump` example and connecting to [NeverSSL](http://neverssl.com) in a web browser.

To see the HTTP request content directly, you can use the `-v` option.

Using just `tcpdump` for packet analysis is a bit unweildy, and so it is primarily used for scripted packet capture and Wireshark is used for analysis instead. In order to write to a file we can do the following:

```bash
$ sudo tcpdump -w capture.pcap
```

Then, in Wireshark we can open the pcap file and begin analyzing the packets with a more intuitive interface. As a side note, you can also capture packets locally using Wireshark, but doing so also requres running the application with root access. When capturing network traffic, you can also actively filter packets using the same *filter expression* syntax that `tcpdump` uses.

Once opened, you'll be greeted by the home page. When run with root privileges, your network interfaces will show up under the capture options, but since we just used tcpdump to create a pcap file, we'll just use Wireshark to analyze traffic.

![Wireshark Homepage][1]

To open the file, select `File` > `Open` > `capture.pcap`. This will open the capture and provide a display that shows the list of packets, the details of the selected packet, and the bytes of the selected packet.

![Wireshark Packet Analysis][2]

If we want to look for specific traffic, we can filter the packets in the capture using the filter bar at the top of the program, which notably uses a DIFFERENT syntax than packet filtering. You can read up on the display filter syntax in [Wirshark's Documentation](https://www.wireshark.org/docs/wsug_html_chunked/ChWorkBuildDisplayFilterSection.html), but we will use just a simple example to filter for HTTP packets.

In our case, we want to check for packets that use the HTTP, which gives us the display filter `http`. In my test capture, I visited the example HTTP site, which shows up as an outgoing GET request and an incoming response with the site's content.

![Packets Filtered][3]

We can look at the response packet and expand the packet details to view the site HTML.

![Site HTML][4]

This is a brief example of how to analyze network packets using `tcpdump` and `wireshark`, but both tools are quite versatile and are capable of significantly more advanced capture and analysis.

[1]: ./wireshark/ws_homepage.png
[2]: ./wireshark/ws_analysis.png
[3]: ./wireshark/ws_filtered.png
[4]: ./wireshark/ws_htmlcontent.png
