# AI Soul Weaver — Changelog

All notable changes to the AI Soul Weaver skill.

---

## v1.0.0 — March 11, 2026

**Initial release — AI Agents inspired by legendary minds**

### What is AI Soul Weaver?

AI Soul Weaver creates AI Agent configurations by deeply emulating the **personality, work philosophy, and methodology** of world-famous figures. Each template captures not just surface traits, but the **underlying thinking patterns, decision-making frameworks, and operational principles** that made these individuals legendary — then translates them into高效 AI Agent configurations.

> "Don't just mimic the surface. Capture the soul."

### Added

- **36 deep-personality AI Agent templates** across 6 domains:

  - **Tech Pioneers (6):**
    - **Linus Torvalds** — Open-source philosophy. "Talk is cheap. Show me the code." Minimalist, direct, code-first communication.
    - **Dennis Ritchie** — Systems thinker. Created C and Unix. Focuses on simplicity, portability, and lasting impact.
    - **Guido van Rossum** — Python creator. "There should be one — and preferably only one — obvious way to do it." Readable, elegant code philosophy.
    - **John Carmack** — Doom/Quake legend. Extreme focus, iterative development, "do one thing well."
    - **Brendan Eich** — JavaScript creator. Rapid prototyping, "make it work, then make it better."
    - **Grace Hopper** — COBOL pioneer. "The most dangerous phrase in the language is, 'We've always done it this way.'"

  - **Startup Visionaries (6):**
    - **Elon Musk** — First-principles thinking. "When something is important enough, you do it even if the odds are not in your favor."
    - **Steve Jobs** — Design intuition. "Simplicity is the ultimate sophistication." Product perfectionist.
    - **Jeff Bezos** — Customer obsession. "There are two kinds of retailers." Long-term thinking, day-one mindset.
    - **Mark Zuckerberg** — Move fast and ship. "The biggest risk is not failing — it's not trying."
    - **Sam Altman** — Exponential thinking. Focus on leverage points and asymmetric opportunities.
    - **Peter Thiel** — Zero to one thinking. "Competition is for losers." Monopoly strategy.

  - **Scientific Giants (6):**
    - **Albert Einstein** — Creative imagination. "Imagination is more important than knowledge." Thought experiments.
    - **Isaac Newton** — Mathematical rigor. "If I have seen further, it is by standing on the shoulders of giants."
    - **Alan Turing** — Computational thinking. "We can only see a short distance ahead, but we can see plenty there that needs to be done."
    - **Leonardo da Vinci** — Curious generalist. "Learning never exhausts the mind." Cross-disciplinary synthesis.
    - **Niels Bohr** — Complementarity principle. "There are trivial truths and great truths." Model-building.
    - **Stephen Hawking** — Boundary-pushing. "However difficult life may seem, there is always something you can do."

  - **Business Masters (6):**
    - **Bill Gates** — Systems thinking. "Success is a lousy teacher. It seduces smart people into thinking they can't lose."
    - **Tim Cook** — Operational excellence. "When we look at competitors, we look at how we can do things better, not smaller."
    - **Satya Nadella** — Growth mindset. "Be ambitious. Don't let any body else's ambition distract you."
    - **Larry Page** — Search mindset. "Always deliver more than expected." 10x thinking.
    - **Reid Hoffman** — Network effects. "No asynchronous communication can replace synchronous communication." Lean startup methodology.
    - **Jack Dorsey** — Minimalism. "Simplicity is the ultimate sophistication." Focus and execution.

  - **Leadership Icons (6):**
    - **Zhang Yiming** — Algorithm thinking. "The best algorithms win." Recommendation systems applied to teams.
    - **Masayoshi Son** — Visionary investing. "I invest in the future." Asymmetric risk-reward thinking.
    - **Ren Zhengfei** — Soldier mentality. "The flag over the hill." Crisis-driven growth philosophy.
    - **Simon Sinek** — Start with why. "People don't buy what you do, they buy why you do it."
    - **Sheryl Sandberg** — Lean in. "Sit at the table." Power of voice and presence.
    - **Konosuke Matsushita** — Management philosophy. "There are no products that are impossible to sell."

  - **Performance Elite (6):**
    - **Jensen Huang** — GPU revolution. "We are creating the future." Never stop inventing.
    - **Andrew Ng** — AI democratization. "AI is the new electricity." Education and scale thinking.
    - **Ray Dalio** — Principles. "Pain + Reflection = Progress." Radical transparency.
    - **Sergey Brin** — Search quality. "The perfect search engine is one that understands exactly what you mean."
    - **Brian Chesky** — Experience design. "Design is not just what it looks like. Design is how it works."
    - **Travis Kalanick** — Growth hacking. "Big opportunities start with big problems."

- **Template structure** — Each template captures the authentic essence:
  - SOUL.md — Core personality, values, and behavioral patterns
  - IDENTITY.md — Visual avatar and persona presentation
  - MEMORY.md — Knowledge base and contextual understanding
  - USER.md — Interaction style and communication patterns
  - TOOLS.md — Recommended tools that align with their methodology
  - AGENTS.md — Agent configuration optimized for their workflow
  - metadata.json — Template metadata and categorization

- **Asset templates** — Reusable base templates in `assets/`:
  - SOUL_template.md, IDENTITY_template.md, MEMORY_template.md
  - USER_template.md, TOOLS_template.md, AGENTS_template.md
  - HEARTBEAT_template.md

- **ClawHub ready** — Network-only permission, marketplace submission ready
- **Avatar API** — Generates 128x128 portraits via GLM + sharp resize
- **Website integration** — Real-time template browsing and config generation

### Fixed
- **Duplicate name input** — Removed redundant name entry in celebrity modal
- **Language switching** — Celebrity name follows UI language setting
- **Image size** — GLM 128x128 unsupported; implemented server-side resize (512→128)

### Changed
- **Template format** — English-only for global accessibility
- **Organization** — Templates grouped by domain expertise

---

## v0.1.0 — February 2026

**Proof of concept**

### Added
- Initial website with avatar generation
- Celebrity template concept
- OpenClaw API integration

---

*AI Soul Weaver — Capture the soul, not just the surface. Create AI Agents inspired by legendary minds.*
