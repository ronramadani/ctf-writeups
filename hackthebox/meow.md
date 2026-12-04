# HTB — Meow (Starting Point)

**Difficulty:** Very Easy  
**OS:** Linux  
**Date:** 2026-03-15

## Recon

```bash
nmap -sC -sV -oA nmap/meow 10.129.x.x
```

Open service of interest:

- `23/tcp` — Telnet

## Initial Access

1. Connect with Telnet to the target.
2. Authenticate with a weak/default credential discovered during Starting Point guidance.
3. Read the user flag from the home directory once a shell is obtained.

```bash
telnet 10.129.x.x
# after login
cat flag.txt
```

## Privilege Escalation

Not required for this Starting Point box — user access is sufficient for the flag.

## Key Takeaways

- Always enumerate cleartext management services early.
- Default and weak credentials still appear on intentionally vulnerable labs.
- Document even simple wins — they build a repeatable recon checklist.
