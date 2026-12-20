# Full-Fidelity UI/UX Wireframe & Interaction Documentation — Telegram Omni-Suite (Ak-TeleHup)

> **طبيعة الوثيقة:** مرجع هندسي وتصميمي شامل مستخرج بالكامل من الكود المصدري الفعلي للمشروع (`src/` و`server/`) دون اختراع أي شاشة أو زر أو وظيفة، ودون تعديل أي ملف من ملفات التطبيق.  
> **تاريخ التدقيق المصدري:** 2026-12-20  
> **الاتجاه والهوية البصرية:** واجهة عربية `dir="rtl" lang="ar"`، الخطوط: `IBM Plex Sans Arabic` / `Plus Jakarta Sans` / `IBM Plex Mono` (`tabular-nums`)، نظام الألوان: Tailwind v4 (`slate`, `sky`, `emerald`, `amber`, `rose`, `indigo`).  
> **حالات التنفيذ المستخدمة:** ✅ منفذ بالكامل | ⚠️ منفذ جزئياً (مع ذكر الفجوة الفعلية) | ❌ غير منفذ | ❓ غير قابل للتحقق دون حسابات تيليغرام/مفاتيح خارجية حية | 🔒 محمي بخادم `enforceSensitivePermission`.

## الفهرس التنفيذي (الأقسام الـ 14 الإلزامية)
1. [جرد واجهات المشروع الكامل (Project UI Inventory)](#1-جرد-واجهات-المشروع-الكامل-project-ui-inventory)
2. [خريطة التنقل الكاملة (Complete Navigation Map)](#2-خريطة-التنقل-الكاملة-complete-navigation-map)
3. [رسومات الهيكل العام للتطبيق (Global Application Shell Wireframes)](#3-رسومات-الهيكل-العام-للتطبيق-global-application-shell-wireframes)
4. [Wireframe مستقل لكل شاشة وقسم فرعي (15 وحدة / 60 شاشة)](#4-wireframe-مستقل-لكل-شاشة-وقسم-فرعي-15-وحدة--60-شاشة)
5. [Wireframe مستقل لكل نافذة Modal وDrawer وOverlay (14 نافذة)](#5-wireframe-مستقل-لكل-نافذة-modal-وdrawer-وoverlay-14-نافذة)
6. [مواصفات النماذج والجداول الكاملة (Forms & Tables Specifications)](#6-مواصفات-النماذج-والجداول-الكاملة-forms--tables-specifications)
7. [جرد الأزرار والإجراءات الكامل (Complete Button & Action Inventory)](#7-جرد-الأزرار-والإجراءات-الكامل-complete-button--action-inventory)
8. [توثيق حالات التفاعل والواجهة (Interaction States Documentation)](#8-توثيق-حالات-التفاعل-والواجهة-interaction-states-documentation)
9. [مخططات تدفقات العمل End-to-End (Mermaid Flow Diagrams)](#9-مخططات-تدفقات-العمل-end-to-end-mermaid-flow-diagrams)
10. [التصميم المتجاوب لكل شاشة (Desktop / Tablet / Mobile)](#10-التصميم-المتجاوب-لكل-شاشة-desktop--tablet--mobile)
11. [مصفوفة الصلاحيات والأدوار وإظهار الواجهات (Permissions & Roles Matrix)](#11-مصفوفة-الصلاحيات-والأدوار-وإظهار-الواجهات-permissions--roles-matrix)
12. [جرد المكونات المشتركة وإعادة استخدامها (Shared Components Inventory)](#12-جرد-المكونات-المشتركة-وإعادة-استخدامها-shared-components-inventory)
13. [مصفوفة المنفّذ مقابل المفقود (Implemented vs Missing Matrix)](#13-مصفوفة-المنفّذ-مقابل-المفقود-implemented-vs-missing-matrix)
14. [التدقيق النهائي للتغطية (Final Coverage Audit — 60/60 ملف)](#14-التدقيق-النهائي-للتغطية-final-coverage-audit--6060-ملف)

---

## 1. جرد واجهات المشروع الكامل (Project UI Inventory)

### 1.1 الملخص الرقمي المقاس مباشرةً من الكود المصدري
| المؤشر | العدد الفعلي |
| --- | ---: |
| ملفات `*.tsx` تحت `src/` | **60** ملفاً (1 `main.tsx` + 1 `App.tsx` + 3 غلاف عام + 55 مكون وحدة/نافذة) |
| إجمالي أسطر TSX | **35,902** سطراً (1634.7 KB) |
| الوحدات الرئيسية / الأقسام الفرعية | **15** وحدة / **60** قسماً فرعياً (`src/data/navigation.ts`) |
| طبقات `fixed inset-0` / `role="dialog"` | **21** موضعاً ضمن **14** نافذة/درج/طبقة مميزة |
| عناصر النماذج `<form>` | **52** نموذجاً |
| عناصر الجداول `<table>` | **33** جدولاً |
| عناصر الأزرار `<button>` | **581** زراً |
| حقول الإدخال (`input/select/textarea`) | **677** حقلاً |
| مسارات `/api/*` الفريدة المستدعاة من الواجهة | **326** مساراً |
| بوابات `enforceSensitivePermission` في الخادم | **18** فحصاً (9 في `server.ts` + 9 في `server/routes/accountsRoutes.ts`) |
| أوضاع السحب في `SCRAPE_MODE_CATALOG` | **13** وضعاً (`src/engine/scraperLogic.ts:40–52`) |
| ملفات UI يتيمة (غير مستوردة) | **0** ملفات |

### 1.2 جدول الجرد التفصيلي لجميع ملفات `src/**/*.tsx` (60 ملفاً)
| # | ملف المصدر | الأسطر | المكونات المصدّرة | نوافذ | نماذج | جداول | أزرار | حقول | API | Breakpoints |
| ---: | --- | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 1 | `src/App.tsx` | 824 | `App` | 0 | 0 | 0 | 4 | 0 | 17 | lg/sm |
| 2 | `src/components/MobileBottomNav.tsx` | 59 | `MobileBottomNav` | 0 | 0 | 0 | 1 | 0 | 0 | lg |
| 3 | `src/components/SidebarNav.tsx` | 192 | `SidebarNav` | 2 | 0 | 0 | 4 | 0 | 0 | lg/md |
| 4 | `src/components/TopCommandBar.tsx` | 179 | `TopCommandBar` | 0 | 0 | 0 | 5 | 1 | 0 | lg/md/sm/xl |
| 5 | `src/components/modules/AccountVaultView.tsx` | 911 | `AccountVaultView` | 4 | 2 | 0 | 18 | 7 | 8 | lg/sm |
| 6 | `src/components/modules/AdderEngineView.tsx` | 439 | `AdderEngineView` | 0 | 0 | 0 | 6 | 7 | 3 | md/sm |
| 7 | `src/components/modules/AnalyticsView.tsx` | 392 | `AnalyticsView` | 0 | 0 | 1 | 4 | 4 | 0 | sm |
| 8 | `src/components/modules/AudienceLabView.tsx` | 839 | `AudienceLabView` | 0 | 0 | 0 | 12 | 15 | 7 | lg/sm |
| 9 | `src/components/modules/BatchJoinerPanel.tsx` | 313 | `BatchJoinerPanel` | 0 | 0 | 0 | 4 | 4 | 2 | lg/sm |
| 10 | `src/components/modules/CommandCenterView.tsx` | 557 | `CommandCenterView` | 0 | 0 | 0 | 9 | 1 | 0 | lg/md/sm |
| 11 | `src/components/modules/FingerprintsDbPanel.tsx` | 483 | `FingerprintsDbPanel` | 0 | 1 | 0 | 6 | 13 | 3 | lg/sm |
| 12 | `src/components/modules/GradualWarmingPanel.tsx` | 433 | `GradualWarmingPanel` | 0 | 0 | 0 | 7 | 4 | 3 | lg/sm |
| 13 | `src/components/modules/GrowthBoostView.tsx` | 851 | `GrowthBoostView` | 0 | 0 | 0 | 13 | 19 | 9 | sm |
| 14 | `src/components/modules/InfrastructureView.tsx` | 858 | `InfrastructureView` | 0 | 1 | 0 | 11 | 21 | 10 | lg/sm |
| 15 | `src/components/modules/OperatorAuthModal.tsx` | 319 | `OperatorAuthModal` | 2 | 2 | 0 | 6 | 6 | 3 | sm |
| 16 | `src/components/modules/OutreachInboxView.tsx` | 1087 | `OutreachInboxView` | 0 | 1 | 0 | 14 | 22 | 13 | lg/sm |
| 17 | `src/components/modules/PlatformView.tsx` | 178 | `PlatformView` | 0 | 0 | 0 | 2 | 0 | 1 | sm |
| 18 | `src/components/modules/ProxyPoolCheckerPanel.tsx` | 445 | `ProxyPoolCheckerPanel` | 0 | 0 | 1 | 4 | 4 | 3 | lg/sm |
| 19 | `src/components/modules/SmsRegistrationPanel.tsx` | 470 | `SmsRegistrationPanel` | 0 | 1 | 0 | 7 | 8 | 6 | lg/sm |
| 20 | `src/components/modules/SystemSettingsPanel.tsx` | 560 | `SystemSettingsPanel` | 0 | 1 | 0 | 5 | 16 | 3 | lg/sm |
| 21 | `src/components/modules/WarmerAndScraperView.tsx` | 1577 | `WarmerAndScraperView` | 0 | 0 | 0 | 23 | 32 | 10 | sm |
| 22 | `src/components/modules/accounts/AccountCardDrawer.tsx` | 1388 | `AccountCardDrawer` | 2 | 0 | 0 | 24 | 12 | 13 | sm |
| 23 | `src/components/modules/accounts/AccountConverterBotsPanel.tsx` | 1175 | `AccountConverterBotsPanel` | 0 | 5 | 0 | 12 | 31 | 8 | lg/md/sm |
| 24 | `src/components/modules/accounts/AccountImportModal.tsx` | 1093 | `AccountImportModal` | 2 | 0 | 0 | 10 | 21 | 12 | sm |
| 25 | `src/components/modules/accounts/AccountJanitorModal.tsx` | 391 | `AccountJanitorModal` | 1 | 0 | 1 | 9 | 6 | 4 | sm |
| 26 | `src/components/modules/accounts/AccountLogsSettingsPanel.tsx` | 935 | `AccountLogsSettingsPanel` | 0 | 1 | 1 | 6 | 23 | 3 | lg/md/sm |
| 27 | `src/components/modules/accounts/AccountProfileStudioPanel.tsx` | 1478 | `AccountProfileStudioPanel` | 0 | 2 | 1 | 14 | 32 | 16 | lg/sm |
| 28 | `src/components/modules/accounts/AccountSecurityCheckerPanel.tsx` | 1569 | `AccountSecurityCheckerPanel` | 0 | 3 | 3 | 19 | 27 | 19 | lg/sm |
| 29 | `src/components/modules/accounts/AccountsOverviewHeader.tsx` | 301 | `AccountsOverviewHeader` | 0 | 0 | 0 | 10 | 0 | 1 | lg/sm/xl |
| 30 | `src/components/modules/accounts/AccountsTableExplorer.tsx` | 1986 | `AccountsTableExplorer` | 2 | 2 | 1 | 62 | 27 | 14 | lg/sm |
| 31 | `src/components/modules/growth/AdderToolsPanels.tsx` | 400 | `DirectSmartInviteEphemeralPanel`, `FailedTargetsManagerPanel`, `AdderAnalyticsPanel` | 0 | 0 | 1 | 8 | 7 | 6 | md/sm |
| 32 | `src/components/modules/growth/GrowthDashboardPanel.tsx` | 301 | `GrowthDashboardPanel` | 0 | 0 | 1 | 5 | 0 | 1 | lg/sm |
| 33 | `src/components/modules/growth/GrowthDestinationsAndLinksPanel.tsx` | 484 | `GrowthDestinationsPanel`, `GrowthMethodsAndLinksPanel` | 1 | 2 | 0 | 14 | 23 | 16 | lg/md/sm |
| 34 | `src/components/modules/growth/GrowthDirectInvitePanel.tsx` | 608 | `GrowthDirectInvitePanel` | 0 | 0 | 2 | 5 | 19 | 4 | lg/sm |
| 35 | `src/components/modules/growth/GrowthJoinRequestsPanel.tsx` | 262 | `GrowthJoinRequestsPanel` | 0 | 1 | 0 | 10 | 12 | 7 | sm |
| 36 | `src/components/modules/growth/GrowthResultsAndCompliancePanel.tsx` | 613 | `GrowthResultsPanel`, `GrowthAccountsEligibilityPanel`, `GrowthOnboardingAndCompliancePanel`, `GrowthSettingsPanel` | 0 | 1 | 3 | 9 | 28 | 14 | lg/sm |
| 37 | `src/components/modules/growth/LiveCampaignMonitor.tsx` | 421 | `LiveCampaignMonitor` | 0 | 0 | 1 | 5 | 2 | 3 | sm |
| 38 | `src/components/modules/growth/RotationControlPanel.tsx` | 793 | `RotationControlPanel` | 0 | 0 | 1 | 13 | 6 | 8 | lg/sm |
| 39 | `src/components/modules/ops/AnalyticsOperationsPanel.tsx` | 420 | `AnalyticsOperationsPanel` | 0 | 0 | 2 | 5 | 2 | 5 | lg/sm |
| 40 | `src/components/modules/ops/BatchCreatorPanel.tsx` | 251 | `BatchCreatorPanel` | 0 | 1 | 1 | 2 | 5 | 1 | md |
| 41 | `src/components/modules/ops/DataQualityPipelinePanel.tsx` | 437 | `DataQualityPipelinePanel` | 0 | 3 | 1 | 8 | 11 | 9 | lg/sm |
| 42 | `src/components/modules/ops/GrowthHubExtensionsPanel.tsx` | 987 | `GrowthHubExtensionsPanel` | 1 | 6 | 0 | 28 | 34 | 22 | lg |
| 43 | `src/components/modules/ops/HealthPolicyPanel.tsx` | 220 | `HealthPolicyPanel` | 0 | 0 | 1 | 2 | 1 | 2 | lg/sm |
| 44 | `src/components/modules/ops/InboxCrmPipelinePanel.tsx` | 493 | `InboxCrmPipelinePanel` | 0 | 1 | 1 | 11 | 9 | 3 | md/sm/xl |
| 45 | `src/components/modules/ops/OutreachCrmExtensionsPanel.tsx` | 350 | `OutreachCrmExtensionsPanel` | 0 | 2 | 0 | 6 | 9 | 5 | lg |
| 46 | `src/components/modules/ops/PlatformIntegrationsPanel.tsx` | 634 | `PlatformIntegrationsPanel` | 0 | 2 | 0 | 10 | 14 | 9 | lg/sm |
| 47 | `src/components/modules/ops/ProxyHubExtensionsPanel.tsx` | 430 | `ProxyHubExtensionsPanel` | 0 | 2 | 1 | 8 | 10 | 6 | lg/sm |
| 48 | `src/components/modules/ops/WorkflowAndAlertsPanel.tsx` | 422 | `WorkflowAndAlertsPanel` | 0 | 2 | 0 | 11 | 8 | 6 | lg |
| 49 | `src/components/modules/platform/ApprovalsAndAuditPanel.tsx` | 339 | `ApprovalsAndAuditPanel` | 0 | 1 | 1 | 3 | 5 | 2 | sm |
| 50 | `src/components/modules/platform/PlatformRbacPanel.tsx` | 385 | `PlatformRbacPanel` | 0 | 1 | 0 | 2 | 7 | 2 | lg/sm |
| 51 | `src/components/modules/platform/PlatformUsersPanel.tsx` | 776 | `PlatformUsersPanel` | 0 | 4 | 0 | 11 | 13 | 10 | lg/sm/xl |
| 52 | `src/components/modules/platform/WorkspacesPanel.tsx` | 284 | `WorkspacesPanel` | 0 | 1 | 0 | 4 | 4 | 2 | lg/sm |
| 53 | `src/components/modules/scraper/ScraperCleanerAndExportsPanel.tsx` | 645 | `ScraperCleanerAndExportsPanel` | 0 | 0 | 2 | 13 | 10 | 3 | lg/sm |
| 54 | `src/components/modules/scraper/ScraperDashboardPanel.tsx` | 282 | `ScraperDashboardPanel` | 0 | 0 | 1 | 7 | 0 | 1 | lg |
| 55 | `src/components/modules/scraper/ScraperDatabasesPanel.tsx` | 411 | `ScraperDatabasesPanel` | 2 | 0 | 2 | 13 | 17 | 9 | lg/sm |
| 56 | `src/components/modules/scraper/ScraperImportExportPanel.tsx` | 355 | `ScraperImportExportPanel` | 0 | 0 | 1 | 4 | 12 | 3 | lg/sm |
| 57 | `src/components/modules/scraper/ScraperJobBuilderWizard.tsx` | 964 | `ScraperJobBuilderWizard` | 0 | 0 | 0 | 15 | 23 | 5 | lg/sm |
| 58 | `src/components/modules/scraper/ScraperJobsQueuePanel.tsx` | 350 | `ScraperJobsQueuePanel` | 2 | 0 | 0 | 14 | 6 | 6 | sm |
| 59 | `src/components/modules/scraper/ScraperTargetsAndSettingsPanels.tsx` | 297 | `ScraperRecipientTargetsPanel`, `ScraperSettingsPanel` | 0 | 0 | 1 | 4 | 17 | 6 | sm |
| 60 | `src/main.tsx` | 6 | — | 0 | 0 | 0 | 0 | 0 | 0 | ثابت |

---

## 2. خريطة التنقل الكاملة (Complete Navigation Map)

### 2.1 آلية التوجيه (State-Based Internal Routing)
- لا يستخدم التطبيق `react-router` أو مسارات URL؛ التنقل يعتمد على حالتين في `src/App.tsx:123–124`:
  - `activeModule: AkModuleId` (القيمة الافتراضية: `'campaign_orchestrator'`)
  - `activeSubModule: string` (القيمة الافتراضية: `'overview'`)
- دالة التوحيد والتحويل من المسارات التراثية: `resolveModuleSelection(moduleId, subModuleId)` في `src/data/navigation.ts:270–315`.
- **ما يُحفظ عند تحديث الصفحة (Refresh):** `workspaceId` فقط داخل `localStorage['ak_telehup_workspace_id']` (`src/lib/apiClient.ts:1`).
- **ما يُفقد عند تحديث الصفحة:** المسار النشط (يعود إلى `12.1`) وتوكن الجلسة (`inMemorySessionToken` مخزن في الذاكرة فقط بأمان داخل `src/lib/apiClient.ts:3`).

### 2.2 مخطط التنقل الشامل (Mermaid)
```mermaid
flowchart LR
  Boot["فتح /"] --> Load["جاري تحميل قاعدة البيانات..."]
  Load --> Gate{"requireAuth && !authenticated؟"}
  Gate -- "نعم" --> AuthLock["شاشة قفل + OperatorAuthModal"]
  AuthLock -- "دخول صحيح" --> Shell
  Gate -- "لا" --> Shell["الهيكل العام: SidebarNav + TopCommandBar + Main + MobileBottomNav"]

  Shell --> M12["12. منسّق الحملات (12.1 افتراضياً)"]
  Shell --> M1["1. مركز الحسابات (1.1–1.8)"]
  Shell --> M2["2. البروكسيات والشبكة (2.1)"]
  Shell --> M3["3. التسخين (3.1–3.3)"]
  Shell --> M4["4. الصحة والحماية (4.1–4.3)"]
  Shell --> M5["5. محرك السحب (5.0–5.9)"]
  Shell --> M6["6. مختبر الجمهور (6.1–6.4)"]
  Shell --> M7["7. النمو والدعوة (7.0–7.9)"]
  Shell --> M8["8. حملات المراسلة (8.1–8.2)"]
  Shell --> M9["9. النشر المجدول (9.1–9.2)"]
  Shell --> M10["10. التفاعل والاستطلاعات (10.1)"]
  Shell --> M11["11. أدوات الإنشاء والتحويل (11.1–11.3)"]
  Shell --> M13["13. صندوق الوارد الموحد (13.1)"]
  Shell --> M14["14. التحليلات والتقارير (14.1–14.3)"]
  Shell --> M15["15. إدارة المنصة والنظام (15.1–15.6)"]

  M5 -.->|"onHandoffToModule('adder')"| M7
  M5 -.->|"onHandoffToModule('messaging')"| M8
  M6 -.->|"stagedLeadIds -> adder"| M7
  M6 -.->|"stagedLeadIds -> outreach"| M8
  M7 -.->|"onGoToVault"| M1
  M11 -.->|"onGoToVault"| M1
  M12 -.->|"onGoToVault"| M1
```

### 2.3 جدول تحويل المسارات التراثية (`LEGACY_MAP` — `src/data/navigation.ts:262–307`)
| المسار التراثي (`moduleId`) | القسم الفرعي (`subModuleId`) | الوجهة الفعلية (`AkModuleId / subId`) |
| --- | --- | --- |
| `command` | `health-map` | `health_protection / health-map` (4.2) |
| `command` | غير ذلك | `campaign_orchestrator / overview` (12.1) |
| `vault` | `spambot` | `health_protection / spambot` (4.1) |
| `vault` | غير ذلك | `accounts_hub / sessions` (1.1) |
| `outreach` | `unified-inbox` | `inbox / unified-inbox` (13.1) |
| `outreach` | غير ذلك | `messaging / dm-campaigns` (8.1) |
| `growth` | `poll-voter` | `engagement / poll-voter` (10.1) |
| `growth` | `auto-join-leave` | `adder / auto-join-leave` (7.9) |
| `growth` | غير ذلك | `publishing / views-reactions` (9.2) |
| `infrastructure` | `proxies` | `proxies_hub / proxies` (2.1) |
| `infrastructure` | `blacklist` | `health_protection / blacklist` (4.3) |
| `infrastructure` | `scheduler` | `publishing / scheduler` (9.1) |
| `infrastructure` | غير ذلك | `platform / system-settings` (15.6) |

### 2.4 تبادل البيانات بين الشاشات (Cross-Module Handoffs)
1. **`5.7 طابور تنفيذ المهام` → `7.1` أو `8.1`:** عبر `onHandoffToModule('adder' | 'messaging')` من `ScraperJobsQueuePanel` → `WarmerAndScraperView` → `App.tsx:677–683`.
2. **`6.1–6.4 مختبر الجمهور` → `7.1` أو `8.1`:** يضبط `stagedLeadIds` في `App.tsx:132` ثم ينتقل عبر `onLaunchCampaign(ids, target)`.
3. **أزرار «الذهاب لخزينة الحسابات» (`onGoToVault`):** موجودة في `12.1` (`accounts_hub/sessions`), `7.1` (`accounts_hub/sessions`), `11.3` (`accounts_hub/sessions`), `5.1` (`accounts_hub/sessions`), و`GrowthBoostView` (`accounts_hub/converter`).
4. **شريط `9.1 جدولة المنشورات`:** تبديل داخلي عبر حالة `publishingSchedulerTab` (`'posts' | 'hours'`) في `src/App.tsx:133, 721–751`.

---

## 3. رسومات الهيكل العام للتطبيق (Global Application Shell Wireframes)

**المصادر:** `src/main.tsx`, `src/App.tsx`, `src/components/SidebarNav.tsx`, `src/components/TopCommandBar.tsx`, `src/components/MobileBottomNav.tsx`.

### 3.1 Desktop (`>= 1024px / lg:`, مع `xl:` لإظهار Telemetry إضافية)
```text
+-------------------------------+--------------------------------------------------------------------+
| [SidebarNav - w-72 sticky     | [TopCommandBar - sticky top-0 z-30 h-16 bg-white/95 backdrop-blur] |
|  h-screen border-e]           |  اليمين: [عنوان الوحدة] / [عنوان القسم الفرعي]                     |
|  * [Icon] Ak-TeleHup          |          [وضع الاستعداد | المهام قيد التشغيل | وضع الإيقاف الطارئ] |
|  ---------------------------  |          · DC1-DC5: --ms                                           |
|  1. مركز الحسابات        [v]  |  اليسار: [Building2 select: مساحة العمل (N)] [UserCheck المشغّل]  |
|    1.1 نظرة عامة والجلسات     |          (xl+): Ping --ms · الخيوط X/Y · الذاكرة ZMB               |
|    1.2 الهوية والخصوصية       |          [آمن | متوازن | سريع]                                     |
|    ...                        |          [إيقاف طارئ شامل (disabled إن 0 مهام) / استئناف العمليات] |
|  15. إدارة المنصة        [>]  +--------------------------------------------------------------------+
|                               | [<main> max-w-7xl mx-auto p-8 pb-10]                               |
|                               |  (إن وجد actionError): [role="alert" نص الخطأ ............. [إغلاق]]|
|                               |  ┌──────────────────────────────────────────────────────────────┐  |
|                               |  │                الشاشة / الوحدة النشطة                        │  |
|                               |  └──────────────────────────────────────────────────────────────┘  |
+-------------------------------+--------------------------------------------------------------------+
```

### 3.2 Tablet (`768px – 1023px / md:`)
```text
+------------------------------------------------------------------------+
| [=] [الوحدة] / [القسم]        [مساحة العمل] [المشغّل] [آمن|متوازن|سريع] [إيقاف] | <- h-14
+------------------------------------------------------------------------+
|                    <main> p-6 pb-20 (عرض كامل بدون Sidebar)            |
|  (ملاحظة: يختفي Telemetry X/Y والذاكرة لأنها xl: فقط)                  |
+------------------------------------------------------------------------+
| [المنسّق]    [الحسابات]    [الجمع]    [النمو]    [الوحدات (يفتح Drawer)]| <- MobileBottomNav h-14
+------------------------------------------------------------------------+
```

### 3.3 Mobile (`< 768px`)
```text
+----------------------------------------------------+
| [=] [الوحدة فقط]            [مساحة العمل] [إيقاف]  | <- h-14 (يختفي /القسم، المشغّل، ومبدل الوضع)
+----------------------------------------------------+
|              <main> p-4 pb-20 (عمود واحد)           |
|  (عند فتح [=] أو [الوحدات]: ينزلق SidebarNav Drawer |
|   ويظهر في أعلاه مبدل [آمن | متوازن | سريع]!)       |
+----------------------------------------------------+
| [المنسّق] [الحسابات] [الجمع] [النمو] [الوحدات]      | <- fixed bottom-0 h-14
+----------------------------------------------------+
```

### 3.4 حالات الغلاف العام (`src/App.tsx:627–659`)
| الحالة | شرط الظهور | ما يُعرض في `<main>` |
| --- | --- | --- |
| **التحميل الأولي** | `loading === true` | بطاقة بيضاء: `جاري تحميل قاعدة البيانات...` |
| **القفل الإلزامي** | `operatorContext?.authRequired && !authenticated` | بطاقة: `بوابة الدخول الإلزامية مفعّلة على هذه المنصة` + زر `فتح نافذة تسجيل الدخول` (يفتح `OperatorAuthModal` بدون زر `[X]`) |
| **خطأ التحميل الأولي** | `loadError !== ''` | شريط أحمر `bg-rose-50` يعرض `loadError` |
| **خطأ إجراء حي** | `actionError !== ''` | شريط `role="alert"` أعلى المحتوى مع نص الخطأ + زر `إغلاق` |
| **البث الحي SSE + Polling** | يعمل دائماً بعد الإقلاع | `EventSource('/api/events')` (debounce `300ms` لـ `state_updated`) + `telemetry` كل `15s` + `fastPoll` كل `4s` عند `runningTasksCount > 0` |

---

## 4. Wireframe مستقل لكل شاشة وقسم فرعي (15 وحدة / 60 شاشة)

---

### 4.1 الوحدة 1: مركز الحسابات المتكامل (`accounts_hub`)
**المكون الأب:** `src/components/modules/AccountVaultView.tsx` (911 سطراً)

#### 4.1.1 نظرة عامة والجلسات (`1.1 sessions`) — ✅
**الملفات:** `AccountVaultView.tsx`, `AccountsOverviewHeader.tsx`, `AccountsTableExplorer.tsx`, `AccountImportModal.tsx`, `AccountCardDrawer.tsx`, `AccountJanitorModal.tsx`.
```text
+---------------------------------------------------------------------------------+
| مركز الحسابات (AccountsOverviewHeader) [+ إضافة/استيراد v] [منظّف] [فحص] [تحديث]|
+---------------------------------------------------------------------------------+
| [8 بطاقات عدادات - grid-cols-2 sm:grid-cols-4 xl:grid-cols-8]:                  |
| [نشط] [قيد التنفيذ] [تسخين] [حجر] [PeerFlood] [مجمّد] [غير صالح] [إعادة توثيق]  |
+---------------------------------------------------------------------------------+
| [شريط تصفية الأدوار السريع]: [الكل][أساسي][عامل][احتياطي][سحب][إضافة][معلق]... |
+---------------------------------------------------------------------------------+
| [مجلدات/إنشاء مجلد] [مجمع] [بحث...] [ترتيب] [تصفية متقدمة] [الأعمدة] [عروض محفوظة]|
+---------------------------------------------------------------------------------+
| (يظهر عند تحديد صفوف): شريط الإجراءات الجماعية                                 |
| [المحدد: N] [تعيين بروكسي] [تعيين مجمع] [قائمة إجراءات v: مجلد/وسوم/دور/2FA/    |
|  فحص موحد/إعادة توثيق/تصدير 🔒/حذف 🔒]                                          |
+---------------------------------------------------------------------------------+
| [✓] | الحساب والهاتف | الحالة | الثقة/المخاطرة | البروكسي | المجمع والمجلد |     |
|     | الوسوم | الدور | انضم للوحة | آخر تعديل ملف | الوحدة الحالية | Premium |   |
|     | إجراءات سريعة (بطاقة/تصدير/جهات اتصال/SpamBot/حذف)                        |
+---------------------------------------------------------------------------------+
```

#### 4.1.2 الهوية والخصوصية (`1.2 profile-studio`) — ✅
**الملف:** `src/components/modules/accounts/AccountProfileStudioPanel.tsx` (1478 سطراً).
```text
+---------------------------------------------------------------------------------+
| استوديو الهوية والخصوصية                    [نطاق: حساب واحد | دفعة محددة]       |
+---------------------------------------------------------------------------------+
| [الاسم الأول / الأخير] [اليوزرنيم @] [النبذة] [@my_channel] [تاريخ الميلاد]     |
| [توليد صورة PNG (Canvas)] [توليد بالذكاء الاصطناعي (جنس/لغة)] [رفع صورة]        |
| [معاينة جدول التعديلات: الحساب | الاسم | المعرف | النبذة]                       |
| [تأخير بين الحسابات (ثانية)]  [تنفيذ المسودة المعتمدة إلى تيليغرام (SSE)]       |
+---------------------------------------------------------------------------------+
| [قوائم الأسماء / قوالب النبذ / الشخصيات (حفظ / حذف)]                            |
+---------------------------------------------------------------------------------+
| [مصفوفة الخصوصية الـ6]: الهاتف | آخر ظهور | الصورة | الدعوات | إعادة التوجيه | المكالمات |
+---------------------------------------------------------------------------------+
| [سجل تاريخ تعديلات البروفايل + زر تراجع Rollback لكل تعديل]                     |
+---------------------------------------------------------------------------------+
```

#### 4.1.3 الفاحص الموحد والأمان 2FA (`1.3 security-checker`) — ✅
**الملف:** `src/components/modules/accounts/AccountSecurityCheckerPanel.tsx` (1569 سطراً).
- يحتوي **3 أقسام عبر مبدّل علوي** (`section: 'checker' | 'security' | 'pools_roles'`):
```text
+---------------------------------------------------------------------------------+
| [تبويب: الفاحص الموحد والروابط والأرقام] [الأمان وخزينة 2FA] [المجمعات والأدوار] |
+---------------------------------------------------------------------------------+
| (checker): 4 بطاقات صحة [90-100] [70-89] [50-69] [<50] + نطاق الفحص + بدء الفحص |
|   جدول النتائج: الحساب | النتيجة | Premium | 2FA | المحادثات/القنوات | SpamBot  |
|   [إرسال <70% للتسخين الجماعي] [تصدير CSV] [فاحص الروابط] [فاحص وجود الأرقام]   |
+---------------------------------------------------------------------------------+
| (security): نموذج 2FA جماعي (set/change/remove/recovery_email) + استرداد بريد   |
|   [استبدال البروكسي المعطوب] [تدقيق الجلسات الغريبة] [إظهار كلمة 2FA 🔒]        |
|   جدول 2FA: الحساب | حالة 2FA | آخر تغيير | بريد الاسترداد | ملاحظة الحماية     |
+---------------------------------------------------------------------------------+
| (pools_roles): إنشاء مجمع (اسم/لون/وصف/وسم) + تطبيق دور + مصفوفة الأهلية       |
|   جدول الأدوار والمجمعات + [حفظ مصفوفة الأهلية]                                 |
+---------------------------------------------------------------------------------+
```

#### 4.1.4 المحوّل والبوتات (`1.4 converter`) — ✅ (يُعاد استخدامه في `11.2`)
**الملف:** `src/components/modules/accounts/AccountConverterBotsPanel.tsx` (1175 سطراً).
```text
+---------------------------------------------------------------------------------+
| [1. تصدير الحزم 🔒]: String Sessions (.txt) / ZIP + كلمة مرور اختيارية          |
| [2. تحويل صيغة جلسة]: المصدر (Telethon/Pyrogram/GramJS) -> الهدف (JSON/...)     |
| [3. تعديلات جماعية]: سقوف الإضافة/DM/الانضمام + الدور + المجمع + المجلد        |
| [4. النسخ الاحتياطي المشفر 🔒]: تشفير وتنزيل / فك التشفير واستعادة              |
| [5. ربط بوتات Bot API]: حقل توكن BotFather + [تحقق وربط] + قائمة البوتات [حذف] |
+---------------------------------------------------------------------------------+
```

#### 4.1.5 مفاتيح API (`1.5 api-gen`) — ✅ 🔒
**الملف:** `src/components/modules/AccountVaultView.tsx:414+`
```text
+---------------------------------------------------------------------------------+
| إضافة مفاتيح my.telegram.org الفعلية                                            |
| [API ID (24891032)] [API Hash (32-char)] [App Title (MyTelegramApp)] [بروكسي]   |
| [حفظ مفتاح API 🔒 manage_api_keys]                                              |
+---------------------------------------------------------------------------------+
| [بطاقات/قائمة المفاتيح المحفوظة: App Title | API ID | البروكسي المربوط | حذف 🔒]|
+---------------------------------------------------------------------------------+
```

#### 4.1.6 بصمات الأجهزة (`1.6 fingerprints`) — ✅
**الملف:** `src/components/modules/FingerprintsDbPanel.tsx` (483 سطراً).
```text
+---------------------------------------------------------------------------------+
| بصمات الأجهزة                    [استيراد حزمة 100 جهاز رائد] [تصدير JSON]      |
+---------------------------------------------------------------------------------+
| [الكل (N)] [Android] [iOS] [macOS] [Desktop] [Web]     [بحث موديل/نظام/...]     |
+---------------------------------------------------------------------------------+
| [حاوية max-h-[540px] - grid-cols-1 sm:grid-cols-2 lg:grid-cols-4]:              |
| [بطاقة بصمة: الاسم | المنصة | deviceModel | systemVersion | appVersion | حذف]   |
+---------------------------------------------------------------------------------+
| [نموذج إضافة بصمة مخصصة - تعبئة افتراضية ذكية حسب المنصة]                       |
+---------------------------------------------------------------------------------+
```

#### 4.1.7 التسجيل عبر SMS (`1.7 sms-reg`) — ✅ (التنفيذ الحي يعتمد على مفتاح مزود خارجي ❓)
**الملف:** `src/components/modules/SmsRegistrationPanel.tsx` (470 سطراً).
```text
+---------------------------------------------------------------------------------+
| [اختيار مزود: sms-activate / 5sim / vak-sms] [مفتاح API] [حفظ] [فحص الرصيد]     |
| [نموذج استئجار رقم: الدولة | المشغل | البصمة | كلمة 2FA] [استئجار وبدء التسجيل] |
| [قائمة مهام التسجيل: الرقم | الحالة | الكود | أزرار: استعلام الكود / إلغاء]    |
+---------------------------------------------------------------------------------+
```

#### 4.1.8 السجلات والإعدادات (`1.8 account-logs`) — ✅
**الملف:** `src/components/modules/accounts/AccountLogsSettingsPanel.tsx` (935 سطراً).
- **4 تبويبات فرعية** (`subTab: 'logs' | 'dictionary' | 'reports' | 'settings'`):
```text
+---------------------------------------------------------------------------------+
| [سجل نشاط الحسابات] [قاموس رموز الأخطاء] [منشئ التقارير] [إعدادات قسم الحسابات]|
+---------------------------------------------------------------------------------+
| (logs): بحث + تصفية الخطورة + [تصدير السجل CSV] + قائمة/بطاقات السجلات         |
| (dictionary): بحث عن FLOOD_WAIT / PEER_FLOOD / USER_PRIVACY... وشرح المعالجة   |
| (reports): بطاقات إجماليات الحسابات والبروكسيات والأخطاء                        |
| (settings): السقوف الافتراضية + عتبات المخاطرة + جدول صلاحيات الأدوار + [حفظ]  |
+---------------------------------------------------------------------------------+
```

---

### 4.2 الوحدة 2: البروكسيات والشبكة (`proxies_hub`)
#### 4.2.1 مجمع البروكسيات والفحص (`2.1 proxies`) — ✅
**الملفات:** `InfrastructureView.tsx`, `ProxyPoolCheckerPanel.tsx`, `ops/ProxyHubExtensionsPanel.tsx`.
```text
+---------------------------------------------------------------------------------+
| [1. نموذج إضافة بروكسي: SOCKS5/HTTP/MTProto | host | port | user/pass | secret] |
| [2. استيراد جماعي نصي للبروكسيات]                                               |
| [3. قائمة البروكسيات + زر فحص جميع البروكسيات + حذف]                            |
| [4. ProxyPoolCheckerPanel]: لصق/رفع TXT + كشف Static/Rotating + جدول النتائج    |
|     (البروكسي | النمط | Exit IPs | تغير IP | الكمون | النتيجة) + [تصدير الفريدة🔒]|
| [5. ProxyHubExtensionsPanel]: التوزيع الذكي + مجمعات وقواعد التدوير + المزودون  |
|     وتنبيهات الانتهاء + جدول سجل تاريخ فحص البروكسيات                           |
+---------------------------------------------------------------------------------+
```

---

### 4.3 الوحدة 3: مختبر الجاهزية والتسخين (`warmer`)
**الملفات:** `WarmerAndScraperView.tsx`, `GradualWarmingPanel.tsx`.

- **3.1 التسخين التدريجي والتصفح (`auto-browse`) — ✅:**
```text
+---------------------------------------------------------------------------------+
| [GradualWarmingPanel]: اختيار الحساب + مدة الخطة (7/14/21/30 يوم) + [إنشاء خطة] |
|   بطاقات الخطط النشطة (شريط التقدم % | اليوم الحالي | [تنفيذ خطوة] | [حذف])    |
| [إعدادات التسخين التلقائي]: تفعيل، فاصل زمني، قنوات، إيموجي، تفعيل محادثة P2P AI |
| [التسخين المحسّن]: اختيار الشدة (light / medium / high) + تشغيل                 |
+---------------------------------------------------------------------------------+
```
- **3.2 محادثات الشبكة الداخلية (`mesh-chat`) — ✅:** اختيار حسابات متبادلة + تشغيل جولة فردية أو دفعة (`gemini-4-hydrogen` مع fallback محلي).
- **3.3 تدوير الهوية والملفات (`identity`) — ✅:** حقول الاسم/البايو/الصورة + عرض تفصيل درجة الثقة + تنفيذ.

---

### 4.4 الوحدة 4: الصحة والحماية (`health_protection`)
- **4.1 فحص SpamBot والاستئناف (`spambot`) — `AccountVaultView.tsx:550+` — ✅:** اختيار حساب + زر فحص `@SpamBot` الفعلي + عرض الرد وتصنيفه + تقديم التماس (`Appeal`).
- **4.2 خريطة صحة الحسابات (`health-map`) — `CommandCenterView.tsx` + `HealthPolicyPanel.tsx` — ✅:** شبكة الحالات التسع + فك الحجر + جدول سياسات الصحة (`الحساب | الدرجة | قاطع الدائرة | النطاق والأهلية | الميزانية المتناسبة`) وأوزان الخصم وعتبة إعادة التسخين.
- **4.3 القائمة السوداء (`blacklist`) — `InfrastructureView.tsx` — ⚠️:** إضافة فردية/جماعية + تصفية حسب `scope` + حذف. *(ملاحظة معمارية: جدولا `blacklist` و`suppression_entries` متزامنان لكن غير مدمجين فيزيائياً).*

---

### 4.5 الوحدة 5: محرك السحب والاكتشاف (`scraper`)
**المكون المجمع:** `WarmerAndScraperView.tsx` مع 7 مكونات متخصصة تحت `src/components/modules/scraper/` + `BatchJoinerPanel.tsx`.

#### 5.0 لوحة البيانات والمؤشرات (`dashboard` — `ScraperDashboardPanel.tsx`) — ✅
```text
+---------------------------------------------------------------------------------+
| [4 بطاقات KPI - lg:grid-cols-4]: إجمالي السجلات | مهام نشطة | نجاح | مكرر/مستبعد|
+---------------------------------------------------------------------------------+
| [توزيع المصادر (أعلى 8 مصادر)]      |      [استهلاك الحصص وحدود التوازي]        |
+---------------------------------------------------------------------------------+
| [جدول المهام الأخيرة: المهمة | الوضع | الحالة | المجموع | مستبعد/مكرر | أخطاء]  |
| [أزرار اختصار: مهمة جديدة (5.1) | الطابور (5.7) | القواعد (5.6) | المنظّف (5.8)]|
+---------------------------------------------------------------------------------+
```

#### 5.1 منشئ مهمة الجمع — 6 خطوات (`members-chat` — `ScraperJobBuilderWizard.tsx`) — ⚠️
```text
+---------------------------------------------------------------------------------+
| [1. المصدر] > [2. الفترة] > [3. الكمية] > [4. الفلاتر] > [5. الحسابات] > [6. الحفظ]|
+---------------------------------------------------------------------------------+
| الخطوة 1: بطاقات أوضاع السحب الـ 13 (SCRAPE_MODE_CATALOG تشمل repliers_forwarders)|
|           [انضمام تلقائي] [مغادرة تلقائية] [فحص مسبق للروابط]                   |
|           textarea الروابط + (قائمة نتائج الفحص المسبق إن وجدت) + كلمة مفتاحية |
|           + (حقل إيموجي التفاعل في وضع channel_reactions)                       |
| الخطوة 2: آخر 72س | 7 أيام | 30 يوماً | كامل الفترة + عمق المسح (scanDepthPosts)|
| الخطوة 3: الحد الأقصى + outputMode + sortOrder                                  |
| الخطوة 4: 8 فلاتر اختيار + كلمات محظورة + حفظ/تطبيق/تشغيل فوري/حذف قوالب Presets|
| الخطوة 5: اختيار الحسابات المتصلة + رابط "ربط حساب في الخزينة"                  |
| الخطوة 6: اسم المهمة + قاعدة الهدف (جديدة/حالية) + وسوم + صيغة + [Dry-Run | تشغيل]|
+---------------------------------------------------------------------------------+
```
*(فجوات فعلية: لا يوجد زر «إزالة غير الصالحة» بعد الفحص المسبق، ولا معاينة عدادات التفاعل لكل رمز إيموجي قبل السحب).*

#### 5.2 الاكتشاف ومجموعات الأهداف (`group-finder` — `ScraperTargetsAndSettingsPanels.tsx`) — ✅
بحث اكتشاف القنوات + جدول `مجموعات المستلمين والأهداف القابلة للنشر` (`العنوان | المعرف | النوع | المشتركين | المجموعة`) + مزامنة.

#### 5.3 الاستيراد والتصدير (`geo-radar` — `ScraperImportExportPanel.tsx`) — ✅
رفع ملف `XLSX/CSV` + ربط الأعمدة ديناميكياً (معرف، هاتف، ID، الاسم، البايو، المصدر، الوسوم، ملاحظات) + جدول معاينة ديناميكي + حفظ في قاعدة مسماة.

#### 5.4 أرشفة المنشورات والوسائط (`media-archive` — `WarmerAndScraperView.tsx`) — ✅
نموذج استخراج وأرشفة منشورات قناة/مجموعة وتحليلها.

#### 5.5 الانضمام الدُفعي (`batch-join` — `BatchJoinerPanel.tsx`) — ✅
textarea للأهداف (حتى 25 افتراضياً)، اختيار الحساب والمهلة، تشغيل، وعرض نتائج كل رابط.

#### 5.6 قواعد البيانات والشرائح (`databases` — `ScraperDatabasesPanel.tsx`) — ✅
نماذج إنشاء/دمج/طرح/تقسيم القواعد + جدول القواعد المسماة (`اختيار | الاسم | السجلات | أرقام موثقة | معدل الرد/البلاغ | الأساس القانوني | إجراءات`) + جدول أحدث 20 سجل (`الاسم | اليوزر | الهاتف | الدور | الوسوم | تعديل`) + **2 Modal** (موثقان في 5.11 و5.12).

#### 5.7 طابور تنفيذ المهام (`jobs` — `ScraperJobsQueuePanel.tsx`) — ✅
بطاقات المهام الحية بأزرار إيقاف/استئناف/إلغاء/إعادة محاولة/حذف/تعديل الفلاتر/ملخص النتيجة + **2 Modal** (موثقان في 5.13 و5.14).

#### 5.8 المنظّف والصادرات (`cleaner-exports` — `ScraperCleanerAndExportsPanel.tsx`) — ✅
3 تبويبات (`cleaner | merger | exports`): منظّف CSV بـ 10 فلاتر + معاينة جدول (`الاسم | المعرف | الهاتف | آخر ظهور | البايو`) | دمج عدة ملفات CSV + تنظيف | مدير الصادرات وZIP (ترتيب `newest/largest/name` + تحديد متعدد وتنزيل عبر `JSZip`).

#### 5.9 إعدادات السحب وجودة البيانات (`settings` — `ScraperTargetsAndSettingsPanels.tsx`) — ✅
نموذج `scraper_settings` (الافتراضيات، التوازي، الفاصل، مزود فحص الهواتف ومفتاحه).

---

### 4.6 الوحدة 6: مختبر البيانات والجمهور (`audience`)
**الملفات:** `AudienceLabView.tsx` (839 سطراً), `ops/DataQualityPipelinePanel.tsx` (437 سطراً).
- **6.1 مدير القوائم (`list-manager`) — ✅:** استيراد CSV، إزالة التكرار، إثراء البايو، حذف، وتمرير المحددين (`onLaunchCampaign`) إلى `7.1` أو `8.1`.
- **6.2 الفلاتر الـ 12 الذكية (`filters`) — ✅:** شبكة فلاتر `lg:grid-cols-5` + `DataQualityPipelinePanel` (خط التنظيف والتراجع `undo`، الشرائح الديناميكية، جدول جودة المصادر، سجل المحو `right_to_erasure_log`).
- **6.3 التقييم بالذكاء الاصطناعي (`ai-scoring`) — ✅ (يتطلب `GEMINI_API_KEY`):** تشغيل التقييم عبر Gemini وعرض درجة الجودة واللغة.
- **6.4 فاحص أرقام الهواتف (`phone-checker`) — ✅:** فحص وجود الأرقام على تيليغرام وحفظ النتائج.

---

### 4.7 الوحدة 7: النمو والدعوة والإضافة (`adder`)
**الملفات:** `AdderEngineView.tsx`, `GrowthBoostView.tsx`, وجميع الملفات الـ 8 تحت `src/components/modules/growth/`.

- **7.0 لوحة النمو والتنبيهات (`dashboard` — `GrowthDashboardPanel.tsx`) — ✅:** 6 بطاقات عدادات + جدول الوجهات (`الوجهة | النوع | الأعضاء | نمو يومي/7 أيام | السعة المتبقية | الحالة`) + أزرار اختصار.
- **7.1 الدعوة المباشرة والوتيرة (`campaign-builder`):**
  1. `GrowthDirectInvitePanel.tsx` — ✅: اختيار الطريقة والوجهة، 10 خيارات أمان، **جدول نقاط التوزيع بالأوزان الـ5** (`الحساب | النقاط | صحة 30% | حصة 25% | عمر 20% | راحة 15% | عضوية 10% | المخصص`)، **جدول شريحة العمر والسقف الحاكم** (`Ramp-Up vs اليدوي`)، معاينة Dry-Run وإطلاق.
  2. `LiveCampaignMonitor.tsx` — ⚠️: عدادات + شريط تحكم لكل مهمة (`إيقاف/استئناف`, `تخطي الهدف`, `تبديل الحساب الآن`, `select السرعة 0.5×–3.0×`, `حذف`) + جدول سجل التدقيق الحي عبر SSE. *(فجوات: لا توجد أزرار `+30%/-30%` فورية، ولا تعديل الحدود أثناء التشغيل، ولا شاشة استراحة الموجات مع «تخطي»، ولا تبويب مستقل لإدارة `campaign_checkpoints`!).*
  3. `AdderToolsPanels.tsx` — ✅: الدعوة الذكية المباشرة المؤقتة + مدير الأهداف الفاشلة وإعادة المحاولة مع جدول (`الهدف | الوجهة | الحساب السابق | رمز الخطأ | السبب`).
- **7.2 خوارزميات التدوير والأهلية (`rotation` — `RotationControlPanel.tsx` + `LiveCampaignMonitor.tsx`) — ⚠️:**
```text
+---------------------------------------------------------------------------------+
| [دورة الراحة الشرطية Duty Cycle 30% + تنزيل/تعديل النسبة + تحذير < 4 حسابات]   |
| [العد التنازلي للتصفير اليومي + اختيار المنطقة الزمنية + زر "تصفير الكل"]       |
+---------------------------------------------------------------------------------+
| [بروفايلات التدوير والتوقيت الـ5]: stealth | normal | fast | burst | random_human|
+---------------------------------------------------------------------------------+
| [فرز الطابور] + جدول Drag & Drop:                                               |
| # | الحساب | الصحة | المستخدم/السقف الموحد | الحالة | [↑][↓][تقديم][تخطٍ]       |
|   |        |       |                      |        | [إيقاف/استئناف][استبعاد][↺]|
+---------------------------------------------------------------------------------+
| [قواعد الاستبعاد الـ7 (Checkboxes)]   |   [الحسابات المستبعدة + زر "إعادة دمج"] |
+---------------------------------------------------------------------------------+
| [تحليلات التدوير (E10) + مراقب التوقف الصامت (E6)] | [إشعارات E11 >= 60ث (6)]   |
+---------------------------------------------------------------------------------+
```
*(فجوات فعلية: لا يوجد زر «خلط» Shuffle، لا حقل «إيقاف X دقيقة» لكل صف، لا هستوجرام مرئي لتوزيع التوقيت، زر تصفير واحد شامل «تصفير الكل» + زر فردي لكل صف بدلاً من 3 أزرار متخصصة).*
- **7.3 إدارة الوجهات والسعة (`destinations` — `GrowthDestinationsPanel`) — ✅:** إضافة وجهة، فحص حي، تنظيف رسائل الخدمة، سعة يومية، وتدوير تلقائي.
- **7.4 طرق النمو والروابط وQR (`methods` — `GrowthMethodsAndLinksPanel`) — ✅:** منتقي طرق النمو الـ12 + روابط الدعوة + برامج الإحالة والترويج المتبادل + **Modal عرض QR** (5.9).
- **7.5 طلبات الانضمام والفرز (`join-requests` — `GrowthJoinRequestsPanel.tsx`) — ✅:** 5 قواعد فرز آلية + نموذج إضافة طلب + موافقة/رفض فردي وجماعي وحي + تصدير CSV.
- **7.6 النتائج والاحتفاظ والتدقيق (`results` — `GrowthResultsPanel` + `AdderAnalyticsPanel`) — ✅:** رسم بياني دائري SVG + جدول النتائج وتتبع Day1/Day7 + تحليلات مع `window.print()` وتصدير CSV + سجل التدقيق.
- **7.7 استقبال الأعضاء والامتثال (`onboarding` — `GrowthAccountsEligibilityPanel` + `GrowthOnboardingAndCompliancePanel`) — ✅:** جدول أهلية الحسابات + إعدادات الترحيب والقواعد والكابتشا وحارس القاصرين + جدول القائمة السوداء/المنع.
- **7.8 إعدادات النمو وسياسات الأخطاء (`settings` — `GrowthSettingsPanel`) — ✅:** `PACING_PRESETS` + جدول سياسات الـ16 خطأ + `Ramp-Up`.
- **7.9 الانضمام والمغادرة التلقائية (`auto-join-leave` — `GrowthBoostView.tsx`) — ✅:** عمليات فردية ودُفعية.

---

### 4.8 الوحدة 8: حملات المراسلة والاستقطاب (`messaging`)
**الملفات:** `OutreachInboxView.tsx`, `ops/OutreachCrmExtensionsPanel.tsx`.
- **8.1 حملات الرسائل المباشرة (`dm-campaigns`) — ✅:** محرر Spintax + زر توليد بالذكاء الاصطناعي + اختيار المستلمين (`stagedLeadIds` أو `DM Fallback`) + `OutreachCrmExtensionsPanel` (مكتبة القوالب ومدقق سياسة الرسالة الأولى).
- **8.2 تسلسلات المتابعة (`sequences`) — ✅:** إضافة/حذف خطوات المتابعة المؤجلة وحفظها.

---

### 4.9 الوحدة 9: النشر المجدول والمحتوى (`publishing`)
- **9.1 جدولة المنشورات (`scheduler`) — `App.tsx:721–751` — ✅:** تبويبان علويان: `طابور المنشورات المجدولة` (`GrowthBoostView`) | `ساعات العمل والنوافذ الزمنية` (`InfrastructureView`: تفعيل، بداية/نهاية، منطقة زمنية، 7 أزرار أيام، قفل الليل `00:00–06:00`).
- **9.2 المشاهدات والتفاعلات (`views-reactions`) — `GrowthBoostView` + `ops/GrowthHubExtensionsPanel.tsx` — ✅:** 6 أقسام (سجل الوجهات، مدير الروابط وQR، محرك الإعادة ومختبر القواعد، قواعد الاعتراض بالكلمات المفتاحية، سمعة القنوات والحظر التلقائي، التفاعلات/المشاهدات والتعليق الذكي `NeuroComment`) + **QR Modal** (5.10).

---

### 4.10 الوحدة 10: التفاعل والاستطلاعات (`engagement`)
- **10.1 التصويت في الاستطلاعات (`poll-voter` — `GrowthBoostView.tsx`) — ✅:** نموذج رابط الاستطلاع + رقم الخيار + اختيار الحسابات + تنفيذ.

---

### 4.11 الوحدة 11: أدوات الإنشاء والتحويل (`creation_tools`)
- **11.1 استنساخ المجموعات (`group-cloner` — `AdderEngineView.tsx`) — ✅:** مصدر/هدف + عنوان/وصف + تشغيل.
- **11.2 محوّل الجلسات (`converter` — `AccountConverterBotsPanel.tsx`) — ✅:** إعادة استخدام كاملة لـ `1.4`.
- **11.3 منشئ المجموعات بالدفعات (`batch-creator` — `ops/BatchCreatorPanel.tsx`) — ✅:** نموذج حساب مضيف + قائمة الأسماء والنوع + جدول النتائج (`الحالة | العنوان | معرف تيليغرام | التفاصيل/الخطأ`).

---

### 4.12 الوحدة 12: منسّق الحملات والقيادة (`campaign_orchestrator`)
**الملفات:** `CommandCenterView.tsx`, `ops/WorkflowAndAlertsPanel.tsx`, `ops/HealthPolicyPanel.tsx`.
- **12.1 نظرة عامة (`overview`) — ✅:** 4 بطاقات إجماليات + إحصائيات يومية + سجل الأحداث (`مسح` / `تصدير CSV`) + `WorkflowAndAlertsPanel` (منشئ سلاسل العمل بـ 9 أنواع خطوات + مركز التنبيهات: إقرار/تأجيل/حل + زر `حزمة الدعم بدون أسرار`).
- **12.2 المراقبة الحية (`live-monitor`) — ✅:** قائمة المهام الحية بأزرار إيقاف/تشغيل/حذف + مؤشرات الخادم.
- **12.3 خريطة صحة الحسابات (`health-map`) — ✅:** شبكة الحالات التسع + فك الحجر + `HealthPolicyPanel`.

---

### 4.13 الوحدة 13: صندوق الوارد الموحد (`inbox`)
- **13.1 المحادثات والرد الذكي (`unified-inbox` — `OutreachInboxView.tsx` + `InboxCrmPipelinePanel.tsx` + `OutreachCrmExtensionsPanel.tsx`) — ✅:**
```text
+---------------------------------------------------------------------------------+
| [قائمة المحادثات - lg:col-span-1]   |   [نافذة المحادثة والرد - lg:col-span-2]  |
|   [مزامنة] [بحث]                    |   [الرسائل] [اقتراح رد ذكي AI] [إرسال]    |
|                                     |   [ملاحظات داخلية]                        |
+---------------------------------------------------------------------------------+
| [لوحة CRM]: زر التبديل [كانبان | جدول]                                          |
|   كانبان: 8 أعمدة/مراحل (xl:grid-cols-8)                                        |
|   جدول: العميل | المرحلة | قيمة الصفقة | المعيَّن إليه | حالة الوارد | الوسوم    |
|   [قواعد الرد الآلي - OutreachCrmExtensionsPanel]                               |
+---------------------------------------------------------------------------------+
```

---

### 4.14 الوحدة 14: التحليلات والتقارير (`analytics`)
**الملفات:** `AnalyticsView.tsx`, `ops/AnalyticsOperationsPanel.tsx`.
- **14.1 تقارير الحملات (`campaign-reports`) — ✅:** بطاقات KPI + جدول الإحصائيات اليومية (`التاريخ | الإضافات | الرسائل DM | السحب | الأخطاء والقيود`) + `AnalyticsOperationsPanel` (ROI، قمع CRM، جدول جودة المصادر، جدول قاموس الأخطاء).
- **14.2 أداء الحسابات (`account-perf`) — ✅:** مقارنة الحصص والثقة وحالات الحسابات.
- **14.3 مركز التصدير (`export-center`) — ✅:** تصدير CSV + حفظ تقارير جاهزة + دفتر التكاليف (`cost_ledger_settings`).

---

### 4.15 الوحدة 15: إدارة المنصة والنظام (`platform`)
**الملفات:** `PlatformView.tsx`, `WorkspacesPanel.tsx`, `PlatformUsersPanel.tsx`, `PlatformRbacPanel.tsx`, `ApprovalsAndAuditPanel.tsx`, `InfrastructureView.tsx`, `SystemSettingsPanel.tsx`, `PlatformIntegrationsPanel.tsx`.
- **15.1 مساحات العمل (`workspaces`) — ✅:** إنشاء مساحة + شبكة المساحات (`lg:grid-cols-5`) مع تعديل/تبديل/حذف.
- **15.2 المستخدمون والمشغلون (`users`) — ✅:** مفتاح `requireAuth` + كلمة مرور المالك + إعداد/تحقق/تعطيل `TOTP` (6 أرقام) + إضافة عضو بنطاق حسابات/مجلدات وتاريخ انتهاء + إصدار وإلغاء دعوات.
- **15.3 الأدوار والصلاحيات (`rbac`) — ✅:** عرض الأدوار النظامية الـ5 + إنشاء دور مخصص (شبكة 15 وحدة × قراءة/كتابة + 7 صلاحيات حساسة) + معاينة صلاحية.
- **15.4 الموافقات وسجل التدقيق (`approvals`) — ✅:** نموذج طلب موافقة + قائمة الطلبات (اعتماد/رفض مع منع الاعتماد الذاتي لغير المالك) + جدول سجل التدقيق المتسلسل `SHA-256` (`التوقيت | الفاعل والدور | الحدث والهدف | القرار | بصمة السلسلة`).
- **15.5 النسخ الاحتياطي (`backup` — `InfrastructureView`) — ✅ 🔒:** تصدير لقطة خام (`bulk_export`)، استعادة كاملة (`transfer_ownership`)، وأرشيف الحسابات المشفر.
- **15.6 إعدادات النظام (`system-settings` — `SystemSettingsPanel` + `PlatformIntegrationsPanel`) — ✅:** مهل الشبكة/التوازي/التأخير/الكابتشا/AI + مفاتيح API للمنصة (`ak_*`) + خطافات Webhooks الموقّعة (0/10) وسجل التسليمات + سياسة أمان الوكلاء + قناة تنبيهات بوت تيليغرام + الأتمتة الدورية واحتفاظ السجلات.

---

## 5. Wireframe مستقل لكل نافذة Modal وDrawer وOverlay (14 نافذة)

| # | الاسم | الملف والسطور | النوع | `role="dialog"` |
| ---: | --- | --- | --- | --- |
| 5.1 | نافذة المصادقة ودعوات المشغّلين | `OperatorAuthModal.tsx:113–316` | Modal مركزي | نعم |
| 5.2 | درج القائمة الجانبية للهاتف | `SidebarNav.tsx:179–188` | Slide-Over Drawer (`lg:hidden`) | لا (`aria-hidden` على الخلفية) |
| 5.3 | معالج استيراد الحسابات (4 أوضاع) | `AccountImportModal.tsx:517+` | Modal متجاوب (3 طبقات) | نعم |
| 5.4 | درج بطاقة الحساب (8 تبويبات) | `AccountCardDrawer.tsx:419–1200+` | Side Drawer (`justify-end`) | نعم |
| 5.5 | معالج تنظيف الحسابات (4 خطوات SSE) | `AccountJanitorModal.tsx:168+` | Wizard Modal | لا |
| 5.6 | نافذة تصدير الجلسة (`StringSession`) | `AccountVaultView.tsx:737–807` | Bottom Sheet / Modal 🔒 | نعم |
| 5.7 | نافذة جهات اتصال الحساب (DB-18) | `AccountVaultView.tsx:810–907` | Bottom Sheet / Modal | نعم |
| 5.8 | نافذة نتائج العملية الجماعية | `AccountsTableExplorer.tsx:1947–1982` | Bottom Sheet / Modal | نعم |
| 5.9 | نافذة QR (طرق النمو والروابط) | `GrowthDestinationsAndLinksPanel.tsx:472–479` | Modal بسيط | لا |
| 5.10 | نافذة QR (توسعات النمو) | `GrowthHubExtensionsPanel.tsx:973–980` | Modal بسيط | لا |
| 5.11 | نافذة تعديل سجل جمهور | `ScraperDatabasesPanel.tsx:372–392` | Modal تعديل | لا |
| 5.12 | نافذة تأكيد مسح كل السجلات | `ScraperDatabasesPanel.tsx:394–408` | Double-Confirm Modal (`DELETE_ALL`) | لا |
| 5.13 | نافذة تعديل الفلاتر الحية (C9) | `ScraperJobsQueuePanel.tsx:235–282` | Modal تعديل حي | لا |
| 5.14 | نافذة ملخص السحب وتسليم الجمهور (C11) | `ScraperJobsQueuePanel.tsx:284–348` | Summary & Handoff Modal | لا |

### رسومات Wireframe للـ Modals والـ Drawers الأساسية:

#### 5.1 `OperatorAuthModal.tsx` — ⚠️ (ينقص: «استعادة كلمة المرور»)
```text
+-----------------------------------------------------+
| [KeyRound] بوابة دخول المنصة / تبديل المشغّل    [X] | (يُخفى [X] عند القفل الإلزامي)
| وصف الوضع الحالي                                    |
+-----------------------------------------------------+
| (إن جلسة فعالة): [الاسم / البريد]  [خروج / عودة]    |
+-----------------------------------------------------+
| [ تبويب: تسجيل الدخول ] | [ تبويب: تفعيل دعوة برمز ] |
+-----------------------------------------------------+
| (تنبيه خطأ أحمر / نجاح أخضر)                        |
| Login: [البريد*] [كلمة المرور*] [TOTP 6 أرقام]      |
|        [      دخول بالحساب المحدد      ]            |
| Accept: [رمز الدعوة*] [الاسم*] [كلمة مرور 8+*]      |
|        [  تفعيل الدعوة وإنشاء الحساب   ]            |
+-----------------------------------------------------+
```

#### 5.3 `AccountImportModal.tsx` — ✅
```text
+-------------------------------------------------------------------+
| إضافة / استيراد حساب تيليغرام                                 [X] |
+-------------------------------------------------------------------+
| [رقم الهاتف + OTP] | [رمز QR] | [جلسة نصية] | [استيراد جماعي/ملف] |
+-------------------------------------------------------------------+
| phone: الهاتف، الاسم، apiId/apiHash، البروكسي، الوسوم -> OTP/2FA  |
| qr: عرض صورة QR + عداد + [تحديث الرمز] + 2FA إن طُلبت             |
| session: StringSession (1BVtsOHoBu...) + apiId/apiHash + بروكسي   |
| batch: textarea/رفع ملف + [تشغيل الاستيراد] + [تصدير الأخطاء CSV] |
+-------------------------------------------------------------------+
```

#### 5.4 `AccountCardDrawer.tsx` — ✅ (8 تبويبات)
```text
+--------------------------------------------------+
| [اسم الحساب + الهاتف + الحالة + نقاط الثقة]  [X] |
+--------------------------------------------------+
| [الملخص][القنوات][النشاط][الإجراءات][المحادثات]   |
| [الجلسات][الخصوصية][الحدود والصحة]               |
+--------------------------------------------------+
| summary: إعادة توثيق (12 د) · إظهار 2FA 🔒 ·     |
|          استبدال/تغيير البروكسي · خطة التسخين    |
|          (تعيين/إيقاف/استئناف/إنهاء)             |
| sessions: قائمة الجلسات النشطة                   |
| privacy: ضبط فئات الخصوصية الـ 6                 |
| limits: حدود السحب/الإضافة/DM/التسخين + FloodWait|
+--------------------------------------------------+
```

#### 5.5 `AccountJanitorModal.tsx` — ✅ (4 خطوات SSE)
```text
+------------------------------------------------------+
| منظّف الحسابات (Account Janitor) — خطوة N من 4   [X] |
+------------------------------------------------------+
| 1: النطاق (المحددة | مجمع | كل الحسابات النشطة)       |
| 2: الخيارات (رسائلي القديمة/DM/جهات اتصال/جلسات/كاش) |
|    + keepLatestGroups + استثناء الوجهات المحمية      |
| 3: مراجعة وتأكيد البدء (يقفل account_busy_lock)      |
| 4: تنفيذ حي SSE + [إيقاف مؤقت/استئناف]               |
|    جدول: الحساب | الحالة | مجموعات | DM/رسائل/جهات   |
+------------------------------------------------------+
| [السابق (disabled في 1 أو أثناء التنفيذ)]   [التالي] |
+------------------------------------------------------+
```

#### 5.6 `Export Session Modal` (`AccountVaultView.tsx:737–807`) — ✅ 🔒
```text
+---------------------------------------------------+
| تصدير جلسة {displayName} ({phone})            [X] |
+---------------------------------------------------+
| ⚠ تحذير أمني: يتيح هذا النص الدخول المباشر...    |
| StringSession (GramJS) [textarea readOnly rows=4] |
|                 [نسخ StringSession] [تنزيل JSON]  |
+---------------------------------------------------+
```

#### 5.7 `Account Contacts Modal (DB-18)` (`AccountVaultView.tsx:810–907`) — ✅
```text
+---------------------------------------------------+
| جهات اتصال الحساب: {displayName} / {phone}    [X] |
+---------------------------------------------------+
| المحفوظة محلياً: N            [مزامنة من تيليغرام]|
| ------------------------------------------------- |
| [textarea: +96650...,First,Last]                  |
| [استيراد وحفظ في تيليغرام]                        |
| (إشعار أخضر / خطأ أحمر)                           |
| [قائمة جهات الاتصال max-h-60: الاسم/متبادل/حذف]   |
+---------------------------------------------------+
```

#### 5.8 `Bulk Operation Results Modal` (`AccountsTableExplorer.tsx:1947–1982`) — ✅
```text
+---------------------------------------------------+
| ✓ {bulkReport.title}                          [X] |
+---------------------------------------------------+
| [قائمة النتائج]:                                  |
|  +96650...                  تم بنجاح / سبب الفشل  |
+---------------------------------------------------+
```

#### 5.9 & 5.10 `QR Modals` — ✅
```text
+-------------------------+
| {qrModal.label}         |
|  [  صورة رمز QR  ]      |
|  [       إغلاق       ]  |
+-------------------------+
```

#### 5.11 & 5.12 `ScraperDatabasesPanel Modals` — ✅
```text
(5.11 Edit Lead Modal): الاسم/اليوزر/الهاتف/الدور/الوسوم/الملاحظات + [حفظ] [إلغاء]
(5.12 Wipe All Modal): تحذير أحمر + اكتب "DELETE_ALL" للتأكيد + [مسح الكل] [إلغاء]
```

#### 5.13 & 5.14 `ScraperJobsQueuePanel Modals` — ✅
```text
(5.13 Live Filter Edit - C9): تعديل فلاتر الدفعات التالية + [حفظ التحديث] [إلغاء]
(5.14 Summary & Handoff - C11): ملخص المجموع/المستبعد/المكرر + [تسليم إلى 7.1] [تسليم إلى 8.1]
```

---

## 6. مواصفات النماذج والجداول الكاملة (Forms & Tables Specifications)

### 6.1 جميع الجداول (`33` جدولاً فعلياً في الكود)
| # | ملف المصدر | الأعمدة الفعلية (`<th>`) | بحث/فرز/تصفية/ترقيم/تحديد جماعي |
| ---: | --- | --- | --- |
| 1 | `src/components/modules/AnalyticsView.tsx` (1) | التاريخ \| الإضافات \| الرسائل (DM) \| السحب (Scrapes) \| الأخطاء والقيود | تحديد/اختيار |
| 2 | `src/components/modules/ProxyPoolCheckerPanel.tsx` (1) | البروكسي \| النمط \| عناوين الخروج (Exit IPs) \| تغير الـ IP \| الكمون \| النتيجة | عرض مباشر |
| 3 | `src/components/modules/accounts/AccountJanitorModal.tsx` (1) | الحساب \| الحالة \| مجموعات (مغادرة/محمية) \| DM/رسائل/جهات | تحديد/اختيار |
| 4 | `src/components/modules/accounts/AccountLogsSettingsPanel.tsx` (1) | الدور \| رؤية 2FA \| تصدير الجلسات \| التصدير الجماعي \| حذف الحسابات | بحث · تصفية · تحديد/اختيار |
| 5 | `src/components/modules/accounts/AccountProfileStudioPanel.tsx` (1) | الحساب \| الاسم الأول / الأخير \| المعرّف (@) \| النبذة التعريفية | تحديد/اختيار |
| 6 | `src/components/modules/accounts/AccountSecurityCheckerPanel.tsx` (3) | الحساب \| النتيجة \| Premium \| 2FA \| المحادثات / القنوات \| ملخص وتصنيف SpamBot \| الحساب \| حالة 2FA \| آخر تغيير \| بريد الاسترداد \| ملاحظة الحماية \| الدور التشغيلي \| ‹ديناميكي› | تحديد/اختيار |
| 7 | `src/components/modules/accounts/AccountsTableExplorer.tsx` (1) | ‹ديناميكي› else ‹ديناميكي› }} /> \| الحساب والهاتف \| الحالة \| الثقة / المخاطرة \| البروكسي \| المجمع والمجلد \| الوسوم \| الدور \| انضم للوحة \| آخر تعديل ملف \| الوحدة الحالية \| Premium \| إجراءات سريعة | بحث · فرز · تصفية · تحديد/اختيار |
| 8 | `src/components/modules/growth/AdderToolsPanels.tsx` (1) | 0 && selectedIds.length === failed.length} onChange=‹ديناميكي› /> \| الهدف \| الوجهة \| الحساب السابق \| رمز الخطأ \| السبب | تحديد/اختيار |
| 9 | `src/components/modules/growth/GrowthDashboardPanel.tsx` (1) | الوجهة \| النوع \| الأعضاء \| نمو يومي / 7 أيام \| السعة المتبقية \| الحالة | عرض مباشر |
| 10 | `src/components/modules/growth/GrowthDirectInvitePanel.tsx` (2) | الحساب \| النقاط \| صحة 30% \| حصة 25% \| عمر 20% \| راحة 15% \| عضوية 10% \| المخصص \| الحساب \| شريحة العمر \| العمر \| Ramp-Up \| اليدوي \| السقف النهائي \| الحد الحاكم \| الحالة | تحديد/اختيار |
| 11 | `src/components/modules/growth/GrowthResultsAndCompliancePanel.tsx` (3) | الهدف \| الوجهة \| الحساب المنفّذ \| المصدر \| الحالة \| رمز الخطأ / السبب \| الحساب \| الصحة / السقف التصاعدي \| الدور \| المنطقة \| العمر (يوم) \| مميز \| إيقاف في الدعوة \| تقاعد \| القيمة \| النطاق \| السبب \| المصدر… | بحث · تصفية · تحديد/اختيار |
| 12 | `src/components/modules/growth/LiveCampaignMonitor.tsx` (1) | الوقت \| الحساب \| الحدث \| النتيجة \| التفاصيل | تصفية |
| 13 | `src/components/modules/growth/RotationControlPanel.tsx` (1) | # \| الحساب \| الصحة \| المستخدم / السقف الموحد \| الحالة \| إجراءات سريعة | تحديد/اختيار |
| 14 | `src/components/modules/ops/AnalyticsOperationsPanel.tsx` (2) | المصدر \| السجلات \| يوزرنيم % \| صورة % \| نبذة % \| نشط % \| درجة الجودة \| رمز الخطأ \| المعنى \| الإجراء التلقائي \| توصية المشغل \| يُحتسب كخطأ حساب؟ | بحث |
| 15 | `src/components/modules/ops/BatchCreatorPanel.tsx` (1) | الحالة \| العنوان \| معرف تيليغرام \| التفاصيل / الخطأ | عرض مباشر |
| 16 | `src/components/modules/ops/DataQualityPipelinePanel.tsx` (1) | المصدر \| السجلات \| يوزرنيم% \| نشط% \| الجودة | تحديد/اختيار |
| 17 | `src/components/modules/ops/HealthPolicyPanel.tsx` (1) | الحساب \| الدرجة \| قاطع الدائرة \| النطاق والأهلية \| الميزانية المتناسبة | عرض مباشر |
| 18 | `src/components/modules/ops/InboxCrmPipelinePanel.tsx` (1) | العميل \| المرحلة \| قيمة الصفقة \| المعيَّن إليه \| حالة الوارد \| الوسوم | عرض مباشر |
| 19 | `src/components/modules/ops/ProxyHubExtensionsPanel.tsx` (1) | معرف البروكسي \| الحالة \| الاستجابة \| وصول تيليغرام \| IP الخروج / الدولة \| السبب \| التاريخ | عرض مباشر |
| 20 | `src/components/modules/platform/ApprovalsAndAuditPanel.tsx` (1) | التوقيت \| الفاعل والدور \| الحدث والهدف \| القرار \| بصمة السلسلة (SHA-256) | تصفية |
| 21 | `src/components/modules/scraper/ScraperCleanerAndExportsPanel.tsx` (2) | الاسم \| المعرف \| الهاتف \| آخر ظهور \| البايو \| 0} onChange=‹ديناميكي› /> \| الاسم \| الصيغة \| السجلات \| الحجم \| التاريخ \| إجراءات | تحديد/اختيار |
| 22 | `src/components/modules/scraper/ScraperDashboardPanel.tsx` (1) | المهمة \| الوضع \| الحالة \| المجموع \| مستبعد/مكرر \| أخطاء | عرض مباشر |
| 23 | `src/components/modules/scraper/ScraperDatabasesPanel.tsx` (2) | اختيار \| الاسم \| السجلات \| أرقام موثقة \| معدل الرد / البلاغ \| الأساس القانوني \| إجراءات \| الاسم \| اليوزر \| الهاتف \| الدور \| الوسوم \| تعديل | تحديد/اختيار |
| 24 | `src/components/modules/scraper/ScraperImportExportPanel.tsx` (1) | ‹ديناميكي› | تحديد/اختيار |
| 25 | `src/components/modules/scraper/ScraperTargetsAndSettingsPanels.tsx` (1) | العنوان \| المعرف \| النوع \| المشتركين \| المجموعة | تحديد/اختيار |

### 6.2 جميع النماذج وحقول الإدخال (`52` نموذجاً `<form>` / `677` حقلاً)
> يعرض الجدول أدناه كل ملف يحتوي على `<form>` أو حقول إدخال نشطة، مع الأنواع والقيود (`required`, `min`, `max`) وأمثلة `placeholder` الفعلية من الكود.

| # | ملف المصدر | عدد النماذج | عدد الحقول | أنواع الحقول | أبرز الحقول / `placeholder` / `aria-label` والقيود |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `src/components/modules/AccountVaultView.tsx` | 2 | 7 | text, password, select, textarea | 24891032؛ 32-char hex hash؛ MyTelegramApp |
| 2 | `src/components/modules/AdderEngineView.tsx` | 0 | 7 | select, text, number, checkbox | اختر البوت؛ معرف المجموعة المصدر؛ @source_group؛ مجموعتي الجديدة؛ number(min=1,max=30) |
| 3 | `src/components/modules/AnalyticsView.tsx` | 0 | 4 | number, checkbox, select | number(min=0,max=100)؛ صيغة ملف التصدير |
| 4 | `src/components/modules/AudienceLabView.tsx` | 0 | 15 | number, file, textarea, text, select, checkbox | number(min=1,max=500)؛ number(min=0,max=100)؛ number(min=0)؛ حساب إثراء النبذ؛ مثال: استقطاب المهتمين بالتجارة  |
| 5 | `src/components/modules/BatchJoinerPanel.tsx` | 0 | 4 | checkbox, select, number, textarea | number(min=400,max=10000) |
| 6 | `src/components/modules/FingerprintsDbPanel.tsx` | 1 | 13 | text, select, password | مثال: Android S25 Ultra عربي(مطلوب)؛ lang_code؛ system_lang_code؛ 2040؛ 32-char hex (optional)؛ بحث في البصمات |
| 7 | `src/components/modules/GradualWarmingPanel.tsx` | 0 | 4 | select, checkbox, number | عدد أيام مخصص(min=1,max=60) |
| 8 | `src/components/modules/GrowthBoostView.tsx` | 0 | 19 | select, text, textarea, url, datetime-local, number | @my_channel؛ https://example.com/banner.jpg؛ زيارة الموقع؛ https://example.com؛ معرف القناة للتعزيز؛ رقم المنشور(min=1) |
| 9 | `src/components/modules/InfrastructureView.tsx` | 1 | 21 | select, text, number, password, textarea, file, checkbox, time | بروتوكول البروكسي؛ عنوان الخادم Host؛ المنفذ Port؛ الدولة؛ مفتاح MTProto Secret؛ اسم المستخدم (اختياري) |
| 10 | `src/components/modules/OperatorAuthModal.tsx` | 2 | 6 | email, password, text | email(مطلوب)؛ password(مطلوب)؛ text(مطلوب)؛ text(مطلوب)؛ password(مطلوب) |
| 11 | `src/components/modules/OutreachInboxView.tsx` | 1 | 22 | text, select, textarea, checkbox, number | اكتب هدف الرسالة لتوليد Spintax ؛ معرف القناة المصدر؛ رقم المنشور(min=1)؛ حساب التعليق العصبي؛ معرف القناة للتعليق؛ رقم المنشور (اختياري)(min=1) |
| 12 | `src/components/modules/ProxyPoolCheckerPanel.tsx` | 0 | 4 | file, select, textarea | رفع ملف البروكسيات النصي؛ قائمة البروكسيات لفحص المجمع |
| 13 | `src/components/modules/SmsRegistrationPanel.tsx` | 1 | 8 | select, password, text | •••••••• |
| 14 | `src/components/modules/SystemSettingsPanel.tsx` | 1 | 16 | number, checkbox, select, text, password | number(min=1000,max=60000)؛ number(min=0,max=10)؛ number(min=1,max=64)؛ number(min=100,max=120000)؛ number(min=100,max=120000)؛ number(min=1,max=100) |
| 15 | `src/components/modules/WarmerAndScraperView.tsx` | 0 | 32 | select, text, checkbox, number, file | number(min=5,max=360)؛ @group_username؛ number(min=10,max=500)؛ حساب الاكتشاف؛ كلمة مفتاحية للبحث؛ قناة مرجعية للمتشابهات |
| 16 | `src/components/modules/accounts/AccountCardDrawer.tsx` | 0 | 12 | select, textarea, number, text, time, checkbox | نوع خطة التسخين؛ عام؛ عام؛ عام؛ 0 |
| 17 | `src/components/modules/accounts/AccountConverterBotsPanel.tsx` | 5 | 31 | select, password, textarea, number, text, file | نطاق المجمع للتصدير؛ كلمة مرور اختيارية لحزمة ZIP؛ نص الجلسة للتحويل اليدوي (اختيار؛ بدون تغيير(min=1,max=200)؛ بدون تغيير(min=1,max=200)؛ بدون تغيير(min=1,max=100) |
| 18 | `src/components/modules/accounts/AccountImportModal.tsx` | 0 | 21 | select, text, checkbox, tel, password, textarea, file | مبيعات, خليجي؛ +966501234567؛ حساب الحملة 1؛ 12345؛ نص الجلسة؛ بيانات الاستيراد الجماعي |
| 19 | `src/components/modules/accounts/AccountJanitorModal.tsx` | 0 | 6 | select, checkbox, number | number(min=0,max=50)؛ number(min=0,max=30)؛ number(min=0,max=60) |
| 20 | `src/components/modules/accounts/AccountLogsSettingsPanel.tsx` | 1 | 23 | text, select, number, checkbox | بحث في سجل الحسابات؛ تصفية حسب الخطورة؛ بحث في قاموس الأخطاء؛ تصفية خطورة الخطأ؛ number(min=7,max=365)؛ number(min=5,max=200) |
| 21 | `src/components/modules/accounts/AccountProfileStudioPanel.tsx` | 2 | 32 | text, select, file, number, checkbox, date, textarea | تأخير بين الحسابات بالثواني(min=0,max=30)؛ @my_channel؛ قائمة أسماء خليجية(مطلوب)؛ سعد, خالد, فهد, عمر؛ القحطاني, العتيبي, الدوسري؛ استشارات تسويق وتجارة إلكترونية |
| 22 | `src/components/modules/accounts/AccountSecurityCheckerPanel.tsx` | 3 | 27 | select, checkbox, textarea, password, email, number, text, color | حساب تنفيذ فحص الروابط؛ number(min=0,max=30)؛ اختيار الحساب للأمان؛ مجمع حملة العقارات(مطلوب)؛ realestate-q1؛ مخصص للإرسال والتسخين المتدرج |
| 23 | `src/components/modules/accounts/AccountsTableExplorer.tsx` | 2 | 27 | select, text, color, checkbox, number, password | تصفية حسب المجمع؛ اسم المجلد الجديد...(مطلوب)؛ لون المجلد؛ بحث في الحسابات؛ الترتيب حسب؛ اسم العرض المحفوظ (مثال: حسابات (مطلوب) |
| 24 | `src/components/modules/growth/AdderToolsPanels.tsx` | 0 | 7 | select, text, textarea, checkbox | حساب الدعوة المباشرة؛ طريقة الدعوة المؤقتة؛ تحديد جميع الفاشلين |
| 25 | `src/components/modules/growth/GrowthDestinationsAndLinksPanel.tsx` | 2 | 23 | select, text, number, date, checkbox | اسم الوجهة(مطلوب)؛ @handle؛ الأعضاء الحاليون(min=0)؛ التدوير بعد (عضو)(min=0)؛ الأولوية 1-10(min=1,max=10)؛ المجموعة/التصنيف |
| 26 | `src/components/modules/growth/GrowthDirectInvitePanel.tsx` | 0 | 19 | text, select, number, datetime-local, checkbox | number(min=1,max=500)؛ number(min=1,max=5)؛ number(min=0,max=50)؛ number(min=5,max=100)؛ number(min=1,max=180) |
| 27 | `src/components/modules/growth/GrowthJoinRequestsPanel.tsx` | 1 | 12 | text, checkbox, select, number | اسم المتقدم؛ @username (اختياري)؛ number(min=0,max=300)؛ number(min=0,max=600)؛ كلمات محظورة (مفصولة بفاصلة)؛ chat_id / @channel |
| 28 | `src/components/modules/growth/GrowthResultsAndCompliancePanel.tsx` | 1 | 28 | select, text, number, checkbox, textarea, search | number(min=0)؛ @username أو رقم هاتف أو user_id؛ نطاق المنع؛ سبب المنع؛ بحث في القائمة السوداء...؛ تصفية بالنطاق |
| 29 | `src/components/modules/growth/RotationControlPanel.tsx` | 0 | 6 | checkbox, range, select, number | range(min=10,max=50)؛ المنطقة الزمنية للتصفير؛ number(min=60,max=3600) |
| 30 | `src/components/modules/ops/BatchCreatorPanel.tsx` | 1 | 5 | select, number, textarea, text | number(min=1,max=120) |
| 31 | `src/components/modules/ops/DataQualityPipelinePanel.tsx` | 3 | 11 | text, checkbox, number, select | اسم الشريحة؛ number(min=0,max=100)؛ القيمة؛ السبب؛ القيمة المراد محوها |
| 32 | `src/components/modules/ops/GrowthHubExtensionsPanel.tsx` | 6 | 34 | text, select, number, textarea, checkbox | اسم القناة أو المجموعة؛ @المعرف؛ عدد الأعضاء(min=0)؛ اسم الرابط؛ وسم المصدر؛ https://t.me/+... |
| 33 | `src/components/modules/ops/InboxCrmPipelinePanel.tsx` | 1 | 9 | select, text, number, datetime-local | @username أو رقم المستخدم؛ نص الرسالة الأولى؛ قيمة الصفقة ($)(min=0)؛ الموظف المعيّن؛ وسوم (مثال: مهم، عاجل)؛ تأجيل حتى |
| 34 | `src/components/modules/ops/OutreachCrmExtensionsPanel.tsx` | 2 | 9 | text, select, textarea | اسم القالب؛ نص القالب (يدعم Spintax مثل ‹دين؛ اسم القاعدة؛ الكلمة أو النمط؛ نص الرد (عند تفعيل الرد التلقائي |
| 35 | `src/components/modules/ops/PlatformIntegrationsPanel.tsx` | 2 | 14 | text, date, checkbox, select, password, number | اسم المفتاح (مثال: تكامل n8n)؛ تاريخ انتهاء المفتاح؛ الاسم؛ https://example.com/hook؛ مثال: -1001234567890؛ number(min=1,max=168) |
| 36 | `src/components/modules/ops/ProxyHubExtensionsPanel.tsx` | 2 | 10 | number, text, select, date | number(min=1,max=20)؛ اسم المجمع؛ الدولة (مثال: SA)؛ number(min=1,max=20)؛ اسم المزود؛ الباقة / الخطة |
| 37 | `src/components/modules/ops/WorkflowAndAlertsPanel.tsx` | 2 | 8 | text, select | اسم السلسلة (مثال: استقطاب يومي)؛ عنوان التنبيه؛ تفاصيل التنبيه والإجراء المطلوب |
| 38 | `src/components/modules/platform/ApprovalsAndAuditPanel.tsx` | 1 | 5 | select, text, search | text(مطلوب)؛ تصفية قرارات التدقيق |
| 39 | `src/components/modules/platform/PlatformRbacPanel.tsx` | 1 | 7 | select, text, checkbox | نوع المعاينة؛ العنصر المراد معاينته؛ text(مطلوب) |
| 40 | `src/components/modules/platform/PlatformUsersPanel.tsx` | 4 | 13 | password, text, email, select, datetime-local, checkbox, number | text(مطلوب)؛ email(مطلوب)؛ text(مطلوب)؛ password(مطلوب)؛ email(مطلوب)؛ number(min=1,max=720) |
| 41 | `src/components/modules/platform/WorkspacesPanel.tsx` | 1 | 4 | text, select | text(مطلوب) |
| 42 | `src/components/modules/scraper/ScraperCleanerAndExportsPanel.tsx` | 0 | 10 | checkbox, text, number, file, select | number(min=0) |
| 43 | `src/components/modules/scraper/ScraperDatabasesPanel.tsx` | 0 | 17 | text, select, checkbox, textarea | حقول مربوطة بالحالة |
| 44 | `src/components/modules/scraper/ScraperImportExportPanel.tsx` | 0 | 12 | file, select, text, checkbox | حقول مربوطة بالحالة |
| 45 | `src/components/modules/scraper/ScraperJobBuilderWizard.tsx` | 0 | 23 | text, checkbox, textarea, number, select | number(min=10,max=2000)؛ number(min=0)؛ number(min=10,max=1000)؛ number(min=0) |
| 46 | `src/components/modules/scraper/ScraperJobsQueuePanel.tsx` | 0 | 6 | checkbox | حقول مربوطة بالحالة |
| 47 | `src/components/modules/scraper/ScraperTargetsAndSettingsPanels.tsx` | 0 | 17 | select, text, checkbox, number, password | number(min=1,max=8)؛ number(min=100,max=10000)؛ number(min=0,max=5) |

---

## 7. جرد الأزرار والإجراءات الكامل (Complete Button & Action Inventory)

### 7.1 ملخص الإجراءات المحورية (نقطة البداية → الإجراء → النتيجة → الانتقال → الرسائل)
| الوحدة | نقطة البداية | الإجراء (الزر) | API / النتيجة المتوقعة | الانتقال | التأكيد / النجاح / الفشل |
| --- | --- | --- | --- | --- | --- |
| الغلاف | `TopCommandBar` | `إيقاف طارئ شامل` | `POST /api/tasks/kill-switch` يوقف المهام | يبقى بالشاشة، يتغير لـ `استئناف العمليات` | شريط `actionError` عند الفشل |
| الغلاف | `TopCommandBar` | `تبديل مساحة العمل` | `setActiveWorkspaceId` + `GET /api/state` | يُعيد تحميل بيانات المساحة الجديدة | `تعذر تبديل مساحة العمل.` عند الفشل |
| الغلاف | `OperatorAuthModal` | `دخول بالحساب المحدد` | `POST /api/platform/auth/login` → حفظ توكن بالذاكرة | يغلق النافذة ويُحدّث `/api/state` | خطأ أحمر بالنافذة أو إغلاق فوري |
| 1.1 | `AccountImportModal` | استيراد (هاتف/QR/جلسة/ملف) | 12 مسار API حسب الوضع | تحديث جدول الحسابات + إغلاق | `تصدير الأخطاء CSV` عند النتائج الجزئية |
| 1.1 | `AccountsTableExplorer` | إجراءات جماعية (2FA/مجلد/دور/تصدير🔒/حذف🔒) | `POST /api/accounts/...` | فتح **Bulk Operation Results Modal** (5.8) | قائمة صفوف نجح/فشل |
| 1.1 | `AccountJanitorModal` | بدء التنظيف (خطوة 3→4) | `POST /api/accounts-hub/janitor/...` + SSE | عرض تقدم حي + زر `إيقاف مؤقت/استئناف` | جدول نتائج الحسابات |
| 1.6 | `FingerprintsDbPanel` | `استيراد حزمة 100 جهاز رائد` | `POST /api/fingerprints/seed-flagship` | تحديث الشبكة فوراً | رسالة عدد المضاف/المتخطى |
| 5.1 | `ScraperJobBuilderWizard` | `فحص مسبق للروابط` | `POST /api/scraper-hub/check-invites` | عرض حالة كل رابط أسفل حقل الأهداف | خطأ إذا لا يوجد حساب متصل |
| 5.6 | `ScraperDatabasesPanel` | مسح كل السجلات | تأكيد كتابة `DELETE_ALL` ثم حذف | إغلاق الـ Modal وتحديث العدد إلى 0 | Double-Confirm إجباري |
| 5.7 | `ScraperJobsQueuePanel` | تسليم الجمهور (C11 Modal) | `onHandoffToModule('adder'|'messaging')` | انتقال إلى `7.1` أو `8.1` | حفظ `stagedLeadIds` |
| 7.1 | `LiveCampaignMonitor` | `إيقاف/استئناف/تخطي/تبديل/السرعة` | `POST /api/growth/...` | تحديث المهمة فوراً + SSE | تحديث سجل التدقيق الحي |
| 7.2 | `RotationControlPanel` | `تصفير الكل` / `إعادة دمج` / `↑/↓` | `POST /api/growth/...` | إعادة فرز/تحديث الجدول | `feedback` أخضر أو `error` أحمر |
| 15.2 | `PlatformUsersPanel` | إعداد/تحقق `TOTP` / دعوة | `/api/platform/auth/totp/*` & `invitations` | عرض `secret + otpauthUri` أو `inviteToken` | نجاح/خطأ مدمج |
| 15.4 | `ApprovalsAndAuditPanel` | اعتماد / رفض طلب | `POST /api/platform/approvals/...` | تحديث حالة الطلب وسلسلة `SHA-256` | منع الاعتماد الذاتي لغير المالك |
| 15.5 | `InfrastructureView` | تصدير / استعادة نسخة خام 🔒 | `enforceSensitivePermission` | تنزيل ملف أو إعادة بناء الحالة | 403 عند نقص الصلاحية |

### 7.2 الجرد الآلي الكامل لجميع الأزرار (`581` زراً حسب ملف المصدر)
| ملف المصدر | عدد الأزرار | أبرز التسميات / `aria-label` / `title` (مستخرجة مباشرةً من JSX) |
| --- | ---: | --- |
| `src/App.tsx` | 4 | `setActionError('')} className="text`، `setAuthModalOpen(true)} className="`، `setPublishingSchedulerTab('posts')}`، `setPublishingSchedulerTab('hours')}` |
| `src/components/MobileBottomNav.tsx` | 1 | `‹ديناميكي› else { onSelectModule(it` |
| `src/components/SidebarNav.tsx` | 4 | `إغلاق القائمة`، `onChangeMode(m.id)} className={`min`، `{ onSelect(mod.id, mod.subModules[0`، `‹ديناميكي›} clas` |
| `src/components/TopCommandBar.tsx` | 5 | `فتح قائمة الوحدات`، `onChangeMode(item.id)} className={``، `استئناف العمليات`، `‹ديناميكي› إيقاف طارئ شامل إيقاف`(معطّل شرطياً) |
| `src/components/modules/AccountVaultView.tsx` | 18 | `onChangeSubModule(tab.id)} classNam`، `onChangeSubModule('api-gen')} class`، `setJanitorOpen(true)} className="mi`، `حفظ مفتاح API`، `onDeleteApiKey(k.id)} aria-label=‹د`، `{ setBulkCheckBusy(true); setSpamBo`(معطّل شرطياً)، `{ setSpamBotBusyId(acc.id); setSpam`(معطّل شرطياً)، `setAppealAccId(appealAccId === acc.`، `onReleaseQuarantine(acc.id)} classN`، `setAppealAccId(null)} className="mi`، `{ setAppealBusy(true); setSpamBotEr`(معطّل شرطياً)، `setExportBundle(null)} aria-label="` |
| `src/components/modules/AdderEngineView.tsx` | 6 | `onChangeSubModule(tab.id)} classNam`، `فتح خزينة الحسابات`، `setAlgorithm(alg.id)} className={`p`، `moveToDmFallback(readyLeads[0].id, `، `{ setInspectBusy(true); setInspectE`(معطّل شرطياً)، `{ setCloneBusy(true); setCloneError`(معطّل شرطياً) |
| `src/components/modules/AnalyticsView.tsx` | 4 | `onChangeSubModule(tab.id)} classNam`، `handleExportSubset('remaining')} cl`(معطّل شرطياً)، `handleExportSubset('privacy')} clas`(معطّل شرطياً)، `توليد وتنزيل التقرير الآن`(معطّل شرطياً) |
| `src/components/modules/AudienceLabView.tsx` | 12 | `onChangeSubModule(tab.id)} classNam`، `تنظيف التكرار والقائمة السوداء`(معطّل شرطياً)، `downloadCsv(`omni-batch-$‹ديناميكي›`، `handleImportCsvLeads(csvPaste, 'Man`(معطّل شرطياً)، `{ setEnrichBusy(true); setEnrichErr`(معطّل شرطياً)، `onLaunchCampaign(filteredLeads.map(`، `onLaunchCampaign(filteredLeads.map(`، `‹ديناميكي›`, ‹ديناميكي›); if (re`، `{aiLoading ? aiProgress \|\| 'جاري `(معطّل شرطياً)، `{ setPhoneSaveMsg(''); setPhoneErro`، `{ const headers = ['phone', 'regist` |
| `src/components/modules/BatchJoinerPanel.tsx` | 4 | `ربط حساب في الخزينة`، `setSelectedIds((prev) => prev.lengt`، `{ const activeAcc = selectedIds[0] `(معطّل شرطياً)، `‹ديناميكي› {busy ? 'جاري التنفيذ ال`(معطّل شرطياً) |
| `src/components/modules/CommandCenterView.tsx` | 9 | `onChangeSubModule(tab.id)} classNam`، `الذهاب إلى خزينة الحسابات`، `إعادة فحص الشبكة`، `setShowBenchmark((v) => !v)} classN`، `onToggleTask(task.id)} className="m`، `onDeleteTask(task.id)} aria-label=‹`، `تصدير CSV`، `مسح السجل`، `onRecoverAccount(acc.id)} className` |
| `src/components/modules/FingerprintsDbPanel.tsx` | 6 | `تصدير JSON`(معطّل شرطياً)، `applyPlatformDefaults(platform)} cl`، `setFilterPlatform(p)} className={`m`، `handleDelete(fp.id)} aria-label=‹دي`(معطّل شرطياً) |
| `src/components/modules/GradualWarmingPanel.tsx` | 7 | `setSelectedIds((prev) => prev.lengt`، `{busy ? 'جاري التفعيل...' : selecte`(معطّل شرطياً)، `setCustomDays(d)} className={`px-2.`، `setIntensity(lvl.id)} className={`p`، `void handleRunEnhancedWarming()} cl`(معطّل شرطياً)، `handleExecuteToday(plan.accountId)}`(معطّل شرطياً)، `handleDeletePlan(plan.accountId)} c`(معطّل شرطياً) |
| `src/components/modules/GrowthBoostView.tsx` | 13 | `onChangeSubModule(tab.id)} classNam`، `ربط بوت في الخزينة`، `{ setPostBusy(true); setPostError('`(معطّل شرطياً)، `{ setPostBusy(true); setPostError('`(معطّل شرطياً)، `‹ديناميكي›`, ‹ديناميكي›); awa`، `{ setBoostBusy(true); setBoostError`(معطّل شرطياً)، `{ const options = pollOptionsText .`(معطّل شرطياً)، `{ setVoteBusy(true); setVoteError('`(معطّل شرطياً)، `{ setJlBusy(true); setJlError(''); `(معطّل شرطياً) |
| `src/components/modules/InfrastructureView.tsx` | 11 | `onChangeSubModule(tab.id)} classNam`، `فحص جميع البروكسيات`(معطّل شرطياً)، `handleDeleteProxy(px.id)} aria-labe`، `{ setBlBusy(true); try { const res `(معطّل شرطياً)، `{ setBlBusy(true); setBlBulkNotice(`(معطّل شرطياً)، `‹ديناميكي›`, ‹ديناميكي›); await onR`، `handleUpdateSchedule(‹ديناميكي›)} c`(معطّل شرطياً)، `{ const nextDays = active ? schedul`(معطّل شرطياً)، `تشفير وتنزيل النسخة` |
| `src/components/modules/OperatorAuthModal.tsx` | 6 | `إغلاق نافذة المصادقة`، `‹ديناميكي›} className={`min-h-[38px`، `‹ديناميكي›} className={`min-h-[38px` |
| `src/components/modules/OutreachInboxView.tsx` | 14 | `onChangeSubModule(tab.id)} classNam`، `إلغاء التحديد`، `0) && dmQueue.length === 0 && leads`(معطّل شرطياً)، `handleSendRealDm(lead)} className="`(معطّل شرطياً)، `{ setNeuroBusy(true); setNeuroMsg('`(معطّل شرطياً)، `{ setSeqSaving(true); setSeqError('`(معطّل شرطياً)، `{ setArSaving(true); setArMsg(''); `(معطّل شرطياً)، `{ setActiveThreadId(t.id); if (t.un`، `{ const targetVal = activeThread.le`، `{ setNotesSaving(true); try { const`(معطّل شرطياً) |
| `src/components/modules/PlatformView.tsx` | 2 | `onChangeSubModule(t.id)} className=`، `void loadOverview()} className="min` |
| `src/components/modules/ProxyPoolCheckerPanel.tsx` | 4 | `‹ديناميكي› ‹ديناميكي›`(معطّل شرطياً)، `setFilter(tab.id)} className={`px-2`، `تصدير الفريدة فقط (TXT)`(معطّل شرطياً)، `حفظ الفريدة بالخزنة`(معطّل شرطياً) |
| `src/components/modules/SmsRegistrationPanel.tsx` | 7 | `handleSaveProviderKey(false)} class`(معطّل شرطياً)، `فحص الرصيد`(معطّل شرطياً)، `handleSaveProviderKey(true)} classN`(معطّل شرطياً)، `loadSmsData(provider)} className="m`، `handlePollCode(task.id)} className=`(معطّل شرطياً)، `handleCancelActivation(task.id)} cl`(معطّل شرطياً) |
| `src/components/modules/SystemSettingsPanel.tsx` | 5 | `‹ديناميكي› ‹ديناميكي›`(معطّل شرطياً)، `فحص تحديثات العميل`(معطّل شرطياً)، `handleClearStoredKey('captcha')} cl`، `handleClearStoredKey('ai')} classNa` |
| `src/components/modules/WarmerAndScraperView.tsx` | 23 | `onChangeSubModule(tab.id)} classNam`، `إضافة حساب من الخزينة`، `{ const list = warmChannels.split('`(معطّل شرطياً)، `{ setWarmBusy(true); setWarmError('`(معطّل شرطياً)، `{ setAwSaving(true); setAwMsg(''); `(معطّل شرطياً)، `{ const fromId = meshFromId \|\| co`(معطّل شرطياً)، `setMeshRoundAccountIds((prev) => pr`، `{ setMeshRoundBusy(true); setMeshRo`(معطّل شرطياً)، `onChangeSubModule(tab.id)} classNam`، `ربط حساب في الخزينة`، `setExtractionMode(m.id)} className=`، `{ setScrapeBusy(true); setScrapeErr`(معطّل شرطياً) |
| `src/components/modules/accounts/AccountCardDrawer.tsx` | 24 | `إغلاق بطاقة الحساب`، `{ setBusyAction(true); try { await `(معطّل شرطياً)، `{ setBusyAction(true); await apiFet`(معطّل شرطياً)، `إعادة توثيق (12 دقيقة)`(معطّل شرطياً)، `‹ديناميكي›} className="mi`، `setTab(t.id)} className={`min-h-[36`، `handleWarmingAction('assign_plan', `(معطّل شرطياً)، `إظهار كلمة مرور 2FA من الخزينة`(معطّل شرطياً)، `{acc.residentialProxyMode ? 'إلغاء `(معطّل شرطياً)، `استبدال البروكسي تلقائياً`(معطّل شرطياً)، `تغيير البروكسي`(معطّل شرطياً)، `handleWarmingAction('pause')} title`(معطّل شرطياً) |
| `src/components/modules/accounts/AccountConverterBotsPanel.tsx` | 12 | `String Sessions (.txt)`(معطّل شرطياً)، `handleStructuredExport('csv')} clas`(معطّل شرطياً)، `handleStructuredExport('json')} cla`(معطّل شرطياً)، `{convRawInput.trim() ? 'تحويل النص `(معطّل شرطياً)، `navigator.clipboard.writeText(item.`، `تطبيق التعديلات الجماعية`(معطّل شرطياً)، `تنفيذ الإجراء الفعلي الآن`(معطّل شرطياً)، `تشفير وتنزيل النسخة الاحتياطية`(معطّل شرطياً)، `فك التشفير واستعادة الحسابات`(معطّل شرطياً)، `تحقق وربط البوت`، `onDeleteBotToken(b.id)} aria-label=` |
| `src/components/modules/accounts/AccountImportModal.tsx` | 10 | `إغلاق نافذة الاستيراد`، `‹ديناميكي›} className={`min-h-[40px`، `setFingerprintSeed((s) => s + 1)} c`، `{busy ? 'جاري الاتصال...' : phoneSt`(معطّل شرطياً)، `تحديث الرمز`(معطّل شرطياً)، `تصدير الأخطاء CSV` |
| `src/components/modules/accounts/AccountJanitorModal.tsx` | 9 | `إغلاق`، `setScope(opt.id)} className={`min-h`، `‹ديناميكي› ‹ديناميكي›`، `إلغاء`، `تصدير CSV`، `setStep((s) => (s > 1 ? ((s - 1) as`(معطّل شرطياً)، `setStep((s) => (s + 1) as 1 \| 2 \|`، `بدء التنظيف الآن (‹ديناميكي›)`(معطّل شرطياً) |
| `src/components/modules/accounts/AccountLogsSettingsPanel.tsx` | 6 | `setSubTab(t.id)} className={`min-h-`، `تصدير السجل CSV`(معطّل شرطياً)، `handleDownloadSummaryReport('csv')}`، `handleDownloadSummaryReport('json')`، `حفظ مصفوفة الصلاحيات`(معطّل شرطياً) |
| `src/components/modules/accounts/AccountProfileStudioPanel.tsx` | 14 | `setApplyScope('single')} className=`، `setApplyScope('bulk')} className={``، `void handleRunBulkStudio()} classNa`(معطّل شرطياً)، `setUsername( generateUniqueUsername`، `توليد صورة PNG (Canvas)`، `{busy ? 'جاري الإرسال...' : draftMo`(معطّل شرطياً)، `setDraftItems([])} className="min-h`، `تنفيذ المسودة المعتمدة إلى تيليغرام`(معطّل شرطياً)، `handleDeleteGalleryPhoto(p.id)} cla`(معطّل شرطياً)، `handleRollbackProfile(h.id)} classN`(معطّل شرطياً)، `{applyScope === 'bulk' ? 'تطبيق الخ`(معطّل شرطياً)، `handleDeleteTemplate(tpl.id)} aria-` |
| `src/components/modules/accounts/AccountSecurityCheckerPanel.tsx` | 19 | `setSection(t.id)} className={`min-h`، `إرسال الأقل من 70% للتسخين الجماعي `(معطّل شرطياً)، `تصدير التقرير CSV`، `handleQuickSpamAppeal(acc.id)} clas`(معطّل شرطياً)، `فحص الروابط عبر تيليغرام`(معطّل شرطياً)، `فحص وجود الأرقام على تيليغرام`(معطّل شرطياً)، `استبدال تلقائي للبروكسي المعطوب (‹د`(معطّل شرطياً)، `تدقيق الجلسات الغريبة لكل الحسابات `(معطّل شرطياً)، `setAuditToast('')} className="text-`، `handleTerminateAccountOthers(acc.id`(معطّل شرطياً)، `تنفيذ (‹ديناميكي›`(معطّل شرطياً)، `إظهار كلمة مرور 2FA المخزنة`(معطّل شرطياً) |
| `src/components/modules/accounts/AccountsOverviewHeader.tsx` | 10 | `onOpenImportModal('phone')} classNa`، `onOpenImportModal('qr')} className=`، `onOpenImportModal('session')} class`، `onOpenImportModal('batch')} classNa`، `onSelectCounterFilter(isActive ? 'a`، `onSelectCounterFilter('all')} class`، `handleResolveAlert(alert, 'confirm'`(معطّل شرطياً)، `handleResolveAlert(alert, 'terminat`(معطّل شرطياً)، `handleResolveAlert(alert, 'dismiss'`(معطّل شرطياً) |
| `src/components/modules/accounts/AccountsTableExplorer.tsx` | 62 | `‹ديناميكي›); setPage(1); }} classNa`، `‹ديناميكي›); setPage(1); }} classNa`، `handleDeleteFolder(f.id)} className`، `setNewFolderOpen((v) => !v)} classN`، `حفظ المجلد`(معطّل شرطياً)، `setAdvFiltersOpen((v) => !v)} class`، `setColPickerOpen((v) => !v)} classN`، `setColPickerOpen(false)} aria-label`، `setSaveViewOpen((v) => !v)} classNa`، `حفظ العرض الحالي`(معطّل شرطياً)، `setSaveViewOpen(false)} className="`، `handleApplyView(v)} className="px-2` |
| `src/components/modules/growth/AdderToolsPanels.tsx` | 8 | `void runDirect()} className="h-9 px`(معطّل شرطياً)، `void retrySelected()} className="h-`(معطّل شرطياً)، `void blacklistSelected()} className`(معطّل شرطياً)، `window.print()} className="h-8 px-3`، `void loadAnalytics(‹ديناميكي›)} cla`، `void loadAnalytics(‹ديناميكي›)} cla`، `void loadAnalytics(‹ديناميكي›)} cla`، `‹ديناميكي›} className="text-[11px] ` |
| `src/components/modules/growth/GrowthDashboardPanel.tsx` | 5 | `onNavigateSub('campaign-builder')} `، `onNavigateSub('methods')} className`، `onNavigateSub('join-requests')} cla`، `void load()} className="min-h-[36px`، `onNavigateSub('destinations')} clas` |
| `src/components/modules/growth/GrowthDestinationsAndLinksPanel.tsx` | 14 | `إضافة وحفظ الوجهة`، `void inspectLive(d.id)} disabled=‹د`، `void cleanService(d.id)} disabled=‹`، `‹ديناميكي›`, { method: 'DE`، `void load()} className="text-xs tex`، `حفظ رابط الدعوة محلياً`، `void createLiveLink()} className="h`(معطّل شرطياً)، `void bulkCreate()} className="h-9 p`(معطّل شرطياً)، `void showQr(l.id)} aria-label=‹دينا`، `‹ديناميكي›/revoke-live`, { method: `، `‹ديناميكي›`, ‹ديناميكي›);`، `{ const r = await apiFetch('/api/gr`(معطّل شرطياً) |
| `src/components/modules/growth/GrowthDirectInvitePanel.tsx` | 5 | `void runSmartScore()} className="h-`(معطّل شرطياً)، `toggleRole(role)} className={`px-2.`، `void runDryRun()} className="min-h-`(معطّل شرطياً)، `void launchCampaign()} className="m`(معطّل شرطياً)، `void moveFallback(lead.id, !lead.in` |
| `src/components/modules/growth/GrowthJoinRequestsPanel.tsx` | 10 | `void bulkDecide(selectedIds.length `(معطّل شرطياً)، `void bulkDecide(selectedIds.length `(معطّل شرطياً)، `إضافة طلب للطابور`، `toggleScript(code)} className={`px-`، `void runAutoProcess()} className="h`، `void testBot()} className="flex-1 h`(معطّل شرطياً)، `void liveDecide(true)} className="p`(معطّل شرطياً)، `void liveDecide(false)} className="`(معطّل شرطياً)، `void bulkDecide([req.id], 'approved`، `void bulkDecide([req.id], 'rejected` |
| `src/components/modules/growth/GrowthResultsAndCompliancePanel.tsx` | 9 | `void sendFeedback()} className="h-9`، `void save()} className="h-9 px-4 ro`، `setBulkOpen((v) => !v)} className="`، `إضافة`، `void runBulkImport()} className="h-`، `setBulkOpen(false)} className="h-8 `، `‹ديناميكي›`, { method: 'DEL`، `void save(p)} className={`h-8 px-3 ` |
| `src/components/modules/growth/LiveCampaignMonitor.tsx` | 5 | `void fetchAudit()} className="h-8 p`، `(onToggleTask ? onToggleTask(t.id) `(معطّل شرطياً)، `void sendControl(t.id, 'skip_target`(معطّل شرطياً)، `void sendControl(t.id, 'force_switc`(معطّل شرطياً)، `onDeleteTask(t.id)} className="h-7 ` |
| `src/components/modules/growth/RotationControlPanel.tsx` | 13 | `void loadAll()} disabled=‹ديناميكي›`، `void resetCounters()} className="mi`، `void saveConfig( { rotationProfile:`(معطّل شرطياً)، `void saveConfig(‹ديناميكي›, `تم اخت`(معطّل شرطياً)، `setSortBy(s.id)} className={`px-2 p`، `void moveItem(acc.id, -1)} classNam`، `void moveItem(acc.id, 1)} className`، `void runQueueAction(acc.id, 'promot`، `void runQueueAction(acc.id, 'skip')`، `void runQueueAction(acc.id, acc.pau`، `void runQueueAction(acc.id, 'exclud`، `void resetCounters(acc.id)} classNa` |
| `src/components/modules/ops/AnalyticsOperationsPanel.tsx` | 5 | `{ const res = await apiFetch('/api/`، `{ const res = await apiFetch('/api/`، `‹ديناميكي›`, { method: 'PO`، `void downloadCsv(kind, lbl)} classN`، `downloadJson(`$‹ديناميكي›-$‹ديناميك` |
| `src/components/modules/ops/BatchCreatorPanel.tsx` | 2 | `ربط حساب MTProto`، `‹ديناميكي› {busy ? 'جاري الإنشاء عل`(معطّل شرطياً) |
| `src/components/modules/ops/DataQualityPipelinePanel.tsx` | 8 | `handleRunPipeline(true)} className=`(معطّل شرطياً)، `handleRunPipeline(false)} className`(معطّل شرطياً)، `handleUndo(r.id)} className="min-h-`، `حفظ الشريحة`، `‹ديناميكي›`, { method: 'DELETE'`، `إضافة إلى الاستبعاد الشامل`، `‹ديناميكي›`, { method: 'DELET`، `تنفيذ المحو` |
| `src/components/modules/ops/GrowthHubExtensionsPanel.tsx` | 28 | `setNotice('')} className="text-emer`، `إضافة وجهة`، `‹ديناميكي›`, { method: 'DE`، `حفظ رابط الدعوة`، `updateLinkStats(l, ‹ديناميكي›)} tit`، `updateLinkStats(l, ‹ديناميكي›)} a`، `showQr(l.id)} aria-label=‹ديناميكي›`، `حفظ قاعدة الإعادة`، `{ const aid = liveAccountId \|\| co`(معطّل شرطياً)، `‹ديناميكي›/toggle`, { me`، `‹ديناميكي›`, { method: '`، `اختبار التحويل` |
| `src/components/modules/ops/HealthPolicyPanel.tsx` | 2 | `‹ديناميكي›); if` |
| `src/components/modules/ops/InboxCrmPipelinePanel.tsx` | 11 | `setNewChatOpen((v) => !v)} classNam`، `setViewMode('kanban')} className={``، `setViewMode('list')} className={`px`، `setNewChatOpen(false)} className="h`، `setSmartView(id)} className={`min-h`، `{ setEditingThreadId(item.thread.id`، `void updateMeta( item.thread.id, { `، `setEditingThreadId('')} className="`، `{ await updateMeta( editingThreadId`، `{ await updateMeta(editingThreadId,` |
| `src/components/modules/ops/OutreachCrmExtensionsPanel.tsx` | 6 | `حفظ القالب`، `setCatFilter(id)} className={`px-2 `، `‹ديناميكي›`, { method: 'DE`، `حفظ القاعدة`، `‹ديناميكي›`,` |
| `src/components/modules/ops/PlatformIntegrationsPanel.tsx` | 10 | `إنشاء مفتاح بنطاق محدد`، `‹ديناميكي›/revoke`, { method`، `إضافة نقطة Webhook`، `‹ديناميكي›/test`, { method:`، `‹ديناميكي›`, { method: 'DELE`، `setAgentProfile(id)} className={`px`، `{ setNotifBusy(true); setError('');`(معطّل شرطياً) |
| `src/components/modules/ops/ProxyHubExtensionsPanel.tsx` | 8 | `handleSmartDistribute(true)} classN`(معطّل شرطياً)، `handleSmartDistribute(false)} class`(معطّل شرطياً)، `void load()} aria-label="تحديث مجمع`، `إضافة مجمع`، `handleDeletePool(p.id)} aria-label=`، `حفظ مزود البروكسي`، `handleDeleteProvider(pr.id)} aria-l`، `void load()} className="text-xs tex` |
| `src/components/modules/ops/WorkflowAndAlertsPanel.tsx` | 11 | `setNotice('')} className="font-semi`، `toggleCatalogStep(step)} className=`، `إنشاء سلسلة العمل`(معطّل شرطياً)، `‹ديناميكي›/run`, ‹ديناميكي›)`، `‹ديناميكي›`, ‹ديناميكي›);`، `setLastTrace(null)} className="text`، `حزمة الدعم (بدون أسرار)`، `إضافة تنبيه تشغيلي`، `updateAlertStatus(a.id, 'acknowledg`، `updateAlertStatus(a.id, 'snoozed')}`، `updateAlertStatus(a.id, 'resolved')` |
| `src/components/modules/platform/ApprovalsAndAuditPanel.tsx` | 3 | `تقديم طلب موافقة`(معطّل شرطياً)، `handleDecision(req.id, 'approved')}`(معطّل شرطياً)، `handleDecision(req.id, 'rejected')}`(معطّل شرطياً) |
| `src/components/modules/platform/PlatformRbacPanel.tsx` | 2 | `حفظ الدور المخصص`(معطّل شرطياً)، `handleDeleteRole(r.id)} className="`(معطّل شرطياً) |
| `src/components/modules/platform/PlatformUsersPanel.tsx` | 11 | `حفظ كلمة المرور`(معطّل شرطياً)، `handleToggleRequireAuth(false)} cla`(معطّل شرطياً)، `handleToggleRequireAuth(true)} clas`(معطّل شرطياً)، `تعطيل TOTP لهذا الحساب`(معطّل شرطياً)، `تأكيد وتفعيل`(معطّل شرطياً)، `إعداد وتفعيل TOTP الآن`(معطّل شرطياً)، `إضافة المشغّل للمساحة`(معطّل شرطياً)، `توليد رمز الدعوة`(معطّل شرطياً)، `handleUpdateMember(m.id, ‹ديناميكي›`(معطّل شرطياً)، `handleRevokeInvitation(inv.id)} cla`(معطّل شرطياً)، `handleRevokeSession(s.id)} classNam`(معطّل شرطياً) |
| `src/components/modules/platform/WorkspacesPanel.tsx` | 4 | `إنشاء المساحة`(معطّل شرطياً)، `onSwitchWorkspace(ws.id)} className`(معطّل شرطياً)، `handleToggleArchive(ws)} className=`(معطّل شرطياً)، `0} title={(ws.accountCount ?? 0) > `(معطّل شرطياً) |
| `src/components/modules/scraper/ScraperCleanerAndExportsPanel.tsx` | 13 | `setSubTab(tab.id)} className={`min-`، `{ const csv = buildBomCsv(cleanerRe`، `void handleSaveExportRecord(`منظّف `، `void handleSaveToLeadsDb(cleanerRes`، `setMergeFiles([])} className="min-h`، `setMergeFiles((prev) => prev.filter`، `{ const csv = buildBomCsv(mergerRes`، `void handleSaveExportRecord(mergeNa`، `void handleDownloadSelectedZip()} c`، `void loadExports()} className="min-`، `‹ديناميكي›`, { met`، `‹ديناميكي›} className="p-1.5 rounde` |
| `src/components/modules/scraper/ScraperDashboardPanel.tsx` | 7 | `onNavigateTab('members-chat')} clas`، `onNavigateTab('geo-radar')} classNa`، `onNavigateTab('databases')} classNa`، `onNavigateTab('jobs')} className="m`، `void loadDashboard()} className="mi`، `onNavigateTab('settings')} classNam`، `onNavigateTab('jobs')} className="t` |
| `src/components/modules/scraper/ScraperDatabasesPanel.tsx` | 13 | `setWipeOpen(true)} className="text-`، `void handleCreate()} className="min`، `handleExportDb(db.id, 'xlsx')} clas`، `handleExportDb(db.id, 'csv')} class`، `void handleDelete(db)} aria-label=‹`، `void handleMerge()} className="w-fu`، `void handleSubtract()} className="w`، `void handleSplit()} className="w-fu`، `openEdit(l)} className="px-2 py-1 r`، `setEditingLead(null)} className="mi`، `void saveEdit()} className="min-h-[`، `‹ديناميكي›} className="min-h-[38px]` |
| `src/components/modules/scraper/ScraperImportExportPanel.tsx` | 4 | `void handleImportSubmit()} classNam`(معطّل شرطياً)، `triggerExport('xlsx')} className="m`، `triggerExport('csv')} className="mi`، `triggerExport('json')} className="m` |
| `src/components/modules/scraper/ScraperJobBuilderWizard.tsx` | 15 | `ربط حساب في الخزينة`، `setStep(s.id)} className={`min-h-[3`، `setMode(m.id)} className={`text-rig`، `setReactionEmoji('')} className={`p`، `setReactionEmoji(em)} className={`p`، `void handlePrecheckInvites()} class`(معطّل شرطياً)، `setTimeWindow(w.id)} className={`mi`، `void handleSavePreset()} className=`، `applyPreset(p)} className="font-med`، `void handleRunPresetNow(p)} classNa`، `void handleDeletePreset(p.id)} aria`، `setStep((s) => Math.max(1, s - 1))}` |
| `src/components/modules/scraper/ScraperJobsQueuePanel.tsx` | 14 | `void loadJobs()} className="min-h-[`، `openLiveFilterModal(job)} title="تع`، `setSummaryJob(job)} className="px-2`، `void act(job.id, 'pause')} aria-lab`، `void act(job.id, 'resume')} aria-la`، `void act(job.id, 'cancel')} aria-la`، `void act(job.id, 'retry')} aria-lab`، `void remove(job.id)} aria-label=‹دي`، `setEditingJob(null)} className="p-1`، `setEditingJob(null)} className="min`، `void handleSaveLiveFilters()} class`(معطّل شرطياً)، `setSummaryJob(null)} className="p-1` |
| `src/components/modules/scraper/ScraperTargetsAndSettingsPanels.tsx` | 4 | `void handleSync()} className="min-h`(معطّل شرطياً)، `void handleCreateGroup()} className`، `void handleDeleteGroup(g.id)} aria-`، `void handleSave()} className="min-h`(معطّل شرطياً) |

---

## 8. توثيق حالات التفاعل والواجهة (Interaction States Documentation)

| الحالة | أين تظهر وكيف تُطبَّق في الكود المصدري |
| --- | --- |
| **Default** | الغلاف `App.tsx` يفتح على `12.1` مع `executionMode='balanced'` و`workspaceId='ws-default'`. |
| **Empty** | `AccountsTableExplorer` (0 حسابات)، `ScraperDatabasesPanel` (0 قواعد/سجلات)، `RotationControlPanel` (`لا توجد حسابات نشطة في طابور التدوير حالياً.`)، `LiveCampaignMonitor` (`لا توجد أحداث تدقيق مسجلة بعد`)، `AccountVaultView` Contacts Modal (`لا توجد جهات اتصال محفوظة`). |
| **Loading / Processing** | `App.tsx:642` (`جاري تحميل قاعدة البيانات...`)، حالات `busy/submitting/checkingInvites/contactsBusy` تُعطّل الأزرار وتغير النص إلى `جاري التحقق...` / `جاري الفحص...` / `جاري المزامنة...`. |
| **Success** | رسائل خضراء `bg-emerald-50 border-emerald-200 text-emerald-800` (مثل `OperatorAuthModal`, `AccountsTableExplorer`, `RotationControlPanel`, `AccountVaultView`). |
| **Error** | شريط علوي `role="alert"` في `App.tsx:627` (`actionError`) + رسائل `bg-rose-50 border-rose-200 text-rose-800` داخل النماذج والنوافذ. |
| **Warning** | تحذير أمان تصدير الجلسة (`AccountVaultView.tsx:757`)، تحذير تجاوز Duty Cycle عند أقل من 4 حسابات (`RotationControlPanel.tsx:354`)، شارة التأخير التكيّفي (`LiveCampaignMonitor.tsx:267`). |
| **Disabled / Read-only** | زر `إيقاف طارئ شامل` معطّل عند `!hasRunningTasks`، `textarea` `readOnly` في `Export Session Modal`، أزرار السابق في الخطوة 1 أو أثناء التنفيذ في `AccountJanitorModal`. |
| **Permission Denied** | شاشة القفل الإلزامي عند `401 authRequired` (`App.tsx:646`) + اعتراض `apiClient.ts:98–106` + ردود `403` من `enforceSensitivePermission` في الخادم (18 فحصاً). |
| **Confirmation** | Double-Confirmation لكتابة `DELETE_ALL` في `ScraperDatabasesPanel.tsx:394` قبل المسح الشامل. |
| **Partial Results** | `Bulk Operation Results Modal` (5.8) يعرض نتيجة كل حساب `ok: true/false` منفصلاً؛ `AccountImportModal` يوفر `تصدير الأخطاء CSV`. |
| **Live Streaming (SSE)** | `EventSource('/api/events')` في `App.tsx:222`, `AccountJanitorModal.tsx`, `AccountProfileStudioPanel.tsx`, `LiveCampaignMonitor.tsx`. |

### خريطة رصد الحالات عبر ملفات المكونات:
| الحالة | عدد الملفات التي تتضمنها فعلياً (من 60) |
| --- | ---: |
| `loading / busy / pending` | 49 ملفاً |
| `error / role="alert"` | 54 ملفاً |
| `success / notice / feedback` | 39 ملفاً |
| `empty state` | 50 ملفاً |
| `warning / amber / orange` | 41 ملفاً |
| `confirm / DELETE_ALL` | 8 ملفاً |
| `permission / role / 403` | 21 ملفاً |
| `readOnly / disabled` | 48 ملفاً |
| `export CSV / XLSX / JSZip` | 26 ملفاً |
| `SSE / EventSource` | 5 ملفاً |

---

## 9. مخططات تدفقات العمل End-to-End (Mermaid Flow Diagrams)

### 9.1 تدفق المصادقة، TOTP، وتفعيل الدعوة
```mermaid
sequenceDiagram
  participant U as المستخدم
  participant A as App.tsx / apiClient.ts
  participant M as OperatorAuthModal
  participant S as /api/platform/auth/*
  U->>A: فتح التطبيق
  A->>S: GET /api/state
  S-->>A: 401 authRequired (إن كان القفل مفعّلاً)
  A->>M: فتح نافذة الدخول (بدون زر إغلاق X)
  alt تبويب تسجيل الدخول
    U->>M: بريد + كلمة مرور + (TOTP اختياري)
    M->>S: POST /api/platform/auth/login
    S-->>M: token + activeWorkspaceId (أو 401/403 رسالة خطأ)
    M->>A: setInMemorySessionToken + refreshState()
  else تبويب تفعيل دعوة برمز
    U->>M: inviteToken + displayName + password(8+)
    M->>S: POST /api/platform/invitations/accept
    S-->>M: تم التفعيل -> التبديل التلقائي لتبويب تسجيل الدخول
  end
```

### 9.2 تدفق السحب 6 خطوات → الطابور → الملخص → تسليم الجمهور
```mermaid
flowchart TD
  S1["5.1 الخطوة 1: اختيار وضع من 13 + إدخال الروابط"] --> Pre["فحص مسبق للروابط (POST check-invites)"]
  Pre --> S2["الخطوة 2: النافذة الزمنية وعمق المسح"]
  S2 --> S3["الخطوة 3: الحد الأقصى + outputMode + sortOrder"]
  S3 --> S4["الخطوة 4: 8 فلاتر + كلمات محظورة + قوالب Presets"]
  S4 --> S5["الخطوة 5: اختيار الحسابات المتصلة"]
  S5 --> Val{"بيانات مكتملة؟"}
  Val -- "لا روابط" --> S1
  Val -- "لا حسابات" --> S5
  Val -- "نعم" --> S6["الخطوة 6: اسم المهمة + قاعدة الهدف + تشغيل / Dry-Run"]
  S6 --> Q["5.7 طابور المهام الحية (إيقاف/استئناف/إلغاء/إعادة/حذف)"]
  Q --> C9["Modal تعديل الفلاتر للدفعات التالية (C9)"]
  Q --> C11["Modal ملخص النتيجة (C11)"]
  C11 -->|"تسليم لـ 7.1"| Adder["النمو والدعوة (campaign-builder)"]
  C11 -->|"تسليم لـ 8.1"| DM["المراسلة المباشرة (dm-campaigns)"]
```

### 9.3 تدفق حملة النمو الحية مع الإيقاف والتبديل والخطأ وإعادة المحاولة
```mermaid
flowchart TD
  Setup["7.1 GrowthDirectInvitePanel: الوجهة + 10 خيارات أمان + Dry-Run"] --> Score["جدول نقاط الأوزان الـ5 (30/25/20/15/10) + Ramp-Up"]
  Score --> Launch["إطلاق الحملة (POST /api/growth/...)"]
  Launch --> Mon["LiveCampaignMonitor + SSE"]
  Mon --> Ctrl{"تحكم المشغّل"}
  Ctrl -->|"Pause/Resume"| Mon
  Ctrl -->|"Skip Target"| Mon
  Ctrl -->|"Force Switch"| Mon
  Ctrl -->|"Speed 0.5x-3.0x"| Mon
  Mon --> Err{"حدوث خطأ / FloodWait؟"}
  Err -- "نعم" --> Fail["تسجيل في FailedTargetsManagerPanel + زيادة adaptiveDelayMultiplier"]
  Fail --> Retry["إعادة محاولة / حظر adder_only / تصدير CSV"]
  Retry --> Mon
  Mon --> Kill["TopCommandBar: إيقاف طارئ شامل (Kill-Switch)"]
  Kill --> Resume["استئناف العمليات"]
```

### 9.4 تدفق تنظيف الحسابات (Janitor) مع الإيقاف المؤقت والنتائج الجزئية
```mermaid
flowchart LR
  J1["خطوة 1: النطاق"] --> J2["خطوة 2: الخيارات + الاستثناءات"]
  J2 --> J3["خطوة 3: تأكيد البدء (account_busy_lock)"]
  J3 --> J4["خطوة 4: بث SSE حي"]
  J4 --> Pause["إيقاف مؤقت / استئناف"]
  Pause --> J4
  J4 --> Done["جدول النتائج + تصدير CSV + إغلاق"]
```

---

## 10. التصميم المتجاوب لكل شاشة (Desktop / Tablet / Mobile)

### 10.1 القواعد المعمارية للتجاوب في المشروع
- **Desktop (`>= 1024px / lg:`):** `SidebarNav` ثابت بعرض `w-72`، `TopCommandBar` بارتفاع `h-16`، محتوى `max-w-7xl mx-auto p-8 pb-10`. يظهر شريط Telemetry (`Ping/Threads/Memory`) في `xl: (>= 1280px)`.
- **Tablet (`768px – 1023px / md:`):** يُخفى الـ Sidebar ويُستبدل بـ `MobileBottomNav` (5 أزرار بارتفاع `h-14`) + زر `[=]` في الهيدر، مع بقاء مبدل سرعة التشغيل `آمن|متوازن|سريع` مرئياً في `TopCommandBar`.
- **Mobile (`< 768px`):** `TopCommandBar` بارتفاع `h-14` يُخفي `/القسم` وزر المشغّل ومبدل السرعة (الذي ينتقل لأعلى درج `SidebarNav` بـ `md:hidden`). جميع النماذج تتحول لعمود واحد `grid-cols-1`، والنوافذ السفلية في الوحدة 1 تستخدم `rounded-t-3xl items-end sm:items-center`.

### 10.2 خريطة الـ Breakpoints والشبكات الفعلية حسب الشاشة
| الوحدة / المكون | Desktop (`lg:/xl:`) | Tablet (`md:/sm:`) | Mobile (`<640px`) |
| --- | --- | --- | --- |
| `src/components/MobileBottomNav.tsx` | `يرث` | `يرث` | `grid-cols-5` |
| `src/components/SidebarNav.tsx` | `يرث` | `يرث` | `grid-cols-3` |
| `src/components/modules/AccountVaultView.tsx` | `lg:grid-cols-5` | `sm:grid-cols-2` | `grid-cols-1` |
| `src/components/modules/AdderEngineView.tsx` | `يرث` | `md:grid-cols-3, sm:grid-cols-2, sm:grid-cols-3` | `grid-cols-1` |
| `src/components/modules/AnalyticsView.tsx` | `يرث` | `sm:grid-cols-2, sm:grid-cols-3, sm:grid-cols-5` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/AudienceLabView.tsx` | `lg:grid-cols-2, lg:grid-cols-4, lg:grid-cols-5` | `sm:grid-cols-2, sm:grid-cols-3` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/BatchJoinerPanel.tsx` | `lg:grid-cols-3` | `sm:grid-cols-2` | `grid-cols-1` |
| `src/components/modules/CommandCenterView.tsx` | `lg:grid-cols-4, lg:grid-cols-5` | `md:grid-cols-3, sm:grid-cols-12, sm:grid-cols-3` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/FingerprintsDbPanel.tsx` | `lg:grid-cols-4` | `sm:grid-cols-2` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/GradualWarmingPanel.tsx` | `lg:grid-cols-3` | `sm:grid-cols-2, sm:grid-cols-3, sm:grid-cols-4` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/GrowthBoostView.tsx` | `يرث` | `sm:grid-cols-2, sm:grid-cols-3` | `grid-cols-1` |
| `src/components/modules/InfrastructureView.tsx` | `lg:grid-cols-7` | `sm:grid-cols-3, sm:grid-cols-4` | `grid-cols-1` |
| `src/components/modules/OperatorAuthModal.tsx` | `يرث` | `يرث` | `grid-cols-2` |
| `src/components/modules/OutreachInboxView.tsx` | `lg:grid-cols-3` | `sm:grid-cols-2, sm:grid-cols-3, sm:grid-cols-4` | `grid-cols-1` |
| `src/components/modules/ProxyPoolCheckerPanel.tsx` | `lg:grid-cols-12` | `sm:grid-cols-3, sm:grid-cols-5` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/SmsRegistrationPanel.tsx` | `lg:grid-cols-3` | `sm:grid-cols-2, sm:grid-cols-3` | `grid-cols-1` |
| `src/components/modules/SystemSettingsPanel.tsx` | `lg:grid-cols-12, lg:grid-cols-4, lg:grid-cols-5` | `sm:grid-cols-2` | `grid-cols-1` |
| `src/components/modules/WarmerAndScraperView.tsx` | `يرث` | `sm:grid-cols-2, sm:grid-cols-3, sm:grid-cols-4` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/accounts/AccountCardDrawer.tsx` | `يرث` | `sm:grid-cols-2, sm:grid-cols-3` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/accounts/AccountConverterBotsPanel.tsx` | `lg:grid-cols-6` | `md:grid-cols-2, sm:grid-cols-2, sm:grid-cols-3` | `grid-cols-1` |
| `src/components/modules/accounts/AccountImportModal.tsx` | `يرث` | `sm:grid-cols-2, sm:grid-cols-3, sm:grid-cols-4` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/accounts/AccountJanitorModal.tsx` | `يرث` | `sm:grid-cols-3` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/accounts/AccountLogsSettingsPanel.tsx` | `lg:grid-cols-3` | `md:grid-cols-2, md:grid-cols-3, sm:grid-cols-2, sm:grid-cols-4` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/accounts/AccountProfileStudioPanel.tsx` | `lg:grid-cols-2, lg:grid-cols-3, lg:grid-cols-4` | `sm:grid-cols-2, sm:grid-cols-3, sm:grid-cols-4` | `grid-cols-1` |
| `src/components/modules/accounts/AccountSecurityCheckerPanel.tsx` | `lg:grid-cols-2, lg:grid-cols-4, lg:grid-cols-5` | `sm:grid-cols-2, sm:grid-cols-4` | `grid-cols-1` |
| `src/components/modules/accounts/AccountsOverviewHeader.tsx` | `lg:grid-cols-8` | `sm:grid-cols-4` | `grid-cols-2` |
| `src/components/modules/accounts/AccountsTableExplorer.tsx` | `lg:grid-cols-6` | `sm:grid-cols-2` | `grid-cols-1, grid-cols-2, grid-cols-3` |
| `src/components/modules/growth/AdderToolsPanels.tsx` | `يرث` | `md:grid-cols-3, sm:grid-cols-3, sm:grid-cols-5` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/growth/GrowthDashboardPanel.tsx` | `lg:grid-cols-2, lg:grid-cols-6` | `sm:grid-cols-3` | `grid-cols-1, grid-cols-2, grid-cols-3` |
| `src/components/modules/growth/GrowthDestinationsAndLinksPanel.tsx` | `lg:grid-cols-2, lg:grid-cols-3` | `md:grid-cols-2, sm:grid-cols-4` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/growth/GrowthDirectInvitePanel.tsx` | `lg:grid-cols-4` | `sm:grid-cols-2, sm:grid-cols-3, sm:grid-cols-4, sm:grid-cols-6` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/growth/GrowthJoinRequestsPanel.tsx` | `يرث` | `sm:grid-cols-4, sm:grid-cols-5` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/growth/GrowthResultsAndCompliancePanel.tsx` | `lg:grid-cols-3` | `sm:grid-cols-12, sm:grid-cols-2, sm:grid-cols-3, sm:grid-cols-4` | `grid-cols-1, grid-cols-2, grid-cols-3` |
| `src/components/modules/growth/LiveCampaignMonitor.tsx` | `يرث` | `sm:grid-cols-4` | `grid-cols-2` |
| `src/components/modules/growth/RotationControlPanel.tsx` | `lg:grid-cols-2, lg:grid-cols-4, lg:grid-cols-5` | `sm:grid-cols-2, sm:grid-cols-4` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/ops/AnalyticsOperationsPanel.tsx` | `lg:grid-cols-2, lg:grid-cols-5` | `sm:grid-cols-3, sm:grid-cols-4` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/ops/BatchCreatorPanel.tsx` | `يرث` | `md:grid-cols-3` | `grid-cols-1` |
| `src/components/modules/ops/DataQualityPipelinePanel.tsx` | `lg:grid-cols-2, lg:grid-cols-6` | `sm:grid-cols-3` | `grid-cols-1, grid-cols-2, grid-cols-3` |
| `src/components/modules/ops/GrowthHubExtensionsPanel.tsx` | `lg:grid-cols-2` | `يرث` | `grid-cols-1, grid-cols-2, grid-cols-3, grid-cols-4` |
| `src/components/modules/ops/HealthPolicyPanel.tsx` | `lg:grid-cols-2` | `sm:grid-cols-4` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/ops/InboxCrmPipelinePanel.tsx` | `xl:grid-cols-8` | `md:grid-cols-4, sm:grid-cols-3, sm:grid-cols-4` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/ops/OutreachCrmExtensionsPanel.tsx` | `lg:grid-cols-2` | `يرث` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/ops/PlatformIntegrationsPanel.tsx` | `lg:grid-cols-2, lg:grid-cols-6` | `sm:grid-cols-2, sm:grid-cols-3` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/ops/ProxyHubExtensionsPanel.tsx` | `lg:grid-cols-2` | `sm:grid-cols-3` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/ops/WorkflowAndAlertsPanel.tsx` | `lg:grid-cols-2` | `يرث` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/platform/ApprovalsAndAuditPanel.tsx` | `يرث` | `sm:grid-cols-3` | `grid-cols-1` |
| `src/components/modules/platform/PlatformRbacPanel.tsx` | `lg:grid-cols-3, lg:grid-cols-5` | `sm:grid-cols-2, sm:grid-cols-3` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/platform/PlatformUsersPanel.tsx` | `lg:grid-cols-2, xl:grid-cols-3` | `sm:grid-cols-2` | `grid-cols-1` |
| `src/components/modules/platform/WorkspacesPanel.tsx` | `lg:grid-cols-5` | `sm:grid-cols-2` | `grid-cols-1` |
| `src/components/modules/scraper/ScraperCleanerAndExportsPanel.tsx` | `lg:grid-cols-5` | `sm:grid-cols-3` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/scraper/ScraperDashboardPanel.tsx` | `lg:grid-cols-3, lg:grid-cols-4` | `يرث` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/scraper/ScraperDatabasesPanel.tsx` | `lg:grid-cols-3` | `sm:grid-cols-4` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/scraper/ScraperImportExportPanel.tsx` | `lg:grid-cols-5` | `sm:grid-cols-3, sm:grid-cols-4` | `grid-cols-1, grid-cols-2` |
| `src/components/modules/scraper/ScraperJobBuilderWizard.tsx` | `lg:grid-cols-3, lg:grid-cols-4` | `sm:grid-cols-2, sm:grid-cols-3, sm:grid-cols-4, sm:grid-cols-6` | `grid-cols-1, grid-cols-2, grid-cols-3` |
| `src/components/modules/scraper/ScraperJobsQueuePanel.tsx` | `يرث` | `sm:grid-cols-4` | `grid-cols-2` |
| `src/components/modules/scraper/ScraperTargetsAndSettingsPanels.tsx` | `يرث` | `sm:grid-cols-2, sm:grid-cols-3` | `grid-cols-1` |

---

## 11. مصفوفة الصلاحيات والأدوار وإظهار الواجهات (Permissions & Roles Matrix)

**المصدر:** `src/engine/platformRbacLogic.ts:10–187` + `server/routes/platformRoutes.ts:646+`.

### 11.1 الأدوار النظامية الـ 5 × الوحدات الـ 15 (`R`=قراءة، `W`=كتابة، `—`=ممنوع)
| الوحدة | Owner | Admin | Supervisor | Operator | Viewer |
| --- | :---: | :---: | :---: | :---: | :---: |
| `accounts_hub` (1) | R/W | R/W | R/W | R | R |
| `proxies_hub` (2) | R/W | R/W | R/W | R | R |
| `warmer` (3) | R/W | R/W | R/W | R/W | R |
| `health_protection` (4) | R/W | R/W | R/W | R | R |
| `scraper` (5) | R/W | R/W | R/W | R/W | R |
| `audience` (6) | R/W | R/W | R/W | R/W | R |
| `adder` (7) | R/W | R/W | R/W | R/W | R |
| `messaging` (8) | R/W | R/W | R/W | R/W | R |
| `publishing` (9) | R/W | R/W | R/W | R/W | R |
| `engagement` (10) | R/W | R/W | R/W | R/W | R |
| `creation_tools` (11) | R/W | R/W | R/W | R/W | R |
| `campaign_orchestrator` (12) | R/W | R/W | R/W | R/W | R |
| `inbox` (13) | R/W | R/W | R/W | R/W | R |
| `analytics` (14) | R/W | R/W | R | R | R |
| `platform` (15) | R/W | R/W | R | — | R |

### 11.2 الصلاحيات الحساسة الـ 7 × الأدوار النظامية
| الصلاحية الحساسة | الخطورة | Owner | Admin | Supervisor | Operator | Viewer |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| `view_phones` | متوسطة | ✅ | ✅ | ✅ | — | — |
| `export_sessions` | حرجة | ✅ | ✅ | — | — | — |
| `view_2fa_secrets` | حرجة | ✅ | — | — | — | — |
| `delete_accounts` | عالية | ✅ | ✅ | — | — | — |
| `transfer_ownership` | حرجة | ✅ | — | — | — | — |
| `bulk_export` | متوسطة | ✅ | ✅ | ✅ | — | — |
| `manage_api_keys` | عالية | ✅ | ✅ | — | — | — |

### 11.3 نقاط الحماية الفعلية `enforceSensitivePermission` في الخادم (18 فحصاً)
- **`server.ts` (9 فحوص):** `unique-export` (`bulk_export`), إضافة/حذف `api_key` (`manage_api_keys`), تصدير جلسة (`export_sessions`), حذف حساب فردي/جماعي (`delete_accounts`), عرض `2FA` جماعي (`view_2fa_secrets`), تصدير نسخة خام (`bulk_export`), استعادة نسخة خام (`transfer_ownership`).
- **`server/routes/accountsRoutes.ts` (9 فحوص):** عرض `2FA` لحساب (`view_2fa_secrets`), حذف جماعي (`delete_accounts`), تحويل دفعة جلسات (`export_sessions`), تصدير منظم (`bulk_export`), تصدير `sessions-zip` و`string-sessions-txt` (`export_sessions`), نسخة احتياطية مشفرة (`bulk_export` + `export_sessions`), استعادة مشفرة (`delete_accounts`).
- **ملاحظة UI مهمة:** القائمة الجانبية `SidebarNav.tsx` تعرض حالياً جميع الوحدات الـ 15 دون إخفاء العناصر حسب دور المشغّل؛ المنع الفعلي يظهر عند استدعاء API المحمي (`403`) أو القفل الإلزامي (`401`).

---

## 12. جرد المكونات المشتركة وإعادة استخدامها (Shared Components Inventory)

### 12.1 مكونات مستوردة في أكثر من ملف (`>= 2` ملف أب)
| المكون المشترك | الملفات المستخدِمة |
| --- | --- |
| `AdderToolsPanels.tsx` | `GrowthDirectInvitePanel.tsx`, `GrowthResultsAndCompliancePanel.tsx` |
| `LiveCampaignMonitor.tsx` | `AdderEngineView.tsx`, `GrowthDirectInvitePanel.tsx` |
| `PlatformIntegrationsPanel.tsx` | `App.tsx`, `PlatformView.tsx` |

### 12.2 شاشات يُعاد توجيهها واستخدامها عبر `src/App.tsx`
| المكون / الدالة | الوحدات والأقسام الفرعية التي تستخدمه |
| --- | --- |
| `AccountVaultView` (`renderAccountVault`) | `1.1–1.8`, `4.1 spambot`, `11.2 converter` |
| `InfrastructureView` (`renderInfrastructure`) | `2.1 proxies`, `4.3 blacklist`, `9.1 hours tab`, `15.5 backup`, `15.6 system-settings` |
| `WarmerAndScraperView` | `3.1–3.3 (mode='warmer')`, `5.0–5.9 (mode='scraper')` |
| `CommandCenterView` (`renderCommandCenter`) | `4.2 health-map`, `12.1–12.3` |
| `AdderEngineView` (`renderAdderEngine`) | `7.0–7.8`, `11.1 group-cloner` |
| `GrowthBoostView` (`renderGrowth`) | `7.9 auto-join-leave`, `9.1 posts tab`, `9.2 views-reactions`, `10.1 poll-voter` |
| `OutreachInboxView` (`renderOutreach`) | `8.1–8.2`, `13.1 unified-inbox` |

### 12.3 مخطط الاعتماد الرئيسي (Mermaid)
```mermaid
graph TD
  Main["src/main.tsx"] --> App["src/App.tsx"]
  App --> Nav["SidebarNav / TopCommandBar / MobileBottomNav / OperatorAuthModal"]
  App --> Api["src/lib/apiClient.ts"]
  App --> Map["src/data/navigation.ts"]
  App --> V1["AccountVaultView"] --> V1c["OverviewHeader, TableExplorer, ImportModal, CardDrawer, JanitorModal, ProfileStudio, SecurityChecker, ConverterBots, LogsSettings, FingerprintsDb, SmsReg"]
  App --> V2["WarmerAndScraperView"] --> V2c["GradualWarming, BatchJoiner, ScraperDashboard, JobBuilderWizard, TargetsAndSettings, ImportExport, Databases, JobsQueue, CleanerAndExports"]
  App --> V3["AdderEngineView"] --> V3c["GrowthDashboard, DirectInvite, LiveCampaignMonitor, AdderTools, RotationControl, DestinationsAndLinks, JoinRequests, ResultsAndCompliance"]
  App --> V4["OutreachInboxView"] --> V4c["InboxCrmPipeline, OutreachCrmExtensions"]
  App --> V5["GrowthBoostView"] --> V5c["GrowthHubExtensions"]
  App --> V6["InfrastructureView"] --> V6c["ProxyPoolChecker, ProxyHubExtensions, SystemSettings"]
  App --> V7["CommandCenterView"] --> V7c["HealthPolicy, WorkflowAndAlerts"]
  App --> V8["AudienceLabView"] --> V8c["DataQualityPipeline"]
  App --> V9["AnalyticsView"] --> V9c["AnalyticsOperations"]
  App --> V10["PlatformView"] --> V10c["Workspaces, PlatformUsers, PlatformRbac, ApprovalsAndAudit, PlatformIntegrations"]
```

---

## 13. مصفوفة المنفّذ مقابل المفقود (Implemented vs Missing Matrix)

> مبنية على فحص الكود الفعلي فقط (مصحّحة مقارنة بأي ملخصات قديمة).

| البند / الشاشة | الحالة الفعلية | الدليل من الكود المصدري |
| --- | :---: | --- |
| **الهيكل العام + التنقل + Kill-Switch + SSE** | ✅ منفذ بالكامل | `App.tsx`, `SidebarNav.tsx`, `TopCommandBar.tsx`, `MobileBottomNav.tsx` |
| **جدول النقاط بالأوزان الـ5 (30/25/20/15/10) وRamp-Up** | ✅ منفذ بالكامل (في الواجهة) | `GrowthDirectInvitePanel.tsx:430+` (تم التحقق من أعمدة `<th>`) |
| **الفحص المسبق للروابط في معالج السحب (5.1)** | ⚠️ منفذ جزئياً | `ScraperJobBuilderWizard.tsx:299–321, 489–519` ينفذ `check-invites` ويعرض الحالات، لكن **ينقص زر «إزالة غير الصالحة»** |
| **معاينة عدادات التفاعل لكل إيموجي قبل السحب (5.1)** | ❌ غير منفذ | لا يوجد حقل/مكون `reactionCounts` في `ScraperJobBuilderWizard.tsx` |
| **أزرار `+30%/-30%` الفورية وتعديل الحدود واستراحة الموجات و`checkpoints` (7.1)** | ❌ غير منفذ | `LiveCampaignMonitor.tsx:285–355` يحتوي فقط على: إيقاف/استئناف، تخطي الهدف، تبديل الحساب، `select` السرعة، حذف |
| **زر «خلط» (Shuffle)، حقل «إيقاف X دقيقة»، هستوجرام التوقيت، و3 أزرار تصفير متخصصة (7.2)** | ⚠️ منفذ جزئياً | `RotationControlPanel.tsx` يملك Drag&Drop وDuty Cycle 30% و7 قواعد استبعاد و«تصفير الكل» + تصفير فردي و`reintegrate`، لكن **تنقص** العناصر المذكورة |
| **إخفاء عناصر القائمة الجانبية حسب دور RBAC** | ❌ غير منفذ | `SidebarNav.tsx` يعرض الـ 15 وحدة دائماً؛ المنع يتم على الخادم (`enforceSensitivePermission` 18 فحصاً) |
| **استعادة كلمة المرور في `OperatorAuthModal`** | ❌ غير منفذ | `OperatorAuthModal.tsx` يحتوي تبويبي الدخول وتفعيل الدعوة فقط |
| **الدمج الفيزيائي لجدولي `blacklist` و`suppression_entries` (4.3)** | ⚠️ منفذ جزئياً | الجدولان ما زالا منفصلين مع مزامنة برمجية |
| **100 بصمة جهاز حديثة ورائدة (1.6)** | ✅ منفذ بالكامل | `FingerprintsDbPanel.tsx` + `src/data/flagshipFingerprints.ts` |
| **تشغيل عمليات تيليغرام الحية (OTP / SpamBot / SMS / Gemini AI)** | ❓ غير قابل للتحقق محلياً | يتطلب حسابات تيليغرام ومفاتيح API حية (`GEMINI_API_KEY` ومزود SMS) غير متاحة في بيئة التدقيق |

---

## 14. التدقيق النهائي للتغطية (Final Coverage Audit — 60/60 ملف)

تمت مطابقة **جميع ملفات `src/**/*.tsx` الـ 60** بنسبة تغطية **100%** دون إغفال أي ملف أو نافذة أو مكون ثانوي:

| # | ملف المصدر | القسم الموثق في هذه الوثيقة | الحالة |
| ---: | --- | --- | :---: |
| 1 | `src/App.tsx` | 2, 3, 4 (الغلاف العام والموجه الداخلي) | ✅ موثق |
| 2 | `src/components/MobileBottomNav.tsx` | 3, 10 (شريط التنقل السفلي للهاتف) | ✅ موثق |
| 3 | `src/components/SidebarNav.tsx` | 3, 5.2 (القائمة الجانبية ودرج الهاتف) | ✅ موثق |
| 4 | `src/components/TopCommandBar.tsx` | 3 (شريط القيادة العلوي) | ✅ موثق |
| 5 | `src/components/modules/AccountVaultView.tsx` | 4.1 (1.1, 1.5, 4.1), 5.6, 5.7 | ✅ موثق |
| 6 | `src/components/modules/AdderEngineView.tsx` | 4.7 (7.0–7.8), 4.11.1 | ✅ موثق |
| 7 | `src/components/modules/AnalyticsView.tsx` | 4.14 (14.1–14.3) | ✅ موثق |
| 8 | `src/components/modules/AudienceLabView.tsx` | 4.6 (6.1–6.4) | ✅ موثق |
| 9 | `src/components/modules/BatchJoinerPanel.tsx` | 4.5.5 (الانضمام الدُفعي) | ✅ موثق |
| 10 | `src/components/modules/CommandCenterView.tsx` | 4.4.2, 4.12 (12.1–12.3) | ✅ موثق |
| 11 | `src/components/modules/FingerprintsDbPanel.tsx` | 4.1.6 (بصمات الأجهزة وحزمة 100 جهاز) | ✅ موثق |
| 12 | `src/components/modules/GradualWarmingPanel.tsx` | 4.3.1 (التسخين التدريجي) | ✅ موثق |
| 13 | `src/components/modules/GrowthBoostView.tsx` | 4.7.9, 4.9.1, 4.9.2, 4.10.1 | ✅ موثق |
| 14 | `src/components/modules/InfrastructureView.tsx` | 4.2.1, 4.4.3, 4.9.1, 4.15.5, 4.15.6 | ✅ موثق |
| 15 | `src/components/modules/OperatorAuthModal.tsx` | 5.1 (نافذة المصادقة ودعوات المشغّلين) | ✅ موثق |
| 16 | `src/components/modules/OutreachInboxView.tsx` | 4.8 (8.1–8.2), 4.13.1 | ✅ موثق |
| 17 | `src/components/modules/PlatformView.tsx` | 4.15 (15.1–15.4) | ✅ موثق |
| 18 | `src/components/modules/ProxyPoolCheckerPanel.tsx` | 4.2.1 (فاحص تجمع البروكسيات) | ✅ موثق |
| 19 | `src/components/modules/SmsRegistrationPanel.tsx` | 4.1.7 (التسجيل عبر SMS) | ✅ موثق |
| 20 | `src/components/modules/SystemSettingsPanel.tsx` | 4.15.6 (إعدادات النظام) | ✅ موثق |
| 21 | `src/components/modules/WarmerAndScraperView.tsx` | 4.3 (3.1–3.3), 4.5 (5.4 وغيرها) | ✅ موثق |
| 22 | `src/components/modules/accounts/AccountCardDrawer.tsx` | 5.4 (درج بطاقة الحساب — 8 تبويبات) | ✅ موثق |
| 23 | `src/components/modules/accounts/AccountConverterBotsPanel.tsx` | 4.1.4, 4.11.2 (المحوّل والبوتات) | ✅ موثق |
| 24 | `src/components/modules/accounts/AccountImportModal.tsx` | 5.3 (معالج استيراد الحسابات — 4 أوضاع) | ✅ موثق |
| 25 | `src/components/modules/accounts/AccountJanitorModal.tsx` | 5.5 (معالج التنظيف — 4 خطوات SSE) | ✅ موثق |
| 26 | `src/components/modules/accounts/AccountLogsSettingsPanel.tsx` | 4.1.8 (السجلات والإعدادات) | ✅ موثق |
| 27 | `src/components/modules/accounts/AccountProfileStudioPanel.tsx` | 4.1.2 (الهوية والخصوصية) | ✅ موثق |
| 28 | `src/components/modules/accounts/AccountSecurityCheckerPanel.tsx` | 4.1.3 (الفاحص الموحد و2FA والمجمعات) | ✅ موثق |
| 29 | `src/components/modules/accounts/AccountsOverviewHeader.tsx` | 4.1.1 (ترويسة العدادات الـ8) | ✅ موثق |
| 30 | `src/components/modules/accounts/AccountsTableExplorer.tsx` | 4.1.1 (الجدول والفلاتر والإجراءات الجماعية), 5.8 | ✅ موثق |
| 31 | `src/components/modules/growth/AdderToolsPanels.tsx` | 4.7.1, 4.7.6 (الدعوة المؤقتة والفاشلون والتحليلات) | ✅ موثق |
| 32 | `src/components/modules/growth/GrowthDashboardPanel.tsx` | 4.7.0 (لوحة النمو) | ✅ موثق |
| 33 | `src/components/modules/growth/GrowthDestinationsAndLinksPanel.tsx` | 4.7.3, 4.7.4, 5.9 | ✅ موثق |
| 34 | `src/components/modules/growth/GrowthDirectInvitePanel.tsx` | 4.7.1 (الدعوة المباشرة والأوزان الخمسة) | ✅ موثق |
| 35 | `src/components/modules/growth/GrowthJoinRequestsPanel.tsx` | 4.7.5 (طلبات الانضمام) | ✅ موثق |
| 36 | `src/components/modules/growth/GrowthResultsAndCompliancePanel.tsx` | 4.7.6, 4.7.7, 4.7.8 | ✅ موثق |
| 37 | `src/components/modules/growth/LiveCampaignMonitor.tsx` | 4.7.1, 4.7.2 (المراقبة الحية) | ✅ موثق |
| 38 | `src/components/modules/growth/RotationControlPanel.tsx` | 4.7.2 (خوارزميات التدوير) | ✅ موثق |
| 39 | `src/components/modules/ops/AnalyticsOperationsPanel.tsx` | 4.14.1–14.3 (ROI، قمع CRM، جودة المصادر، دفتر التكاليف) | ✅ موثق |
| 40 | `src/components/modules/ops/BatchCreatorPanel.tsx` | 4.11.3 (منشئ المجموعات بالدفعات) | ✅ موثق |
| 41 | `src/components/modules/ops/DataQualityPipelinePanel.tsx` | 4.6.2 (خط جودة البيانات) | ✅ موثق |
| 42 | `src/components/modules/ops/GrowthHubExtensionsPanel.tsx` | 4.9.2, 5.10 (التعليق الذكي والمعيد والاعتراض وسمعة القنوات) | ✅ موثق |
| 43 | `src/components/modules/ops/HealthPolicyPanel.tsx` | 4.4.2, 4.12.3 (سياسات الصحة وقاطع الدائرة) | ✅ موثق |
| 44 | `src/components/modules/ops/InboxCrmPipelinePanel.tsx` | 4.13.1 (لوحة CRM Kanban/Table) | ✅ موثق |
| 45 | `src/components/modules/ops/OutreachCrmExtensionsPanel.tsx` | 4.8.1, 4.13.1 (القوالب ومدقق السياسة والرد الآلي) | ✅ موثق |
| 46 | `src/components/modules/ops/PlatformIntegrationsPanel.tsx` | 4.15.6 (API Keys وWebhooks وتنبيهات البوت والأتمتة) | ✅ موثق |
| 47 | `src/components/modules/ops/ProxyHubExtensionsPanel.tsx` | 4.2.1 (توسعات البروكسيات والتدوير) | ✅ موثق |
| 48 | `src/components/modules/ops/WorkflowAndAlertsPanel.tsx` | 4.12.1 (سلاسل العمل والتنبيهات التشغيلية) | ✅ موثق |
| 49 | `src/components/modules/platform/ApprovalsAndAuditPanel.tsx` | 4.15.4 (الموافقات وسجل SHA-256) | ✅ موثق |
| 50 | `src/components/modules/platform/PlatformRbacPanel.tsx` | 4.15.3 (الأدوار والصلاحيات) | ✅ موثق |
| 51 | `src/components/modules/platform/PlatformUsersPanel.tsx` | 4.15.2 (المستخدمون وTOTP والدعوات) | ✅ موثق |
| 52 | `src/components/modules/platform/WorkspacesPanel.tsx` | 4.15.1 (مساحات العمل) | ✅ موثق |
| 53 | `src/components/modules/scraper/ScraperCleanerAndExportsPanel.tsx` | 4.5.8 (المنظّف والدمج وZIP) | ✅ موثق |
| 54 | `src/components/modules/scraper/ScraperDashboardPanel.tsx` | 4.5.0 (لوحة السحب) | ✅ موثق |
| 55 | `src/components/modules/scraper/ScraperDatabasesPanel.tsx` | 4.5.6, 5.11, 5.12 | ✅ موثق |
| 56 | `src/components/modules/scraper/ScraperImportExportPanel.tsx` | 4.5.3 (الاستيراد والتصدير) | ✅ موثق |
| 57 | `src/components/modules/scraper/ScraperJobBuilderWizard.tsx` | 4.5.1 (معالج الجمع — 6 خطوات) | ✅ موثق |
| 58 | `src/components/modules/scraper/ScraperJobsQueuePanel.tsx` | 4.5.7, 5.13, 5.14 | ✅ موثق |
| 59 | `src/components/modules/scraper/ScraperTargetsAndSettingsPanels.tsx` | 4.5.2, 4.5.9 (الأهداف والإعدادات) | ✅ موثق |
| 60 | `src/main.tsx` | 3 (نقطة الدخول Root) | ✅ موثق |

---
*نهاية الوثيقة — تم التحقق آلياً من مطابقة 60/60 ملف `.tsx` (0 ملفات غير موثقة، 0 ملفات تطبيق معدّلة).*
