# Class02


## Port Scanning

The class covered the topic of port scanning, which is a technique used to gather information about services and hosts operating in a network. 
Port scanning involves sending a probe to a host and then analysing the type of response to determine if a certain service is running on that port. 
The three possible types of responses are Open (accept), Closed (not listening), and Filtered, Dropped, or Blocked.

## Port Scanning Techniques

There are several port scanning techniques, including Ping, TCP Half Open or SYN Scan, TCP Connect, UDP, and Stealth Scanning. Ping involves sending an ICMP request and looking for any ICMP replies. TCP Half Open or SYN Scan is a fast and sneaky scan that leaves the target hanging. TCP Connect is similar to TCP Half Open but completes the TCP connection. 
UDP scans are slower than TCP scans, but there are plenty of exploitable UDP services that attackers can use. 
Stealth Scanning involves using an X-MAS scan that sends a packet with the FIN, URG, and PUSH flags and expects an RST or no response, just like the FIN scan.

## Common Ports

![image](https://user-images.githubusercontent.com/122793759/224135121-4cfeefe7-81ff-427c-804f-cb1f6e7d7999.png)


Port 80 (HTTP): This port is used for HTTP traffic, which is the protocol used for serving web pages over the internet.

Port 443 (HTTPS): This port is used for HTTPS traffic, which is the secure version of HTTP that uses SSL/TLS encryption.

Port 22 (SSH): This port is used for Secure Shell (SSH) traffic, which is used for secure remote access to networked devices.

Port 23 (Telnet): This port is used for Telnet traffic, which is used for remote command-line access to networked devices.

Port 25 (SMTP): This port is used for Simple Mail Transfer Protocol (SMTP) traffic, which is used for sending email messages over the internet.

Port 53 (DNS): This port is used for Domain Name System (DNS) traffic, which is used to translate domain names into IP addresses.

Port 21 (FTP): This port is used for File Transfer Protocol (FTP) traffic, which is used to transfer files over the internet.

Port 110 (POP3): This port is used for Post Office Protocol version 3 (POP3) traffic, which is used for retrieving email messages from a server.

Port 143 (IMAP): This port is used for Internet Message Access Protocol (IMAP) traffic, which is used for accessing and managing email messages on a server.

Port 3389 (RDP): This port is used for Remote Desktop Protocol (RDP) traffic, which is used for remote access to Windows-based computers.

## Links Provided:

[What is a Port Scanner and How Does it Work?](https://www.varonis.com/blog/port-scanning-techniques/)

[Common Ports](https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/)
