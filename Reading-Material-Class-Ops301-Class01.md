# OSI Model

OSI = Open Systems Interconnection

Layers of OSI Model
### Hardware Layers or Lower Layers


1. [Physical Layer](https://www.geeksforgeeks.org/physical-layer-in-osi-model/)
     - Responsible for the physical connection between devices. 
     - Contains information in the form of bits. 
     - Transmitting individual bits from one node to the next. 
     - Will get the signal received and convert it into 0s and 1s and send them to the Data Link layer. 
          - Function: 
               - Bit synchronization
               - Bit rate control
               - Physical topologies
               - Transmission mode


2. [Data Link Layer](https://www.geeksforgeeks.org/data-link-layer/)
     - node-to-node delivery of the message
     - Data transfer is error-free from one node to another, over the physical layer.
     - Responsibility of the DLL (also encapsulates Sender and Receiver’s MAC address in the header) to transmit it to the Host using its MAC address. 
The Data Link Layer is divided into two sublayers:  

          1. [Logical Link Control (LLC)](https://www.geeksforgeeks.org/logical-link-control-llc-protocol-data-unit/)
          2. [Media Access Control (MAC)](https://www.geeksforgeeks.org/introduction-of-mac-address-in-computer-network/) 
               - MAC address is obtained by placing an [ARP(Address Resolution Protocol)](https://www.geeksforgeeks.org/how-address-resolution-protocol-arp-works/)  
     - divides into frames depending on the frame size of the NIC(Network Interface Card)
          - Functions:
               - Framing (Packet)
               - Physical Addressing
               - Error Control
               - Flow Control
               - Access Control


3. [Network Layer](https://www.geeksforgeeks.org/network-layer-services-packetizing-routing-and-forwarding/)
     -  Transmission of data from one host to the other located in different networks. 
     - Packet routing, the shortest path to transmit the packet
     -The sender & receiver’s IP addresses are placed in the header by the network layer
          - Function:
               - Routing
               - Logical Addressing


4. [Transport Layer](https://www.geeksforgeeks.org/transport-layer-responsibilities/)
     - The data in the transport layer is referred to as Segments
     - Responsible for the End to End Delivery of the complete message
     - Acknowledgment of the successful data transmission and re-transmits the data if an error is found
          - From Sender: Segmentation, implements Flow and Error Control, Source and destination port number in its header and forward to the network layer
          - From Receiver: Transport layer reads the port number and forwards the data to the application, also sequence and reassemble of segmented data
               - Function:
                    - Segmentation and Reassembly
                    - Service Point Addressing


5. [Session Layer](https://www.geeksforgeeks.org/session-layer-in-osi-model/)
     - establishing connection
     - maintenance of session
     - authentication and security
          - Function:
               - Session Establishment, maintenance and termination
               - Synchronization
               - Dialog Controller


6. [Presentation Layer](https://www.geeksforgeeks.org/presentation-layer-in-osi-model/)
     - Also known as the Translation layer
     - Data from the application layer is extracted and manipulated as per the required format to transmit over the network. 
          - Function:
               - Translation
               - Encryption/ Decryption
               - Compression


7. [Application Layer](https://www.geeksforgeeks.org/application-layer-in-osi-model/)
     - Produce the data
     - Also Called Desktop Layer
          - Function
               - Network Virtual Terminal
               - FTAM- File transfer access and management
               - Mail Services
               - Directory Services
 


![image](https://github.com/nsiramarco/Code-Fellows-Reading-301/assets/57773017/f59d6c86-5c51-49be-acd9-4dd4b640086e)


References

[Layers of OSI Model](https://www.geeksforgeeks.org/layers-of-osi-model/)

[What Is Wireshark and How Is It Used?](https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it)

[Understanding the OSI Model](https://www.professormesser.com/network-plus/n10-008/n10-008-video/understanding-the-osi-model-3/)

[Data Communication](https://www.professormesser.com/network-plus/n10-008/n10-008-video/data-communication/)

[Packet, routers, and reliability](https://www.youtube.com/watch?v=aD_yi5VjF78)