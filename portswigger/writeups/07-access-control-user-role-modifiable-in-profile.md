# User Role Modifiable in User Profile — Changing a Field of My Own Object

## Summary

An access control lab from PortSwigger's Web Security Academy (Apprentice):
*User role can be modified in user profile.* The vulnerability is a **mass
assignment** flaw.

Logged in as a regular user (`wiener`), I used Burp to inspect the request that
changes my email address. The response leaked a `roleid` field. When I added
`roleid` to the request body and sent the admin value, my account was promoted to
administrator. I then reached `/admin` and deleted `carlos`.

The essence: the boundary for **which fields of my own object I am allowed to
change** was not enforced.

## Scope & ethics

Performed only against PortSwigger's Web Security Academy, an explicitly
authorized practice lab. Nothing was pointed at any system I do not own or am not
permitted to test. (See the repository README for the full scope statement.) Lab
instances are per-session and short-lived; only methodology and lessons are kept
here, in my own words. Any leaked secrets below are shown as `<redacted>`.

## Finding the flaw

Logged in as `wiener`, I submitted the email-change form and inspected the request
in Burp. The interesting part was the **response**: it returned more than my
username and email.

```json
{
  "username": "wiener",
  "email": "...",
  "apikey": "<redacted>",
  "roleid": 1
}
```

Two things that should not have been there: an API key, and a `roleid` — the
number the server uses to decide whether I am an admin or a regular user. The
response told me the field exists and that `1` is a regular user. That is the hint.

## The exploit

The response only *showed* me `roleid`. The server acts on what I **send**, so the
attack is on the request, not the response. I added `roleid` to the update request
body and set the admin value:

```json
{ "email": "...", "roleid": 2 }
```

Sent it. The server assigned both fields, so my own `roleid` became `2`. `/admin`
now opened, and I deleted `carlos`. Lab solved.

## Root cause and fix

**Root cause.** The server assigned every field in the request. It did not check
which fields the user was allowed to change, so a regular user could set a
forbidden field on their own account — `roleid`.

**Fix.** Assign only the fields that are meant to be editable — here, just
`email` — and ignore everything else. (Redacting `roleid` and the API key from the
response is secondary hardening; it hides the hint but does not close the hole.)

## The pattern

Lab 04 let the client decide its own privilege with a forged cookie
(`Admin=true`). This one lets the client add a field it was never meant to set.
Different mechanism, same A01 backbone: **the client gets to influence its own
authorization.**

## What I learned

IDOR is about *whose* object you reach — manipulating a reference to touch another
user's data (usually horizontal escalation). Mass assignment is about *which field
of your own* object you change — adding a forbidden field to a property you should
not control. Here that field was `roleid`, which gave vertical escalation to admin.

The line I am keeping: if I can change a property of my own object that I was never
meant to control, the server trusted input it should have filtered.

---
*Target: PortSwigger Web Security Academy (authorized practice lab). Every step
was performed and documented by hand, in my own words. Lab instances are
per-session; only methodology and lessons remain.*
