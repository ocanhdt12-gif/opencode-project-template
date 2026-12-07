# React + Node.js — Tech Stack

> Example/default for React + Node projects only. Không phải rule global.
> Luôn đọc `.context/project-config.md` trước: ORM lấy từ `db_tool`, package manager lấy từ
> `package_manager`. Nếu unset/`none`, không giả định Prisma/pnpm.

## Core

| Category | Technology | Version |
|----------|-----------|---------|
| Language | TypeScript | 7.0.2 (pin exact — Rust-based `tsc`, ~10x nhanh) |
| Runtime | Node.js | 24 LTS (minimum — active LTS); CI matrix test thêm Node 26 LTS, không phải default |
| Frontend | React | 19.3.1 (pin exact) |
| Bundler | Vite | 8.4.0 (pin exact) |
| React Compiler | oxc-transform-react (native Rust, experimental) | 0.156.0 (pin exact — phải nằm trong peer range của `@vitejs/plugin-react` 6.3.0: `>=0.152.0 <0.157.0`); bật qua `react({ compiler: true })` |
| Backend | Express | 4.x (4.22.3). Express 5 (5.3.0) đã stable nhưng là bump major — chỉ nâng khi project chủ động chọn |
| ORM | From `project-config → db_tool` | `none` / `prisma` / `drizzle` / `other`; không giả định Prisma |
| Validation | Zod | 4.x (4.6.7) |

## Frontend Stack

| Category | Library | Notes |
|----------|---------|-------|
| Routing | React Router | v8 (8.5.3) |
| Server State | TanStack Query | v5 (5.108.4) — cache, refetch, mutations |
| State | Zustand | Simple, no boilerplate |
| Forms | React Hook Form + Zod | Validation |
| UI Framework | Tailwind CSS | Utility-first |
| UI Components | shadcn/ui | Copy-paste, customizable |
| Icons | Lucide React | Tree-shakeable |
| HTTP Client | ky / fetch | Lightweight |
| Date | date-fns | Immutable, tree-shakeable |
| Animation | `<ViewTransition>` (React 19.3 — **stable**) | View Transitions API native: enter/exit/update/share qua Transitions/Suspense; `addTransitionType`; **Fragment Refs** stable — ưu tiên hơn kéo lib animation ngoài cho chuyển cảnh |

## Backend Stack

| Category | Library | Notes |
|----------|---------|-------|
| Framework | Express | Mature, vast ecosystem |
| Validation | Zod | Shared with frontend |
| Auth | jose (JWT) | Standard JWT library |
| Password | bcryptjs | Hashing |
| File Upload | multer | Multipart |
| Email | nodemailer | SMTP |
| Logging | pino | Fast, structured |
| Env | dotenv | .env loading |
| CORS | cors | Middleware |
| Rate Limit | express-rate-limit | Protection |

## Database

| Option | Use When |
|--------|----------|
| PostgreSQL | Production, complex queries, relations |
| MySQL | Legacy systems, specific hosting |
| MongoDB | Flexible schema, rapid prototyping |
| SQLite | MVP, single-server, development |

## Testing

| Category | Tool |
|----------|------|
| Unit (FE) | Vitest + Testing Library |
| Unit (BE) | Vitest |
| Integration | Vitest + supertest |
| E2E | Playwright |
| Coverage | c8 / istanbul |

## DevOps

| Category | Tool |
|----------|------|
| Package Manager | From `project-config → package_manager`; không giả định pnpm |
| Linting | ESLint (flat config) + **Oxlint** làm fast gate (`npx oxlint`, chạy trước ESLint — ~50x nhanh, hợp vòng verify của agent) |
| Formatting | Prettier (Oxfmt là lựa chọn thay thế — xem "Optional upgrade path") |
| Git Hooks | **Lefthook** 2.3.1 (`lefthook.yml`, job chạy song song — xem "Git hooks — Lefthook"); husky + lint-staged vẫn dùng được |
| CI | GitHub Actions / GitLab CI |

## Version Pinning

Always pin exact versions in `package.json`:
```json
"dependencies": {
  "react": "19.3.1",          // ✅ exact
  "react-router": "8.5.3",    // ✅ exact
  "zod": "4.6.7",             // ✅ exact
  "@tanstack/react-query": "5.108.4", // ✅ exact
  "express": "4.22.3"         // ✅ exact
}
"devDependencies": {
  "typescript": "7.0.2",      // ✅ exact — TS 7 (Rust tsc), không dùng 5.x/6.x
  "vite": "8.4.0",            // ✅ exact
  "vitest": "5.1.2",          // ✅ exact (5.x, không dùng 4.x)
  "@vitejs/plugin-react": "6.3.0",
  "oxc-transform-react": "0.156.0",  // ✅ exact — trong peer range plugin-react 6.3.0 (>=0.152.0 <0.157.0); không có bản 1.x
  "oxlint": "1.95.0",           // ✅ exact — fast lint gate chạy trước ESLint
  "lefthook": "2.3.1"           // ✅ exact — git hooks song song (thay husky + lint-staged)
}
// NOT "^18.2.0" or "~18.2.0"
```

## Git hooks — Lefthook

Lefthook 2.3.1: 1 file `lefthook.yml`, các job chạy **song song**, chỉ đụng file đang staged. Thay `husky + lint-staged`
(2 package + `.husky/` + khối `lint-staged` trong package.json); husky + lint-staged vẫn dùng được nếu project đã có.

```bash
npm install -D lefthook@2.3.1     # + trong package.json: "scripts": { "prepare": "lefthook install" }
npx lefthook install              # cài hook vào .git/hooks (npm install tự chạy qua "prepare")
```

```yaml
# lefthook.yml
pre-commit:
  parallel: true
  jobs:
    - name: oxlint
      glob: "*.{js,jsx,ts,tsx}"
      run: npx oxlint --deny-warnings {staged_files}   # --deny-warnings: warning cũng chặn commit
    - name: prettier
      glob: "*.{js,jsx,ts,tsx,json,md,css}"
      run: npx prettier --write {staged_files}
      stage_fixed: true                                # tự `git add` lại file vừa format
```

- Đã chạy thử trên repo mẫu (lefthook 2.3.1 + oxlint 1.95.0 + prettier): file sai format được **format lại và stage lại**; file có lỗi
  lint bị **chặn commit** (exit 1); commit chỉ đụng file không khớp glob thì job được **bỏ qua**; `LEFTHOOK=0 git commit` bỏ qua hook.
- Không có `--deny-warnings` thì oxlint chỉ in warning (exit 0) và commit vẫn qua — dễ tưởng hook đang chặn.
- Hook chỉ là lớp **nhanh cục bộ**. CI vẫn chạy full lint + typecheck + test (`.agent/devops.md`); không coi hook là gate duy nhất
  (người dùng `--no-verify` / `LEFTHOOK=0` vẫn commit được).
- Muốn thêm typecheck/test vào hook: để ở `pre-push`, đừng đặt ở `pre-commit` (chậm, làm người dùng quen `--no-verify`).

## Optional upgrade path — Vite+ (`vp` CLI)

> ⚠️ **Optional, KHÔNG bắt buộc.** Không phải dependency hiện tại của template. Chỉ cân nhắc khi
> muốn gộp toolchain; template vẫn chạy tốt với Vite 8 + Vitest 5 + ESLint + Prettier như bảng trên.

**Vite+ 1.x** (1.0 ra 9/2026; tại 11/2026 đã 1.8.0) gộp nhiều tool vào 1 dependency: Vite 8 + Vitest 5 + **Rolldown** +
**Oxlint** (1.95.0, linter Rust ~50x ESLint) + **Oxfmt** (formatter Rust, thay Prettier) + **tsdown** (+ Vite Task). Binary `vp`.

Điểm đáng cân nhắc nhất:

- `vp check` — format + lint + **type-check** trong 1 lượt (thay chuỗi ESLint → Prettier → `tsc --noEmit`).
- `vp dev` / `vp test` / `vp build` — build qua **Rolldown** (thay Rollup).
- `vp migrate` — gộp config rời (`.oxlintrc*`, `.oxfmtrc*`, lint-staged) vào 1 `vite.config.ts`.
- `vp env` — quản lý luôn Node + package manager.

**Đối chiếu với template hiện tại:** bảng DevOps ở trên khai **ESLint + Prettier**; Oxlint chỉ xuất
hiện lẻ tẻ (README, `anti-slop`) và template **chưa có Oxfmt** → nếu đi Vite+ thì đó chính là phần
toolchain còn thiếu, gộp lại sẽ bớt 3–4 config file rời.

> **Nếu chưa muốn ôm cả Vite+**, có thể swap riêng linter/formatter sang Oxc: **Oxlint** (1.95.0) thay
> ESLint + **Oxfmt** thay Prettier — đều viết bằng Rust, nhanh ~50x, cùng dòng công cụ với React
> Compiler native (`oxc-transform-react`) template đã dùng. Đây là mảnh toolchain còn thiếu so với bảng DevOps.

**Engine:** `vite-plus` yêu cầu `node ^22.18.0 || ^24.11.0 || >=26.0.0` — khớp baseline
**Node 24 LTS** ở bảng Core (Node 26 cũng nằm trong dải hỗ trợ).

**Khi nào KHÔNG nên đi:** project đã ổn định với ESLint/Prettier + plugin ESLint riêng, hoặc cần
rule ESLint đặc thù chưa có bản Oxlint tương đương.

Verify lại version trước khi dùng: `npm view vite-plus version` (tại 11/2026 = 1.8.0).
