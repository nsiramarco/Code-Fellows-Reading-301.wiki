# Network Address Translation

1. What is the main purpose for implementing NAT on a network?
     - Network Address Translation (NAT) allows for private IPv4 (RFC 1918 addresses) to be translated into a public address that can be routed through the Internet.
          - 10.0.0.0 - 10.255.255.255
          - 172.16.0.0 - 172.31.255.255
          - 192.168.0.0 - 192.168.255.255

2. At what layer of the OSI model does NAT happen?
     - This occurs in the layer 3 (Network Layer)

3. What happens to packets when NAT runs out of addresses in the pool of available IPs?
     -  When NAT runs out of available IP addresses, packets are dropped and an ICMP host unreachable message is sent. 

4. What disadvantage does using NAT pose for routers?
     - Switching paths delay
     - Certain applications will become non-functional while NAT is enabled
     - NAT complicates the implementation of tunneling protocols like IPsec
     - Despite being a network layer device, routers need to manipulate port numbers (transport layer) due to the requirements of NAT

#### References

[Network Address Translation (NAT)](https://www.geeksforgeeks.org/network-address-translation-nat/)

[Network Address Translation (NAT)](https://www.professormesser.com/network-plus/n10-007/network-address-translation-3/)

[Common Network Types](https://www.professormesser.com/network-plus/n10-007/common-network-types/)

[IPv4 and IPv6 Addressing](https://www.professormesser.com/network-plus/n10-007/ipv4-and-ipv6-addressing/)