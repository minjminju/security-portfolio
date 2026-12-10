# Insecure Direct Object References — Changing a Reference to Reach Someone Else's Object

## Summary

An access control lab from PortSwigger's Web Security Academy (Apprentice):
*Insecure direct object references.* The vulnerability is an **IDOR**, resulting
in a data leak.

Logged in as a regular user (`wiener`), I used the live chat and downloaded my own
chat transcript. In Burp I saw it was served from a static, numbered path. When I
changed my file number, I ended up receiving someone else's transcript — a third
party's object. That transcript contained the other user's password, which they
had typed into the support chat, so I logged into their account.

The essence: changing a reference (a file number) crossed the **"whose object"**
boundary and reached another user's data.

## Scope & ethics

Performed only against PortSwigger's Web Security Academy, an explicitly
authorized practice lab. Nothing was pointed at any system I do not own or am not
permitted to test. (See the repository README for the full scope statement.) Lab
instances are per-session and short-lived; only methodology and lessons are kept
here, in my own words. Leaked secrets are shown as `<redacted>`.

## Finding the flaw

Logged in as `wiener`, I opened the live chat, sent a message, and clicked **View
transcript**. In Burp's HTTP history the download was:

```
GET /download-transcript/2.txt
```

A static file, named with a plain sequential number. That number is a **direct
object reference** — and nothing stops me from changing it.

## The exploit

I sent the request to Repeater and changed the number:

```
GET /download-transcript/2.txt   →   GET /download-transcript/1.txt
```

`1.txt` returned a **different user's** transcript. In it, that user had told the
support agent their password in plain text:

```
You: Ok so my password is <redacted>. Is that right?
Hal Pline: Yes it is!
```

The target account for this lab is `carlos` (named in the lab's goal, not in the
transcript — the transcript only leaked the password). I logged out, logged in as
`carlos` with that password, and solved the lab.

## Root cause and fix

**Root cause.** Transcripts are stored and served by a predictable, sequential
reference with **no access control check** — the server never verifies that the
requested file belongs to the logged-in user. Any authenticated user can read any
transcript by changing the number.

**Fix.** Enforce an authorization check on every object reference: confirm the
transcript belongs to the current user before serving it. Unpredictable
identifiers (UUIDs) help, but they are secondary — the real fix is the ownership
check, not hiding the number.

## The pattern

Same A01 backbone as the last lab (mass assignment), seen from the other side:

- **Mass assignment** (lab 07) = *which field of my own object* I can change.
- **IDOR** (this lab) = *whose object* I can reach.

Here I changed a reference and landed in someone else's object. If changing an id,
a parameter, or a filename lets me touch data that isn't mine, the server is
trusting a reference it never checks.

## What I learned

1. **IDOR is the "whose object" boundary.** Changing a predictable reference
   reached a third party's transcript. That is the whole bug.
2. **A leaked password ≠ a leaked username.** The transcript gave the password;
   the username (`carlos`) came from the lab goal. In a real engagement the
   username isn't handed over — you enumerate it.
3. **When Repeater acts strange, suspect the session.** My first attempt at
   `1.txt` returned "No transcript" — a stale request/cookie. Re-grabbing a fresh
   authenticated request made it work on the first try. A practical Burp lesson,
   not a flaw in the method.

---
*Target: PortSwigger Web Security Academy (authorized practice lab). Every step
was performed and documented by hand, in my own words. Lab instances are
per-session; only methodology and lessons remain.*
