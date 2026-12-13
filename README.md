<div align="center">
  <img src="assets/banner.jpg" alt="Daedalus Deck — Mousai Atelier 06" width="100%">
</div>

<h1 align="center">Daedalus Deck · Visual Design Bench</h1>

<p align="center"><b>Route content to the right visual artifact, then produce it with specs that survive handoff.</b></p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/daedalus-deck"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-daedalus--deck-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
  <img alt="Version" src="https://img.shields.io/badge/version-1.1.0-blue?style=flat-square">
</p>

<p align="center"><b>English</b> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center">Part of <b>Mousai Atelier</b> — ten standalone Agent Skills. Built by <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck">OLITHM</a>.</p>

---

## OlithmRouter · Unified LLM API Gateway

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — unified LLM API gateway: one key for GPT, Claude, and Gemini" width="100%">
    </picture>
  </a>
</div>

Every skill in this series is built and maintained by OLITHM, and agents need a dependable model endpoint to run on. [**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck) is our own **unified LLM API gateway**: **one API key, one Base URL**. A single domain speaks the **OpenAI, Anthropic, and Gemini** protocols natively and serves GPT, Claude, Gemini, Grok, DeepSeek, GLM, Kimi, and more. Codex, Claude Code, Gemini CLI, and OpenCode connect by changing one line of Base URL. Stable groups hold a 99%+ availability rate, failover happens only when an upstream really errors, models are never silently downgraded, and usage is metered and itemised.

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck"><img alt="Website" src="https://img.shields.io/badge/website-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck"><img alt="Model catalog" src="https://img.shields.io/badge/models-live%20pricing-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck"><img alt="API docs" src="https://img.shields.io/badge/API%20docs-quick%20start-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="One-click Windows client" src="https://img.shields.io/badge/Windows%20client-one--click%20setup-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## What it is

Daedalus Deck is a standalone Agent Skill for visual design decisions and production. It decides whether the content should become a poster, infographic, deck, cover, chart, logo, or article layout, then builds it with explicit structure and checks.

- Route the content to a carrier and format before styling anything.
- Propose three genuinely different directions with different claims, structures, typography, and color strategies — not one layout in three colors.
- Define grids, type scales, spacing, and semantic color tokens that another person can implement.
- Produce HTML, SVG, PNG, PPTX, or inline-styled WeChat HTML, with a real paste test for the WeChat case.
- Check readability, contrast, colorblind safety, brand consistency, and platform limits.

## Who it is for

**Good fit:** Content creators, product and marketing people, independent developers, and anyone who needs a visual proposal quickly and a spec that can be handed off.

**Not a fit:** Academic figures and journal rules, animation and video editing, front-end feature development, trademark registration or legal review, or impersonating a real brand.

## What you get

- A one-sentence message, carrier, and size.
- Three direction cards that remain different without color.
- A chosen direction with a reason and an explicit trade-off.
- A layout with alignment lines, type hierarchy, spacing, and color tokens.
- A readability/brand check record and a target-carrier test.

## Install in 30 seconds

Each project is one self-contained folder. Copy it into your agent's skills directory and keep the folder name as the skill name.

```bash
git clone https://github.com/dirty1234dirty-dev/daedalus-deck.git

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/daedalus-deck/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/daedalus-deck?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/daedalus-deck/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R daedalus-deck ~/.claude/skills/daedalus-deck

# Codex
mkdir -p ~/.codex/skills
cp -R daedalus-deck ~/.codex/skills/daedalus-deck

# OpenCode (project-local)
mkdir -p .opencode/skills
cp -R daedalus-deck .opencode/skills/daedalus-deck
```

For other clients that support Agent Skills, copy the same folder into that client's skills directory; use the client's official documentation for the exact path. Open a new session after installing.

## Quick start

Ask naturally. These prompts are intended to route here:

- Lay out this article for WeChat and make it paste-ready in the editor.
- Design a product-launch poster and give me a color system.
- Turn this dataset into an HTML chart.

The first normalizes the article and assembles inline components. The second asks for placement size before offering three directions. The third confirms the comparison purpose and data source before choosing a chart type.

## Demo

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Daedalus Deck · Visual Design Bench 15-second autoplay demo" width="100%"></a>
</p>

<sub>The 960×540, 20 fps WebP loops automatically. Click it to open the MP4 with audio (1280×720).</sub>

## How auto-trigger works

The agent reads only `name` and `description` from `SKILL.md` to decide whether to load this skill. The description packs four things into one line: the capability, English intent phrases, bilingual trigger words, and boundaries. That is why you can describe the task instead of calling a command.

The skill is selected when your request matches that intent. If it does not trigger, name it once explicitly, for example: “Use the Daedalus Deck skill to ...”. Then confirm that the installed folder is named `daedalus-deck`.

## Workflow

| Stage | Output | Done when |
|---|---|---|
| 1. Diagnose content and audience | Message, carrier, size | Both can guide layout |
| 2. Propose three directions | Three direction cards | Still different without color |
| 3. Choose | Reason and trade-off | Do not mix all three |
| 4. Structure and grid | Hierarchy, columns, type, spacing | Every element has an alignment line |
| 5. Produce | HTML / SVG / PNG / PPTX / WeChat HTML | Target carrier opens the file |
| 6. Readability and brand check | Check record | Three checks have evidence |
| 7. Export and paste test | Artifact, preview, check | Styles survive the paste |

## Quality gates

- The three directions differ in structure and strategy, not just hue.
- Every element sits on an alignment line.
- WeChat output uses inline styles only and is tested in the real editor.
- Contrast and colorblind checks are recorded, not assumed.

## Common failure modes

- Three “directions” that are the same poster in three colors.
- A beautiful mockup that cannot be exported or pasted.
- Text that is readable in the editor but breaks at the real placement size.
- Brand colors applied without checking contrast.

## Repository layout

```text
daedalus-deck/
├── SKILL.md                       # Auto-trigger entry and seven-stage workflow
├── README.md                     # This page (English)
├── README.zh-TW.md               # Traditional Chinese guide
├── README.zh-CN.md               # Simplified Chinese guide
├── LICENSE                        # AGPL-3.0
├── assets/
│   ├── banner.jpg                 # 1600×500 series banner
│   ├── demo.png                   # 1792×1024 key visual
│   ├── demo.mp4                   # 15-second, 720p demo (with audio)
│   └── demo.webp                   # 15-second autoplay WebP (20 fps)
├── references/
│   ├── visual-router.md           # Content type, ratio, output format, chart routing
│   ├── design-rules.md            # Three directions, grids, type, color, anti-AI look
│   └── wechat-layout.md           # Normalization, inline components, paste tests
└── examples/
    ├── prompts.md                 # Six prompts that route here
    └── theme-recipe.md            # Original WeChat theme and component recipe
```

## Independence

This repository is one self-contained folder. It has no runtime dependencies and no paid service. When a rendering tool is unavailable it degrades to direction cards, specifications, and checklists.

## Customization

You can change:

- Replace tokens and type scales in `references/design-rules.md` with your brand system.
- Change component colors in `references/wechat-layout.md` to match an existing account.
- Turn `examples/theme-recipe.md` into a reusable theme of your own.

Keep these invariants:

- Keep the `name`, single-line `description`, and `license: AGPL-3.0` frontmatter.
- Keep the rules that directions are not recolors and WeChat uses inline styles only.
- Keep the real-size and target-carrier checks before delivery.

## Mousai Atelier

Mousai Atelier is a set of ten independent, auto-triggering Agent Skills. Each folder installs and ships on its own; use only the ones you need.

| # | Skill | What it delivers |
|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | Shot tables, style locks, video prompts, edit QA |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 2D playable slice, sprites, level pacing, balance |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | Literature review, reading cards, drafts, review replies |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | Figure contracts, journal-style figures, editable PPTX |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | Topics, research, long-form drafts, de-AI editing |
| 06 | [**Daedalus Deck** (this project)](https://github.com/dirty1234dirty-dev/daedalus-deck) | Posters, infographics, decks, logos, article layout |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | Character sheets, style distillation, batch QC |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | Change plans, merge triage, diagrams, PR summaries |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush routes, checklists, handoff |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | SKILL.md, triggers, routing tests, evaluation, maintenance |

<!-- community:start -->
## Contributors and community

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/daedalus-deck/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/daedalus-deck&max=100&columns=14" alt="Daedalus Deck contributors" />
  </a>
</p>

[Full contributor list](https://github.com/dirty1234dirty-dev/daedalus-deck/graphs/contributors) · [Series contributors wall](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

This skill is polished by its community: trigger bug reports, extra examples, and documentation fixes all make it more reliable.

- [Contributing](CONTRIBUTING.md): bug reports, documentation fixes, examples, and pull requests
- [Code of Conduct](CODE_OF_CONDUCT.md): keep discussions professional and welcoming
- [Security policy](SECURITY.md): report vulnerabilities privately, never in a public issue
- [Support and sponsorship](SUPPORT.md): get help, discuss partnerships, sponsor the project
- [Discussions](https://github.com/dirty1234dirty-dev/daedalus-deck/discussions): ask questions, share usage, vote on the roadmap

If this project saves you time, star it, share it with someone who needs it, or support maintenance through [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) or [olithm.com/me](https://www.olithm.com/me) (credit top-ups are usable through the OlithmRouter relay and count as sponsorship).
<!-- community:end -->

## License

AGPL-3.0. See [LICENSE](LICENSE). You may use, modify, and redistribute this skill under the GNU Affero General Public License v3.0; if you make a modified version available over a network, you must offer its corresponding source.

## Made by OLITHM

[OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck) builds agent skills, LLM tooling, and cross-platform software. Visit [olithm.com](https://olithm.com/) for products, services, and support.

If this skill saves you time, star the repository or share it with someone who needs it.

---

## Star history

<p align="center">
  <a href="https://star-history.com/#dirty1234dirty-dev/daedalus-deck&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=dirty1234dirty-dev/daedalus-deck&type=Date&theme=dark">
      <img src="https://api.star-history.com/svg?repos=dirty1234dirty-dev/daedalus-deck&type=Date" alt="Star history of daedalus-deck" width="600">
    </picture>
  </a>
</p>

<details>
<summary>🔎 關鍵詞 / Keywords：視覺設計 Agent Skill · 海報 · 簡報 · 公眾號排版（點開展開）</summary>

**繁中**：視覺設計技能、設計 Agent Skill、海報、信息圖、簡報、PPT 設計、Logo 設計、圖表設計、公眾號排版、配色方案、視覺規範、品牌指引

**English**: visual design agent skill · poster design · infographic design · slide deck · ppt design · logo design · charts · wechat article layout · brand guidelines

</details>
