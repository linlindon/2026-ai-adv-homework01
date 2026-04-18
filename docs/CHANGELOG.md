# CHANGELOG.md

## [1.0.0] - 2026-04-18

### 新增

- 用戶認證系統（註冊、登入、JWT 發放、個人資料）
- 公開商品列表與詳情 API（分頁支援）
- 購物車功能（雙模式認證：JWT 登入用戶 + X-Session-Id 訪客）
- 訂單建立（Transaction：建立訂單、快照商品價格、扣庫存、清空購物車）
- 模擬付款（pending → paid / failed 狀態流）
- 後台商品 CRUD（含刪除保護：有 pending 訂單時拒絕刪除）
- 後台訂單管理（列表含狀態篩選、詳情含用戶資訊）
- SSR 頁面渲染（EJS）：前台購物流程 + 後台管理介面
- Tailwind CSS v4 整合
- OpenAPI 3.0.3 文件（swagger-jsdoc，從 JSDoc 自動生成）
- Vitest + Supertest 整合測試套件
- SQLite WAL 模式 + 外鍵約束
- 8 筆花卉商品 seed 資料
