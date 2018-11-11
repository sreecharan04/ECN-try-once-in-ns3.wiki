## About ECN+
1. ECN doesn't allow TCP SYN/ACK packets to be ECN-Capable.<br>
2. For TCP, RFC 3168 specifies setting an ECN-Capable codepoint on data packets, but not on SYN and SYN/ACK packets.<br>
3. ECN+ describes about enabling ECN for the SYN/ACK packet itself so that the drop of SYN/ACK packet and re-transmission timeout can be avoided.<br>
 
### Advantages of using ECN for SYN/ACk packets
* Avoidance of a retransmission timeout for SYN/ACK packets.
* Improvement in the throughput of short connections.
