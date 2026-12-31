<div align="center">

<img src="docs/readme/abi-logo.svg" alt="ABI 企業級用戶行為分析與商業智慧平台 Logo" title="ABI - 企業級用戶行為分析與 BI 平台" width="84" height="84" />

# ABI — 企業級用戶行為分析（UBA）與商業智慧（BI）平台

**面向產品增長、精細化營運與數據團隊打造的一站式私有化數據分析系統**

集 **全端埋點採集 · 即時串流處理 · 海量 OLAP 分析 · 十三大行為與增長分析模型 · 自助 SQL · 互動式 BI 儀表板 · 企業級權限治理** 於一體

<p>
  <strong>🌐 語言 / Language：</strong>
      <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.zh-TW.md"><b>繁體中文</b></a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt.md">Português</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.it.md">Italiano</a> ·
  <a href="README.nl.md">Nederlands</a> ·
  <a href="README.pl.md">Polski</a> ·
  <a href="README.ru.md">Русский</a> ·
  <a href="README.tr.md">Türkçe</a> ·
  <a href="README.ar.md">العربية</a> ·
  <a href="README.hi.md">हिन्दी</a> ·
  <a href="README.vi.md">Tiếng Việt</a> ·
  <a href="README.th.md">ไทย</a> ·
  <a href="README.id.md">Bahasa Indonesia</a> ·
  <a href="README.ms.md">Bahasa Melayu</a>
</p>

<p>
  <img src="https://img.shields.io/badge/Frontend-React_%7C_TypeScript_%7C_Tailwind_CSS-006BE6?style=flat-square&logo=react&logoColor=white" alt="React TypeScript Frontend" />
  <img src="https://img.shields.io/badge/Backend-Go_%7C_Gin_%7C_GORM-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go Backend" />
  <img src="https://img.shields.io/badge/Streaming-Apache_Flink_%7C_Kafka-E6526F?style=flat-square&logo=apacheflink&logoColor=white" alt="Flink Kafka Streaming" />
  <img src="https://img.shields.io/badge/OLAP-StarRocks-3B82F6?style=flat-square" alt="StarRocks OLAP" />
  <img src="https://img.shields.io/badge/Models-13_Analytics_Engines-6366F1?style=flat-square" alt="13 Behavioral Analytics Models" />
  <img src="https://img.shields.io/badge/SDKs-14%2B_Platforms-10B981?style=flat-square" alt="14+ Multi-Platform SDKs" />
  <a href="https://www.letjs.com/"><img src="https://img.shields.io/badge/官方網站-www.letjs.com-0EA5E9?style=flat-square&logo=googlechrome&logoColor=white" alt="ABI 官方網站 https://www.letjs.com" /></a>
  <a href="https://www.letjs.com/trial/"><img src="https://img.shields.io/badge/線上試用-abi.letjs.com-8B5CF6?style=flat-square&logo=rocket&logoColor=white" alt="ABI 線上試用 https://abi.letjs.com" /></a>
  <a href="mailto:baidushanxivip@gmail.com"><img src="https://img.shields.io/badge/商業購買諮詢-baidushanxivip%40gmail.com-F59E0B?style=flat-square&logo=gmail&logoColor=white" alt="聯絡購買 baidushanxivip@gmail.com" /></a>
</p>

<p>
  <a href="#features">核心功能</a> •
  <a href="#scenarios">應用場景</a> •
  <a href="#screenshots">模組截圖</a> •
  <a href="#architecture">技術架構</a> •
  <a href="#sdks">多端採集</a> •
  <a href="#contact">購買與諮詢</a>
</p>

<br />

<img src="docs/readme/signin-portal.png" alt="ABI 用戶行為分析與商業智慧數據工作台登入入口" title="ABI 數據分析平台" width="100%" />

</div>

---

<a id="features"></a>

## ✨ 核心功能介紹

**ABI（AnyLink Behavioral Intelligence）** 是一套開箱即用的企業級 **用戶行為分析（User Behavior Analytics, UBA）與商業智慧（Business Intelligence, BI）** 一體化數據分析平台。系統打通從「全端埋點數據採集 → 即時串流清洗入庫 → 多模型自助探索分析 → 用戶畫像分群與數據儀表板決策」的完整業務閉環，支援私有化部署，助力企業實現數據自主可控與業務持續增長。

| 功能模組 | 核心能力說明 |
| :--- | :--- |
| **📊 十三大自助分析模型** | 涵蓋 **事件分析**（多指標公式、同環比、異常偵測與四象限視圖）、**漏斗分析**、**留存分析**、**路徑分析**、**分佈分析**、**間隔分析**、**用戶屬性分析**，以及全新升級的 **歸因分析**、**LTV 與 ROI 分析**、**生命週期分析**、**同時在線並發分析（PCU/ACU）**、**TopN 排行榜分析** 與 **自助 SQL 沙盒查詢**。
| **🎯 用戶 360° 畫像與人群營運** | 自動打通匿名訪客設備與實名登入帳號的跨端身分，提供 **單用戶 360° 檔案與行為時間線回溯**；支援 **條件規則圈選分群**、**離線名單匯入分群**、**分析結果一鍵存為分群** 以及 **動態用戶標籤管理**（支援定時自動更新）。 |
| **🧩 互動式 BI 儀表板工作台** | 支援多業務空間與資料夾分級管理，提供自由拖曳格線佈局、多類型分析圖表同屏混排、儀表板級全域時間與篩選聯動，以及團隊成員共享協作。 |
| **🔌 數據資產與埋點治理** | 集中管理多專案、多時區、事件定義、屬性字典與業務指標；內建 **線上接入聯調工具**（支援模擬回報與即時校驗），並提供入庫數據日誌與異常數據排查視圖。 |
| **🔐 企業級權限與國際化體驗** | 提供用戶、角色及「選單 / 頁面 / 按鈕」細粒度 RBAC 權限管控，支援多專案數據隔離與操作稽核日誌；原生支援 **13 種語言切換（简体中文 / 繁體中文 / English / 日本語 / 한국어 / Español / Português / Deutsch / Français / Русский / Tiếng Việt / ไทย / Bahasa Indonesia）**、亮暗雙主題及防洩密介面浮水印。 |

---

<a id="scenarios"></a>

## 🌍 典型應用場景

- **網路產品與行動應用增長（Web / App / 小程式）**：評估新功能上線成效、診斷註冊與啟用轉化漏斗、追蹤新舊用戶留存曲線與造訪路徑。
- **電商與數位零售精細化營運**：貫通「曝光瀏覽 → 搜尋 → 加入購物車 → 結帳 → 支付」全鏈路歸因，精準圈選高價值 VIP 與潛在流失客群。
- **遊戲研發與全球發行分析**：涵蓋主流遊戲客戶端引擎與伺服端埋點回報，即時監控新手教學流失、關卡轉化耗時、活躍留存及付費分層。
- **企業私有化數據中台建設**：全套系統支援容器化快速交付與私有雲部署，滿足數據隱私合規、多業務線權限隔離與全球跨時區團隊協作需求。

---

<a id="screenshots"></a>

## 📸 主要功能模組截圖

### 1. 事件分析工作台與 BI 決策儀表板

面向產品、營運與數據分析人員的零程式碼探索工作台：左側點選指標、過濾條件與拆解維度，右側即時呈現視覺化趨勢圖與可下鑽的數據報表，並支援一鍵掛載至業務監控儀表板。

<img src="docs/readme/event-analysis.png" alt="ABI 事件分析工作台 - 多維指標趨勢與分組對比報表" title="事件分析工作台" width="100%" />

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/dashboard-workspace.png" alt="ABI 商業智慧 BI 儀表板工作台 - 多圖表混排與全域時間過濾" title="BI 儀表板工作台" width="100%" />
      <p align="center"><b>BI 儀表板工作台</b>：多圖表自由拖曳編排、空間目錄管理與全域時間聯動</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/funnel-analysis.png" alt="ABI 漏斗轉化分析 - 多步驟轉化率與流失分析" title="漏斗轉化分析" width="100%" />
      <p align="center"><b>漏斗轉化分析</b>：靈活設定轉化視窗期，直觀洞察各關鍵步驟的轉化與流失</p>
    </td>
  </tr>
</table>

### 2. 留存表現追蹤與用戶路徑探索

針對用戶活躍留存與頁面流轉提供專項視覺化模型，快速識別高留存管道特徵與高頻轉化路徑。

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/retention-analysis.png" alt="ABI 隊列留存分析 - 留存衰減曲線與熱力矩陣表" title="留存分析" width="100%" />
      <p align="center"><b>留存分析</b>：多期留存衰減趨勢曲線與每日隊列熱力矩陣</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/path-analysis.png" alt="ABI 用戶行為路徑分析 - 多步桑基流向圖與高頻路徑排行" title="用戶路徑分析" width="100%" />
      <p align="center"><b>路徑分析</b>：正向/逆向多步行為桑基流向圖與高頻路徑統計</p>
    </td>
  </tr>
</table>


<img src="docs/readme/distribution-analysis.png" alt="ABI Distribution Analysis - Adaptive Quantile Bucketing" title="Distribution Analysis" width="100%" />
<p align="center"><b>Distribution Analysis</b>: Adaptive quantile bucketing & full-period interval trends</p>

### 3. 增長歸因、LTV 變現與用戶生命週期分析

深入衡量渠道投放貢獻、隊列累計商業價值（LTV / CAC / ROI 回本線）及用戶活躍生命週期階段遷移。

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/attribution-analysis.png" alt="ABI 多觸點歸因分析 - 渠道轉化貢獻佔比與明細" title="歸因分析" width="100%" />
      <p align="center"><b>歸因分析</b>：支援首次、末次、線性、U型與衰減模型，量化各觸點轉化貢獻</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/ltv-analysis.png" alt="ABI LTV 與 ROI 分析 - 隊列生命週期價值曲線與 CAC 回本線" title="LTV 與 ROI 分析" width="100%" />
      <p align="center"><b>LTV 與 ROI 分析</b>：累計生命週期價值曲線、CAC 回本線與階段明細矩陣</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/lifecycle-analysis.png" alt="ABI 用戶生命週期分析 - 新增留存回流流失分佈" title="生命週期分析" width="100%" />
      <p align="center"><b>生命週期分析</b>：直觀呈現新增、留存、回流與流失用戶的階段趨勢與結構</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/ranklist-analysis.png" alt="ABI TopN 排行榜分析 - 高價值核心用戶多指標即時榜單" title="排行榜分析" width="100%" />
      <p align="center"><b>排行榜分析</b>：多指標即時 TopN 排名，快速定位核心用戶並支援檔案下鑽</p>
    </td>
  </tr>
</table>

### 4. 同時在線並發監控（PCU/ACU）與自助 SQL 沙盒

兼顧遊戲/即時互動業務並發監控與高階分析師的自由探索需求，安全隔離且回應迅捷。

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/concurrency-analysis.png" alt="ABI 同時在線分析 - PCU 峰值在線與 ACU 平均同時在線趨勢" title="同時在線分析" width="100%" />
      <p align="center"><b>同時在線分析（PCU/ACU）</b>：毫秒級重疊計算瞬時峰值與週期平均在線人數</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/sql-analysis.png" alt="ABI 自助 SQL 查詢工作台 - 租戶唯讀沙盒與一鍵視覺化圖表" title="自助 SQL 分析" width="100%" />
      <p align="center"><b>自助 SQL 查詢</b>：內建多租戶唯讀沙盒、預設範本庫與結果一鍵圖表視覺化</p>
    </td>
  </tr>
</table>

### 5. 用戶 360° 檔案與人群分群圈選

支援從宏觀匯總報表無縫下鑽至微觀個體軌跡，並透過視覺化規則圈選目標人群，複用於任意分析模型做交叉對比。

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/user-profile-timeline.png" alt="ABI 單用戶 360 度畫像與行為序列時間線" title="用戶 360° 檔案與行為序列" width="100%" />
      <p align="center"><b>用戶細查與行為序列</b>：統一身分綁定、用戶畫像屬性與按時間展開的行為軌跡</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/audience-segments.png" alt="ABI 用戶分群圈選器 - 條件規則構建與即時人數預估" title="用戶分群管理" width="100%" />
      <p align="center"><b>用戶分群管理</b>：基於屬性與行為組合圈選人群，支援人數即時預覽與定時更新</p>
    </td>
  </tr>
</table>

### 6. 元數據治理、線上接入聯調與權限管理

提供規範化的數據資產目錄、低門檻的線上模擬回報校驗工具，以及清晰完善的企業後台權限體系。

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/report-subscriptions.png" alt="ABI Scheduled Report Subscriptions" title="Scheduled Subscriptions" width="100%" />
      <p align="center"><b>Scheduled Subscriptions</b>: Automated daily/weekly/monthly report & dashboard delivery (Summary + CSV)</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/alert-rules.png" alt="ABI Smart Alert Rules" title="Smart Alert Rules" width="100%" />
      <p align="center"><b>Smart Alert Rules</b>: Real-time metric threshold monitoring via Feishu, Email & Webhooks</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/meta-events-governance.png" alt="ABI 元數據事件字典與埋點資產治理" title="元數據事件管理" width="100%" />
      <p align="center"><b>元數據事件管理</b>：統一維護事件顯示名稱、啟停狀態與關聯屬性字典</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/sdk-live-playground.png" alt="ABI 線上數據採集接入指南與模擬聯調測試" title="線上接入演練" width="100%" />
      <p align="center"><b>線上接入演練</b>：內建封包預覽與模擬回報校驗，快速驗證埋點接入正確性</p>
    </td>
  </tr>
</table>

<details>
<summary><b>🔍 點擊展開查看：企業級角色與細粒度選單/按鈕權限配置截圖</b></summary>
<br />
<img src="docs/readme/rbac-permission-tree.png" alt="ABI 企業級 RBAC 角色與選單按鈕權限樹管理" title="角色與權限樹管理" width="100%" />
<p align="center"><b>角色權限管理</b>：支援按模組、頁面及操作按鈕進行視覺化的樹狀勾選授權</p>
</details>

---

<a id="architecture"></a>

## 🏗️ 專案技術架構

平台採用 **「高並發接入閘道 + 即時串流計算 + 向量化列式分析引擎 + 現代化前後端分離工作台」** 的分層架構，兼顧大規模事件即時入庫吞吐量與秒級互動式多維查詢體驗。

### 1. 整體架構概覽圖

```mermaid
flowchart TB
    subgraph Collect["1. 多端數據採集層"]
        Client["客戶端 SDK
Web / iOS / Android / Flutter / 小程式 / 遊戲引擎"]
        Server["伺服端 SDK
Go / Java / Python / Node.js / C# / PHP / Ruby / C++ / Lua"]
        Import["日誌採集與離線匯入工具"]
    end

    subgraph Pipeline["2. 即時接入與串流處理層"]
        Gateway["高並發數據採集閘道 (Go)"]
        MQ[("Apache Kafka
即時訊息緩衝佇列")]
        Stream["Apache Flink 串流處理引擎
即時清洗 · 動態校驗 · 跨端身分合併"]
    end

    subgraph DataStore["3. 數據儲存與 OLAP 引擎層"]
        OLAP[("StarRocks
海量行為明細與用戶畫像即時 OLAP 分析庫")]
        RDBMS[("MySQL
業務元數據 · 儀表板配置 · 權限與系統儲存")]
        Cache[("Redis
Session 管理 · 分散式快取與存取限流")]
    end

    subgraph Application["4. 分析服務與視覺化互動層"]
        API["管理與分析後端服務 (Go)
查詢引擎 · 人群排程 · 多專案權限管控"]
        Web["ABI 前端工作台 (React + TypeScript)
自助分析模型 · 互動式儀表板 · 數據治理後台"]
    end

    Client & Server & Import -->|"批次壓縮回報"| Gateway
    Gateway --> MQ
    MQ --> Stream
    Stream -->|"即時入庫"| OLAP
    Stream <-->|"元數據與身分映射同步"| RDBMS

    Web <-->|"RESTful API"| API
    API -->|"毫秒級向量化查詢"| OLAP
    API <--> RDBMS
    API <--> Cache
```

### 2. 核心分層說明

- **多端數據採集層**：提供涵蓋主流客戶端、伺服端與遊戲引擎的採集 SDK 及日誌匯入工具，支援本地快取、批次壓縮傳輸與線上校驗。
- **即時接入與串流處理層**：獨立的高並發採集閘道負責接入鑑權與流量削峰，透過 Kafka 解耦上下游；Flink 串流處理引擎即時完成數據清洗、元數據動態校驗、IP 地域解析及跨端用戶身分合併。
- **儲存與分析引擎層**：依託 StarRocks 列式儲存與向量化引擎支撐海量事件分析、留存計算與大規模人群圈選；MySQL 承載業務元數據、報表配置與權限體系；Redis 負責 Session 與高頻快取。
- **分析服務與前端互動層**：Go 後端將前端視覺化查詢條件動態轉化為高效安全的分析查詢，並實現專案級數據隔離；React + TypeScript + ECharts 前端提供流暢的自助分析工作台與拖曳式 BI 儀表板。

### 3. 技術棧速覽

| 領域 | 核心技術選型 | 職責概述 |
| :--- | :--- | :--- |
| **前端工作台** | React · TypeScript · Vite · Tailwind CSS · ECharts | 自助行為分析介面、圖表視覺化、拖曳格線儀表板與多語言管理端 |
| **後端服務** | Go · Gin · GORM | 後台管理服務、多模型分析查詢編譯、人群任務排程與高並發採集閘道 |
| **串流計算** | Java · Apache Flink · Apache Kafka | 即時埋點串流清洗、動態元數據同步、跨端身分歸一與原始數據歸檔 |
| **儲存與 OLAP** | StarRocks · MySQL · Redis | 即時列式 OLAP 分析庫、關聯式配置儲存與高效能快取 |
| **部署交付** | Docker · Docker Compose · Nginx | 支援單機容器化快速部署與企業私有雲叢集化橫向擴充 |

---

<a id="sdks"></a>

## 📦 多端數據採集生態

內建完整的跨平台數據採集 SDK 體系（配套多語言接入文件與互動式範例，詳見 **[SDK 接入文件與原始碼目錄](abi.sdk/README.zh-TW.md)**）：

- **Web 與跨端框架**：JavaScript / TypeScript Web SDK、App 內嵌 H5 WebView 橋接、微信小程式、React Native
- **原生行動客戶端**：iOS（Swift）、Android（Kotlin）、Flutter（Dart）
- **遊戲客戶端引擎**：Unity（C#）、Unreal Engine / Cocos2d-x（C/C++）、Cocos Creator / Egret / LayaAir、Cocos2d-Lua
- **後端伺服器語言**：Go、Java、Python、Node.js、C#（.NET）、PHP、Ruby、Lua
- **通用介面與匯入**：標準 HTTP RESTful 批次回報介面、即時日誌檔案監聽匯入工具及主流日誌採集範本

---

<a id="resources"></a>

## 📚 更多資源與方案對比

- **十三大分析模型與 RBAC 治理**：[平台核心功能全景](https://www.letjs.com/features/)
- **商業授權與源碼買斷報價**：[私有化部署與雲端託管方案對比](https://www.letjs.com/pricing/)
- **14 天線上自助試用沙盒**：[電商 / 遊戲 / B2B SaaS 場景即時演示](https://www.letjs.com/trial/)
- **行業解決方案**：[移動遊戲（PCU/ACU 與 LTV）](https://www.letjs.com/solutions/gaming/) · [電商全鏈路歸因](https://www.letjs.com/solutions/ecommerce/) · [B2B SaaS 與 PLG 增長](https://www.letjs.com/solutions/saas/)
- **產品選型對比**：[ABI vs Mixpanel](https://www.letjs.com/alternatives/mixpanel/) · [ABI vs Amplitude](https://www.letjs.com/alternatives/amplitude/) · [ABI vs 神策與數數](https://www.letjs.com/alternatives/sensors-data/)
- **架構與 TCO 指南**：[StarRocks + Flink 即時行為分析架構](https://www.letjs.com/guides/starrocks-flink-uba-architecture/) · [三年私有化部署 TCO 成本拆解](https://www.letjs.com/guides/self-hosted-analytics-tco/)

---

<a id="contact"></a>

## 📬 商業授權與購買諮詢

本專案支援 **企業商業授權、完整原始碼交付、私有化部署實施及客製化二次開發**。  
如果您對該平台感興趣，希望預約展示、了解商業版本報價或購買系統，歡迎隨時透過電子郵件聯絡：

- **官方網站**：**[https://www.letjs.com](https://www.letjs.com)**
- **線上體驗 / 自助試用**：**[https://www.letjs.com/trial/](https://www.letjs.com/trial/)**
- **購買與商務聯絡信箱**：**[baidushanxivip@gmail.com](mailto:baidushanxivip@gmail.com)** / **[sales@letjs.com](mailto:sales@letjs.com)**
- **聯絡電話**：`13190020304`
- **線上 QQ**：`547634231`

---

<div align="center">

**[English](README.md)** · **[简体中文](README.zh-CN.md)** · **[繁體中文](README.zh-TW.md)** · **[日本語](README.ja.md)** · **[한국어](README.ko.md)** · **[Español](README.es.md)** · **[Português](README.pt.md)** · **[Deutsch](README.de.md)** · **[Français](README.fr.md)** · **[Italiano](README.it.md)** · **[Nederlands](README.nl.md)** · **[Polski](README.pl.md)** · **[Русский](README.ru.md)** · **[Türkçe](README.tr.md)** · **[العربية](README.ar.md)** · **[हिन्दी](README.hi.md)** · **[Tiếng Việt](README.vi.md)** · **[ไทย](README.th.md)** · **[Bahasa Indonesia](README.id.md)** · **[Bahasa Melayu](README.ms.md)**

<sub>Keywords: User Behavior Analytics (UBA), Product Analytics, Business Intelligence (BI), Event Tracking, Funnel Analysis, Cohort Retention, Multi-Touch Attribution, LTV & ROI, Lifecycle Analysis, PCU/ACU Concurrency, Self-Service SQL, User Path Sankey, Customer 360, Audience Segmentation, StarRocks OLAP, Apache Flink, Self-Hosted Analytics Platform, 用戶行為分析系統, 埋點分析平台, 商業智慧儀表板, 私有化數據分析</sub>

</div>
