# IDOR + Password Disclosure — Chaining Two Flaws into Account Takeover

## Summary

An access control lab from PortSwigger's Web Security Academy (Apprentice): *User
ID controlled by request parameter with password disclosure.* This one is two
vulnerabilities chained. Logged in as a normal user (`wiener`), I used an **IDOR**
to view the administrator's account page, and that page **leaked the
administrator's password** in the HTML. I logged in as the administrator with that
password and deleted `carlos`.

Two medium-ish flaws, chained, become a full admin account takeover — which is the
point of the lab for me, and the thing worth taking to an interview.

## Scope & ethics

Performed only against PortSwigger's Web Security Academy, an explicitly
authorized practice lab. Nothing was pointed at any system I do not own or am not
permitted to test. (See the repository README for the full scope statement.) Lab
instances are per-session and short-lived; only methodology and lessons are kept
here, in my own words.

## The target

A shopping site where each logged-in user has an account page, loaded by an `id`
parameter: `GET /my-account?id=wiener`. The goal is to retrieve the
administrator's password, log in as the administrator, and delete `carlos`.

## A false start (worth keeping)

My first instinct was wrong, and I want to record it because the correction is the
real lesson. I tried to *change* the administrator's password — I crafted a
`change-password` request and fiddled with the `id`. It failed, and it should have:
there is no "change someone's password without permission" flaw here.

The verb was wrong. This lab is **disclosure**, not **change** — the password is
already sitting in the page; I only have to *read* it. Once I stopped trying to
write and started reading, it fell open.

## The exploit

**Flaw 1 — IDOR.** I took my own account request and changed the `id`:

```
GET /my-account?id=wiener   →   GET /my-account?id=administrator
```

The server returned the **administrator's** account page. I was still logged in as
`wiener` the whole time — I did not authenticate as the admin; the server just
failed to check that this page was mine to see.

**Flaw 2 — password disclosure.** I searched the response HTML for `password` and
found this in the change-password form:

```html
<input required type="password" name="password" value='<administrator's password>'/>
```

The password was sitting in the `value` attribute in plaintext. In a browser the
field shows dots, but that masking is purely cosmetic — the real value is right
there in the HTML the server sent.

**Chain.** IDOR got me onto the administrator's page; the disclosure handed me the
administrator's password off that page. I logged in as the administrator with it
(in the browser) and deleted `carlos`. Lab solved.

## Impact

This is not just "delete carlos." Chained, it is a **full admin account takeover**,
and it hits all three:

- **Confidentiality** — the administrator's password, and everything the admin can
  see, is exposed.
- **Integrity** — I can modify and delete data (I deleted `carlos`).
- **Availability** — once in, I could change the password and lock the real
  administrator out, and keep the account for myself (persistence).

Two findings that might each be rated medium alone become critical when they
chain. Assessing that — not just finding the bug — is the part that turns a lab
solve into a real finding.

## Root cause and fix

**Flaw 1 (IDOR).** The server fetches the account named by the `id` I send without
checking that it belongs to me. This is an **authorization** failure (not
authentication — I was correctly logged in as `wiener`; the server just never asked
whether `wiener` may view the admin's page).
*Fix:* check authorization (ownership) on **every** request — confirm the requested
`id` matches the logged-in user, and reject it otherwise.

**Flaw 2 (password disclosure).** The server sends the password to the client at
all. A password should be hashed server-side and never rendered into a response;
the change-password form should never be pre-filled with the current password.
*Fix:* never include the password in any response.

## The pattern

Two ideas I am taking forward:

1. **Chaining.** Low- and medium-severity flaws are not always small. An IDOR that
   only "shows another user's page" is dangerous when that page *also* leaks a
   secret. The question is always: *what does this flaw unlock when combined with
   the next one?*
2. **Authentication vs authorization.** Authentication is proving *who you are*
   (logging in). Authorization is whether you are allowed *this specific thing*.
   Here authentication was fine the whole time; every flaw was authorization. My
   test now: *was I logged in? If yes and I still reached something I shouldn't,
   it's an authorization gap.* Like a hotel keycard — check-in proves who I am; the
   door's lock is supposed to check whether my card opens *that* room.

And the verb lesson from my false start: **read vs change.** A disclosure bug is
read; don't assume every account-takeover needs you to write something.

## What I learned

1. **Masking is cosmetic; the data is in the response.** `type="password"` makes
   the browser draw dots. It does nothing to the bytes the server already sent.
   Never trust the rendered view — read what actually came back.
2. **Separate the vulnerability from its impact.** The flaw is the missing check
   and the leaked secret. The impact is full takeover (read, modify, lock out). A
   junior who can state both — "here's the bug, here's what it lets an attacker
   do" — sounds different from one who just says "it worked."
3. **Authorization is the backbone of my specialty.** Every access-control lab so
   far has been an authorization gap wearing a different disguise. Naming it the
   same way every time is how it stops being slippery.

This is an Apprentice lab, but it is the first one where two flaws had to chain,
and where the impact was worth writing down on its own. That is why I keep it.

---
*Target: PortSwigger Web Security Academy (authorized practice lab). Every step
was performed and documented by hand, in my own words. Lab instances are
per-session; only methodology and lessons remain.*
