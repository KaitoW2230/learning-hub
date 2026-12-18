# 📚 Learning Hub (數位學習與互動教具資源庫)

歡迎來到 **Learning Hub**！本倉庫收錄個人開發與設計的各類互動式數位教材、教學工具以及 AI 提示詞 (Prompts)。

## 📋 教材總目錄表

| 編號 | 教材名稱 | 領域 | 互動網址 | 目錄路徑 |
| --- | --- | --- | --- | --- |
| 1 | 📐 微積分幾何維度演進 (Calculus Dimension Evolution) | 數學／微積分 | [線上展示](https://KaitoW2230.github.io/learning-hub/calculus-dimension-evolution/) | [calculus-dimension-evolution](./calculus-dimension-evolution/) |
| 2 | ⚡ 電機機械與工業配電互動模擬實驗室 (Electrical Machinery Lab) | 電機機械／工業配電 | [線上展示](https://KaitoW2230.github.io/learning-hub/electrical-machinery-lab/) | [electrical-machinery-lab](./electrical-machinery-lab/) |

## 📁 教材專案列表

### 1. 📐 微積分幾何維度演進 (Calculus Dimension Evolution)
- **目錄路徑**: [`/calculus-dimension-evolution`](./calculus-dimension-evolution/)
- **線上展示 (GitHub Pages)**: [點此體驗互動網頁](https://KaitoW2230.github.io/learning-hub/calculus-dimension-evolution/)
- **簡介**: 單一檔案互動式 HTML5 教學網頁，展現微積分從 0D (點位置)、1D (線段累積)、2D (黎曼和面積) 到 3D (卡瓦列里切片體積) 的幾何累積過程。支援即時誤差計算、四種函數切換、黎曼和取樣選擇與 3D 視角旋轉。
- **AI 提示詞指南**: 提供可用於 Google Gemini 的完整 Prompt 與 AI 工具設定指南 (`Gemini用提示詞.md`)。


### 2. ⚡ 電機機械與工業配電互動模擬實驗室 (Electrical Machinery Lab)

- **目錄路徑**：[electrical-machinery-lab](./electrical-machinery-lab/)
- **線上展示 (GitHub Pages)**：[點此體驗互動網頁](https://KaitoW2230.github.io/learning-hub/electrical-machinery-lab/)
- **簡介**：「從發電廠到工廠馬達」單一 HTML5 互動教材，涵蓋三相同步發電機併聯、三相感應機與變頻、單相感應機與起動方式、工業配電功因改善四個實驗。
- **互動特色**：同步相量與三燈法、旋轉磁場與轉矩曲線、起動方式與正反轉切換、功率三角形與電容補償，以及即時數據和 38 詞條白話辭典。
- **教材說明**：[模組 README](./electrical-machinery-lab/README.md)

---

## 🛠️ 技術棧
- **Frontend**: HTML5, CSS, JavaScript, React (CDN), Tailwind CSS
- **Visualization**: HTML5 Canvas (2D / 3D Isometric Engine、相量與動態曲線), SVG 電路示意圖
- **Math Engine**: MathJax 3

---

## 🤖 AI 協作開發聲明
本資源庫中之數位教材、互動網頁演算法與教學提示詞，均採用 **Human-in-the-Loop 人機協作** 模式開發：
- **教學架構規劃、需求規格制定，以及程式碼調校與除錯修正**：Kaito Wang
- **程式碼開發與視覺化演算法協作**：Google Gemini / Antigravity AI
- **教材文件整理與資源庫整合協作** — Codex

---
© 2026 KaitoW2230. All rights reserved.
