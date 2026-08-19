# 天天猜歌 🎵

中文歌曲每日猜歌遊戲（Heardle 類型）。三種模式（老歌／經典／饒舌）每天各一題，
聽 0.5s → 1.5s → 3s → 6s 漸長的片段猜歌名，越早猜中星星越多（5→3→2→1，沒中 0 顆）。

## 本機試玩

YouTube 播放器需要 http(s) 環境，**不能直接雙擊開啟 html**。在這個資料夾執行其中一種：

```
python -m http.server 8080
# 或
npx serve .
```

然後開 <http://localhost:8080>。

## 調校模式

開 <http://localhost:8080/?debug=1>：

- 顯示今日答案與片段起點秒數（方便確認 `start` 是否落在好認的段落）
- 網址再加 `&day=1`、`&day=2`… 可模擬未來日期換題
- 可一鍵清除今日進度重玩

## 改歌單

編輯 `index.html` 裡的 `SONG_BANK`：

```js
{ title:"歌名", artist:"歌手", year:2020, videoId:"YouTube影片ID", start:60 },
```

- `videoId` 留空 `""` 的歌不會被抽為題目，只出現在自動完成清單
- `start` 建議設在副歌起點（0.5 秒就要有辨識度），用 debug 模式試聽調整

## 部署

整個資料夾丟 GitHub Pages / Netlify / Cloudflare Pages 即可，無需建置。

詳細設計見 [SPEC.md](SPEC.md)。
