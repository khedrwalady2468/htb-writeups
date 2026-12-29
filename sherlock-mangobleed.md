# MangoBleed

HTB Sherlock · DFIR · Very Easy · finished 29 Dec 2026

**What it was.** A suspected compromised MongoDB server, mongodbsync, maintained once a month, and an administrator who had just heard about a vulnerability called MongoBleed. The evidence is a UAC triage acquisition taken with root access. The job is rapid triage: was the box compromised, what did the attacker do, and what is the first incident assessment.

**What I did.** Finished all the tasks on 29 Dec 2026. This page summarises the case and what it asks of an analyst, and it is not a walkthrough. My working notes from this box are not written up, so the tasks and their answers are not published here.

**What I took away.** A database server that is patched once a month and reachable from outside is a target with a countdown on it, and a newly disclosed vulnerability does not change the triage order: which version is running, who connected from where, and what happened after that connection. A triage acquisition taken properly answers those three before anyone touches the live host.
