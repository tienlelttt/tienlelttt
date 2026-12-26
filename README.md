# Tiền Lê

**Information Systems student at VNUHCM–UIT**  
I document business workflows, build reports, and test the applications that support them.

| Business Analysis & ERP | Data Analysis | Software Testing |
| --- | --- | --- |
| [Odoo sales BPMN](https://github.com/tienlelttt/IS336_Odoo/blob/main/bpmn/QT1_ban_hang.png) | [Startup BI reports](https://github.com/tienlelttt/IS217-OLAP/blob/main/Document/Reporting/HANDOFF_REPORTING.md) | [Voucher test update](https://github.com/Yuu2006/Digital-Travel_ERP/commit/f1f5f21142cda94fa572229ca416020925ce8fc7) |

[**Featured projects**](#featured-projects) · [**All projects**](#all-projects) · [Skills](#skills) · [Email](mailto:ttienlelttt@gmail.com)

## Featured projects

### [Digital Travel ERP](https://github.com/tienlelttt/SE104_DigitalTravelERP)

A travel operations ERP that connects tour booking and payments with guide assignments and on-tour operations. It gives customers, tour guides, and operations staff their own portals for the same trip.

**Team lead · Business analysis · Frontend · Testing**

- **Team scope** · 8 ERP modules and 68 use cases.
- **Requirements and UML** · Specified and modeled 19 use cases for digital passports, booking, payments, and promotions. Drew sequence diagrams for 20 tour product use cases.
- **Delivery and testing** · Built the customer and tour guide portals, including checkout, guide schedules, attendance, green points, incident reports, and expense claims. Updated voucher tests to use dates relative to the test run.

[Spring Boot / Oracle](https://github.com/tienlelttt/SE104_DigitalTravelERP) · [Laravel / MySQL](https://github.com/tienlelttt/DoAnWeb-TravelERP) · [Booking implementation](https://github.com/tienlelttt/SE104_DigitalTravelERP/commit/3bed28fd2a2b71cd4b7c409dcb511867254f5b0e) · [Voucher tests](https://github.com/Yuu2006/Digital-Travel_ERP/commit/f1f5f21142cda94fa572229ca416020925ce8fc7)

### [MediTwin](https://github.com/haiphamt/MediTwin)

A medication management app designed for individuals and families. The personal medication workflow links a digital medicine cabinet and dose reminders to adherence summaries based on logged doses.

**Team lead · Requirements · Flutter development**

- **Team scope** · 23 use cases for medication management, family sharing, community, and consultation.
- **Requirements and mobile UI** · Documented workflows and implemented the medication cabinet, dose logging, and reminders in Flutter.
- **Data integration** · Integrated five SQLite migrations and synchronized dose records with FastAPI. Derived adherence streaks and displayed 7- and 30-day views.

[Use case specifications](https://github.com/haiphamt/MediTwin/blob/main/docs/02-nghiep-vu/dac-ta-use-case.md) · [SQLite integration](https://github.com/haiphamt/MediTwin/commit/091b309077c9652aefa9c195f3336e701154b0a6) · [Adherence tracking](https://github.com/haiphamt/MediTwin/commit/cb721a94bd5da2c45b1fa215f34e45f2439d8e3c) · [Project status](https://github.com/haiphamt/MediTwin/blob/main/PROJECT_STATUS.md)

### [Bảo Hân ERP (Odoo 19)](https://github.com/tienlelttt/IS336_Odoo)

An Odoo 19 ERP course project for a bakery that produces fresh and frozen goods. It connects sales, purchasing, production, inventory, and accounting, with rules for overdue balances and stock nearing expiry.

**Sales workflow · BPMN · Odoo integration**

- **Process modeling** · Co-designed the BPMN models and focused on sales rules for customer-group pricing, overdue balances, and invoicing against delivered quantities.
- **Implementation** · Contributed to REST and JSON-2 integration, near-expiry handling, master data, Telegram notifications, and the e-commerce website.

[Sales BPMN model](https://github.com/tienlelttt/IS336_Odoo/blob/main/bpmn/QT1_ban_hang.png) · [Process review](https://github.com/tienlelttt/IS336_Odoo/blob/main/RA_SOAT_QUY_TRINH.md)

### [Startup Survival Data Warehouse & OLAP](https://github.com/tienlelttt/IS217-OLAP)

A data warehouse and reporting project for exploring how startup outcomes vary by industry and founding cohort. An OLAP cube supports comparisons across those groups, and BI reports show funding, product–market fit, and cash runway.

**Data preparation · Warehouse modeling · BI reporting**

- **Team scope** · SQL Server warehouse with one fact table and six dimensions, SSIS data loading, and an SSAS cube for MDX analysis.
- **Data preparation and modeling** · Wrote a Python cleaning script and documented the star schema. Fixed the SSIS time-key lookup and added SSAS hierarchies for outcome, industry, and founding-year cohorts.
- **Reporting** · Built Power BI reports on funding, product–market fit, and cash runway. Validated data sources and documented the Looker Studio handoff.

[Warehouse schema](https://github.com/tienlelttt/IS217-OLAP/blob/main/Database/DDL_Create_Tables.sql) · [Reporting handoff](https://github.com/tienlelttt/IS217-OLAP/blob/main/Document/Reporting/HANDOFF_REPORTING.md)

## All projects

| Repository | Overview and contributions |
| --- | --- |
| [**Digital Travel ERP**](https://github.com/tienlelttt/SE104_DigitalTravelERP) | Led business analysis and built the customer and tour guide portals for a travel operations ERP. [Laravel / MySQL version](https://github.com/tienlelttt/DoAnWeb-TravelERP) |
| [**MediTwin**](https://github.com/haiphamt/MediTwin) | Led the medication management project and built Flutter workflows for reminders, dose logging, and adherence. |
| [**Bảo Hân ERP (Odoo 19)**](https://github.com/tienlelttt/IS336_Odoo) | Modeled bakery sales workflows and contributed to Odoo integration. |
| [**Startup Survival Data Warehouse & OLAP**](https://github.com/tienlelttt/IS217-OLAP) | Prepared data, documented the star schema, and built Power BI reports on startup outcomes. |
| [**Retail Demand Forecasting (Walmart M5)**](https://github.com/haiphamt/IS403.R11-M5-Competition) | Prepared the 1,200-series pilot sample and benchmarked XGBoost and CatBoost. |
| [**BlueFood**](https://github.com/Yuu2006/IS208-Quan-ly-du-an-CNTT) | Specified six use cases for lot management and traceability. Built the admin layout, sign-in flow, and seven screen groups. Implemented account and partner APIs and contributed to shipment and lot-history APIs. [Admin UI](https://github.com/Yuu2006/IS208-Quan-ly-du-an-CNTT/commit/6c5cf0725495b56da63e5dcda8c33144521dc06c) · [API implementation](https://github.com/Yuu2006/IS208-Quan-ly-du-an-CNTT/commit/c2809805db3d4b4593787f9d85d7aa07ef1e3951) |
| [**SkillGraph**](https://github.com/tienlelttt/AISC25_SkillGraph) | AISC 2025 finalist team project for staffing recommendations and skills-gap analysis, using Neo4j, Python, FastAPI, and Gemini API. [Facebook announcement](https://www.facebook.com/share/p/1Ljju4Lejx/) · [UIT results](https://httt.uit.edu.vn/aisc25-tong-ket-vong-chung-ket-cuoc-thi-hoc-thuat-khoa-he-thong-thong-tin-nam-2025/) |
| [**SignBridge**](https://github.com/tienlelttt/NT118_SignBridge) | Gathered requirements, wrote BRD/SRS and acceptance criteria, and modeled 23 use cases. Trained a 6.6 MB LiteRT model for 1,173 classes, with 58.2% top-1 and 72.8% top-3 on 447 validated words from held-out signers. Implemented learning, account, journal, and settings features with local storage and Firebase. [UML documentation](https://github.com/tienlelttt/NT118_SignBridge/blob/develop/docs/brd/03_so_do_use_case_hoat_dong_tuan_tu.md) · [Model results](https://github.com/tienlelttt/NT118_SignBridge/blob/develop/README.md) |
| [**Preschool Management System**](https://github.com/nvvinh-dev/Project-SE347) | Built teacher and school health workflows for attendance, child pickup, health records, and allergy alerts. Added absence follow-up and updated health and allergen forms. [Attendance follow-up](https://github.com/nvvinh-dev/Project-SE347/commit/27bf606f08f634ef97b2b335b09cd67e8ce11337) · [Allergy alerts](https://github.com/nvvinh-dev/Project-SE347/commit/da85b565432c7c010f1afd9449ce655091f9d07a) |

## Skills

| Area | Skills and tools |
| --- | --- |
| **Business analysis** | Requirements analysis, BRD/SRS, use cases, business rules, acceptance criteria, BPMN, UML (activity and sequence diagrams), ERDs |
| **ERP** | Sales, procurement, inventory, and manufacturing workflows, plus master data · Odoo 19, SAP S/4HANA |
| **Data analysis & BI** | Data cleaning and validation, exploratory analysis, dashboards, forecasting, model benchmarking · Excel PivotTables, Power BI, Looker Studio |
| **Software testing** | End-to-end and regression testing, test data validation, defect tracking · pytest |
| **Data warehousing & OLAP** | Dimensional modeling and star schemas · SSIS, SSAS, MDX |
| **Databases & storage** | SQL Server, Oracle Database, PostgreSQL, MySQL, SQLite, Cloud Firestore, Neo4j |
| **Design & modeling tools** | Figma, StarUML, Mermaid |
| **Version control & collaboration** | Git, GitHub, Jira, Trello, ClickUp |
| **Mobile development** | Flutter, Android, Jetpack Compose, Firebase |
| **Development** | React, Next.js, Vite, Tailwind CSS, Spring Boot, Laravel, FastAPI, Node.js/Express<br>SQL, Python, JavaScript, TypeScript, Java, PHP, Dart, Kotlin, HTML, CSS |

## Leadership

**Executive Committee member · Faculty of Information Systems Student Association, UIT**  
Coordinated events and communications with teams across the faculty and university.
