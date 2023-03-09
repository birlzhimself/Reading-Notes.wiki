# Class02


## Port Scanning

The class covered the topic of port scanning, which is a technique used to gather information about services and hosts operating in a network. 
Port scanning involves sending a probe to a host and then analysing the type of response to determine if a certain service is running on that port. 
The three possible types of responses are Open (accept), Closed (not listening), and Filtered, Dropped, or Blocked.

## Port Scanning Techniques

There are several port scanning techniques, including Ping, TCP Half Open or SYN Scan, TCP Connect, UDP, and Stealth Scanning. Ping involves sending an ICMP request and looking for any ICMP replies. TCP Half Open or SYN Scan is a fast and sneaky scan that leaves the target hanging. TCP Connect is similar to TCP Half Open but completes the TCP connection. 
UDP scans are slower than TCP scans, but there are plenty of exploitable UDP services that attackers can use. 
Stealth Scanning involves using an X-MAS scan that sends a packet with the FIN, URG, and PUSH flags and expects an RST or no response, just like the FIN scan.

## Links Provided:

[What is a Port Scanner and How Does it Work?](https://www.varonis.com/blog/port-scanning-techniques/)

[Common Ports](https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/)
