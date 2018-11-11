Welcome to the ECN-try-once-in-ns3 wiki!
### What is ECN?
Explicit Congestion Notification (ECN) is an extension to the TCP packet as defined in RFC 3168.It allows end-to-end notification of network congestion without dropping packets and reduces the delay of packet transfer and saves the re-transmission time.<br> When ECN is negotiated, an ECN-enabled router may set a mark in the IP header instead of dropping a packet in order to signal impending congestion. The receiver of the packet echoes the congestion indication to the sender, which reduces its transmission rate and treats the indication as if it detected a dropped packet.
### What is ECN+/TryOnce?
In ECN, during negotiation, the ECN capability of the server and receiver are verified. to be ECN-Capable.RFC 3168 specifies setting the ECN-Capable codepoint on TCP data packets, but not on TCP SYN and SYN/ACK packets.However, because of the high cost to the TCP transfer of having a SYN/ACK packet dropped, with the resulting retransmission timeout, the use of ECN for the SYN/ACK came into existance.This is called ECN+.

1.	If SYN/ACK get congestion feedback, the responder should reduce its IW to 1 segment.
2.	Also, we should send the SYN/ACK packet with not-ect.
3.	The initiator should not proceed to the connection established state until the SYN/ACK packet marked not-ect reaches the initiator.
4.	After getting the SYN/ACK packet with not-ect, the initiator establishes the connection and sends the acknowledgement along with the data if it is sending data to the responder. 
5.	The main addition in ECN+ is the addition of ECN capability to SYN/ACK Packets also.
###Differences between ECN and ECN+/TryOnce
ECN specification enables congested routers to mark TCP data packets during congestion but not control packets because ECN capability of the end points is negotiated during the 3-way handshake in TCP. But, when the connections are short-lived, and the congestion affects the control packets, re-transmission of syn/ack packets can be a huge disadvantage. Hence, in ECN+, we start marking the syn/ack packet as ect if the initiator is ecn-enabled because the drop of control packet can be avoided, and congestion can be detected even for the control packets. In ECN+/Try Once, if our syn/ack packet experiences congestion or is dropped, we reduce the initial congestion window on the responder side to 1 segment and re-transmit the syn/ack packet with not-ect before establishing the connection.
###Why not set ect in TCP SYN and why TCP SYN-ACK?
1.	There is no guarantee that the other endpoint is ECN-capable, or that it would be able to understand and react if the ECN/CE bits were set by a congested router.
2.	The ECT field in TCP SYN packets may be misused by malicious clients to congest the web server’s listen queue by sending a large number of TCP SYN packets. By setting the ECT bit in TCP SYN packet’s headers, a malicious client would be able to easily inject a large number of TCP SYN packets through a potentially congested ECN-enabled router.
But,when the web server receives a TCP SYN packet with the ECN-Echo bit set,
1.	It indicates that the client is ECN-capable. Hence, if the server is also ECN-capable, there are no obstacles to immediately applying ECN, and setting the ECT bit in the SYN ACK packet.
2.	Setting the ECT bit in SYN ACK packets does not raise novel security vulnerabilities.
Hence,ECT bit is set in the IP headers of TCP SYN-ACK packets and not TCP SYN packet.

# Progress:<br>
## Week1
* Create the wiki page
* Read the paper and get a clear idea about ECN and ECN+ and difference between them
## Week2
* Install ubuntu and ns-3 in our laptop 
* Faced problems while installing and rectifying it
## Week3
* Draw the flow diagrams of ECN and ECN+ 
* Find the differences in the flow diagrams and how to start with the implementation
## Week4
* Go through the ECN implementation in ns-3 and see how the ECN state transitions happen. 
* Identify where to make changes and start implementing changes in the original code.