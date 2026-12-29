# SSHole

HTB Sherlock · DFIR · Very Easy · 7 tasks · finished 26 Dec 2026

**What it was.** Suspicious traffic leaving a misconfigured jumpbox to a strange domain. The evidence came from the server itself, mainly auth.log.

**What I did.** Started from the SSH banner for the OS and sshd version, matched the version to a CVE, found the exploitation moment in the log, saw the session switch to a local account, worked out the authentication bypass, followed the network sweep the attacker ran from the box, and found the outbound exfiltration request.

**What I took away.** The jumpbox is the most forgotten box on a network, and it is the one that hands an attacker a way in. Read the log in order, not question by question.
