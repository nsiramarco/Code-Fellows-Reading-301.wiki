# OSI Model

- What does “OSI” stand for?
     - OSI = Open Systems Interconnection

- List the 7 layers of the OSI model and what each one is responsible for.

     1. Physical: Physical transmission of data over a network and connection between devices. This incudes things like cables, connectors, network interface cards (NICs), and transmission media.

     2. Data Link: Point-to-Point connection between two directly connected nodes, error-free transmission of data frames between devices. It deals with issues such as framing, flow control, error detection, and error correction and uses the Media Access Control (MAC) addresses to identify devices on a local network.

     3. Network: Handles routing and forwarding of data packets across multiple networks and is responsible for logical addressing, subnetting, routing protocols, and determining the best path for data transmission.

     4. Transport: Transfer of data between end systems, segments the data received from the upper layers into smaller units and ensures their reliable delivery to the destination. It provides segmentation, flow control, error control, and end-to-end connection establishment and termination. Also has the Transmission Control Protocol (TCP) and User Datagram Protocol (UDP).

     5. Session: Establishes, manages, and terminates communication sessions between two devices. It provides session establishment, synchronization, checkpointing, and session recovery.

     6. Presentation: Translation, encryption, and compression of data to ensure its compatibility between different systems. Handles data formatting, encryption, and decryption, as well as data compression and decompression.

     7. Application: Interacts with the end user and provides network services and applications. Including protocols to enable functions such as file transfer, email communication, remote access, and web browsing.

- Distinguish which layers are the “hardware layers”, and which layers are the “software layers”. What does that even mean?
     1. Hardware layers: Physical Layer and Data Link Layer
     2. Software Layers: Network, Transport, Session, Presentation, and the Application

- How can the OSI model be used in troubleshooting?
     1. One can check the physical connections and ensuring devices have power. 
     2. Verify link status and address problems at the data link layer. 
     3. Can look at the IP addressing and routing tables at the network layer for issues
     4. Check the port configurations and firewall settings at the transport layer
     5. One can Verify the application settings and test with different applications at the session, presentation, and application layers.

#  Wireshark

- What is Wireshark?
     - It is a network protocol analyzer

- What is a packet?
     - It is a unit of data that is transmitted over a network which is a chunk of information that encapsulates the data being transferred along with relevant protocol headers and metadata.

- What 3 high-level things does Wireshark accomplish? How could these be used for nefarious purposes? For benevolent purposes?
     - Packet Capture: listens and grabs network connection traffic
     - Filtering: Obtaining information you need to see
     - Visualization: Visualize entire conversations and the network streams

These can be used to monitor traffic coming in and out, malicious users may use it to steal or change the  data. The benevolent users may use it to see if there are any malicious content or to make further investigations to have a secure traffic.

### References

[Layers of OSI Model](https://www.geeksforgeeks.org/layers-of-osi-model/)

[What Is Wireshark and How Is It Used?](https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it)

[Understanding the OSI Model](https://www.professormesser.com/network-plus/n10-008/n10-008-video/understanding-the-osi-model-3/)

[Data Communication](https://www.professormesser.com/network-plus/n10-008/n10-008-video/data-communication/)

[Packet, routers, and reliability](https://www.youtube.com/watch?v=aD_yi5VjF78)