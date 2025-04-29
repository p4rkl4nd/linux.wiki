# Sockets

## What are sockets?

Sockets are a useful interface that allow for interprocess communication. They can be used to communicate between processes running locally on the same machine or across the network through the use of network sockets.

The first type of socket is Unix domain sockets, which are sockets that use local files as the communication medium. This is similar to FIFOs (or named pipes) which provide an IPC interface through the filesystem, but have a distinct advantage of being bidirectional, allowing for data to be sent to and from both process, and allowing for multiple processes to use the socket simultaneously. Both, however, suffer from being restricted to communication on the same host machine.

The second type of socket is, as previously mentioned, networked sockets, which use primarily TCP or UDP as the transport protocol for communication between processes. These have the advantage of allowing for communication with processes outside of the host machine, usually over IPv4 or IPv6.

There are additional socket types which are less common (see `socket(2)`).

## Creating and using sockets

For this example, we will be using a couple utilities, namely `netcat`, `lsof` and `ss`.

To create a simple Unix domain socket, we can run:

```bash
$ nc -U /tmp/example.sock -l
```

Where the `-U` option means we are using a Unix domain socket and `-l` means we are listening for incoming connections.

We can look at the socket with `lsof`, which is used to list open files. This conveniently includes Unix domain sockets, and we can get the following information:

```bash
$ lsof /tmp/example.sock
COMMAND   PID  USER FD   TYPE             DEVICE SIZE/OFF   NODE NAME
nc      14526  user 3u  unix 0x0000000000000000      0t0 728914 /tmp/example.sock type=STREAM (LISTEN)
```
This shows us that the type of the socket is `SOCK_STREAM` which means it will use the TCP protocol. If we created the socket with the option `-u` to indicate UDP, we would see `lsof` indicate that the socket's type is `SOCK_DGRAM`. For more information, see `socket(2)`.

```bash
$ nc -U /tmp/example_udp.sock -u -l &
$ lsof /tmp/example_udp.sock -u
COMMAND   PID  USER FD   TYPE             DEVICE SIZE/OFF   NODE NAME
nc      16273 user  3u  unix 0x0000000000000000      0t0 368634 /tmp/example_udp.sock type=DGRAM (UNCONNECTED)
```

In a second shell instance, we can connect to our first socket with:

```bash
$ nc -U /tmp/example.sock
```

This will connect to the socket, and typing text delimited by a newline will send the text across the socket to the listening netcat instance.

To create a simple networked socket, we can simply remove the Unix domain socket option and file and add the port we wish to have the socket listen on:

```bash
$ nc -l 5000
```

We can use `ss` to inspect what sockets are available on the system, using the `-t` option to restrict to only TCP sockets, `-l` to restrict to only listening sockets, and `-n` to show the port numbers. It's likely that there are more services running on your device, they are omitted here to focus on the created socket. 

```bash
$ ss -tln
State         Recv-Q        Send-Q                 Local Address:Port                  Peer Address:Port
LISTEN        0             10                           0.0.0.0:5000                       0.0.0.0:*
LISTEN        0             10                              [::]:5000                          [::]:*
```

We see that we have listening sockets on port 5000 which are listening on both the IPv4 and IPv6 interfaces.

We can connect to this socket by specifyin the host and port:

```bash
$ nc localhost 5000
```

This will connect to the socket, and it will demonstrate behavior like the Unix domain socket connection, just that the communication is now using the network as the transportation medium instead of a file.

## Sockets in common software

We'll look at how sockets are used in a common Linux utility, freedesktop.org's D-Bus.

D-Bus is a utility that primarily consists of a daemon, which handles routing inter process communication, and two buses, a system bus and a session bus. Both buses consist of sockets that provide an abstract interface to communicate with different services, system services run by the OS or system daemons and user services or applications respectively.

For example, if you are using a chat application and someone sends you a link to a website, you might want to open that link in your browser. Instead of manually copying the link into your browser, interprocess communication allows for your chat application to request for the link to be opened in your browser upon being clicked. The D-Bus daemon will listen on the session bus and recognize that your chat application is attempting to communicate with a web browser and will route the communication appropriately, and the web browser will open a new tab with the link provided by the chat application. Since the session bus is provided for all applications, the same bus can be used by other software like an email client, which could also use the same method to open a link in your browser from an email.

D-Bus is a complicated piece of software that has it's uses, but conceptually for sockets we're only going to look at a simple example of transferring strings of text from two different processes to a listening process through the use of a socket, very loosely matching the IPC structure D-Bus provides.

For our example, let's use a socket to write whatever is sent to it to a file. We'll use netcat to create a Unix domain socket with the `-k` option to keep the socket alive and accept multiple connections:

```bash
$ nc -U /tmp/writer.sock -k -l > log
```

We redirect all of the output from netcat into a file `log`, which we will analyze the contents of later.

Now in two separate shell instances perform the following:

```bash
$ nc -U /tmp/writer.sock
write1
```

```bash
$ nc -U /tmp/writer.sock
write2
```

Now if we look at the contents of `log` (in the same directory we were in when we created the socket), we see:

```bash
$ cat log
write1
write2
```

Any other process on the host machine (with write access to the socket file) is capable of sending data to the socket to be written into `log`. If we were using the lower level API instead of the `netcat` utility to handle the socket, we could theoretically reproduce a simple version of the described D-Bus functionality, where we listen for processes requesting a certain website to be opened and communicating with a web browser to open the sent link.
