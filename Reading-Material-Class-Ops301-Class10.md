# VPC

### Virtual Private Cloud(VPC)

1. How can one host within a VPC any services that need to be public?
     -  There can be created a subnet that can be used to be used publicly. This subnet can be connected to the internet and allow for services hosted within it to be accessed directly from the internet.

2. What are examples of services that would live in the publicly-accessible part of the VPC? The privately-accessible part?
     -  These that are in the publicly-accessible of VPC have a public IP address and inbound internet connectivity and include things like web servers, load balancers, public application programming interfaces (APIs).
     -   The private-accessible VPC are for private subnets, that don't have public IP addresses and rely on other mechanisms such as NAT Gateways or VPN connections, These things include databases, application servers and internal APIs.

3. What are the trade-offs of using a VPC vs traditional infrastructure?
     - Scalability: Add or remove instances, storage, or other resources to allow flexible scalability
     - Security: By default VPCs provide a high level of security. Security groups and network access control lists (ACLs) can be created to control inbound and outbound traffic at the network level.
     - Isolation: There can be created multiple VPCs for network connectivity and access between them. This helps in maintaining separation between development, testing, and production environments.
     - Complexity: Setting up and managing VPCs require knowledge of networking concepts, security configurations, and familiarity with the cloud provider's services.

#### References

[What is a Virtual Private Cloud(VPC)](https://www.cloudflare.com/learning/cloud/what-is-a-virtual-private-cloud/)