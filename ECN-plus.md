## About ECN+
1. In ECN doesn't allow TCP SYN/ACK packets to be ECN-Capable.<br>
2. For TCP, RFC 3168 specifies setting an ECN-Capable codepoint on data packets, but not on SYN and SYN/ACK packets.<br>
3. ECN+ describes about the use of ECN for the SYN/ACK packet itself.<br>
4. ECN+ 
### Advantages of using ECN for SYN/ACk packets
* Avoidance of a retransmission timeout.
* Improvement in the throughput of short connections.
