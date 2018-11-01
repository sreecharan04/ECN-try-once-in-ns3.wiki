Welcome to the ECN-try-once-in-ns3 wiki!
### What is ECN
Explicit Congestion Notification (ECN) is an extension to the TCP packet as defined in RFC 3168.It allows end-to-end notification of network congestion without dropping packets and reduces the delay of packets and saves the retransmission time.<br> When ECN is negotiated, an ECN-aware router may set a mark in the IP header instead of dropping a packet in order to signal impending congestion. The receiver of the packet echoes the congestion indication to the sender, which reduces its transmission rate as if it detected a dropped packet.
### What is ECN+
