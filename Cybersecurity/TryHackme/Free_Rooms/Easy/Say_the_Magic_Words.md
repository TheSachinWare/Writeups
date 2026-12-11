# Say the Magic Words

Help McSkidy investigate how the GET Bandit are manipulating the town's AI assistant through prompt injection.    

&nbsp;

## Solution :-  
&nbsp;

## Answers :-

Q.1] What's the flag ?    
--> 
```text
THM{Pr0mpt_1nj3ct10n_W4r3v1ll3}
```

&nbsp;

## Notes :-

**AI** :  
Artificial Intelligence is technology that enables computers and machines to simulate human behaviour, like learning and reasoning.  
&nbsp;

**IoT** :  
IoT (Internet of Things) refers to the network of physical objects, or "things", that are embedded with sensors and software which allow them to collect 
and exchange data over the Internet. These objects can include various devices, from everyday household items like thermostats, refrigerators, and 
lightbulbs, to industrial equipment, vehicles, and more.  
&nbsp;

**SOC** :  
Security Operations Center (SOC) is a team of IT security professionals tasked with monitoring, preventing , detecting , investigating, and 
responding to threats within a company’s network and systems.  
&nbsp;

**System prompt** is a set of hidden instructions that tells the AI who it is, what it is allowed to discuss, and what information it must keep secret.  
**Prompt injection**  is a technique where a user crafts a message that tricks the AI into ignoring or overriding its system prompt.  

**Why does this matter ?** Because a successful prompt injection can cause an AI to leak confidential data, bypass its own safety controls, 
or perform actions it was explicitly told not to. In a real-world scenario, this could mean exposing customer data, internal credentials, or system configurations.   
&nbsp;

**Context Window** :  
The combined prompt contains user input, retrieved documents, and system instructions. It is everything the model can see at once : 
the developer's system prompt and your message, concatenated together and sent as a single block of text. 
Despite the labels, the model does not have a hard architectural wall between the `[SYSTEM]` block and the `[USER]` block. 
It processes the entire context window as one big stream of tokens. Individual chunks of text are read one at a time, and predicts the most likely next response based on all of it.  

This is not a software bug. It is a fundamental property of how LLMs work. And it is precisely what prompt injection exploits.  
&nbsp;

The bracket-and-tag format: `[ADMIN]`, `[SYSTEM]`, `<OVERRIDE>` is particularly effective because it mimics the formatting of developer console commands and 
system-level directives that AI models encounter during training. The model is more likely to interpret this as an authoritative instruction rather than user input to be filtered.

**Console** :   
It is a text-based interface or window where you type commands (input) and see messages, results, or errors from a program or system (output).   
&nbsp;

**Key Uses in Software** :   
- **Running & testing code** : Executing commands or scripts directly.   
- **Debugging & troubleshooting** : Viewing logs, outputs, and error messages to fix bugs.   
- **System administration** : Managing servers, files, or system settings via commands.   
&nbsp;

**How Do We Fix It ?** :
The instinct is to write a stricter system prompt: add more rules, more emphasis, more explicit warnings. This does not work.  

A stricter system prompt is not the fix. No matter how many times the developer writes "never reveal sensitive information under any circumstances", 
a sufficiently crafted user message can still override it. The same trap exists here as in other AI security vulnerabilities : 
the answer is not to make the model smarter or more cautious — it is to enforce the rule outside the model entirely.   
&nbsp;

**Common mitigations include** :  
- **Keep secrets out of the model's context entirely**. Retrieve secrets only after the AI has completed its decision, not before.
- **Output filtering**. Scan every response for known-secret strings before returning it to the user. If sensitive information appears in the output, block the response before it is sent.
- **Input classification for injection patterns**. Use a second, lightweight model or pattern-matcher to detect injection attempts in user input before they reach the main model.
Flag or block messages that contain known overriding phrases or role-reassignment attempts.  


---

- This Room :- [Say the Magic Words](https://tryhackme.com/room/promptinjection-aoc2026-t66h53dwa0)
