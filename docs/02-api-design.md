# 02 RESTful API Design｜選課前學分試算

> 狀態：Design Only（尚未實作）
> 前一份文件：[01 Requirements](01-requirements.md)

## 1. Resources

| Resource | Path | 說明 | 由誰改變 |
|---|---|---|---|
| Course | `/courses` | 預先建立的課程目錄 | 唯讀 |
| Course Selection | `/course-selections` | 使用者加入的已修或預計修課程 | 使用者新增、移除 |
| Graduation Progress | `/graduation-progress` | 由選課紀錄計算出的畢業進度 | 唯讀，每次查詢時計算，不儲存 |

`/graduation-progress` 使用單數，因為系統只有單一使用者，永遠只有一份進度。

## 2. API 總覽

| 編號 | Method | Path | 用途 | 成功 | 失敗 | 對應 FR |
|---|---|---|---|---|---|---|
| API-01 | GET | `/courses` | 查詢課程目錄，可依類別篩選 | 200 | 400 | FR-01 |
| API-02 | POST | `/course-selections` | 加入一門已修或預計修的課程 | 201 | 400、409、422 | FR-02 |
| API-03 | DELETE | `/course-selections/{selectionId}` | 移除一筆選課紀錄 | 204 | 400、404 | FR-03 |
| API-04 | GET | `/graduation-progress` | 比較目前與試算進度，並列出學分去向 | 200 | 無特定業務錯誤 | FR-04、FR-05 |

所有 Request 與 Response Body 都使用 `application/json`。

## 3. 共用列舉值

| 列舉 | 值 | 意義 |
|---|---|---|
| CourseCategory | `REQUIRED` | 必修 |
| | `COMMON` | 共同課程 |
| | `APPLICATION_MODULE` | 資訊應用模組 |
| | `TECHNOLOGY_MODULE` | 資訊技術模組 |
| | `EXTERNAL` | 認可外系課程 |
| SelectionStatus | `COMPLETED` | 已修 |
| | `PLANNED` | 預計修 |
| RequirementType | `REQUIRED` | 必修門檻（90） |
| | `COMMON` | 共同課程門檻（14） |
| | `MODULE` | 模組擇一門檻（15） |
| | `OTHER` | 其他門檻（9） |

`CourseCategory` 是課程本身的分類，`RequirementType` 是學分最後計入的門檻。兩者分開，才能表達「共同課程的學分算到其他」。

## 4. API 說明

### API-01 GET /courses

查詢課程目錄。

**Query Parameter**

| 名稱 | 型別 | 必填 | 說明 |
|---|---|---|---|
| `category` | CourseCategory | 否 | 未提供時回傳全部課程 |

**200 OK**

```json
{
  "items": [
    {
      "courseId": "COM-001",
      "name": "分散式系統",
      "credits": 3,
      "category": "COMMON",
      "countsTowardGraduation": true
    }
  ]
}
```

沒有符合的課程時，回傳 200 與空的 `items`。

**失敗**

| Status | code | 情況 |
|---|---|---|
| 400 | `INVALID_REQUEST` | `category` 不是有效的列舉值 |

### API-02 POST /course-selections

加入一門課。課名、學分與類別由目錄決定，因此 Request 只需要課程與狀態（BR-01）。

**Request Body**

| 欄位 | 型別 | 必填 | 說明 |
|---|---|---|---|
| `courseId` | string | 是 | 目錄中的課程識別碼 |
| `status` | SelectionStatus | 是 | 已修或預計修 |

```json
{
  "courseId": "COM-001",
  "status": "PLANNED"
}
```

**201 Created**

```json
{
  "selectionId": "3f2b8c1e-5d47-4a90-9c36-7e1d2f8a4b05",
  "courseId": "COM-001",
  "status": "PLANNED",
  "createdAt": "2026-12-22T10:00:00+08:00"
}
```

**失敗**

| Status | code | 情況 |
|---|---|---|
| 400 | `INVALID_REQUEST` | 缺少必填欄位、型別錯誤、`status` 無效，或包含未定義的欄位（例如自行指定 `category`） |
| 409 | `COURSE_ALREADY_SELECTED` | 該課程已有選課紀錄，不論狀態為何（BR-02） |
| 422 | `COURSE_NOT_FOUND` | 格式正確，但目錄中沒有這個 `courseId` |

### API-03 DELETE /course-selections/{selectionId}

移除一筆選課紀錄。

**Path Parameter**

| 名稱 | 型別 | 必填 | 說明 |
|---|---|---|---|
| `selectionId` | string（uuid） | 是 | 選課紀錄識別碼，可從 API-02 或 API-04 的回應取得 |

**204 No Content**：移除成功，沒有 Response Body。

**失敗**

| Status | code | 情況 |
|---|---|---|
| 400 | `INVALID_REQUEST` | `selectionId` 不是有效的 UUID |
| 404 | `SELECTION_NOT_FOUND` | 找不到這筆選課紀錄 |

### API-04 GET /graduation-progress

計算並回傳畢業進度，沒有參數。

**200 OK**

- `current`：只計算已修課程（BR-05）。
- `projected`：計算已修與預計修課程（BR-05）。
- `courseAllocations`：每門已加入課程在 `projected` 中的學分去向，依 BR-11 的分配順序排列。

以下是 Requirements 第 4 節情境的回應。`courseAllocations` 僅節錄兩門課，實際回應會列出全部已加入的課程。

```json
{
  "current": {
    "selectedModule": "APPLICATION_MODULE",
    "modules": [
      { "module": "APPLICATION_MODULE", "requiredCredits": 15, "totalCredits": 12, "gapCredits": 3 },
      { "module": "TECHNOLOGY_MODULE", "requiredCredits": 15, "totalCredits": 3, "gapCredits": 12 }
    ],
    "requiredCredits": 128,
    "countedCredits": 103,
    "gapCredits": 25,
    "isSatisfied": false,
    "requirements": [
      { "type": "REQUIRED", "requiredCredits": 90, "countedCredits": 76, "gapCredits": 14, "isSatisfied": false },
      { "type": "COMMON", "requiredCredits": 14, "countedCredits": 12, "gapCredits": 2, "isSatisfied": false },
      { "type": "MODULE", "requiredCredits": 15, "countedCredits": 12, "gapCredits": 3, "isSatisfied": false },
      { "type": "OTHER", "requiredCredits": 9, "countedCredits": 3, "gapCredits": 6, "isSatisfied": false }
    ]
  },
  "projected": {
    "selectedModule": "APPLICATION_MODULE",
    "modules": [
      { "module": "APPLICATION_MODULE", "requiredCredits": 15, "totalCredits": 15, "gapCredits": 0 },
      { "module": "TECHNOLOGY_MODULE", "requiredCredits": 15, "totalCredits": 3, "gapCredits": 12 }
    ],
    "requiredCredits": 128,
    "countedCredits": 112,
    "gapCredits": 16,
    "isSatisfied": false,
    "requirements": [
      { "type": "REQUIRED", "requiredCredits": 90, "countedCredits": 79, "gapCredits": 11, "isSatisfied": false },
      { "type": "COMMON", "requiredCredits": 14, "countedCredits": 14, "gapCredits": 0, "isSatisfied": true },
      { "type": "MODULE", "requiredCredits": 15, "countedCredits": 15, "gapCredits": 0, "isSatisfied": true },
      { "type": "OTHER", "requiredCredits": 9, "countedCredits": 4, "gapCredits": 5, "isSatisfied": false }
    ]
  },
  "courseAllocations": [
    {
      "selectionId": "3f2b8c1e-5d47-4a90-9c36-7e1d2f8a4b05",
      "courseId": "COM-001",
      "courseName": "分散式系統",
      "credits": 3,
      "status": "PLANNED",
      "allocations": [
        { "requirementType": "COMMON", "credits": 2 },
        { "requirementType": "OTHER", "credits": 1 }
      ],
      "uncountedCredits": 0
    },
    {
      "selectionId": "a81d6e42-0c9b-4f75-8b13-52c7e9d04f6a",
      "courseId": "APP-002",
      "courseName": "電子商務",
      "credits": 3,
      "status": "PLANNED",
      "allocations": [
        { "requirementType": "MODULE", "credits": 3 }
      ],
      "uncountedCredits": 0
    }
  ]
}
```

- `modules` 固定列出兩個模組。`totalCredits` 不套用上限，只供比較，不會重複計入合計（BR-13）。
- `requirements` 固定包含四項，依必修、共同課程、模組、其他排列。
- 每門課的 `allocations` 學分加上 `uncountedCredits`，必須等於該課程的 `credits`。
- 沒有任何選課紀錄時仍回傳 200，採計學分為 0，`courseAllocations` 為空陣列（AC-14）。

## 5. 錯誤格式

所有失敗回應使用相同格式：

```json
{
  "code": "COURSE_ALREADY_SELECTED",
  "message": "這門課已經加入，請先移除原紀錄再重新加入。"
}
```

| 欄位 | 型別 | 必填 | 說明 |
|---|---|---|---|
| `code` | string | 是 | 供程式判斷的固定代碼 |
| `message` | string | 是 | 給使用者看的說明 |

## 6. Requirement–API Mapping

| FR | API | 驗收條件 |
|---|---|---|
| FR-01 查詢目錄 | API-01 | AC-01（200）、AC-02（400） |
| FR-02 加入課程 | API-02 | AC-03（201）、AC-04（409）、AC-05（422） |
| FR-03 移除課程 | API-03 | AC-06（204）、AC-07（404） |
| FR-04 比較進度 | API-04 | AC-08、AC-10～AC-12、AC-14、AC-15（200） |
| FR-05 學分去向 | API-04 | AC-09、AC-11～AC-13、AC-16（200） |

## 7. 設計決策

| 決策 | 理由 |
|---|---|
| 進度使用 GET，不設計成 `POST /calculate` | 查詢不會改變資料；Path 以資源命名，不放動詞 |
| 不提供 `GET /course-selections` | API-04 已列出全部已加入的課程與 `selectionId`，另開一條會重複 |
| 不提供 PATCH | BR-03 規定以移除後重新加入來變更狀態。代價是學期結束後，把預計修改成已修需要多次操作；本系統以選課前試算為主，因此接受這個代價，維持 4 條 API |
| 課程不存在時，API-02 回傳 422，不用 404 | 請求的 Path 存在，問題在 Body 引用的課程；404 保留給 Path 指定的資源不存在 |
| 重複加入回傳 409 | 請求本身有效，但與現有紀錄衝突 |
| 目前與試算放在同一個回應 | 使用者的目的就是比較，一次查詢即可完成 |
