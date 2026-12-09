# Next Door Neighbour

Change one number in a web address and read somebody else's private data. Your first proper break-in, and it is easier than you think.  

&nbsp;

## Solution :-  
Visit `http://<TARGET_IP>` on browser.  
Sign in to the portal with McSkidy's subscriber details :  
`mcskidy` : `h0meAl0ne2026`
&nbsp;

You will land on her account page. Now look at the web address at the top of the browser. Not the page, the address bar itself.  

It ends with something like this:
```text
http://MACHINE_IP/account.php?user_id=54
```  

A web address carries instructions as well as a location. Everything before the `?` says which page you want; 
everything after it tells that page what to show. Each instruction is a name and a value joined by `=`, and that pairing is called a **`parameter`**. 
Here the name is `user_id` and the value is `54`, which is McSkidy's slot number. The page is not showing her account because she signed in as herself; 
it is showing her account because the address says `54`.  
&nbsp;

Click into the address bar, change 54 to a different number, and press enter.  
Work your way down to `user_id=1`. That account belongs to the Gazette's own head of security, and their account notes contain a flag, 
along with something they wrote about what has been happening in Wareville that the bandits would rather nobody read.  
> `THM{n3v3r_ch3ck3d_th3_t1ck3t}`.  

&nbsp;
Trying every number in turn like this is called **`enumeration`**. A person can do it by hand for a few accounts, 
but an attacker would write a short script to request every number from 1 upwards and save whatever comes back. 
A site with fifty thousand subscribers can be emptied in a couple of minutes this way, which is exactly how real-world breaches of millions of customer records have happened.  

&nbsp;

## Answers :-

Q.1] What is the name of the parameter in the address bar that decides which account is displayed?    
--> `user_id`  

Q.2] What flag is stored in the head of security's account notes?  
--> 
```text
THM{n3v3r_ch3ck3d_th3_t1ck3t}
```  

&nbsp;

## Notes :-  

**IDOR** :  
Insecure direct object references (IDOR) are a type of access control vulnerability that arises when 
an application uses user-supplied input to access objects directly. The term IDOR was popularized by its appearance in the OWASP 2007 Top Ten.  

IDOR stands for Insecure Direct Object Reference, which is a mouthful for a very simple idea. Websites keep your data in numbered slots, 
and they often put that number straight into the web address so the site knows which one to fetch.
It becomes an IDOR when the site fetches whatever number you ask for without ever checking whether it is yours. 
The number is sitting in the address bar, and you are allowed to type anything you like in there.  
&nbsp;

**Enumeration** :  
- **Normally**, The act of naming or listing things one after another, or a list made that way.  
- **In cybersecurity**, actively probing a system, network, or application to pull out detailed information like valid usernames, open ports, running services, shared folders, and hostnames.
&nbsp;

The only thing that actually closes an IDOR is the site checking, every single time, that the account you are asking for is yours before it sends anything back. 
The check has to happen on the server, where you cannot touch it, because anything the browser is trusted to enforce can simply be ignored.  


---

&nbsp;

- This Room :- [Next Door Neighbour](https://tryhackme.com/room/idor-aoc2026-n8fbmwsa5v)
