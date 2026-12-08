# esun-shorts-grok-workflow

**English summary.** I run a team of Grok Bot assistants (AI agents that each have their own computer, memory and scheduled routines) to produce weekly AI-generated 9:16 short videos for **一舜 e‧SUN**, a Taiwanese air-purifier brand. The brand is marketed by 志勝科技 C-SUN, the authorized dealer. The pipeline goes from marketing brief → script and prompt pack → image/video generation (including Grok Imagine image-to-video) → editing (captions, title cards, voice-over, music, platform safe zones) → publishing and scheduling on the FB page「IOI 空氣體驗館」, IG @csun.air and YouTube「E.Sun一舜科技」→ GA4 weekly analysis → next week's brief. This repo documents that workflow, the bot roster, reusable prompt templates and real output links.

> 品牌寫法：一律寫「**e‧SUN**」（e 小寫、SUN 大寫、中間是間隔號 ‧）。

---

## 這是什麼

我負責志勝科技 C-SUN／一舜 e‧SUN 專案的社群行銷，每週用 AI 製作 9:16 直式短影音。我把工作拆給一組 **Grok Bot 助手**：每個助手負責流程中的一段（企劃腳本、生成畫面、剪輯後製、發布排程、GA4 週報、官網），我會審稿、決定方向，並核准每一次發布。

2026 年 12 月的例子：依兩份行銷建議報告，排出 12/02–12/30 每週三、五各 1 支、每支 15 秒的 FB Reels，共 9 支。每支都有素材包，內容是：
- 兩張情境圖（0–5 秒、5–10 秒，畫面上沒有產品，也沒有文字）
- 第三段用的官方產品圖（10–15 秒）
- 影片生成提示詞
- Hook 字卡、字幕、CTA
- 帶 UTM 的導流連結
- Hashtags

**經營的頻道**

| 頻道 | 帳號 |
|---|---|
| Facebook 粉專 | IOI 空氣體驗館 |
| Instagram | [@csun.air](https://www.instagram.com/csun.air/) |
| YouTube | [E.Sun一舜科技 @Esunair](https://www.youtube.com/@Esunair) |
| 官網（EasyStore） | [csunair.com](https://csunair.com) |

## 流程圖

```mermaid
flowchart LR
    A["① 企劃<br/>行銷建議報告 → 每週主題<br/>（週三／週五）"] --> B["② 腳本與素材包<br/>Hook 字卡・口白・字幕・CTA<br/>情境圖＋官方產品圖<br/>生成提示詞"]
    B --> C["③ 生成畫面<br/>Grok Imagine 圖生影片（0–10 秒）<br/>其他影片模型：MiniMax H3 提示詞、LTX"]
    C --> D["④ 產品段合成<br/>官方產品圖以程式合成<br/>不讓 AI 重繪機身"]
    D --> E["⑤ 剪輯後製<br/>字卡・字幕・旁白・配樂<br/>避開平台安全區"]
    E --> F{"Luke 審稿"}
    F -- "修改" --> E
    F -- "通過" --> G["⑥ 發布／排程<br/>FB IOI 空氣體驗館<br/>IG @csun.air<br/>YouTube @Esunair"]
    G --> H["⑦ 成效分析<br/>GA4 週報＋社群數據"]
    H --> A
```

## 一支 15 秒 Reels 的結構

| 時間 | 畫面 | 文字 |
|---|---|---|
| 0–3 秒 | 情境圖生成的鏡頭（問題氛圍） | Hook 字卡 |
| 3–10 秒 | 情境圖生成的鏡頭 | 重點字幕（依口白拆行） |
| 10–15 秒 | 官方產品圖合成，鏡頭緩慢推近 | CTA 字卡＋e‧SUN Logo |

## 助手分工表

| 助手（Grok Bot） | 在流程中的角色 | 實際做過的事（依據對話與工作檔） |
|---|---|---|
| csun video | 腳本與影片製作 | 做 e‧SUN B1 寵物家庭情境短影音（25.5 秒版與 60 秒加長版），官方 B1 產品圖用合成方式放進場景 |
| c sun video(社群) | 社群短影音腳本與品牌規範檢查 | 依分鏡腳本做 15 秒影片；生成前先指出提示詞違反品牌規範的地方（例如使用前後對比、虛構氣流、官方產品圖不能 AI 重繪） |
| csun reel-grok image | 用 Grok Imagine 生成畫面 | 12/2〈空污季：室內 PM2.5 標準是多少？〉的 0–5 秒、5–10 秒兩段，用 Grok Imagine 圖生影片；10–15 秒用官方產品圖合成 |
| csun video-miimax H3 | MiniMax H3 提示詞素材包 | 製作 12 月 9 支 Reels 的 MiniMax H3 提示詞與素材圖包 |
| csun video-happhy horde | 提示詞素材包與免費影片模型測試 | 整理 12 月 9 支 15 秒 FB Reels 的提示詞素材包；HappyHorse 點數不夠，改用免費的 LTX 圖生影片做 12/2 版本，再後製加字卡、字幕和配樂 |
| csun-Video-edit tools | 剪輯後製 | 在雲端電腦用 FFmpeg／Kdenlive 把 8 支系列短影音剪成 15 秒、1080×1920，旁白 1.35–1.4 倍速，統一結尾為「留言『+1』」 |
| GA4優化csun reels | 12 月 Reels 企劃與版本管理 | 規劃 12 月週三、週五 9 支主題；做 9 支「旁白音樂版」（約 23–26 秒）並整理下載連結 |
| csun FB/IG | FB／IG 發布與排程 | 透過 Meta Business Suite 排程 FB 粉專和 IG 的貼文，FB、IG 各自用自己的文案，排好後到排程清單核對時間 |
| csun Youtube | YouTube 頻道經營 | 設定頻道名稱、頭像和橫幅，規劃把影片上傳到官方頻道並嵌入官網 |
| GA4-csun優化(週報) | GA4 週報 | 每週一 10:00（台北時間）分析 GA4 匯出資料，寫成週報和優化建議；EasyStore 只改 Luke 同意的項目 |
| Easy store-csun | 官網與導流頁 | 維護 csunair.com：SEO 標題與描述、分類頁、部落格文章、結構化資料，也就是 Reels 導流連結指向的頁面 |
| csun -Facebook | FB 社團分享 | 每天定時把粉專的貼文／Reel 分享到 FB 社團，並記錄分享結果 |

## 提示詞範本

以下範本是從實際使用的素材包整理出來的，拿掉了信箱等個資。

### 範本 1：中文「一鍵可複製」15 秒提示詞（三段式）

```text
直式 9:16，15 秒電影級商業短影音，寫實 4K 畫質。
完整保留上傳參考圖中的空氣清淨機外觀與所有細節，不可改變造型。
[0-5秒] {情境 A：問題氛圍，例如窗邊霾霧、光束中的微塵}；鏡頭{運鏡}；
        畫面中不要出現任何字幕、Logo 或空氣清淨機。
[5-10秒] {情境 B：同一個空間轉為明亮乾淨}；鏡頭{運鏡}；不要出現清淨機，也不要出現任何文字。
[10-15秒] 鏡頭平穩滑行，最終定格於上傳官方產品參考圖中的空氣清淨機，
          自然擺放在與此支情境相符的真實空間中；完整保留上傳參考圖中的空氣清淨機外觀與所有細節，
          不可改變造型，不可改為其他品牌或 AI 自行生成的外形；
          畫面上方保留乾淨留白以便後製放置 e‧SUN 標誌，鏡頭平穩緩慢拉近。
          畫面中不要生成任何文字、字幕或 Logo。
```

### 範本 2：MiniMax H3 分段提示詞（每段 5 秒，I2VA）

```text
For the target video, at 0.00 seconds into the target video, (from [Shot 1]) is fully referenced.

integrated_multimodal_description: [Shot 1] {鏡頭描述：場景、光線、一個運鏡}.
One camera move only. No on-screen text, captions, subtitles, or logos in this shot; those are added in post.
A calm Taiwanese Mandarin narrator says in an off-screen voiceover: [Chinese] {該段口白原文}
No people. {第 1、2 段：No air purifier in this shot.／第 3 段：preserve the official product exactly}
overall_soundscape: {環境音}
non_diegetic_music: {配樂描述或 N/A}
```

第 3 段另外加上產品完整性說明：

```text
Product integrity: the air purifier in the first frame is the official e‧SUN unit.
Preserve its exact silhouette, proportions, body, intake, control panel and any official markings.
Do not restyle, morph, simplify, or invent a different machine. No other brand marks.
```

### 範本 3：給剪輯助手的通用修改原則（Luke 寫的指令，節錄整理）

```text
【任務】將原始影片重新剪輯濃縮為 15 秒直式短影音（1080×1920，9:16），針對 FB Reels 與 IG Reels 優化版面與節奏。
1. 片長與語速：全部壓縮為 15 秒；旁白 1.35x～1.4x 倍速，剪除句間超過 0.15 秒的氣口。
2. 版面安全區：上方預留 12%、下方預留 22%、右側預留 14%，文字與圖卡不得進入遮擋區。
3. 精簡字卡：上方字卡只放「大標題／關鍵數字」，取消與下方口白重複的長句。
4. 結尾：統一為雙平台通用的「留言『+1』」導流（搭配 Meta 自動私訊功能）。
```

### 範本 4：每支 Reels 的素材包 README 格式

```text
1. 排程發布時間（台灣時間）
2. 檔案清單（01 情境圖、02 情境圖、官方產品圖、Logo）
3. 第 3 段官方產品圖注意事項
4. 影片生成提示詞
5. 影片標題
6. 前 3 秒 Hook 字卡
7. 15 秒口白／字幕逐字稿
8. CTA
9. FB 說明欄（第一行放 UTM 連結）
10. Hashtags
11. 導流文章／頁面
```

UTM 格式：`{導流頁網址}?utm_source=facebook&utm_medium=reels&utm_campaign={年月}_wk{週次}_{主題}`

## 品牌與合規規則（寫進每個助手的工作規範）

- 品牌一律寫「e‧SUN」；畫面上只出現 e‧SUN／一舜的識別。
- 產品外觀以官方產品圖為準，不讓 AI 重繪或用近似外觀代替；產品段用程式把官方 PNG 合成進場景。
- 字卡、字幕、Logo 都在後製加上，不讓 AI 把文字畫進素材。
- 不做醫療宣稱（例如治療、預防疾病、殺死 99.9%），不用誇大用語；數字只引用網站原文或標準資料。
- 發布要經過 Luke 核准，不按「立即發布」。

## 成果與連結

只列公開、可直接打開的連結，不含觀看數等數據。

| 類型 | 連結 |
|---|---|
| YouTube 頻道 | https://www.youtube.com/@Esunair |
| YouTube Shorts〈空氣品質實測紀錄｜一舜科技 e‧SUN〉 | https://www.youtube.com/shorts/9zI3tbFR578 |
| FB Reel〈關窗整晚，空氣乾淨嗎？〉（Grok Bot 製作） | https://www.facebook.com/reel/2638986913209079/ |
| FB Reel〈室內 PM2.5 也有標準？〉（Grok Bot 製作） | https://www.facebook.com/reel/2199283990665011 |
| IG | https://www.instagram.com/csun.air/ |
| 官網與導流文章〈室內 PM2.5 標準是多少？…〉 | https://csunair.com/blogs/air-quality-knowledge/indoor-pm25-guide |

### 截圖

| 位置 | 內容 |
|---|---|
| `screenshots/grok_imagine_reel_1202_contact_sheet.jpg` | Grok Imagine 版 12/2〈空污季：室內 PM2.5 標準是多少？〉逐秒截圖：0–5 秒 Hook 字卡、5–10 秒重點字幕、10–15 秒官方產品圖合成＋Logo＋CTA |
| `screenshots/grok_imagine_reel_1202_12s.jpg` | 同一支 12 秒處：官方產品圖合成、e‧SUN Logo、CTA 字卡 |
| `screenshots/edit_reel_01_15s_contact.jpg` | 剪輯助手的 15 秒版〈3 步驟選機〉逐秒截圖：上方字卡、下方字幕、結尾「留言『+1』」 |

![Grok Imagine 版 12/2 Reels 逐秒截圖](screenshots/grok_imagine_reel_1202_contact_sheet.jpg)

![剪輯助手 15 秒版逐秒截圖](screenshots/edit_reel_01_15s_contact.jpg)

## 下一步：用 Grok Build 與 API 做的事

以下是規劃，還沒做：

1. **一鍵產生每週素材包**：輸入行銷報告和日期，自動產出 9 支的腳本、Hook、口白、提示詞、UTM 連結和 README，格式固定。
2. **品牌規則自動檢查**：發布前自動檢查品牌寫法（e‧SUN）、禁用宣稱、字卡字數、安全區位置，以及產品段是不是用官方圖。
3. **生成模型比較**：同一份提示詞分別送給 Grok Imagine 和其他影片模型，輸出逐秒截圖對照，挑出產品最不失真的版本。
4. **成效回流**：把 GA4 週報和社群數據整理成「下週主題建議」，接回 ① 企劃。
5. **公開可重用的範本**：把提示詞範本和素材包格式整理成範本檔，讓其他品牌也能套用。

## 備註

- 這個 repo 只記錄工作流程和方法，不包含客戶的內部報告、帳號或登入資訊。
