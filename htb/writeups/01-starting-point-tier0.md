# Starting Point Tier 0 — Three Different Services, One Same Weakness

## Summary

I solved the three Tier 0 machines of Hack The Box's Starting Point — Meow,
Fawn, and Dancing. Each one exposes a *different* service as its front door:
telnet, FTP, and SMB. But the reason each one falls is the *same class* of
weakness — weak, default, or anonymous credentials on an exposed
authentication service. I document them here not as three separate tricks but
as one transferable pattern, and I close with the lesson that mattered more
than any single exploit: verify your loot — "I saw it" is not "I have it."

## Scope & ethics

Performed only against Hack The Box's Starting Point, an explicitly authorized
practice environment. Nothing was pointed at any system I do not own or am not
permitted to test. (See the repository README for the full scope statement.)
Flag values and VPN connection details are omitted; machine IPs are shown as
`<target>`. Only methodology and lessons are kept.

## Targets

| Box | OS | Front-door service | Weakness exploited |
|-----|----|--------------------|--------------------|
| Meow | Linux | telnet (23) | `root` account with no password set |
| Fawn | Linux | FTP (21) | anonymous login allowed |
| Dancing | Windows | SMB (445) | null session + an exposed non-default share |

Shared recon step for all three: `nmap -sC -sV <target>` — read which ports and
services are open, and the extra information the default scripts surface.

---

## 1. Meow — telnet

**Recon.** `nmap` showed a single open port: 23 (telnet).

**Foothold.** `telnet <target>`, username `root`, and the login went straight
through — no password was set.

**Why it worked.** telnet is a plaintext protocol with no encryption; finding
it open on a modern host is already a sign of misconfiguration. On top of that,
the most privileged account had an empty credential. I did not break in — I
walked in through a door that was left unlocked.

## 2. Fawn — FTP

**Recon.** The `nmap -sC` default script `ftp-anon` reported
`Anonymous FTP login allowed` and listed a `flag.txt`.

**Foothold.** `ftp <target>`, username `anonymous`, empty password, then
`get flag.txt` to download it and read it locally.

**Why it worked.** Anonymous login was permitted. FTP is a *file-transfer*
protocol, not a shell — so files are pulled down with `get`, not read with
`cat`. My first instinct was to reuse the Meow move (`root`) and it failed; I
even reached for `hydra` to brute-force it. That was the wrong tool for an
already-open door. Re-reading my own `nmap` output is what unstuck me.

## 3. Dancing — SMB

**Recon.** `nmap` showed 445 (SMB), 135, 139, and 5985 (WinRM); the OS was
Windows Server 2019 — my first Windows target.

**Foothold.** SMB does not advertise an anonymous entry the way FTP's
`ftp-anon` does, so I tried a null session directly:

```
smbclient -L //<target>/ -N      # -N = no password (null session); list shares
```

Among the default administrative shares (`ADMIN$`, `C$`, `IPC$`) sat one
non-default share, `WorkShares`. I connected to it with the same null session,
navigated the directories, and pulled the flag:

```
smbclient //<target>/WorkShares -N
cd <user-folder>
get flag.txt
```

**Why it worked.** The server allowed anonymous (null) SMB connections, and a
human-created share was left readable by anyone. The key move is to *try* the
null session rather than wait for a scanner to hand it to you.

---

## The pattern — one weakness behind three services

The three services, operating systems, and client commands were all different.
The reason I got in was identical every time: the service trusted a credential
that was weak, default, or absent.

The practical rule I take from this:

> When you see an exposed authentication service, try the cheap thing first —
> anonymous, default, or empty credentials — **before** reaching for heavy
> tooling like `hydra`, `medusa`, or `hashcat`.

I stop looking at a target as "a telnet box" or "an SMB box" and start asking:
*what does this service trust, and is that trust too cheap to earn?* That
question transfers to services I have not met yet. Learning the shape of the
weakness beats memorizing three separate procedures.

## The lesson that mattered most — verify your loot

This was worth more than any of the three footholds.

On Dancing I saw `flag.txt` with `ls`, assumed I had it, and `exit`ed without
running `get`. Back on my own machine, `cat flag.txt` printed a value and I
thought I was done — but it was a *stale* flag left over from the previous box.
Two different machines cannot produce the identical hash, and that contradiction
is what caught the mistake. I reconnected, actually downloaded the file, and got
the real one.

**"Visible" is not "retrieved."** Enumerating the front door and verifying what
you took are two different disciplines — a perfect recon pass does not save you
if you never run `get`. In real work, reporting a result you never verified is
one of the fastest ways to lose trust. Confirm the contents, and notice the
contradictions.

A supporting habit: don't pollute your working directory. A leftover file with
the same name is what made the false positive possible. One folder per target
keeps loot honest.

## Where this sits — the post-exploitation map

Everything here is *initial foothold* only — getting through the front door.
What comes next is a different axis: **privilege escalation** (vertical: raising
your rights on the same machine) and **lateral movement** (horizontal: reaching
other machines at the same privilege). The misconfiguration-hunting mindset from
these boxes — enumerate, then question the trust boundary — carries directly
into that stage.

## What I Learned

I can now read an attack as a *pattern* instead of a pile of tricks. Three
different entry points fell to one weakness class, so what actually stuck with
me is not the individual commands but three habits: (1) recon decides most of
the outcome — read your own scan before anything else; (2) always know which
prompt you are in, because a shell, an `ftp>` client, and an `smb:\>` client are
different rooms with different commands; and (3) verify what you take.

I am also honest about the difficulty: these boxes are "Very Easy," and the
weaknesses were misconfigurations handed to me. The boxes were easy; the habits
are not — and the habits are what scale to harder targets. Next, I move from
getting in to privilege escalation and lateral movement.

---
*Target: Hack The Box Starting Point (authorized practice environment). Every
step was performed and documented by hand, in my own words. Flag values and
connection details are omitted; only methodology and lessons remain.*
