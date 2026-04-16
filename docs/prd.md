# SafeSite — Product Requirements

## Problem Statement
Non-technical users have no easy way to know if a website they're visiting is safe. Phishing sites, credential harvesters, and malicious pages look increasingly legitimate. Users need an instant, clear verdict — not security jargon — right in their browser, without sacrificing privacy by sending every URL to a cloud service.

## User Stories

### Epic: Instant Site Assessment

- As a user, I want to see a color-coded badge on every page I visit so that I instantly know if a site is safe, suspicious, or dangerous.
  - [ ] Badge shows gray spinner/pulse while analysis is running
  - [ ] Badge updates to green (safe, 0–29), yellow (suspicious, 30–59), or red (dangerous, 60–100) when local checks complete
  - [ ] Badge shows gray "N/A" on unanalyzable pages (`chrome://`, `file://`, `about:blank`, `chrome-extension://`)
  - [ ] Badge shows gray on pages that fail to load (DNS error, timeout)
  - [ ] Badge updates from previous page's verdict immediately when navigating to a new page (no stale verdicts)

- As a user, I want local checks to run automatically and near-instantly so that I get a verdict without waiting.
  - [ ] Local analysis completes in under 500ms for typical pages
  - [ ] No network calls are made for local-only checks
  - [ ] Every normal webpage produces a verdict — "unknown" only for unanalyzable pages

### Epic: Risk Signal Detection

- As a user, I want the extension to analyze URL structure so that deceptive URLs are flagged.
  - [ ] Detects IP addresses used as domain names
  - [ ] Detects excessive subdomains (4+)
  - [ ] Detects suspicious keywords in URL (login, verify, secure, account, update, confirm, banking)
  - [ ] Detects excessive URL length
  - [ ] Detects unusual or suspicious TLDs

- As a user, I want the extension to detect punycode/IDN homograph attacks so that lookalike domains are caught.
  - [ ] Detects punycode-encoded domains (xn-- prefix)
  - [ ] Flags domains using mixed scripts or confusable characters

- As a user, I want the extension to check HTTPS status so that insecure connections are flagged.
  - [ ] Detects pages served over HTTP (no TLS)
  - [ ] Contributes to risk score appropriately (weak signal alone)

- As a user, I want the extension to analyze page content so that credential-harvesting pages are detected.
  - [ ] Detects password fields on non-branded or suspicious domains
  - [ ] Detects form action URLs pointing to a different domain than the page
  - [ ] Detects hidden iframes (potential clickjacking)

- As a user, I want the extension to detect brand impersonation so that fake login pages are caught.
  - [ ] Compares page title and favicon against a list of known brands (Google, PayPal, Apple, Microsoft, Amazon, Facebook, etc.)
  - [ ] Flags when brand indicators are found on a domain that doesn't match the brand
  - [ ] Uses DOM text matching (not visual/screenshot comparison)

### Epic: Scoring Engine

- As a user, I want all risk signals combined into a single score so that I get one clear verdict.
  - [ ] Score is 0–100, starting at 0 and accumulating risk points
  - [ ] Each signal has a defined weight (see signal weight table)
  - [ ] Score maps to verdict: safe (0–29), suspicious (30–59), dangerous (60–100)
  - [ ] Score is capped at 100
  - [ ] A single strong signal (e.g., Safe Browsing hit) can push straight to "dangerous"
  - [ ] Multiple weak signals stack — 2-3 minor flags can reach "suspicious"
  - [ ] A single weak signal alone does not cross into "suspicious" (stays under 30)

**Signal Weight Table:**

| Signal | Points |
|--------|--------|
| Google Safe Browsing hit | +80 |
| Credential form + brand mismatch | +40 |
| Form action domain mismatch | +35 |
| Punycode/homograph detected | +30 |
| Brand impersonation (DOM) | +25 |
| IP address as domain | +25 |
| No HTTPS | +20 |
| Hidden iframe detected | +15 |
| Excessive subdomains (4+) | +15 |
| Suspicious URL keywords | +10 |

### Epic: External API Enrichment

- As a user, I want the option to check sites against Google Safe Browsing so that I get authoritative threat intelligence.
  - [ ] Google Safe Browsing API v4 queried for URL lookup
  - [ ] Three API modes: auto (query when local score ≥ 20), always-on, off
  - [ ] Default mode is auto — clearly safe sites never leave the device
  - [ ] API failure or timeout → silently skip, verdict stands on local checks alone
  - [ ] Rate limiting → back off gracefully, same as timeout
  - [ ] Badge shows subtle enrichment indicator while API call is in flight
  - [ ] API result can only increase the score, never decrease it

### Epic: Popup Interface

- As a user, I want to click the badge and see a summary of the assessment so that I understand the verdict.
  - [ ] Popup shows verdict label + risk score (e.g., "Suspicious — Risk: 42/100")
  - [ ] Color-coded header matching badge color (green/yellow/red/gray)
  - [ ] Domain name displayed prominently
  - [ ] One-line summary (e.g., "3 risk signals detected" or "No issues found")
  - [ ] "Show Details" toggle for expanded view
  - [ ] Popup always starts collapsed on each new site

- As a user, I want to expand details to see which checks fired and why so that I can understand the assessment.
  - [ ] Lists every check that ran, grouped by category (URL Analysis, Page Content, External APIs)
  - [ ] Each check shows: name, result (pass/fail/warning), points contributed
  - [ ] Checks that fired are highlighted and sorted to the top
  - [ ] External API results shown with source attribution if they ran

- As a user, I want to click the badge before analysis finishes so that I'm not blocked from seeing partial results.
  - [ ] Popup opens with whatever results are available so far
  - [ ] "Still checking..." label shown for pending checks
  - [ ] Popup updates live as results come in

### Epic: Settings

- As a user, I want to configure the extension so that I control privacy and API usage.
  - [ ] Gear icon in popup header opens settings view within the same popup
  - [ ] API check mode toggle (auto / always / off)
  - [ ] Google Safe Browsing API key input field
  - [ ] Settings persist across browser sessions (chrome.storage)
  - [ ] Minimal settings — no overwhelming options

## What We're Building
- Chrome extension scaffold (Manifest V3, background service worker, content script, popup)
- URL lexical analysis (IP-as-domain, subdomains, keywords, length, TLDs)
- Punycode/IDN homograph detection
- HTTPS status check
- DOM analysis (credential forms, form action mismatches, hidden iframes)
- Brand impersonation detection via DOM (title, favicon, known brand list)
- Weighted scoring engine (0–100 risk score → safe/suspicious/dangerous verdict)
- Badge lifecycle (analyzing → verdict with color coding)
- Popup UI with collapsed and expanded views showing score and signal breakdown
- Settings panel (API mode toggle, API key input)
- Google Safe Browsing API v4 integration with auto/always/off modes

## What We'd Add With More Time
- **VirusTotal API integration** — multi-engine consensus for deeper threat detection
- **PhishTank API integration** — crowdsourced phishing database
- **Redirect chain detection** — flagging pages that bounce through multiple domains
- **Popup flood detection** — identifying pages that spawn excessive popups
- **Forced download detection** — catching pages that auto-trigger downloads
- **Notification permission abuse** — flagging aggressive notification requests
- **Expanded brand list** — more brands and more sophisticated matching (e.g., fuzzy domain matching)
- **Site history log** — record of previously visited sites and their scores

## Non-Goals
- **No machine learning or model training** — Rule-based scoring only. A well-tuned heuristic engine is strong enough for hackathon scope and ships without model dependencies.
- **No visual similarity / screenshot comparison** — Brand impersonation uses DOM text matching only, not pixel-level analysis.
- **No cross-browser support** — Chrome only. No Firefox, Safari, or Edge.
- **No navigation blocking** — The extension is advisory (badge + popup). No interstitial warnings or blocked navigations.
- **No crowdsourced reporting** — No user-submitted reports or shared blocklists. Adds abuse vectors and backend complexity.

## Open Questions
- **Brand list size and source** — How many brands should the initial list cover? Can we find an open-source brand list with domains, or hand-curate a top-20 list? Needs answering before /spec.
- **API key provisioning UX** — Should we include instructions in the settings panel for how to get a Google Safe Browsing API key, or just a link to the docs? Can wait for /build.
