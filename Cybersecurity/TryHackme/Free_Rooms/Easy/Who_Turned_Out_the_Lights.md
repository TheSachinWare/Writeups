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

Q.4] Which display filter shows only web (website) traffic ?  
--> `http`.  

Q.5] In the packet list, which column tells us which computer a packet was sent to ?  
--> `Destination`.  

Q.6] Using Follow HTTP Stream on the training file, what single word appears in the page title ?  
--> `welcome`.   

Q.7] The staff login page rejects one request and accepts the next. What credentials does the accepted request use to log in ?  
--> `townhall:gingerbread`.   

Q.8] What User-Agent is the attacker using on their requests ?  
--> `GET-Bandits/1.0`.  

Q.9] What page did the attacker request to cut the power ?  
--> `/admin/blackout`.  

Q.10] What credentials did the attacker use to log into the Wareville Power Grid admin page ?  
--> `gridops:black0ut`.  

Q.11] Following the streams, what flag did you find ?  
--> 
```text
THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}
```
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

**Wireshark** :  
Wireshark is a free tool that opens a packet capture and lays out every single packet in a list we can actually read.  
Wireshark opens and immediately shows us a busy-looking screen split into three sections.  

- **The packet list (top)**, one row per packet. This is where we will spend almost all of our time
- **The packet details (bottom-left)**, everything Wireshark knows about whichever packet we have selected above
- **The packet bytes (bottom-right)**, the raw data behind that packet, which we can safely ignore for this room
&nbsp;

**Reading the Packet List** :  
| Column | What it tells us |
| --- | --- |
| No. | The packet's position in the capture |
| Time | When it was captured, relative to the start |
| Source | The IP address that sent the packet |
| Destination | The IP address the packet was sent to |
| Protocol | What language the packet is speaking, for example HTTP or DNS |
| Info | A short, human-readable summary of what the packet is doing |   

&nbsp;

**Filtering Out the Noise** :   
A real capture can contain thousands of packets, almost all of it irrelevant to whatever we are investigating. Scrolling through all of them by hand would take forever, and most of what we would see has nothing to do with our case. This is where the display filter bar comes in, the text box sitting just above the packet list.   
**Reading a Full Conversation** :  
A single packet only shows us a fragment of a conversation, since a request and its reply usually arrive as separate packets, sometimes several of them each. To read the whole exchange, request and response together, as readable text, we use Follow Stream.   
**A Header Worth Knowing** :   
Every request carries more than just an address to go to. It also carries a short line called the User-Agent, which identifies what program sent it.  
Attackers do not always bother imitating a real browser, and sometimes they leave a distinctive one behind without meaning to. It is worth glancing at this header on any request that looks out of place, since it can be the easiest way to tell one visitor's traffic apart from everyone else's.   
**Reading Login Details in the Packet Details Pane** :  
Not every login sends its password as a plain form. Some send it inside a request header called Authorization.   
&nbsp;

**Base64** :   
An encoding scheme that represents binary data as ASCII text using a 64-character alphabet (A-Z, a-z, 0-9, +, /). Base64 is not encryption; it is just a different way of writing text so it can travel safely inside things like web headers. 

---

This Room :- [Who Turned Out the Lights?](https://tryhackme.com/room/networktrafficanalysis-aoc2026-f9nsphgbrg)
