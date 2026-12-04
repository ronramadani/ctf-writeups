# THM — Penguin Protocol (practice notes)

**Room style:** Linux fundamentals / network basics  
**Date:** 2026-03-20

## Recon

```bash
nmap -sC -sV -oN nmap/penguin.txt 10.10.x.x
```

Mapped services and used them to answer room questions about:

- Open ports and service banners
- Basic HTTP content discovery
- SSH availability

## Walkthrough notes

1. Identify live hosts / open ports from the scan.
2. Browse any HTTP service and collect low-hanging information.
3. Use SSH where credentials or keys are provided by the room.

## Key Takeaways

- Banner grabbing answers a surprising number of beginner questions.
- Keep a consistent notes template so later hard rooms stay organized.
- Prefer writing the command you ran next to every claim.
