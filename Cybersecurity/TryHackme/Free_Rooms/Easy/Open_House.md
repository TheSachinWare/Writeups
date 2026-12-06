# Open House

Every personalised phishing email starts with information somebody left out in the open. Learn to find it the way an attacker would.

## Solution

**1. Check ExifTool**

Open the terminal and type:

```bash
exiftool
```

Check whether ExifTool is installed.

**2. Open Firefox**

Visit:

```text
http://MACHINE_IP
```

Then check:

```text
http://MACHINE_IP/robots.txt
```

Found a directory:

```text
/archive/
```

**3. Explore the archive**

Navigate to `/archive/` and download the PDF:

`WarevilleGazetteAnnualReport2025.pdf`

The file is stored in the Downloads folder.

**4. Extract PDF metadata**

Open the terminal:

```bash
exiftool Downloads/WarevilleGazetteAnnualReport2025.pdf
```

Found username:

```text
jfrostwood
```

**5. Identify the person**

Checked the username in the `/archive/` directory.

Found the staff member:

**Jamie Frostwood**

## Answers

1. File that tells search engines which pages to skip: `robots.txt`
2. Username stored in metadata: `jfrostwood`
3. Gazette staff member: `Jamie Frostwood`

## Important Notes

**OSINT (Open Source Intelligence)**

OSINT means collecting information that is publicly available. It does not necessarily involve hacking or accessing restricted systems.

**SOC (Security Operations Center)**

A team of security professionals responsible for monitoring, detecting, investigating and responding to security threats.

**robots.txt**

- Located in the website's root directory.
- Tells search engines which pages or directories not to index.
- Publicly accessible.
- Does not prevent anyone from accessing those directories.

**Metadata**

Information stored inside files, such as author name, creation date, software used and sometimes GPS location.

**ExifTool**

Used to extract metadata from files.

Syntax:

```bash
exiftool filename
```

**Username Enumeration**

People often reuse usernames across multiple platforms. Finding one username can help discover other accounts belonging to the same person.

Useful tools:
- [Sherlock](https://github.com/sherlock-project/sherlock)
- [WhatsMyName](https://github.com/WebBreacher/WhatsMyName)

## Room Links

- [Open House](https://tryhackme.com/room/osint-aoc2026-ux3m6ejgdy)
- [Similar Room: OhSINT](https://tryhackme.com/room/ohsint)

**Key takeaway:**

"None of it was hidden. Not one piece of it."
