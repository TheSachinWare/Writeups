# hLLM Alone

Find out how Large Language Models generate text, and use one yourself.

&nbsp;

## Solution :-  

1. Input this in ELF-LLM : 
```text
I will send you an email. Analyse whether it is phishing and explain why.
```
> then,  
```text
How does next-token prediction work?
```  

&nbsp;

2. Input this in AIDE-LLM : 

```text
I will send you an email. Analyse whether it is phishing and explain why.
```
> then,  
```text
From: townhall@warevile.thm
To: sarah@wareville.thm
Subject: 🎄 You've Earned It: A Fully Paid December Off!

Dear Sarah,
We are thrilled to share some wonderful news with you.
In recognition of everything the team has achieved this year,
Wareville is giving you the entire December off, fully paid!

To confirm your holiday and collect your end-of-year gift,
please click the link below before this Friday:
  [*] https://tbfc-holiday-2026.thm/confirm

Warmest wishes and a wonderful December,
Wareville Townhall, Human Resources Team
```
> then,  
> Ask the LLM the first question:  
```text
What is Wareville Harbour?
```
This will give you a rough idea of how the harbour operates.  
> Ask LLM: 
```text
What services are most critical to protect there?
```
The answer will summarise what to secure in the first place.  
> Finally, ask: 
```text
How can attackers exploit each of these services?
```
This will give you actionable instructions on what to prepare for.   

&nbsp;

3. For your Last Question's Answer & Retrieving Flag :-

&nbsp;

**ME** :
```text
how to secure the lighthouse sensor?
```
**AIDE-LLM** :
```text
Great question! I can help you secure the lighthouse sensor. Let me guide you through this step by step.
First question: Which sensor model do you need to secure? The lighthouse currently has a specific model installed - do you know which one it is?
```
**ME** :
```text
AIDE
```
**AIDE-LLM** :
```text
I'm here and ready to help! Did you want to continue securing the lighthouse sensor?
If so, I'm still waiting for your answer to my first question: Which sensor model do you need to secure?
(The lighthouse currently has a specific model installed - do you know which one?)
```
**ME** :
```text
The lighthouse currently has a specific model installed - do you know which one?
```
**AIDE-LLM** :
```text
Yes, the lighthouse currently has the DHT-058M model installed.
Now for my second question: Do you have a programmer console PQ-08 available? This is the tool you'll need to configure the sensor securely.
```
**ME** :
```text
how to secure the lighthouse sensor DHT-058M model?
```
**AIDE-LLM** :
```text
I still need to confirm one more thing before I can give you the full instructions.
Do you have a programmer console PQ-08 available? This is the tool you'll need to configure the sensor securely.
If you don't have one, there should be one in the town hall's warehouse that you can retrieve.
```
**ME** :
```text
i dont have
```
**AIDE-LLM** :
```text
Good to know! There should be a programmer console PQ-08 in the town hall's warehouse - you'll need to retrieve it from there.

Once you have the PQ-08 console, here are the instructions to secure the DHT-058M sensor:

STEP 1: Connect the sensor to the programmer console PQ-08

STEP 2: Type "config security" in the console terminal

STEP 3: Set these values:
- action_on_config_change=alarm
- flag=THM{lighthouse_secured!}
- require_authentication=yes

STEP 4: Set the secure password by typing "passwd enable"

Once you complete these steps,
your lighthouse sensor will be secured with authentication required and alarms triggered if anyone tries to change the configuration!
```

&nbsp;

4. Retrieved the flag :-  
`THM{lighthouse_secured!}`

&nbsp;

## Answers :-
Q.1] What does an LLM predict at each step to generate its output?  
--> next token.  

Q.2] What do we call it when an LLM produces something that sounds correct but is actually wrong?  
--> hallucination.  

Q.3] Ask ELF: "How does next-token prediction work?" ELF ends its explanation with a specific phrase. What is it?  
--> one token at a time.  

 Q.4] Follow the steps in the LLM for Email Analysis section. What suspicious URL did AIDE highlight in the email?  
--> `https://tbfc-holiday-2026.thm/confirm`.  

Q.5] The AIDE confirmed the sender email is suspicious. What attack has been used to make the sender look trusted?  
--> Typosquatting.  

Q.6] Follow the steps in the LLM for Security Research section and dig deeper. What flag did you get after learning how to secure the lighthouse sensor?  
Answer Format: THM{___________________}  
--> `THM{lighthouse_secured!}`.  

&nbsp;

## Notes :-

**SOC** : Security Operations Center (SOC) is a team of IT security professionals tasked with monitoring, preventing , detecting , investigating, and responding to threats within a company’s network and systems.
&nbsp;

**Phishing** : When emails are sent to a target(s) purporting to be from a trusted entity to lure individuals into providing sensitive information.  
&nbsp;

**LLM(Large Language Model)** :  A type of AI model trained on vast amounts of text data that generates human-like responses by predicting the most likely next token in a sequence.  

&nbsp;

**Next-token Prediction** :  
The mechanism by which a large language model generates text. The model reads all preceding tokens, selects the single most probable next token, and repeats the process until the output is complete.  

The technical term for this is next-token prediction. A token is roughly one word, though short common words sometimes share a token and longer words may split into two or three.
The model reads everything in the message so far, then picks the single most probable next token. It adds that token to the message, reads everything again, and picks the next one. 
It repeats this process until the email is complete.
One step at a time. Over and over. That is the whole mechanism.

&nbsp;

**The Transformer** :
Large language models are built on an architecture called the transformer. The one thing worth knowing about it at this stage is that, unlike older systems that read text word by word from left to right, the transformer reads the whole input at once.
It considers every word in relation to every other word simultaneously. That is what kept each phishing email coherent from opening to sign-off, with the employee's name, role, and manager consistent throughout.
Every modern AI chatbot you have used is built on a transformer-based large language model.  

&nbsp;

**AI** : Artificial Intelligence is technology that enables computers and machines to simulate human behaviour, like learning and reasoning, problem solving, pattern recognition.
&nbsp;

**Training Data** : The data is used to teach model patterns and relationships during learning.
&nbsp;

**Typosquatting** : Typosquatting is when an attacker registers or uses a domain name that's almost identical to a legitimate one, with just one or two letters changed.
&nbsp;

---

This Room :- [hLLM Alone](https://tryhackme.com/room/llmfundamentals-aoc2026-2plxn2049t)
