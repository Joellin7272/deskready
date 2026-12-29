# Deskready 設計規格（Claude 設計，2026-12-29）
免費工具網站，英文、國際市場、GitHub Pages 靜態站、單檔 HTML 每頁。
品牌：Paper #F6F3EA 底、卡片 #FFFDF7、Ink #202522、Sage #84958A、線條 #E5E0D2、Marker #B9DC54 一頁只用一處、Deep #2F4A3E 印章。標題 Source Serif 4、內文 Source Sans 3、Prompt 輸出 IBM Plex Mono（Google Fonts）。編輯室感：1px 細線、大量留白、左對齊、圓角≤6px、不用漸層/玻璃擬態/紫藍AI配色/圖庫照片。
## 資訊架構
/ 首頁；/prompts/ 總覽；/prompts/email/ /prompts/meeting-agenda/ /prompts/performance-review/（第一階段）；/headshots/ 比較頁；/headshots/linkedin-photo-cropper/ 裁切工具；/about/ /affiliate-disclosure/ /privacy/；sitemap.xml robots.txt 404.html
每頁 folder/index.html，CSS/JS 內嵌。情境頁上方 <script type="application/json" id="scenario"> 存欄位與 prompt 模板，產生器 JS 共用邏輯複製到每頁。
## 首頁
Hero H1「Copy-ready AI prompts for real work.」marker 底線只在 real work。情境搜尋框+快捷按鈕。情境矩陣三組卡片 Management/Finance/Communication（未上線情境標 Coming soon 不連假連結）。前後對照（模糊prompt灰綠 vs 結構化prompt墨黑）。三步驟 Pick→Fill→Copy。Headshot 區塊左右入口。信任列 No sign-up / Nothing leaves your browser / Free。Footer 聯盟揭露短句+內部連結。
## Prompt Generator
左右兩欄左表單右即時預覽，手機預覽在下方。chips 選子情境變體。4-6欄位附預設範例值，不填可複製。進階收合：Target model ChatGPT/Claude（Claude版XML標籤）、Ask clarifying questions 勾選、Concise/Detailed。預覽等寬字、變數 marker 底標。Copy prompt 主按鈕+toast。Share link 用 URL hash 存表單。績效頁隱私提示 Don't paste names/IDs。複製後 Related prompts 卡。
每情境至少3變體、模板內容要真的好用（角色/背景/目標/限制/輸出格式結構）。
## Headshot 比較頁
H1 Best AI Headshot Generators (2027)；H1下第一行聯盟揭露。Quick verdict 卡（Best overall/budget/teams/privacy）但標明 Testing in progress、價格查證日期，CTA 連結先用 # 佔位並註明 affiliate link coming。比較表欄位：價格/張數/交付時間/需上傳照片數/退款/資料刪除。廠商：HeadshotPro、Aragon AI、BetterPic、Fotor AI Headshot（價格寫查證當日公開價，查不到寫 Check site）。誠實標示尚未實測、排名依公開資訊。免費替代方案區塊連裁切工具。FAQ。聯盟連結 rel="sponsored nofollow"。
## 裁切工具
上傳照片、拖曳縮放、圓形遮罩預覽、模擬 LinkedIn 大圖與留言小圖、匯出 800x800 JPG，Canvas 本機處理不上傳。下方 CTA 連比較頁。
## SEO 每頁
title 情境+Prompt Generator for ChatGPT & Claude (Free)；meta 150字內；H1；導言40-60字；工具首屏；H2 Example output/How to use/Prompt variants/Tips/FAQ；FAQPage+WebApplication+BreadcrumbList schema JSON-LD；canonical 用 https://joellin7272.github.io/deskready/ 路徑；OG 基本標籤；lang=en；Last updated 日期。
