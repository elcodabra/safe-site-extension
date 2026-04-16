# SafeSite — Browser Extension for Site Safety Detection

## Idea
A Chrome browser extension that instantly evaluates whether a website is safe, suspicious, or dangerous — using local heuristic checks first for speed and privacy, with optional external threat-intel APIs for deeper analysis.

## Who It's For
Regular, non-technical users who want to know "is this site safe?" without understanding security jargon. The extension delivers a clear verdict (safe / suspicious / dangerous / unknown) with an option to expand details for users who want to understand *why*.

## Inspiration & References

### Research
- [Real time identification of phishing attacks through ML-enhanced browser extensions (Nature, 2026)](https://www.nature.com/articles/s41598-026-35655-7) — Achieved 98.2% accuracy with fully local processing, under 250ms per URL. Beat cloud-based services (Google Safe Browsing, PhishTank, Netcraft) using local feature extraction + Random Forest classifier. Validates the "local first" approach.

### Open Source References
- [PhishShield](https://github.com/BKG10/Phish-Shield) — Chrome extension doing real-time phishing detection with URL and content-based analysis. Local-first philosophy.
- [SecureSurf](https://github.com/Shauryan23/SecureSurf-chrome-extension) — Cloud-dependent approach (ML on AWS Lambda). Good contrast — shows the latency/privacy tradeoffs of remote-only.
- [No Phishing](https://github.com/cprite/phishing-detection-ext) — Background monitoring extension. Useful reference for background worker / content script architecture.

### API References
- [Google Safe Browsing API v4](https://developers.google.com/safe-browsing/v4/) — URL checking against phishing, malware, and unwanted software lists.
- [Chrome declarativeNetRequest API](https://developer.chrome.com/docs/extensions/reference/api/declarativeNetRequest) — Rule-based request API for privacy-preserving request handling.

## Goals
- Build a fully functional Chrome extension with a layered risk engine.
- Prove that local heuristic checks alone deliver real, useful protection — no API keys required for the core experience.
- Clean, non-technical UI: instant verdict with expandable details for power users.
- External API layer (Google Safe Browsing, VirusTotal, PhishTank) as an enhancement on top of the local engine.
- Learn and demonstrate spec-driven development — the planning documents are as much a deliverable as the code.

## What "Done" Looks Like
A Chrome extension that, when you navigate to any site:
1. **Instantly** shows a verdict badge (safe / suspicious / dangerous / unknown) based on local checks.
2. Clicking the badge opens a popup with a summary and expandable details showing which signals fired and why.
3. Local checks cover: URL structure analysis, punycode/IDN detection, HTTPS/certificate checks, DOM analysis (forms, credential fields, hidden iframes), page behavior signals (redirects, popups, forced downloads, notification abuse), form action domain mismatches, and brand impersonation heuristics.
4. External API layer queries Google Safe Browsing, VirusTotal, and PhishTank when enabled — only after local checks flag suspicion or when the user opts in (privacy-preserving pattern).
5. A scoring engine combines all signals with weights into a 0–100 risk score mapped to the verdict.

## What's Explicitly Cut
- **Machine learning / model training** — Rule-based scoring only. The Nature paper shows ML gets you from ~95% to ~98%, but a well-tuned heuristic engine is strong enough for a hackathon and ships without model dependencies.
- **Visual similarity / screenshot comparison** — Brand impersonation via DOM text matching (title, favicon, known brand keywords) is in scope; pixel-level screenshot comparison or perceptual hashing is not.
- **Cross-browser support** — Chrome only. No Firefox, Safari, or Edge builds.
- **User-reported / community signals** — No crowdsourced reporting, no shared blocklists. Adds abuse vectors and backend complexity.
- **Navigation-context features** — Referrer chain analysis, detecting webmail clicks, ad redirectors. Useful but adds complexity beyond the core engine.
- **Download-risk analysis** — Detecting executable downloads, MIME mismatches, fake update prompts. Deferred to a future iteration.
- **Hosting/infrastructure reputation** — ASN reputation, IP geolocation anomalies, bulletproof hosting detection. Good enrichment but not core.

## Loose Implementation Notes

### Architecture — Three Layers
**Layer 1: Instant local checks (content script + background worker)**
- URL lexical analysis (IP-as-domain, length, subdomain count, suspicious keywords, excessive query params)
- Punycode / IDN homograph detection
- HTTPS and certificate validation
- DOM analysis: credential forms, payment fields, hidden iframes, form action domain mismatches
- Page behavior: redirect chains, popup floods, forced downloads, notification permission abuse, link rewriting

**Layer 2: External reputation APIs (background worker)**
- Google Safe Browsing lookup
- VirusTotal URL/domain scan
- PhishTank phishing check
- Only queried when local checks flag suspicion or user opts in — privacy-preserving by default

**Layer 3: Scoring engine**
- Weighted combination of all signals
- Risk score 0–100 mapped to verdict: safe (0–29), suspicious (30–59), dangerous (60–100)
- Example weights: Safe Browsing hit +80, PhishTank verified +70, VT malicious +50, domain < 30 days +20, punycode +20, password form on non-brand domain +30, redirect chain +15, forced download +25

### Chrome Extension Structure
- Manifest V3
- `host_permissions` for site inspection
- Background service worker for API calls and scoring
- Content script for DOM analysis and page behavior monitoring
- Popup UI for verdict display with expandable details
- `declarativeNetRequest` or `webRequest` for request observation

### UX
- Simple by default: color-coded badge icon (green/yellow/red/gray) + one-line verdict
- Click to expand: which checks ran, which fired, individual signal scores
- Settings: toggle external API checks on/off, API key configuration

### Timeline (weekend)
- Day 1: Extension scaffold, local check engine (URL analysis, punycode, HTTPS, DOM/form analysis, behavior detection), scoring engine, basic popup UI
- Day 2: External API integration, polish UI with expandable details, testing across real phishing examples, edge case handling
