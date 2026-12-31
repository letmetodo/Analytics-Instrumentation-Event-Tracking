<div align="center">

<img src="docs/readme/abi-logo.svg" alt="ABI Unternehmensplattform für Nutzerverhaltensanalyse und BI Logo" title="ABI - Enterprise-UBA- & BI-Plattform" width="84" height="84" />

# ABI — Unternehmensplattform für Nutzerverhaltensanalyse (UBA) & BI

**All-in-One Self-Hosted Plattform für Produktanalytik, Customer 360 & Business Intelligence**

Vereint **Multi-Plattform-Ereigniserfassung · Echtzeit-Stream-Processing · Vektorisierte Subsekunden-OLAP · 13 Analysemodelle · Self-Service SQL · Interaktive BI-Dashboards · Enterprise-RBAC**

<p>
  <strong>🌐 Sprache / Langue / Language:</strong>
      <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.zh-TW.md">繁體中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt.md">Português</a> ·
  <a href="README.de.md"><b>Deutsch</b></a> ·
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
  <img src="https://img.shields.io/badge/SDKs-14%2B_Plattformen-10B981?style=flat-square" alt="14+ Multi-Plattform SDKs" />
  <a href="https://www.letjs.com/en/"><img src="https://img.shields.io/badge/Website-www.letjs.com-0EA5E9?style=flat-square&logo=googlechrome&logoColor=white" alt="ABI Official Website https://www.letjs.com" /></a>
  <a href="https://www.letjs.com/en/trial/"><img src="https://img.shields.io/badge/Live_Demo-abi.letjs.com-8B5CF6?style=flat-square&logo=rocket&logoColor=white" alt="ABI Live Demo https://abi.letjs.com" /></a>
  <a href="mailto:baidushanxivip@gmail.com"><img src="https://img.shields.io/badge/Kauf_%26_Anfragen-baidushanxivip%40gmail.com-F59E0B?style=flat-square&logo=gmail&logoColor=white" alt="Kontaktieren Sie baidushanxivip@gmail.com für Kaufanfragen" /></a>
</p>

<p>
  <a href="#features">Kernfunktionen</a> •
  <a href="#scenarios">Anwendungsbereiche</a> •
  <a href="#screenshots">Screenshots</a> •
  <a href="#architecture">Architektur</a> •
  <a href="#sdks">SDK-Ökosystem</a> •
  <a href="#contact">Lizenzierung & Kontakt</a>
</p>

<br />

<img src="docs/readme/signin-portal.png" alt="ABI Portal für Behavioral Intelligence und BI-Analytik" title="ABI Analytik-Plattform" width="100%" />

</div>

---

<a id="features"></a>

## ✨ Kernfunktionen

**ABI (AnyLink Behavioral Intelligence)** ist eine unternehmensgerechte Plattform für **Nutzerverhaltensanalyse (User Behavior Analytics, UBA) und Business Intelligence (BI)**, maßgeschneidert für Teams aus Produktwachstum, Marketing/Betrieb und Datentechnik. Sie bietet einen lückenlosen geschlossenen Workflow — von der plattformübergreifenden Ereigniserfassung und der Echtzeit-Streaming-Ingestion bis hin zur Self-Service-Verhaltenserkennung, Zielgruppensegmentierung und Management-Dashboards — mit voller Unterstützung für private Cloud- und On-Premise-Bereitstellung sowie vollständiger Datensouveränität.

| Funktionsbereich | Wesentliche Merkmale |
| :--- | :--- |
| **📊 7 Self-Service-Analysemodelle** | Integrierte **Ereignisanalyse** (Multi-Metriken-Aggregation, benutzerdefinierte Formeln, Vorperiodenvergleiche, mehrdimensionale Aufschlüsselungen), **Funnel-Analyse** (Konversions- und Drop-Off-Diagnose), **Retention-Analyse** (tägliche/wöchentliche/monatliche Kohortenmatrizen), **Pfadanalyse** (Vorwärts- und Rückwärts-Sankey-Flussdiagramme der User Journey), **Verteilungsanalyse**, **Intervallanalyse** (Time-to-Convert Boxplots) und **Nutzerattributanalyse**. |
| **🎯 Customer 360 & Zielgruppen-Engine** | Echtzeit-Geräteübergreifende Identitätsauflösung (Identity Resolution), die anonyme Besucher und authentifizierte Konten zu einem ganzheitlichen Nutzerprofil verknüpft; umfasst **360-Grad-Zeitleisten für Einzelnutzer**, **visuelle regelbasierte Nutzersegmente**, **CSV-Listenimporte**, **1-Klick-Speicherung von Segmenten direkt aus Diagrammen** sowie **geplante Nutzertags**. |
| **🧩 Interaktive BI-Dashboards** | Strukturierung von Arbeitsbereichen über Multi-Space-Ordner, responsive Drag-and-Drop-Rasterlayouts, Visualisierungs-Widgets mit Modellenmix, dashboardweite dynamische Datums- und Filterüberschreibungen sowie feingranulare Teamfreigaben. |
| **🔌 Metadaten- & Tracking-Governance** | Zentrale Verwaltung von Projekten, Zeitzonen, Ereignisschemata, Eigenschaftslexika und Geschäftsmetriken; enthält einen **interaktiven SDK-Onboarding-Playground** (Live-Validierung von Tracking-Payloads ohne Verunreinigung der Produktionsdaten) sowie Echtzeit-Ingestion- und Fehlerprotokolle. |
| **🔐 Unternehmenssicherheit & Globale i18n** | Feingranulare RBAC-Rechteverwaltung über Menüs, Routen und Aktionsschaltflächen hinweg mit strikter Datenisolation auf Projektebene und Audit-Protokollierung; native Unterstützung für **13 globale Sprachen** (darunter Deutsch, Englisch, vereinfachtes/traditionelles Chinesisch, Japanisch, Französisch, Spanisch, Portugiesisch, Koreanisch, Russisch, Vietnamesisch, Thailändisch und Bahasa Indonesia), Hell-/Dunkel-Themes und Anti-Leak-Wasserzeichen auf dem Bildschirm. |

---

<a id="scenarios"></a>

## 🌍 Wichtigste Anwendungsbereiche

- **Produktwachstum & Mobile Apps (Web / iOS / Android / Miniprogramme)**: Feature-Adoption präzise messen, Abbrüche im Onboarding-Funnel lokalisieren, Kohorten-Retention-Kurven verfolgen und reale Navigationspfade der Nutzer analysieren.
- **E-Commerce & Digitaler Handel**: Lückenlose End-to-End-Attribution von Produktimpressionen und Warenkorb-Hinzufügungen bis hin zu Kasse und Zahlung herstellen, bei gleichzeitiger Segmentierung von High-LTV-VIP-Käufern und abwanderungsgefährdeten Nutzern.
- **Gaming-Studios & Globale Publisher**: Hochvolumige Telemetriedaten über Unity, Unreal, Cocos und Spieleserver hinweg erfassen, um Tutorial-Abschlussraten, Level-Intervalle, tägliche Retention und Monetarisierungsstufen fundiert auszuwerten.
- **Self-Hosted Unternehmens-Dateninfrastruktur**: Bereitstellung in der eigenen Cloud oder On-Premise-Umgebung für vollständige Daten-Compliance und -Souveränität, Multi-Mandanten-Isolation und weltweite Zusammenarbeit über Zeitzonen hinweg.

---

<a id="screenshots"></a>

## 📸 Screenshots der Produktmodule

### 1. Arbeitsbereich Ereignisanalyse & BI-Dashboards für Führungskräfte

Ein intuitiver No-Code-Analysearbeitsbereich für Produktmanager und Analysten: links Metriken, Filter und Dimensionen konfigurieren, rechts interaktive Diagramme und Drilldown-Tabellen auswerten und Erkenntnisse direkt an geteilte Dashboards anheften.

<img src="docs/readme/event-analysis.png" alt="ABI Arbeitsbereich Ereignisanalyse - Mehrdimensionales Trenddiagramm und Aufschlüsselungstabelle" title="Arbeitsbereich Ereignisanalyse" width="100%" />

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/dashboard-workspace.png" alt="ABI Interaktiver BI-Dashboard-Arbeitsbereich - Drag-and-Drop Multi-Chart-Layout" title="BI-Dashboard-Arbeitsbereich" width="100%" />
      <p align="center"><b>BI-Dashboard-Arbeitsbereich</b>: Drag-and-Drop-Rasterlayout, Ordnerstruktur für Arbeitsbereiche und globale Datumsfilterung</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/funnel-analysis.png" alt="ABI Funnel-Konversionsanalyse - Mehrstufige Konversionen und Drop-Off-Aufschlüsselung" title="Funnel-Analyse" width="100%" />
      <p align="center"><b>Funnel-Analyse</b>: Konfigurierbare Konversionsfenster mit schrittweisen Einblicken in Konversionen und Abbrüche</p>
    </td>
  </tr>
</table>

### 2. Kohorten-Retention & Nutzerpfadanalyse

Maßgeschneiderte Visualisierungen für Retention-Tracking und die Erkennung von Nutzerflüssen, angetrieben von einer hochleistungsfähigen vektorisierten OLAP-Engine.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/retention-analysis.png" alt="ABI Kohorten-Retention-Analyse - Abklingkurven und tägliche Retention-Heatmap" title="Kohorten-Retention-Analyse" width="100%" />
      <p align="center"><b>Retention-Analyse</b>: Multi-Kohorten-Abklingkurven kombiniert mit einer täglichen Kohorten-Heatmap-Matrix</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/path-analysis.png" alt="ABI User Journey Pfadanalyse - Mehrstufiges Sankey-Diagramm" title="Nutzerpfadanalyse" width="100%" />
      <p align="center"><b>Pfadanalyse</b>: Vorwärts- und Rückwärts-Sankey-Diagramme über mehrere Schritte mit Ranglisten der häufigsten Übergänge</p>
    </td>
  </tr>
</table>


<img src="docs/readme/distribution-analysis.png" alt="ABI Distribution Analysis - Adaptive Quantile Bucketing" title="Distribution Analysis" width="100%" />
<p align="center"><b>Distribution Analysis</b>: Adaptive quantile bucketing & full-period interval trends</p>

### 3. Attribution, LTV & ROI, Lifecycle und TopN-Rangliste

Messung der Kampagnen- und Kanalbeiträge, kumulierter Kohortenwert (LTV / CAC-Amortisation) und Übergänge im Nutzerlebenszyklus.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/attribution-analysis.png" alt="ABI Multi-Touch-Attributionsanalyse - Kanal-Konversionsbeiträge und Detailaufschlüsselung" title="Attributionsanalyse" width="100%" />
      <p align="center"><b>Attributionsanalyse</b>: Erstkontakt-, Letztkontakt-, lineare, U-förmige und zeitliche Zerfallsmodelle zur Quantifizierung des Kanalbeitrags</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/ltv-analysis.png" alt="ABI LTV- und ROI-Kohortenanalyse - Kumulierte LTV-Wachstumskurve und CAC-Amortisationslinie" title="LTV- & ROI-Analyse" width="100%" />
      <p align="center"><b>LTV- & ROI-Analyse</b>: Kumulierte LTV-Wachstumskurven, CAC-Break-even-Linie und Meilenstein-Matrix</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/lifecycle-analysis.png" alt="ABI Nutzerlebenszyklusanalyse - Verteilung von neuen, gehaltenen, reaktivierten und abgewanderten Nutzern" title="Lebenszyklusanalyse" width="100%" />
      <p align="center"><b>Lebenszyklusanalyse</b>: Visualisierung von Trends und Phasenverteilungen für neue, daueraktive, gehaltene, reaktivierte und abgewanderte Nutzer</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/ranklist-analysis.png" alt="ABI TopN-Ranglistenanalyse - Echtzeit-Bestenliste für hochwertige Kernnutzer über mehrere Metriken" title="Ranglistenanalyse" width="100%" />
      <p align="center"><b>TopN-Rangliste</b>: Echtzeit-Rangliste mit mehreren Metriken und direktem Drilldown auf Nutzerprofile</p>
    </td>
  </tr>
</table>

### 4. Nebenläufigkeit (PCU/ACU) & Self-Service-SQL

Gleichzeitige Überwachung der Nebenläufigkeit für Live-Betrieb und flexible Ad-hoc-SQL-Erkundung in einer mandantenisolierten Sandbox.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/concurrency-analysis.png" alt="ABI Analyse der gleichzeitigen Nutzer - Spitzenwerte (PCU) und Durchschnittswerte (ACU)" title="Analyse der gleichzeitigen Nutzer" width="100%" />
      <p align="center"><b>Analyse der gleichzeitigen Nutzer (PCU/ACU)</b>: Spitzenwerte (PCU) und durchschnittliche Nutzerzahlen (ACU) mit Verhältnisanalyse</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/sql-analysis.png" alt="ABI Self-Service-SQL-Arbeitsbereich - Schreibgeschützte Mandanten-Sandbox und Sofort-Visualisierung" title="Self-Service-SQL-Analyse" width="100%" />
      <p align="center"><b>Self-Service-SQL</b>: Mandantenisolierte, schreibgeschützte SQL-Sandbox mit Vorlagen und Sofort-Diagrammerstellung</p>
    </td>
  </tr>
</table>

### 5. Customer 360 Zeitleiste & Visuelle Zielgruppensegmentierung

Nahtloser Drilldown von aggregierten KPIs auf individuelle Ereignisströme einzelner Nutzer oder Erstellung dynamischer Nutzersegmente und Tags für zielgerichtete modulübergreifende Analysen.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/user-profile-timeline.png" alt="ABI Customer 360 Nutzerprofil und chronologische Ereignis-Zeitleiste" title="Customer 360 Profil & Ereignis-Zeitleiste" width="100%" />
      <p align="center"><b>Nutzer 360 & Ereignis-Zeitleiste</b>: Verknüpfte Identitäten, Profilattribute und chronologischer Verhaltensstrom</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/audience-segments.png" alt="ABI Visueller Zielgruppen-Segment-Builder mit Live-Nutzerzählung" title="Zielgruppensegmentierungs-Builder" width="100%" />
      <p align="center"><b>Zielgruppensegmentierung</b>: Kombination von Profileigenschaften und Verhaltensregeln mit sofortiger Mengenvorschau und geplanter Aktualisierung</p>
    </td>
  </tr>
</table>

### 6. Metadaten-Governance, Live-SDK-Onboarding & Granulare RBAC

Saubere Datenkataloge pflegen, Ereignis-Tracking-Payloads interaktiv validieren und den Teamzugriff mit unternehmensweiten Berechtigungen steuern.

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
      <img src="docs/readme/meta-events-governance.png" alt="ABI Ereignisschemata und Metadaten-Wörterbuch-Governance" title="Metadaten-Governance" width="100%" />
      <p align="center"><b>Ereignis- & Schema-Governance</b>: Anzeigenamen, Status-Aktivierung und Eigenschaftslexika zentral verwalten</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/sdk-live-playground.png" alt="ABI Interaktiver SDK-Integrationsleitfaden und Live Dry-Run-Validator" title="Interaktives SDK-Onboarding" width="100%" />
      <p align="center"><b>Interaktiver Onboarding-Leitfaden</b>: JSON-Payloads in Sekundenschnelle in der Vorschau prüfen und Live-Validierungen durchführen</p>
    </td>
  </tr>
</table>

<details>
<summary><b>🔍 Zum Aufklappen klicken: Unternehmensrollen & granularer RBAC-Berechtigungsbaum für Menüs und Schaltflächen</b></summary>
<br />
<img src="docs/readme/rbac-permission-tree.png" alt="ABI Enterprise RBAC Rollen und granularer Berechtigungsbaum" title="Enterprise RBAC Berechtigungsbaum" width="100%" />
<p align="center"><b>Granulare RBAC-Autorisierung</b>: Visueller Berechtigungsbaum über Module, Seiten und Aktionsschaltflächen innerhalb der Benutzeroberfläche</p>
</details>

---

<a id="architecture"></a>

## 🏗️ Technische Architektur

ABI basiert auf einer modernen, Cloud-nativen **4-Schichten-Datenplattform-Architektur**, die ein hochparalleles Ingestion-Gateway, Echtzeit-Stream-Processing, eine vektorisierte spaltenbasierte OLAP-Engine und einen entkoppelten Web-Analysearbeitsbereich vereint.

### 1. High-Level-Architekturdiagramm

```mermaid
flowchart TB
    subgraph Collect["1. Multi-Plattform-Datenerfassung"]
        Client["Client-SDKs
Web / iOS / Android / Flutter / Miniprogramme / Game Engines"]
        Server["Server-SDKs
Go / Java / Python / Node.js / C# / PHP / Ruby / C++ / Lua"]
        Import["Log-Shipper & Batch-Import-Tools"]
    end

    subgraph Pipeline["2. Echtzeit-Ingestion & Stream-Processing"]
        Gateway["Hochparalleles Ingestion-Gateway (Go)"]
        MQ[("Apache Kafka
Ereignis-Streaming-Queue")]
        Stream["Apache Flink Streaming-Engine
Bereinigung · Dynamische Schemaprüfung · Identitätsauflösung"]
    end

    subgraph DataStore["3. Hybride Speicher- & OLAP-Schicht"]
        OLAP[("StarRocks
Echtzeit-Spalten-OLAP für Ereignisse & Profile")]
        RDBMS[("MySQL
Metadaten · Dashboards · RBAC & Systemkonfiguration")]
        Cache[("Redis
Session-Speicher · Verteilter Cache & Rate Limiting")]
    end

    subgraph Application["4. Analyse-Engine & Web-Arbeitsbereich"]
        API["Admin- & Analyse-Backend (Go)
Query-Engine · Zielgruppen-Scheduler · Multi-Projekt-Isolation"]
        Web["ABI Web-Arbeitsbereich (React + TypeScript)
Verhaltensanalyse · BI-Dashboards · Governance-Konsole"]
    end

    Client & Server & Import -->|"Komprimierte Batch-Ingestion"| Gateway
    Gateway --> MQ
    MQ --> Stream
    Stream -->|"Echtzeit-Laden"| OLAP
    Stream <-->|"Metadaten- & Identitäts-Sync"| RDBMS

    Web <-->|"RESTful API"| API
    API -->|"Vektorisierte Subsekunden-Abfragen"| OLAP
    API <--> RDBMS
    API <--> Cache
```

### 2. Übersicht der Architekturschichten

- **Datenerfassungsschicht**: Produktionsreife SDKs für Web, Mobilgeräte, Spiele-Engines und Backend-Sprachen mit lokalem Puffer, Batch-Komprimierung und Live-Validierungstools.
- **Echtzeit-Ingestion- & Streaming-Schicht**: Ein dediziertes Go-Ingestion-Gateway übernimmt Authentifizierung und Traffic-Pufferung in Kafka, während Apache Flink Ereignisse kontinuierlich bereinigt, dynamische Schemata durchsetzt, GeoIP-Standortdaten anreichert und geräteübergreifende Nutzeridentitäten auflöst.
- **Speicher- & OLAP-Schicht**: StarRocks ermöglicht analytische Abfragen im Subsekundenbereich über riesige Ereignistabellen, Nutzerprofile und Zielgruppenkohorten hinweg; MySQL speichert Metadaten, Dashboard-Layouts und RBAC-Konfigurationen; Redis verwaltet aktive Sitzungen und Rate Limits.
- **Service- & Anwendungsschicht**: Das Go-Backend kompiliert visuelle Abfragebedingungen in sicheres, parametrisiertes analytisches SQL mit strikter Projektisolation und bedient ein responsives Analyse- und Dashboard-Frontend auf Basis von React + TypeScript + ECharts.

### 3. Zusammenfassung des Technologie-Stacks

| Schicht | Kerntechnologien | Rolle |
| :--- | :--- | :--- |
| **Frontend-Arbeitsbereich** | React · TypeScript · Vite · Tailwind CSS · ECharts | Visueller Abfrage-Builder, interaktive Diagramme, Drag-and-Drop-Dashboards & Administrationskonsole |
| **Backend-Dienste** | Go · Gin · GORM | Admin-API, analytischer SQL-Compiler, Zielgruppen-Scheduler & hochparalleles Ingestion-Gateway |
| **Stream-Processing** | Java · Apache Flink · Apache Kafka | Echtzeit-Ereignis-ETL, Live-Metadaten-Sync, Identitätsauflösung & Rohdaten-Archivierung |
| **Speicher & OLAP** | StarRocks · MySQL · Redis | Vektorisierte spaltenorientierte OLAP-Datenbank, relationaler Metadatenspeicher & verteilter Cache |
| **Bereitstellung** | Docker · Docker Compose · Nginx | Containerisierte 1-Befehl-Bereitstellung oder skalierbares privates Cloud-Cluster-Rollout |

---

<a id="sdks"></a>

## 📦 Multi-Plattform-SDK-Ökosystem

Umfassende Datenerfassungs-SDKs mit vollständiger Dokumentation und interaktiven Beispielen — erkunden Sie die **[Vollständige SDK-Suite & Integrationsdokumentation](abi.sdk/README.de.md)**:

- **Web & Cross-Platform**: JavaScript / TypeScript Web SDK, App-to-WebView H5 Bridge, WeChat Miniprogramm, React Native
- **Native Mobilgeräte**: iOS (`Swift`), Android (`Kotlin`), Flutter (`Dart`)
- **Game Engines**: Unity (`C#`), Unreal Engine / Cocos2d-x (`C/C++`), Cocos Creator / Egret / LayaAir, Cocos2d-Lua
- **Server-Sprachen**: Go, Java, Python, Node.js, C# (`.NET`), PHP, Ruby, Lua
- **HTTP & Log-Ingestion**: Standardisierte HTTP RESTful Batch-Ingestion-API, Echtzeit-Logfile-Shipper und einsatzbereite Log-Collector-Vorlagen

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

## 📬 Kommerzielle Lizenzierung & Kaufanfragen

ABI ist für **kommerzielle Lizenzierung, vollständige Quellcode-Lieferung, Unterstützung bei der privaten / On-Premise-Bereitstellung und individuelle Unternehmensentwicklung** verfügbar.  
Wenn Sie daran interessiert sind, ABI zu erwerben, eine Live-Demo anzufordern oder Optionen für Unternehmenslizenzen zu besprechen, kontaktieren Sie uns gerne per E-Mail:

- **Official Website**: **[https://www.letjs.com](https://www.letjs.com)**
- **Live Demo / Free Trial**: **[https://www.letjs.com/en/trial/](https://www.letjs.com/en/trial/)**
- **Sales & Licensing Email**: **[baidushanxivip@gmail.com](mailto:baidushanxivip@gmail.com)** / **[sales@letjs.com](mailto:sales@letjs.com)**
- **Phone**: `13190020304`
- **QQ**: `547634231`

---

<div align="center">

**[English](README.md)** · **[简体中文](README.zh-CN.md)** · **[繁體中文](README.zh-TW.md)** · **[日本語](README.ja.md)** · **[한국어](README.ko.md)** · **[Español](README.es.md)** · **[Português](README.pt.md)** · **[Deutsch](README.de.md)** · **[Français](README.fr.md)** · **[Italiano](README.it.md)** · **[Nederlands](README.nl.md)** · **[Polski](README.pl.md)** · **[Русский](README.ru.md)** · **[Türkçe](README.tr.md)** · **[العربية](README.ar.md)** · **[हिन्दी](README.hi.md)** · **[Tiếng Việt](README.vi.md)** · **[ไทย](README.th.md)** · **[Bahasa Indonesia](README.id.md)** · **[Bahasa Melayu](README.ms.md)**

<sub>Schlagwörter: Nutzerverhaltensanalyse, UBA, Produktanalyse, Business Intelligence, BI-Dashboard, Self-Hosted Analytics, Event Tracking SDK, Funnel-Analyse, Kohorten-Retention, Sankey-Nutzerpfade, Customer 360, Zielgruppensegmentierung, CDP, StarRocks OLAP, Apache Flink, Enterprise RBAC</sub>

</div>
