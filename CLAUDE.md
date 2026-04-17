# 建設公司形象網站 — 專案背景

## 專案概述

**類型**：建設公司形象網站（含後台管理系統）  
**開發模式**：個人接案，無固定時程與預算限制  
**開發者背景**：React 前端工程師，熟悉 Next.js、TypeScript、SCSS  
**部署目標**：AWS（EC2 + Nginx 自行管理）

---

## 技術選型（已確認，勿重新討論）

| 項目 | 選擇 | 備註 |
|------|------|------|
| 前端框架 | Next.js 14（App Router）+ TypeScript | SSG/ISR 對 SEO 友好 |
| 樣式 | SCSS（CSS Modules + Global 混用） | CSS Modules 避免 class 衝突 |
| 狀態管理 | Redux Toolkit | 全域狀態（登入資訊、UI 狀態） |
| 資料請求 | TanStack Query（React Query） | Server State 管理、cache、loading |
| 表單處理 | React Hook Form + Zod | 型別安全的表單驗證 |
| UI 元件庫 | shadcn/ui | 可自定義，不綁死套件 |
| 身份驗證 | JWT 由 Express 發放 | 前後端分離架構，不用 NextAuth.js |
| 後端框架 | Node.js + Express + TypeScript | 獨立 API Server |
| ORM | Prisma | 搭配 PostgreSQL |
| 資料庫 | PostgreSQL（AWS RDS） | |
| 檔案儲存 | AWS S3 | 工程案例照片等媒體檔案 |

---

## 專案架構

### 前後端分離 — 兩個獨立專案

```
construction-frontend/        # Git Repo 1 — Next.js 14
construction-backend/         # Git Repo 2 — Express + Prisma
```

### 前端資料夾結構

```
construction-frontend/
└── src/
    ├── app/
    │   ├── (public)/         # 對外前台網站
    │   │   ├── page.tsx
    │   │   ├── about/
    │   │   ├── services/
    │   │   ├── projects/[slug]/
    │   │   ├── news/[slug]/
    │   │   └── contact/
    │   ├── admin/            # 後台管理
    │   │   ├── login/
    │   │   ├── dashboard/
    │   │   ├── projects/
    │   │   ├── news/
    │   │   ├── services/
    │   │   ├── banners/
    │   │   └── contacts/
    │   ├── layout.tsx
    │   └── globals.scss
    ├── components/
    │   ├── ui/               # shadcn/ui 元件
    │   ├── layout/           # Header, Footer, Sidebar, Navbar
    │   ├── public/           # 前台專用元件
    │   └── admin/            # 後台專用元件
    ├── lib/
    │   ├── api/
    │   ├── utils/
    │   └── validations/
    ├── store/                # Redux Toolkit
    ├── hooks/
    ├── types/
    └── styles/
```

---

## AWS 部署架構

```
Route 53 → CloudFront → EC2 + Nginx
  ├── Next.js (port 3000)
  └── Express (port 4000)
       ├── RDS PostgreSQL
       └── S3 Bucket
```

Nginx 反向代理：`/` → Next.js，`/api` → Express。Process 管理用 pm2。

---

## 前台頁面規劃

| 路由 | 頁面 | Render 方式 |
|------|------|-------------|
| `/` | 首頁 | SSG |
| `/about` | 關於我們 | SSG |
| `/services` | 服務項目 | SSG |
| `/projects` | 工程案例列表 | ISR |
| `/projects/[slug]` | 工程案例詳細頁 | ISR |
| `/news` | 最新消息列表 | ISR |
| `/news/[slug]` | 最新消息詳細頁 | ISR |
| `/contact` | 聯絡我們 | SSG |

### 首頁區塊（由上至下）

1. Hero Banner（全寬輪播圖 + 標語）
2. 公司簡介（文字 + 圖片）
3. 服務項目（卡片列表）
4. 精選工程案例（Grid 卡片）
5. 最新消息（3 則）
6. 聯絡我們 CTA

---

## 後台管理功能

**權限**：`SUPER_ADMIN` / `ADMIN` / `EDITOR`

**功能模組**：
- 工程案例 CRUD（含多圖上傳、分類標籤）
- 首頁 Banner 管理（排序、啟用/停用）
- 最新消息 CRUD
- 服務項目管理
- 聯絡表單收件匣（標記已讀）
- 每頁 SEO 欄位管理

---

## 開發進度

- [x] 技術選型確認
- [x] 架構規劃完成
- [x] 前台頁面規劃完成
- [x] DB Schema 初步規劃
- [ ] DB Schema 最終確認
- [ ] API 設計
- [ ] 專案初始化（frontend + backend 兩個獨立專案）
- [ ] 前端開發
- [ ] 後端開發
- [ ] AWS 部署設定

---

## 待討論事項

1. `projects` 描述欄位 — 富文字還是純文字？
2. `services` — 只有卡片，還是需要獨立詳細頁？
3. 工程案例標籤（tags）— 分類一層夠嗎？
4. `news` 分類需求？
5. 多語系需求（中英文切換）？
