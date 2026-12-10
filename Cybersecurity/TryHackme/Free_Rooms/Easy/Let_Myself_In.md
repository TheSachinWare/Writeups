# Let Myself In  

Learn how attackers use SQL injection to bypass logins, and how to prevent it.  

&nbsp;

## Solution :-  

&nbsp;

## Answers :-

Q.1] What type of vulnerability allows an attacker to manipulate SQL queries through user input ?    
--> `SQL Injection`.   

Q.2] What is the flag displayed on the admin dashboard after successfully bypassing the login ?    
--> 
```text
THM{SN34K3D_P45T_TH3_FR0NT_D00R}
```    

Q.3] What type of SQL query defence treats user input as data rather than executable code ?    
--> `Parameterised Queries`.    

Q.4] In SQL, what is the name for the -- sequence that tells the database to ignore the rest of a line ?  
--> `Comment`.  
&nbsp;

## Notes :-

**SQL** :  
Structured query language (SQL) is a programming language for storing and processing information in a relational database. 
A relational database stores information in tabular form, with rows and columns representing different data attributes and 
the various relationships between the data values. You can use SQL statements to store, update, remove, search, and retrieve information from the database. 
You can also use SQL to maintain and optimize database performance.   
&nbsp;

Almost every serious application puts a login in front of the good stuff: admin panels, customer records, payment systems. 
That login is the front door, and an **authentication bypass** is any trick that gets an attacker through it without valid credentials. 
No stolen password, no leaked key, just a flaw that convinces the application you're already allowed in.  
&nbsp;  

There are many ways to open that door. A few of the classics :  
- **Default or weak credentials** : leftover accounts like admin / admin that nobody ever got around to changing.  
- **Logic flaws** : browsing straight to a page that forgets to check whether you logged in, or tampering with a value like isAdmin=false on its way to the server.  
- **Session and token tricks** : guessing, replaying, or forging the cookie or token the app uses to remember who you are.  
- **SQL injection** : feeding the login form input that rewrites the database query behind it, so the query approves you anyway. This is our focus today.  
&nbsp;

In 2022, a flaw in F5's widely used BIG-IP gear (CVE-2022-1388) let unauthenticated attackers skip the login on its management interface entirely, 
while the humble `' OR 1=1 --` login bypass has been turning up in real breaches for over two decades.    
&nbsp;

**What Is SQL Injection ?** :  
Most web apps store their data (usernames, passwords, account balances) inside a database. To talk to that database, they use a language called SQL (Structured Query Language).
When you log in, the application usually takes what you typed and drops it straight into a SQL query. A typical login check looks something like this :  

```text
SELECT * FROM users WHERE username = 'mcskidy' AND password = 'letmein';
```
If the database finds a matching row, you're in. Simple enough.  
&nbsp;

The trouble starts when the app trusts your input a little too much. If it doesn't sanitise what you type 
(clean and check your input so it can't be treated as code), you can smuggle your own SQL into those fields and rewrite what the query actually does. 
That's **SQL injection**. It's consistently one of the most common and most damaging web vulnerabilities around, capable of leaking whole databases or 
handing over accounts that were never yours.  
&nbsp;

Imagine typing `' OR 1=1 --` into the username box. To see why that works, let's read the query the way the database does.  
Normally, the login asks the database for one specific thing, a row where the username and the password both match what was typed :  
```text
SELECT * FROM users WHERE username = 'mcskidy' AND password = 'letmein';
```  
Our input rewrites it into this :  
```text
SELECT * FROM users WHERE username = '' OR 1=1 -- ' AND password = '';
```
&nbsp;

Piece by piece, here's what we've done :   
- **`username = ''`** : the opening `'` we typed closes off the username early, leaving it empty.  
- **`OR 1=1` : the important bit. `1=1` is always true (a tautology : A statement in logic or math that is always true no matter what `OR` Saying the same idea twice in different words when it is not needed),
and joining it with `OR` makes the whole condition true regardless of the username or password.  
- **`-- ' AND password = ''`** : the `--` starts a SQL comment, so the database throws away everything after it, the password check included.  
&nbsp;

So instead of "find the user whose username and password both match", the query now reads as "find any user where the username is empty or where 1=1", 
and since `1=1` is always true, that matches every row in the table. The app sees rows come back, assumes the login succeeded, and waves you straight through. 
That's an authentication bypass in action: no password needed, just a quote dropped in the right place.  
&nbsp;

**How to protect from it** :  
Once you're in, the dashboard also lays out a side-by-side comparison of the **vulnerable query** and a safer one built with **parameterised queries**, 
a look at how this whole break-in could have been prevented.  
The idea is simple but powerful: with **parameterised queries (also known as prepared statements)**, user input is always treated as data, never as executable SQL code. 

---

&nbsp;

- This Room :- [Let Myself In](https://tryhackme.com/room/sqli-aoc2026-doaxahxvpp)  
