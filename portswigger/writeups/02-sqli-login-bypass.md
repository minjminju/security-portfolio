# SQL Injection Login Bypass — Commenting Out the Password Check

## Summary

My second SQL injection lab from PortSwigger's Web Security Academy (Apprentice):
*SQL injection vulnerability allowing login bypass.* The login form builds a
database query from the username and password I type. By injecting into the
username field, I logged in as the administrator without knowing the password.

This is the same break-out as my first lab (data crossing into code), pointed at
a new target. Here I do not need `OR 1=1`. I only need two things: close the
string with a quote, and use a comment (`--`) to throw away the password check.
Once the password condition is gone from the query, the database stops asking for
a password at all.

## Scope & ethics

Performed only against PortSwigger's Web Security Academy, an explicitly
authorized practice lab. Nothing was pointed at any system I do not own or am not
permitted to test. (See the repository README for the full scope statement.) Lab
instances are per-session and short-lived; only methodology and lessons are kept
here, in my own words.

## The target

A normal login page with a username field and a password field. When I submit it,
the server looks up the user in the database and checks the password in the same
query. The query it builds looks like this:

```sql
SELECT * FROM users WHERE username = 'administrator' AND password = 'my_password'
```

If a row comes back, I am logged in. So two conditions must both be true: the
username must exist, **and** the password must match. `administrator` is the known
account I want to become.

## Breaking out — into the username field

**What I tried first.** I typed ordinary credentials — `administrator` with a
guessed password like `123`. It failed, which is correct: the password did not
match, so no row came back. That told me the mundane path (guessing) was a dead
end, and that typing a password is *not* injection. The password field was a
distraction.

**The real move.** My username lands inside quotes the server wraps around it:
`username = '[my input]'`. Same fence as lab #1. So I reuse the two blades from
there:

- **The quote `'`** closes the username string early. Everything after it is read
  as SQL code, not as a name.
- **The comment `--`** discards the rest of the original query — and the rest of
  the query is exactly the `AND password = '...'` check.

So instead of satisfying the password condition, I **delete it**.

## The exploit

Payload placed in the **username** field (password left as anything):

```
administrator'--
```

The query the server ends up running:

```sql
SELECT * FROM users WHERE username = 'administrator'--' AND password = '...'
```

Everything after `--` is a comment, so the query effectively becomes:

```sql
SELECT * FROM users WHERE username = 'administrator'
```

The password condition is no longer in the query. The database returns the
administrator row on the username alone, and I am logged in as admin. Lab solved.

**A note on the comment.** In my first lab the comment was fiddly — a trailing
space got trimmed from the URL, so I needed `-- -`. Here the username goes in a
POST form field, not a URL parameter, so `administrator'--` worked directly. Same
idea, slightly different mechanics depending on where the input travels.

## Root cause and fix

**Root cause.** The application concatenates my raw input directly into the SQL
statement, so my input can turn into SQL code. It is the identical root cause as
lab #1 — only the query (a login lookup instead of a product filter) is
different.

**Fix.** Use **parameterized queries (prepared statements)**:

```sql
SELECT * FROM users WHERE username = ? AND password = ?
```

The query structure and the values are handed to the database *separately*, so my
input is always treated as data and can never be run as SQL. The quote and the
comment lose all power — not because they were blocked, but because they are never
interpreted as code in the first place.

**What is *not* the fix.** My first instinct was "just block `'` and `--`." That
is the wrong answer, and it is worth saying why: blacklisting characters breaks
valid input (a real user named `O'Brien` cannot log in), and it only treats the
symptom — there are always more ways to inject. Input validation is fine as
defense-in-depth, but parameterization is the actual fix because it removes the
data/code boundary I abused.

## The pattern

The specific trick was a quote and a comment in a login form. The idea underneath
is the same boundary from lab #1: **data vs code**. Here it shows that the same
break-out does different jobs depending on the query — in a `WHERE` filter it
reveals hidden rows; in a login lookup it deletes the password check.

One extra thing this lab taught me: injection into a login still needs a **valid
username**. `administrator'--` works because `administrator` is a real account.
The `--` removes the password gate, but I still have to aim at a user that exists.

## What I learned

1. **It was deterministic, not luck.** When I solved it, it felt like I got in by
   accident. Writing out the query fixed that: `administrator'--` deletes the
   `AND password` condition from the query *every time*. The password is not
   "accepted as anything" — the check simply stops existing. 100% reproducible.
2. **Ruling out the boring path is part of the method.** Trying `administrator/123`
   first was not wasted time — it is how I confirmed plain guessing fails and that
   this needed injection, not a password.
3. **Knowing why the obvious fix is wrong is as important as the fix.** Being able
   to say "blocking `'` breaks `O'Brien` and misses the root cause; prepared
   statements are the real fix" is the sentence that shows I understood the
   finding, not just the payload.

This is an Apprentice lab and the query was simple. I keep it because it proved
the data/code boundary from lab #1 transfers: the *same* break-out, aimed at a
login query, becomes an authentication bypass.

---
*Target: PortSwigger Web Security Academy (authorized practice lab). Every step
was performed and documented by hand, in my own words. Lab instances are
per-session; only methodology and lessons remain.*
