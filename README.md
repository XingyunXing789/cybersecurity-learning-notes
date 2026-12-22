# cybersecurity-learning-notes

**The Growth of a Cybersecurity Novice**

This repository documents my journey from absolute beginner to (hopefully) competent security practitioner.
I learn by doing — solving challenges, breaking things in legal lab environments, and writing down what
I understood right or wrong along the way. Every writeup here is written by me, at the level I was at
when I solved it, including the mistakes.

All content here is my own original work. No license is granted — see [License](#license).

> **Disclaimer**: All activities documented here are performed in legal, intentionally-vulnerable
> training environments (such as [ctf.show](https://ctf.show)). Nothing in this repository should ever
> be used against systems you do not own or are not authorized to test. For learning purposes only.

## Why this repo exists

1. **Writing is learning.** If I can explain the solution step by step, I actually understood it.
2. **Progress log.** A visible trail from "what is F12?" to wherever this ends up.
3. **Notes that help other beginners.** Most tutorials are written by experts who forgot what being
   stuck feels like. These notes are written by someone who is stuck right now.

## Repository Structure

Folders are pre-created by category so a writeup always has a home, no matter how irregularly
I study each topic. One file per challenge/lab, screenshots in the sibling `images/` folder.

```text
.
├── README.md                              # You are here — index and progress
├── writeups/                              # Challenge writeups, one file per challenge
│   ├── ctfshow/                           # ctf.show platform
│   │   ├── web/                           #   Web course (active)
│   │   ├── misc/
│   │   ├── crypto/
│   │   ├── pwn/
│   │   └── reverse/
│   ├── hackmyvm/
│   │   └── linux/                         #   HackMyVM Linux machines
│   └── portswigger/
│       └── web-security-academy/          #   PortSwigger Web Security Academy labs
└── notes/                                 # Knowledge notes by topic (not tied to a challenge)
    ├── web/                               #   HTTP, cookies, injections, encodings
    ├── crypto/
    ├── network/
    ├── tools/                             #   Burp Suite, dirsearch, sqlmap, Nmap...
    └── general/
```

Naming convention: `writeups/<platform>/<category>/NNN-slug.md` with images in
`writeups/<platform>/<category>/images/NN-name.png`. Chinese variants for WeChat/CSDN live
outside this repo and are never committed here.

## Progress Log

| # | Date | Platform | Category | Challenge | Writeup |
|---|------|----------|----------|-----------|---------|
| 001 | 2026-12-17 | ctf.show | Web / Chapter 1 | Base64 Hidden Password | [writeup](writeups/ctfshow/web/001-base64-hidden-password.md) |
| 002 | 2026-12-20 | ctf.show | Web / Chapter 1 | HTTP Header Injection (User-Agent) | [writeup](writeups/ctfshow/web/002-http-header-injection.md) |
| 003 | 2026-12-22 | ctf.show | Web / Chapter 1 | Base64 Multi-Layer Nested Decoding (Brute-Force Padding) | [writeup](writeups/ctfshow/web/003-base64-multi-layer-brute-force.md) |
| 004 | 2026-12-22 | ctf.show | Web / Chapter 1 | HTTPS MitM — TLS Decryption with a Key Log | [writeup](writeups/ctfshow/web/004-https-mitm-sslkey-log.md) |
| 005 | 2026-12-23 | ctf.show | Web / Chapter 1 | Cookie Forgery (Unsigned Role Cookie) | [writeup](writeups/ctfshow/web/005-cookie-forgery.md) |
| 006 | 2026-12-23 | ctf.show | Web / Chapter 2 | One-Line Shell Mutation (Parameterless RCE) | [writeup](writeups/ctfshow/web/006-parameterless-rce.md) |

## Roadmap

- [x] ctf.show Web course — Chapter 1 (5 challenges; 5 done: #001–#005)
- [ ] ctf.show Web course — Chapters 2 & 3 (Chapter 2: 1 done — #006)
- [ ] ctf.show Web course — Chapters 2 & 3
- [ ] Topic notes: Base64 / encodings, HTTP basics, DevTools usage
- [ ] Tool notes: Burp Suite, dirsearch, sqlmap basics
- [ ] First complete CTF event (tba)

## About

Inspired by the structure and ideas of collections like
[Awesome-Cybersecurity-Handbooks](https://github.com/0xsyr0/Awesome-Cybersecurity-Handbooks) —
but nothing was copied: no code, no text, no images. All writeups, notes and screenshots here are
my own, created in legal lab environments. Mine is a growth log, not an "awesome" list: raw,
beginner-level, and honest.

## License

All rights reserved for now. The license will be decided as the project evolves.
Feedback, issues and discussions are welcome.
For permission to use, please open an issue or contact me.
