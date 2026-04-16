# Process Notes

## /onboard
- **Technical experience:** Experienced JS/React developer, familiar with AI coding agents
- **Learning goals:** Master the spec-driven development framework; wants to see how structured planning produces better products
- **Creative sensibility:** No strong signals; defaulting to clean and functional
- **Prior SDD experience:** Yes — has done structured planning before building, at least informally
- **Context:** Arrived with a clear project idea already formed (browser extension for site safety checking). Eager to move fast — asked to skip ahead to share the idea. High energy, action-oriented.
- **Engagement style:** Concise communicator, prefers efficiency over elaboration. Calibrate accordingly — keep things brisk.

## /scope
- **Idea evolution:** Aleksandr arrived with a highly detailed, pre-researched concept — not just an idea but a full feature taxonomy, layered architecture, scoring formula, and MVP prioritization. The conversation focused on sharpening rather than discovering.
- **Key decision — local first:** Learner's strongest conviction was "cheap local checks first, external services second." This became the architectural backbone. Validated by the Nature 2026 paper showing 98.2% accuracy with fully local processing.
- **Pushback on scope:** When challenged to cut features for a 3-4 hour build, learner revealed they have a full weekend. This expanded scope significantly — full local layer + external API integration is realistic.
- **Target user clarified:** Regular non-technical users. Clean verdict up front, expandable details for the curious. "Simple by default, powerful on demand."
- **Research that resonated:** The Nature paper (s41598-026-35655-7) was the strongest reference — learner called it out as "very good." Its local-first architecture and accuracy results directly validated the approach.
- **What's cut:** ML/model training, visual similarity/screenshot comparison, cross-browser support, community signals, navigation context, download risk analysis, infrastructure reputation. All deliberate — rule-based scoring ships faster and is strong enough.
- **Deepening rounds:** 0 rounds. Learner chose to proceed immediately after mandatory questions. Consistent with profile — concise, action-oriented, prefers efficiency.
- **Active shaping:** Learner drove the direction strongly. Arrived with a complete technical vision including specific API choices, feature priorities, and architecture. Pushed back on time constraint assumption ("I have more time... you can do all"). The scope doc is largely a distillation of the learner's own research, not agent-generated ideas.
