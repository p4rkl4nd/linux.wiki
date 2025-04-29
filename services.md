# Services

At the most basic level, a service is a function that a computer performs to accomplish a specific task for user(s). We can divide services into two broad types, services that run on a computer for the users on that computer, which we'll call **local services**, and services that run for other users to connect to over the network, which we'll call **network services**.

## Components of a Service

A service is an abstract concept, usually composed of one or more concrete components. The most common way a service is implemented is with a **daemon** (pronounced "demon"): A daemon is a process, similar to an application, but instead of presenting a interface to the user, it runs something in the background that implements a desired service. Common examples of daemons are web servers, networking stacks, and remote login servers. While not all modern services follow this convention, it is traditional for a daemon's name to be the name of the service it implements, with the letter `d` at the end: for example, the NTP daemon is `ntpd` and the SSH daemon is `sshd`. While most services have some kinda of daemon that facilitates it, more intermittent services may be so-called "oneshots" launched by the system in response to an event occurring, or run automatically at a given time interval (more on this in the section on cron).

## Local Services

As mentioned above, a local service is a service that runs for the benefit of users (and other services) on the same computer. These can either run for the entire system (where their associated daemons typically run as `root` or a dedicated system user) or else for a single user (where they typically run as that user). Some examples of system services are `wpa_supplicant`, `cupsd`, `ntpd`, and `polkitd`. While some examples of user services are `pipewire`, `dbus-daemon`, and `gnome-keyring`.

### Cron

Cron is a very special local service. As mentioned above while many services are based on their own dedicated daemons, some are not. Cron provides a way for oneshot services to be run at specified time intervals. The syntax for cron is kinda esoteric, and many modern systems do without cron altogether since systemd timers provide similar functionality in a different way, but cron is the tried and true method of doing periodic runs of a program on UNIX systems.


### Networking and Local Services

Just because a service is "local" that isn't to say it can't interact with network. Local services generally might interact with networking for two reasons:

1. configuring the local networking stack: this is where services like `wpa_supplicant`, `firewalld`, and `NetworkManager` fit, they're local services, focused on the behavior of the local system, rather than remote connections, what makes them relevant is that the part of the system they manage is networking.
2. making networking requests: this is where services like `ntpd` fit, they make outbound network connections in order to configure some part of the local system (in this case, the time); these are still local services because they provide functionality to the local system, even if they use network resources to do it.

## Network Services

In contrast with local services, which provide a service for the local computer they're running on, network services provide a service for other users and services to connect to. They almost always run as a daemon, since they usually wait for some kind of inbound network connection (although modern systems based on `systemd` may instead just reserve the socket and only start the service process once an inbound connection occurs). Generally network services implement some specific protocol, for example `ftpd` is a daemon that implements an FTP server.

### HTTP

The Hypertext Transfer Protocol (HTTP) is the core protocol that the web is primarily based on. We saw how we could use something like netcat to serve a file over TCP, but this approach has a few flaws for a robust protocol:

- doesn't allow for interactive bidirectional communication, the server can send the client a file, but there's no way for the client to ask the server to take an action.
- each combination of host and port could only serve file at a time

HTTP solves this by layering a protocol on top of TCP; when a TCP connection to an HTTP server (also knows as a web server), nothing happens, instead the client must send an HTTP with a "path" referring to the resource we'd like from the server. We can test this for ourselves, sending a fully correct HTTP request is annoying to do by hand, but by picking a site that's tolerant of incomplete requests we can demonstrate the basic principle:

With netcat installed run:

```
nc google.com 80
```

Then, type in `GET / HTTP/1.1` and press enter **twice**. In response google will send `HTTP/1.1 200 OK`, followed by a set of HTTP headers, and then a long blob of compacted HTML, CSS, and JavaScript.

#### Headers

HTTP headers are a set of key-value pairs sent by a client (such as `curl` or a web browser) when making a HTTP request to give the server metadata about what kind of device they are, or else by a HTTP server sending a HTTP response to give metadata about the response. One of the main reasons for HTTP headers' existence is to validate that a device can support a given format, but it can also be used for other things like to determine if the desktop or mobile version of a webpage should be returned. 

If you'd like to see what your browser is sending you can open up a terminal window and run the following command (assuming netcat is installed):

```
nc -l localhost 8080
```

Now, if you try to connect to [`localhost:8080`](http://localhost:8080) from your web browser, you'll see several key-value pairs printed out (although the HTTP connection will never actually successfully complete, so kill it with ctrl-C and close the tab on your browser).

Some of the most noteworthy headers are `Host`, `User-Agent`, and `Accept`:
- `Host` tells the server what the client *thinks* it's connecting to, this allows us to create things like forward proxies by having multiple domains point to the same IP address on the same machine, and then re-routing them based on that `Host` value
- `User-Agent` tells the server some information about the client making the request, at time of writing my `User-Agent` string was: `Mozilla/5.0 (X11; Linux x86_64; rv:137.0) Gecko/20100101 Firefox/137.0` which shows that I'm using Firefox on Linux, and that my Firefox version is 137.0.
- `Accept` tells the server what file formats I, as a client, can understand, for example, Firefox set this to `text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8` indicating that it's really best suited to HTML or XML, but will try its best with other things, in contrast, `curl` set it to `*/*`indicating that it doesn't care about format and will accept whatever.

Many servers require you to set a minimum amount of header fields such as `Host`, `User-Agent`, and `Accept`. This serves two purposes, the first, more legitimate reason, is so that the server has enough information to process your request, however this is also often is to intentionally block certain web clients from working on certain sites. 

#### Configuration and `.htaccess`

As discussed above, a HTTP server serves one of more files: these files can be generated dynamically from program code, as is often the case for files that are intended for message passing like JSON or protobuf, but more often they're taken directly, or at least templated from files that exist on the server's filesystem. However, if we're going to allow some unknown user to read files from our filesystem via a HTTP server, we're gonna need a way to constrain what files they can access, so they can't see sensitive information like backend API keys. 

This is where web server configuration comes in, most servers like `httpd`, Apache HTTP server, and Caddy have configuration files that let you define what files the clients is allowed to request, as well as how specific routes should be dispatched, so that you can compose services out of modular codebases. In addition, older HTTP servers like `httpd` and Apache support `.htaccess` files. These files allow you to specify configuration for a individual directory in that directory. This has some benefits: butting configuration options near the data it's configuring makes it easier to understand, but also came with drawbacks: putting security configuration in the same place as data served to the client opens you up to more security vulnerabilities. As a result, modern web servers like Nginx and Caddy don't support the `.htaccess` format and generally discourage the paradigm.

#### HTTPS

HTTPS, or "Hypertext Transfer Protocol, Secure" is an extension to HTTP that retains the same base structure and protocol, but routes the data through an additional abstraction between TCP and HTTP called TLS (Transport Layer Security). This uses certificates to validate the identity of the server you're connecting to and encrypts traffic between the devices to mitigate man-in-the-middle attacks. Otherwise, the functionality remains virtually unchanged, although HTTPS URLs start with `https://` instead of `http://` and most modern web browsers will show a lock icon to indicate the use of encryption when connecting to a site with HTTPS.

While HTTPS encryption does effectively serve the function of encrypting traffic to mitigate man-in-the-middle attacks, the use of certificates to proove identity hasn't shown to be effective. While it works from a cryptographic perspective, in order for a certificate to mean anything, it has to be signed by a central trusted athority that ensures that they only sign legitimate certificates, which has prooven difficult and expensive. As a result, most browsers accept a large set of so-called certificate authorities. As a result users should not assume that any site using HTTPS is legitimate, only that their traffic on that site isn't visible to 3rd parties, and should confirm that they trust the domain and DNS service that they used to reach the site before divulging sensitive information.

### Other services and protocols

While HTTP(S) is one of the most common protocols on the internet, many other specialized protocols are also used, here's is an incomplete list of high-level networking protocols with brief descriptions that you can read about:

- **FTP** (File Transfer Protocol) is a session based protocol on top of TCP somewhat similar to HTTP, but designed for downloading bulk files rather than interactively displaying them.
- **RTSP** (Real-Time Streaming Protocol) is a sessionless protocol on top of UDP for streaming audio/video data.
- **RDP** (Remote Desktop Protocol) is a session based protocol on top of TCP for remote graphical login to computers.
