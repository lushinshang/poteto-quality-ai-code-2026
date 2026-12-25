# LINE 分享文（5 則純文字，亮點優先）

## 第 1 則：3,000 PR 只是引子

一個月發 3,000 個 PR，品質真的不會爛掉嗎？Lauren Tan（@poteto）在 Syntax 訪談裡講的答案很反直覺：不是去寫更長的 Prompt，也不是叫工程師瞪大眼睛逐行審，而是「每次 AI 犯錯，就把糾正變成型別、Lint 或目錄邊界」。

我們把這集 28 分鐘訪談做成深度導讀，還附完整 15 章節繁中譯本跟可點擊跳轉的中英雙語播放器。

導讀：https://lushinshang.github.io/poteto-quality-ai-code-2026/
原報告／原文：https://www.youtube.com/watch?v=oUxt3qG3QvE

## 第 2 則：先釐清三個最容易被傳歪的重點

聽完逐字稿跟逐幀檢查 144 張畫面，發現社群轉述很容易混在一起：
1. 「拿掉 CI 讓 Agent 自跑合併」只是她的 side project 實驗。
2. 「禁用註解」其實有例外，附外部原因 URL 的可以留。
3. 這支 Syntax 影片裡面沒有簡報，常被提到的倒信任金字塔是同場 Code Summit 演講。

全部都在導讀裡分開標清楚了，看完不會被標題黨誤導。

導讀：https://lushinshang.github.io/poteto-quality-ai-code-2026/
原報告／原文：https://www.youtube.com/watch?v=oUxt3qG3QvE

## 第 3 則：明天就能抄的一招（.hot 檔名約束）

這集訪談最實用的一個技巧，是「用檔名當脈絡、用 Lint 當強制力」：把效能熱點檔案命名成 `.hot`，然後設一條 Lint 規定裡面禁止配置記憶體。

比在 AGENTS.md 寫三段「請注意效能」管用十倍。導讀裡做成了一個可以打勾存進瀏覽器的「10 項防 slop 互動檢核表」，可以馬上盤點團隊。

導讀：https://lushinshang.github.io/poteto-quality-ai-code-2026/
原報告／原文：https://www.youtube.com/watch?v=oUxt3qG3QvE

## 第 4 則：TLA+ 與 Lean 什麼時候不該用？

很多人看到 AI 能幫你寫 TLA+ 跟 Lean 形式化驗證就很興奮，但 Lauren Tan 特別提醒：如果規格還沒定型就急著導入，就像幫還沒塑形的東西灌水泥；如果 spec 本身寫錯，你只會證明一份錯誤的規格。

建議先抓 3 個 AI 最常重犯的錯寫成 Lint，穩定高風險核心再碰形式化驗證。

導讀：https://lushinshang.github.io/poteto-quality-ai-code-2026/
原報告／原文：https://www.youtube.com/watch?v=oUxt3qG3QvE

## 第 5 則：邊看邊學雙語同步播放器

這篇除了深度導讀跟五層品質防線圖表，還做了單檔免安裝的中英雙語同步播放器，支援 15 個章節切換、點擊字幕直接跳轉影片對應秒數、以及手機全螢幕疊加字幕。通勤時點開就能把整集啃完。

播放器：https://lushinshang.github.io/poteto-quality-ai-code-2026/player.html
原報告／原文：https://www.youtube.com/watch?v=oUxt3qG3QvE
