# Routing

1. Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?
     -  The Not Attached mode 

2. Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?
     -  The bridged network mode

3. What are the three options of promiscuous mode and what does each do?
     - Deny: By default, any traffic that is not intended for the virtual network adapter of the VM remains concealed.
     - Allow VMs:  With the exception of traffic transmitted to and from other VMs, all other network traffic is concealed from the VM's network adapter.
     - Allow All: In this mode, there are no limitations. A VM network adapter has visibility to all incoming and outgoing traffic.

4. What is Port Forwarding?
     - It is used to redirect incoming internet traffic from one port to another on a local network. It enables access to services or devices within the network that would otherwise be unreachable from outside. By configuring the router or firewall, specific services on devices within the network can be accessed remotely.

#### References

[VirtualBox Network Settings Guide](https://www.nakivo.com/blog/virtualbox-network-setting-guide/)

[Network Topologies](https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-topologies-5/)

[Routing Technologies](https://www.professormesser.com/network-plus/n10-008/n10-008-video/routing-technologies-n10-008/)

[Dynamic Routing](https://www.professormesser.com/network-plus/n10-008/n10-008-video/n10-008-dynamic-routing/)

[Network Switching Overview](https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-switching-overview-n10-008/)