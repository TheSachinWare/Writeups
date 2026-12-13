# Neighbourhood Watch

Wareville has gone dark, but McSkidy's SOC is still online. Read the records sent by town systems and decide which alert needs further investigation.    
&nbsp;

## Solution :-
&nbsp;

## Answers :-

Q.1] Which device started the normal connection ?    
--> `SCHOOL-LAPTOP-03`.   

Q.2] Where was the connection going ?    
--> `school.wareville.local`.    

Q.3] What is the platform that collects logs from across the network and applies detection rules to them ?    
--> `SIEM`.  

Q.4] Logs that come from a device itself, such as a laptop or server, are which kind of log source ?   
--> `Host`.   

Q.5] What does a SIEM apply to the collected logs to decide what needs a person's attention ?  
--> `Detection Rules`.  

Q.6] What do we call a stored record of one or more events ?  
--> `log`.  

Q.7] Before any detection rule matches it, what do we call the single generator controller access at 08:05 ?  
--> `event`.  

Q.8] Which context showed that the generator alert was expected ?  
--> `maintenance schedule`.  

Q.9] Does an alert alone confirm that an incident has happened ?   
--> `No`.  

Q.10] Which destination was not approved for GRID-TRAIN-01 ?   
--> `10.10.24.19`.  

Q.11] What happened immediately after the repeated connections ?  
--> `The controller heartbeat stopped`.  

Q.12] What should McSkidy do with the alert ?  
--> `Escalate for investigation`.  

Q.13] At this point, is the grid activity a confirmed incident, or still a lead to investigate ?  
--> `lead`.   

Q.14] Should the hand-off name who caused the activity ?  
--> `No`.  

Q.15] Complete the patrol in Wareville Watch. What is the flag revealed on the case-closed screen ?  
--> 
```text
THM{EV1DENCE_B4_CL41MS}
``` 

&nbsp;

## Notes :-

**SOC** :  
Security Operations Center (SOC)** is a team of IT security professionals tasked with monitoring, preventing , detecting , investigating, 
and responding to threats within a company’s network and systems.  
&nbsp;

**SIEM** :   
Security Information and Event Management system that is used to aggregate security information in the form of logs, alerts, artifacts and 
events into a centralized platform that would allow security analysts to perform near real-time analysis during security monitoring.  
&nbsp;

**Network** :   
Network is conncetion of devices which are connected so they can exchange information. Every time one device talks to another, 
the record has two ends we care about: the source is where the activity started, and the destination is where it was going.  
&nbsp;

**Log** : A log is record of everything happened in system. A log is a stored record of one or more events.  
**Where Logs Come From ?** Logs come from two broad kinds of source, and a good SOC watches both :  
- **Host Sources** are the devices themselves, the laptops, workstations and servers.  
- **Network sources** sit between devices and watch the traffic that passes, such as firewalls, proxies and Domain Name System (DNS) servers.  
An **Event** is a single thing that happened on a device or network, such as a login, a file being opened or a connection being made.   
An **Alert** is a signal that a rule has flagged selected activity for a person to check.  
An **Incident** is a security problem that has been confirmed and needs handling.  
&nbsp;

**Event** is something that happened, an **Alert** is raised when a detection rule matches activity worth a person's attention, and 
an **Incident** is a security problem that has been confirmed.  
<img width="1577" height="377" alt="image" src="https://github.com/user-attachments/assets/af3c3cf3-45ce-420a-ad44-ec8384b3bf68" />  
&nbsp;

A **Test Account** is an account that administrators use for checks and rehearsals, not day-to-day work, so we expect to see it sign in around planned maintenance.   
&nbsp;

---
This Room :- [Neighbourhood Watch](https://tryhackme.com/room/socfundamentals-aoc2026-ta70kvk9k1)
