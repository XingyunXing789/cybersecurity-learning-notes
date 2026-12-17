# cybersecurity-learning-notes

**The Growth of a Cybersecurity Novice**

This repository documents my journey from absolute beginner to (hopefully) competent security practitioner.
I learn by doing — solving challenges, breaking things in legal lab environments, and writing down what
I understood right or wrong along the way. Every writeup here is written by me, at the level I was at
when I solved it, including the mistakes.

> **Disclaimer**: All activities documented here are performed in legal, intentionally-vulnerable
> training environments (such as [ctf.show](https://ctf.show)). Nothing in this repository should ever
> be used against systems you do not own or are not authorized to test. For learning purposes only.

## Why this repo exists

1. **Writing is learning.** If I can explain the solution step by step, I actually understood it.
2. **Progress log.** A visible trail from "what is F12?" to wherever this ends up.
3. **Notes that help other beginners.** Most tutorials are written by experts who forgot what being
   stuck feels like. These notes are written by someone who is stuck right now.

## Repository Structure

```text
.
├── README.md                       # You are here — index and progress
├── writeups/                       # CTF challenge writeups, one file per challenge
│   └── ctfshow/
│       └── web/                     # ctf.show "Web Application Security" course series
└── notes/                          # (planned) knowledge notes by topic: encodings, tools, concepts
```

## Progress Log

| # | Date | Platform | Category | Challenge | Writeup |
|---|------|----------|----------|-----------|---------|
| 001 | 2026-12-17 | ctf.show | Web / Chapter 1 | Base64 Hidden Password | [writeup](writeups/ctfshow/web/001-base64-hidden-password.md) |

## Roadmap

- [ ] ctf.show Web course — Chapter 1 (5 challenges)
- [ ] ctf.show Web course — Chapters 2 & 3
- [ ] Topic notes: Base64 / encodings, HTTP basics, DevTools usage
- [ ] Tool notes: Burp Suite, dirsearch, sqlmap basics
- [ ] First complete CTF event (tba)

## About

Inspired by collections like [Awesome-Cybersecurity-Handbooks](https://github.com/0xsyr0/Awesome-Cybersecurity-Handbooks) —
but mine is not an "awesome" list. It is a growth log: raw, beginner-level, and honest.
