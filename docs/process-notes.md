# Process Notes

## /prd
- Learner asked the agent to "think for me" — preferred a propose-and-react workflow over open-ended brainstorming. Consistent with experienced dev profile; wanted to move efficiently.
- Badge lifecycle was proposed with four states (analyzing → local verdict → enriching → final). Learner agreed immediately — the UX flow was intuitive to them.
- Made a strong prioritization call on external APIs: Google Safe Browsing as the only must-have, VirusTotal and PhishTank deferred. Good instinct for scope control.
- Scoring engine design (additive risk points, weighted signals, no subtraction) was accepted without changes. The "never downgrade" principle — API results can only increase score — was agreed on.
- Popup structure (collapsed by default, always reset per site, expanded view with grouped signals) landed cleanly. Showing the raw score alongside the verdict was a deliberate choice.
- Edge cases covered: browser-internal pages, false positives on new domains, advisory-only (no blocking), error pages. No surprises — learner confirmed all proposals.
- Scope guard split was clean: 12 core items, 8 stretch items. Learner agreed without moving anything between lists.
- **Deepening rounds:** 0 rounds chosen. Learner was ready to proceed after mandatory questions. The scope doc was already detailed enough that the PRD conversation was mostly about precision and structure, not discovery.
- **Active shaping:** Learner deferred most decisions to the agent but made one key active choice — scoping down to Google Safe Browsing only for external APIs. Otherwise, the propose-and-confirm pattern dominated. The learner's "think for me" request set the tone for the whole conversation.

## /spec
- **Stack decision:** Plain HTML/CSS/JS with no build tools. Learner chose "plain" immediately — no hesitation. Good match for extension scope and their experience level.
- **Deployment:** Start unpacked, then publish to Chrome Web Store. Learner wants a real install link for judges.
- **Key research finding:** Google Safe Browsing API v4 is deprecated. Pivoted spec to v5. Noted the full-URL vs hash-prefix tradeoff — went with full-URL for hackathon simplicity, hash-prefix noted as production upgrade.
- **Brand list:** Learner asked for an external resource recommendation. Landed on hand-curated list from Cloudflare's Top 50 Most Impersonated Brands — hardcoded in constants.js for local-first performance.
- **State management:** Proposed `chrome.storage.session` keyed by tab ID to survive MV3 service worker restarts. Learner confirmed.
- **Demo mode:** Added a lightweight demo mode with hardcoded test scenarios for reliable screenshots and judge demos. Learner confirmed after agent proposed.
- **Deepening rounds:** 1 round chosen. Surfaced four important issues: MV3 state persistence (storage.session), Safe Browsing v5 API contract (full-URL vs hash-prefix), progressive loading UX in the popup, and demo flow for judges. All four led to concrete spec decisions.
- **Active shaping:** Consistent with /prd — learner preferred propose-and-react pattern ("how do you want" on API protocol and demo mode). Made the initial stack call independently ("plain") and the deployment choice (unpacked → publish). Deferred architectural decisions to the agent but confirmed or accepted each one quickly.
