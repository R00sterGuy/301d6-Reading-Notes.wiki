Alexander Echols
11 Mar 2023

# **Layers of the OSI Model:**

This topic matters because the OSI Model is used to help visualize and understand exactly what is happening when we interact with a network in any way. Another model we use is the TCP/IP.

1. OSI stands for Open Systems Interconnection 
2. The 7 layers of the OSI model are as follows;
    1. Physical Layer - this is where data is converted into 0s and 1s( or Bits), then transmitted to the Data Link Layer. The Physical Layer is where the **Bit Synchronization**, **Bit rate control**, **Physical topologies**, and **transmission mode** functions take place. Cables, Modems, Repeaters, and hubs are Physical layer devices
    2. Data Link Layer - make sure transfers of data are error free from one node to another, done so with the use of the Media Access Control (MAC) and the Logical Link Control (LLC). Functions of the Data Link Layer are **Framing**, **Physical addressing**, **Error control**, **Flow Control**, and **Access control**.
    3. Network Layer - Transmissions of data from host on one network to host on another network. Deals with Packet routing and the IP addresses of both the sender & receiver. Routing and Logical Addressing take place here and packets are Segments in the Network Layer.
    4. Transport Layer - provides services up to the application layer and down to the network layer. Here data is known as segments. Responsible for end-to-end delivery of message. Provides Acknowledgement of Data upon successful transmission, if unsuccessful, then responsible for re-transmitting. This is where Segmentation and implementation of Flow and Error control. Adds port numbers to header prior to forwarding segments to the Network Layer
    5. Session Layer - establishes connection, maintenance of sessions, authenticates and ensures security. Utilizes the following functions: **session establishment**, **maintenance & termination**. **Synchronization**. **Dialog Controller**.
    6. Presentation Layer- this is where the data is manipulated to fit the required format so said data can be transmitted over the network. Translation, Encryption/Decryption, and Compression happen at the Presentation layer
    7. Application Layer - where data is produced and made to be interacted with. Here we have the Network Virtual Terminal, FTAM-File transfer access and management, Mail Services, and Directory Services functions
3. The “Hardware layers” refers to the layers that deal with physical aspects of communication. In order they are the Physical, Data Link, and Network Layers
4. The “Software Layers” are the layers that deal more with the logical aspects of communication. These Layers are application, presentation, and session.

*Bit Synchronization: Metronome of networking communication.
*Bit Rate Control: speed of data being sent. I.E. bps
*Physical Topologies: how the devices of the network are arranged
*Transmission Mode: Simplex, half-duplex or full-duplex (ohhhhhyeaaaaa BROTHER!!!!!!!!)
*Framing: defines the beginning and end of data
*Physical addressing: adds mac address
*Error control: double checks and resends data if any is missing
*Flow Control: tracks how much data can be sent before ACK is required
*Access control: picks whos in charge of the network


# **Wireshark**
Useful to learn as it is one of the most useful tools in the IT industry. A networking engineer could use it to troubleshoot networks, CyberSec individuals use it to trace connections, view contents of suspected network transactions and even ID bursts of network traffic.

1. Wireshark is a network packet capture tool(also known as network protocol analyzer)

2. A packet is a unit of data in an ethernet network 

3. The 3 high-level things Wireshark accomplishes are **Packet Capturing**, **Filtering**, and **Visualization**.


**Packet Capturing** - grabbing entire streams of traffic
**Filtering** - applying parameters so you only see the info you need to see
**Visualization** - lets you see entire conversations and network streams


# Things I wanna know more:
How to tell if an IP address found is real or not.
