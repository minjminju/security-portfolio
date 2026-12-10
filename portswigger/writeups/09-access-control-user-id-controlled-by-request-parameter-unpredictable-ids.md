# User ID Controlled by Request Parameter — When an "Unguessable" ID Leaks

## Summary

An access control lab from PortSwigger's Web Security Academy (Apprentice):
*User ID controlled by request parameter, with unpredictable user IDs.* The
vulnerability is an **IDOR**, resulting in a data leak.

Logged in as a regular user (`wiener`), I noticed the account page is selected by
an `id` parameter — but this time `id` is an unguessable **GUID**, not a plain
number, so I can't just increment it. The twist: the blog leaks each author's
user ID in its HTML. I found `carlos`'s GUID in one of his posts, pasted it into
my own account request, and received `carlos`'s account page — including his API
key, which solved the lab.

The essence: I was already **authenticated** (logged in as `wiener`). What was
missing was **authorization** — the server never checked that the requested `id`
actually belonged to me.

## Scope & ethics

Performed only against PortSwigger's Web Security Academy, an explicitly
authorized practice lab. Nothing was pointed at any system I do not own or am not
permitted to test. (See the repository README for the full scope statement.) Lab
instances are per-session and short-lived; only methodology and lessons are kept
here, in my own words. Leaked secrets are shown as `<redacted>`.

## Finding the flaw

Logged in as `wiener`, I opened **My account** and watched the request in Burp.
The account page is chosen by a parameter:

```
GET /my-account?id=<my own GUID>
```

Unlike the previous lab, `id` is a random GUID — guessing another user's value is
not realistic. So instead of guessing, I went looking for where another user's ID
might be **exposed**.

Reconnaissance first: I read through the blog, opened posts, checked comments, and
watched the requests in Burp. The author's user ID is leaked right in the blog
post HTML:

```html
<span id=blog-author>
  <a href='/blogs?userId=23f1e71f-...-221b921722be'>carlos</a>
</span>
```

The "unguessable" ID doesn't need to be guessed — the site hands it out.

## The exploit

I copied `carlos`'s GUID from his post, sent my own account request to Repeater,
and swapped the `id`:

```
GET /my-account?id=<my own GUID>   →   GET /my-account?id=<carlos's GUID>
```

The response was `carlos`'s account page, API key included:

```
API key: <redacted>
```

I submitted the key and solved the lab.

## Root cause and fix

**Root cause.** Two mistakes stacked:

1. **Information disclosure** — the blog exposes each author's user ID in the page.
2. **Missing authorization** — `/my-account?id=` serves whichever account the `id`
   points at, without checking that the `id` belongs to the logged-in session.

Mistake 2 is the real bug. I was authenticated the whole time; the server just
never asked "is this `id` yours?". Making the ID random only hides it — and here it
wasn't even hidden.

**Fix.** Derive the account from the session, not from a client-supplied `id`
(serve `/my-account` for whoever is logged in). If an `id` must be accepted,
authorize it: confirm it matches the current user before returning anything. Stop
leaking user IDs in public pages as a secondary hardening step — but secrecy of
the ID is not the control.

## The pattern

Same "whose object" boundary as the last IDOR lab (08), with the lesson sharpened:

- Lab 08: the reference was a **sequential number** — change it, reach another
  object.
- This lab: the reference was an **unguessable GUID** — and it *still* fell,
  because the ID leaked elsewhere and the server never authorized it.

The takeaway: **an unpredictable identifier is not an access control.** If the only
thing protecting an object is that its ID is hard to guess, it isn't protected.

## What I learned

1. **authN vs authZ, pinned down.** I was logged in (authentication = OK). The
   hole was authorization — no ownership check on `id`. Test: *"was I logged in?"*
   If yes, the bug is on the authZ side. IDOR is always this.
2. **"Unguessable" is not "protected."** Randomizing an ID is secrecy, not access
   control. A leaked GUID is as good as a sequential one.
3. **Recon finds what guessing can't.** I couldn't guess the GUID, but the blog
   handed it over. Reading the app's own public content (posts, comments, HTML
   source) is where leaked references turn up.

---
*Target: PortSwigger Web Security Academy (authorized practice lab). Every step
was performed and documented by hand, in my own words. Lab instances are
per-session; only methodology and lessons remain.*
