<div align="center">

<img src="docs/readme/abi-logo.svg" alt="ABI Logo" title="ABI - Enterprise UBA & BI Platform" width="84" height="84" />

# ABI — Kurumsal Kullanıcı Davranış Analizi (UBA) ve İş Zekası (BI) Platformu

**Ürün büyümesi, operasyonlar, oyun yayıncılığı ve veri ekipleri için hepsi bir arada, kendi sunucunuzda barındırılabilen analitik platformu**

**Çoklu Platform Olay İzleme · Gerçek Zamanlı Akış ETL · Yüksek Hızlı OLAP · 13 Davranışsal Analiz Modeli · Self-Servis SQL · Etkileşimli BI Panoları · Akıllı Uyarılar ve Abonelikler · Kurumsal RBAC** tek platformda

<p>
  <strong>🌐 Language / 语言 / 言語:</strong>
    <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.zh-TW.md">繁體中文</a> ·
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
  <a href="README.tr.md"><b>Türkçe</b></a> ·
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
  <a href="https://www.letjs.com/en/"><img src="https://img.shields.io/badge/Website-www.letjs.com-0EA5E9?style=flat-square&logo=googlechrome&logoColor=white" alt="ABI Official Website https://www.letjs.com" /></a>
  <a href="https://www.letjs.com/en/trial/"><img src="https://img.shields.io/badge/Live_Demo-abi.letjs.com-8B5CF6?style=flat-square&logo=rocket&logoColor=white" alt="ABI Live Demo https://abi.letjs.com" /></a>
  <a href="mailto:baidushanxivip@gmail.com"><img src="https://img.shields.io/badge/Commercial_Inquiry-baidushanxivip%40gmail.com-F59E0B?style=flat-square&logo=gmail&logoColor=white" alt="Contact baidushanxivip@gmail.com" /></a>
</p>

<p>
  <a href="#features">Temel Özellikler</a> •
  <a href="#models">13 Analiz Modeli</a> •
  <a href="#scenarios">Kullanım Alanları</a> •
  <a href="#screenshots">Ekran Görüntüleri</a> •
  <a href="#architecture">Mimari</a> •
  <a href="#sdks">SDK'lar</a> •
  <a href="#contact">İletişim</a>
</p>

<br />

<img src="docs/readme/signin-portal.png" alt="ABI Enterprise UBA & BI Platform Portal" title="ABI Analytics Platform" width="100%" />

</div>

---

<a id="features"></a>

## ✨ Temel Özellikler

**ABI (AnyLink Behavioral Intelligence)** kurumsal düzeyde **Kullanıcı Davranış Analizi (UBA)** ve **İş Zekası (BI)** platformudur. Olay toplamadan gerçek zamanlı akış işlemeye, self-servis keşfe, SQL sorgulamaya, segmentasyona ve işbirlikçi BI panolarına kadar tüm veri döngüsünü özel bulut ve şirket içi kurulum desteğiyle sunar.

| Modül | Temel Yetenekler |
| :--- | :--- |
| **📊 13 Self-Servis Analiz Modeli** | **Olay Analizi** (çoklu metrik formülleri, YoY/MoM, anomali tespiti), **Huni (Funnel)**, **Tutma (Retention)**, **Kullanıcı Yolu**, **Dağılım**, **Aralık**, **Kullanıcı Özellikleri** ve **Çoklu Temas Atıf (Attribution)**, **LTV & ROI**, **Yaşam Döngüsü**, **PCU/ACU Eşzamanlılık**, **TopN Sıralama** ve **Self-Servis SQL**. |
| **🎯 Müşteri 360° & Segmentasyon** | Anonim cihaz kimliklerini ve kayıtlı kullanıcı hesaplarını birleştirir; **360° profiller ve zaman çizelgesi**, **dinamik kurallı segmentler**, **toplu içe aktarma** ve **zamanlanmış etiketler** sunar. |
| **🧩 Tüm Modellere Uygun BI Panoları** | Çoklu çalışma alanı, **13 analiz modelinin tümünü** destekleyen sürükle-bırak ızgara düzeni ve pano geneli zaman/filtre senkronizasyonu. |
| **🔌 Meta Veri & İzleme Yönetişimi** | Merkezi olay sözlükleri, özellik şemaları; **salt okunur SQL Sandbox**, **Canlı SDK Test Aracı** ve veri alım hata günlükleri. |
| **🔔 Akıllı Uyarılar & Zamanlanmış Abonelikler** | Metrik eşik/anomali uyarı kuralları ve Feishu, E-posta veya Webhook üzerinden **zamanlanmış rapor/pano gönderimi** (Özet + CSV). |
| **🔐 Kurumsal RBAC & Küresel Deneyim** | **Menü / Sayfa / Buton** düzeyinde ayrıntılı RBAC yetkileri, proje izolasyonu, denetim günlükleri, Açık/Koyu tema ve ekran filigranı. |

---

<a id="models"></a>

## 🧠 13 Davranış ve Veri Bilimi Analiz Modeli

| Category | Models | Capabilities |
| :--- | :--- | :--- |
| **Temel Davranış** | **Olay / Kullanıcı Özellik Analizi** | Çoklu metrik formülleri, dönem karşılaştırmaları, çok boyutlu kırılım ve anomali tespiti |
| **Dönüşüm & Tutma** | **Huni / Tutma / Aralık Analizi** | Adım adım dönüşüm ve kayıp analizi, kohort ısı haritaları, dönüşüm süresi dağılımı |
| **Akış & Dağılım** | **Kullanıcı Yolu / Dağılım Analizi** | İleri/geri Sankey akış diyagramları, uyarlanabilir kuantil dilimleme |
| **Büyüme & Atıf** | **Atıf (Attribution) / TopN Sıralama** | İlk temas, son temas, doğrusal, U-tipi atıf modelleri; gerçek zamanlı TopN liderlik tabloları |
| **Gelir & Yaşam Döngüsü** | **LTV & ROI / Yaşam Döngüsü** | Kümülatif kohort LTV eğrileri, CAC geri ödeme çizgisi; Yeni/Aktif/Geri Dönen/Kayıp analizi |
| **Gerçek Zamanlı & SQL** | **Eşzamanlılık (PCU/ACU) / SQL** | Anlık en yüksek (PCU) ve ortalama eşzamanlı kullanıcı (ACU); kiracı izoleli SQL sandbox |

---

<a id="scenarios"></a>

## 🌍 Tipik Kullanım Senaryoları

- **Web, Mobil ve Mini Uygulama Büyümesi**: Yeni özellik benimsenmesini ölçün, kayıt hunilerini iyileştirin ve tutma oranlarını artırın.
- **E-Ticaret ve Dijital Perakende**: Reklam kanallarının dönüşüm katkısını ölçün, CAC geri ödeme süresini takip edin ve VIP segmentler oluşturun.
- **Oyun Geliştirme ve Küresel Yayıncılık**: Oyun motorları ve sunucu SDK'ları üzerinden canlı PCU/ACU, büyük harcayan sıralamaları ve LTV takibi yapın.
- **Kurumsal Özel Veri Platformu**: Veri egemenliği ve çoklu proje izolasyonu gerektiren ortamlar için konteyner tabanlı hızlı kurulum.

---

<a id="screenshots"></a>

## 📸 Modül Ekran Görüntüleri

<img src="docs/readme/event-analysis.png" alt="ABI Event Analysis Workbench" title="Event Analysis Workbench" width="100%" />

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/dashboard-workspace.png" alt="ABI BI Dashboard Workspace" title="BI Dashboard Workspace" width="100%" />
      <p align="center"><b>BI Dashboard</b></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/funnel-analysis.png" alt="ABI Funnel Analysis" title="Funnel Analysis" width="100%" />
      <p align="center"><b>Funnel Analysis</b></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/retention-analysis.png" alt="ABI Cohort Retention Analysis" title="Retention Analysis" width="100%" />
      <p align="center"><b>Retention Analysis</b></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/path-analysis.png" alt="ABI User Path Analysis" title="User Path Analysis" width="100%" />
      <p align="center"><b>User Path Analysis</b></p>
    </td>
  </tr>
</table>

<img src="docs/readme/distribution-analysis.png" alt="ABI Distribution Analysis" title="Distribution Analysis" width="100%" />

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/attribution-analysis.png" alt="ABI Multi-Touch Attribution Analysis" title="Attribution Analysis" width="100%" />
      <p align="center"><b>Attribution</b></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/ltv-analysis.png" alt="ABI LTV & ROI Cohort Analysis" title="LTV & ROI Analysis" width="100%" />
      <p align="center"><b>LTV & ROI</b></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/lifecycle-analysis.png" alt="ABI User Lifecycle Analysis" title="Lifecycle Analysis" width="100%" />
      <p align="center"><b>Lifecycle</b></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/ranklist-analysis.png" alt="ABI TopN Ranklist Analysis" title="Ranklist Analysis" width="100%" />
      <p align="center"><b>TopN Ranklist</b></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/concurrency-analysis.png" alt="ABI PCU/ACU Concurrency Analysis" title="Concurrency Analysis" width="100%" />
      <p align="center"><b>Concurrency (PCU/ACU)</b></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/sql-analysis.png" alt="ABI Self-Service SQL Sandbox" title="Self-Service SQL" width="100%" />
      <p align="center"><b>Self-Service SQL</b></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/user-profile-timeline.png" alt="ABI Customer 360 Profile" title="Customer 360" width="100%" />
      <p align="center"><b>Customer 360° & Timeline</b></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/audience-segments.png" alt="ABI Audience Segmentation" title="Audience Segments" width="100%" />
      <p align="center"><b>Audience Segments</b></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/report-subscriptions.png" alt="ABI Scheduled Report Subscriptions" title="Scheduled Subscriptions" width="100%" />
      <p align="center"><b>Scheduled Subscriptions</b></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/alert-rules.png" alt="ABI Smart Alert Rules" title="Smart Alert Rules" width="100%" />
      <p align="center"><b>Smart Alert Rules</b></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/meta-events-governance.png" alt="ABI Metadata Governance" title="Metadata Governance" width="100%" />
      <p align="center"><b>Metadata Governance</b></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/sdk-live-playground.png" alt="ABI Live SDK Playground" title="Live SDK Playground" width="100%" />
      <p align="center"><b>Live SDK Playground</b></p>
    </td>
  </tr>
</table>

<details>
<summary><b>🔍 RBAC Role & Permission Tree</b></summary>
<br />
<img src="docs/readme/rbac-permission-tree.png" alt="ABI Enterprise RBAC Permission Tree" title="RBAC Permission Management" width="100%" />
</details>

---

<a id="architecture"></a>

## 🏗️ Teknik Mimari

**Yüksek Eşzamanlı Veri Alım Ağ Geçidi + Gerçek Zamanlı Akış İşleme + Vektörel Sütunlu OLAP + Modern Web Çalışma Alanı** olmak üzere 4 katmanlı mimari.

```mermaid
flowchart TB
    subgraph Collect["1. Multi-Platform Data Collection"]
        Client["Client SDKs
Web / iOS / Android / Flutter / Mini-Programs / Game Engines"]
        Server["Server SDKs
Go / Java / Python / Node.js / C# / PHP / Ruby / C++ / Lua"]
        Import["Log Collectors & Batch Importers"]
    end

    subgraph Pipeline["2. Real-Time Ingest & Stream Processing"]
        Gateway["High-Concurrency Ingest Gateway (Go)"]
        MQ[("Apache Kafka
Streaming Message Buffer")]
        Stream["Apache Flink Streaming Engine
Cleansing · Schema Validation · Cross-Device ID Merge"]
    end

    subgraph DataStore["3. Storage & OLAP Engine"]
        OLAP[("StarRocks
Columnar OLAP for Events & User Profiles")]
        RDBMS[("MySQL
Metadata · Dashboards · RBAC & System Config")]
        Cache[("Redis
Session Store · Distributed Cache & Rate Limiting")]
    end

    subgraph Application["4. Analytics Service & Visual Workbench"]
        API["Admin & Analytics API (Go)
Query Compiler · Segment Scheduler · Project Isolation"]
        Web["ABI Web Workbench (React + TypeScript)
13 Analytics Models · BI Dashboards · Governance"]
    end

    Client & Server & Import -->|"Compressed Batch Ingest"| Gateway
    Gateway --> MQ
    MQ --> Stream
    Stream -->|"Real-Time Sink"| OLAP
    Stream <-->|"Metadata & Identity Sync"| RDBMS

    Web <-->|"RESTful API"| API
    API -->|"Sub-Second Vectorized Queries"| OLAP
    API <--> RDBMS
    API <--> Cache
```

---

<a id="sdks"></a>

## 📦 Çoklu Platform SDK Ekosistemi

14+ platform için kapsamlı SDK'lar — bkz. **[SDK Dokümantasyonu ve Kaynak Kodları](abi.sdk/README.en.md)**: Web/H5/React Native, iOS/Android/Flutter, Unity/Unreal/Cocos ve Go/Java/Python/Node.js/C#/PHP/Ruby/Lua.

---

<a id="resources"></a>

## 📚 Resources & Comparisons

- **13 Analytics Models & RBAC Governance**: [Platform Capabilities](https://www.letjs.com/en/features/)
- **Pricing & 100% Source Buyout**: [Self-Hosted vs. Managed Cloud Pricing](https://www.letjs.com/en/pricing/)
- **14-Day Free Sandbox**: [E-Commerce, Gaming & B2B SaaS Live Demos](https://www.letjs.com/en/trial/)
- **Industry Solutions**: [Mobile Gaming (PCU/ACU & LTV)](https://www.letjs.com/en/solutions/gaming/) · [E-Commerce Attribution](https://www.letjs.com/en/solutions/ecommerce/) · [B2B SaaS & PLG](https://www.letjs.com/en/solutions/saas/)
- **Alternatives**: [ABI vs Mixpanel](https://www.letjs.com/en/alternatives/mixpanel/) · [ABI vs Amplitude](https://www.letjs.com/en/alternatives/amplitude/) · [ABI vs Sensors Data & ThinkingData](https://www.letjs.com/en/alternatives/sensors-data/)
- **Engineering & TCO Guides**: [StarRocks + Flink UBA Architecture](https://www.letjs.com/en/guides/starrocks-flink-uba-architecture/) · [3-Year Self-Hosted TCO Breakdown](https://www.letjs.com/en/guides/self-hosted-analytics-tco/)

---

<a id="contact"></a>

## 📬 Ticari Lisans ve İletişim

ABI; **kurumsal ticari lisans, tam kaynak kod teslimi, özel kurulum ve özel geliştirme** seçenekleriyle sunulmaktadır. Demo veya fiyatlandırma için:

- **Official Website**: **[https://www.letjs.com](https://www.letjs.com)**
- **Live Demo / Free Trial**: **[https://www.letjs.com/en/trial/](https://www.letjs.com/en/trial/)**
- **Sales & Licensing Email**: **[baidushanxivip@gmail.com](mailto:baidushanxivip@gmail.com)** / **[sales@letjs.com](mailto:sales@letjs.com)**
- **Phone**: `13190020304`
- **QQ**: `547634231`

---

<div align="center">

**[English](README.md)** · **[简体中文](README.zh-CN.md)** · **[繁體中文](README.zh-TW.md)** · **[日本語](README.ja.md)** · **[한국어](README.ko.md)** · **[Español](README.es.md)** · **[Português](README.pt.md)** · **[Deutsch](README.de.md)** · **[Français](README.fr.md)** · **[Italiano](README.it.md)** · **[Nederlands](README.nl.md)** · **[Polski](README.pl.md)** · **[Русский](README.ru.md)** · **[Türkçe](README.tr.md)** · **[العربية](README.ar.md)** · **[हिन्दी](README.hi.md)** · **[Tiếng Việt](README.vi.md)** · **[ไทย](README.th.md)** · **[Bahasa Indonesia](README.id.md)** · **[Bahasa Melayu](README.ms.md)**

<sub>Keywords: User Behavior Analytics (UBA), Product Analytics, Business Intelligence (BI), Event Tracking, Funnel Analysis, Cohort Retention, Multi-Touch Attribution, LTV & ROI, Lifecycle Analysis, PCU/ACU Concurrency, Self-Service SQL, User Path Sankey, Customer 360, Audience Segmentation, StarRocks OLAP, Apache Flink, Self-Hosted Analytics Platform</sub>

</div>
