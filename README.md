# 🍳 CookMate - AI 智慧簡易料理決策助手

> **大學生專題 (MVP 規劃階段)**  
> 為料理新手與外宿學生打造的零門檻料理決策工具。

---

## 📖 專案簡介 (Introduction)

CookMate 是一款結合 AI 推薦技術的簡易料理決策助手。專為外宿學生與烹飪新手設計，只需輸入冰箱現有食材與手邊可用的家電設備（如單爐電磁爐、電鍋），系統即刻為您精準推薦 **3 道最適合的菜色**，並提供**高亮防呆提醒與精確計量步驟**，徹底解決「今天吃什麼」與「害怕煮壞燒焦」的困擾。

---

## 🎯 專案目標 (Project Goals)

1. **解決決策焦慮**：打開冰箱面對散裝食材，不必再翻找複雜網路食譜。
2. **克服設備限制**：針對單口電磁爐、電鍋、氣炸鍋等外宿設備專屬推薦。
3. **提高下廚成功率**：告別模糊的「鹽少許、醬油適量」，提供明確單位與防呆避坑提醒。

---

## ✨ 核心功能列表 (Core Features)

### 🔴 P0 核心 MVP 功能
* ⚙️ **條件與偏好設定**：設定葷素、辣度偏好、最長烹飪時間 (15/30分鐘) 與預算區間。
* ⚡ **外宿設備篩選**：可勾選現場可用設備（電磁爐、電鍋、氣炸鍋、微波爐）。
* 🥬 **現有食材標籤管理**：快捷標籤點選與手動輸入冰箱剩食食材。
* 🤖 **AI 精準推薦 3 道料理**：一鍵觸發 AI 分析，固定回傳 3 道結構化料理卡片。
* 🔄 **一鍵重新推薦**：對推薦結果不滿意時可隨時「換一批」。
* 📋 **精確計量食材清單**：列出精確份量（如 1/2 顆、1 大匙），支援核取備料。
* 🛡️ **防呆料理分步指引**：條列化烹飪步驟，高亮醒目呈現關鍵**「防呆提醒」**（如控制火候、防止過鹹過焦）。
* 🎉 **極簡完成料理提示**：彈出成功祝賀彈窗，給予料理成就感。
* ⚠️ **友善錯誤與重試機制**：API 逾時、未輸入食材或找不到菜色時的引導與重試。

### 🟡 P1 支線功能
* ♥ **愛心食譜收藏**：可將喜愛的食譜一鍵加入本機/雲端收藏列表。

---

## 🛠️ 技術架構 (Technology Stack)

* **Presentation Layer (前端 UI)**: Next.js (React), Tailwind CSS
* **Logic & State Layer (邏輯與狀態)**: Zustand, Next.js API Routes
* **Data Layer (資料庫)**: Supabase (PostgreSQL)
* **External AI Service (AI API)**: OpenAI / Gemini API (回傳結構化 JSON)

---

## 🔄 使用者流程 (User Flow)

```text
[首頁/新手引導] ➔ [條件與設備設定] ➔ [食材標籤輸入] ➔ [AI 分析 Loading]
                                                            │
[完成料理彈窗]  [防呆分步料理教學]  [精確食材清單]  [查看 3 道推薦與詳情]
```

---

## 📁 專案目錄結構 (Project Directory)

*(註：以下包含目前文檔與規劃中之專案目錄)*

```text
CookMate/
├── app/                  # (規劃中) Next.js 頁面與路由 (App Router)
├── components/           # (規劃中) UI 元件 (料理卡片, 食材標籤, 防呆提醒框)
├── store/                # (規劃中) Zustand 前端狀態 Store
├── services/             # (規劃中) AI API 串接與格式化處理
├── public/
│   └── assets/           # (規劃中) Logo、預設料理圖片與 Icon 素材
├── docs/                 # 📄 專案需求與設計規格文件庫
│   ├── 01-product-definition.md
│   ├── 02-user-stories.md
│   ├── 03-functional-specification.md
│   ├── 04-architecture-data-model.md
│   ├── 05-state-flow-screen-design.md
│   └── 06-assets-content.md
└── README.md             # 本專案入口總覽文件
```

---

## 📚 專案文件導覽 (Documentation Sitemap)

所有詳細需求與架構設計文件皆存放於 `docs/`（或專案根目錄）：

1. **[01-product-definition.md](01-product-definition.md)** - 產品定義書：說明「為誰、解決什麼問題」、MVP 範疇與成功指標。
2. **[02-user-stories.md](02-user-stories.md)** - 使用者故事與需求：13 條標準 User Story 與驗收條件矩陣。
3. **[03-functional-specification.md](03-functional-specification.md)** - 功能規格書：定義 F-01~F-14 系統輸入輸出、業務規則與例外處置。
4. **[04-architecture-data-model.md](04-architecture-data-model.md)** - 架構與資料模型：三層架構、AI JSON 格式、Mermaid ER 圖與資料流。
5. **[05-state-flow-screen-design.md](05-state-flow-screen-design.md)** - 狀態流與畫面設計：S-01~S-11 狀態轉移與 ASCII 低保真 Wireframes。
6. **[06-assets-content.md](06-assets-content.md)** - 素材與內容規劃：雛形階段所需之最少視覺素材、食材選單與 Fallback 測試食譜。

---

## 🚀 MVP 與 Future Work 規劃

### MVP 目前專注範疇 (Current Scope)
- [x] 完成完整需求定義、User Story 與功能規格書。
- [x] 完成系統架構、資料模型、AI JSON Schema 與狀態流設計。
- [x] 核心 AI 推薦固定 3 道料理機制與黃色防呆提醒規格。
- [x] 極簡介面與 P1 本機收藏設計。

### Future 未來擴充範疇 (Out of Scope for MVP)
- 📷 AI 食材拍照辨識介面。
- 🛒 即時生鮮超市食材比價。
- 📚 龐大食譜庫 / RAG / 向量資料庫檢索。
- 👤 個人化歷史飲食數據分析。
