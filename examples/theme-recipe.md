# 公眾號主題配方：霧青編輯風（原創示例）

> 這是一份可複製的主題配方，不是任何既有品牌或模板。色彩、組件與文案示例均為原創；使用前請換成你的內容。

## 設計主張

霧青作唯一強調色，白底、細線、大留白。適合方法、產品筆記與深度短文；不適合促銷與高飽和活動頁。

## Token

微信不支援 CSS 變數，以下只用於作者端整理；輸出 HTML 前要展開成實際色值。

```css
:root {
  --ink: #1F2328;
  --muted: #6B7280;
  --line: #E5E7EB;
  --paper: #FFFFFF;
  --wash: #F6F8FA;
  --accent: #0F766E;
  --accent-soft: #CCFBF1;
  --radius: 10px;
  --body-size: 16px;
  --leading: 1.8;
  --measure: 677px;
  --font: -apple-system, BlinkMacSystemFont, "PingFang TC", "Microsoft JhengHei", sans-serif;
  --mono: Consolas, Monaco, monospace;
}
```

| Token | 值 | 用途 |
|---|---|---|
| ink | `#1F2328` | 正文、標題 |
| muted | `#6B7280` | 圖說、目錄標籤 |
| line | `#E5E7EB` | 邊框、分隔線 |
| wash | `#F6F8FA` | 引言底、代碼外框 |
| accent | `#0F766E` | 章節編號、關鍵詞底線 |
| accent-soft | `#CCFBF1` | 標籤底 |

## 文章骨架

1. 標題（不放在 HTML 內，交給編輯器）。
2. 引言卡：一句觀點。
3. 目錄：三個以上章節才放。
4. 章節：編號、判斷式標題、正文。
5. 代碼或圖片：依內容插入。
6. 結尾：一個行動。

## 組件 1：引言卡

```html
<section style="margin:8px 12px 32px;padding:24px 20px;background:#F6F8FA;border-left:3px solid #0F766E;">
  <p style="margin:0 0 10px;font-size:12px;letter-spacing:2px;color:#6B7280;"><span leaf="">編者的話</span></p>
  <p style="margin:0;font-size:17px;line-height:1.7;color:#1F2328;"><span leaf="">把「交接」從一場會議，變成一張每個人都能補一欄的表。</span></p>
</section>
```

文案規則：引言說觀點，不摘要全文；不重複標題關鍵詞三次以上。

## 組件 2：章節標題

```html
<section style="margin:40px 12px 18px;">
  <p style="margin:0;font-size:12px;letter-spacing:2px;color:#0F766E;"><span leaf="">02</span></p>
  <p style="margin:6px 0 0;font-size:20px;line-height:1.35;font-weight:700;color:#1F2328;"><span leaf="">只留四欄，其他都刪</span></p>
</section>
```

## 組件 3：關鍵詞底線

```html
<p style="margin:0 0 18px;font-size:16px;line-height:1.8;color:#1F2328;">
  <span leaf="">先寫「下週要做」，再寫「本週完成」，順序反了，<span style="border-bottom:2px solid #0F766E;font-weight:600;">交接就會變成回顧</span>。</span>
</p>
```

## 組件 4：標籤

```html
<p style="margin:0 0 16px;">
  <span style="display:inline-block;padding:2px 8px;border-radius:4px;background:#CCFBF1;color:#0F766E;font-size:12px;font-weight:600;"><span leaf="">示例</span></span>
</p>
```

## 組件 5：目錄卡

```html
<section style="margin:0 12px 28px;padding:16px 18px;border:1px solid #E5E7EB;border-radius:10px;">
  <p style="margin:0 0 8px;font-size:13px;color:#6B7280;"><span leaf="">本文目錄</span></p>
  <p style="margin:0;font-size:15px;line-height:1.9;color:#1F2328;"><span leaf="">01 問題在哪<br>02 四欄怎麼填<br>03 何時仍要開會</span></p>
</section>
```

## 使用規則

- 一篇文章只使用這一套；不要混入其他主題的引言卡或章節樣式。
- 強調色大片使用不超過三處；其餘用粗體或底線。
- 每段最多一個關鍵詞底線。
- 圖片寬度不超過 677 px，使用 `max-width:100%`。
- 所有 `class` 改為內聯樣式；輸出前展開 token。
- 裝飾性空元素加 `<span leaf=""><br></span>`，避免粘貼後被剝樣式。
- 粘貼後在手機預覽檢查一次，再交付。
