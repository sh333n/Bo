# Quest & Speak 🎲🎙️
用語音跟 AI 地下城主(GM)跑 Pathfinder 2e 風格的單人冒險,全程英文對話練口說。專為母語繁體中文、英文約 CEFR A2 程度的學習者設計。

- **語音跑團**:OpenAI Realtime API(WebRTC 瀏覽器直連),GM 一人分飾多角、依場景切換情緒與語速
- **學習功能**:即時雙向逐字稿、長按查單字存學習簿、每場結束產生繁體中文學習回饋
- **世界會記得你**:結束時 AI 濃縮存檔,NPC 關係值與劇情旗標影響下一場冒險
- **電影化戰鬥**:內建擲骰列與 HP 面板,GM 口播傷害可自動同步
- **PWA**:可加到手機主畫面,像 App 一樣使用
- 所有資料(角色、存檔、學習簿、紀錄、API 金鑰)只存在你裝置的瀏覽器 localStorage,可一鍵匯出/匯入 JSON 備份

## 一、部署到 GitHub Pages(約 5 分鐘)

1. 登入 [github.com](https://github.com),右上角 **＋ → New repository**,取名(例如 `quest-and-speak`),選 **Public**,按 **Create repository**
2. 在 repo 頁面點 **uploading an existing file**(或 Add file → Upload files),把以下檔案全部拖進去,**icons 資料夾結構要保留**:
   ```
   index.html
   manifest.json
   service-worker.js
   README.md
   icons/icon-192.png
   icons/icon-512.png
   ```
   按 **Commit changes**
3. repo 上方 **Settings → Pages**,Source 選 **Deploy from a branch**,Branch 選 **main / (root)**,按 **Save**
4. 等 1–2 分鐘,頁面上方會出現網址:`https://<你的帳號>.github.io/quest-and-speak/`
5. 用手機瀏覽器打開該網址 → 瀏覽器選單 → **加入主畫面**,之後就能像 App 一樣開啟

> GitHub Pages 自帶 HTTPS,這是麥克風權限的必要條件,不需要額外設定。

## 二、申請 OpenAI API Key(約 3 分鐘)

1. 前往 [platform.openai.com](https://platform.openai.com) 註冊或登入(這是開發者平台,和 ChatGPT Plus 訂閱是分開計費的)
2. 左側選單 **API keys → Create new secret key**,複製 `sk-` 開頭的金鑰(只會顯示一次,先存好)
3. **Settings → Billing → Add payment details** 綁卡並儲值,建議先儲 **5–10 美元**
4. 打開本 App,首次啟動會請你貼上金鑰。金鑰只儲存在你裝置的瀏覽器,不會經過任何第三方伺服器

## 三、費用參考(2026 年 7 月,實際以 OpenAI 官網為準)

| 項目 | 模型(預設) | 約略費用 |
|---|---|---|
| 語音跑團 | `gpt-realtime`(標準版) | 每分鐘約 US$0.18–0.24 |
| 語音跑團(省錢) | `gpt-realtime-mini`(設定頁可切換) | 每分鐘約 US$0.06–0.10 |
| 劇本生成 / 存檔摘要 | `gpt-5.4-mini` | 每次不到 1 美分 |
| 單字查詢 | `gpt-5.4-nano` | 幾乎免費 |
| 場景圖片(手動觸發) | `gpt-image-1`,low 品質 | 每張數美分起 |

建議單場冒險 **20–30 分鐘**;App 內有通話計時器,25 分鐘會提醒你收尾。

## 四、模型名稱過期了怎麼辦?

OpenAI 會更新模型名稱。若遇到「找不到模型(404)」的提示,到 App 的 **設定** 頁修改對應的模型名稱即可(Realtime 可選「自訂模型名稱」),不用改程式碼。最新名稱請查 [OpenAI 模型列表](https://platform.openai.com/docs/models)。

## 五、常見問題

- **麥克風沒聲音?** 確認網址是 `https://` 開頭;iPhone 到「設定 → Safari → 麥克風」允許;Android 點網址列左側的鎖頭圖示開權限。
- **連線中斷?** 逐字稿每 12 秒自動暫存,按畫面上的「🔌 重新連線」即可接續,劇情不會遺失;若直接關掉頁面,下次開啟會問你要不要補做存檔與學習回饋。
- **換手機?** 舊手機:設定 → 匯出 JSON 備份;新手機:開啟 App → 設定 → 匯入備份(金鑰需重新貼上)。
- **餘額不足?** App 會以中文提示;到 platform.openai.com → Billing 儲值後重試。

## 六、檔案結構

```
index.html          全部 HTML/CSS/JS(單檔,無建置流程)
manifest.json       PWA 設定
service-worker.js   離線快取 App 外殼(API 一律走網路)
icons/              App 圖示
```

祝冒險愉快,Roll for initiative! ⚔️
