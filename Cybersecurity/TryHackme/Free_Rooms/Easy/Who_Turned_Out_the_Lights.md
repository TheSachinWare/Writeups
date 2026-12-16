# Who Turned Out the Lights?

Learn network traffic analysis with Wireshark by investigating a blackout in Wareville.  

&nbsp;

## Solution :-  

&nbsp;

## Answers :-

Q.1] What do we call a single "envelope" of data sent across a network ?   
--> `packet`.    

Q.2] What piece of information acts like the "from" and "to" address on that envelope ?   
--> `ip address`.    

Q.3] What is the name for a saved recording of network traffic ? (Four-letter term)     
--> `pcap`.    

Q.4]

&nbsp;

## Notes :-

**Packets, the Envelopes of the Internet** :  
Every time one computer sends data to another, that data gets broken up and wrapped into small chunks called **Packets**. Think of a packet as an envelope. 
It has a "from" address, a "to" address, and a small amount of content inside. A single web page might be far too big to fit in one envelope, so it gets split across dozens or 
hundreds of packets, each one sent separately and reassembled at the other end.   
Every device on a network has an IP address, a set of numbers that acts like a postal address.  
&nbsp;

**Protocols, the Language Being Spoken** :  
Computers do not just send raw data at each other; they agree on a shared language first, called a **Protocol**. Below are a few common network protocols, 
including HTTP and TCP, which we will encounter directly in this room :  

| Protocol | What it is used for |
| --- | --- |
| HTTP | Loading web pages and talking to web-based control panels |
| DNS | Turning a name like vaulthaxors.thm into an IP address, the network's phone book |
| TCP | The underlying connection that carries HTTP (and much else) reliably from one end to the other |   

Every packet in a capture is tagged with the protocol it is using, and Wireshark shows us that tag directly. Once we know a packet is HTTP, 
we know it is almost certainly a web request or a web response.    
&nbsp;

**HTTP** : 
Hypertext Transfer Protocol (HTTP) is the protocol that specifies how a web browser and a web server communicate. 
Your web browser requests content from the TryHackMe web server using the HTTP protocol as you go through this room.  
**TCP** :  
Transmission Control Protocol (TCP) is a connection-oriented protocol requiring a TCP three-way-handshake to establish a connection. 
TCP provides reliable data transfer, flow control and congestion control. Higher-level protocols such as HTTP, POP3, IMAP and SMTP use TCP.   
&nbsp;

**Packet Captures, the Recording** :   
A packet capture, often called a **PCAP**, is a file that stores every packet that crossed a network during a given window of time, in the exact order it arrived.
It is the closest thing a defender has to CCTV footage for a network. Nothing is summarised or interpreted. It is a raw recording.   
Packet capture (PCAP) is a networking practice involving the interception of data packets travelling over a network. Once the packets are captured, 
they can be stored by IT teams for further analysis. The inspection of these packets allows IT teams to identify issues and solve network problems affecting daily operations.  
&nbsp;

---

This Room :- [Who Turned Out the Lights?](https://tryhackme.com/room/networktrafficanalysis-aoc2026-f9nsphgbrg)
