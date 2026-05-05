# RPG Sample Project

這個專案是一個包含後端 (Golang + Gin + PostgreSQL) 和前端 (React) 的全端應用程式。

## 資料夾結構

- `/backend/api`: 後端 API，使用 Golang 和 Gin 框架。
- `/backend/db`: 資料庫相關檔案，包含初始化 SQL 腳本 (`init/01-init.sql`)。
- `/frontend`: 前端介面，使用 React 建立。
- `docker-compose.yml`: 用於快速啟動所有服務的 Docker Compose 設定檔。

## 快速開始

請確保您的系統已安裝 [Docker](https://www.docker.com/) 與 [Docker Compose](https://docs.docker.com/compose/)。

在專案根目錄中執行以下指令以啟動所有服務：

```bash
docker-compose up --build
```

或使用較新的 Docker Compose v2：

```bash
docker compose up --build
```

### 服務端點

- 前端 (React): `http://localhost:3000`
- 後端 API (Gin): `http://localhost:8080`
- 資料庫 (PostgreSQL): `localhost:5432`

## 開發說明

### 後端 API

進入 `/backend/api` 資料夾，您可以執行以下指令（需要安裝 Go 環境）：

```bash
go mod tidy
go run main.go
```

### 前端

進入 `/frontend` 資料夾，您可以執行以下指令（需要安裝 Node.js 環境）：

```bash
npm install
npm start
```
