# URL-Based Access Control Can Be Circumvented — When the Front-End and Back-End Disagree

## Summary

An access control lab from PortSwigger's Web Security Academy (Apprentice):
*URL-based access control can be circumvented.* The vulnerability is a **broken
access control** caused by a mismatch between the front-end and the back-end over
which URL a request is actually for.

Requesting `/admin` directly is blocked at the front-end (403). But the back-end
trusts an attacker-supplied header, `X-Original-URL`, to decide which path to
serve. By requesting an allowed path (`/`) while putting `/admin` in that header,
I reached the admin panel the front-end was supposed to protect — and from there
deleted the target user `carlos`.

The essence: this is a **vertical** access-control failure (reaching an admin-only
function as a non-admin), and it works because the layer that **enforces** access
(front-end, by path) and the layer that **routes** the request (back-end, by
header) look at two different things.

## Scope & ethics

Performed only against PortSwigger's Web Security Academy, an explicitly
authorized practice lab. Nothing was pointed at any system I do not own or am not
permitted to test. (See the repository README for the full scope statement.) Lab
instances are per-session and short-lived; only methodology and lessons are kept
here, in my own words.

## Finding the flaw

In Burp Repeater I requested the admin path directly:

```
GET /admin
→ HTTP/2 403 Forbidden
  "Access denied"
```

Blocked. The front-end makes its decision on the **request path**, and `/admin`
is on its block list. So instead of attacking the path, I looked for a way to make
the back-end serve `/admin` while the front-end sees something allowed.

## The exploit

**Step 1 — reach the admin panel.** Request an allowed path, and smuggle the real
target in the `X-Original-URL` header:

```
GET / HTTP/2
Host: <lab-host>
X-Original-URL: /admin
→ HTTP/2 200 OK   (the admin "Users" panel, with delete links)
```

The front-end saw path `/` (allowed) and let it through; the back-end ignored the
real path and trusted the header, serving `/admin`. The response listed the users
and their delete links, e.g. `/admin/delete?username=carlos`.

**Step 2 — delete the target user.** Same trick on the delete endpoint, with one
detail that matters: `X-Original-URL` overrides the **path only**, not the query
string. So the path goes in the header and the query stays on the real request
line:

```
GET /?username=carlos HTTP/2
Host: <lab-host>
X-Original-URL: /admin/delete
→ HTTP/2 302 Found
  Location: /admin
```

The 302 back to `/admin` is the delete succeeding. `carlos` was removed and the
lab was solved.

## Root cause and fix

**Root cause.** Access control was enforced in the wrong place and on the wrong
input. The front-end made the security decision based on the URL path, while the
back-end routed the request based on a header (`X-Original-URL`) that the client
fully controls. The two layers disagreed about "which URL is this request for?",
and the attacker lived in that gap.

**Fix.**
- **Never make access-control decisions on untrusted input.** A client-supplied
  header is not a trustworthy statement of what the user is allowed to reach.
- **Authorize at the layer that actually serves the resource.** The back-end that
  produces the admin page must itself check "is this user an admin?" — it cannot
  assume a front-end filter already did.
- Don't rely on URL/path matching alone for access control; enforce it on the
  actual identity and role of the request.

## The pattern

Three access-control labs in a row, same A01 family, three distinct shapes:

- **08 — IDOR (sequential id):** change a number, reach another user's object.
- **09 — IDOR (unguessable id):** the GUID leaked in the blog, so "unguessable"
  gave no protection.
- **10 — this lab (URL-based bypass):** not IDOR. A **vertical** escalation —
  reach an admin-only function by making the front-end and back-end disagree on
  the request URL.

08 and 09 were "whose object can I reach?" (horizontal). This one is "what
privileged action can I perform?" (vertical). Different direction, same root
family: the server trusting something it should have checked.

## What I learned

1. **Access control has to live where the resource is served.** A front-end path
   filter is not access control if the back-end can be told a different path. The
   check belongs on the thing that actually hands over the data.
2. **Client-controlled headers are untrusted input.** `X-Original-URL` /
   `X-Rewrite-URL` are attacker-settable. Any security decision that trusts them
   is already broken.
3. **authN vs authZ, again.** I had a valid session, so authentication was never
   the issue. The failure was authorization — a non-admin performing an admin-only
   action. Test still holds: *"was I logged in?"* Yes → the bug is on the authZ
   side.
4. **Honesty check applied.** I followed the steps before I understood them, caught
   that gap myself, and only wrote this up once I could explain *why* the header
   bypass works from memory.

---
*Target: PortSwigger Web Security Academy (authorized practice lab). Every step
was performed and documented by hand, in my own words. Lab instances are
per-session; only methodology and lessons remain.*
