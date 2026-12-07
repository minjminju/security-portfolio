# IDOR — User ID Controlled by a Request Parameter (Reading Another User's Data)

## Summary

My second access control lab of the day, from PortSwigger's Web Security Academy
(Apprentice): *User ID controlled by request parameter.* This is an **IDOR**
(Insecure Direct Object Reference). Logged in as a normal, low-privileged user
(`wiener`), I read another user's API key (`carlos`) simply by changing the user
ID in the request. I never became `carlos` — I stayed `wiener` — but the server
handed me his data anyway.

Where my previous lab was **vertical** privilege escalation (a normal user
climbing up to admin), this one is **horizontal**: same privilege level, reaching
*sideways* into another user's account.

## Scope & ethics

Performed only against PortSwigger's Web Security Academy, an explicitly
authorized practice lab. Nothing was pointed at any system I do not own or am not
permitted to test. (See the repository README for the full scope statement.) Lab
instances are per-session and short-lived; only methodology and lessons are kept
here, in my own words.

## The target

A shopping site where each logged-in user has an account page. The goal is to
obtain the API key belonging to the user `carlos` and submit it. When I log in as
`wiener` and open **My account**, the page shows *my* details, including my own API
key. The request that loads it is:

```
GET /my-account?id=wiener
```

The account to display is chosen by the `id` parameter in the URL — and that `id`
is something I control.

## The exploit

The whole attack is one change. I took my own account request and swapped the
`id`:

```
GET /my-account?id=wiener   →   GET /my-account?id=carlos
```

The server returned **carlos's** account page, including his API key:

```
Your username is: carlos
Your API Key is: <carlos's key>
```

I kept my own `wiener` session cookie the entire time — I did **not** log in as
carlos. I just asked for his record, and the server gave it to me. I submitted the
key and the lab was solved.

**A note on where the value lives (and when I need Burp).** My previous lab hid the
tampered value in a *cookie*, so I needed Burp to reach it. Here the value is the
`id` in the *URL*, so I could have changed it straight in the browser's address
bar. I did it in Burp Repeater anyway (`Send to Repeater` → edit `id` → `Send`) to
keep building the habit, but the rule held: **URL parameters I can edit in the
address bar; cookies, headers and POST bodies need a proxy like Burp.**

## Root cause and fix

**Root cause.** The server uses the `id` I send to fetch an account, without
checking that the account actually belongs to me. It trusts a client-supplied
reference to an object and returns that object with no ownership check.

Importantly, this is **not** an authentication problem — I *was* properly logged
in. It is an **authorization** problem: being logged in (who I am) is a different
question from being allowed to see a specific record (what I may access). The
server answered the first question and skipped the second.

It is also **not** SQL injection. I injected nothing; the query was never broken.
I simply passed a different, perfectly valid `id`, and the missing check did the
rest. Different mechanism, different fix.

**Fix.** On every request, the server must verify **ownership**: confirm the
requested `id` matches the logged-in user (or that this user is otherwise
authorized for that object), and refuse it if not. The decision has to be made
server-side from the session — never from the `id` in the URL.

## The pattern

Two labs, one backbone — **authentication vs authorization**:

- **Vertical** (previous lab): same identity, *more power*. A normal user forges a
  role value and becomes admin.
- **Horizontal** (this lab, IDOR): same power, *another user's data*. A normal user
  changes an object ID and reads someone else's record.

Both are the same missing idea: the server trusted a value I send to make an
access decision, instead of checking for itself. The smell I am carrying forward:

> If changing an ID or a parameter I send lets me reach data that is not mine,
> suspect a missing ownership / authorization check.

## What I learned

1. **Authentication is not authorization.** I keep mixing these up, so here is the
   hook that finally stuck: authentication is showing my ID at the *door* ("are you
   really wiener?" — yes); authorization is whether my ticket lets me into *that
   room* ("is wiener allowed to see carlos's data?" — no). I passed the door; the
   server forgot to check the room.
2. **IDOR is not injection.** I did not break a query or inject code. I used the app
   normally with a different valid ID, and the server failed to check I was allowed
   it. The fix is an ownership check, not parameterization.
3. **Hands-on is what makes it real.** I could have read "change the ID to see
   another user's data" a hundred times and it would stay theory. Changing
   `id=wiener` to `id=carlos` and watching his API key appear turned it into
   something I actually understand — and will remember.

This is an Apprentice lab and the attack was a single edit. I keep it because it is
the clearest example of the horizontal half of access control, the specialty I am
building toward, and because the API key it exposed is a real reminder of why
authorization checks matter on every object, every request.

---
*Target: PortSwigger Web Security Academy (authorized practice lab). Every step
was performed and documented by hand, in my own words. Lab instances are
per-session; only methodology and lessons remain.*
