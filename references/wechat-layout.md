# 公眾號排版：正規化、組件與粘貼

**什麼時候讀**：要把文章、Markdown、Word、PDF 或純文字變成可直接粘貼到微信公眾號編輯器的 HTML 時。

**讀完能產出**：一份結構確認過的 Markdown、一套主題 token、可粘貼的內聯 HTML，以及一份粘貼與合規檢查記錄。

## 1. 流程總覽

```text
輸入 → 正規化為 Markdown → 結構確認 → 選主題 → 裝配組件 → 本機預覽 → 粘貼測試 → 交付
```

排版只改結構與樣式，不改事實、語氣與結論。任何需要改寫句子的地方，先標記給使用者確認。

## 2. 輸入正規化

### Markdown

直接使用。先移除剪藏工具留下的元資訊（原文連結、收藏時間、工具署名），這些不屬於正文。

### Word（.docx）

- 用可用的文件轉換工具取文字與圖片；沒有工具時，請使用者另存為 Markdown 或純文字。
- 標題樣式對應 `#`–`######`；粗體保留；清單轉 `-`；表格先轉列表或截圖，避免粘貼後錯位。
- 圖片解包到 `images/`，用相對路徑引用；交付時提醒使用者重新上傳到公眾號。

### PDF

- 分頁讀取，先刪頁眉、頁尾與純頁碼。
- 行尾沒有句末標點且下一行接續時，合併成段；有句末標點才分段。
- 標題用啟發式判斷：短行、前後空行、帶序號、與後文形成「短行＋長段」節奏。
- 圖表無法提取時，留 `【配圖：原 PDF 第 N 頁】` 佔位，並告知使用者。
- 雙欄 PDF 若語句錯亂，停下來請使用者提供單欄版本。

### 純文字

- 依語意切成 3–6 個主題塊；為每塊暫擬不超過 12 字的標題。
- 標題要說人話，不用「第一部分」這種空殼。
- 在結構確認時明說「這些標題是我擬的」，讓使用者可改。

### 結構確認

排版前給使用者掃一眼：

```text
識別出 5 個章節：01 …／02 …／03 …（其中 02、04 的標題是我暫擬的）
圖片 3 張，表格 1 個（已轉為列表）
結構正確嗎？
```

結構錯了，後面全錯。使用者說「直接排」時可跳過確認，但交付時要附決策說明。

## 3. 主題 token

先定一組變數，再組件。微信不支援 CSS 變數，所以 token 只是作者端的工作方式，輸出時要換成實際色值。

```css
:root {
  --ink: #1f2328;
  --muted: #6b7280;
  --line: #e5e7eb;
  --paper: #ffffff;
  --wash: #f6f8fa;
  --accent: #0f766e;
  --accent-soft: #ccfbf1;
  --radius: 10px;
  --body: 16px;
  --leading: 1.8;
}
```

| token | 用途 | 限制 |
|---|---|---|
| ink | 正文 | 與 paper 對比 ≥ 4.5:1 |
| muted | 註記、圖說 | 不用於正文 |
| line | 分隔線、邊框 | 1 px，不用深色 |
| wash | 引言卡、代碼底 | 與 ink 對比足夠 |
| accent | 章節編號、關鍵詞 | 全篇不超過三處大片使用 |
| accent-soft | 關鍵詞底、標籤 | 文字仍用 ink |

一篇文章只用一組 token。不要從不同主題各拿一個組件。

## 4. 平台限制

微信編輯器會過濾或重寫部分樣式。安全做法：

- 只用內聯 `style`。
- 只用 `section`、`p`、`span`、`strong`、`em`、`img`、`br` 等基礎標籤。
- 不用 `class`、`id`、`div`、`style` 區塊、`script`、外部 CSS。
- 不用 `position: fixed/absolute/sticky`、`float`、`@media`、`@keyframes`、`display: grid`。
- `display: flex` 只在必要時用，且準備好降級。
- 不用 CSS 變數 `var(--x)`；輸出前全部展開。
- 裝飾性空元素內放 `<span leaf=""><br></span>`，避免被剝樣式。
- 不要在 `<strong>` 上掛字級或底線；把樣式放在外層 `span`。
- 同一個 `p` 不要混多個字級；拆成多個 `p`。
- 內容區寬度約 677 px；左右留 10–16 px。
- 正文字級 15–17 px；標題不超過 24 px。
- 圖片用 `max-width:100%;height:auto;display:block;margin:0 auto`，不強制鋪滿。

## 5. 組件配方

以下皆為原創示例，使用同一組 token；實際輸出時把色值換成你的主題。

### 5.1 開頭引言卡

```html
<section style="margin:8px 12px 32px;padding:24px 20px;background:#F6F8FA;border-left:3px solid #0F766E;">
  <p style="margin:0 0 10px;font-size:12px;letter-spacing:2px;color:#6B7280;"><span leaf="">編者的話</span></p>
  <p style="margin:0;font-size:17px;line-height:1.7;color:#1F2328;"><span leaf="">一句話說清這篇要解決的問題，不重複標題。</span></p>
</section>
```

要點：引言是「觀點」，不是摘要；不要原樣複述標題；沒有署名就刪掉署名行。

### 5.2 章節編號標題

```html
<section style="margin:40px 12px 18px;">
  <p style="margin:0;font-size:12px;letter-spacing:2px;color:#0F766E;"><span leaf="">01</span></p>
  <p style="margin:6px 0 0;font-size:20px;line-height:1.35;font-weight:700;color:#1F2328;"><span leaf="">先砍掉一半議程</span></p>
</section>
```

要點：編號與標題分成兩個 `p`；標題寫判斷，不寫名詞；編號用兩位數保持對齊。

### 5.3 關鍵詞底線

```html
<p style="margin:0 0 18px;font-size:16px;line-height:1.8;color:#1F2328;">
  <span leaf="">把例會壓到 </span>
  <span style="border-bottom:2px solid #0F766E;font-weight:600;"><span leaf="">25 分鐘</span></span>
  <span leaf="">，先從議程開始。</span>
</p>
```

要點：底線掛在 `span`，不掛 `strong`；一句最多一個關鍵詞；不要用 absolute 畫底線。

### 5.4 目錄

```html
<section style="margin:0 12px 28px;padding:16px 18px;border:1px solid #E5E7EB;border-radius:10px;">
  <p style="margin:0 0 8px;font-size:13px;color:#6B7280;"><span leaf="">本文目錄</span></p>
  <p style="margin:0;font-size:15px;line-height:1.9;color:#1F2328;"><span leaf="">01 問題在哪<br>02 一張表怎麼填<br>03 什麼時候仍要開會</span></p>
</section>
```

要點：目錄只用文字，不做錨點（微信不保證支援）；章節少於三個時省略目錄。

### 5.5 代碼區塊

```html
<section style="margin:0 12px 24px;border-radius:10px;overflow:hidden;background:#1F2328;">
  <p style="margin:0;padding:8px 14px;background:#111827;font-size:12px;color:#9CA3AF;"><span leaf="">bash</span></p>
  <p style="margin:0;padding:12px 14px;font-family:Consolas,Monaco,monospace;font-size:13px;line-height:1.7;color:#E5E7EB;"><span leaf="">cp -R article.md article-copy.md</span></p>
</section>
```

要點：每行代碼一個 `p`，不用 `white-space:pre`；縮進用全角空格，不靠原始碼空白；代碼不套用中文全角標點規則。

### 5.6 圖片與圖說

```html
<section style="margin:0 12px 6px;border-radius:10px;overflow:hidden;">
  <img src="IMAGE_URL" style="max-width:100%;height:auto;display:block;margin:0 auto;">
</section>
<p style="margin:0 12px 24px;font-size:12px;line-height:1.5;color:#6B7280;text-align:center;"><span leaf="">圖說：一句話說明這張圖在證明什麼</span></p>
```

要點：圖片不裁切、不拉伸；圖說寫「證明什麼」，不是「圖片來源」而已；沒有圖說就刪掉該 `p`。

## 6. 裝配順序

1. 標題與引言卡。
2. 目錄（可選）。
3. 章節：編號、標題、正文、圖或代碼。
4. 結尾與行動。
5. 作者署名與版權（若有）。

- 一篇文章只用一套組件風格。
- 章節間距一致；不要第一章 40 px、第二章 16 px。
- 引用、提示、代碼各自用對應組件，不互相代替。
- 表格超過三欄時，改成列表或圖片，避免手機擠壓。

## 7. 粘貼測試

1. 產生 HTML 後，先在本機瀏覽器看 677 px 寬的預覽。
2. 複製預覽中的文章內容（不是整個頁面）。
3. 粘到微信編輯器，檢查：字級、顏色、底線、引言卡、圖片、間距、序號。
4. 在手機預覽再看一次。
5. 完成條件：主要樣式保留，沒有水平滾動，沒有文字被吃。

### 粘貼後常見問題

| 現象 | 可能原因 | 修正 |
|---|---|---|
| 底色消失 | 用了 class 或外部 CSS | 改成內聯樣式 |
| 底線不見 | 底線掛在 `strong` 上 | 移到外層 `span` |
| 空行變很高 | 裝飾元素被剝樣式 | 加 `<span leaf=""><br></span>` |
| 字級被改 | 同一 `p` 混多個字級 | 拆成多個 `p` |
| 圖片溢出 | 固定 width | 改 `max-width:100%` |
| 整段變成純文字 | 用了 `div` 或 `style` 區塊 | 改用 `section`／`p`／`span` |

### 降級方案

若粘貼多次仍失敗：

1. 移除所有 flex 與陰影，只留文字、色塊、邊框。
2. 移除裝飾性空元素，改用 `border-top` 分隔。
3. 把複雜卡片改成「引言＋粗體小標」的純文字結構。
4. 圖片改手動上傳，不用外鏈。
5. 最後仍失敗時，交付 Markdown 與樣式說明，讓使用者在編輯器手動套用。

## 8. 合規與禮貌

- 不冒充原創：引用要標來源，轉載要取得授權。
- 不使用未授權字體、圖片、GIF。
- 不製造假數據、假使用者見證、假媒體背書。
- 不把他人文章稍改幾句就當原創。
- 醫療、法律、投資內容加必要免責，但不假造專業資格。

## 9. 交付清單

- [ ] 已正規化為 Markdown，結構經確認。
- [ ] 只用一組主題 token。
- [ ] 全部樣式內聯，無 script、無外部 CSS。
- [ ] 內容寬度約 677 px，手機可讀。
- [ ] 引言、章節、關鍵詞、目錄、代碼、圖片組件一致。
- [ ] 粘貼測試完成，問題已記錄。
- [ ] 圖片與字體授權清楚。
- [ ] 需要時附上降級版 Markdown。
