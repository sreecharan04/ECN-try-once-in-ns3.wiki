## Welcome to the ECN Plus-Try-Once in ns3 wiki!
# About ECN
1. Explicit Congestion Notification (ECN) is an extension to the TCP packet as defined in RFC 3168.
2. It allows end-to-end notification of network congestion without dropping packets. 
3. ECN is only used between two ECN enabled end points.
4. It is enabled on queue handling best-effort service and applied on output queues.
5. ECN is negotiated at connection establishment by including suitable options in the SYN and SYN-ACK segments.
6. WRED ( weighted random early detection) is a active queue management algorithm which allows ro