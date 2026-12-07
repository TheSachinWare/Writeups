# Home (Page) Alone

Every personalised phishing email starts with information somebody left out in the open. Learn to find it the way an attacker would.  

&nbsp;

## Solution 

&nbsp;

## Answers :-

Q.1] What language defines the structure of web pages and uses tags like `<p>`?  
--> `HTML`.  

Q.2] In the demo site (View Site → The Code — What the developer sees), what is the hex value of the page’s background (e.g., #AB2CD5)?  
--> `#fdf6e3`.  

Q.3] What language can be used for web page animation and interactivity?  
--> `Javascript`.  

Q.4] What is the IP address of the malicious tbfc-holiday-2026.thm domain?  
--> `10.10.87.42`.  

Q.5] What User-Agent header did the browser provide?  
--> `Mozilla/5.0`.  

Q.6] And what status code did the web server return?  
--> `200 `.

&nbsp;

## Notes :-
&nbsp;

**HTML** :  
HTML (HyperText Markup Language) defines the structure of web pages: text blocks, buttons, images, and more. 
It does this by wrapping content in tags like `<h1>`, `<p>`, and `<img>` that label each piece of content and tell the browser what it is and how the tags work together.  
Note that the whole HTML page should be wrapped in the <html> tag, which contains two more tags: <head> for styles and JavaScript, 
and <body> for what you actually see on the page. If you want to add a paragraph, add it inside the body.  
&nbsp;

**CSS** :   
CSS (Cascading Style Sheets) defines the style of HTML elements: colors, fonts, sizes, alignment, and backgrounds. 
Without CSS, every website would look the same - and pretty boring. CSS syntax is different from HTML: instead of tags, you write rules. 
For example, the rule h1 { color: red; } makes all headings red. You can add CSS rules to the <style> tag.   
&nbsp;

**JS** :  
JavaScript is at the core of modern websites. Without it, sites are static: no animations, no pop-ups, no sounds and notifications, no interactivity.
&nbsp;

**Phishing** :    
When emails are sent to a target(s) purporting to be from a trusted entity to lure individuals into providing sensitive information.
&nbsp;

**Locating the Website** :  
Before receiving HTML or CSS, your browser needs to locate the website on the World Wide Web. 
When you simply click `https://tbfc-holiday-2026.thm/confirm`, your browser does a lot of work, starting from DNS resolution. 
In short, DNS is a protocol that translates human-readable labels like `tbfc-holiday-2026.thm` (domain names) into numbers like `10.10.87.42` (IP addresses). 
Machines only understand IP addresses, so DNS resolution is very important - it happens every time you open any website.  
&nbsp;

**Requests and Responses** :  
Once your browser locates the website's IP address, it connects to it. 
Both your browser and billions of websites worldwide follow the rules of HTTP (Hypertext Transfer Protocol). 
By these rules, your browser starts with a request, such as "give me the /confirm page". 
The website then finds the page on its server and creates a response: the HTML, CSS, and JavaScript for that page. In summary, the whole process looks like this:

1. You open the URL, such as `https://tbfc-holiday-2026.thm/confirm`.  
2. Your browser resolves `tbfc-holiday-2026.thm` to `10.10.87.42` IP.  
3. Your browser connects to the resolved IP address.  
4. Your browser gets the page from the URL: `/confirm`.  
5. Your browser requests the page via the HTTP protocol.  
6. The website responds to you with the web page content.

Note that HTTPS is a secure version of the same HTTP protocol. The requests and responses over HTTPS work the same, 
but the traffic between you and the server is encrypted, so no one can spy on your or the server's data.  
&nbsp;

**HTTP** :
Hypertext Transfer Protocol (HTTP) is the protocol that specifies how a web browser and a web server communicate. 
Your web browser requests content from the TryHackMe web server using the HTTP protocol as you go through this room.  
&nbsp;

**HTTP Request Methods** :  
HTTP request methods (also called HTTP verbs) define the action a client wants a server to perform on a given resource.
- GET: Used when you simply open the page in a web browser.  
- POST: Used when you log in, send a form, add a comment, etc.  
- DELETE: Used when you want to delete a comment, user, etc.  
And many other methods.  &nbsp;

Together with the requested page and HTTP method, your browser sends headers, specific lines that clarify the request. 
For example, the User-Agent header describes your browser and OS. In response, the server sends the data, its own headers, and a status code. 
For example, 200 means OK, and 404 means Not Found. Status codes are important to understand whether a user logged in successfully or not, 
and even to monitor for cyber attacks (as you will see in the next days).  


---

&nbsp;

- This Room :- [Home (Page) Alone](https://tryhackme.com/room/webbasics-aoc2026-hap1rzb4an)
