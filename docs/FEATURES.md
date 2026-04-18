# FEATURES.md

## 功能完成狀態

| 功能模組 | 狀態 | 說明 |
|----------|------|------|
| 用戶認證（Auth） | 完成 | 註冊、登入、JWT 發放、個人資料 |
| 商品列表（Products） | 完成 | 公開分頁列表、商品詳情 |
| 購物車（Cart） | 完成 | 雙模式認證（訪客/登入）、數量累加、庫存檢查 |
| 訂單（Orders） | 完成 | 從購物車建立、扣庫存 transaction、模擬付款 |
| 後台商品管理（Admin Products） | 完成 | CRUD、刪除前檢查未完成訂單 |
| 後台訂單管理（Admin Orders） | 完成 | 列表（含狀態篩選）、詳情 |
| 前台 SSR 頁面 | 完成 | EJS 渲染，JS 另行呼叫 API |
| OpenAPI 文件 | 完成 | swagger-jsdoc 從 JSDoc 生成 |

---

## 1. 用戶認證（Auth）

**路由前綴**：`/api/auth`

### POST /api/auth/register — 註冊

**請求 body（必填）**：

| 欄位 | 型別 | 規則 |
|------|------|------|
| email | string | 合法 email 格式（正規表達式驗證） |
| password | string | 最少 6 字元 |
| name | string | 非空字串 |

**業務邏輯**：
1. 驗證三欄位皆存在、email 格式正確、password 長度 ≥ 6
2. 查詢 DB 確認 email 未被使用，否則回 409
3. 以 bcrypt（10 rounds）hash 密碼
4. 插入 users 表，role 固定為 `'user'`
5. 簽發 JWT（7 天有效期），直接回傳 token

**成功回應（201）**：
```json
{
  "data": {
    "user": { "id": "...", "email": "...", "name": "...", "role": "user" },
    "token": "<JWT>"
  },
  "error": null,
  "message": "註冊成功"
}
```

**錯誤情境**：
- 400 `VALIDATION_ERROR`：欄位缺失、email 格式錯誤、密碼過短
- 409 `CONFLICT`：Email 已被註冊

---

### POST /api/auth/login — 登入

**請求 body（必填）**：`email`、`password`

**業務邏輯**：
1. 以 email 查 DB，用戶不存在也回 401（避免 email 枚舉攻擊）
2. `bcrypt.compareSync` 驗證密碼
3. 簽發 JWT，回傳 token 與用戶基本資料

**成功回應（200）**：`data.user`（id, email, name, role）+ `data.token`

**錯誤情境**：
- 400 `VALIDATION_ERROR`：缺少 email 或 password
- 401 `UNAUTHORIZED`：Email 或密碼錯誤（刻意不分開提示）

---

### GET /api/auth/profile — 取得個人資料

**認證**：JWT Bearer（必須）

回傳當前登入用戶的完整資料（id, email, name, role, created_at）。

**錯誤情境**：
- 401：未登入或 token 無效

---

## 2. 商品列表（Products）

**路由前綴**：`/api/products`  
**認證**：無（完全公開）

### GET /api/products — 商品列表

**查詢參數**：

| 參數 | 型別 | 預設值 | 限制 |
|------|------|--------|------|
| page | integer | 1 | 最小 1 |
| limit | integer | 10 | 最小 1，最大 100 |

**業務邏輯**：
- 依 `created_at DESC` 排序
- 回傳商品陣列與分頁資訊（total, page, limit, totalPages）

**成功回應（200）**：
```json
{
  "data": {
    "products": [
      {
        "id": "...", "name": "粉色玫瑰花束",
        "description": "...", "price": 1680, "stock": 30,
        "image_url": "...", "created_at": "...", "updated_at": "..."
      }
    ],
    "pagination": { "total": 8, "page": 1, "limit": 10, "totalPages": 1 }
  },
  "error": null,
  "message": "成功"
}
```

---

### GET /api/products/:id — 商品詳情

- 以 UUID 查單筆商品
- 404 `NOT_FOUND`：商品不存在

---

## 3. 購物車（Cart）

**路由前綴**：`/api/cart`  
**認證**：雙模式（JWT Bearer **或** `X-Session-Id` header）

### 雙模式認證行為

| 情境 | 行為 |
|------|------|
| Bearer token 有效 | 使用 `user_id` 作為 cart owner |
| Bearer token 存在但無效 | **立即 401**，不 fallback |
| 無 Bearer，有 X-Session-Id | 使用 `session_id` 作為 cart owner（訪客模式） |
| 兩者皆無 | 401 |

---

### GET /api/cart — 查看購物車

回傳當前 owner 的購物車項目列表，每個 item 包含商品資訊快照（JOIN products），並計算總金額：

```json
{
  "data": {
    "items": [
      {
        "id": "cart-item-uuid",
        "product_id": "product-uuid",
        "quantity": 2,
        "product": {
          "name": "粉色玫瑰花束",
          "price": 1680,
          "stock": 30,
          "image_url": "..."
        }
      }
    ],
    "total": 3360
  }
}
```

---

### POST /api/cart — 加入購物車

**請求 body**：

| 欄位 | 型別 | 必填 | 規則 |
|------|------|------|------|
| productId | string | 是 | 必須為現有商品 UUID |
| quantity | integer | 否（預設 1） | 正整數 |

**業務邏輯（累加機制）**：
- 若購物車已有同商品：**累加**數量（`existingQty + qty`），不替換
- 累加後總數量不可超過庫存，否則回 400 `STOCK_INSUFFICIENT`
- 新商品加入時同樣檢查庫存

**錯誤情境**：
- 400 `VALIDATION_ERROR`：productId 缺失、quantity 非正整數
- 400 `STOCK_INSUFFICIENT`：庫存不足
- 404 `NOT_FOUND`：商品不存在

---

### PATCH /api/cart/:itemId — 修改數量

**請求 body**：`quantity`（正整數，必填）

- 只能修改屬於自己 owner 的購物車項目
- 直接**覆蓋**（非累加）數量
- 新數量不可超過庫存

---

### DELETE /api/cart/:itemId — 移除項目

- 只能刪除屬於自己 owner 的項目
- 成功回傳 `data: null`

---

## 4. 訂單（Orders）

**路由前綴**：`/api/orders`  
**認證**：JWT Bearer（全部路由必須，router 層級掛載 authMiddleware）

### POST /api/orders — 建立訂單

**請求 body（必填）**：

| 欄位 | 型別 | 規則 |
|------|------|------|
| recipientName | string | 非空 |
| recipientEmail | string | 合法 email 格式 |
| recipientAddress | string | 非空 |

**業務邏輯（Transaction）**：

此操作在單一 SQLite transaction 內原子完成：

1. 讀取當前用戶的購物車（`user_id` 比對，不含 session_id 購物車）
2. 若購物車為空，回 400 `CART_EMPTY`
3. 逐項確認庫存，任一不足則回 400 `STOCK_INSUFFICIENT`（列出不足商品名稱）
4. 計算總金額（Σ price × quantity，以下單當時商品價格為準）
5. **Transaction 內**：
   - INSERT orders（含訂單號 `ORD-YYYYMMDD-XXXXX`）
   - INSERT order_items（每項商品的名稱、價格、數量**快照**，price_id 保留但無 FK）
   - UPDATE products SET stock = stock - quantity（每個商品）
   - DELETE FROM cart_items WHERE user_id = ?（清空購物車）

**成功回應（201）**：回傳訂單 id、order_no、total_amount、status、items、created_at

---

### GET /api/orders — 我的訂單列表

- 只回傳當前 JWT 用戶的訂單
- 依 `created_at DESC` 排序
- 回傳：id, order_no, total_amount, status, created_at（不含明細）

---

### GET /api/orders/:id — 訂單詳情

- 查詢條件：`id = ? AND user_id = ?`（確保只能查自己的訂單）
- 404 若不存在或不屬於自己
- 回傳完整訂單資料 + order_items 陣列

---

### PATCH /api/orders/:id/pay — 模擬付款

**請求 body**：

| 欄位 | 型別 | 值 |
|------|------|----|
| action | string | `"success"` 或 `"fail"` |

**業務邏輯**：
- 只能對 `status === 'pending'` 的訂單操作，否則 400 `INVALID_STATUS`
- `action: 'success'` → status 更新為 `'paid'`
- `action: 'fail'` → status 更新為 `'failed'`
- 確認訂單屬於自己（`user_id` 比對）

---

## 5. 後台商品管理（Admin Products）

**路由前綴**：`/api/admin/products`  
**認證**：JWT Bearer + admin role（router 層級雙重 middleware）

### GET /api/admin/products — 後台商品列表

與公開列表相同，支援 `page`、`limit` 分頁查詢，差異僅在於需要 admin 認證。

---

### POST /api/admin/products — 新增商品

**請求 body**：

| 欄位 | 型別 | 必填 | 規則 |
|------|------|------|------|
| name | string | 是 | 非空 |
| description | string | 否 | |
| price | integer | 是 | 正整數 |
| stock | integer | 是 | 非負整數（≥ 0） |
| image_url | string | 否 | |

成功回傳 201 + 完整商品資料。

---

### PUT /api/admin/products/:id — 編輯商品

**請求 body**（所有欄位皆為選填，只更新提供的欄位）：

- `name`：若提供不能為空字串
- `price`：若提供必須為正整數
- `stock`：若提供必須為非負整數

更新時同步更新 `updated_at = datetime('now')`。

---

### DELETE /api/admin/products/:id — 刪除商品

**刪除保護機制**：刪除前查詢 `order_items JOIN orders WHERE product_id = ? AND status = 'pending'`，若有未完成訂單則回 409 `CONFLICT`，拒絕刪除。

`paid` 或 `failed` 訂單中的商品可以刪除（因訂單已結束）。

---

## 6. 後台訂單管理（Admin Orders）

**路由前綴**：`/api/admin/orders`  
**認證**：JWT Bearer + admin role

### GET /api/admin/orders — 後台訂單列表

**查詢參數**：

| 參數 | 型別 | 說明 |
|------|------|------|
| page | integer | 頁碼（預設 1） |
| limit | integer | 每頁筆數（預設 10，最大 100） |
| status | string | 篩選狀態：`pending`、`paid`、`failed`（選填，不提供則回傳全部） |

回傳所有用戶的訂單（不限 user_id），包含用戶 ID、收件資訊。

---

### GET /api/admin/orders/:id — 後台訂單詳情

- 回傳完整訂單 + order_items + 下單用戶資訊（name, email）
- 404 若不存在

---

## 7. 前台 SSR 頁面

| URL | pageScript | 說明 |
|-----|-----------|------|
| `/` | `index` | 首頁，商品列表 |
| `/products/:id` | `product-detail` | 商品詳情，productId 由 EJS locals 傳入 |
| `/cart` | `cart` | 購物車 |
| `/checkout` | `checkout` | 結帳頁面 |
| `/login` | `login` | 登入／註冊（同一頁面） |
| `/orders` | `orders` | 我的訂單列表 |
| `/orders/:id` | `order-detail` | 訂單詳情；`paymentResult` 由 query param `?payment=` 傳入 |
| `/admin/products` | `admin-products` | 後台商品管理（admin layout） |
| `/admin/orders` | `admin-orders` | 後台訂單管理（admin layout） |
