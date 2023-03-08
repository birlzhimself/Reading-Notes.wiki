# Class 04

## Routing

[Routing](https://www.cloudflare.com/en-gb/learning/network-layer/what-is-routing/) involves selecting the most appropriate path for network traffic to follow from its origin to its intended destination. 

Routers are responsible for routing traffic between different networks, and when a packet is sent from a source device, the router examines the packet's header information to determine its destination address. 

The router then uses the routing table to choose the best path to the destination, selecting the next intermediate router or hop on the path.

Efficient and reliable network communication relies heavily on effective routing. By reducing latency, packet loss, and congestion, effective routing can improve network performance, while also enhancing network security by directing traffic through firewalls and other security devices.

Computer networks can be structured in a variety of topologies, including bus, ring, star, and mesh, each with its own benefits and drawbacks.
Understanding network topologies is essential for adapting to changing circumstances and choosing the best topology for a given situation.

## Routing Tables

To ensure efficient routing, routers use routing tables that store information about the best routes for network traffic. Routing tables only need to identify the next hop or intermediate router on the path, not the entire route. Dynamic routing protocols simplify routing tables by enabling routers to share information about network topology and select the best route based on this information.

## Network switching

Network switching involves forwarding traffic based on destination MAC addresses. Network switches maintain MAC address tables that link MAC addresses to specific interfaces, allowing them to direct traffic efficiently. The ARP protocol is used to obtain MAC addresses on an IPv4 network.

### Links provided:

https://www.nakivo.com/blog/virtualbox-network-setting-guide/

https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-topologies-5/

https://www.professormesser.com/network-plus/n10-008/n10-008-video/routing-technologies-n10-008/

https://www.professormesser.com/network-plus/n10-008/n10-008-video/n10-008-dynamic-routing/