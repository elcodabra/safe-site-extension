# SafeSite — Technical Spec

## Stack

- **Language:** Plain JavaScript (ES modules via Manifest V3)
- **UI:** Plain HTML + CSS — no frameworks, no build tools
- **Platform:** Chrome Extension, Manifest V3
- **External API:** Google Safe Browsing API v5 ([docs](https://developers.google.com/safe-browsing/reference/rest), [migration from v4](https://developers.google.com/safe-browsing/reference/Migration.From.V4))
- **Storage:** `chrome.storage.session` (per-tab results), `chrome.storage.local` (settings)

**Rationale:** The popup is small enough that a framework adds overhead without value. No bundler means zero config friction — files load directly via the manifest. This is the simplest viable stack for a Chrome extension, and the learner is an experienced JS developer who doesn't need framework guardrails.

## Runtime & Deployment

- **Development:** Load as unpacked extension in Chrome (`chrome://extensions` → Developer mode → Load unpacked)
- **Production:** Publish to Chrome Web Store ([publishing guide](https://developer.chrome.com/docs/webstore/publish))
  - $5 one-time developer registration fee
  - Required assets: 128×128 icon, screenshots (1280×800 or 640×400), promo tile (440×280), marquee (1400×560)
  - Permission justifications for every permission in the manifest
  - First-time review: 7–14 business days
- **Environment:** Chrome 120+ (Manifest V3 fully enforced). No Node.js or build tools required.

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                     Chrome Browser                       │
│                                                          │
│  ┌──────────────┐   ┌────────────────┐   ┌───────────┐ │
│  │Content Script │   │ Background SW  │   │ Popup UI  │ │
│  │              │──→│               │←──│           │ │
│  │ DOM analysis  │   │ URL analysis   │   │ Verdict   │ │
│  │ Form checks   │   │ Scoring engine │   │ Details   │ │
│  │ Brand detect  │   │ API calls      │   │ Settings  │ │
│  └──────────────┘   │ Badge mgmt     │   └───────────┘ │
│                      └───────┬────────┘                  │
│                              │                           │
│              ┌───────────────┼───────────────┐          │
│              ↓               ↓               ↓          │
│     ┌──────────────┐ ┌─────────────┐ ┌────────────┐   │
│     │chrome.storage│ │Safe Browsing│ │  Badge API │   │
│     │  .session    │ │  API v5     │ │             │   │
│     │  .local      │ └─────────────┘ └────────────┘   │
│     └──────────────┘                                    │
└─────────────────────────────────────────────────────────┘
```

**Data flow for a page visit:**

1. User navigates → `chrome.tabs.onUpdated` fires in the **background service worker**
2. Service worker sets badge to gray spinner/pulse (analyzing state)
3. Service worker runs **URL analysis** synchronously (no DOM needed) → partial signals
4. Service worker sends message to **content script** → DOM analysis runs → signals sent back via `chrome.runtime.sendMessage`
5. **Scoring engine** combines all local signals → local verdict → badge updates to green/yellow/red
6. If local score ≥ 20 and API mode is `auto` (or mode is `always`) → **Safe Browsing API v5** call → score may increase → badge updates again
7. Results stored in **`chrome.storage.session`** keyed by tab ID
8. User clicks badge → **popup** reads results from `chrome.storage.session` → renders verdict, score, and signal breakdown
9. Popup subscribes to `chrome.storage.onChanged` for live updates if analysis is still in flight

## Content Script
Implements `prd.md > Risk Signal Detection` (DOM-related stories).

Injected into every page via `manifest.json` `content_scripts`. Runs after DOM is ready (`"run_at": "document_idle"`).

### Form Analysis
Detects credential-harvesting patterns. Implements `prd.md > Risk Signal Detection` — credential form and form action stories.

- Scans for `<input type="password">` fields
- Checks if form `action` attribute points to a different domain than the current page
- Reports: `has_password_form` (boolean), `form_action_mismatch` (boolean + target domain)

### Hidden Iframe Detection
Detects potential clickjacking. Implements `prd.md > Risk Signal Detection` — hidden iframe story.

- Finds all `<iframe>` elements
- Flags iframes with: `display: none`, `visibility: hidden`, dimensions < 2×2px, or `opacity: 0`
- Reports: `hidden_iframes_count` (number)

### Brand Detection
Detects brand impersonation via DOM text matching. Implements `prd.md > Risk Signal Detection` — brand impersonation stories.

- Checks `document.title` against brand name list
- Checks favicon URL (`<link rel="icon">`) against brand domain list
- Scans visible text in `<h1>`–`<h3>`, login form labels for brand keywords
- Compares against current page domain — fires only when brand indicators appear on a non-matching domain
- Reports: `brand_match` (brand name or null), `brand_domain_mismatch` (boolean)

**Brand list source:** Hand-curated top ~30 brands based on [Cloudflare's Top 50 Most Impersonated Brands](https://blog.cloudflare.com/50-most-impersonated-brands-protect-phishing/) and [Check Point Brand Phishing Reports](https://infotechlead.com/security/top-brands-most-frequently-targeted-by-phishing-attacks-89335). Stored in `shared/constants.js`.

### Message Protocol
Content script sends a single message to the background service worker with all findings:

```js
chrome.runtime.sendMessage({
  type: "CONTENT_SIGNALS",
  payload: {
    has_password_form: true,
    form_action_mismatch: { detected: true, target: "evil.com" },
    hidden_iframes_count: 0,
    brand_match: "PayPal",
    brand_domain_mismatch: true
  }
});
```

## Background Service Worker
The orchestrator. Implements `prd.md > Instant Site Assessment`, `prd.md > Scoring Engine`, and `prd.md > External API Enrichment`.

### Tab Event Handling
Listens to `chrome.tabs.onUpdated` with `status === "complete"`. On each navigation:

1. Resets badge to analyzing state (gray spinner)
2. Filters out unanalyzable URLs (`chrome://`, `file://`, `about:blank`, `chrome-extension://`) → sets badge to gray "N/A"
3. Kicks off URL analysis
4. Waits for content script signals (with a 3-second timeout — if content script doesn't respond, proceeds with URL-only signals)
5. Runs scoring engine
6. Triggers API enrichment if applicable
7. Stores results in `chrome.storage.session`

### URL Analysis
Runs entirely in the service worker — no DOM access needed. Implements `prd.md > Risk Signal Detection` (URL-related stories).

#### IP Address Detection
- Regex match for IPv4 (`/^\d{1,3}(\.\d{1,3}){3}$/`) and IPv6 patterns in hostname
- Signal: `ip_as_domain` (boolean)

#### Subdomain Count
- Split hostname by `.`, count labels minus the registered domain
- Flag when subdomain depth ≥ 4
- Signal: `excessive_subdomains` (boolean + count)

#### Suspicious Keywords
- Check URL path and hostname against keyword list: `login`, `verify`, `secure`, `account`, `update`, `confirm`, `banking`, `signin`, `password`, `wallet`
- Signal: `suspicious_keywords` (boolean + matched keywords)

#### URL Length
- Flag URLs exceeding 100 characters (common in phishing URLs that encode data in the path)
- Signal: `excessive_length` (boolean + length)

#### Suspicious TLDs
- Check against list of TLDs commonly abused in phishing: `.tk`, `.ml`, `.ga`, `.cf`, `.gq`, `.zip`, `.top`, `.buzz`, `.work`, `.click`, `.loan`, `.racing`
- Signal: `suspicious_tld` (boolean + TLD)

### Punycode / IDN Detection
Implements `prd.md > Risk Signal Detection` — punycode/homograph stories.

- Detects `xn--` prefix in any label of the hostname
- Decodes punycode and checks for mixed Unicode scripts (Latin + Cyrillic, etc.)
- Signal: `punycode_detected` (boolean), `mixed_scripts` (boolean)

Reference: [IDN homograph attack](https://en.wikipedia.org/wiki/IDN_homograph_attack)

### HTTPS Check
Implements `prd.md > Risk Signal Detection` — HTTPS story.

- Checks `url.protocol` — flags `http:` (not `https:`)
- Signal: `no_https` (boolean)

### Badge Management
Implements `prd.md > Instant Site Assessment` — badge lifecycle stories.

Badge states:
- **Analyzing:** Gray with subtle pulse icon. Set immediately on navigation.
- **Safe (0–29):** Green badge
- **Suspicious (30–59):** Yellow badge
- **Dangerous (60–100):** Red badge
- **N/A:** Gray badge for unanalyzable pages

Uses `chrome.action.setIcon` with pre-rendered icon variants and `chrome.action.setBadgeBackgroundColor`.

Badge updates twice: once after local checks complete, and optionally again after API enrichment.

### Results Storage
All per-tab results stored in `chrome.storage.session` keyed by tab ID:

```js
{
  "tab_42": {
    url: "https://example.com",
    domain: "example.com",
    score: 35,
    verdict: "suspicious",
    signals: {
      url_analysis: { /* each signal with name, detected, points */ },
      content_analysis: { /* ... */ },
      api_results: { /* ... */ }
    },
    local_complete: true,
    api_complete: false,
    timestamp: 1713272400000
  }
}
```

Cleanup: listen to `chrome.tabs.onRemoved` to delete stale entries.

## Scoring Engine
Implements `prd.md > Scoring Engine` — all scoring stories.

Standalone module imported by the service worker. Pure function: takes signals in, returns score and verdict.

### Signal Weight Table

| Signal | Points | Source |
|--------|--------|--------|
| Google Safe Browsing hit | +80 | API |
| Credential form + brand mismatch | +40 | Content |
| Form action domain mismatch | +35 | Content |
| Punycode/homograph detected | +30 | Background |
| Brand impersonation (DOM) | +25 | Content |
| IP address as domain | +25 | Background |
| No HTTPS | +20 | Background |
| Hidden iframe detected | +15 | Content |
| Excessive subdomains (4+) | +15 | Background |
| Suspicious URL keywords | +10 | Background |
| Suspicious TLD | +10 | Background |
| Excessive URL length | +5 | Background |

### Scoring Rules
- Score starts at 0, accumulates risk points additively
- Score capped at 100
- Verdict thresholds: safe (0–29), suspicious (30–59), dangerous (60–100)
- A single strong signal (e.g., Safe Browsing hit at +80) pushes straight to dangerous
- Multiple weak signals stack — 2-3 minor flags can reach suspicious
- A single weak signal alone stays under 30 (safe)
- API results can only increase the score, never decrease it

### Scoring Function Interface

```js
/**
 * @param {Object} signals - All collected signals from URL analysis, content script, and API
 * @returns {{ score: number, verdict: 'safe'|'suspicious'|'dangerous', breakdown: Array }}
 */
function calculateScore(signals) { ... }
```

`breakdown` is an array of `{ name, detected, points, category }` for the popup to display.

## External API Enrichment
Implements `prd.md > External API Enrichment`.

### Google Safe Browsing API v5
- **Endpoint:** Full-URL lookup via REST API ([v5 docs](https://developers.google.com/safe-browsing/reference/rest))
- **Trigger modes:**
  - `auto` (default): query when local score ≥ 20
  - `always`: query on every navigation
  - `off`: never query
- **Privacy:** In auto mode, clearly safe sites (score < 20) never leave the device
- **Error handling:** API failure, timeout (5-second limit), or rate limiting → silently skip, verdict stands on local checks alone
- **Response:** If URL matches a threat list → signal `safe_browsing_hit` with +80 points
- **API key:** User-provided via settings panel. No API calls without a key.

**Note for production upgrade:** The hash-prefix lookup protocol provides stronger privacy (full URL never sent). Deferred for hackathon — the auto-mode gating provides sufficient privacy control.

## Popup UI
Implements `prd.md > Popup Interface` and `prd.md > Settings`.

### Popup Layout — Collapsed (Default)

```
┌─────────────────────────────────┐
│ [●] example.com           [⚙]  │
│                                  │
│     SUSPICIOUS                   │
│     Risk: 42 / 100               │
│     3 risk signals detected      │
│                                  │
│     [▸ Show Details]             │
└─────────────────────────────────┘
```

- Color-coded header bar matching verdict (green/yellow/red/gray)
- Domain name displayed prominently
- Gear icon → settings view
- Verdict label + score
- One-line summary
- "Show Details" toggle — collapsed by default, resets on each new site

### Popup Layout — Expanded

```
┌─────────────────────────────────┐
│ [●] example.com           [⚙]  │
│                                  │
│     SUSPICIOUS                   │
│     Risk: 42 / 100               │
│     3 risk signals detected      │
│                                  │
│     [▾ Hide Details]             │
│                                  │
│  URL Analysis                    │
│   ⚠ Suspicious keywords  +10    │
│   ✓ HTTPS present          0    │
│   ✓ Normal domain          0    │
│                                  │
│  Page Content                    │
│   ⚠ Brand mismatch       +25    │
│   ⚠ Password on sus.     +40    │
│   ✓ No hidden iframes     0    │
│                                  │
│  External APIs                   │
│   ⏳ Checking...                 │
└─────────────────────────────────┘
```

- Signals grouped by category: URL Analysis, Page Content, External APIs
- Fired signals sorted to top, highlighted with ⚠
- Each shows: name, result (pass/fail/warning), points contributed
- Pending checks show "Checking..." with subtle indicator
- Popup updates live via `chrome.storage.onChanged` listener

### Popup Layout — Loading State

```
┌─────────────────────────────────┐
│ [●] example.com           [⚙]  │
│                                  │
│     ████████░░░░                 │
│     Analyzing...                 │
│                                  │
└─────────────────────────────────┘
```

- Opens instantly with domain name
- Skeleton/shimmer for score area
- Fills in progressively as results arrive

### Settings View

```
┌─────────────────────────────────┐
│ [←] Settings                     │
│                                  │
│  External API Checks             │
│  ○ Auto (check when suspicious)  │
│  ○ Always check                  │
│  ○ Off                           │
│                                  │
│  Google Safe Browsing API Key    │
│  [________________________]      │
│  Get a key → [link]              │
│                                  │
│  Demo Mode                       │
│  [ ] Enable demo mode            │
│                                  │
│            [Save]                │
└─────────────────────────────────┘
```

- Rendered within the same popup — gear icon swaps to settings view, back arrow returns
- API mode toggle: auto / always / off (radio buttons)
- API key input field
- Link to Google Safe Browsing API key docs
- Demo mode toggle
- Settings persist via `chrome.storage.local`

## Demo Mode
For reliable screenshots and judge demos.

### Behavior
- Activated via toggle in settings panel
- When active, a small "DEMO" badge appears in the popup header
- Uses a hardcoded map of test scenarios instead of real analysis:
  - Any URL containing `safe-demo` → green verdict, score 5, no signals fired
  - Any URL containing `suspicious-demo` → yellow verdict, score 42, triggers suspicious keywords + brand mismatch + no HTTPS
  - Any URL containing `dangerous-demo` → red verdict, score 95, triggers Safe Browsing hit + credential form + brand mismatch
- Real analysis is fully disabled in demo mode — ensures consistent, repeatable results
- Also works with Google's [Safe Browsing test page](https://testsafebrowsing.appspot.com/) when demo mode is off

## Data Model

### Per-Tab Result Object (chrome.storage.session)

```js
{
  url: String,              // Full URL analyzed
  domain: String,           // Extracted hostname
  score: Number,            // 0–100 risk score
  verdict: String,          // "safe" | "suspicious" | "dangerous" | "analyzing" | "na"
  signals: {
    url: [                  // URL analysis signals
      { name: String, detected: Boolean, points: Number }
    ],
    content: [              // Content script signals
      { name: String, detected: Boolean, points: Number, detail: String? }
    ],
    api: [                  // External API signals
      { name: String, detected: Boolean, points: Number, source: String }
    ]
  },
  localComplete: Boolean,   // True when all local checks done
  apiComplete: Boolean,     // True when API check done (or skipped)
  timestamp: Number         // Date.now() when analysis started
}
```

### Settings Object (chrome.storage.local)

```js
{
  apiMode: "auto" | "always" | "off",   // Default: "auto"
  apiKey: String | null,                  // Google Safe Browsing API key
  demoMode: Boolean                       // Default: false
}
```

### Brand List Entry (constants.js)

```js
{
  name: String,          // "Microsoft"
  domains: String[],     // ["microsoft.com", "live.com", "outlook.com", "office.com"]
  keywords: String[]     // ["microsoft", "outlook", "office 365", "onedrive"]
}
```

## File Structure

```
safe-site-extension/
├── manifest.json                # Manifest V3 config — permissions, scripts, icons
├── background/
│   ├── service-worker.js        # Orchestrator — tab events, message routing, badge mgmt
│   ├── url-analysis.js          # URL lexical checks (IP, subdomains, keywords, TLDs, length)
│   ├── punycode-detection.js    # IDN homograph / mixed script detection
│   └── safe-browsing-api.js     # Google Safe Browsing v5 client
├── content/
│   ├── content-script.js        # DOM analysis entry point — dispatches to sub-modules
│   ├── form-analysis.js         # Password fields, form action mismatches
│   ├── iframe-detection.js      # Hidden iframe detection
│   └── brand-detection.js       # Brand impersonation via title, favicon, DOM text
├── popup/
│   ├── popup.html               # Popup markup — verdict, details, settings views
│   ├── popup.css                # Styles — color-coded verdicts, expandable sections
│   └── popup.js                 # Reads storage, renders UI, handles settings
├── scoring/
│   └── scoring-engine.js        # Pure function: signals → { score, verdict, breakdown }
├── shared/
│   ├── constants.js             # Signal weights, brand list (~30 brands), thresholds, TLD list
│   └── messaging.js             # Chrome message helpers (content ↔ background ↔ popup)
├── icons/
│   ├── icon-16.png              # Toolbar icon
│   ├── icon-32.png              # Various Chrome UI contexts
│   ├── icon-48.png              # Extensions page
│   ├── icon-128.png             # Chrome Web Store + install dialog
│   ├── badge-safe.png           # Green badge state
│   ├── badge-suspicious.png     # Yellow badge state
│   ├── badge-dangerous.png      # Red badge state
│   └── badge-analyzing.png      # Gray analyzing state
├── docs/                        # Hackathon artifacts (scope, prd, spec, checklist)
│   ├── scope.md
│   ├── prd.md
│   └── spec.md
├── process-notes.md
└── README.md
```

### Manifest V3 Configuration

```json
{
  "manifest_version": 3,
  "name": "SafeSite",
  "version": "1.0.0",
  "description": "Instantly know if a website is safe, suspicious, or dangerous.",
  "permissions": ["storage", "activeTab", "scripting"],
  "host_permissions": ["<all_urls>"],
  "background": {
    "service_worker": "background/service-worker.js",
    "type": "module"
  },
  "content_scripts": [{
    "matches": ["<all_urls>"],
    "js": ["shared/constants.js", "content/form-analysis.js", "content/iframe-detection.js", "content/brand-detection.js", "content/content-script.js"],
    "run_at": "document_idle"
  }],
  "action": {
    "default_popup": "popup/popup.html",
    "default_icon": {
      "16": "icons/icon-16.png",
      "32": "icons/icon-32.png",
      "48": "icons/icon-48.png",
      "128": "icons/icon-128.png"
    }
  },
  "icons": {
    "16": "icons/icon-16.png",
    "48": "icons/icon-48.png",
    "128": "icons/icon-128.png"
  }
}
```

**Note on `host_permissions`:** `<all_urls>` is required because the extension must analyze every page the user visits. Chrome Web Store will require a justification for this broad permission — the justification is that site safety analysis requires access to page content on all sites.

## Key Technical Decisions

### 1. `chrome.storage.session` for Per-Tab Results
**Decision:** Store analysis results in `chrome.storage.session` keyed by tab ID, not in-memory.
**Why:** MV3 service workers can terminate at any time. In-memory maps are lost on restart. `chrome.storage.session` survives worker restarts, is scoped to the browser session, and doesn't persist to disk. The popup can read results directly without the service worker being alive.
**Tradeoff:** Slightly more I/O than an in-memory map, but reliability is worth it for a security tool.

### 2. Full-URL Lookup for Safe Browsing API
**Decision:** Use full-URL lookup rather than the hash-prefix protocol.
**Why:** Hash-prefix adds significant complexity (SHA-256 hashing, prefix truncation, local cache, two-step lookup). For the hackathon, the auto-mode gating (only query when local score ≥ 20) provides sufficient privacy control. The full URL is only sent for already-suspicious sites.
**Tradeoff:** Slightly weaker privacy for the API call itself. Noted as a production upgrade path.

### 3. No Build Tools
**Decision:** Plain HTML/CSS/JS, no bundler, no framework.
**Why:** The popup is small. The extension has clear module boundaries. A bundler adds configuration overhead without meaningful benefit at this scale. ES modules via `"type": "module"` in the manifest handle imports.
**Tradeoff:** No tree-shaking, no minification, no JSX. Acceptable for hackathon scope.

## Dependencies & External Services

| Dependency | Type | Docs | Notes |
|-----------|------|------|-------|
| Chrome Extensions API (MV3) | Platform | [docs](https://developer.chrome.com/docs/extensions/reference/) | `chrome.tabs`, `chrome.action`, `chrome.storage`, `chrome.runtime`, `chrome.scripting` |
| Google Safe Browsing API v5 | External API | [docs](https://developers.google.com/safe-browsing/reference/rest), [get started](https://developers.google.com/safe-browsing/v4/get-started) | Free for non-commercial use. Requires API key from Google Cloud Console. No hard rate limit documented for Lookup API but throttle to ~1 req/sec to be safe. |
| Chrome Web Store | Publishing | [publish guide](https://developer.chrome.com/docs/webstore/publish) | $5 registration. 7–14 day first-time review. |

No npm packages. No external CSS frameworks. No backend infrastructure.

## Open Issues

1. **Safe Browsing v5 exact endpoint shape** — The v5 API docs show a hash-based lookup as the primary method. Need to verify during /build whether a simple full-URL lookup endpoint still exists in v5, or if we should fall back to v4 Lookup API (supported until March 2027) for simplicity.
2. **Content script module loading** — MV3 content scripts don't support ES module imports natively. The manifest lists multiple JS files in order, which concatenates them. Verify this works cleanly or use a single bundled content script file.
3. **Brand list completeness** — The Cloudflare top 50 list is from 2023. Cross-reference with the most recent Check Point Brand Phishing Report during /build to ensure the list covers current top targets.
