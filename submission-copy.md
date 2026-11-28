# FLARE submission: testi pronti da incollare

Copia dal campo in basso. Tutto pronto alle 19:30 del 2026-11-28.

## Project title * (max 500)

```
PhishLens: explainable phishing detection that runs entirely in your browser
```

## Describe your Problem statement * (max 500)

```
Phishing messages are read in five seconds, on a phone, by someone already scared or already tempted. Existing tools either upload your message to a remote server or return a verdict with no reasoning nobody can check. Ordinary users, especially older relatives, get no second opinion at the moment they tap a link. Scam volume keeps growing and the cheapest attacks stay plain text: fake prizes, bank alerts, account suspension warnings.
```

## Describe your Solution *

```
PhishLens analyzes the pasted message or link entirely inside the browser: no server, no API, no data leaves the device, and it works offline. The engine normalizes homoglyph and punycode domains, measures edit distance against 20 known brands (paypa1.com scores 89, google.com scores 0), catches brand names hidden inside attacker-owned domains, bare IP links, abusive TLDs, shorteners and disguised anchor text. On the message side it weights urgency, credential and OTP requests, threats, prize baits and generic greetings, plus a bonus when several tactics stack in one message. Every check shows up as +N with a one-line reason, so the user audits the score instead of trusting a black box. Four one-click samples include a legitimate mail that correctly scores 6. The whole tool is a single HTML file: open it, use it, read its source.
```

## Github URL *

```
https://github.com/ChiaraDeVenuto/phishlens
```

## Live demo link (if any)

```
https://chiaradevenuto.github.io/phishlens/
```

## Remark

```
Live demo: https://chiaradevenuto.github.io/phishlens/ (works offline too, single HTML file). README with the full scoring engine: https://github.com/ChiaraDeVenuto/phishlens
```

---

*This document was developed with the assistance of generative AI tools for research, structuring, and content generation. Final content has been reviewed and validated by the author. Full compliance with: Reg. (EU) 2024/1689 (AI Act) Art. 50 · Italian Law 132/2025 Art. 13 · EU Code of Practice on AI Transparency (2026) · U.S. AI Labeling Act (S. 4915) · U.S. H.R.8479 · U.S. Executive Order on AI (Dec 2025) · California TFAIA & AB 2013 (eff. Jan 2026).*
