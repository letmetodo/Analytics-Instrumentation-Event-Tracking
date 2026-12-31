<div align="center">

<img src="docs/readme/abi-logo.svg" alt="Логотип корпоративной платформы аналитики поведения пользователей и BI ABI" title="ABI — Корпоративная платформа UBA и BI" width="84" height="84" />

# ABI — Корпоративная платформа продуктовой аналитики поведения пользователей (UBA) и Business Intelligence (BI)

**Универсальная автономная платформа продуктовой аналитики, профилирования клиентов 360° и бизнес-аналитики**

Объединяет **мультиплатформенный трекинг событий · потоковую обработку в реальном времени · субсекундный OLAP · 13 моделей аналитики · Self-Service SQL · интерактивные BI-дашборды · корпоративный RBAC**

<p>
  <strong>🌐 Язык / Ngôn ngữ / Language:</strong>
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
  <a href="README.ru.md"><b>Русский</b></a> ·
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
  <img src="https://img.shields.io/badge/SDKs-14%2B_Platforms-10B981?style=flat-square" alt="14+ Мультиплатформенных SDK" />
  <a href="https://www.letjs.com/en/"><img src="https://img.shields.io/badge/Website-www.letjs.com-0EA5E9?style=flat-square&logo=googlechrome&logoColor=white" alt="ABI Official Website https://www.letjs.com" /></a>
  <a href="https://www.letjs.com/en/trial/"><img src="https://img.shields.io/badge/Live_Demo-abi.letjs.com-8B5CF6?style=flat-square&logo=rocket&logoColor=white" alt="ABI Live Demo https://abi.letjs.com" /></a>
  <a href="mailto:baidushanxivip@gmail.com"><img src="https://img.shields.io/badge/Коммерческая_лицензия-baidushanxivip%40gmail.com-F59E0B?style=flat-square&logo=gmail&logoColor=white" alt="Контакты для покупки baidushanxivip@gmail.com" /></a>
</p>

<p>
  <a href="#features">Основные возможности</a> •
  <a href="#scenarios">Сценарии применения</a> •
  <a href="#screenshots">Скриншоты модулей</a> •
  <a href="#architecture">Архитектура</a> •
  <a href="#sdks">Экосистема SDK</a> •
  <a href="#contact">Лицензирование и контакты</a>
</p>

<br />

<img src="docs/readme/signin-portal.png" alt="Портал входа в платформу аналитики поведения и BI ABI" title="Платформа аналитики ABI" width="100%" />

</div>

---

<a id="features"></a>

## ✨ Основные возможности

**ABI (AnyLink Behavioral Intelligence)** — это готовая к корпоративной эксплуатации платформа **продуктовой аналитики поведения пользователей (User Behavior Analytics, UBA) и Business Intelligence (BI)**, созданная для команд роста продукта, маркетинга и дата-инженерии. Платформа обеспечивает полный замкнутый цикл: от кроссплатформенного сбора данных и потокового приема в реальном времени до самостоятельного исследования поведения пользователей, сегментации аудитории и построения управленческих дашбордов. Поддерживается полное развертывание в приватном облаке или локальном ЦОД (on-premise) для обеспечения полного суверенитета и безопасности данных.

| Область возможностей | Ключевые особенности |
| :--- | :--- |
| **📊 7 моделей самообслуживаемой аналитики поведения** | Встроенный **Анализ событий** (агрегация нескольких метрик, пользовательские формулы, сравнение периодов год к году / месяц к месяцу, многомерные срезы), **Анализ воронок** (диагностика конверсий и точек оттока), **Анализ удержания (Retention)** (когортные матрицы по дням/неделям/месяцам), **Анализ путей пользователей** (прямые и обратные диаграммы Санки пользовательских маршрутов), **Анализ распределения**, **Анализ интервалов** (статистика времени конверсии в виде диаграмм размаха), и **Анализ атрибутов пользователей**. |
| **🎯 Профиль Клиента 360° и Движок аудиторий** | Сквозная склейка идентификаторов анонимных устройств и авторизованных учетных записей в реальном времени в единый профиль пользователя; включает **Хронологическую шкалу событий пользователя 360°**, **Визуальный конструктор когорт на основе правил**, **Импорт списков из CSV**, **Сохранение когорт в один клик из аналитических отчетов** и **Пользовательские теги с автоматическим обновлением по расписанию**. |
| **🧩 Интерактивные BI-дашборды** | Организация рабочих пространств с многоуровневыми папками, адаптивная сеточная компоновка drag-and-drop, совмещение различных аналитических виджетов на одном экране, глобальные динамические фильтры дат и параметров на уровне дашборда, а также гибкое разграничение прав доступа для совместной работы в команде. |
| **🔌 Управление метаданными и трекингом** | Централизованное управление проектами, часовыми поясами, схемами событий, словарями свойств и бизнес-метриками; включает **Интерактивную песочницу подключения SDK (SDK Playground)** (проверка валидности JSON-запросов в реальном времени без засорения боевых данных), а также журналы приема данных и мониторинг ошибок в реальном времени. |
| **🔐 Корпоративная безопасность и глобальная локализация** | Гранулярный контроль доступа RBAC на уровне меню, маршрутов и кнопок действий со строгой изоляцией данных по проектам и аудиторским журналом; нативная поддержка **13 мировых языков** (включая русский, английский, китайский, японский, вьетнамский и др.), светлая и темная темы оформления, а также экранные водяные знаки для предотвращения утечек данных. |

---

<a id="scenarios"></a>

## 🌍 Сценарии применения

- **Рост цифровых продуктов и мобильных приложений (Web / iOS / Android / Мини-приложения)**: оценка эффективности внедрения новых функций, выявление узких мест и точек оттока в воронках онбординга, отслеживание кривых удержания когорт и исследование реальных путей переходов пользователей.
- **Электронная коммерция и цифровой ритейл**: сквозная атрибуция цепочки «просмотр товара → добавление в корзину → оформление заказа → оплата», точная сегментация VIP-покупателей с высоким LTV и пользователей с риском оттока.
- **Игровые студии и глобальные паблишеры**: сбор высоконагруженной телеметрии на движках Unity, Unreal, Cocos и игровых серверах для анализа прохождения туториалов, интервалов прохождения уровней, ежедневного удержания и платящей аудитории.
- **Корпоративная инфраструктура данных On-Premise**: быстрое развертывание в собственном облаке или локальном ЦОД для полного соответствия требованиям к конфиденциальности данных, изоляции бизнес-подразделений и глобальной командной работы в различных часовых поясах.

---

<a id="screenshots"></a>

## 📸 Скриншоты функциональных модулей

### 1. Рабочая область анализа событий и управленческие BI-дашборды

Интуитивное рабочее пространство для исследования данных без написания кода, созданное для продакт-менеджеров и аналитиков: настройка метрик, фильтров и группировок слева, интерактивные графики и детализированные таблицы справа, а также сохранение инсайтов на общие дашборды в один клик.

<img src="docs/readme/event-analysis.png" alt="Рабочая область анализа событий ABI — график многомерных трендов и таблица разбивки" title="Рабочая область анализа событий" width="100%" />

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/dashboard-workspace.png" alt="Интерактивный BI-дашборд ABI — сеточная компоновка нескольких графиков drag-and-drop" title="Рабочее пространство BI-дашбордов" width="100%" />
      <p align="center"><b>Рабочее пространство BI-дашбордов</b>: сеточная компоновка drag-and-drop, папки пространств и глобальная фильтрация по датам</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/funnel-analysis.png" alt="Анализ конверсий в воронках ABI — пошаговая конверсия и анализ оттока" title="Анализ воронок" width="100%" />
      <p align="center"><b>Анализ воронок</b>: гибко настраиваемые окна конверсии с пошаговой аналитикой переходов и оттока</p>
    </td>
  </tr>
</table>

### 2. Когортное удержание и анализ путей пользователей

Специализированные визуализации для анализа удержания и исследования поведения пользователей, работающие на базе высокоскоростного векторизованного OLAP-движка.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/retention-analysis.png" alt="Анализ когортного удержания ABI — кривые удержания и тепловая матрица" title="Анализ удержания" width="100%" />
      <p align="center"><b>Анализ удержания</b>: кривые затухания удержания по когортам в сочетании с ежедневной тепловой матрицей</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/path-analysis.png" alt="Анализ путей пользователей ABI — многошаговая диаграмма Санки" title="Анализ путей пользователей" width="100%" />
      <p align="center"><b>Анализ путей</b>: прямые и обратные многошаговые диаграммы Санки с рейтингом наиболее частых переходов</p>
    </td>
  </tr>
</table>


<img src="docs/readme/distribution-analysis.png" alt="ABI Distribution Analysis - Adaptive Quantile Bucketing" title="Distribution Analysis" width="100%" />
<p align="center"><b>Distribution Analysis</b>: Adaptive quantile bucketing & full-period interval trends</p>

### 3. Атрибуция, LTV и ROI, жизненный цикл и рейтинг TopN

Глубокая оценка вклада рекламных каналов, накопительной ценности когорт (окупаемость LTV / CAC / ROI) и переходов по этапам жизненного цикла.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/attribution-analysis.png" alt="Анализ многоканальной атрибуции ABI — вклад каналов в конверсию и детализация касаний" title="Анализ атрибуции" width="100%" />
      <p align="center"><b>Анализ атрибуции</b>: модели первого, последнего касания, линейная, U-образная и временного спада для оценки вклада каналов</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/ltv-analysis.png" alt="Анализ LTV и ROI когорт ABI — кривые накопительной ценности и линия окупаемости CAC" title="Анализ LTV и ROI" width="100%" />
      <p align="center"><b>Анализ LTV и ROI</b>: накопительные кривые LTV, линия окупаемости CAC и матрица этапов</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/lifecycle-analysis.png" alt="Анализ жизненного цикла пользователей ABI — распределение новых, удержанных, вернувшихся и ушедших" title="Анализ жизненного цикла" width="100%" />
      <p align="center"><b>Анализ жизненного цикла</b>: динамика и структура новых, постоянных, удержанных, реактивированных и потерянных пользователей</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/ranklist-analysis.png" alt="Анализ рейтинга TopN ABI — многомерная таблица лидеров ключевых пользователей в реальном времени" title="Рейтинговый анализ" width="100%" />
      <p align="center"><b>Рейтинг TopN</b>: многомерные рейтинги в реальном времени с прямым переходом к профилям пользователей</p>
    </td>
  </tr>
</table>

### 4. Одновременный онлайн (PCU/ACU) и Self-Service SQL

Мониторинг одновременного онлайна для сервисов реального времени и гибкие ad-hoc SQL-запросы в изолированной песочнице.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/concurrency-analysis.png" alt="Анализ одновременного онлайна ABI — пиковый онлайн (PCU) и средний онлайн (ACU)" title="Анализ онлайна" width="100%" />
      <p align="center"><b>Одновременный онлайн (PCU/ACU)</b>: отслеживание пикового (PCU) и среднего (ACU) онлайна с коэффициентами пиковой нагрузки</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/sql-analysis.png" alt="Рабочая область Self-Service SQL ABI — изолированная песочница в режиме чтения и быстрая визуализация" title="Self-Service SQL" width="100%" />
      <p align="center"><b>Self-Service SQL</b>: изолированная SQL-песочница только для чтения, библиотека шаблонов и мгновенное построение графиков</p>
    </td>
  </tr>
</table>

### 5. Хронологический профиль пользователя 360° и визуальная сегментация аудитории

Плавный переход от агрегированных KPI к детальной хронологии событий отдельного пользователя, а также построение динамических сегментов и тегов для глубокого кросс-модельного анализа.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/readme/user-profile-timeline.png" alt="Профиль клиента 360° и хронологическая лента событий ABI" title="Профиль клиента 360° и лента событий" width="100%" />
      <p align="center"><b>Профиль 360° и лента событий</b>: связанные идентификаторы, атрибуты профиля и хронологический поток действий</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/audience-segments.png" alt="Визуальный конструктор сегментов аудитории ABI с мгновенной оценкой численности" title="Конструктор сегментов аудитории" width="100%" />
      <p align="center"><b>Сегментация аудитории</b>: объединение свойств профиля и поведенческих правил с мгновенной оценкой размера и автообновлением</p>
    </td>
  </tr>
</table>

### 6. Управление метаданными, интерактивная отладка SDK и гранулярный RBAC

Поддержание чистоты словарей данных, интерактивная валидация трекинговых событий и управление командным доступом на уровне корпоративных стандартов безопасности.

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
      <img src="docs/readme/meta-events-governance.png" alt="Управление схемами событий и словарями метаданных ABI" title="Управление метаданными" width="100%" />
      <p align="center"><b>Управление событиями и схемами</b>: управление отображаемыми именами, переключателями активности и словарями свойств</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/readme/sdk-live-playground.png" alt="Интерактивное руководство по интеграции SDK и песочница проверки ABI" title="Интерактивное подключение SDK" width="100%" />
      <p align="center"><b>Интерактивная песочница SDK</b>: предварительный просмотр JSON-запросов и мгновенная проверка валидности за считанные секунды</p>
    </td>
  </tr>
</table>

<details>
<summary><b>🔍 Нажмите, чтобы развернуть: корпоративные роли и дерево гранулярных прав RBAC для меню/кнопок</b></summary>
<br />
<img src="docs/readme/rbac-permission-tree.png" alt="Дерево ролей и гранулярных прав RBAC в ABI" title="Дерево прав корпоративного RBAC" width="100%" />
<p align="center"><b>Гранулярная авторизация RBAC</b>: визуальное дерево разрешений по модулям, страницам и отдельным кнопкам действий</p>
</details>

---

<a id="architecture"></a>

## 🏗️ Проектная архитектура

В платформе ABI реализована современная, облачно-нативная **4-уровневая архитектура данных**, объединяющая высокопроизводительный шлюз приема данных, потоковую обработку в реальном времени, векторизованную колоночную OLAP-СУБД и автономный веб-интерфейс аналитика.

### 1. Обзорная схема архитектуры

```mermaid
flowchart TB
    subgraph Collect["1. Сбор данных на всех платформах"]
        Client["Клиентские SDK
Web / iOS / Android / Flutter / Мини-приложения / Игровые движки"]
        Server["Серверные SDK
Go / Java / Python / Node.js / C# / PHP / Ruby / C++ / Lua"]
        Import["Агенты сбора логов и инструменты пакетного импорта"]
    end

    subgraph Pipeline["2. Прием данных в реальном времени и потоковая обработка"]
        Gateway["Высоконагруженный шлюз сбора данных (Go)"]
        MQ[("Apache Kafka
Очередь потоковой передачи событий")]
        Stream["Потоковый движок Apache Flink
Очистка · Динамическая валидация схем · Сквозная склейка ID"]
    end

    subgraph DataStore["3. Гибридное хранение и аналитический слой OLAP"]
        OLAP[("StarRocks
Колоночная OLAP-СУБД для событий и профилей")]
        RDBMS[("MySQL
Метаданные · Дашборды · RBAC и системные настройки")]
        Cache[("Redis
Хранилище сессий · Распределенный кэш и лимиты")]
    end

    subgraph Application["4. Аналитический движок и веб-интерфейс"]
        API["Бэкенд управления и аналитики (Go)
Движок запросов · Планировщик когорт · Изоляция проектов"]
        Web["Веб-интерфейс ABI (React + TypeScript)
Аналитика поведения · BI-дашборды · Консоль управления"]
    end

    Client & Server & Import -->|"Пакетная сжатая отправка"| Gateway
    Gateway --> MQ
    MQ --> Stream
    Stream -->|"Загрузка в реальном времени"| OLAP
    Stream <-->|"Синхронизация метаданных и ID"| RDBMS

    Web <-->|"RESTful API"| API
    API -->|"Субсекундные векторизованные запросы"| OLAP
    API <--> RDBMS
    API <--> Cache
```

### 2. Обзор архитектурных уровней

- **Уровень сбора данных**: готовые к промышленной эксплуатации SDK для веб-, мобильных платформ, игровых движков и серверных языков с локальной буферизацией, пакетным сжатием и инструментами проверки данных в реальном времени.
- **Уровень приема и потоковой обработки в реальном времени**: выделенный шлюз сбора на Go обеспечивает аутентификацию и сглаживание пиковых нагрузок через Kafka, а движок потоковой обработки Apache Flink в реальном времени очищает данные, динамически проверяет схемы, обогащает геоданные по IP и склеивает идентификаторы пользователей между устройствами.
- **Уровень хранения и OLAP-аналитики**: СУБД StarRocks обеспечивает субсекундное выполнение аналитических запросов по миллиардам событий, профилям пользователей и когортам; MySQL хранит метаданные, конфигурации дашбордов и настройки RBAC; Redis управляет активными сессиями и распределенным ограничением частоты запросов.
- **Уровень сервисов и приложений**: бэкенд на Go динамически транслирует визуальные параметры запросов в безопасный параметризованный аналитический SQL со строгой изоляцией проектов, взаимодействуя с производительным интерфейсом аналитики и дашбордов на React + TypeScript + ECharts.

### 3. Сводная таблица технологического стека

| Уровень | Ключевые технологии | Назначение |
| :--- | :--- | :--- |
| **Фронтенд-интерфейс** | React · TypeScript · Vite · Tailwind CSS · ECharts | Конструктор поведенческих запросов, интерактивные графики, drag-and-drop дашборды и панель администрирования |
| **Бэкенд-сервисы** | Go · Gin · GORM | Административный API, компилятор аналитического SQL, планировщик когорт и высоконагруженный шлюз сбора |
| **Потоковая обработка** | Java · Apache Flink · Apache Kafka | Потоковый ETL событий в реальном времени, синхронизация метаданных, склейка ID и архивация сырых событий |
| **Хранилище и OLAP** | StarRocks · MySQL · Redis | Векторизованная колоночная СУБД OLAP, реляционное хранилище конфигураций и распределенный кэш |
| **Развертывание** | Docker · Docker Compose · Nginx | Быстрый запуск в контейнерах одной командой или масштабируемое кластерное развертывание в приватном облаке |

---

<a id="sdks"></a>

## 📦 Мультиплатформенная экосистема SDK

Комплексный набор SDK для сбора данных с интерактивными примерами и подробной документацией — перейдите к **[Полному каталогу SDK и руководствам по интеграции](abi.sdk/README.ru.md)**:

- **Web и кроссплатформенные фреймворки**: JavaScript / TypeScript Web SDK, мост App-to-WebView H5, мини-программы WeChat, React Native
- **Нативные мобильные клиенты**: iOS (`Swift`), Android (`Kotlin`), Flutter (`Dart`)
- **Игровые движки**: Unity (`C#`), Unreal Engine / Cocos2d-x (`C/C++`), Cocos Creator / Egret / LayaAir, Cocos2d-Lua
- **Серверные языки**: Go, Java, Python, Node.js, C# (`.NET`), PHP, Ruby, Lua
- **HTTP и импорт логов**: стандартный RESTful API для пакетной отправки по HTTP, утилита потоковой передачи логов в реальном времени и готовые шаблоны коллекторов логов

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

## 📬 Коммерческое лицензирование и приобретение

Платформа ABI доступна для **коммерческого лицензирования, поставки полного исходного кода, содействия в развертывании в приватном облаке или локальной инфраструктуре (on-premise), а также заказной корпоративной доработки**.  
Если вы заинтересованы в приобретении ABI, запросе демонстрации или обсуждении вариантов корпоративной лицензии, свяжитесь с нами по электронной почте:

- **Official Website**: **[https://www.letjs.com](https://www.letjs.com)**
- **Live Demo / Free Trial**: **[https://www.letjs.com/en/trial/](https://www.letjs.com/en/trial/)**
- **Sales & Licensing Email**: **[baidushanxivip@gmail.com](mailto:baidushanxivip@gmail.com)** / **[sales@letjs.com](mailto:sales@letjs.com)**
- **Phone**: `13190020304`
- **QQ**: `547634231`

---

<div align="center">

**[English](README.md)** · **[简体中文](README.zh-CN.md)** · **[繁體中文](README.zh-TW.md)** · **[日本語](README.ja.md)** · **[한국어](README.ko.md)** · **[Español](README.es.md)** · **[Português](README.pt.md)** · **[Deutsch](README.de.md)** · **[Français](README.fr.md)** · **[Italiano](README.it.md)** · **[Nederlands](README.nl.md)** · **[Polski](README.pl.md)** · **[Русский](README.ru.md)** · **[Türkçe](README.tr.md)** · **[العربية](README.ar.md)** · **[हिन्दी](README.hi.md)** · **[Tiếng Việt](README.vi.md)** · **[ไทย](README.th.md)** · **[Bahasa Indonesia](README.id.md)** · **[Bahasa Melayu](README.ms.md)**

<sub>Ключевые слова: Аналитика поведения пользователей, UBA, Продуктовая аналитика, Business Intelligence, BI-дашборды, Self-Hosted аналитика, SDK для трекинга событий, Анализ воронок, Когортное удержание, Санки путей пользователей, Профиль клиента 360, Сегментация аудитории, CDP, StarRocks OLAP, Apache Flink, Корпоративный RBAC</sub>

</div>
