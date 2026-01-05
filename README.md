# Nacos Docker Template

這個專案提供了一個基於 Docker 的 Nacos 環境，預設啟動 **Standalone** 模式，並使用 **MySQL 8.0** 作為後端儲存以確保資料持久化。

## 1. 本機環境要求 (Prerequisites)

*   [Docker](https://www.docker.com/get-started)
*   [Docker Compose](https://docs.docker.com/compose/install/)

## 2. 快速啟動 (Quick Start)

在專案根目錄下執行以下指令：

```bash
# 啟動所有服務 (MySQL, Nacos, Nacos-Init)
docker-compose up -d
```

啟動後，`nacos-init` 容器會自動將 `conf/example-service-config.yaml` 的內容導入 Nacos 系統中。

## 3. 存取資訊 (Access Info)

*   **Nacos 控制台 (UI)**: [http://localhost:8080/](http://localhost:8080/)
*   **Nacos API 埠號**: `8848` (API 路徑為 `/nacos/v1/...`)
*   **預設帳號**: `nacos`
*   **預設密碼**: `nacos` (啟動後第一次登入可能會要求初始化密碼)

## 4. 目錄結構 (Directory Structure)

*   `conf/`: 存放設定檔
    *   `application.properties`: Nacos 伺服器設定 (目前由環境變數主要控制)
    *   `mysql-schema.sql`: MySQL 資料表初始化腳本
    *   `example-service-config.yaml`: 範例業務設定檔 (自動導入)
*   `logs/`: Nacos 運行日誌 (已加入 .gitignore)
*   `mysql/data/`: MySQL 數據持久化目錄 (已加入 .gitignore)

## 5. 進階設定 (Advanced Configuration)

### 身份驗證安全
Nacos 2.2.0+ 強制要求在啟動時設置密鑰。
*   `NACOS_AUTH_TOKEN`: 位於 `docker-compose.yml` 中，預設為 Base64 編碼。
*   自定義認證：若需變更身份驗證機制，請修改 `docker-compose.yml` 中的 `NACOS_AUTH_IDENTITY` 相關變數。

### 資料庫連接
Nacos 與 MySQL 的連接參數已優化（包含 `allowPublicKeyRetrieval=true`），相關設定詳見 `docker-compose.yml` 中的環境變數。

## 6. 常見問題 (FAQ)

*   **如何修改自動導入的設定？**
    修改 `conf/example-service-config.yaml` 後，執行 `docker-compose restart nacos-init` 即可重新觸發同步。
*   **資料會遺失嗎？**
    不會。MySQL 數據透過 Docker Volume 映射到本地 `./mysql/data`，只要不手動刪除該目錄，數據將會永久保存。
*   **埠號衝突怎麼辦？**
    若 8848 或 8080 已被佔用，請在 `docker-compose.yml` 的 `ports` 部分修改對外映射的埠號。