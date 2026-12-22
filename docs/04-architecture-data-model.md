# 04 Architecture & Data Model｜選課前學分試算

> 狀態：Design Only（尚未實作）
> 前一份文件：[03 OpenAPI](03-openapi.yaml)

## 1. 分層架構

```mermaid
flowchart LR
    Client["Client"] -->|HTTP / JSON| Router["Router"]
    Router --> Service["Service"]
    Service --> Repository["Repository"]
    Repository --> Store[("資料儲存")]
```

| 層 | 負責 | 不負責 |
|---|---|---|
| Router | 對應 Path 與 Method、依 OpenAPI 檢查請求格式、把結果或業務錯誤轉成 HTTP 回應 | 計算學分、直接存取資料 |
| Service | 執行業務規則、計算進度與學分去向 | 處理 HTTP 狀態碼、決定資料如何儲存 |
| Repository | 讀寫 Entity、維持唯一性 | 判斷門檻或學分流向 |

### 元件對應

| API | Router | Service | Repository |
|---|---|---|---|
| API-01 `GET /courses` | CourseRouter | CourseService | CourseRepository |
| API-02 `POST /course-selections` | CourseSelectionRouter | CourseSelectionService | CourseRepository、CourseSelectionRepository |
| API-03 `DELETE /course-selections/{selectionId}` | CourseSelectionRouter | CourseSelectionService | CourseSelectionRepository |
| API-04 `GET /graduation-progress` | GraduationProgressRouter | GraduationProgressService | CourseSelectionRepository |

### 錯誤由哪一層產生

| 錯誤代碼 | 發現的層 | Router 回傳 |
|---|---|---|
| `INVALID_REQUEST` | Router | 400 |
| `COURSE_NOT_FOUND` | CourseSelectionService | 422 |
| `COURSE_ALREADY_SELECTED` | CourseSelectionService；同時送出重複請求時，由 Repository 的唯一性限制擋下 | 409 |
| `SELECTION_NOT_FOUND` | CourseSelectionService | 404 |

## 2. 核心 Request Flow：GET /graduation-progress

```mermaid
sequenceDiagram
    participant C as Client
    participant R as GraduationProgressRouter
    participant S as GraduationProgressService
    participant P as CourseSelectionRepository
    C->>R: GET /graduation-progress
    R->>S: 取得畢業進度
    S->>P: 讀取全部選課紀錄與課程資料
    P-->>S: 選課紀錄（含課程）
    S->>S: 以已修課程計算 current
    S->>S: 以已修與預計修課程計算 projected 與學分去向
    S-->>R: GraduationProgress
    R-->>C: 200 OK
```

Service 對 `current` 與 `projected` 使用同一套計算步驟，只有輸入的課程不同：

1. **排序**：已修在前、預計修在後，同狀態依 `createdAt` 由早到晚；時間相同時依 `selectionId` 排序（BR-11）。
2. **排除**：`countsTowardGraduation` 為 false 的課程，學分全部列為未採計（BR-10）。
3. **比較模組**：加總兩個模組各自的可採計學分並計算缺口（BR-13），以較高者為採計模組；相同時採用資訊應用模組（BR-07）。
4. **逐門分配**：先補該課程對應的門檻。必修超出的學分直接列為未採計；其餘課程超出的學分補「其他」，仍有剩餘才列為未採計（BR-08、BR-09）。
5. **彙整**：計算各門檻與合計的採計學分、缺口與達成狀態（BR-06、BR-12）。

以 [Requirements 第 4 節](01-requirements.md#4-scenario)情境的「分散式系統」為例：輪到它時，共同課程已有 12 學分，只剩 2 的空間，因此 2 學分計入共同課程，剩下 1 學分計入其他。

## 3. Data Model

```mermaid
erDiagram
    COURSE ||--o| COURSE_SELECTION : "被加入為"
    COURSE {
        string courseId PK
        string name
        decimal credits
        enum category
        boolean countsTowardGraduation
    }
    COURSE_SELECTION {
        uuid selectionId PK
        string courseId FK
        enum status
        datetime createdAt
    }
```

### Course（課程目錄）

| Attribute | 型別 | 限制 | 說明 |
|---|---|---|---|
| `courseId` | string | PK | 課程識別碼 |
| `name` | string | 必填 | 課程名稱 |
| `credits` | decimal | 必填，大於 0，0.5 的倍數 | 學分數（BR-04） |
| `category` | CourseCategory | 必填 | 課程類別（BR-01） |
| `countsTowardGraduation` | boolean | 必填 | 是否採計為畢業學分（BR-10） |

### CourseSelection（選課紀錄）

| Attribute | 型別 | 限制 | 說明 |
|---|---|---|---|
| `selectionId` | uuid | PK，由系統產生 | 選課紀錄識別碼 |
| `courseId` | string | FK → Course，唯一 | 加入的課程；唯一限制對應 BR-02 |
| `status` | SelectionStatus | 必填 | 已修或預計修（BR-03） |
| `createdAt` | datetime | 必填，由系統產生 | 決定分配順序（BR-11） |

### Relationship

一門 Course 對應零或一筆 CourseSelection；一筆 CourseSelection 必定屬於一門 Course。移除選課紀錄不會影響課程目錄。

一般選課系統會是一對多，因為同一門課有很多學生選。本系統只有單一使用者，而且同一門課不可重複加入，所以是一對零或一。

### 不儲存的資料

| 資料 | 處理方式 | 理由 |
|---|---|---|
| GraduationProgress 與學分去向 | 每次查詢時計算 | 完全由選課紀錄推導；若另外儲存，選課紀錄變動後可能不一致 |
| 畢業門檻（90／14／15／9） | GraduationProgressService 的固定設定 | 門檻不可編輯，也不支援其他科系，不需要獨立 Entity |

## 4. Traceability

### 完整例子：學分去向

| 階段 | 內容 |
|---|---|
| Requirement | FR-05：查看每門課的學分算到哪些門檻 |
| Business Rules | BR-08 學分流向、BR-09 採計上限、BR-11 分配順序 |
| Acceptance Criteria | AC-09：「分散式系統」顯示共同課程 2、其他 1、未採計 0 |
| API | API-04 `GET /graduation-progress` |
| OpenAPI Schema | `GraduationProgress` → `CourseAllocation` → `CreditAllocation` |
| Component | GraduationProgressRouter → GraduationProgressService → CourseSelectionRepository |
| Entity | CourseSelection（`status`、`createdAt`）、Course（`credits`、`category`、`countsTowardGraduation`） |

### 全部需求

| FR | API | 主要 OpenAPI Schema | Service | Entity |
|---|---|---|---|---|
| FR-01 | API-01 | `CourseList`、`Course` | CourseService | Course |
| FR-02 | API-02 | `CourseSelectionCreate`、`CourseSelection` | CourseSelectionService | Course、CourseSelection |
| FR-03 | API-03 | 無 Body；失敗時為 `Error` | CourseSelectionService | CourseSelection |
| FR-04 | API-04 | `ProgressSnapshot`、`RequirementProgress`、`ModuleProgress` | GraduationProgressService | Course、CourseSelection |
| FR-05 | API-04 | `CourseAllocation`、`CreditAllocation` | GraduationProgressService | Course、CourseSelection |
