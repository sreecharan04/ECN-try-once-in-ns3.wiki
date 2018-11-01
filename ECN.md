## About ECN 
Explicit Congestion Notification (ECN) is an extension to the TCP packet as defined in RFC 3168.It allows end-to-end notification of network congestion without dropping packets and reduces the delay of packets and 
saves the retransmission time.In general, TCP or IP networks signal congestion by dropping packets and ACK is not received by sender for respective packets. When ECN is negotiated, an ECN-aware router may set a mark in the IP header instead of dropping a packet in order to signal impending congestion. The receiver of the packet echoes the congestion indication to the sender, which reduces its transmission rate as if it detected a dropped packet.
## About ECN
1. Explicit Congestion Notification (ECN) is an extension to the TCP packet as defined in RFC 3168.
2. It allows end-to-end notification of network congestion without dropping packets and reduces the delay of packets and 
   saves the retransmission time. 
3. ECN is only used between two ECN enabled end points.
4. It is enabled on queue handling best-effort service and applied on output queues.
5. ECN is negotiated at connection establishment by including suitable options in the SYN and SYN-ACK segments.
6. WRED ( weighted random early detection) is a active queue management algorithm which allows routers to use CE bit in the 
   IP header to indicate congestion instead of depending on packet drop.
7. The initial TCP SYN handshake includes the addition of ECN-echo capability and Congestion Window Reduced (CWR) capability 
   flags to allow each system to negotiate with its peer as to whether it will properly handle packets with the CE bit set 
   during the data transfer. 

 

