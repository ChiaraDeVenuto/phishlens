# 🔥 PhishLens

**Explainable phishing detection that runs entirely in your browser. No server, no API, no data leaving your device.**

Live demo: https://chiaradevenuto.github.io/phishlens/

Paste an SMS, a WhatsApp message, a suspicious email or just a link. PhishLens returns a risk score from 0 to 100 and, more importantly, the exact reasons behind it, each with its own weight.

## The problem

Scam messages work because they are read in five seconds, on a phone, by someone who is already afraid or already tempted. The victim does not lack information, they lack a second opinion at the moment of the click.

Existing solutions ask you to upload your message to a remote service, install an extension, or trust a model that outputs a verdict with no reasoning. A verdict nobody can check is a verdict nobody can act on.

## What PhishLens checks

**Links**
- homoglyph and punycode domains (Cyrillic `а` in place of Latin `a`, `xn--` encodings)
- edit distance against 20 well known brands: `paypa1.com` scores 89, `google.com` scores 0
- brand names hidden inside attacker-owned domains (`unstop.secure-verify-login.xyz`)
- raw IP destinations, `@` camouflage, missing HTTPS
- high-abuse TLDs (`.xyz`, `.top`, `.win`, `.click`, `.loan`, and friends)
- shorteners, manipulation keywords in the path, disguised anchor text

**Message language**
- artificial deadlines and pressure
- requests for passwords, OTP codes, payment details
- impersonation of banks, authorities, known platforms
- threats, prize baits, generic greetings
- a bonus when three or more persuasion techniques stack in one message

Every single point is shown as `+N` with a one-line explanation, so the user can disagree with the engine. That is the whole design: a score you can audit, not a black box you must trust.

## Why it is fully client side

- Nothing is uploaded. The analyzer is a few kilobytes of JavaScript.
- It works offline, on a slow phone, in airplane mode, on a locked-down work computer.
- No account, no tracking, no dependency that can disappear.
- Anyone can read the source of the page that judges their message.

## How the score works

Each check has a fixed weight. The overall verdict takes the riskiest element (the message or one of its links) and adds 25 points when a link disguises its real destination.

| Band | Score | Verdict |
|---|---|---|
| 🟢 | 0-24 | Nothing suspicious found |
| 🟡 | 25-49 | Check before acting |
| 🟠 | 50-74 | Suspicious |
| 🔴 | 75-100 | Likely a scam |

Four built-in samples let you test it in one click: a WhatsApp prize scam, a fake Unstop mail, a bank SMS with a bare IP link, and a legitimate mail that correctly scores 6.

## Run it locally

Open `index.html` in any browser. That is the entire installation.

```
git clone https://github.com/ChiaraDeVenuto/phishlens.git
cd phishlens && open index.html
```

## Built for

FLARE Open Innovation Rapid Hackathon, one round, individual participation, by Hoollow on Unstop. Judged on innovation, originality, technical execution, feasibility, impact.

- Innovation: reasoning output instead of a bare verdict, zero network calls
- Technical execution: homoglyph normalization, Levenshtein distance, weighted message grammar, all tested
- Feasibility: it already works, deployable anywhere static files are served
- Impact: scam messages are the highest-volume real-world attack on ordinary people

---

*This document was developed with the assistance of generative AI tools for research, structuring, and content generation. Final content has been reviewed and validated by the author. Full compliance with: Reg. (EU) 2024/1689 (AI Act) Art. 50 · Italian Law 132/2025 Art. 13 · EU Code of Practice on AI Transparency (2026) · U.S. AI Labeling Act (S. 4915) · U.S. H.R.8479 · U.S. Executive Order on AI (Dec 2025) · California TFAIA & AB 2013 (eff. Jan 2026).*
