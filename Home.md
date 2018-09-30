Welcome to the Unix-and-Shell-Programming-16CS33 wiki!

COMMAND: nc.openbsd

ABSTRACT:
nc — arbitrary TCP and UDP connections and listens
SYNOPSIS
nc	[-46cDdFhklNnrStUuvz] [-C certfile] [-e name] [-H hash] [-I length] [-i interval] [-K keyfile] [-M ttl] [-m minttl] [-O length] [-o staplefile] [-P proxy_username] [-p source_port] [-R CAfile] [-s source] [-T keyword] [-V rtable] [-W recvlimit] [-w timeout] [-X proxy_protocol] [-x proxy_address[:port]] [-Z peercertfile] [destination] [port]
DESCRIPTION
The nc (or netcat) utility is used for just about anything under the sun involving TCP, UDP, or UNIX-domain sockets. It can open TCP connections, send UDP packets, listen on arbitrary TCP and UDP ports, do port scanning, and deal with both IPv4 and IPv6. Unlike telnet(1), nc scripts nicely, and separates error messages onto standard error instead of sending them to standard output, as telnet(1) does with some.
Common uses include:
simple TCP proxies
shell-script based HTTP clients and servers
network daemon testing
a SOCKS or HTTP ProxyCommand for ssh(1)
and much, much more
The options are as follows:
 
OPTIONS:

-4
Use IPv4 addresses only.
 
 
-6
Use IPv6 addresses only.
 
 
-C certfile
Load the public key part of the TLS peer certificate from certfile, in PEM format. Requires -c.
 
 
-c
Use TLS to connect or listen. Cannot be used together with any of the options -FuU.
 
 
-D
Enable debugging on the socket.
 
 
-d
Do not attempt to read from stdin.
 
 
-e name
Only accept the TLS peer certificate if it contains the name. Requires -c. If not specified, destination is used.
 
 
-F
Pass the first connected socket using sendmsg(2) to stdout and exit. This is useful in conjunction with -X to have nc perform connection setup with a proxy but then leave the rest of the connection to another program (e.g. ssh(1) using the ssh_config(5) ProxyUseFdpass option). Cannot be used with -c or -U.
 
 
-H hash
Only accept the TLS peer certificate if its hash returned from tls_peer_cert_hash(3) matches hash. Requires -c and cannot be used with -T noverify.
 
 
-h
Print out the nc help text and exit.
 
 
-I length
Specify the size of the TCP receive buffer.
 
 
-i interval
Sleep for interval seconds between lines of text sent and received. Also causes a delay time between connections to multiple ports.
 
 
-K keyfile
Load the TLS private key from keyfile, in PEM format. Requires -c.
 
 
-k
When a connection is completed, listen for another one. Requires -l. When used together with the -u option, the server socket is not connected and it can receive UDP datagrams from multiple hosts.
 
 
-l
Listen for an incoming connection rather than initiating a connection to a remote host. Cannot be used together with any of the options -psxz. Additionally, any timeouts specified with the -w option are ignored.
 
 
-M ttl
Set the TTL / hop limit of outgoing packets.
 
 
-m minttl
Ask the kernel to drop incoming packets whose TTL / hop limit is under minttl.
 
 
-N
shutdown(2) the network socket after EOF on the input. Some servers require this to finish their work.
 
 
-n
Do not do any DNS or service lookups on any specified addresses, hostnames or ports.
 
 
-O length
Specify the size of the TCP send buffer.
 
 
-o staplefile
During the TLS handshake, load data to be stapled from staplefile, which is expected to contain an OCSP response from an OCSP server in DER format. Requires -c and -C.
 
 
-P proxy_username
Specifies a username to present to a proxy server that requires authentication. If no username is specified then authentication will not be attempted. Proxy authentication is only supported for HTTP CONNECT proxies at present.
 
 
-p source_port
Specify the source port nc should use, subject to privilege restrictions and availability. Cannot be used together with -l.
 
 
-R CAfile
Load the root CA bundle for TLS certificate verification from CAfile, in PEM format, instead of /etc/ssl/cert.pem. Requires -c.
 
 
-r
Choose source and/or destination ports randomly instead of sequentially within a range or in the order that the system assigns them.
 
 
-S
Enable the RFC 2385 TCP MD5 signature option.
 
 
-s source
Send packets from the interface with the source IP address. For UNIX-domain datagram sockets, specifies the local temporary socket file to create and use so that datagrams can be received. Cannot be used together with -l or -x.
 
 
-T keyword
Change the IPv4 TOS value or the TLS options.
For TLS options, keyword may be one of: noverify, which disables certificate verification; noname, which disables certificate name checking; clientcert, which requires a client certificate on incoming connections; or muststaple, which requires the peer to provide a valid stapled OCSP response with the handshake. The following TLS options specify a value in the form of a key=value pair: ciphers, which allows the supported TLS ciphers to be specified (see tls_config_set_ciphers(3) for further details); protocols, which allows the supported TLS protocols to be specified (see tls_config_parse_protocols(3) for further details). Specifying TLS options requires -c.
For the IPv4 TOS value, keyword may be one of critical, inetcontrol, lowdelay, netcontrol, throughput, reliability, or one of the DiffServ Code Points: ef, af11 ... af43, cs0 ... cs7; or a number in either hex or decimal.
 
 
-t
Send RFC 854 DON'T and WON'T responses to RFC 854 DO and WILL requests. This makes it possible to use nc to script telnet sessions.
 
 
-U
Use UNIX-domain sockets. Cannot be used together with any of the options -cFx.
 
 
-u
Use UDP instead of TCP. Cannot be used together with -c or -x. For UNIX-domain sockets, use a datagram socket instead of a stream socket. If a UNIX-domain socket is used, a temporary receiving socket is created in /tmp unless the -s flag is given.
 
 
-V rtable
Set the routing table to be used.
 
 
-v
Produce more verbose output.
 
 
-W recvlimit
Terminate after receiving recvlimit packets from the network.
 
 
-w timeout
Connections which cannot be established or are idle timeout after timeout seconds. The -w flag has no effect on the -l option, i.e. nc will listen forever for a connection, with or without the -w flag. The default is no timeout.
 
 
-X proxy_protocol
Use proxy_protocol when talking to the proxy server. Supported protocols are 4 (SOCKS v.4), 5 (SOCKS v.5) and connect (HTTPS proxy). If the protocol is not specified, SOCKS version 5 is used.
 
 
-x proxy_address[:port]
Connect to destination using a proxy at proxy_address and port. If port is not specified, the well-known port for the proxy protocol is used (1080 for SOCKS, 3128 for HTTPS). An IPv6 address can be specified unambiguously by enclosing proxy_address in square brackets. A proxy cannot be used with any of the options -lsuU.
 
 
-Z peercertfile
Save the peer certificates to peercertfile, in PEM format. Requires -c.
 
 
-z
Only scan for listening daemons, without sending any data to them. Cannot be used together with -l.
destination can be a numerical IP address or a symbolic hostname (unless the -n option is given). In general, a destination must be specified, unless the -l option is given (in which case the local host is used). For UNIX-domain sockets, a destination is required and is the socket path to connect to (or listen on if the -l option is given).
port can be a specified as a numeric port number, or as a service name. Ports may be specified in a range of the form nn-mm. In general, a destination port must be specified, unless the -U option is given.
CLIENT/SERVER MODEL
It is quite simple to build a very basic client/server model using nc. On one console, start nc listening on a specific port for a connection. For example:
$ nc -l 1234
nc is now listening on port 1234 for a connection. On a second console (or a second machine), connect to the machine and port being listened on:
$ nc 127.0.0.1 1234
There should now be a connection between the ports. Anything typed at the second console will be concatenated to the first, and vice-versa. After the connection has been set up, nc does not really care which side is being used as a ‘server’ and which side is being used as a ‘client’. The connection may be terminated using an EOF (‘^D’)