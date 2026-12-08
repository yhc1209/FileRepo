# 🛠️ FileRepo 開發者指南 (Developer Guide)

本文件專為參與 **FileRepo** 專案的開發者撰寫，說明本地開發環境建置、分支與版控規範、自動化 CI/CD 機制及版本發布流程。

---

## 📑 目錄

- [專案技術棧概覽](#專案技術棧概覽)
- [本地開發環境與工作流](#本地開發環境與工作流)
  - [前置需求](#前置需求)
  - [後端開發 (Backend)](#後端開發-backend)
  - [前端開發 (Frontend)](#前端開發-frontend)
  - [單元測試執行](#單元測試執行)
  - [本地 Docker Compose 整合測試](#本地-docker-compose-整合測試)
- [版本控制與分支策略](#版本控制與分支策略)
  - [分支管理規範](#分支管理規範)
  - [Commit 訊息規範](#commit-訊息規範)
  - [Pull Request (PR) 流程](#pull-request-pr-流程)
- [版本發布流程 (Release Workflow)](#版本發布流程-release-workflow)
  - [語意化版本號 (SemVer)](#語意化版本號-semver)
  - [建立與推送 Git Tag](#建立與推送-git-tag)
- [CI/CD 與 Docker 映像檔版本機制](#cicd-與-docker-映像檔版本機制)
  - [工作流觸發條件](#工作流觸發條件)
  - [Docker Image 標籤規則對照表](#docker-image-標籤規則對照表)
  - [拉取與執行 GHCR 映像檔](#拉取與執行-ghcr-映像檔)

---

## 專案技術棧概覽

- **後端 (Backend)**: .NET 9.0 (ASP.NET Core Web API), Entity Framework Core 9 (SQLite), JWT Bearer / TOTP 2FA, Swagger / OpenAPI
- **前端 (Frontend)**: Angular 19 (Standalone Components, Signals), RxJS 7.8, Nginx (容器化交付)
- **容器化與編排**: Docker (Multi-stage build), Docker Compose
- **CI/CD**: GitHub Actions, GitHub Container Registry (GHCR)

---

## 本地開發環境與工作流

### 前置需求

- [.NET 9.0 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- [Node.js 20+ 與 npm](https://nodejs.org/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Git](https://git-scm.com/)

---

### 後端開發 (Backend)

後端專案位於 `backend/FileRepo.Api`。

1. **進入後端專案目錄**：
   ```bash
   cd backend/FileRepo.Api
   ```

2. **還原 NuGet 相依套件**：
   ```bash
   dotnet restore
   ```

3. **啟動後端 Web API**：
   ```bash
   dotnet run
   ```
   - 預設啟動端點為 `http://localhost:5000`
   - Swagger 介面：`http://localhost:5000/swagger`
   - 資料庫為本機 SQLite (`filerepo.db`)，檔案上傳儲存於 `uploads/` 目錄。

---

### 前端開發 (Frontend)

前端專案位於 `frontend`。

1. **進入前端專案目錄**：
   ```bash
   cd frontend
   ```

2. **安裝 npm 相依模組**：
   ```bash
   npm install
   ```

3. **啟動開發伺服器**：
   ```bash
   npm start
   ```
   - 開發伺服器預設運行於 `http://localhost:4200`（或經由代理轉發至後端）。

4. **建置正式發布檔案**：
   ```bash
   npm run build
   ```

---

### 單元測試執行

後端測試專案位於 `backend/FileRepo.Api.Tests`，使用 xUnit 與 Moq 進行測試。

```bash
# 於根目錄執行所有單元測試
dotnet test backend/FileRepo.Api.Tests/FileRepo.Api.Tests.csproj
```

---

### 本地 Docker Compose 整合測試

若需在本地模擬生產環境（包含 Nginx 反向代理與前後端容器網路）：

```bash
# 構建並於背景啟動所有服務
docker-compose up --build -d

# 查看運行中的容器紀錄
docker-compose logs -f

# 停止並移除容器與網路
docker-compose down
```

- 前端入口：`http://localhost:8080`
- 後端 Swagger：`http://localhost:5000/swagger`

---

## 版本控制與分支策略

本專案採用以 **GitHub Flow** 為基礎的分支管理流程：

```
main (保護分支 / 穩定版本)
  ▲
  │ Pull Request (通過 CI 驗證後 Squash & Merge)
  │
feature/* 或 fix/* (功能/修復分支)
```

### 分支管理規範

1. **`main` 分支**：
   - 永遠保持可部署的穩定狀態。
   - 禁止直接 `git push origin main`，所有變更皆須透過 Pull Request 合併。
2. **工作分支命名慣例**：
   - 新功能開發：`feature/功能名稱` 或 `feat/功能名稱`（例如：`feat/chunk-upload`）
   - 問題修復：`fix/問題名稱` 或 `bugfix/問題名稱`（例如：`fix/cors-header`）
   - 重構優化：`refactor/重構範圍`（例如：`refactor/auth-service`）
   - 文件維護：`docs/主題名稱`（例如：`docs/api-guide`）

### Commit 訊息規範

建議遵循 [Conventional Commits](https://www.conventionalcommits.org/) 格式：

```
<type>(<scope>): <subject>

[可選 body]
```

常見 Type：
- `feat`: 新增功能
- `fix`: 錯誤修正
- `refactor`: 重構（非新增功能亦非除錯）
- `test`: 增加或修改測試
- `docs`: 文件更動
- `chore`: 建置流程、依賴套件更新或配置調整

範例：
```
feat(auth): 支援 TOTP 雙層身分驗證
fix(upload): 修正檔案大小超過 2GB 時的 Range 溢位問題
docs(workflow): 更新 GitHub Actions 映像檔標籤文件
```

### Pull Request (PR) 流程

1. 從最新 `main` 建立分支：`git checkout -b feat/my-feature`
2. 進行開發並確保通過本機測試（`dotnet test` 與 `npm run build`）。
3. 提交變更並推送到遠端分支。
4. 在 GitHub 建立 Pull Request 指向 `main`。
5. **CI 驗證**：PR 建立與更新時，GitHub Actions 會自動執行後端 Publish 與前端 Docker Build 驗證（此階段不會推送 Image 至 GHCR）。
6. 通過 Review 與 CI 後，由維護者以 **Squash and Merge** 合併入 `main`。

---

## 版本發布流程 (Release Workflow)

### 語意化版本號 (SemVer)

版本標籤遵循 [Semantic Versioning 2.0.0](https://semver.org/lang/zh-TW/)：
格式為 `vMAJOR.MINOR.PATCH`（例如 `v1.2.0`）：
- **MAJOR**：有重大不相容的 API 或架構異動
- **MINOR**：向下相容的功能性新增
- **PATCH**：向下相容的錯誤修正

### 建立與推送 Git Tag

當準備發布正式版本時，請於 `main` 分支上打標籤並推送：

```bash
# 1. 確保位於最新 main 分支
git checkout main
git pull origin main

# 2. 建立附註標籤 (Annotated Tag)
git tag -a v1.0.0 -m "Release v1.0.0: 正式版發布"

# 3. 推送 Tag 至遠端 GitHub 儲存庫
git push origin v1.0.0
```

> 💡 **提示**：若需刪除遠端錯誤的 Tag：
> ```bash
> git tag -d v1.0.0
> git push origin --delete v1.0.0
> ```

---

## CI/CD 與 Docker 映像檔版本機制

專案的自動化工作流定義於 `.github/workflows/ci.yml`。

### 工作流觸發條件

| 觸發事件 | 觸發條件 | 執行行為 | Push 到 GHCR |
| :--- | :--- | :--- | :---: |
| **Pull Request** | 目標分支為 `main` | 驗證 .NET Publish 與前後端 Dockerfile 編譯 | ❌ 否 |
| **Push 分支** | 推送至 `main` 分支 | 建置並推送日常更新映像檔 | ✅ 是 |
| **Push Tag** | 推送符合 `v*` 標籤（如 `v1.0.0`） | 建置並推送正式版本映像檔 | ✅ 是 |

### Docker Image 標籤規則對照表

當 CI 建置完成後，映像檔會發布至 GitHub Container Registry (`ghcr.io`)：
- 後端映像檔：`ghcr.io/<owner>/filerepo-backend`
- 前端映像檔：`ghcr.io/<owner>/filerepo-frontend`

產生的 Tag 規則如下：

| 情境 | 範例觸發 | 產生的 Docker Tags | 說明 |
| :--- | :--- | :--- | :--- |
| **推送至 main** | Commit: `a1b2c3d` | `latest`<br>`sha-a1b2c3d` | `latest` 指向主分支最新狀態；`sha-*` 提供不可變追溯 |
| **推送版本 Tag** | Tag: `v1.2.3` | `1.2.3`<br>`1.2`<br>`1`<br>`v1.2.3`<br>`sha-xxxxxxx` | 支援指定完整版號（`1.2.3`）或浮動主次版號（`1.2`、`1`） |

### 拉取與執行 GHCR 映像檔

如需在正式主機或測試環境拉取特定版本的映像檔：

```bash
# 登入 GHCR (若儲存庫為私有)
echo $GITHUB_TOKEN | docker login ghcr.io -u <YOUR_GITHUB_USERNAME> --password-stdin

# 拉取最新穩定版 (latest)
docker pull ghcr.io/<owner>/filerepo-backend:latest
docker pull ghcr.io/<owner>/filerepo-frontend:latest

# 拉取特定語意化版本 (例如 1.0.0)
docker pull ghcr.io/<owner>/filerepo-backend:1.0.0
docker pull ghcr.io/<owner>/filerepo-frontend:1.0.0

# 拉取特定 Commit 版本
docker pull ghcr.io/<owner>/filerepo-backend:sha-a1b2c3d
```
