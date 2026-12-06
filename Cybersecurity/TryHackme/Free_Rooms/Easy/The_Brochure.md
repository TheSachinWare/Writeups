# The Brochure

The brochure's hero photo has an AI fingerprint. Follow the account that posted it, and the trail doesn't end at the hotel; it ends at someone the hotel never mentioned.

&nbsp;

## Solution :-

1. Read the provided information and downloaded the task files.

2. Checked the Instagram account and found two posts, but nothing useful.

3. Checked the following list and found one account: `veratheconcierge`.

4. Found the following hash in the posts of that account :

```text
VEhNe1YzckBzX2FDQzB1bnRfaDRzX2IzM25fZjB1bmQhfQ==
```

5. The hash was **Base64-encoded**. Decoded it using [CyberChef](https://gchq.github.io/CyberChef/) and retrieved the flag.
```text
THM{V3r@s_aCC0unt_h4s_b33n_f0und!}
```

&nbsp;

## Notes :-

**How Base64 looks :-** 
Base64 strings often contain letters (A–Z, a–z), numbers (0–9), and sometimes + or /. They may end with one or two = padding characters. Your string ending in == is a common clue, though not proof by itself.

---

This Room :- [The Brochure](https://tryhackme.com/room/hh-thebrochure-081f3e36)
