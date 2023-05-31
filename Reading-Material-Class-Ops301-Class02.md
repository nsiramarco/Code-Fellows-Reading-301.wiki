# Network scanning with NMAP

What is a port? Describe it with an analogy that would help a family member understand.
 - A port is channels where data is sent and received over a network, allowing communication between devices and the identification of specific services or applications.

What does a port scanner send to a port to check the current status?
- It sends a TCP or UDP network packet to see their current status


When a port scanner sends a request to connect, what are the three possible responses? Describe them.
 1. Open, Accepted: Computer responds and asks if it can do anything for you
 2. Closed, Not Listening: Port is in use and unavailable.
 3. Filtered, Dropped, Blocked: Unresponsive

What is the difference between TCP and UDP?
 - TCP is a connection-oriented protocol and UDP is a connectionless protocol that does not establish a dedicated connection which means it  does not guarantee of delivery or order.

List and describe the ports used for the following:
- Telnet: Port 23
- SSH: Port 22
- DNS: Port 53
- SMTP: Port 25
- HTTP: Port 80 
- HTTPS: Port 443
- RDP: Port 3389
- Ping: Port ICMP protocol (no specific port)
- NTP: Port 123
- DHCP: Port 67 and 68
- FTP: Port 20 and 21

### References 

[What is a Port Scanner and How Does it Work?](https://www.varonis.com/blog/port-scanning-techniques/)

[Common Ports](https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/)