# Behind Every Door

Learn directory brute-forcing with Gobuster to take control of a website.  

&nbsp;

## Solution :-  
```text
gobuster dir -u http://<TARGET_IP> -w /usr/share/wordlists/dirb/common.txt
```
> we found '/admin' with status code 301, which means there is something worth a look.

Visit, `http://<TARGET_IP>/admin`  
&nbsp;

then,  
```text
gobuster dir -u http://10.48.167.145 -w /usr/share/wordlists/dirb/common.txt -x env
```
&nbsp;

The new `-x env` flag tells Gobuster to also try every name on the list with '.env' stuck on the end, like 'config.env' or 'backup.env'. 
Files like this are small settings files that many websites use behind the scenes to store things like database logins and admin passwords, 
so the website's own code can read them automatically. They're never meant to be opened by a visitor's browser, but if one is sitting in a public folder, 
nothing stops it from being opened like any other file.  

> That new `config.env` line only shows up now, with the -x env flag turned on, it's a file, not a folder, so the first scan could never have found it.  
&nbsp;

Visit the `config.env` file's address directly in your browser by entering the URL `http://<TARGET_IP>/config.env`. 
You'll see its raw contents in plain text, no login required. Credentials for logging into the admin panel.  
&nbsp;

> Somewhere in that file are lines that look like CMS_USERNAME=`admin` and CMS_PASSWORD=`Gazette2026!`, each followed by a value.  
&nbsp;

Go back to the admin panel you found earlier. Log in using the username admin and the password you just found in the config.env file.

&nbsp;

## Answers :-

Q.1] What do we call it when a tool automatically tries thousands of possible folder or file names on a website to find ones the developer didn't link publicly ?  
--> `Directory Brute-forcing`.  

Q.2] What is the path of the hidden admin panel that Gobuster discovered ?  
--> `/admin`.  

Q.3] What is the admin password disclosed in the `config.env` file ?  
--> `Gazette2026!`.  

Q.4] What is the flag value after logging in to the admin panel's dashboard ?  
--> 
```text
THM{WEBSITE_HACKED001}
``` 

&nbsp;

## Notes :-

**Directory Brute-Forcing** : 
The technique of automatically requesting thousands of possible folder and file names from 
a wordlist against a web server to discover paths that aren't linked anywhere on the site's visible pages.
&nbsp;

**Wordlist** :
A plain text file containing one guess per line (such as folder or file names) used by brute-forcing tools like Gobuster instead of guessing names one at a time by hand.
Security professionals maintain huge, ready-made wordlists of the most common names developers use, so nobody has to invent one from scratch.
&nbsp;

**Gobuster** :
A command-line tool written in Go that performs directory, file, DNS subdomain, and virtual host brute-forcing by rapidly requesting every entry in a wordlist 
against a target and reporting which ones return a real response.  
&nbsp;

**HTTP Status Codes** :  
HTTP 200 - OK. Found it, and it's open.  
HTTP 301 - Moved Permanently. Found it, but it redirects somewhere else; still worth a look.  
HTTP 403 - Forbidden. Found it, but it's locked.  
&nbsp;

**How Real Companies Protect Against This** :
The GET Bandits only got this far because a hidden page existed and nobody protected it. Real companies avoid this by:

- **Never relying on a page being "hidden" as protection**. If it exists, assume someone will eventually find it.  
- **Putting a proper login in front of anything sensitive**, like an admin panel, so finding the page isn't the same as getting in.  
- **Removing leftover config and backup files** once they're no longer needed, instead of leaving them sitting in a public folder.  
- **Watch for this kind of scanning activity**.


---

&nbsp;

- This Room :- [Behind Every Door](https://tryhackme.com/room/directorybruteforcing-aoc2026-x8fj2k4rqp)
