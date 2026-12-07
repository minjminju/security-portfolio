# Unprotected Admin Functionality — A Door With No Lock

## Summary

My first access control lab from PortSwigger's Web Security Academy (Apprentice):
*Unprotected admin functionality.* The site has an admin panel that can delete
users. It is "hidden" only by having a secret URL — there is no check that the
person visiting is actually an admin. I found the URL and deleted the target user.

This is a different kind of bug from SQL injection. Nothing is injected and no
query is broken. The flaw is simpler and, to me, scarier: a powerful function
that never asks *"are you allowed to do this?"*

## Scope & ethics

Performed only against PortSwigger's Web Security Academy, an explicitly
authorized practice lab. Nothing was pointed at any system I do not own or am not
permitted to test. (See the repository README for the full scope statement.) Lab
instances are per-session and short-lived; only methodology and lessons are kept
here, in my own words.

## The target

A normal shopping site. Somewhere on it there is an admin panel that lists users
and can delete them — but it is not linked anywhere on the page. The goal of the
lab is to reach that panel and delete the user `carlos`.

## Finding the door — recon

Admin paths are sometimes leaked in files that are not meant for humans. I checked
`robots.txt` by adding it to the site URL:

```
https://<lab-id>.web-security-academy.net/robots.txt
```

It contained:

```
User-agent: *
Disallow: /administrator-panel
```

`robots.txt` is supposed to tell search engines which paths *not* to index — but
by listing `Disallow: /administrator-panel`, it hands an attacker the secret path.
That is the recon win: I now know where the door is.

## The exploit

I changed the URL to the disclosed path:

```
https://<lab-id>.web-security-academy.net/administrator-panel
```

The admin panel loaded. No login, no "are you an admin?" check, nothing — I was
just *in it*, looking at the user list. I clicked **Delete** next to `carlos`.
Lab solved.

The moment worth remembering: I was standing in an admin-only function and the
application never once checked whether I was an admin.

## Root cause and fix

**Root cause.** The admin panel has **no authorization check**. Anyone who knows
(or guesses) the URL can use it. `robots.txt` only *revealed* the path — it is not
the bug. Even with no `robots.txt` at all, guessing `/admin` or
`/administrator-panel` would still get in. The real flaw is relying on the URL
being secret, which is **security by obscurity**, not access control.

A good test: *if the developer deleted the `Disallow` line from `robots.txt`,
would this be fixed?* No. The door would still be unlocked; it would just be
slightly harder to find. That proves `robots.txt` is the supporting detail, not
the root cause.

**Fix.** Enforce authorization **on the server, for the function itself**: before
the admin panel does anything, check that the logged-in user actually has the
admin role, and reject everyone else (e.g. 403). Hiding the URL is not a lock.
Access control has to be an actual check, applied every time, on the server side.

## The pattern

SQL injection was about the boundary between *data* and *code*. Access control is
a different backbone: the gap between **authentication** (who you are) and
**authorization** (what you are allowed to do). Here authentication was not even
required, and authorization was missing entirely.

The smell I am taking to the next labs — and to my specialty:

> If changing a **URL or an ID** lets me reach something I should not, suspect a
> missing authorization check.

That is the same family as IDOR (Insecure Direct Object Reference), where the
"URL" becomes an object ID — change `?id=123` to `?id=124` and you reach someone
else's data. Same missing check, different door.

## What I learned

1. **Obscurity is not access control.** A secret URL is not a lock. The function
   itself has to verify permission on the server, every time.
2. **Separate the recon from the root cause.** `robots.txt` found the door;
   the missing authorization check is why the door opened. Mixing those up was my
   first mistake, and seeing the difference is the real lesson.
3. **Authentication vs authorization is the whole game here.** Being logged in (or
   not) is a separate question from being *allowed* to do a specific action. This
   is the lane I want to go deep in — access control, IDOR, and logic.

This is an easy Apprentice lab. I keep it because it is the entry point to the area
I am choosing as my specialty, and because the core question — *"did anything
check that I was allowed to do this?"* — scales to every access-control bug after
it.

---
*Target: PortSwigger Web Security Academy (authorized practice lab). Every step
was performed and documented by hand, in my own words. Lab instances are
per-session; only methodology and lessons remain.*
