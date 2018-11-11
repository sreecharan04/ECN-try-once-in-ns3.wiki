## About ECN
1. Explicit Congestion Notification (ECN) is an extension to the TCP packet as defined in RFC 3168.
2. It allows end-to-end notification of network congestion without dropping packets and reduces the delay of packets and saves the retransmission time. 
3. ECN can only be used between two ECN enabled end points and all the routers in the network path are ECN enabled.
4. It is enabled on queue handling best-effort service and applied on output queues at the routers.
5. ECN capability is negotiated during the connection establishment by including suitable options in the SYN and SYN-ACK segments.
6. WRED ( weighted random early detection) is a active queue management algorithm which allows routers to set CE bit in the IP header to indicate congestion instead of dropping the packet.
7. The initial TCP SYN handshake has the ECE and CWR flags set indicating the ECN capability of the sender. The sender goes to ECN_IDLE state only after receiving the SYN/ACK packet with ECE flag on.
8. The sender also reduces its window size at most once per window upon receiving a congestion notification.

 

