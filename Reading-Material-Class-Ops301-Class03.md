# Network Segmentation

### CIDR Block Notation

CIDR = Classless Inter-Domain Routing

1. What is CIDR notation? a CIDR block?
     - A CIDR notation represents a IP address and its routing prefix it is used to manage IP addresses more efficiently
     - A CIDR block represents a network or subnet that is defined by the CIDR notation and is the range of IP addresses that share the same prefix length (subnet mask). 

2. How many octets are found in an IPv4 address?
     -  four octets

3. Setting binary aside and using the decimal system, what is the range of numbers found in an octet?
     - In a decimal system the numbers found in an octet range from 0 to 255 (technically 256 but 0 is counted as a number)

4. What does the final digit after the “/” represent in an IPv4 address?
     - It represents the prefix length also known as the subnet mask and shows how many bits of the IP address are used to identify the network portion, while the remaining bits represent the host portion.

5. How many IP addresses are in the CIDR block 10.0.0.0/24?
     - 256 IP addresses (2^(32-24) = 2^8 = 256), but the first and last addresses are reserved for the network address and the broadcast address making it 254 IP addresses.

### Network Segmentation

1. In your own words, describe network segmentation.
     - It is smaller divided and isolated subnetworks/subnets, they operate independently 

2. Network segmentation isn’t important as long as the network is using a well configured firewall. Do you agree? Why or why not?
     - I do believe that both do play a role in security. It can be very important because for an organization it can isolate sensitive data, systems, and even services from the entire network. This can minimize unauthorized access and potential breaches.

3. What is a screened subnet?
     - Also known as demilitarized zone (DMZ) is a network segment between a internal network and an external network it is an additional layer of security by isolating publicly accessible services from the internal network.

4. Cameras, ID card scanners, locked doors and biometrics are just a few examples of what type of security?
     - These are physical Security


#### References

[CIDR Block Notation Explained in 2 Minutes](https://medium.com/@acropoiesis/cidr-block-notation-explained-in-2-minutes-1010ec0dbc15)

[What Is Network Segmentation and Why It Matters?](https://www.comptia.org/blog/security-awareness-training-network-segmentation)

[Classful Subnetting](https://www.professormesser.com/network-plus/n10-008/n10-008-video/classful-subnetting-n10-008/)

[VLANs and Trunking](https://www.professormesser.com/network-plus/n10-008/n10-008-video/vlans-and-trunking-n10-008/)