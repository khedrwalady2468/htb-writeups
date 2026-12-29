# PhantomRing

HTB Sherlock · Malware Analysis · Very Easy · 12 tasks · finished 5 Sep 2026

**What it was.** A suspicious binary in /var/tmp on a Linux server, assumed to be an implant dropped after an exploit. Static analysis only, the sample was never run.

**What I did.** Fingerprinted it with file and sha256sum, pulled strings and filtered for IPs, ports and paths, found the C2 address, port and reconnect delay, counted the commands it supports, and traced how it hides: io_uring and eBPF checks, /var/run/utmp and /usr/bin for local recon, and /proc/self/exe with a self-delete command.

**What I took away.** In static analysis strings is not a search, it is a map of what the sample can do. The connection was the least interesting part. The anti-EDR behaviour and the self-delete were the point.
