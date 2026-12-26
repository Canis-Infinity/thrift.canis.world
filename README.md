# THRIFT｜二手好物

二手物品展示、訪客／會員購物車、獨立帳號、商品／分類／訂單／帳號管理。

前端根目錄為 `thrift`，API 在相鄰 `backend/src/thrift`。Repo：<https://github.com/Canis-Infinity/thrift.canis.world.git>。

## 啟動

先依 backend 既有設定啟動 MongoDB 與 backend（沿用 `MONGODB_CONNECT`，不需 replica set 或額外資料庫）。

在 `thrift` 執行：

```sh
docker compose up -d --build --force-recreate
```

開啟 <http://localhost:7346>。預設透過 `http://host.docker.internal:7344` 存取後端；不需要新增 `.env`。若要改連接埠或 API 位址，參考 `.env.example`。

Docker 建置階段執行 `npm ci` 和 production build，容器啟動時直接執行 standalone 伺服器；首次需等待依賴下載與字型下載。`docker compose ps` 的狀態為 healthy 代表前端已就緒。對外代理請將 `thrift.canis.world` 指向前端 7346，HTTPS 可啟用 PWA。反向代理上傳限制至少 13MB；Nginx 可設 `client_max_body_size 16m;`。

在 backend 建立管理員：

```sh
npm run create-thrift-admin
# 或
docker compose exec backend node scripts/create-thrift-admin.js
```

依提示輸入姓名、信箱、手機及密碼，不需要填寫管理員聯繫平台或帳號。密碼至少 12 個字元。顧客可由訂單頁的「聯絡 Canis」前往 <https://link.canis.world>。此指令不影響 debt 帳號。

## 管理導覽

桌面使用 shadcn Base UI Navigation Menu，手機使用 Sidebar。商店管理分為 `/admin/products`（商品）、`/admin/categories`（分類）、`/admin/orders`（訂單）、`/admin/users`（帳號）；`/admin` 會導向商品管理。改名與密碼仍在 `/settings`。

頁內錨點採平滑捲動，並尊重系統「減少動態效果」設定。

## 開發與檢查

```sh
npm ci
npm run dev
npm run typecheck
npm run lint
npm run format:check
npm run build
```

本機 `npm run dev` 預設呼叫 `http://127.0.0.1:7344`。Docker 使用 `.env.example` 中的內部位址。

後端整合測試（使用自動建立與銷毀的單機 MongoDB）：

```sh
cd ../backend
npm test
```

端對端測試：先於 backend 設定 `THRIFT_E2E=1` 並執行 `node scripts/thrift-e2e-server.js`，啟動臨時 API 17446；再將前端 `INTERNAL_API_BASE_URL` 指向此 API，啟動前端後執行：

```sh
npm run test:e2e
```

測試預設 URL `http://localhost:7346`，可用 `E2E_BASE_URL` 覆蓋。測試管理員僅存在臨時資料庫，請勿用於正式站。

## 技術與元件

Next.js App Router、React、TypeScript、Tailwind v4、shadcn/ui Base UI、Dice UI File Upload、Lucide、zod、next-themes、nextjs-toploader、Prettier、PWA。

初始化使用指定的 `npx shadcn@latest init --preset b1YmqvjO4 --template next --pointer`。`components/ui` 保留 registry 原生輸出；業務邏輯由外層元件組合。

## 功能規劃與限制

完整規則及查漏補缺結果見 [IMPLEMENTATION.md](./IMPLEMENTATION.md)。後端維運見 `../backend/docs/thrift.md`。

所有 commit／push 必須經 `@canis22788/git-czx`，且 commit 包含 type、scope、中文 subject 與中文條列 body。此套件目前提供 commit 介面，沒有 push 子命令，未自行改用原生 git push。

新會員註冊後須等待審核，系統依設定寄信通知管理員前往「帳號管理」核准。管理員核准註冊申請後，系統會寄送電子郵件到申請人的註冊信箱。恢復停用帳號時不會重寄。既有會員與訪客結帳不受影響。

## 操作通知

使用 [shadcn Base UI Toast](https://ui.shadcn.com/docs/components/base/toast)。單次提示使用 `toast.add`，非同步操作使用 `toast.promise` 在同一則通知中呈現進度和結果。失敗時 Promise 仍會拒絕，呼叫端須處理失敗並保留可重試的狀態。

## 正式映像維護

使用 Docker BuildKit 與 Node.js 24 多階段建置。開發與更新相依套件沿用 npm，只提交 package-lock.json。Docker 以固定摘要的 Bun 1.5.0 讀取 npm 鎖檔，使用 --frozen-lockfile 與 --ignore-scripts 安裝，不執行相依套件的安裝腳本。專案建置腳本由 Node.js 執行。正式容器不包含 Bun。更新程式後執行 `docker compose up -d --build`。更新基底時核對 Dockerfile 的版本及 SHA-256，執行 `docker compose build --pull --no-cache` 再執行 `docker compose up -d`，確保 Alpine 安全更新重新套用。正式映像不含 npm，請在有 npm 的建置環境執行 `npm audit`。

映像只帶入 Next.js standalone 伺服器和靜態資源，以非 root 帳號執行。部署後驗證首頁與靜態資源。
