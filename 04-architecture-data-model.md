# 04 - 系統架構與資料模型 (Architecture & Data Model)

本文件基於 `01-product-definition.md`、`02-user-stories.md` 與 `03-functional-specification.md` 撰寫，為專題團隊提供**前端、應用邏輯、資料層與 AI API** 之間的架構設計與資料流動規範。

---

## 一、三層系統架構 (Three-Tier Architecture)

本專題採用直覺、清晰且易於實作的**三層式架構**：

```
+-------------------------------------------------------------+
|                 1. Presentation Layer (前端)                 |
|             Next.js / React / Tailwind CSS / UI             |
+-------------------------------------------------------------+
                              │
                              ▼
+-------------------------------------------------------------+
|              2. Application / Logic Layer (邏輯層)           |
|  Zustand 狀態管理 / 條件驗證 / AI Service / 推薦邏輯 / P1 收藏  |
+-------------------------------------------------------------+
               │                               │
               ▼                               ▼
+------------------------------+ +----------------------------+
|  AI Service (外部 AI 服務)    | | 3. Data Layer (資料層)    |
|   OpenAI / Gemini API (JSON) | |   Supabase / PostgreSQL   |
+------------------------------+ +----------------------------+
```

### 1. Presentation Layer (呈現層 / 前端)
* **核心技術**：Next.js (React 框架)、Tailwind CSS (Vanilla CSS / 響應式 UI)。
* **主要職責**：
  * 提供使用者互動介面（新手引導、條件與食材輸入表單）。
  * 呈現 AI 推薦之 **3 道料理卡片** (Recommendation Cards)。
  * 呈現料理詳情、計量食材清單與高亮顯示之**防呆料理步驟**。
  * 彈出「完成料理」極簡成功提示視窗。

### 2. Application / Logic Layer (應用與業務邏輯層)
* **核心技術**：Next.js API Routes / Server Actions、Zustand (輕量前端狀態管理)。
* **主要職責**：
  * **表單驗證**：檢查是否輸入至少 1 種食材與勾選至少 1 種設備。
  * **AI 請求整理**：將使用者偏好、設備、時間、預算與食材打包組裝成指定格式之 Prompt。
  * **AI 回應解析**：解析 AI 回傳之 JSON 資料，確保格式符合 3 道料理規格。
  * **狀態暫存**：透過 Zustand 管理當前搜尋條件與推薦結果。
  * **收藏邏輯 (P1)**：處理喜愛食譜之寫入與讀取。

### 3. Data Layer (資料層)
* **核心技術**：Supabase (提供託管 PostgreSQL 資料庫與簡易 SDK)。
* **主要職責**：
  * 儲存使用者基礎帳號資料 (`users`) 與預設偏好 (`preferences`)。
  * 儲存 P1 支線功能所需之食譜收藏紀錄 (`favorites`)。
  * 提供備用/固定料理基礎資料（可選）。

---

## 二、AI 在系統中的位置 (Role of AI)

AI 在 CookMate 中扮演**「動態料理決策與結構化步驟生成器」**的角色，位於應用邏輯層與外部 API 之間。

### AI 互動處理流程
1. 使用者於前端輸入食材並設定條件。
2. **Application Logic** 驗證表單後，將條件轉換為嚴格要求回傳 JSON 的 Prompt。
3. **AI Recommendation Service** 進行計算與菜單匹配。
4. AI 固定回傳包含 **3 道料理** 的結構化 JSON 物件。
5. **Application Logic** 驗證 JSON 結構無誤後傳遞給 Zustand。
6. 前端渲染 3 道推薦料理。

```mermaid
graph LR
    A[使用者 User] -->|1. 輸入條件與食材| B[前端 UI (Next.js)]
    B -->|2. 表單驗證與打包| C[Application Logic]
    C -->|3. 發送 Prompt| D[AI 推薦服務 (OpenAI/Gemini)]
    D -->|4. 回傳 3 道料理 JSON| C
    C -->|5. 解析與狀態更新| B
    B -->|6. 渲染卡片與步驟| A
```

---

## 三、技術架構圖 (Technical Architecture)

```mermaid
graph TD
    subgraph Presentation_Layer [Presentation Layer]
        UI[User Interface / React Pages]
        Form[條件與食材輸入表單]
        Cards[3 道料理推薦卡片]
        Steps[防呆步驟教學頁]
    end

    subgraph Logic_Layer [Application Logic Layer]
        Zustand[Zustand State Store]
        Validation[Form & Constraint Validator]
        AiService[AI Recommendation Service Adapter]
        FavLogic[Favorites Manager (P1)]
    end

    subgraph External_Services [External AI]
        LLM[OpenAI / Gemini API]
    end

    subgraph Data_Layer [Data Layer]
        Supabase[(Supabase / PostgreSQL)]
    end

    UI --> Zustand
    Form --> Validation
    Validation --> AiService
    AiService -->|JSON Prompt| LLM
    LLM -->|3 Recipe JSON| AiService
    AiService --> Zustand
    Zustand --> Cards
    Zustand --> Steps
    FavLogic <-->|P1 收藏讀寫| Supabase
```

---

## 四、資料模型設計 (Data Model Overview)

為了符合大學生專題的開發時程與高效維護性，資料庫設計遵循**「最小可行原則 (Minimal Viable Model)」**，僅設計必要的資料表：

### 核心資料表 (Tables)
1. **`users`**：使用者基礎資料表。
2. **`preferences`**：使用者偏好設定表 (與 users 一對一)。
3. **`recipes`**：固定/備用料理資料表。
4. **`ingredients`**：常見食材字典表。

### 支援與關聯資料表 (Junction & Support Tables)
5. **`recipe_ingredients`**：料理與食材多對多關聯表（含精確份量）。
   * *存在原因*：一道料理包含多種食材，一種食材也可適用於多道料理。
6. **`recipe_steps`**：料理步驟與防呆提醒表。
   * *存在原因*：步驟具備順序性 (`step_number`) 與獨立高亮的 `foolproof_tip` 屬性。
7. **`favorites` (P1)**：使用者收藏料理紀錄表。
   * *存在原因*：支援 P1 使用者愛心收藏機能。

---

## 五、AI 生成料理之 JSON 資料結構

CookMate AI API 固定回傳包含 **3 道料理** 的結構化 JSON，前端與應用層依此 JSON 結構進行渲染：

```json
{
  "recipes": [
    {
      "id": "rec_ai_01",
      "name": "一鍋到底洋蔥豬肉蓋飯",
      "description": "只需電磁爐與一個平底鍋，15分鐘搞定甜鹹下飯的個人美味蓋飯。",
      "cooking_time": 15,
      "difficulty": "初級",
      "budget_estimate": 80,
      "equipment_required": ["電磁爐"],
      "ingredients": [
        { "name": "豬肉片", "amount": "150 克" },
        { "name": "洋蔥", "amount": "1/2 顆" },
        { "name": "雞蛋", "amount": "1 顆" },
        { "name": "醬油", "amount": "1.5 大匙 (22 ml)" }
      ],
      "steps": [
        {
          "step_number": 1,
          "instruction": "洋蔥切細絲，雞蛋打散備用。",
          "foolproof_tip": null
        },
        {
          "step_number": 2,
          "instruction": "鍋中下少許油，放入洋蔥絲炒至半透明。",
          "foolproof_tip": "⚠️ 防呆提醒：下鍋前請轉『小火』炒香洋蔥，避免尚未出水就已炒焦。"
        },
        {
          "step_number": 3,
          "instruction": "加入豬肉片與醬油翻炒至熟，倒入蛋液淋在白飯上即可。",
          "foolproof_tip": "⚠️ 防呆提醒：蛋液淋上後即可關火利用餘溫蒸熟，口感最滑嫩。"
        }
      ]
    }
  ]
}
```

---

## 六、資料表詳細規格 (Schema Specification)

### 1. `users` (使用者資料表)
| 欄位名稱 | 資料型別 | 必填 | 主鍵 / 外鍵 | 說明 |
| :--- | :--- | :---: | :---: | :--- |
| `id` | UUID | 是 | Primary Key | 使用者唯一識別碼 (Supabase Auth ID) |
| `email` | VARCHAR(255) | 是 | Unique | 使用者電子郵件 |
| `created_at` | TIMESTAMP | 是 | Default NOW | 帳號建立時間 |

### 2. `preferences` (偏好設定表)
| 欄位名稱 | 資料型別 | 必填 | 主鍵 / 外鍵 | 說明 |
| :--- | :--- | :---: | :---: | :--- |
| `id` | UUID | 是 | Primary Key | 偏好紀錄識別碼 |
| `user_id` | UUID | 是 | FK (users.id) | 對應之使用者 ID (1:1) |
| `diet_type` | VARCHAR(20) | 是 | Default '葷食' | 飲食類型 (葷食 / 素食) |
| `spiciness` | VARCHAR(20) | 是 | Default '不吃辣'| 辣度偏好 (不吃辣 / 微辣 / 喜歡辣) |
| `equipment` | TEXT[] | 是 | Array | 常用設備列表 (如 `["電磁爐", "電鍋"]`) |
| `max_time` | INT | 是 | Default 15 | 偏好烹飪時間限制 (分鐘) |
| `budget` | INT | 是 | Default 100 | 偏好預算限制 (元) |

### 3. `recipes` (料理主表 - 靜態/備用食譜)
| 欄位名稱 | 資料型別 | 必填 | 主鍵 / 外鍵 | 說明 |
| :--- | :--- | :---: | :---: | :--- |
| `id` | UUID | 是 | Primary Key | 料理唯一識別碼 |
| `name` | VARCHAR(100) | 是 | - | 料理名稱 |
| `description` | TEXT | 否 | - | 料理簡介與特色說明 |
| `difficulty` | VARCHAR(20) | 是 | Default '初級' | 難易度 (初級 / 中級) |
| `cooking_time` | INT | 是 | - | 總烹飪時間 (分鐘) |
| `equipment` | TEXT[] | 是 | Array | 所需設備列表 |
| `image_url` | TEXT | 否 | - | 菜色圖片 URL |
| `created_at` | TIMESTAMP | 是 | Default NOW | 建檔時間 |

### 4. `ingredients` (食材字典表)
| 欄位名稱 | 資料型別 | 必填 | 主鍵 / 外鍵 | 說明 |
| :--- | :--- | :---: | :---: | :--- |
| `id` | UUID | 是 | Primary Key | 食材唯一識別碼 |
| `name` | VARCHAR(50) | 是 | Unique | 食材名稱 (如：雞蛋、洋蔥) |
| `category` | VARCHAR(30) | 是 | - | 食材分類 (蔬菜 / 肉類 / 蛋豆 / 調味料) |

### 5. `recipe_ingredients` (料理與食材多對多表)
| 欄位名稱 | 資料型別 | 必填 | 主鍵 / 外鍵 | 說明 |
| :--- | :--- | :---: | :---: | :--- |
| `id` | UUID | 是 | Primary Key | 關聯紀錄識別碼 |
| `recipe_id` | UUID | 是 | FK (recipes.id) | 對應之料理 ID |
| `ingredient_id`| UUID | 是 | FK (ingredients.id)| 對應之食材 ID |
| `amount` | VARCHAR(50) | 是 | - | 精確計量份量 (如 "1/2 顆", "150 克") |

### 6. `recipe_steps` (料理步驟與防呆提醒表)
| 欄位名稱 | 資料型別 | 必填 | 主鍵 / 外鍵 | 說明 |
| :--- | :--- | :---: | :---: | :--- |
| `id` | UUID | 是 | Primary Key | 步驟紀錄識別碼 |
| `recipe_id` | UUID | 是 | FK (recipes.id) | 對應之料理 ID |
| `step_number` | INT | 是 | - | 步驟順序編號 (1, 2, 3...) |
| `instruction` | TEXT | 是 | - | 步驟操作說明 |
| `foolproof_tip` | TEXT | 否 | - | **高亮防呆避坑提醒** (無則為 NULL) |

### 7. `favorites` (料理收藏表 - P1)
| 欄位名稱 | 資料型別 | 必填 | 主鍵 / 外鍵 | 說明 |
| :--- | :--- | :---: | :---: | :--- |
| `id` | UUID | 是 | Primary Key | 收藏紀錄識別碼 |
| `user_id` | UUID | 是 | FK (users.id) | 對應之使用者 ID |
| `recipe_id` | UUID | 是 | FK (recipes.id) | 對應之料理 ID |
| `created_at` | TIMESTAMP | 是 | Default NOW | 收藏時間 |

---

## 七、資料關係圖 (Mermaid ER Diagram)

```mermaid
erDiagram
    USERS ||--o| PREFERENCES : "擁有 (1:1)"
    USERS ||--o{ FAVORITES : "收藏 (1:N)"
    RECIPES ||--o{ FAVORITES : "被收藏 (1:N)"
    RECIPES ||--o{ RECIPE_INGREDIENTS : "包含 (1:N)"
    INGREDIENTS ||--o{ RECIPE_INGREDIENTS : "用於 (1:N)"
    RECIPES ||--o{ RECIPE_STEPS : "步驟組成 (1:N)"

    USERS {
        uuid id PK
        string email
        timestamp created_at
    }

    PREFERENCES {
        uuid id PK
        uuid user_id FK
        string diet_type
        string spiciness
        string_array equipment
        int max_time
        int budget
    }

    RECIPES {
        uuid id PK
        string name
        text description
        string difficulty
        int cooking_time
        string_array equipment
        string image_url
    }

    INGREDIENTS {
        uuid id PK
        string name UK
        string category
    }

    RECIPE_INGREDIENTS {
        uuid id PK
        uuid recipe_id FK
        uuid ingredient_id FK
        string amount
    }

    RECIPE_STEPS {
        uuid id PK
        uuid recipe_id FK
        int step_number
        text instruction
        text foolproof_tip
    }

    FAVORITES {
        uuid id PK
        uuid user_id FK
        uuid recipe_id FK
        timestamp created_at
    }
```

---

## 八、AI 與資料庫的關係 (AI vs Database Strategy)

在 CookMate 專題架構中，必須明確界定「AI 動態生成食譜」與「資料庫固定資料」的權責劃分：

### 1. MVP 核心方案：AI 即時動態生成 JSON
* **機制**：使用者輸入食材與條件後，AI 即時根據 Prompt 規範動態生成 **3 道符合條件的結構化食譜 JSON** 並直接交由前端 Zustand 暫存渲染。
* **優點**：靈活性極高，能處理任何奇特食材組合，不需要預先建立龐大的食譜資料庫。
* **資料庫定位**：PostgreSQL 中的 `recipes` 表在 MVP 階段主要作為**「備用食譜 (Fallback/Seed Data)」**與**「P1 使用者收藏持久化」**使用。

### 2. 高級架構技術說明（MVP 暫不需要）
為了確保大學生專題進度可控且不陷入過度工程化，以下技術**明確列為 MVP 暫不需要**：
* ❌ **向量資料庫 (Vector Database / Chroma / Pinecone)**：`MVP 暫不需要`。
* ❌ **RAG (檢索增強生成)**：`MVP 暫不需要`。
* ❌ **複雜 AI Agent 框架 (LangChain / AutoGen)**：`MVP 暫不需要`。
* ❌ **實時機器學習推薦模型**：`MVP 暫不需要`。

---

## 九、前端狀態管理 (Zustand State Store)

CookMate 前端採用 **Zustand** 管理暫存狀態。絕大部分查詢條件與當次 AI 回傳之 3 道食譜只需**暫存於記憶體/前端**，無需每一步都寫入資料庫。

### Zustand Store 狀態結構與分類表

```typescript
interface CookMateState {
  // --- 1. 使用者輸入與搜尋條件 (Transient Frontend State) ---
  ingredients: string[];        // 已選食材標籤陣列
  dietType: string;            // 葷食 / 素食
  spiciness: string;           // 不吃辣 / 微辣 / 喜歡辣
  equipmentList: string[];     // 已選設備 (如 ["電磁爐", "電鍋"])
  maxTime: number;             // 15, 30, 0 (不限)
  budgetRange: number;         // 50, 100, 150, 0 (不限)

  // --- 2. AI 推薦結果與視圖狀態 (Transient Frontend State) ---
  recommendations: Recipe[];   // 當次 AI 回傳之固定 3 道料理
  selectedRecipe: Recipe | null;// 當前查看詳情/製作中之料理
  loading: boolean;            // AI 計算中 Loading 狀態
  error: string | null;        // 錯誤訊息

  // --- 3. P1 收藏紀錄 (Persisted State / Supabase Sync) ---
  favorites: Recipe[];         // 使用者收藏之食譜清單
}
```

| 狀態名稱 | 型別 | 儲存位置 | 說明 |
| :--- | :--- | :--- | :--- |
| `ingredients` | `string[]` | Zustand (前端記憶體) | 冰箱現有食材清單，無需落庫 |
| `dietType` / `spiciness` | `string` | Zustand (前端記憶體) | 當次查詢條件，無需落庫 |
| `equipmentList` | `string[]` | Zustand (前端記憶體) | 當次可用設備，無需落庫 |
| `maxTime` / `budgetRange`| `number` | Zustand (前端記憶體) | 時間與預算限制，無需落庫 |
| `recommendations` | `Recipe[3]`| Zustand (前端記憶體) | 當次 AI 推薦之 **3 道料理**，純前端渲染 |
| `selectedRecipe` | `Recipe` | Zustand (前端記憶體) | 使用者正在烹飪的菜色 |
| `favorites` | `Recipe[]` | LocalStorage / Supabase | **P1 支線**：點擊愛心時寫入持久化資料庫 |

---

## 十、系統整體資料流 (Data Flow Sequence)

```mermaid
sequenceDiagram
    autonumber
    actor User as 使用者
    participant UI as 前端介面 (Next.js/React)
    participant Store as 狀態管理 (Zustand)
    participant Logic as 應用邏輯 (App API Route)
    participant AI as AI 推薦服務 (OpenAI/Gemini)
    participant DB as 資料庫 (Supabase/PostgreSQL)

    User->>UI: 1. 輸入食材與勾選偏好/設備/時間/預算
    UI->>Store: 2. 即時更新 Zustand 當前條件狀態
    User->>UI: 3. 點擊「開始 AI 推薦」
    UI->>Logic: 4. 表單驗證 (食材>=1, 設備>=1) 並發送 API 請求
    Logic->>Logic: 5. 組裝 JSON Prompt (指定產出 3 道食譜)
    Logic->>AI: 6. 發送 API 請求
    Note over UI,Store: 7. F-07 顯示 AI 分析 Loading 畫面 (10s 逾時)
    AI-->>Logic: 8. 回傳 3 道料理結構化 JSON
    Logic->>Logic: 9. 驗證 JSON 欄位格式
    Logic-->>Store: 10. 將 3 道料理寫入 recommendations 狀態
    Store-->>UI: 11. F-08 渲染 3 道推薦料理卡片
    User->>UI: 12. 點擊卡片查看 F-10 詳情 / F-11 食材 / F-12 防呆步驟
    User->>UI: 13. 點擊 F-13「完成料理」 (跳出極簡成功提示彈窗)
    opt P1 收藏流程 (Optional)
        User->>UI: 14. 點擊 F-14 愛心收藏
        UI->>DB: 15. 將該食譜寫入 Favorites 資料表
    end
```

---

## 十一、MVP 與未來擴充規劃 (MVP vs Future Scope)

### MVP 專題核心範疇 (In Scope)
* **極簡三層架構**：Next.js + Zustand + Supabase (PostgreSQL)。
* **AI 結構化 JSON**：單次輸入生成並渲染 **3 道料理**。
* **純前端狀態管理**：食材、搜尋條件與當次推薦食譜暫存於 Zustand，無需複雜資料庫查詢。
* **P1 基礎收藏**：提供 `favorites` 資料表支援喜愛食譜保存。

### Future 未來擴充範疇 (Out of Scope for MVP)
以下項目保留為未來專題報告時的「Future Work」，**不納入 MVP 實作**：
* 跨裝置與跨帳號雲端歷史紀錄與數據分析。
* 具體的生鮮食材即時價格資料庫串接。
* AI 拍照辨識冰箱食材功能。
* RAG 或向量資料庫進行龐大食譜庫檢索。
