Welcome to the ECN-try-once-in-ns3 wiki!
### What is ECN?
Explicit Congestion Notification (ECN) is an extension to the TCP packet as defined in RFC 3168.It allows end-to-end notification of network congestion without dropping packets and reduces the delay of packet transfer and saves the re-transmission time.<br> When ECN is negotiated, an ECN-enabled router may set a mark in the IP header instead of dropping a packet in order to signal impending congestion. The receiver of the packet echoes the congestion indication to the sender, which reduces its transmission rate and treats the indication as if it detected a dropped packet.
### What is ECN+?
In ECN, during negotiation, the ECN capability of the server and receiver are verified. to be ECN-Capable.RFC 3168 specifies setting the ECN-Capable codepoint on TCP data packets, but not on TCP SYN and SYN/ACK packets.However, because of the high cost to the TCP transfer of having a SYN/ACK packet dropped, with the resulting retransmission timeout, the use of ECN for the SYN/ACK came into existance.This is called ECN+.
# Progress:<br>
## Week1
* Create the wiki page
* Read the paper and get a clear idea about ECN and ECN+ and difference between them
## Week2
* Install ubuntu and ns-3 in our laptop 
* Faced problems while installing and rectifying it
## Week3
* Draw the state diagrams of ECN and ECN+ 
* Find the difference in the state diagrams and how to start the implementation
## Week4
* Read the ECN implementation part in ns-3 in the socket based code in ns-3
* How to make respective changes to implement ECN+ in ns-3 code 