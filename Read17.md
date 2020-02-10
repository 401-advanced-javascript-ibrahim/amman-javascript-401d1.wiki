# TCP Servers

## Event Queues
- EventEmitter’s are a great way to handle controlling asynchronous events.
- In practical applications, multiple “disconnected” services can communicate with one another using various protocols using proprietary APIs.

## OSI Model
- **Open Systems Interconnection Reference Model**

|#|**Layer**|**Protocol Data Unit**|**Function**|**Examples**|
|--|--------|----------------------|------------|------------|
|7|Application|Data|Height Level APIs|HTTP, IMAP, POP, SSH|
|6|Presentation	Data|Data translating, including encryption, character encoding, and compression|Strings encoded with null terminated strings vs Strings defined by an Integer Length|
|5|Session|Data|Manages a session though passing data back and fourth|NetBios and Remote Procedure Protocol (RPC)|
|4|Transport|Segment / Datagram|Reliable transmission of data between points on a network|TCP and UDP|
|3|Network|Packet|Managing the network through addressing, routing, and traffic control|IP and ICMP|
|2|Data Link|Frame|Reliable transmission of frames between to physical layer nodes|Ethernet and IEEE 802.11 wireless LAN|
|1|Physical|bit|transmission and reception of raw data streams over a physical medium|USB, Bluetooth, Ethernet physical layer, SMB, Telephone network modem|

## Internet Protocol Suite
- The Internet Protocol Suite is the conceptual model for the protocols used by the internet. It is often referred to as TCP/IP because the IP and TCP were the original protocols in the suite.
### [TCP](https://www.ietf.org/rfc/rfc793.txt)
- The Transmission Control Protocol (TCP) is widely used by application layer protocols in the Internet Protocol Suite. TCP creates a two way communication between two hosts and provides reliable, ordered, and error checked byte streams between the applications.

### TCP HEADER
```
Byte 0: Source port
Byte 3: Destination port
Byte 4: Sequence number
Byte 8: Acknowledgement number
Byte 12: Data Offset, NS flag, and 3 undefined bits
Byte 13: CWR, ECE, URG, ACK, PSH, RST, SYN, and FYN flags
Byte 14: Window size
Byte 16: Checksum
Byte 18: Urgent pointer
Byte 20: Options
```
## Connection Establishment
- The client sends a SYN packet with an random initial sequence number. The server sends a SYN-ACK packet with the acknowledgment number set to one more than the initial sequence number. The client responds with an ACK and an acknowledgment number incremented by one.

## Connection Termination
- One end sends a FIN Segment and the other sends an ACK segment followed by a FIN segment. The termination initiation will then respond with an ACK segment.