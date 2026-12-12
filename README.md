# Vetted Agent Skills

A small, opinionated collection of AI agent skills and MCPs that hold up well in practice.

Rather than trying to catalog everything, this list focuses on a handful of skill packs and tools that are genuinely useful day to day across coding and research agents (Claude Code, Codex, Cursor, Gemini CLI, Antigravity, etc.).

## Principles

Skills exist to help agents do things properly. In practice, they serve two purposes:

1. **Prescribed workflows:** Helping agents do things they cannot yet do reliably on their own without explicit step-by-step structure.
2. **Customization:** Tailoring general-purpose agents to your preferred way of working, conventions, and standards.

Skills in the first category are inherently susceptible to staleness. As foundation models become more capable, rigid prescribed methods can add overhead or perform worse than a model's innate approach (see [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses)).

Therefore, this list will be actively updated—both adding standout new skills and pruning ones that models outgrow. Because individual skills also evolve over time as models and harnesses change, it is best practice to update your installed skills regularly.

## Contents

- [Principles](#principles)
- [Software Engineering](#software-engineering)
- [UI & Frontend Design](#ui--frontend-design)
- [Animation & Motion](#animation--motion)
- [Product & Startup Building](#product--startup-building)
- [Research](#research)
- [Baseline & Tooling](#baseline--tooling)
- [What Stays Out](#what-stays-out)
- [Contributing](#contributing)

---

## Software Engineering

- [michael-denyer/pstack-claude](https://github.com/michael-denyer/pstack-claude) — Port of Lauren Tan's opinionated `pstack` skill stack for Claude Code, Codex, Pi, and GitHub Copilot. Enforces engineering discipline across architecture, adversarial review, root-cause debugging, verification, and slop removal.
- [mattpocock/skills](https://github.com/mattpocock/skills) — Matt Pocock's personal `.agents` skill library for practical software engineering, including workflows like `grill-me` (structured design interrogation), `handoff`, and code review.

## UI & Frontend Design

- [pbakaus/impeccable](https://github.com/pbakaus/impeccable) — Design vocabulary and review layer (`/critique`, `/audit`, `/polish`, etc.) with a deterministic anti-slop rules engine for steering frontend craft on existing or new UIs.
- [Nutlope/hallmark](https://github.com/Nutlope/hallmark) — Anti-AI-slop design skill with a curated theme/material catalog and browser-based visual linting for greenfield pages and design audits.
- [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) — Design-system reference skill backed by a searchable local database of UI styles, color palettes, typography pairings, and UX guidelines.

## Animation & Motion

- [remotion-dev/skills](https://github.com/remotion-dev/skills) — Official Remotion skills for frame-accurate programmatic videos and motion graphics in React, CSS, and SVG (`useCurrentFrame`, `spring`, `interpolate`, CLI rendering).
- [adithya-s-k/manim_skill](https://github.com/adithya-s-k/manim_skill) — Modular Manim best-practices skills for 3Blue1Brown-style Python animations, cleanly separating ManimCE and ManimGL APIs.
- [Yusuke710/manim-skill](https://github.com/Yusuke710/manim-skill) — Autonomous ManimCE workflow with low-quality test renders (`manim render -ql`) so agents can visually verify layout and iterate.
- [greensock/gsap-skills](https://github.com/greensock/gsap-skills) — Official GreenSock skills covering GSAP timelines, ScrollTrigger, SplitText, and MorphSVG.
- [emilkowalski/skills](https://github.com/emilkowalski/skills) — Design-engineering motion skills from Emil Kowalski focused on high-craft UI animations and catching easing/transition anti-patterns.
- [LottieFiles/motion-design-skill](https://github.com/LottieFiles/motion-design-skill) — Framework-agnostic motion design principles (timing, easing tables, choreography, and Disney's 12 principles adapted for UI).

## Product & Startup Building

- [garrytan/gstack](https://github.com/garrytan/gstack) — Garry Tan's virtual startup-team skill pack for coding agents. Covers the full product loop from YC-style `/office-hours` and product/design planning through engineering review, real-browser `/qa`, and shipping PRs with verification evidence.

## Research

- [tiptreesystems/lacuna-research-mcp](https://github.com/tiptreesystems/lacuna-research-mcp) — Skills for using the Lacuna research map through MCP, letting agents query peer-reviewed ML papers, authors, venues, research directions, and testable hypotheses before running experiments.
- [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) — End-to-end academic research workflow skills covering literature review, Socratic paper planning, drafting, reviewing, and revision.
- [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) — Editorial diagram-design skill that replaces generic Mermaid output with clean, self-contained HTML + SVG diagrams using strict typography, hairline borders, and flat styling.
- [ChenLiu-1996/figures4papers](https://github.com/ChenLiu-1996/figures4papers) — Publication-ready scientific figure templates and agent skill (built on `matplotlib`) for clean bars, trends, scatter plots, heatmaps, and multi-panel conference/journal layouts.
  > *Note: Choosing between the two diagram/figure generation skills above comes down to personal taste—I personally prefer the style of `diagram-design`.*
- [gulucaptain/Best-Paper-Writing-Skill](https://github.com/gulucaptain/Best-Paper-Writing-Skill) — Academic writing and figure-planning skill distilled from 60 CVPR, ICCV, and NeurIPS award-winning papers, with strict anti-hallucination rules (`[TODO]` placeholders for unknown numbers or citations).
- [AIScientists-Dev/academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer) — Strips AI-writing tells from research papers and grant proposals while preserving scholarly voice and tying claims to evidence.
- [labarba/sciwrite](https://github.com/labarba/sciwrite) — Manuscript writing-review skill by Prof. Lorena Barba, based on Dr. Kristin Sainani's *"Writing in the Sciences"* methodology for cutting clutter and tightening structure.
- [bahayonghang/academic-writing-skills](https://github.com/bahayonghang/academic-writing-skills) — Post-writing revision toolkit for LaTeX, Typst, and PDF manuscripts covering format validation, grammar/style polishing, de-AI editing, reference checks, and reviewer-style audits.
- [TobiasLee/Rebuttal-Skill](https://github.com/TobiasLee/Rebuttal-Skill) — Peer-review rebuttal skill for triaging reviewer comments, diagnosing underlying concerns, planning rebuttal experiments, and drafting evidence-grounded responses.
- [MilesQLi/paper-final-review](https://github.com/MilesQLi/paper-final-review) — Multi-aspect pre-submission review skill for CS conference and journal papers. Dispatches 5 parallel subagents across structure & section proportions, writing-convention smells (e.g., number-dumping in conceptual sections), factual/math consistency, visuals, and submission mechanics.

## Baseline & Tooling

- [anthropics/skills](https://github.com/anthropics/skills) — Anthropic's official reference repository of `SKILL.md` skills, covering document workflows (Word, Excel, PDF), frontend design, and skill authoring.
- [vercel-labs/skills](https://github.com/vercel-labs/skills) — Discovery and installation CLI (`npx skills add`, `find-skills`) for finding and adding skills across agent harnesses.

## What Stays Out

To keep this list small and useful, a few common categories are intentionally excluded:

- **Heavy workflow crutches:** Rigid, multi-stage scaffolding built to compensate for older models (mandatory brainstorming gates, forced subagent delegation, redundant verification rituals) that adds token overhead without improving outcomes on current frontier models.
- **Kitchen-sink harness packs:** All-in-one bundles of dozens of generalized rules, hooks, and subagents that saturate context and quickly overlap with native harness features.
- **Prompt-wrapper duplicates:** Skills that lightly rephrase generic prompting advice without encoding real domain knowledge, deterministic checks, or distinct taste.

---

## Contributing

Quality over quantity. See [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## Disclaimer

This list is provided "as-is" for reference only, without warranty of any kind. Linked third-party skills and MCP servers are maintained by their respective authors—review them before installing or running them in your environment.

## License

Licensed under [CC BY 4.0](LICENSE).
