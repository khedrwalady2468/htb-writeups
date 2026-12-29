# Brutus

HTB Sherlock · DFIR · Very Easy · 8 tasks · finished 3 Sep 2026

**What it was.** A Confluence server hit by an SSH brute force that succeeded. The evidence was auth.log and wtmp.

**What I did.** Counted failed logins per source IP to find the attacker, then the accepted login. Used wtmp for the real session start, because auth.log gives the authentication time, not the login time. Followed the local account the attacker created (T1136.001) and the single sudo command run from it.

**What I took away.** The brute force is the noise. What matters is what happened after the login. Ask what changed after this moment before closing the investigation.
