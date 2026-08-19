# 《天天猜歌》技術規格書

中文歌曲每日猜歌遊戲（Heardle 類型）。玩家聽極短的歌曲片段，在四段漸長的提示內猜出歌名；三種模式每天各出一題。

---

## 1. 遊戲規則

### 1.1 模式（每日各一題，互相獨立）

| 模式代號 | 名稱 | 定義 |
|---|---|---|
| `oldies` | 老歌 | 2006 年（不含）以前發行的中文歌曲 |
| `classic` | 經典 | 2006 年（含）以後發行的中文流行歌曲 |
| `rap` | 饒舌 | 中文饒舌／嘻哈，不限年代 |

### 1.2 四段猜測與計分

每題最多四次機會。每答錯或跳過一次，解鎖下一段更長的片段。片段長度為**累計**（都從同一個起點播放）：

| 段數 | 可聽長度 | 猜中得星 |
|---|---|---|
| 第 1 段 | 0.5 秒 | ⭐⭐⭐⭐⭐（5 顆） |
| 第 2 段 | 1.5 秒 | ⭐⭐⭐（3 顆） |
| 第 3 段 | 3 秒 | ⭐⭐（2 顆） |
| 第 4 段 | 6 秒 | ⭐（1 顆） |
| 全部沒中 | — | 0 顆 |

> 需求只指定了第 1 段 5 顆、第 4 段 1 顆；中間兩段採 5→3→2→1 遞減，數值集中在 `STARS` 常數，可隨時調整。

- 判定僅比對**歌名**（正規化後完全相等）；不要求打出歌手。
- 「跳過」視同用掉一次機會，直接解鎖下一段。
- 同一段內可重複播放已解鎖的長度，不限次數。

### 1.3 每日機制

- 以玩家裝置的**當地日期**為準，每天 00:00 換題。
- 三種模式各自獨立選題、獨立紀錄。
- 當日已完成的模式，重新整理後直接顯示結果頁與倒數計時。

---

## 2. 技術架構

**純靜態單頁（單一 `index.html`，無建置工具、無後端）**，音源使用 **YouTube IFrame Player API**。

```
┌─────────────────────────────────────────┐
│ index.html                              │
│                                         │
│  UI 層      模式頁籤 / 播放鈕+進度條 /   │
│             猜測輸入(自動完成) / 結果頁  │
│  遊戲邏輯   每日選題、計分、狀態機       │
│  播放層     SnippetPlayer（抽象介面）    │
│     └── YouTube IFrame API 實作          │
│  儲存層     localStorage（進度+統計）    │
└─────────────────────────────────────────┘
```

### 2.1 資料結構（歌曲庫）

```js
const SONG_BANK = {
  oldies: [
    {
      title: "吻別",          // 判定答案用
      artist: "張學友",
      year: 1993,
      videoId: "ZRCr3sqePzg", // YouTube 影片 ID；留空字串則暫不進入輪替
      start: 62,              // 片段起點（秒）— 建議選副歌前奏或副歌起點
    },
    // ...
  ],
  classic: [ /* ... */ ],
  rap: [ /* ... */ ],
};

// 額外的干擾選項（只出現在自動完成清單，不會被抽為題目）
const DISTRACTORS = [ { title, artist }, ... ];
```

- `start` 要避開 MV 開頭的無聲、對白、廠牌動畫；0.5 秒就要「有辨識度」，建議直接放在副歌或標誌性樂句起點。
- `videoId: ""` 的歌曲不參與選題，方便先把歌單擴起來、之後再補影片 ID。

### 2.2 每日選題演算法（免後端、可離線推算）

需求：同一天所有玩家看到同一題、輪完整輪前不重複、前端可推算。

```
dayNum  = 從固定紀元日（2026-08-19 = 第 1 天）到今天的天數
n       = 該模式可用歌曲數
cycle   = floor(dayNum / n)                    // 第幾輪
perm    = seededShuffle([0..n-1], hash(mode + ":" + cycle))
songIdx = perm[dayNum mod n]
```

- `hash`：字串雜湊（FNV/xmur3 類）；`seededShuffle`：以 mulberry32 PRNG 做 Fisher–Yates。
- 每輪內不重複；跨輪順序不同。歌單長度改變會改變輪替（可接受；正式版可為每首歌固定上檔日期表）。

### 2.3 播放層（YouTube IFrame API）

- 播放器在猜題期間**完全隱藏在畫面外**（避免影片標題、縮圖爆雷），答題結束後才顯示完整播放器。
- 播放片段流程：
  1. `player.seekTo(start, true)` → `player.playVideo()`
  2. 收到 `PLAYING` 狀態事件後開始計時
  3. 以 ~50ms 輪詢 `getCurrentTime()`，超過 `start + 可聽秒數` 立即 `pauseVideo()`
  4. 另掛一個牆鐘 timeout 作為保險（輪詢失效時仍會停）
- 進度條以 6 秒為滿刻度，畫出 0.5s / 1.5s / 3s 三條分段線；已解鎖區亮色、未解鎖區灰色。
- 已知限制：
  - YouTube 起播有緩衝延遲，0.5 秒片段實際可能多漏出 ±0.1~0.2 秒 — Heardle 類遊戲普遍如此，可接受。
  - **必須透過 http(s) 開啟**（`file://` 會因 origin 限制無法載入 API），本機測試用 `python -m http.server` 即可。
  - 影片可能被下架或設定禁止嵌入 → 需監聽 `onError`，顯示「今日曲目異常」並提示更新歌單；正式版應定期檢查歌單有效性。

### 2.4 猜測輸入與判定

- 自動完成：輸入即時過濾「題庫全部歌曲 + 干擾清單」，比對歌名與歌手的子字串。
- 判定正規化：移除空白與標點、英文轉小寫、全形轉半形後，歌名完全相等即算對。
- 允許直接送出自由文字（不強制點選建議），但建議清單能避免錯字。

### 2.5 本地儲存（localStorage）

| Key | 內容 |
|---|---|
| `ttcg:v1:state:{mode}:{YYYY-MM-DD}` | 當日進度：`{ stage, history[], done, win, stars }` |
| `ttcg:v1:stats:{mode}` | 累計統計：`{ played, won, totalStars, streak, maxStreak, dist[0..5], lastWinDate }` |

### 2.6 分享結果

複製到剪貼簿的純文字，例如：

```
天天猜歌 #12 經典
🟥⬛🟩⬜ ⭐⭐
https://（部署網址）
```

🟩 猜中、🟥 猜錯、⬛ 跳過、⬜ 未用到。

---

## 3. 防作弊說明（純前端的天花板）

純靜態站的極限：**答案一定在前端拿得到**（歌單就在 JS 裡，按 F12 可推算今日題目）。可做的緩解：

1. 歌單以 Base64/簡單 XOR 混淆 — 只防「不小心看到」，防不了有心人（原型階段不做）。
2. 播放器藏在畫面外 — 防 UI 層爆雷（已做）。
3. 真正防作弊要上後端：前端只拿到「今日片段的播放 token」，答案由 API 驗證。列入 roadmap，介面已預留（`SnippetPlayer` 抽象 + 判定函式獨立）。

對這種休閒遊戲，社群慣例是接受「想作弊的人就讓他作弊」，Heardle 本身也是純前端。

## 4. 版權與 YouTube 條款注意事項

- 採 YouTube IFrame API 的理由：音檔不經過你的伺服器、不重製，播放次數計入原 MV，是猜歌類網站常見的低風險做法。
- 但**隱藏播放器**與 YouTube ToS（要求播放器可見、不得只取音訊）有灰色地帶。風險緩解：遊戲結束即顯示完整播放器與原影片連結、不下載或轉存任何音訊。若要商業化，改用取得授權的音檔或 Spotify SDK。
- 自備 mp3 的路線（未授權翻錄）反而風險更高，不建議。

## 5. 部署

- GitHub Pages / Netlify / Cloudflare Pages 任一，丟上 `index.html` 即完成。
- 本機測試：`cd heardle-zh && python -m http.server 8080` → 開 `http://localhost:8080`。

## 6. Roadmap（原型之後）

1. **擴充歌單**：每模式至少 60~100 首（兩三個月不重複）；補齊 `videoId` 與調校 `start`。
2. 統計頁強化：星數分布圖、連勝、平均段數。
3. 後端化（Next.js / Cloudflare Workers）：隱藏答案、全站統計（「今天 63% 的人第 2 段猜中」）、排行榜。
4. 更多模式：抖音熱歌、台語經典、粵語金曲、依年代切（80s/90s/00s）。
5. 無限模式（非每日、隨機出題練習）。
6. PWA + 手機分享卡片。

## 7. 原型內建歌單（已驗證的官方 MV）

| 模式 | 歌曲 | 歌手 | 年份 | YouTube |
|---|---|---|---|---|
| 老歌 | 吻別 | 張學友 | 1993 | [ZRCr3sqePzg](https://www.youtube.com/watch?v=ZRCr3sqePzg) |
| 老歌 | 聽海 | 張惠妹 | 1997 | [mLk61pfiHQ0](https://www.youtube.com/watch?v=mLk61pfiHQ0) |
| 老歌 | 紅豆 | 王菲 | 1998 | [oIkG2iX0TTI](https://www.youtube.com/watch?v=oIkG2iX0TTI) |
| 老歌 | 晴天 | 周杰倫 | 2003 | [DYptgVvkVLQ](https://www.youtube.com/watch?v=DYptgVvkVLQ) |
| 經典 | 青花瓷 | 周杰倫 | 2007 | [Z8Mqw0b9ADs](https://www.youtube.com/watch?v=Z8Mqw0b9ADs) |
| 經典 | 突然好想你 | 五月天 | 2008 | [GtDRcXtDg-4](https://www.youtube.com/watch?v=GtDRcXtDg-4) |
| 經典 | 小幸運 | 田馥甄 | 2015 | [_sQSXwdtxlY](https://www.youtube.com/watch?v=_sQSXwdtxlY) |
| 經典 | 披星戴月的想你 | 告五人 | 2018 | [VpwAq7hiij0](https://www.youtube.com/watch?v=VpwAq7hiij0) |
| 饒舌 | 我愛台妹 | MC HotDog 熱狗 feat. 張震嶽 | 2006 | [ZQ8mn5fS5_M](https://www.youtube.com/watch?v=ZQ8mn5fS5_M) |
| 饒舌 | 癡情的男子漢 | 玖壹壹 feat. 睿兒 | 2012 | [UdnSKw0wI8I](https://www.youtube.com/watch?v=UdnSKw0wI8I) |
| 饒舌 | 幹大事 | 頑童MJ116 | 2016 | [COS0pHrCi0k](https://www.youtube.com/watch?v=COS0pHrCi0k) |
| 饒舌 | Without You 沒了妳 | 高爾宣 OSN | 2019 | [HQDDlgGy2hg](https://www.youtube.com/watch?v=HQDDlgGy2hg) |

> `start`（片段起點秒數）目前是依歌曲結構的估計值，開 `index.html?debug=1` 可看答案、試聽並調校每首歌的起點。
