# Open House

Every personalised phishing email starts with information somebody left out in the open. Learn to find it the way an attacker would.  

&nbsp;

## Solution :-
**1. Check ExifTool**

> Open the terminal and type:

```bash
exiftool
```

Check whether ExifTool is installed.  
&nbsp;

**2. Open Firefox**

> Visit:

```text
http://MACHINE_IP
```

> Then check:

```text
http://MACHINE_IP/robots.txt
```

> Found a directory:

`/archive/`  
&nbsp;

**3. Explore the archive**

> Navigate to `/archive/` and download the PDF:

`WarevilleGazetteAnnualReport2025.pdf`

The file is stored in the Downloads folder.  
&nbsp;

**4. Extract PDF metadata**

> Open the terminal:

```bash
exiftool Downloads/WarevilleGazetteAnnualReport2025.pdf
```

Found username: `jfrostwood`  
&nbsp;

**5. Identify the person**

> Checked the username in the `/archive/` directory.

Found the staff member: **Jamie Frostwood**

&nbsp;

## Answers :-

Q.1] What is the name of the file that tells search engines which pages to skip?  
--> `robots.txt`  

Q.2] Which username is stored in the report's metadata?  
--> `jfrostwood`  

Q.3] Which member of Gazette staff does that username belong to?  
--> `Jamie Frostwood`  

&nbsp;

## Notes :-

**OSINT** stands for Open Source Intelligence. "Open source" here has nothing to do with software; it just means the information is out in the open and free for anyone to access. Reading someone's public profile is OSINT. Looking up a company's staff page is OSINT. No hacking, no passwords, no laws broken. That is exactly what makes it so useful to attackers, and so hard to spot: the target never even knows you were looking.

&nbsp;

**Security Operations Center (SOC)** is a team of IT security professionals tasked with monitoring, preventing , detecting , investigating, and responding to threats within a company’s network and systems.

&nbsp;

Most websites have a file called `robots.txt` sitting at the root of the site. It is a polite note to search engines like Google, listing the pages the site owner would rather not have appear in search results. Two things to know about it. First, it is public, and you can read it just by visiting it. Second, "please don't index this" is not the same as "you can't go here". It is a note asking search engines to look away, and nothing more.

&nbsp;

Every file quietly records information about itself, called **metadata**. A photo remembers the camera that took it, the date, and sometimes the exact GPS location. A document remembers the program that made it and, very often, the account name of the person who wrote it. None of this shows on screen when you open the file. It is written automatically, and almost nobody publishing a file knows it is in there.

&nbsp;

**`ExifTool`** is a free, open-source command-line tool and Perl library by Phil Harvey for reading, writing, and editing metadata across images, videos, audio files, PDFs, and documents.
Use :
```bash
exiftool '<filename>'
```
&nbsp;

Hardly anyone invents a fresh username for every website they join. People pick a handle they like and reuse it for years, across social media, forums, gaming accounts, and work systems. So one username found in one place becomes a thread you can pull. Search for it everywhere and you start collecting the same person's accounts, one after another. There are tools that automate this, such as **`Sherlock`** and **`WhatsMyName`**, which check a single name against hundreds of sites at once.

---

&nbsp;

- This Room :- [Open House](https://tryhackme.com/room/osint-aoc2026-ux3m6ejgdy)
- Similar Rooms :- [OhSINT](https://tryhackme.com/room/ohsint)
