# n8n Practice Project - AI Chat Workflow

本專案為 n8n 自動化工作流程的練習專案，主要實作 AI 聊天機器人的整合與自動化流程。

## 專案概述

此專案使用 n8n（一個開源的工作流程自動化工具）來建立一個 AI 聊天機器人工作流程。透過視覺化的節點編排方式，整合多個服務與 API，實現自動化的對話處理系統。

### 技術堆疊

- **n8n**: 工作流程自動化平台
- **AI Integration**: AI 聊天服務整合
- **Webhook**: 接收外部請求
- **HTTP Request**: API 呼叫與資料交換

---

## CRISP-DM 分析架構

本專案採用 CRISP-DM（Cross-Industry Standard Process for Data Mining）方法論進行分析與開發。

### 1. Business Understanding（商業理解）

#### 專案目標
- 學習並掌握 n8n 工作流程自動化工具的使用
- 理解如何整合 AI 服務到自動化流程中
- 建立可重複使用的聊天機器人工作流程模板
- 實踐 API 整合與資料處理的最佳實務

#### 學習成果
- 熟悉 n8n 的節點配置與連接方式
- 了解 Webhook 觸發機制
- 掌握 AI API 的呼叫與回應處理
- 學習工作流程的除錯與優化技巧

### 2. Data Understanding（資料理解）

#### 資料來源
- **使用者輸入**: 透過 Webhook 接收的聊天訊息
- **AI 回應**: 從 AI 服務 API 取得的回應資料
- **系統日誌**: n8n 執行過程中產生的日誌資料

#### 資料特性
- **輸入格式**: JSON 格式的 HTTP 請求
- **處理流程**: 文字訊息的接收、處理、轉發
- **輸出格式**: 結構化的 AI 回應資料

#### 工作流程視覺化

![Workflow Overview](WorkFlow.png)
*完整的 n8n 工作流程架構圖*

### 3. Data Preparation（資料準備）

#### 資料處理步驟

**Step 1: 資料接收與驗證**

![Step 1](Step1.png)
*第一步：接收並驗證輸入資料*

在此階段，工作流程會：
- 透過 Webhook 節點接收外部請求
- 驗證請求格式與必要欄位
- 提取使用者訊息內容
- 準備資料以供後續處理

**Step 2: 資料轉換與處理**

![Step 2](Step2.png)
*第二步：資料轉換與 API 呼叫準備*

此階段包含：
- 將使用者訊息格式化為 AI API 所需格式
- 設定 API 請求參數
- 處理認證與授權資訊
- 建立錯誤處理機制

### 4. Modeling（建模）

#### AI 整合架構

![AI Chat Integration](AIChat.png)
*AI 聊天服務整合示意圖*

#### 工作流程節點說明

1. **Webhook Trigger（觸發器）**
   - 功能：接收外部 HTTP 請求
   - 配置：設定接收路徑與方法（POST/GET）
   - 用途：作為工作流程的入口點

2. **Data Processing（資料處理）**
   - 功能：處理與轉換輸入資料
   - 配置：使用 Set 節點或 Function 節點
   - 用途：準備 API 呼叫所需的資料格式

3. **AI API Call（AI API 呼叫）**
   - 功能：呼叫 AI 聊天服務 API
   - 配置：HTTP Request 節點設定
   - 用途：取得 AI 生成的回應

4. **Response Handling（回應處理）**
   - 功能：處理 AI 回應並格式化輸出
   - 配置：資料映射與轉換
   - 用途：將結果回傳給使用者

#### 工作流程邏輯

```
使用者請求 → Webhook 接收 → 資料驗證 → 格式轉換 → 
AI API 呼叫 → 回應處理 → 結果回傳
```

### 5. Evaluation（評估）

#### 工作流程效能評估

**成功指標**
- ✅ Webhook 成功接收並觸發工作流程
- ✅ 資料格式正確轉換
- ✅ AI API 成功回應
- ✅ 完整的錯誤處理機制

**學習成效**
- 掌握 n8n 基本操作與節點配置
- 理解 API 整合的完整流程
- 學會使用視覺化工具建立自動化流程
- 具備除錯與優化工作流程的能力

**改進方向**
- 增加更多錯誤處理分支
- 實作重試機制
- 加入日誌記錄功能
- 優化回應時間

### 6. Deployment（部署）

#### 部署環境
- **開發環境**: 本地 n8n 實例
- **執行方式**: Docker 容器或本地安裝
- **觸發方式**: Webhook URL

#### 使用方式

1. **匯入工作流程**
   ```bash
   # 在 n8n 介面中選擇 "Import from File"
   # 選擇 workflow.json 檔案
   ```

2. **配置憑證**
   - 設定 AI API 的 API Key
   - 配置必要的認證資訊

3. **啟動工作流程**
   - 點擊 "Active" 開關啟動工作流程
   - 取得 Webhook URL

4. **測試工作流程**
   ```bash
   # 使用 curl 測試
   curl -X POST https://your-n8n-instance/webhook/your-path \
     -H "Content-Type: application/json" \
     -d '{"message": "Hello, AI!"}'
   ```

---

## 專案結構

```
Hw0503/
├── README.md           # 專案說明文件（本檔案）
├── workflow.json       # n8n 工作流程定義檔
├── WorkFlow.png        # 完整工作流程截圖
├── Step1.png          # 步驟一截圖
├── Step2.png          # 步驟二截圖
└── AIChat.png         # AI 聊天整合截圖
```

## 快速開始

### 前置需求

- n8n 安裝（Docker 或本地安裝）
- AI API 金鑰（如 OpenAI、Claude 等）
- 基本的 HTTP 與 JSON 知識

### 安裝步驟

1. **安裝 n8n**
   ```bash
   # 使用 Docker
   docker run -it --rm \
     --name n8n \
     -p 5678:5678 \
     -v ~/.n8n:/home/node/.n8n \
     n8nio/n8n
   ```

2. **匯入工作流程**
   - 開啟 n8n 介面（http://localhost:5678）
   - 點擊右上角的選單
   - 選擇 "Import from File"
   - 上傳 `workflow.json`

3. **配置 API 憑證**
   - 在工作流程中找到 HTTP Request 節點
   - 設定 AI API 的認證資訊
   - 儲存變更

4. **啟動並測試**
   - 啟動工作流程（Active 開關）
   - 複製 Webhook URL
   - 使用 Postman 或 curl 發送測試請求

## 截圖說明

### 完整工作流程
![Workflow Overview](WorkFlow.png)

展示整個 n8n 工作流程的節點配置與連接關係。

### 步驟一：資料接收
![Step 1](Step1.png)

詳細說明 Webhook 觸發器的配置與資料接收流程。

### 步驟二：資料處理
![Step 2](Step2.png)

展示資料轉換與 API 呼叫準備的詳細步驟。

### AI 聊天整合
![AI Chat Integration](AIChat.png)

AI 聊天服務的整合方式與回應處理機制。

## 學習重點

1. **n8n 基礎操作**
   - 節點的新增與配置
   - 節點之間的連接
   - 工作流程的啟動與停止

2. **Webhook 使用**
   - 設定觸發路徑
   - 處理 HTTP 請求
   - 回傳回應資料

3. **API 整合**
   - HTTP Request 節點配置
   - 認證與授權處理
   - 錯誤處理機制

4. **資料處理**
   - JSON 資料的解析與轉換
   - 變數的使用與傳遞
   - 條件判斷與分支處理

## 常見問題

### Q1: 如何取得 Webhook URL？
A: 啟動工作流程後，點擊 Webhook 節點，URL 會顯示在節點設定中。

### Q2: AI API 回應錯誤怎麼辦？
A: 檢查 API Key 是否正確，確認 API 配額是否足夠，查看錯誤訊息進行除錯。

### Q3: 如何查看執行日誌？
A: 在 n8n 介面中點擊 "Executions" 標籤，可以查看所有執行記錄與詳細日誌。

## 參考資源

- [n8n 官方文件](https://docs.n8n.io/)
- [n8n 社群論壇](https://community.n8n.io/)
- [CRISP-DM 方法論](https://en.wikipedia.org/wiki/Cross-industry_standard_process_for_data_mining)

## 授權

本專案為教育學習用途。

## 作者

AIoT 課程作業 - Hw0503

---

**最後更新**: 2025-12-23
