# Infinite Dungeon · 無限地城

以 Google Gemini 擔任地城主持人的單人文字 TRPG，Angular 21 PWA + Firebase Cloud Functions v2 構建。

**[▶ 立即遊玩](https://infinite-dungeon-bb75c.web.app)**

---

## 技術棧

![Angular](https://img.shields.io/badge/Angular-21-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Cloud_Functions_v2-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Gemini](https://img.shields.io/badge/Google_Gemini-3_Flash-4285F4?style=for-the-badge&logo=google&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-Offline_Ready-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

---

## 遊戲特色

- 種族 × 職業角色建立（人類、精靈、矮人、獸人、虛空體等；部分需解鎖）
- 程序生成樓層，每層走完探索 → 遭遇 → 戰鬥 → 結算 → 過渡各階段
- 回合制戰鬥（攻擊、防禦、觀察、撤退），道具影響結果
- 人物個性決定 Gemini 的敘事語氣，不影響數值
- 跨局累積解鎖點數，可解鎖新種族／職業
- PWA，可安裝於行動裝置並離線遊玩
- 內購系統，含伺服器端 Apple／Google 收據驗證

---

## 系統架構

```
┌─────────────────────────────────────────────────────────┐
│  Angular 21 PWA (Browser)                               │
│  Signals · Lazy Routes · Service Worker · LocalStorage  │
└────────────────────────┬────────────────────────────────┘
                         │ HTTPS / JSON
┌────────────────────────▼────────────────────────────────┐
│  Firebase Cloud Functions v2  (Node.js + TypeScript)    │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │  Turn Orchestrator                               │   │
│  │  pre-process → AI → post-process → validate     │   │
│  │                                                  │   │
│  │  ┌─────────────┐ ┌─────────────┐ ┌───────────┐ │   │
│  │  │  Dungeon    │ │  Combat     │ │  Effect   │ │   │
│  │  │  Engine     │ │  Engine     │ │  Engine   │ │   │
│  │  │ (Phase FSM) │ │ (確定性演算) │ │ (rules.   │ │   │
│  │  │             │ │             │ │  json)    │ │   │
│  │  └─────────────┘ └─────────────┘ └───────────┘ │   │
│  │            ↓                                    │   │
│  │  Prompt Assembler → Gemini API                  │   │
│  │  (context cache · 分層模型選擇)                  │   │
│  └──────────────────────┬──────────────────────────┘   │
│                         │                               │
│  ┌──────────────────────▼──────────────────────────┐   │
│  │  Response Validator（靜默修正越界值）             │   │
│  └─────────────────────────────────────────────────┘   │
│  Firebase Auth · Firestore · Rate Limiter               │
└─────────────────────────────────────────────────────────┘
```

| 子系統 | 職責 |
|---|---|
| Angular PWA | UI、使用者輸入、狀態顯示、本機存檔 |
| Turn Orchestrator | 每回合完整管線：階段推進、遭遇排程、掉落 |
| Dungeon Engine | 樓層階段狀態機（FSM）與完成條件 |
| Combat Engine | 確定性傷害計算與行動解析 |
| Effect Engine | 依 rules.json 套用 modifier 與觸發效果 |
| Prompt Assembler | 組 Gemini prompt、注入遊戲狀態、選擇模型 |
| Response Validator | 靜默修正 AI 越界輸出，避免中斷玩家流程 |

---

## 幾個值得說的設計決策

**前端只負責顯示**：所有遊戲邏輯（戰鬥計算、規則判定、勝負判斷）都在後端。前端收到已結算的完整狀態後渲染，這樣可以防止作弊，也確保客戶端版本差異不影響遊戲結果。

**AI 只負責說故事**：最初版本讓 Gemini 同時決定敘事和數值，結果 AI 會為了劇情效果偷偷幫玩家回血、發明不存在的道具。後來改成：戰鬥結果由引擎先算好，再把結果傳給 Gemini 生成敘事文字，AI 輸出的數值欄位直接被引擎結果覆蓋。

**AI 費用控制**：System prompt（約 4000 tokens）使用 Gemini context caching，快取後每百萬 token $0.05 vs 正常 $0.50，節省 90%。探索／休息等簡單回合用 Flash Lite，戰鬥和遭遇用 Flash，JSON schema 輸出任務關閉 thinking tokens。

**資料驅動平衡**：所有數值參數（傷害公式、怪物強度、道具效果、場景加成）都在 `rules.json` / `core.json` 裡，調整平衡不需要改程式碼也不需要重新部署。

**Monte Carlo 平衡驗證**：寫了一個戰鬥模擬器，對 30+ 種族／職業組合各跑 3000+ 場模擬，確認勝率落在 40–77% 目標範圍內。資料包改動後跑一次就知道有沒有破壞平衡。

---

## 連結

**chengshinhung** · [GitHub](https://github.com/chengshinhung)

---

> 原始碼可於面試過程中提供閱覽。
