# SQL Injection in a WHERE Clause — When Input Crosses from Data into Code

## Summary

My first SQL injection lab from PortSwigger's Web Security Academy (Apprentice):
*SQL injection vulnerability in the WHERE clause allowing retrieval of hidden
data.* The shop hides its unreleased products behind a condition in a database
query. I made the hidden products appear by breaking out of that query.

The one idea I keep from this lab: the application builds its database query by
pasting my input into a quoted string, so a single quote lets my input stop
being *data* (a product name) and start being *code* (SQL the database runs).
Injection is not a bag of payloads — it is one boundary, between data and code,
and that same boundary is the backbone of command injection and XSS too.

## Scope & ethics

Performed only against PortSwigger's Web Security Academy, an explicitly
authorized practice lab. Nothing was pointed at any system I do not own or am
not permitted to test. (See the repository README for the full scope statement.)
Lab instances are per-session and short-lived; only methodology and lessons are
kept here, in my own words.

## The target

An e-commerce shop filters products by category. Clicking a category sends:

```
GET /filter?category=Gifts
```

Behind the scenes, the server asks the database for the matching products and
adds a condition so that only *released* products are shown. The query it builds
looks like this:

```sql
SELECT * FROM products WHERE category = 'Gifts' AND released = 1
```

The `AND released = 1` part is a gate: it hides unreleased products from the
page. The goal of the lab is to make the shop display those hidden products.

## Breaking out — from data into code

**The fence.** My input lands *inside* the quotes the server wraps around it:
`category = '[my input]'`. Inside those quotes my text is just data — a product
name. The quotes are a fence that says "treat everything in here as content."

**First blade — the quote.** Supplying a single quote `'` closes that string
early. Everything after it is no longer inside the fence, so the database reads
it as SQL *code*, not as a product name. This crossing — data into code — is the
injection itself.

**Second blade — what I do once I am writing code.** Two small moves:

- `OR 1=1` — a condition that is always true, so the `WHERE` filter matches
  every row instead of one category.
- `-- -` — a comment that discards the rest of the original query, including the
  `released = 1` gate.

## The exploit

Payload placed in the `category` parameter:

```
' OR 1=1-- -
```

The query the server ends up running:

```sql
SELECT * FROM products WHERE category = '' OR 1=1 -- [rest ignored]
```

Because `1=1` is always true, the `WHERE` clause now matches **every** product —
released or not — and the `-- -` comment throws away the `released = 1` gate. The
hidden products appear. Lab solved.

**A note on the comment that tripped me up.** Some databases require whitespace
after `--` for it to count as a comment, but a trailing space at the end of a URL
gets trimmed away — which collapses `--` back into something that is not a
comment. The convention `-- -` (dash, dash, space, dash) puts a harmless
character *after* the space so the space survives. URL-encoded, the whole payload
is `'+OR+1=1--+-`. My earlier attempts failed not because the idea was wrong but
because I left the real category name in front of the quote, and because I lost
that trailing space — small mechanics, not a broken concept.

## Root cause and fix

**Root cause.** The application builds the SQL statement by concatenating my raw
input straight into the query string. Because my text is glued into the command,
input I control can become code the database executes. The bug is not that I sent
a quote — it is that the application let a quote in my input change the structure
of its query.

**Fix.** Do not concatenate input into the query. Use **parameterized queries
(prepared statements)**: the query skeleton (`... WHERE category = ?`) and the
input are handed to the database *separately*, so the input is always treated as
data and can never be parsed as SQL. Input validation and allowlists help as
defense-in-depth, but parameterization is the actual fix — it removes the
data/code boundary I abused.

## The pattern

The specific trick here was a quote and a comment. The idea underneath is bigger:
there is a single boundary between **data** (what the program should treat as
content) and **code** (what it executes), and injection happens when input I
control crosses that boundary. The same boundary is what breaks in OS command
injection and in reflected/stored XSS — different syntax, same backbone.

So I am trying to stop memorizing payloads and start asking one question of any
input field: *where does my input get glued into something that later gets
interpreted, and can I escape the lane it is supposed to stay in?* That question
transfers to targets I have not met yet.

## What I learned

1. **Data vs code is the whole game.** `' OR 1=1-- -` is just one weapon, not the
   answer. Once I understood the two blades — the quote that breaks out, and the
   code I write after — I could see how to build other payloads (for example, the
   same break-out is what powers a login bypass).
2. **The concept was never the hard part; the mechanics were.** What actually cost
   me time was leaving the category name in place and losing the trailing space —
   not the understanding. Good to know where my real friction is.
3. **Being able to name the root cause and the fix matters as much as solving it.**
   In an interview or a report, "I concatenated input, so data became code; fix it
   with prepared statements" is the sentence that proves I understood the finding
   rather than guessed a string that worked.

This is an Apprentice-level lab and the query was simple. I am keeping it in the
portfolio not because it was hard, but because the mental model it gave me — the
data/code boundary — is the thing that scales to the harder labs next.

---
*Target: PortSwigger Web Security Academy (authorized practice lab). Every step
was performed and documented by hand, in my own words. Lab instances are
per-session; only methodology and lessons remain.*
