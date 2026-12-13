<p align="center">
  <img src="assets/banner.jpg" alt="Daedalus Deck — Mousai Atelier 06" width="100%">
</p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/daedalus-deck"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-daedalus--deck-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-34D399?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
</p>

<p align="center"><a href="README.md">English</a> · <b>繁體中文</b> · <a href="README.zh-CN.md">简体中文</a></p>

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/daedalus-deck/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/daedalus-deck?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/daedalus-deck/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# Daedalus Deck · 視覺設計台

> Mousai Atelier（繆思工坊）系列第 06 個專案 · 由 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck) 製作。


海報、信息圖、簡報、Logo、圖表、公眾號排版。先路由，再定方向，最後才動手。

## OlithmRouter · 統一 LLM API 中轉站

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — 統一 LLM API 中轉站：一個 Key 接入 GPT、Claude、Gemini" width="100%">
    </picture>
  </a>
</div>

本系列技能由 OLITHM 製作與維護；Agent 要穩定跑起來，還需要一個可靠的模型入口。[**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck) 是 OLITHM 自營的 **統一 LLM API 中轉站**：**一個 API Key、一個 Base URL**，同一個域名原生支援 **OpenAI、Anthropic、Gemini** 三種協議，接入 GPT、Claude、Gemini、Grok、DeepSeek、GLM、Kimi 等模型。Codex、Claude Code、Gemini CLI、OpenCode 只改一行 Base URL 即可使用；穩定分組可用率 99%+，上游真出錯才自動切換，模型絕不降級，按量計費、逐條可查。

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck"><img alt="官網" src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck"><img alt="模型廣場" src="https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B%E5%BB%A3%E5%A0%B4-%E5%8D%B3%E6%99%82%E5%83%B9%E6%A0%BC-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck"><img alt="API 文檔" src="https://img.shields.io/badge/API%20%E6%96%87%E6%AA%94-%E5%BF%AB%E9%80%9F%E9%96%8B%E5%A7%8B-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="Windows 客戶端" src="https://img.shields.io/badge/Windows%20%E5%AE%A2%E6%88%B6%E7%AB%AF-%E4%B8%80%E9%8D%B5%E9%85%8D%E7%BD%AE-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## 這是什麼

Daedalus Deck 是一個獨立的 Agent Skill，處理視覺成品的決策與製作：

- **先路由**：判斷內容該做成海報、信息圖、簡報、封面、圖表還是文章排版，並選比例與格式。
- **三個方向**：每個方向有不同的主張、結構、字體與色彩策略，不是同一版換色。
- **可實作**：網格、字級階梯、間距與色彩 token 都寫清楚，成品能交給人接手。
- **能粘貼**：公眾號排版只用內聯樣式，交付前在編輯器實際粘貼測試。
- **有檢查**：可讀性、對比、色盲、品牌與平台限制各有記錄。

適合：內容創作者、產品與行銷人員、獨立開發者、需要快速產出視覺提案的人。

不適合：論文配圖與期刊規範、動畫與影片剪輯、前端功能開發、商標註冊與法律審查、冒用真實品牌識別的工作。

## 30 秒安裝

把整個資料夾放進 Agent 的 skills 目錄，並改名為技能名 `daedalus-deck`。

```bash
# 取得專案
git clone https://github.com/dirty1234dirty-dev/daedalus-deck.git

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R daedalus-deck ~/.claude/skills/daedalus-deck

# Codex
mkdir -p ~/.codex/skills
cp -R daedalus-deck ~/.codex/skills/daedalus-deck

# OpenCode（專案內）
mkdir -p .opencode/skills
cp -R daedalus-deck .opencode/skills/daedalus-deck
```

其他支援 Agent Skills 的客戶端（Cursor、Gemini CLI、Qoder、Hermes 等），把資料夾放進它的 skills 目錄即可，路徑以官方文件為準。安裝後開新會話，直接說需求，Agent 會依 `description` 自動載入。

不需要 npm、npx 或任何套件管理器；這個技能沒有執行期依賴。

## 快速開始

```text
幫這篇文章做公眾號排版，要能直接粘貼到編輯器
設計一張產品發布海報，給我配色方案
把這組數據做成 HTML 圖表
```

第一句會先正規化文章、確認章節，再裝配內聯組件；第二句會先問投放尺寸，再給三個方向；第三句會先確認比較目的與數據來源，再選圖型。

## 演示

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Daedalus Deck 15 秒自動播放演示" width="100%"></a>
</p>

960×540、20 fps 的 WebP 會自動循環播放；[點擊開啟有聲 MP4](assets/demo.mp4)（1280×720，附原創環境音）。

畫面為以生成式工具製作的原創示意，用來說明工作流與交付型態；影片由主視覺的慢速運鏡、功能字幕與進度條構成，不是實際軟體介面，也不含第三方商標圖像或素材。

## 自動觸發怎麼運作

Agent 啟動時只讀 `name` 與 `description`。Daedalus Deck 的描述包含：

1. 能力：版面、海報、封面、信息圖、圖表、簡報、Logo、品牌規範、公眾號排版。
2. 英文意圖：layout, poster, cover, infographic, chart, slide deck, logo, brand guideline, WeChat styling。
3. 觸發詞：排版、海報、封面設計、信息圖、圖表設計、簡報、PPT 設計、Logo、公眾號排版、配色方案、HTML 圖表、視覺設計、視覺規範、品牌。

要縮小範圍，改 `SKILL.md` 的 description，不必動工作流。要避免誤觸發，把「論文配圖」「動畫」這類詞從描述移除。只想要手動控制時，明確說「使用 daedalus-deck」。

## 工作流

| 階段 | 產出 | 完成條件 |
|---|---|---|
| 1 診斷內容與受眾 | 一句主要訊息、載體、尺寸 | 兩者都能指導版面 |
| 2 提三個方向 | 三張方向卡 | 去掉顏色仍不同 |
| 3 選定方向 | 選擇理由與犧牲 | 不混用三個方向 |
| 4 結構與網格 | 層級、欄數、字級、間距 | 每個元素都有對齊線 |
| 5 產出成品 | HTML／SVG／PNG／PPTX／微信 HTML | 目標載體能開啟 |
| 6 可讀性與品牌檢查 | 檢查記錄 | 三項檢查都有證據 |
| 7 匯出與粘貼測試 | 成品、預覽、檢查 | 粘貼後樣式保留 |

## 目錄結構

```text
daedalus-deck/
├── SKILL.md                       # 自動觸發入口與七步工作流
├── README.md                     # English guide
├── README.zh-TW.md               # 你在讀的這一頁
├── README.zh-CN.md               # 简体中文版
├── LICENSE                        # AGPL-3.0
├── assets/
│   ├── banner.jpg              # 1600×500 系列 banner
│   ├── demo.png                   # 1792×1024 主視覺
│   ├── demo.mp4                   # 15 秒、720p 演示影片（有聲）
│   └── demo.webp                   # 15 秒自動播放 WebP（20 fps）
├── references/
│   ├── visual-router.md           # 內容型態、比例、輸出格式、圖表路由
│   ├── design-rules.md            # 三個方向、網格、字級、色彩、反 AI 感
│   └── wechat-layout.md           # 正規化、內聯組件、粘貼測試與降級
└── examples/
    ├── prompts.md                 # 六條會路由到本技能的 prompt
    └── theme-recipe.md            # 原創公眾號主題與組件配方
```

## 獨立性

Daedalus Deck 是 Mousai Atelier 系列的一員，但完全獨立：自帶 LICENSE、方法文件、範例與檢查清單，不引用其他專案的相對路徑，不安裝其他技能也能走完七步。版本、更新與發布都以本資料夾為單位；你可以只帶走這一個資料夾，`git init` 成自己的倉庫。

沒有影像工具時，技能會降級為方向卡、HTML／SVG 版式與檢查清單；沒有簡報工具時，會交付大綱、母片規格與逐頁內容，不假裝已產出 PPTX。

## 客製化

可以改：

- `references/design-rules.md` 的 token 與字級階梯，換成你的品牌系統。
- `references/wechat-layout.md` 的組件色值，對齊既有公眾號風格。
- `examples/theme-recipe.md`，做成你自己的主題並保存重用。

不要破壞：

- frontmatter 的 `name`、單行 `description` 與 `license: AGPL-3.0`。
- 「三個方向不是換色」與「公眾號只用內聯樣式」兩條硬規則。
- 交付前在真實尺寸與目標載體檢查，不只看編輯器。
- 不加入對其他技能或付費服務的硬依賴。

## 系列導覽

十個專案彼此獨立；你現在看的是第 06 個。只安裝這一個也能完整運作。

| # | 專案 | 一句話 |
|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | 把故事、口播、需求變成有鏡頭語言的動畫與影片提示詞 |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 從遊戲企劃到 2D 可玩原型，管手感、關卡與數值 |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | 學術檢索、精讀、寫作、潤色、審稿回覆的完整流水線 |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | 論文配圖從分析、定風格、出圖到可編輯 PPT |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | 選題、調研、寫稿、去 AI 味、一稿多平台 |
| 06 | **Daedalus Deck**（本專案） | 海報、信息圖、簡報、Logo、公眾號排版的視覺決策 |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | 角色設定、風格蒸餾、漫畫分頁與批量出圖質檢 |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | 變更計畫、合併衝突、架構圖、HTML 原型與 PR 梳理 |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush 的製作路線、檢查表與交接 |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | 打造、驗證、評測、維護你自己的 Agent Skill |

## 由 OLITHM 製作

<p align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck"><img src="https://img.shields.io/badge/OLITHM-olithm.com-34D399?style=for-the-badge&logo=googlechrome&logoColor=white" alt="OLITHM 官方網站"></a>
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories"><img src="https://img.shields.io/badge/GitHub-更多專案-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="更多專案"></a>
</p>

Mousai Atelier 是 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=daedalus-deck) 的開源 Agent Skills 系列。若你需要 LLM API 中轉、下載工具、自動化或客製技能，歡迎從官網開始。

<!-- community:start -->
## 貢獻者與社群

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/daedalus-deck/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/daedalus-deck&max=100&columns=14" alt="Daedalus Deck · 視覺設計工坊 貢獻者" />
  </a>
</p>

[完整貢獻名單](https://github.com/dirty1234dirty-dev/daedalus-deck/graphs/contributors) · [系列貢獻牆](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

這個技能由社群一起打磨：回報觸發錯誤、補充範例、修正文件，都會讓它更可靠。

- [參與貢獻](CONTRIBUTING.md)：問題回報、文件修正、範例補充、PR
- [行為準則](CODE_OF_CONDUCT.md)：讓討論保持專業與友善
- [安全性政策](SECURITY.md)：漏洞請私下回報，不要開公開 Issue
- [支援與贊助](SUPPORT.md)：取得協助、企業合作、贊助這個專案
- [Discussions](https://github.com/dirty1234dirty-dev/daedalus-deck/discussions)：提問、分享用法、投票選下一批功能

如果這個專案幫你省下時間，歡迎按 Star、分享給需要的人，或透過 [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) 或 [olithm.com/me](https://www.olithm.com/me)（充值額度可同時用於 OlithmRouter 中轉，也視為贊助） 支持後續維護。
<!-- community:end -->

## 授權

本專案以 GNU AGPL-3.0 授權發布。所有文字、示例與程式均為原創；專案內不含其他專案的程式碼，也不標註來源。可自由使用、修改與再發布；若將修改版作為網路服務提供，必須依 AGPL 提供對應原始碼。

## English summary

Daedalus Deck is a standalone Agent Skill for visual design decisions and production: routing content to posters, infographics, decks, covers, logos, charts, or WeChat article layouts; proposing three genuinely distinct directions; defining grids, type scales, spacing, and semantic color; and checking readability, contrast, colorblind safety, and brand consistency. It ships inline-style WeChat components with paste testing and fallbacks. It works without other projects or paid services and degrades to direction cards, specs, and checklists. Licensed AGPL-3.0.

---

<details>
<summary>🔎 關鍵詞 / Keywords：視覺設計 Agent Skill · 海報 · 簡報 · 公眾號排版（點開展開）</summary>

**繁中**：視覺設計技能、設計 Agent Skill、海報、信息圖、簡報、PPT 設計、Logo 設計、圖表設計、公眾號排版、配色方案、視覺規範、品牌指引

**English**: visual design agent skill · poster design · infographic design · slide deck · ppt design · logo design · charts · wechat article layout · brand guidelines

</details>
