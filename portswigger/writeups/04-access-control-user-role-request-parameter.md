# User Role Controlled by a Request Parameter — Letting the Client Decide Its Own Privilege

## Summary

My first access control lab solved with Burp Suite, from PortSwigger's Web
Security Academy (Apprentice): *User role controlled by request parameter.* I was
logged in as a normal, non-admin user (`wiener`). The admin panel decided whether
I was an administrator by reading a cookie — `Admin=false` — that my own browser
sends. I changed it to `Admin=true`, the admin panel opened, and I deleted the
target user `carlos`.

This was also my first real use of Burp Suite, so half of what I took away was the
tool and half was the idea. The idea is the one I keep: **the server let the client
decide its own privilege.**

## Scope & ethics

Performed only against PortSwigger's Web Security Academy, an explicitly
authorized practice lab. Nothing was pointed at any system I do not own or am not
permitted to test. (See the repository README for the full scope statement.) Lab
instances are per-session and short-lived; only methodology and lessons are kept
here, in my own words.

## The target

A normal shopping site. There is an admin panel at `/admin` that lists users and
can delete them. Visiting it as `wiener` returns:

> Admin interface only available if logged in as an administrator

So the server is making a decision — *"are you an administrator?"* — and the whole
lab is about **what** it uses to decide. The goal is to reach the panel and delete
the user `carlos`.

## First time with Burp — the three moves

This was my first real Burp session. Stripped down, I only needed three things,
and they turned out to be the core of the whole tool:

- **Proxy > HTTP history** — every request my browser sent, listed. This is where
  I *see* what actually goes over the wire.
- **Send to Repeater** — take one interesting request and move it to a workbench
  where I can change it.
- **Edit and Send (Repeater)** — change any part of the request and resend it, as
  many times as I want.

One thing I got wrong at first and want to write down: I kept calling what Burp
showed me "the code." It is not the server's code. It is *my own request* — the
message my browser sends to the server. Burp lets me rewrite that message. That
single correction changed how I think about the whole tool.

## Finding the flaw

Logged in as `wiener`, I browsed to `/admin` and got the "administrator only"
message (a `401` in Burp's HTTP history). Then I looked at my own requests in HTTP
history and read the cookies I was sending. One of them stood out:

```
Cookie: Admin=false; session=...
```

There it was. The server decides whether I am an admin by reading a value that
*I* send — and right now I am politely telling it `Admin=false`. If the server
trusts that, it will also trust `Admin=true`.

## The exploit

I sent the `GET /admin` request to Repeater and changed the cookie:

```
Cookie: Admin=false   →   Cookie: Admin=true
```

The response went from **401 Unauthorized** to **200 OK**, and the admin panel's
HTML came back. That status change, from one flipped value, is the whole
vulnerability on a single screen. Inside the panel I found the delete links:

```
<a href="/admin/delete?username=carlos">Delete</a>
```

So I changed the Repeater request line to hit that path, keeping `Admin=true`:

```
GET /admin/delete?username=carlos HTTP/2
Cookie: Admin=true; session=...
```

Send. **302 Found**, `Location: /admin` — the delete went through and the server
redirected me back to the panel. `carlos` was gone. Lab solved.

**Why Repeater and not just clicking Delete in the browser?** Because the browser
sends `Admin=false`. The delete only works while `Admin=true` is on the request,
so I had to carry the forged value on the delete request too — which is exactly
what Repeater let me do.

## Root cause and fix

**Root cause.** The server based an **authorization** decision on client-controlled
input. My role (admin or not) was carried in a cookie, and a cookie is something I
fully control, so I can forge it. The server trusted what I said about myself
instead of checking for itself.

**Fix.** The server has to decide the role on its own side, from something the
client cannot change — look up the user's role in the server-side session or
database, and never trust a role value sent in the request. Then setting
`Admin=true` in my cookie does nothing, because the server is not reading it to
make the decision.

A short way to say it: the fix is not to hide the cookie or block tampering — it
is to stop *asking the client* what role it should have.

## The pattern

My first two labs (SQL injection) were about the boundary between *data* and
*code*. This one is a different backbone, the one I am choosing as my specialty:
the gap between **authentication** (who you are) and **authorization** (what you
are allowed to do). Here authentication was fine — I really was logged in as
`wiener` — but authorization was broken, because the "are you allowed?" decision
was handed to me.

The smell I am carrying forward:

> If changing a value I send — a cookie, a parameter, an ID — changes what I am
> allowed to do, the server is trusting input it should not trust.

That is the same family as the "Unprotected admin functionality" lab (a missing
check) and points straight at IDOR next, where the forged value becomes someone
else's object ID.

## What I learned

1. **The client was allowed to decide its own privilege.** That is the entire bug.
   `Admin=false → Admin=true` worked because the server read a security decision
   off something I control.
2. **Burp edits my request, not the server's code.** Getting that straight — HTTP
   history to *see*, Repeater to *change and resend* — is the mental model that
   makes the tool make sense. First real Burp session, and these three moves are
   now muscle memory.
3. **Authentication is not authorization.** Being logged in (who I am) is a
   separate question from being allowed to do an action (what I can do). This is
   the lane I want to go deep in — access control, IDOR, and logic.

I got the *mechanics* before I got the *why* on this one — I could flip the value
and solve it before I could explain it. Writing it out is what closed that gap,
and closing that gap is the part worth keeping.

---
*Target: PortSwigger Web Security Academy (authorized practice lab). Every step
was performed and documented by hand, in my own words. Lab instances are
per-session; only methodology and lessons remain.*
