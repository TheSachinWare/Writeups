# Last Cookie Standing

Help McSkidy find a race condition causing duplicate investigation tokens.  

&nbsp;

## Solution :-  
&nbsp;

## Answers :-  

Q.1] What type of vulnerability can happen when multiple requests interact with the same resource at nearly the same time ?   
--> `Race Condition`.    

Q.2] What makes a race condition possible when several requests reach the same resource before the backend updates its state ?    
--> `Timing`.    

Q.3] How many investigation tokens should one report generate ?    
--> `One`.   

Q.4] What HTTP method is used to issue the token ?  
--> `POST`.   

Q.5] Is the AI classifier the root cause of this vulnerability (yea/nay) ?    
--> `Nay`.  

Q.6] What flag is revealed after you generate multiple investigation tokens for the same report ?  
-->
```text
THM{one_token_too_many}
```  
&nbsp;

## Notes :-  
**Race Condition** :  
Where concurrent requests can pass the same validation before the system updates its state, allowing an operation intended to occur once to execute multiple times.   
This is the basic idea behind a race condition : multiple requests interact with the same resource before the application finishes updating its state. 
In a web application, this often involves checking whether an action is allowed, acting, and then recording the state change. Each step may appear correct in isolation, 
but the timing between them can allow an action that should happen only once to occur multiple times.  
&nbsp;

**How Do We Fix It ?** :   
Preventing this race condition requires the backend to enforce the token-generation rule safely, even when multiple requests arrive simultaneously.
Common mitigations include:  

- **Atomic operations** : Handle validation and state changes as a single indivisible operation, preventing other requests from interfering between these steps.
- **Database locking** : Coordinate concurrent access to prevent multiple requests from processing the same report simultaneously.
- **Transactions and uniqueness constraints** : Maintain consistent database records and enforce the one-token-per-report rule.
- **Idempotency controls** : Ensure that repeated requests for the same logical operation do not generate additional tokens.

Regardless of the mitigation used, the backend must guarantee that only one investigation token can be issued per report, even under concurrent requests.  

---

This Room :- [Last Cookie Standing](https://tryhackme.com/room/raceconditions-aoc2026-k7m4qz9x2p)
