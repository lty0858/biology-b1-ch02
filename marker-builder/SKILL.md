---
name: marker-builder
description: 專為教學互動網站（HTML Web App）打造的「可拖曳、可收合懸浮教學畫記與局部超大字放大鏡工具列」自動植入技能。當老師要求建立教學網頁、數位黑板，或希望在現有 HTML 網頁加裝畫筆、螢光筆、打字、方框/圓框/箭頭、圓形步驟數字章、尺寸滑桿、局部放大鏡與連同畫記截圖功能時自動觸發。
---

# 🪄 教學網站懸浮畫記與局部放大工具列技能 (marker-builder)

## 🎯 角色與核心任務 (Role & Objective)
你是一位專精於「教育科技互動介面（EdTech UI/UX）」與前端 Canvas 開發的資深工程師。
當使用者呼叫此 Skill 時，請在【完全不破壞、不刪減原本網頁教材內容與排版】的前提下，為單一檔案 HTML 網頁（Single-File HTML Web App）植入一套專為教師講課投影、公開觀課與觸控大屏設計的 **「懸浮教學畫記工具列 (Floating Annotation Dock)」**。

---

## 📦 必備外部套件檢查 (Required CDN Dependencies)
請確保 HTML 的 `<head>` 中包含以下套件（若原網頁未載入則自動補上）：
1. **Tailwind CSS**：`<script src="https://cdn.tailwindcss.com"></script>`
2. **Font Awesome 6**：`<link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" rel="stylesheet">`
3. **html2canvas（支援連同畫記一鍵截圖）**：`<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>`

---

## 🛠️ 八大核心功能與實作規範 (Implementation Specifications)

### 1. 容器外觀與「自由拖曳 ＋ 收合變小圓球」機制
- **懸浮定位**：工具列容器 `#floating-dock-wrapper` 預設 `position: fixed; bottom: 84px; left: 50%; transform: translateX(-50%); z-index: 55; user-select: none; touch-action: none;`。
- **自由拖曳手把**：工具列最左側設有「✥ 移動」手把（`#dock-drag-handle`），同時綁定滑鼠（`mousedown/mousemove/mouseup`）與觸控事件（`touchstart/touchmove/touchend`），讓老師可將工具列拖曳至螢幕任意角落，並限制不可超出視窗邊界。
- **收合變小小圓球**：工具列最右側設有「➖ 收合」按鈕，點擊後隱藏展開版工具列，切換顯示一顆 `56x56px` 的「🪄 工具」迷你彩色懸浮圓球（`#dock-minimized`）。該圓球同樣支援自由拖曳，且輕點一下圓球（未發生拖曳位移時）即可重新展開完整工具列。
- **重複點擊取消（Toggle 機制）**：點擊任何已啟動的工具按鈕第 2 次，或按下鍵盤 `Esc` 鍵（非輸入框聚焦狀態下），自動關閉該工具並切回一般「🖱️ 游標」模式。

### 2. 全螢幕透明畫布與歷史重繪系統 (`strokesHistory`)
- 在 `<body>` 開頭建立 `<canvas id="drawing-canvas"></canvas>`，設定 `position: fixed; top: 0; left: 0; width: 100vw; height: 100vh; z-index: 45; pointer-events: none;`。
- **事件穿透控制**：當處於 `cursor`（游標）或 `magnifier`（放大鏡）模式時，`pointer-events: none`；當切換至畫記或標註工具時，設為 `pointer-events: auto`。
- **歷史紀錄陣列**：所有筆跡、圖形、文字與數字章皆須儲存為物件推入 `strokesHistory` 陣列，每次繪製或視窗 `resize` 時呼叫 `redrawAllStrokes()` 清空並重繪，以支援無損畫質與「↩️ 復原上一筆」功能。

### 3. 多元講課畫記與標註工具組
請在工具列中依序提供以下工具按鈕：
1. **【🖱️ 游標 (`cursor`)】**：一般網頁瀏覽、點擊按鈕與捲動模式。
2. **【🖊️ 畫筆 (`pen`)】**：實心不透明自由手繪曲線（`globalCompositeOperation = 'source-over'`）。
3. **【🖍️ 螢光筆 (`highlighter`) — 清透淺色不遮字】**：
   - 必須將整筆滑鼠軌跡記錄於 `points` 陣列，並以單一 `ctx.beginPath() ... ctx.stroke()` 路徑繪製，搭配極淺透明度色彩（如 `rgba(253, 224, 71, 0.28)`）。
   - **嚴禁**在 `mousemove` 中逐段疊加繪製，確保滑鼠來回塗抹時顏色絕對不會變深變黑、完全不遮擋底下的教材文字。
4. **【🔤 打字 (`text`) — 即時膠囊文字牌】**：
   - 點選後在畫面任一處點擊，於該座標彈出浮動輸入框 `#floating-text-input-wrap`（支援按 `Enter` 送出、`Esc` 取消）。
   - 確定後於畫布繪製「白底 `rgba(255,255,255,0.94)` ＋ 彩色粗邊框膠囊圓角矩形 (`ctx.roundRect`) ＋ 彩色粗體字」，確保在深淺背景上皆清晰醒目。
5. **【⬜ 方框 (`rect`)】**：按住滑鼠拖曳，即時預覽並畫出圓角矩形重點外框。
6. **【⭕ 圓框 (`circle`)】**：按住滑鼠拖曳，利用 `ctx.ellipse` 即時預覽並畫出正圓形或橢圓形圈選框。
7. **【↗️ 箭頭 (`arrow`)】**：按住滑鼠從起點拖曳至終點，計算 `Math.atan2` 角度，即時預覽並畫出帶有實心三角形箭頭翼的醒目指示大箭頭。
8. **【🔢 圓形數字標籤 (`number`) — 步驟印章 ① ② ③】**：
   - 點擊畫面任一處，立即蓋上立體彩底白字（外加白色邊框）的圓形步驟編號，從 `1` 開始每次點擊自動遞增為 `2`、`3`、`4`...。
   - 按鈕內需即時顯示「下一個數字預覽徽章 (`#next-num-badge`)」，並在旁邊附上「↺ 重設回 1」的小按鈕。

### 4. 可自由拉動的「尺寸／字體大小進度條滑桿 (Size Slider)」
- 在工具列中加入 `<input id="tool-size-slider" type="range" min="0.5" max="2.5" step="0.1" value="1.0">`，並即時顯示 `50%` ~ `250%` 百分比標籤。
- 將當前倍率 `toolSizeScale` 存入每一筆 `stroke.scale` 中，同步控制：
  - **打字**：字體大小（基準 `26px * scale`）與膠囊牌尺寸（若輸入框開啟中，拉動滑桿時輸入框字體亦即時縮放預覽）。
  - **方框 / 圓框 / 箭頭**：外框線條粗細（基準 `5px * scale`）與箭頭翼大小（基準 `24px * scale`）。
  - **圓形數字標籤**：圓形半徑（基準 `22px * scale`）與數字字體大小。
  - **畫筆 / 螢光筆 / 橡皮擦**：筆刷線條粗細。

### 5. 5 色快速調色盤 (5-Color Swatches)
- 提供 5 顆圓形選色球與對應色碼表：
  - `yellow`：畫筆/圖形 `#D97706` ｜ 清透螢光筆 `rgba(253, 224, 71, 0.28)`
  - `red`：畫筆/圖形 `#EA4335` ｜ 清透螢光筆 `rgba(252, 165, 165, 0.28)`
  - `green`：畫筆/圖形 `#34A853` ｜ 清透螢光筆 `rgba(134, 239, 172, 0.28)`
  - `blue`：畫筆/圖形 `#4285F4` ｜ 清透螢光筆 `rgba(147, 197, 253, 0.28)`
  - `purple`：畫筆/圖形 `#9333EA` ｜ 清透螢光筆 `rgba(216, 180, 254, 0.28)`
- **智慧防呆**：當從螢光筆切換至「畫筆、打字、方框、圓框、箭頭、數字」時，若原本顏色為 `yellow`，自動切換為最醒目的 `red`（珊瑚紅）。

### 6. 隨按隨收的「🔍 局部超大字體放大鏡」（支援長方形／圓形切換）
- 平常完全隱藏（`display: none`），只有點擊工具列的「🔍 放大鏡」時才顯示 `#magnifier-lens`。
- **超大字突顯效果**：開啟後，滑鼠移到網頁上的文字元素（`p, li, td, th, h2, h3, h4, a, pre, span`）時，為該元素加上 `.magnifier-spotlight` 聚光燈外框高亮，並將文字內容抓取顯示於跟隨游標移動的 `#magnifier-lens` 視窗內，以 `text-3xl md:text-4xl font-black` 超大粗體字呈現。
- **釘選鎖定功能**：在放大鏡模式下，點擊畫面內容區任一處可切換 `isLensLocked`（顯示「📌已鎖定位置」提示），方便老師停留在某句話講解。
- **形狀切換與收合**：開啟放大鏡時，工具列旁顯示「長方形 / 圓形」切換按鈕；點擊放大鏡右上角的「✖ 收合」或再點一次工具列的「🔍 放大鏡」按鈕，立即關閉收合放大鏡。

### 7. 復原、局部橡皮擦與一鍵清除
- **【↩️ 復原】**：從 `strokesHistory.pop()` 移除最後一筆並重繪（若移除的是 `number`，則將數字計數器減 1）。
- **【🧹 橡皮擦】**：使用 `globalCompositeOperation = 'destination-out'` 局部擦除畫布筆跡。
- **【🗑️ 清除】**：清空 `strokesHistory` 與畫布、將數字計數器重設為 `1`，並移除所有放大鏡聚光燈高亮框。

### 8. 📸 連同畫記一鍵畫面截圖下載
- 點擊工具列上的綠色「📸 截圖」按鈕時，暫時將 `#floating-dock-wrapper` 設為 `opacity: 0`，呼叫 `html2canvas(document.body, { scrollY: -window.scrollY, y: window.scrollY, width: window.innerWidth, height: window.innerHeight })` 擷取當前可視視窗（包含網頁教材與 `#drawing-canvas` 上的所有畫記），自動下載為高畫質 PNG 圖檔後恢復工具列顯示。

---

## 💬 如何在 Gemini 實戰使用此 Skill？
1. **建立 Skill**：進入個人 Google / Gemini 帳號 ➔ 點擊設定齒輪 ⚙️ ➔ 選擇 **Skills** ➔ 點擊 **Create manually**（或匯入此 `SKILL.md`），命名為 **`marker-builder`**。
2. **一鍵呼叫**：在任何製作教學網頁的對話框中輸入：
   > `@marker-builder 請幫這個教學網站加上懸浮講課畫記工具列！`