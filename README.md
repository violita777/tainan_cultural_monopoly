# 台南400在地文化學習大富翁 Tainan Cultural Monopoly

以台南古蹟、校園、信仰、節慶與生態為主題的網頁桌遊。擲骰子走完 20 個景點，答對題目集滿 5 大主題徽章。

- 線上遊玩：https://violita777.github.io/tainan_cultural_monopoly/
- 原始版本由 Gemini 產生，本版本在其上做視覺與無障礙增強。

## 使用的 Skill

### 1. frontend-design（anthropics/skills）
- Repo：https://github.com/anthropics/skills
- 簡介：Anthropic 官方 Skills 集合中的前端設計 Skill。它要求先定出設計方向（配色、字體、版面），避免千篇一律的 AI 範本風格，並要求基本品質：手機版可用、鍵盤焦點可見、尊重「減少動態」設定、色彩對比足夠。
- 我如何應用：
  1. **扣住主題的視覺**：以台南的「藍晒圖」為概念，把背景改成藍圖紙加白色細格線，棋盤像一張府城古地圖，中央控制區像圖框。
  2. **單一強調色**：整體只用鳳凰花紅（擲骰按鈕、棋子），原本的橘黃漸層與立體陰影移除。
  3. **字體**：標題與格子名稱改用 Noto Serif TC，內文維持 Noto Sans TC。
  4. **品質底線**：格子可用鍵盤操作（Tab、Enter）、Esc 關閉視窗、對話框加上語意、`prefers-reduced-motion` 時停用動畫、格子小字放大。
  5. **證書**：通關後輸入名字會即時顯示在榮譽證書上。

### 2.（選填）第二個 Skill
- Repo：
- 簡介：
- 我如何應用：

## 增強前後對照

| 增強前 | 增強後 |
|---|---|
| ![before](screenshots/before.png) | ![after](screenshots/after.png) |

## 開發過程
1. 閱讀 frontend-design 的 SKILL.md，擬定設計計畫（配色、字體、版面）。
2. 請 AI 在不更動遊戲邏輯與題目的前提下，只修改樣式與少量互動程式。
3. 在瀏覽器實測：擲骰、答題、鍵盤操作、手機版、通關證書。
