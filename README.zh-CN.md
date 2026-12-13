<p align="center">
  <img src="assets/banner.jpg" alt="Daedalus Deck — Mousai Atelier 06" width="100%">
</p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/daedalus-deck"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-daedalus--deck-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-34D399?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <b>简体中文</b></p>

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/daedalus-deck/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/daedalus-deck?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/daedalus-deck/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# Daedalus Deck · 视觉设计台

> Mousai Atelier（缪思工坊）系列第 06 个项目 · 由 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck) 制作。


海报、信息图、演示文稿、Logo、图表、公众号排版。先路由，再定方向，最后才动手。

## OlithmRouter · 统一 LLM API 中转站

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — 统一 LLM API 中转站：一个 Key 接入 GPT、Claude、Gemini" width="100%">
    </picture>
  </a>
</div>

本系列技能由 OLITHM 制作与维护；Agent 要稳定跑起来，还需要一个可靠的模型入口。[**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck) 是 OLITHM 自营的 **统一 LLM API 中转站**：**一个 API Key、一个 Base URL**，同一个域名原生支持 **OpenAI、Anthropic、Gemini** 三种协议，接入 GPT、Claude、Gemini、Grok、DeepSeek、GLM、Kimi 等模型。Codex、Claude Code、Gemini CLI、OpenCode 只改一行 Base URL 即可使用；稳定分组可用率 99%+，上游真出错才自动切换，模型绝不降级，按量计费、逐条可查。

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck"><img alt="官网" src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck"><img alt="模型广场" src="https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B%E5%BB%A3%E5%A0%B4-%E5%8D%B3%E6%99%82%E5%83%B9%E6%A0%BC-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck"><img alt="API 文档" src="https://img.shields.io/badge/API%20%E6%96%87%E6%AA%94-%E5%BF%AB%E9%80%9F%E9%96%8B%E5%A7%8B-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="Windows 客户端" src="https://img.shields.io/badge/Windows%20%E5%AE%A2%E6%88%B6%E7%AB%AF-%E4%B8%80%E9%8D%B5%E9%85%8D%E7%BD%AE-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## 这是什么

Daedalus Deck 是一个独立的 Agent Skill，处理视觉成品的决策与制作：

- **先路由**：判断内容该做成海报、信息图、演示文稿、封面、图表还是文章排版，并选比例与格式。
- **三个方向**：每个方向有不同的主张、结构、字体与色彩策略，不是同一版换色。
- **可实作**：网格、字级阶梯、间距与色彩 token 都写清楚，成品能交给人接手。
- **能粘贴**：公众号排版只用内联样式，交付前在编辑器实际粘贴测试。
- **有检查**：可读性、对比、色盲、品牌与平台限制各有记录。

适合：内容创作者、产品与行销人员、独立开发者、需要快速产出视觉提案的人。

不适合：论文配图与期刊规范、动画与视频剪辑、前端功能开发、商标注册与法律审查、冒用真实品牌识别的工作。

## 30 秒安装

把整个文件夹放进 Agent 的 skills 目录，并改名为技能名 `daedalus-deck`。

```bash
# 取得项目
git clone https://github.com/dirty1234dirty-dev/daedalus-deck.git

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R daedalus-deck ~/.claude/skills/daedalus-deck

# Codex
mkdir -p ~/.codex/skills
cp -R daedalus-deck ~/.codex/skills/daedalus-deck

# OpenCode（项目内）
mkdir -p .opencode/skills
cp -R daedalus-deck .opencode/skills/daedalus-deck
```

其他支持 Agent Skills 的客户端（Cursor、Gemini CLI、Qoder、Hermes 等），把文件夹放进它的 skills 目录即可，路径以官方文档为准。安装后开新会话，直接说需求，Agent 会依 `description` 自动加载。

不需要 npm、npx 或任何套件管理器；这个技能没有运行期依赖。

## 快速开始

```text
帮这篇文章做公众号排版，要能直接粘贴到编辑器
设计一张产品发布海报，给我配色方案
把这组数据做成 HTML 图表
```

第一句会先范式文章、确认章节，再装配内联组件；第二句会先问投放尺寸，再给三个方向；第三句会先确认比较目的与数据来源，再选图型。

## 演示

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Daedalus Deck 15 秒自动播放演示" width="100%"></a>
</p>

960×540、20 fps 的 WebP 会自动循环播放；[点击打开有声 MP4](assets/demo.mp4)（1280×720，附原创环境音）。

画面为以生成式工具制作的原创示意，用来说明工作流与交付型态；视频由主视觉的慢速运镜、功能字幕与进度条构成，不是实际软件接口，也不含第三方商标图像或素材。

## 自动触发怎么运作

Agent 启动时只读 `name` 与 `description`。Daedalus Deck 的描述包含：

1. 能力：版面、海报、封面、信息图、图表、演示文稿、Logo、品牌规范、公众号排版。
2. 英文意图：layout, poster, cover, infographic, chart, slide deck, logo, brand guideline, WeChat styling。
3. 触发词：排版、海报、封面设计、信息图、图表设计、演示文稿、PPT 设计、Logo、公众号排版、配色方案、HTML 图表、视觉设计、视觉规范、品牌。

要缩小范围，改 `SKILL.md` 的 description，不必动工作流。要避免误触发，把「论文配图」「动画」这类词从描述移除。只想要手动控制时，明确说「使用 daedalus-deck」。

## 工作流

| 阶段 | 产出 | 完成条件 |
|---|---|---|
| 1 诊断内容与受众 | 一句主要消息、载体、尺寸 | 两者都能指导版面 |
| 2 提三个方向 | 三张方向卡 | 去掉颜色仍不同 |
| 3 选定方向 | 选择理由与牺牲 | 不混用三个方向 |
| 4 结构与网格 | 层级、栏数、字级、间距 | 每个元素都有对齐线 |
| 5 产出成品 | HTML／SVG／PNG／PPTX／微信 HTML | 目标载体能打开 |
| 6 可读性与品牌检查 | 检查记录 | 三项检查都有证据 |
| 7 导出与粘贴测试 | 成品、预览、检查 | 粘贴后样式保留 |

## 目录结构

```text
daedalus-deck/
├── SKILL.md                       # 自动触发入口与七步工作流
├── README.md                     # English guide
├── README.zh-TW.md               # 你在读的这一页
├── README.zh-CN.md               # 简体中文版
├── LICENSE                        # AGPL-3.0
├── assets/
│   ├── banner.jpg              # 1600×500 系列 banner
│   ├── demo.png                   # 1792×1024 主视觉
│   ├── demo.mp4                   # 15 秒、720p 演示视频（有声）
│   └── demo.webp                   # 15 秒自动播放 WebP（20 fps）
├── references/
│   ├── visual-router.md           # 内容型态、比例、输出格式、图表路由
│   ├── design-rules.md            # 三个方向、网格、字级、色彩、反 AI 感
│   └── wechat-layout.md           # 范式、内联组件、粘贴测试与降级
└── examples/
    ├── prompts.md                 # 六条会路由到本技能的 prompt
    └── theme-recipe.md            # 原创公众号主题与组件配方
```

## 独立性

Daedalus Deck 是 Mousai Atelier 系列的一员，但完全独立：自带 LICENSE、方法文档、范例与检查清单，不引用其他项目的相对路径，不安装其他技能也能走完七步。版本、更新与发布都以本文件夹为单位；你可以只带走这一个文件夹，`git init` 成自己的仓库。

没有影像工具时，技能会降级为方向卡、HTML／SVG 版式与检查清单；没有演示文稿工具时，会交付大纲、母片规格与逐页内容，不假装已产出 PPTX。

## 客制化

可以改：

- `references/design-rules.md` 的 token 与字级阶梯，换成你的品牌系统。
- `references/wechat-layout.md` 的组件色值，对齐既有公众号风格。
- `examples/theme-recipe.md`，做成你自己的主题并保存重用。

不要破坏：

- frontmatter 的 `name`、单行 `description` 与 `license: AGPL-3.0`。
- 「三个方向不是换色」与「公众号只用内联样式」两条硬规则。
- 交付前在真实尺寸与目标载体检查，不只看编辑器。
- 不加入对其他技能或付费服务的硬依赖。

## 系列导览

十个项目彼此独立；你现在看的是第 06 个。只安装这一个也能完整运作。

| # | 项目 | 一句话 |
|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | 把故事、口播、需求变成有镜头语言的动画与视频提示词 |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 从游戏企划到 2D 可玩原型，管手感、关卡与数值 |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | 学术检索、精读、写作、润色、审稿回复的完整流水线 |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | 论文配图从分析、定风格、出图到可编辑 PPT |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | 选题、调研、写稿、去 AI 味、一稿多平台 |
| 06 | **Daedalus Deck**（本项目） | 海报、信息图、演示文稿、Logo、公众号排版的视觉决策 |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | 角色设置、风格蒸馏、漫画分页与批量出图质检 |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | 变更计划、合并冲突、架构图、HTML 原型与 PR 梳理 |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush 的制作路线、检查表与交接 |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | 打造、验证、评测、维护你自己的 Agent Skill |

## 由 OLITHM 制作

<p align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck"><img src="https://img.shields.io/badge/OLITHM-olithm.com-34D399?style=for-the-badge&logo=googlechrome&logoColor=white" alt="OLITHM 官方网站"></a>
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories"><img src="https://img.shields.io/badge/GitHub-更多项目-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="更多项目"></a>
</p>

Mousai Atelier 是 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck) 的开源 Agent Skills 系列。若你需要 LLM API 中转、下载工具、自动化或客制技能，欢迎从官网开始。

<!-- community:start -->
## 贡献者与社群

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/daedalus-deck/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/daedalus-deck&max=100&columns=14" alt="Daedalus Deck · 视觉设计工坊 贡献者" />
  </a>
</p>

[完整贡献名单](https://github.com/dirty1234dirty-dev/daedalus-deck/graphs/contributors) · [系列贡献墙](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

这个技能由社群一起打磨：回报触发错误、补充范例、修正文档，都会让它更可靠。

- [参与贡献](CONTRIBUTING.md)：问题回报、文档修正、范例补充、PR
- [行为准则](CODE_OF_CONDUCT.md)：让讨论保持专业与友善
- [安全性政策](SECURITY.md)：漏洞请私下回报，不要开公开 Issue
- [支持与赞助](SUPPORT.md)：取得协助、企业合作、赞助这个项目
- [Discussions](https://github.com/dirty1234dirty-dev/daedalus-deck/discussions)：提问、分享用法、投票选下一批功能

如果这个项目帮你省下时间，欢迎按 Star、分享给需要的人，或通过 [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) 或 [olithm.com/me](https://www.olithm.com/me)（充值额度可同时用于 OlithmRouter 中转，也视为赞助） 支持后续维护。
<!-- community:end -->

## 授权

本项目以 GNU AGPL-3.0 授权发布。所有文本、示例与程序均为原创；项目内不含其他项目的代码，也不标注来源。可自由使用、修改与再发布；若将修改版作为网络服务提供，必须依 AGPL 提供对应源码。

## English summary

Daedalus Deck is a standalone Agent Skill for visual design decisions and production: routing content to posters, infographics, decks, covers, logos, charts, or WeChat article layouts; proposing three genuinely distinct directions; defining grids, type scales, spacing, and semantic color; and checking readability, contrast, colorblind safety, and brand consistency. It ships inline-style WeChat components with paste testing and fallbacks. It works without other projects or paid services and degrades to direction cards, specs, and checklists. Licensed AGPL-3.0.

---

<details>
<summary>🔎 关键词 / Keywords：视觉设计 Agent Skill · 海报 · 演示文稿 · 公众号排版（点开展开）</summary>

**繁中**：视觉设计技能、设计 Agent Skill、海报、信息图、演示文稿、PPT 设计、Logo 设计、图表设计、公众号排版、配色方案、视觉规范、品牌指引

**English**: visual design agent skill · poster design · infographic design · slide deck · ppt design · logo design · charts · wechat article layout · brand guidelines

</details>
