# COMPLETE_SYSTEM_DOCUMENTATION.md — الموسوعة المرجعية الكاملة لنظام Telegram Omni-Suite (Ak-TeleHup)

> **تاريخ التحليل:** 2026-12-20  
> **منهجية الإعداد:** هندسة عكسية فعلية (Reverse Engineering) لكود المشروع، قاعدة البيانات (`data/omni_suite.db`)، مسارات الخادم (373 نقطة API)، والواجهات (15 وحدة رئيسية / 60 قسماً فرعياً)، والاختبارات الآلية (84 اختبار وحدة ناجح).  
> **قاعدة الأمان:** لا تحتوي هذه الوثيقة على أي مفاتيح API أو كلمات مرور أو رموز جلسات أو أسرار حقيقية؛ يُشار إلى متغيرات البيئة بأسمائها فقط.  
> **بيئة التحقق:** Node.js `v22.24.0`، وضع قاعدة البيانات SQLite WAL عبر `node:sqlite` (`DatabaseSync`)، اختبارات الوحدة `npx --yes tsx --test src/engine/*.test.ts` (**84/84 passed**).

---

## الفهرس العام

1. [الفحص الشامل للمشروع وهيكل الملفات](#1-الفحص-الشامل-للمشروع-وهيكل-الملفات)
2. [دليل استخدام النظام من لحظة فتحه](#2-دليل-استخدام-النظام-من-لحظة-فتحه)
3. [التوثيق التفصيلي لكل شاشة ووحدة وقسم فرعي (15 وحدة / 60 شاشة)](#3-التوثيق-التفصيلي-لكل-شاشة-ووحدة-وقسم-فرعي)
   - [الوحدة 1: مركز الحسابات المتكامل (1.1 – 1.8)](#وحدة-1-مركز-الحسابات-المتكامل)
   - [الوحدة 2: البروكسيات والشبكة (2.1)](#وحدة-2-البروكسيات-والشبكة)
   - [الوحدة 3: مختبر الجاهزية والتسخين (3.1 – 3.3)](#وحدة-3-مختبر-الجاهزية-والتسخين)
   - [الوحدة 4: الصحة والحماية (4.1 – 4.3)](#وحدة-4-الصحة-والحماية)
   - [الوحدة 5: محرك السحب والاكتشاف (5.0 – 5.9)](#وحدة-5-محرك-السحب-والاكتشاف)
   - [الوحدة 6: مختبر البيانات والجمهور (6.1 – 6.4)](#وحدة-6-مختبر-البيانات-والجمهور)
   - [الوحدة 7: النمو والدعوة والإضافة (7.0 – 7.9)](#وحدة-7-النمو-والدعوة-والإضافة)
   - [الوحدة 8: حملات المراسلة والاستقطاب (8.1 – 8.2)](#وحدة-8-حملات-المراسلة-والاستقطاب)
   - [الوحدة 9: النشر المجدول والمحتوى (9.1 – 9.2)](#وحدة-9-النشر-المجدول-والمحتوى)
   - [الوحدة 10: التفاعل والاستطلاعات (10.1)](#وحدة-10-التفاعل-والاستطلاعات)
   - [الوحدة 11: أدوات الإنشاء والتحويل (11.1 – 11.3)](#وحدة-11-أدوات-الإنشاء-والتحويل)
   - [الوحدة 12: منسّق الحملات والقيادة (12.1 – 12.3)](#وحدة-12-منسق-الحملات-والقيادة)
   - [الوحدة 13: صندوق الوارد الموحد (13.1)](#وحدة-13-صندوق-الوارد-الموحد)
   - [الوحدة 14: التحليلات والتقارير (14.1 – 14.3)](#وحدة-14-التحليلات-والتقارير)
   - [الوحدة 15: إدارة المنصة والنظام (15.1 – 15.6)](#وحدة-15-إدارة-المنصة-والنظام)
4. [توثيق العمليات والوظائف الأساسية بالتفصيل](#4-توثيق-العمليات-والوظائف-الأساسية-بالتفصيل)
5. [سيناريوهات الاستخدام العملية الكاملة (End-to-End)](#5-سيناريوهات-الاستخدام-العملية-الكاملة)
6. [المستخدمون والأدوار والصلاحيات (RBAC + AccountRole)](#6-المستخدمون-والأدوار-والصلاحيات)
7. [قاعدة البيانات ونموذج البيانات (78 جدولاً / 952 عموداً)](#7-قاعدة-البيانات-ونموذج-البيانات)
8. [البنية البرمجية والمعمارية](#8-البنية-البرمجية-والمعمارية)
9. [توثيق واجهات API والخدمات (373 نقطة اتصال)](#9-توثيق-واجهات-api-والخدمات)
10. [التقارير والإحصائيات والمعادلات الحسابية الفعلية](#10-التقارير-والإحصائيات-والمعادلات-الحسابية-الفعلية)
11. [الإعدادات والتكاملات الخارجية](#11-الإعدادات-والتكاملات-الخارجية)
12. [الأخطاء والمشكلات والتعامل معها](#12-الأخطاء-والمشكلات-والتعامل-معها)
13. [التشغيل والصيانة والنشر والنسخ الاحتياطي](#13-التشغيل-والصيانة-والنشر-والنسخ-الاحتياطي)
14. [دليل المطور لتعديل النظام وتوسيعه](#14-دليل-المطور-لتعديل-النظام-وتوسيعه)
15. [قاموس المصطلحات التقنية والتشغيلية](#15-قاموس-المصطلحات-التقنية-والتشغيلية)
16. [خرائط النظام ومخططات التدفق (Mermaid)](#16-خرائط-النظام-ومخططات-التدفق)
17. [سجل اكتمال الفحص والتوثيق والفجوات المعروفة](#17-سجل-اكتمال-الفحص-والتوثيق-والفجوات-المعروفة)

---

## 1. الفحص الشامل للمشروع وهيكل الملفات

### 1.1 هوية المشروع وملخصه التقني

| البند | القيمة الفعلية المثبتة من الكود |
| --- | --- |
| **اسم المشروع** | `Telegram Omni-Suite` (يظهر في الشريط الجانبي باسم `Ak-TeleHup` في `src/components/SidebarNav.tsx:69`) |
| **الغرض** | منظومة ويب متكاملة لإدارة أسطول حسابات تيليغرام، البروكسيات، التسخين التدريجي، سحب الجمهور، تنقية البيانات، حملات الدعوة والإضافة والتدوير، المراسلة الخاصة (DM)، النشر المجدول، صندوق الوارد الموحد (CRM)، التحليلات، وإدارة مساحات العمل والصلاحيات (RBAC). |
| **نوع التطبيق** | تطبيق ويب أحادي الصفحة (SPA — Single Page Application) مع خادم خلفي متكامل (Express Full-Stack) يعمل على المنفذ `3000`. |
| **اللغة والاتجاه** | العربية (RTL — `lang="ar" dir="rtl"` في `index.html:2`) مع خطوط `IBM Plex Sans Arabic`, `Plus Jakarta Sans`, `IBM Plex Mono`. |
| **الواجهة الأمامية (Frontend)** | React `19.0.1` + TypeScript (`^7.0.2`) + Vite `8.3.0` + Tailwind CSS `4.3.3` + `lucide-react` `0.546.0` + `motion` `15.0.3`. |
| **الواجهة الخلفية (Backend)** | Node.js `v22.24.0` + Express `4.21.2` + `tsx` `4.21.0` (في التطوير) + `dotenv` `17.2.3`. |
| **قاعدة البيانات** | SQLite محلية مدمجة في Node 22 عبر `node:sqlite` (`DatabaseSync`) بوضع WAL في المسار `data/omni_suite.db` (78 جدولاً، 952 عموداً). |
| **التواصل مع تيليغرام** | بروتوكول **MTProto** (بروتوكول تيليغرام الأساسي للحسابات الشخصية) عبر مكتبة `telegram` (GramJS `^2.26.22`)، بالإضافة إلى **Telegram Bot API** عبر `fetch` المباشر إلى `https://api.telegram.org/bot<TOKEN>/<method>`. |
| **الذكاء الاصطناعي** | `@google/genai` `^2.4.0` (النماذج الفعلية في الكود: `gemini-4-hydrogen` في `server.ts` و`server/db.ts`، و`gemini-2.5-flash` في `server/routes/accountsRoutes.ts:396`). |
| **مكتبات الملفات والرموز** | `xlsx` (`0.18.5`) لتصدير/استيراد Excel، `jszip` (`3.10.2`) للأرشيفات المضغوطة ZIP، `qrcode` (`1.5.4`) لتوليد رموز QR. |
| **البث الحي (Real-Time)** | **SSE** (Server-Sent Events — بث أحادي الاتجاه من الخادم للمتصفح) على `GET /api/events` مع نبض كل 20 ثانية (`heartbeat`). |
| **الحجم الإجمالي للكود** | ~`70,843` سطر TypeScript/TSX عبر الخادم والواجهة والمحركات والاختبارات. |
| **نقاط الدخول الرئيسية** | الواجهة: `index.html` ← `src/main.tsx` ← `src/App.tsx`. الخادم: `server.ts` (`startServer()` عند السطر 2877). |

> **شرح مبسط للمصطلحات التقنية عند أول ظهور:**
> - **SPA (تطبيق الصفحة الواحدة):** موقع يُحمَّل مرة واحدة في المتصفح ثم يبدّل بين الشاشات فورياً دون إعادة تحميل الصفحة بالكامل.
> - **MTProto:** البروتوكول المشفّر الرسمي الذي تستخدمه تطبيقات تيليغرام للاتصال بحسابات المستخدمين (وليس البوتات فقط).
> - **WAL (Write-Ahead Logging):** وضع في قاعدة بيانات SQLite يسمح بالقراءة والكتابة بالتوازي بسرعة وأمان أكبر من الوضع الافتراضي.
> - **SSE (Server-Sent Events):** قناة مفتوحة دائمة بين الخادم والمتصفح لإرسال التحديثات وتقدم المهام لحظياً.
> - **RBAC (Role-Based Access Control):** نظام تحكم بالصلاحيات يعتمد على الأدوار (مالك، مدير، مشرف، مشغل، مشاهد).
> - **StringSession:** نص مشفر يمثل جلسة حساب تيليغرام موثق بحيث يمكن الاتصال به دون طلب رمز SMS مرة أخرى.

### 1.2 طريقة انتقال التنفيذ في النظام

1. عند تشغيل `npm run dev` يُنفّذ `tsx server.ts`؛ وفي الإنتاج `npm run start` يُنفّذ `node server.ts` (بعد `npm run build` الذي يبني `dist/` عبر `vite build`).
2. يقوم `server.ts` بتحميل `.env` عبر `dotenv.config()`، ثم يستورد `./server/db` الذي ينشئ المجلد `data/` ويفتح `data/omni_suite.db` ويشغّل الترحيلات الأربعة بالترتيب:
   `runOmniSuiteMigrations` ← `runOperationsMigrations` ← `runScraperMigrations` ← `runGrowthMigrations` ثم `SECTION_A_MIGRATIONS` و`SECTION_B_MIGRATIONS`.
3. يركّب `server.ts` ترويسات الأمان (`X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`)، محللات JSON (بحد `55mb` لمساري استيراد/استعادة الأرشيف المشفر، و`5mb` لباقي المسارات)، ثم الوسيط العام `/api` للتحقق من مفتاح API (`ak_...`) أو جلسة المشغل (`Bearer`) وعزل مساحة العمل عبر `AsyncLocalStorage` (`runWithWorkspaceScope`).
4. يركّب الخمس موجّهات الفرعية: `/api/platform`, `/api/accounts-hub`, `/api/ops`, `/api/scraper-hub`, `/api/growth-hub`.
5. يبدأ مؤقتات الخلفية: عدّاد `FloodWait` + فك الحجر الصحي (72 ساعة) + تصفير UTC كل ثانية (`server.ts:321`)، مشغّل الحملات `startCampaignRunner()` (`server/campaignRunner.ts:1227`)، ومجدول فحص صحة الحسابات والجلسات المجهولة كل 15 دقيقة (`server.ts:2844`).
6. في بيئة التطوير يُركّب Vite كوسيط (`middlewareMode: true`)، وفي الإنتاج يقدّم ملفات `dist/` الثابتة.
7. المتصفح يفتح `index.html` ← يثبت `installApiFetchInterceptor()` لتمرير ترويستي `X-Workspace-Id` و`Authorization` تلقائياً ← يطلب `GET /api/state` و`GET /api/telemetry` ويفتح اتصال `EventSource('/api/events')`.

### 1.3 جدول هيكل المشروع الكامل (مصنف حسب الوظيفة)

| المسار | نوع الملف | وظيفته | الأجزاء المرتبطة به |
| --- | --- | --- | --- |
| **ملفات الجذر والإعدادات** | | | |
| `/package.json` | إعدادات Node | تعريف الاعتماديات وأوامر `dev`, `start`, `build`, `lint`, `clean` | بيئة التشغيل والبناء |
| `/metadata.json` | إعدادات AI Studio | اسم التطبيق ووصفه وقدراته (`MAJOR_CAPABILITY_SERVER_SIDE_GEMINI_API`) | المنصة المستضيفة |
| `/.env.example` | نموذج متغيرات بيئة | يوثّق `GEMINI_API_KEY`, `APP_URL`, `OMNI_ENCRYPTION_KEY` دون قيم سرية | `server.ts`, `server/db.ts` |
| `/index.html` | مدخل HTML | ضبط `lang="ar" dir="rtl"` والخطوط وعنوان التطبيق ووسوم OpenGraph | `src/main.tsx` |
| `/vite.config.ts` | إعدادات البناء | إعداد React + Tailwind v4 + نسخ أصول `src/assets` + تعطيل HMR عند `DISABLE_HMR=true` | `vite build`, `server.ts` |
| `/tsconfig.json` | إعدادات TypeScript | إعداد المترجم (`ES2022`, `react-jsx`, المسار `@/*`) | `npm run lint` (`tsc --noEmit`) |
| `/data/omni_suite.db` | قاعدة بيانات SQLite | ملف البيانات الفعلي (+ ملفا `-wal` و`-shm` لوضع WAL) | `server/db.ts` |
| `/bun.lock` | ملف قفل اعتماديات | موجود من المستودع الأصلي (الإدارة الفعلية هنا عبر npm) | الحزم |
| **الخادم الخلفي والخدمات (`server/`)** | | | |
| `/server.ts` (2,878 سطر) | مدخل الخادم (Express) | الوسائط، SSE، 107 نقاط API أساسية، مؤقتات الخلفية، Gemini hooks، تقديم Vite/dist | كافة الملفات تحت `server/` |
| `/server/db.ts` (2,447 سطر) | طبقة البيانات الرئيسية | فتح SQLite WAL، التشفير `sealSecret`/`unsealSecret` (AES-256-GCM)، عزل `AsyncLocalStorage`، دوال CRUD الأساسية | `server/db/*.ts` |
| `/server/db/migrations.ts` | ترحيلات أساسية | إنشاء جداول المجلدات، البصمات، SMS، RBAC، مساحات العمل، وحقول `accounts` الموسّعة | `server/db.ts` |
| `/server/db/operationsMigrations.ts` | ترحيلات العمليات | إنشاء جداول البروكسي، الصحة، التنظيف، الشرائح، القائمة السوداء (`suppression_entries`)، الوجهات، الروابط، Webhooks | `server/db.ts` |
| `/server/db/scraperMigrations.ts` | ترحيلات السحب | إنشاء `scrape_databases`, `scrape_jobs`, `scrape_filter_presets`, `scraper_settings`, `scrape_exports`, وغيرها + أعمدة Section C | `server/db.ts` |
| `/server/db/growthMigrations.ts` | ترحيلات النمو | إنشاء `growth_settings`, `growth_account_meta`, `growth_target_outcomes`, `growth_audit_log`, `growth_destination_rules`, `campaign_checkpoints` | `server/db.ts` |
| `/server/db/platformRepo.ts` | مستودع بيانات المنصة | مساحات العمل، المستخدمون، الأدوار، الجلسات، الدعوات، الموافقات، سلسلة تدقيق SHA-256 | `server/routes/platformRoutes.ts` |
| `/server/db/accountsRepo.ts` | مستودع الحسابات | التجمعات (`pools`)، العروض المحفوظة، تنبيهات الأمان، قوالب البروفايل، تاريخ البروفايل، تقارير الفحص | `server/routes/accountsRoutes.ts` |
| `/server/db/operationsRepo.ts` | مستودع العمليات | البروكسي المتقدم، سياسة الصحة، التنظيف، الشرائح، القائمة الموحدة، CRM، سلاسل العمل، Webhooks، API Keys | `server/routes/operationsRoutes.ts` |
| `/server/db/scraperRepo.ts` | مستودع السحب | مهام السحب، قواعد البيانات، القوالب المسبقة، الصادرات، أهداف المستلمين، فحوص الأرقام | `server/routes/scraperRoutes.ts` |
| `/server/db/growthRepo.ts` | مستودع النمو | الإعدادات، ميتا الحسابات، الوجهات، روابط الدعوة، طلبات الانضمام، النتائج، `campaign_checkpoints`، إعادة الترتيب والتصفير | `server/routes/growthRoutes.ts` |
| `/server/routes/platformRoutes.ts` | موجّه API (`/api/platform`) | 23 نقطة للمصادقة، TOTP، مساحات العمل، الأدوار، الدعوات، الموافقات + `enforceSensitivePermission` | `platformRepo.ts`, `platformAuth.ts` |
| `/server/routes/accountsRoutes.ts` | موجّه API (`/api/accounts-hub`) | 63 نقطة لإدارة الحسابات، QR Login، 2FA، البروفايل بالدفعات، الفاحص الموحد، التنظيف Janitor، ZIP المشفر، الصلاحيات | `accountsRepo.ts`, `telegramAccountsService.ts`, `accountJanitor.ts` |
| `/server/routes/operationsRoutes.ts` | موجّه API (`/api/ops`) | 89 نقطة للبروكسي، الصحة، التنظيف، النمو، القوالب، المعيد التلقائي، سلاسل العمل، CRM، التنبيهات، API Keys، Webhooks، التقارير | `operationsRepo.ts`, `operationsLogic.ts` |
| `/server/routes/scraperRoutes.ts` | موجّه API (`/api/scraper-hub`) | 39 نقطة للوحة السحب، المهام، القواعد، الدمج/الطرح/التقسيم، القوالب، الصادرات، الأهداف، فحص الأرقام | `scraperRepo.ts`, `scraperJobRunner.ts` |
| `/server/routes/growthRoutes.ts` | موجّه API (`/api/growth-hub`) | 52 نقطة للنمو، الإطلاق، المحاكاة Dry-Run، التحكم الحي، التدوير E1–E11، الوجهات، الروابط، طلبات الانضمام، الأهداف الفاشلة | `growthRepo.ts`, `campaignRunner.ts` |
| `/server/telegramService.ts` (2,895 سطر) | خدمة MTProto & Bot API | الاتصال بـ GramJS، تسجيل الدخول، الاستيراد، السحب، الإضافة، المراسلة، التسخين، SpamBot، NeuroComment، الاستنساخ، Bot API | `server.ts`, `campaignRunner.ts`, `scraperJobRunner.ts` |
| `/server/telegramAccountsService.ts` (2,359 سطر) | خدمة فحص وأمان الحسابات | QR Login، فحص الروابط والأرقام، الفاحص الموحد، فحص الجلسات المجهولة، الخصوصية، الصور، التحويل، البوتات | `accountsRoutes.ts` |
| `/server/campaignRunner.ts` (1,235 سطر) | مشغّل المهام الخلفية | تنفيذ حملات الإضافة/DM/إعادة التوجيه، Duty Cycle 30%، التوقيت البشري، مهلة 30ث، رصد التوقف الصامت، التسخين التلقائي، المنشورات المجدولة، المتابعة | `growthLogic.ts`, `omniLogic.ts`, `accountBusyLock.ts` |
| `/server/scraperJobRunner.ts` (989 سطر) | مشغّل مهام السحب | تشغيل 13 وضع استخراج، التحديث الحي للفلاتر، الإيقاف/الاستئناف/الإلغاء، حفظ `scrape_exports` | `scraperRepo.ts`, `scraperLogic.ts` |
| `/server/accountBusyLock.ts` (88 سطر) | قفل التزامن بالذاكرة | منع تشغيل عمليتين ثقيلتين (سحب/إضافة/تنظيف/تسخين) على نفس الحساب آنياً مع مهلة فك تلقائي 15 دقيقة | `campaignRunner.ts`, `scraperJobRunner.ts`, `accountJanitor.ts` |
| `/server/accountJanitor.ts` (332 سطر) | خدمة تنظيف الحسابات | مغادرة المجموعات/القنوات الفائضة مع الإبقاء على الأحدث وحماية الوجهات المستثناة + SSE progress | `accountsRoutes.ts` |
| `/server/automationEvents.ts` (182 سطر) | موزع الأحداث والتنبيهات | إرسال تنبيهات Telegram Bot ومكالمات Webhooks الموقعة بـ HMAC-SHA256 | `campaignRunner.ts`, `operationsRoutes.ts` |
| `/server/netTools.ts` (541 سطر) | أدوات الشبكة والبروكسي | فحص TCP/SOCKS5، قياس Ping لمراكز DC1–DC5، التحقق ضد SSRF (`validatePublicHost`)، فحص أرصدة Captcha | `server.ts`, `operationsRoutes.ts` |
| `/server/smsService.ts` (285 سطر) | خدمة مزودي SMS | تكامل حقيقي مع `sms-activate`, `5sim`, `vak-sms` (رصيد، استئجار، استعلام كود، إلغاء) | `server.ts` |
| `/server/security/platformAuth.ts` (137 سطر) | أمان وتشفير المنصة | `scrypt` لكلمات المرور، توليد وتحقق TOTP (RFC 4648 Base32)، رموز SHA-256، سلسلة هاش سجل التدقيق | `platformRepo.ts` |
| **الواجهة الأمامية (`src/`)** | | | |
| `/src/main.tsx`, `/src/index.css` | مدخل React والأنماط | ربط `App` واستيراد `@import "tailwindcss";` + خطوط وأنماط `tabular-nums` | `index.html` |
| `/src/App.tsx` (824 سطر) | الغلاف الرئيسي والموجّه | إدارة الحالة المركزية، SSE `/api/events`، الاستعلام الدوري (15ث/4ث)، بوابة القفل، تبديل الوحدات الـ15 | كل مكونات `src/components/` |
| `/src/lib/apiClient.ts` (131 سطر) | عميل HTTP | `apiFetch` مع إعادة محاولة GET/HEAD عند أخطاء الشبكة، تمرير `X-Workspace-Id` و`Authorization`، واعتراض `window.fetch` | `App.tsx` وجميع المكونات |
| `/src/types/omni.ts` | تعريفات TypeScript | كل الواجهات والأنواع المشتركة بين الواجهة والخادم | كامل المشروع |
| `/src/data/navigation.ts` (316 سطر) | خريطة التنقل | تعريف الوحدات الـ15، الأقسام الفرعية الـ60، خريطة التحويل القديم `LEGACY_MAP`، وميتا حالات الحساب | `SidebarNav.tsx`, `App.tsx` |
| `/src/data/flagshipFingerprints.ts` | كتالوج بصمات الأجهزة | **100 بصمة جهاز حديث ورائد** (45 Android, 25 iOS, 12 macOS, 12 Desktop, 6 Web) | `FingerprintsDbPanel.tsx`, `omniLogic.ts`, `server.ts` |
| `/src/components/SidebarNav.tsx` | القائمة الجانبية | تنقل ثنائي المستوى + درج للهاتف + مبدل وضع التشغيل للهاتف | `App.tsx` |
| `/src/components/TopCommandBar.tsx` | الشريط العلوي | مسار التنقل (Breadcrumb)، مبدل مساحة العمل، زر المشغل، مؤشرات Telemetry، مبدل السرعة، زر الإيقاف الطارئ | `App.tsx` |
| `/src/components/MobileBottomNav.tsx` | شريط الهاتف السفلي | 5 أزرار سريعة للهاتف (المنسّق، الحسابات، الجمع، النمو، الوحدات) | `App.tsx` |
| `/src/components/modules/OperatorAuthModal.tsx` | نافذة المصادقة | تسجيل دخول (بريد/كلمة مرور/TOTP)، تفعيل دعوة برمز، تسجيل خروج | `App.tsx` |
| `/src/components/modules/*View.tsx` (10 ملفات) | شاشات الوحدات الرئيسية | `AccountVaultView`, `AdderEngineView`, `AnalyticsView`, `AudienceLabView`, `CommandCenterView`, `GrowthBoostView`, `InfrastructureView`, `OutreachInboxView`, `PlatformView`, `WarmerAndScraperView` | `App.tsx` |
| `/src/components/modules/*.tsx` (5 لوحات مستقلة) | لوحات مساعدة | `BatchJoinerPanel`, `FingerprintsDbPanel`, `GradualWarmingPanel`, `ProxyPoolCheckerPanel`, `SmsRegistrationPanel`, `SystemSettingsPanel` | شاشات الوحدات |
| `/src/components/modules/accounts/*.tsx` (10 ملفات) | مكونات مركز الحسابات | الجدول، الهيدر، درج البطاقة، الاستيراد، التنظيف Janitor، البروفايل، الفاحص الأمني، المحوّل والبوتات، السجلات | `AccountVaultView.tsx` |
| `/src/components/modules/scraper/*.tsx` (7 ملفات) | مكونات السحب | لوحة السحب، معالج 6 خطوات، طابور المهام، قواعد البيانات، الاستيراد/التصدير، المنظف والصادرات، الأهداف والإعدادات | `WarmerAndScraperView.tsx` |
| `/src/components/modules/growth/*.tsx` (8 ملفات) | مكونات النمو والتدوير | لوحة النمو، الدعوة المباشرة، الوجهات والروابط، طلبات الانضمام، النتائج والامتثال، المراقبة الحية `LiveCampaignMonitor`, التدوير `RotationControlPanel`, الأدوات الإضافية | `AdderEngineView.tsx` |
| `/src/components/modules/ops/*.tsx` (10 ملفات) | لوحات التشغيل الموسّعة | البروكسي، الصحة، تنظيف البيانات، توسعات النمو، توسعات المراسلة، CRM، منشئ المجموعات، سلاسل العمل، التحليلات، التكاملات | شاشات متعددة |
| `/src/components/modules/platform/*.tsx` (4 ملفات) | مكونات إدارة المنصة | مساحات العمل، المستخدمون، الأدوار والصلاحيات، الموافقات وسجل التدقيق | `PlatformView.tsx` |
| **محركات المنطق النقي والاختبارات (`src/engine/`)** | | | |
| `/src/engine/omniLogic.ts` | منطق عام | Spintax، فلاتر الجمهور، `effectiveWindow`، تقييم الثقة، `selectNextWorkerAccount`، معالجات FloodWait/PeerFlood/ProxyDrop، CSV | `server.ts`, `campaignRunner.ts` |
| `/src/engine/accountVaultLogic.ts` | منطق الحسابات | `AccountRole` (مصدر الحقيقة الوحيد)، مصفوفة الأهلية، محرك الصحة الموزون، DC/Proxy Geo Match، تصنيف SpamBot، `selectMissingFlagshipPresets` | `AccountVaultView`, `accountsRoutes.ts` |
| `/src/engine/growthLogic.ts` | منطق النمو والتدوير | 12 طريقة نمو، `computeAgeTierCap`، `computeEffectiveDailyCap`، `ROTATION_PROFILES`، `evaluateDutyCycle`، `sampleTimingDelayMs`، `evaluateRotationExclusions`، `detectDeadStalledTasks`، `computeNextResetCountdown`، `buildRotationAnalytics` | `campaignRunner.ts`, `growthRoutes.ts`, `RotationControlPanel.tsx` |
| `/src/engine/scraperLogic.ts` | منطق السحب | 13 وضع استخراج (`SCRAPE_MODE_CATALOG`)، تنظيف CSV/دمج متعدد الملفات، BOM CSV | `scraperJobRunner.ts`, `ScraperCleanerAndExportsPanel.tsx` |
| `/src/engine/operationsLogic.ts` | منطق العمليات | Circuit Breaker، تطبيع E.164، `computeDataQualityScore`، خط التنظيف، ROI، تقارير CSV، مطابقة Webhooks | `operationsRoutes.ts` |
| `/src/engine/platformRbacLogic.ts` | منطق الصلاحيات | الأدوار الـ5، الصلاحيات الحساسة الـ7، تقنيع الهواتف، التحقق من النطاق والموافقات | `platformRoutes.ts`, `platformRepo.ts` |
| `/src/engine/proxyPoolLogic.ts` | منطق البروكسي | تحليل صيغ البروكسي، تصنيف الدوران، تلخيص المجمع، تنقية الإعدادات | `server.ts`, `ProxyPoolCheckerPanel.tsx` |
| `/src/engine/warmingAndScraperLogic.ts` | منطق التسخين | مصفوفات التسخين التدريجي (7/14/21/30 يوم)، نسب الإنجاز، تحليل أهداف الانضمام | `GradualWarmingPanel.tsx`, `campaignRunner.ts` |
| `/src/engine/*.test.ts` (10 ملفات) | اختبارات الوحدة (`node:test`) | 84 اختبار وحدة تغطي المنطق النقي وميزات A–E والبصمات | `npx --yes tsx --test src/engine/*.test.ts` |
| **مستندات سابقة داخل المستودع** | | | |
| `/00-FUNCTIONAL-SCOPE.md`, `/00-SYSTEM-GUIDE.md`, `/01-SCREENS-AND-FUNCTIONS.md`, `/02-COVERAGE.md`, `/docs/*.md` | مستندات تاريخية من المستودع الأصلي | وُثقت سابقاً قبل التوسعات الأخيرة (لم يُعتمد عليها كبديل لفحص الكود الفعلي) | مرجع تاريخي فقط |

### 1.4 الاعتماديات الخارجية والخدمات المرتبطة

- **حزم الإنتاج (`dependencies`):** `@google/genai`, `@tailwindcss/vite`, `@types/qrcode`, `@vitejs/plugin-react`, `dotenv`, `express`, `jszip`, `lucide-react`, `motion`, `qrcode`, `react`, `react-dom`, `telegram`, `vite`, `xlsx`.
- **حزم التطوير (`devDependencies`):** `@types/express`, `@types/node`, `@types/react`, `@types/react-dom`, `autoprefixer`, `esbuild`, `tailwindcss`, `tsx`, `typescript`.
- **خدمات خارجية متصلة عبر الإنترنت:**
  1. **Telegram MTProto (DC1–DC5)** عبر مكتبة `telegram` (GramJS).
  2. **Telegram Bot API** (`https://api.telegram.org/bot...`).
  3. **Google Gemini API** عبر `@google/genai` (عند توفر `GEMINI_API_KEY`).
  4. **مزودو الأرقام الوهمية (SMS):** `api.sms-activate.ae`, `5sim.net/v1`, `vak-sms.com/api`.
  5. **مزودو حل الكابتشا:** `api.2captcha.com`, `api.anti-captcha.com`, `api.capmonster.cloud`.
  6. **فحص IP الخارجي للبروكسي:** `http://api.ipify.org/?format=json` (في `server/netTools.ts:414`).
  7. **Google Fonts:** `IBM Plex Sans Arabic`, `Plus Jakarta Sans`, `IBM Plex Mono` (في `index.html:21`).
  8. **روابط Webhooks المخصصة:** يحددها المستخدم وتُفحص بـ `validatePublicHost` لمنع هجمات SSRF.

---

## 2. دليل استخدام النظام من لحظة فتحه

### 2.1 ماذا يحدث عند فتح رابط النظام؟
1. يفتح المتصفح `index.html` المضبوط بالعربية واتجاه RTL (`dir="rtl"`).
2. يثبّت `src/App.tsx` المعترض `installApiFetchInterceptor()` لإرفاق مساحة العمل النشطة (`localStorage['ak_telehup_workspace_id']`، افتراضياً `ws-default`) وتوكن الجلسة (مخزن في الذاكرة فقط `inMemorySessionToken` وليس في `localStorage`).
3. تظهر شاشة تحميل بيضاء مكتوب فيها: **`جاري تحميل قاعدة البيانات...`** أثناء انتظار `GET /api/state`.
4. بالتوازي تُطلب بيانات القياس `GET /api/telemetry` (وتتجدد كل 15 ثانية)، ويُفتح اتصال البث الحي `EventSource('/api/events')`.

### 2.2 هل توجد شاشة تسجيل دخول أو إنشاء حساب أو استعادة كلمة مرور؟
- **الوضع الافتراضي (Local Owner Mode):** لا تظهر شاشة تسجيل دخول حاجبة عند الفتح الأول؛ يدخل المستخدم مباشرة بصلاحية **«المالك المحلي»** (`usr-owner-local` — `owner@ak-telehup.local`) لتسهيل التشغيل الفردي.
- **بوابة الدخول الإلزامية (`requireAuth`):** يمكن تفعيلها من `15.2 المستخدمون والمشغلون` (`POST /api/platform/auth/toggle-require`). عند تفعيلها وعدم وجود جلسة، يعيد الخادم `401` مع `{ authRequired: true }`، وتظهر شاشة قفل: **«بوابة الدخول الإلزامية مفعّلة على هذه المنصة»** مع زر **«فتح نافذة تسجيل الدخول»** الذي يفتح `OperatorAuthModal`.
- **إنشاء حساب مشغّل جديد:** **لا يوجد تسجيل عام مفتوح.** الإنشاء يتم إما عبر:
  1. المالك/المدير من `15.2 المستخدمون والمشغلون` بإضافة عضو أو إصدار **رمز دعوة لمرة واحدة (`One-Time Invite Token`)**.
  2. تبويب **«تفعيل دعوة برمز»** داخل `OperatorAuthModal` (`POST /api/platform/invitations/accept`).
- **استعادة كلمة المرور:** **غير منفذة** (لا يوجد تدفق "نسيت كلمة المرور" عبر البريد الإلكتروني؛ إعادة التعيين تتم إدارياً عبر حساب مالك/مدير).
- **نتيجة نجاح/فشل تسجيل الدخول:** عند النجاح يُحفظ التوكن في الذاكرة وتُغلق النافذة وتُعاد تهيئة الحالة (`refreshState`). عند الفشل تظهر رسالة خطأ داخل شريط أحمر أعلى النموذج (مثل بيانات غير صحيحة أو قفل مؤقت بسبب `failed_login_attempts` أو رمز TOTP خاطئ).

### 2.3 الشاشة الأولى وعناصر الهيكل العام
بعد التحميل تفتح مباشرة شاشة **`12.1 منسّق الحملات والقيادة / نظرة عامة`** داخل هيكل من 3 مناطق:
1. **القائمة الجانبية (`SidebarNav.tsx`)**:
   - ثابتة على سطح المكتب (`w-72`)، وتتحول إلى درج منزلق (Slide-Over Drawer) في الهواتف.
   - تعرض اسم **`Ak-TeleHup`** ثم الوحدات الـ **15** مع قائمة فرعية تنسدل تحت الوحدة النشطة فقط.
   - تحتوي على مبدل وضع التشغيل (`آمن / متوازن / سريع`) للهاتف.
2. **الشريط العلوي (`TopCommandBar.tsx`)**:
   - **اليمين:** زر قائمة الهاتف (في الشاشات الصغيرة) + مسار التنقل الحالي (`اسم الوحدة / اسم القسم الفرعي`) + حالة النظام (`وضع الاستعداد` / `المهام قيد التشغيل` / `وضع الإيقاف الطارئ`) + زمن استجابة مراكز تيليغرام (`DC1-DC5: ...ms`).
   - **الوسط/اليسار:** مبدل مساحة العمل (مع عدد الحسابات)، زر المشغل النشط (يفتح `OperatorAuthModal`)، مؤشرات الخادم للشاشات الكبيرة (`Ping`, `الخيوط X/Y`, `الذاكرة ZMB`)، مبدل وضع السرعة (`آمن / متوازن / سريع`)، وزر **«إيقاف طارئ شامل»** (أو **«استئناف العمليات»** عند تفعيل الإيقاف الطارئ).
3. **شريط الهاتف السفلي (`MobileBottomNav.tsx`)**:
   - يظهر في الشاشات الأصغر من `lg` ويضم 5 اختصارات: `المنسّق`، `الحسابات`، `الجمع`، `النمو`، `الوحدات` (تفتح الدرج الكامل).

### 2.4 سلوك التنقل، التحديث، الصفحات غير الموجودة، وانتهاء الجلسة
- **طريقة التنقل:** يعتمد التطبيق على حالة React داخلية (`activeModule` و`activeSubModule` في `src/App.tsx:123-124`) عبر `resolveModuleSelection()`، **وليس على URL routing (`react-router`)**.
- **تحديث الصفحة (`F5` / Reload):** يعيد المستخدم إلى الشاشة الافتراضية `12.1 نظرة عامة` مع الاحتفاظ بمساحة العمل المختارة فقط عبر `localStorage`؛ أما **توكن تسجيل الدخول** فمخزن في الذاكرة (`inMemorySessionToken`) لذا يُفقد عند التحديث ويتطلب إعادة الدخول إذا كان `requireAuth` مفعلاً.
- **العودة للصفحة السابقة:** لا يتغير سجل المتصفح (`history`) لأن التنقل داخلي بالحالة؛ التنقل العكسي يتم عبر القائمة الجانبية أو التبويبات الداخلية.
- **الوصول لمسار URL غير موجود:** في الإنتاج يعيد Express ملف `index.html` (`server.ts:2835`) فيظهر التطبيق على شاشة `12.1` دون شاشة 404.
- **انتهاء الجلسة:** أي استجابة `401` تحتوي `authRequired: true` تطلق `authRequiredListener` في `apiClient.ts:98` وتفتح `OperatorAuthModal` تلقائياً.

---

## 3. التوثيق التفصيلي لكل شاشة ووحدة وقسم فرعي

> **ملاحظة:** تشترك جميع الشاشات في الإطار العام (`SidebarNav` + `TopCommandBar` + `main`). نظام الصلاحيات يعرّف صلاحيات `read`/`write` لكل وحدة على الخادم، وحالة التنفيذ موضحة بدقة أمام كل قسم: **[منفذ فعلياً]**، **[منفذ ويتطلب حساب تيليغرام حقيقي للتجربة الحية]**، أو **[جزئي / ملاحظة نقص]**.

### وحدة 1: مركز الحسابات المتكامل
- **المعرف البرمجي:** `accounts_hub` | **الملف الرئيسي:** `src/components/modules/AccountVaultView.tsx`
- **المستخدمون المخوّلون:** Owner/Admin/Supervisor (`read/write`)، Operator/Viewer (`read`).
- **الأقسام الفرعية (8):**

#### 1.1 نظرة عامة والجلسات (`sessions`) — [منفذ فعلياً]
1. **معلومات الشاشة:** الاسم: `نظرة عامة والجلسات` | المكونات: `AccountsOverviewHeader.tsx`, `AccountsTableExplorer.tsx`, `AccountCardDrawer.tsx`, `AccountImportModal.tsx`, `AccountJanitorModal.tsx` | تعتمد على `/api/accounts-hub/*` و`/api/accounts/*`.
2. **الشكل والمحتوى:** شريط إحصائيات تفاعلي بالأعلى (الكل، نشط، تسخين، مقيد، محظور، إلخ)، **شريط فلترة سريع للأدوار (`Quick Role Tag Filter Strip`)** عند `AccountsTableExplorer.tsx:909` يعرض أدوار `AccountRole` الثمانية (`primary`, `worker`, `reserve`, `scraper_only`, `adder_only`, `commenter`, `sender`, `host`)، شريط بحث وفرز وأدوات مجمّعة (Bulk Actions)، جدول حسابات كامل مع مؤشر الصحة/المخاطرة وبطاقات الحالة، ودرج جانبي (`AccountCardDrawer`) لتفاصيل كل حساب.
3. **العناصر التفاعلية:**
   - **إضافة/استيراد حساب** → يفتح `AccountImportModal` (تسجيل بالهاتف، مسح QR، استيراد StringSession، استيراد ZIP/JSON/أرشيف جماعي حتى `55mb`).
   - **فحص الصحة الجماعي** → `POST /api/accounts/bulk-health-check` أو الفاحص الموحد `POST /api/accounts-hub/checker/run` (يُحدّث الدرجات عبر `computeAccountHealthAndRisk` مع دعم `includeDeepFactors`).
   - **منظف الحسابات (Account Janitor)** → يفتح `AccountJanitorModal` (4 خطوات: اختيار الحسابات، تحديد `keepLatestGroups` واستثناء الوجهات المحمية، تنفيذ بـ SSE وقفل `account_busy_lock`، تصدير CSV).
   - **تصدير الجلسات (ZIP مشفر / StringSession `.txt`)** → محمي بصلاحية `export_sessions` عبر `enforceSensitivePermission`.
   - **تغيير الدور / المجلد / التجمع / الوسوم / البروكسي / الحدود / نافذة العمل الخاصة (`custom_window_json`)** → من الجدول أو درج الحساب (`AccountCardDrawer`).
   - **تعيين 2FA جماعي** → `POST /api/accounts/bulk-action` (يتطلب `view_2fa_secrets` / محمي بالصلاحيات).
   - **فك الحجر الصحي** → `POST /api/accounts/:id/release-quarantine`.
   - **حذف حساب/حسابات** → محمي بصلاحية `delete_accounts`.
4. **الحالات:** طبيعية، فارغة (عند `accounts.length === 0` يعرض دعوة للاستيراد)، تحميل، أخطاء شبكة/صلاحية `403`، حسابات محظورة/مقيدة/مؤرشفة.
5. **العمليات والربط:** `accounts`, `account_folders`, `account_pools`, `account_saved_views`, `account_security_alerts`, `growth_account_meta`.
6. **مثال عملي:** يضغط المشرف «استيراد حساب» ← يختار QR أو StringSession ← يفحص البروكسي عبر بوابة `proxy-gate-check` ← يعيّن الدور `adder_only` ← يحفظ.

#### 1.2 الهوية والخصوصية (`profile-studio`) — [منفذ فعلياً / يتطلب جلسة حقيقية للتنفيذ على تيليغرام]
1. **المعلومات:** `AccountProfileStudioPanel.tsx` | المسارات: `/api/accounts-hub/accounts/:id/profile-full`, `/bulk-profile`, `/profiles/bulk-studio`, `/ai-generate-profile`, `/profile-templates`, `/accounts/:id/privacy`, `/bulk-privacy`, `/accounts/:id/photos`, `/check-duplicate-avatar`, `/profile-history`, `/profile-rollback`.
2. **المحتوى والتفاعل:** إدارة الاسم الأول والأخير، اسم المستخدم، البايو (تحقق الطول عبر `validateTelegramBio`)، تاريخ الميلاد، القناة الشخصية، الصور الشخصية، كشف تكرار الصورة الشخصية، توليد هوية بالذكاء الاصطناعي (`gemini-2.5-flash` في `accountsRoutes.ts:396`)، قوالب الهويات، تعديل جماعي مع بث SSE حي، ضبط الخصوصية (الظهور/الهاتف/الدعوات)، والرجوع لتاريخ بروفايل سابق (`rollback`).
3. **الربط:** `account_profile_templates`, `account_profile_history`, `telegramAccountsService.ts`.

#### 1.3 الفاحص الموحد والأمان 2FA (`security-checker`) — [منفذ فعلياً]
1. **المعلومات:** `AccountSecurityCheckerPanel.tsx` | المسارات: `/checker/run`, `/checker/reports`, `/checker/links`, `/checker/phones`, `/audit-unknown-sessions`, `/accounts/:id/2fa`, `/accounts/:id/2fa-secret` (محمي بـ `view_2fa_secrets`)، `/accounts/:id/sessions/terminate-others`, `/alerts/:id/resolve`.
2. **المحتوى والتفاعل:** تشغيل فحص شامل لأسطول الحسابات (تم إزالة سقف 25 حساباً مع بث تقدم SSE)، فحص الجلسات المجهولة وإنهاء الجلسات الأخرى، عرض تنبيهات الأمان وحلّها، إدارة كلمة مرور التحقق بخطوتين 2FA وبريد الاسترداد، فحص دفعات الروابط والأرقام، وعرض تقارير الفحص التاريخية.
3. **الربط:** `account_check_reports`, `account_security_alerts`, `telegramAccountsService.ts`.

#### 1.4 المحوّل والبوتات (`converter`) — [منفذ فعلياً / تصدير محمي]
1. **المعلومات:** `AccountConverterBotsPanel.tsx` (تُستخدم أيضاً في `11.2`).
2. **المحتوى والتفاعل:** تحويل صيغ الجلسات (`GramJS` / `Telethon` / `Pyrogram` عبر `POST /api/accounts-hub/convert-batch` محمي بـ `export_sessions`)، وإدارة بوتات Telegram Bot API (`POST /api/bots`, `DELETE /api/bots/:id`, مزامنة وارد البوت `sync-inbox`, نشر منشور غني `post-rich`, إرسال استطلاع `poll`, معلومات الدردشة `chat-info`).
3. **الربط:** `bot_tokens`, `telegramService.ts`.

#### 1.5 مفاتيح API (`api-gen`) — [منفذ فعلياً]
1. **المعلومات:** قسم داخل `AccountVaultView.tsx` | المسارات: `POST /api/api-keys`, `DELETE /api/api-keys/:id` (محمي بـ `manage_api_keys`).
2. **المحتوى والتفاعل:** إضافة `apiId` و`apiHash` (من `my.telegram.org`) وعنوان التطبيق وربط بروكسي اختياري، مع عرض المفاتيح وحذفها. لا يتضمن إنشاء مفاتيح تلقائي من موقع تيليغرام (إدخال يدوي موثق).
3. **الربط:** `api_keys`.

#### 1.6 بصمات الأجهزة (`fingerprints`) — [منفذ فعلياً]
1. **المعلومات:** `FingerprintsDbPanel.tsx` | المسارات: `GET /api/fingerprints`, `POST /api/fingerprints`, `DELETE /api/fingerprints/:id`, `GET /api/fingerprints/presets`, `POST /api/fingerprints/seed-flagship`.
2. **المحتوى والتفاعل:**
   - زر **«استيراد حزمة 100 جهاز رائد»**: يستدعي `POST /api/fingerprints/seed-flagship` بشكل متكرر آمن (Idempotent) عبر `selectMissingFlagshipPresets` لاستيراد **100 بصمة رائدة** (45 Android, 25 iOS, 12 macOS, 12 Desktop, 6 Web) من `src/data/flagshipFingerprints.ts`.
   - زر **«تصدير JSON»**: يصدّر القائمة المصفاة حالياً كملف JSON.
   - أزرار فلترة حسب المنصة مع عداد (`الكل`, `Android`, `iOS`, `macOS`, `Desktop`, `Web`) + شريط بحث فوري + حاوية جدول/بطاقات قابلة للتمرير (`max-h-[540px]`).
   - نموذج إضافة بصمة مخصصة يدوياً مع تعبئة افتراضية تلقائية حسب المنصة (`getFingerprintPlatformDefaults`) وحذف أي بصمة.
3. **ملاحظة:** تُستخدم البصمات أيضاً في `generateRandomDeviceFingerprint()` في `src/engine/omniLogic.ts:454`.

#### 1.7 التسجيل عبر SMS (`sms-reg`) — [منفذ فعلياً / يتطلب مفتاح API لمزود SMS]
1. **المعلومات:** `SmsRegistrationPanel.tsx` | المسارات: `GET /api/sms/tasks`, `POST /api/sms/config`, `POST /api/sms/balance`, `POST /api/sms/register/start`, `POST /api/sms/register/:id/poll`, `POST /api/sms/register/:id/cancel`.
2. **المحتوى والتفاعل:** اختيار مزود SMS (`sms-activate`, `5sim`, `vak-sms`)، حفظ مفتاح API مشفراً بـ `sealSecret`، فحص الرصيد الحقيقي، اختيار الدولة والمشغّل والبصمة وكلمة مرور 2FA، استئجار رقم، استعلام كود OTP وإتمام تسجيل الحساب على MTProto أو إلغاء التفعيل.
3. **الربط:** `sms_registration_tasks`, `server/smsService.ts`.

#### 1.8 السجلات والإعدادات (`account-logs`) — [منفذ فعلياً]
1. **المعلومات:** `AccountLogsSettingsPanel.tsx` | المسارات: `GET /api/accounts-hub/logs/export`, `GET/POST /api/accounts-hub/settings`, `GET /api/accounts-hub/scheduled-status`, `GET /api/accounts-hub/analytics-summary`, `GET/POST /api/accounts-hub/permissions`.
2. **المحتوى والتفاعل:** إعدادات وحدة الحسابات الافتراضية (سقوف DM/Join/Invite، عتبات `FloodWait`، فترات الفحص التلقائي، عتبات المخاطرة والتعطيل التلقائي)، جدول مصفوفة الصلاحيات (`RoleEligibilityMatrix`) لكل `AccountRole`، عرض السجلات وتصديرها، وملخص تحليلات الحسابات.

---

### وحدة 2: البروكسيات والشبكة
- **المعرف البرمجي:** `proxies_hub` | **الملف:** `src/components/modules/InfrastructureView.tsx` (بوضع `subModule='proxies'`)

#### 2.1 مجمع البروكسيات والفحص (`proxies`) — [منفذ فعلياً]
1. **المكونات:** `ProxyPoolCheckerPanel.tsx`, `ProxyHubExtensionsPanel.tsx`.
2. **المحتوى والتفاعل:**
   - إضافة بروكسي فردي (`SOCKS5`, `HTTP`, `MTProto` مع اشتراط `secret >= 16` محرف لـ MTProto) أو استيراد جماعي (`host:port`, `socks5://`, `t.me/proxy`) عبر `POST /api/proxies` و`POST /api/proxies/bulk`.
   - فحص جميع البروكسيات (`POST /api/proxies/check-all`) وفحص مجمع/تحديد نوع الدوران (`POST /api/proxies/pool-check` الذي يقيس TCP/SOCKS5 ويكشف Static vs Rotating)، وتصدير البروكسيات الفريدة (`POST /api/proxies/export-uniques` محمي بـ `bulk_export`).
   - توسعات البروكسي المتقدمة: إدارة مجمّعات البروكسي (`proxy_pools`)، المزودون والتكلفة (`proxy_providers`)، بيانات الميتا والحجر (`proxy_metadata`)، التوزيع الذكي (`POST /api/ops/proxies/smart-distribute`)، وسجل الفحوصات (`proxy_check_history`).
   - تقييم تطابق موقع البروكسي مع مركز بيانات الحساب DC (`evaluateDcProxyGeoMatch`).

---

### وحدة 3: مختبر الجاهزية والتسخين
- **المعرف البرمجي:** `warmer` | **الملف:** `src/components/modules/WarmerAndScraperView.tsx` (`mode='warmer'`)

#### 3.1 التسخين التدريجي والتصفح (`auto-browse`) — [منفذ فعلياً]
- **المكونات:** `GradualWarmingPanel.tsx` + إعدادات التسخين التلقائي في `WarmerAndScraperView.tsx`.
- **التفاعل:** اختيار خطة تسخين (`7/14/21/30` يوم عبر `buildGradualWarmingMatrix`)، إنشاء/تنفيذ/حذف الخطة (`/api/warmer/plans`), تشغيل التسخين المحسّن (`light / medium / high`) عبر `POST /api/warmer/enhanced-run`, حفظ إعدادات التسخين التلقائي (`POST /api/warmer/auto-config`: القنوات، التفاعل، الفاصل الزمني، محادثات P2P)، وتنفيذ إجراء تسخين فوري لحساب (`POST /api/accounts/:id/warm-action`).

#### 3.2 محادثات الشبكة الداخلية (`mesh-chat`) — [منفذ فعلياً]
- **التفاعل:** اختيار حسابين أو أكثر وإجراء جولة حوار طبيعي بينهما (`POST /api/warmer/mesh-chat` أو `POST /api/warmer/mesh-batch`). يستخدم نموذج `gemini-4-hydrogen` لتوليد حوار عربي طبيعي، مع **حوار بديل ثابت (fallback)** إذا لم يُضبط `GEMINI_API_KEY`.

#### 3.3 تدوير الهوية والملفات (`identity`) — [منفذ فعلياً]
- **التفاعل:** تحديث الاسم/البايو/الصورة لحساب (`POST /api/accounts/:id/profile`) وعرض تفصيل درجة الثقة (`computeTrustBreakdown`).

---

### وحدة 4: الصحة والحماية
- **المعرف البرمجي:** `health_protection` | **الملفات:** يعاد استخدام `AccountVaultView('spambot')`, `CommandCenterView('health-map')`, `InfrastructureView('blacklist')`.

#### 4.1 فحص SpamBot والاستئناف (`spambot`) — [منفذ فعلياً / يتطلب جلسة حية]
- إرسال `/start` إلى `@SpamBot` (`POST /api/accounts/:id/spambot`)، تحليل الرد (`parseSpamBotReply` / `classifySpamBotRestriction`)، وتقديم استئناف (`POST /api/accounts/:id/spambot-appeal`).

#### 4.2 خريطة صحة الحسابات (`health-map`) — [منفذ فعلياً]
- يعرض بطاقات/خريطة الأسطول مع `HealthPolicyPanel.tsx` (`GET/PUT /api/ops/health/policy`, `POST /api/ops/health/snapshot`): ضبط خصومات `FloodWait`، `SpamReport`، فشل الفحص، قاطع الدائرة الكهربائية (`Circuit Breaker`)، وإعادة التسخين التلقائي.

#### 4.3 القائمة السوداء (`blacklist`) — [منفذ فعلياً / ملاحظة معمارية]
- داخل `InfrastructureView.tsx` + مرتبط بجدولي `blacklist` و`suppression_entries` (متزامنان بنطاق `scope`: `global | adder | adder_only | dm` ومصدر `added_by`: `manual | auto`).
- **ملاحظة صادقة:** لم يُدمج الجدولان فعلياً في جدول فيزيائي واحد بعد (ما زالا جدولين متزامنين في قاعدة البيانات).
- التفاعل: إضافة فردية (`POST /api/blacklist`)، إضافة جماعية (`POST /api/blacklist/bulk`)، حذف (`DELETE /api/blacklist/:id`)، وإدارة الحظر من `/api/ops/data/suppression` و`/api/growth-hub/suppression`.

---

### وحدة 5: محرك السحب والاكتشاف
- **المعرف البرمجي:** `scraper` | **الملف الرئيسي:** `src/components/modules/WarmerAndScraperView.tsx` (`mode='scraper'`)

| الكود | القسم الفرعي (`id`) | المكون | الوظائف الرئيسية الفعلية | حالة التنفيذ |
| --- | --- | --- | --- | --- |
| **5.0** | `dashboard` | `ScraperDashboardPanel.tsx` | مؤشرات إجمالي المجموعات المسحوبة، المهام النشطة/المكتملة، إجمالي القواعد والصادرات، اختصارات تنقل سريعة (`GET /api/scraper-hub/dashboard`). | منفذ فعلياً |
| **5.1** | `members-chat` | `ScraperJobBuilderWizard.tsx` | معالج 6 خطوات لبناء مهمة سحب بـ **13 وضعاً** (`SCRAPE_MODE_CATALOG` منها `repliers_forwarders` الـ13)، فلتر رمز التفاعل `reactionEmoji`، عمق المنشورات `scanDepthPosts`، `autoJoin`/`autoLeave`، `outputMode`/`sortOrder`، حفظ قوالب الفلاتر (`scrape_filter_presets.config_json`). **فجوة معروفة:** معاينة عدادات التفاعلات لكل رمز قبل السحب وجدول فحص الروابط المسبق مع زر إزالة غير الصالحة غير مربوطين بالكامل في المعالج. | منفذ (مع الفجوتين) |
| **5.2** | `group-finder` | `ScraperTargetsAndSettingsPanels.tsx` | اكتشاف القنوات والمجموعات (`POST /api/scraper/discover`)، مزامنة مجموعات الأهداف (`targets/sync`) وتصنيفها (`recipient_target_groups`). | منفذ فعلياً |
| **5.3** | `geo-radar` | `ScraperImportExportPanel.tsx` | استيراد وتصدير Excel/CSV (`XLSX`/`CSV` مع UTF-8 BOM)، قراءة الملفات وتحويلها لقاعدة البيانات (`POST /api/scraper-hub/import`). (ملاحظة: الاسم الداخلي `geo-radar` إرث تسمية قديم والوظيفة الفعلية استيراد/تصدير XLSX/CSV). | منفذ فعلياً |
| **5.4** | `media-archive` | قسم داخل `WarmerAndScraperView.tsx` | أرشفة منشورات القنوات والوسائط والتحليل المختصر (`POST /api/scraper/messages`). | منفذ فعلياً |
| **5.5** | `batch-join` | `BatchJoinerPanel.tsx` | الانضمام الدُفعي لقائمة روابط/معرفات حتى 25 هدفاً افتراضياً (`POST /api/scraper/batch-join`). | منفذ فعلياً |
| **5.6** | `databases` | `ScraperDatabasesPanel.tsx` | إدارة `scrape_databases` (إنشاء، حذف، دمج `merge`، طرح `subtract`، تقسيم `split`، تحديث تقييم الجودة `feedback`، تعديل فردي للعميل، مسح شامل مع تأكيد نصي `DELETE_ALL`). | منفذ فعلياً |
| **5.7** | `jobs` | `ScraperJobsQueuePanel.tsx` | طابور مهام السحب، تحديث فوري للفلاتر أثناء التشغيل (`PATCH /jobs/:id/filters`)، إيقاف/استئناف/إلغاء/إعادة محاولة/حذف، ونافذة **ملخص ما بعد السحب والتسليم** (Handoff إلى `adder` أو `messaging`). | منفذ فعلياً |
| **5.8** | `cleaner-exports` | `ScraperCleanerAndExportsPanel.tsx` | منظّف CSV مستقل، دمج عدة ملفات CSV، إدارة الصادرات (`scrape_exports`) مع تحديد متعدد وتنزيل كـ **ZIP** عبر `JSZip`. | منفذ فعلياً |
| **5.9** | `settings` | `ScraperTargetsAndSettingsPanels.tsx` | إعدادات السحب الافتراضية (`scraper_settings`: استبعاد البوتات/المحذوفين، حد التوازي، الفاصل `fetch_delay_ms`، رمز الدولة الافتراضي، مزود التحقق من الهواتف ومفتاحه المشفر). | منفذ فعلياً |

---

### وحدة 6: مختبر البيانات والجمهور
- **المعرف البرمجي:** `audience` | **الملف:** `src/components/modules/AudienceLabView.tsx`
- **6.1 مدير القوائم (`list-manager`)** — [منفذ فعلياً]: عرض جدول `leads`، استيراد CSV (`POST /api/leads/import`)، إزالة التكرار (`POST /api/leads/deduplicate`)، إثراء البايو (`POST /api/scraper/enrich-bios`)، حذف فردي (`DELETE /api/leads/:id`)، وتمرير المحددين (`onLaunchCampaign`) إلى `7.1` أو `8.1`.
- **6.2 الفلاتر الـ 12 الذكية (`filters`)** — [منفذ فعلياً]: تطبيق `filterAudienceLeads()` (استبعاد البوتات/المشرفين/المحذوفين، شرط يوزرنيم/صورة/هاتف/بايو، `premiumOnly`، نافذة آخر ظهور، حد أدنى للرسائل/درجة AI، اللغة، القائمة السوداء، كلمات محظورة أو Regex) + لوحة `DataQualityPipelinePanel.tsx` (تشغيل خط التنظيف والتراجع `undo`، الشرائح الديناميكية `data_segments`، سجل المحو `right_to_erasure_log`).
- **6.3 التقييم بالذكاء الاصطناعي (`ai-scoring`)** — [منفذ فعلياً / يتطلب `GEMINI_API_KEY`]: تقييم الجمهور عبر `POST /api/ai/lead-score` (`gemini-4-hydrogen`) مع إخراج منظم (درجة 0–100 واللغة).
- **6.4 فاحص أرقام الهواتف (`phone-checker`)** — [منفذ فعلياً / يتطلب جلسة حقيقية]: فحص الأرقام على MTProto (`POST /api/leads/check-phones` أو `/api/scraper-hub/phone-checks`) وحفظ النتائج (`POST /api/leads/save-phone-results`).

---

### وحدة 7: النمو والدعوة والإضافة
- **المعرف البرمجي:** `adder` | **الملف الرئيسي:** `src/components/modules/AdderEngineView.tsx` (مع تفويض `7.9` إلى `GrowthBoostView`).

| الكود | القسم الفرعي (`id`) | المكون | الوظائف الرئيسية الفعلية | حالة التنفيذ / فجوات |
| --- | --- | --- | --- | --- |
| **7.0** | `dashboard` | `GrowthDashboardPanel.tsx` | لوحة مؤشرات النمو والتنبيهات، السعة اليومية، الأهداف، اختصارات الأقسام الفرعية (`GET /api/growth-hub/dashboard`). | منفذ فعلياً |
| **7.1** | `campaign-builder` | `GrowthDirectInvitePanel.tsx`, `LiveCampaignMonitor.tsx`, `AdderToolsPanels.tsx` | إطلاق حملة إضافة/دعوة/رسالة برابط (`dm_with_link` يُحوّل لـ `dm_outreach`)، معاينة تجريبية (`dry-run`)، **دعوة مباشرة فورية** (`direct-invite-ephemeral` مع `account_busy_lock`)، **مدير الأهداف الفاشلة** (إعادة محاولة/قائمة سوداء `adder_only`/تصدير CSV)، المراقبة الحية عبر SSE مع أزرار `pause/resume/skip_target/force_switch/set_speed`، **حفظ نقاط الاستئناف `campaign_checkpoints`**، ومضاعف التأخير التكيفي (`adaptiveDelayMultiplier`). **فجوات:** أزرار `+30%/-30%` الفورية وشاشة استراحة الموجات وتبويب استئناف مخصص وتعديل الحدود أثناء التشغيل وفحص صلاحيات الوجهة قبل الإطلاق غير مكتملة بالكامل. | منفذ (مع فجوات UI ثانوية) |
| **7.2** | `rotation` | `RotationControlPanel.tsx` + `LiveCampaignMonitor.tsx` | **منظومة التدوير E1–E11:** 4 أنماط تدوير (`ROTATION_PROFILES`)، Duty Cycle 30% الشرطي (يتفعل فقط عند ≥4 حسابات نشطة)، التوقيت البشري (`sampleTimingDelayMs`)، ترتيب الطابور (`reorder`، تقديم، تخطي، إيقاف مؤقت، استبعاد، إعادة دمج)، قواعد الاستبعاد الـ7، مراقب التوقف الصامت (`stall-check`)، عدّاد إعادة التصفير، تصفير العدادات، تحليلات التدوير (`growth_audit_log`)، وتنبيهات البوت بمعدل إجباري `minIntervalSec >= 60`. **فجوات:** تطبيق وزن 5 معايير داخل `selectNextWorkerAccount`، قراءة `queue_order` فعلياً في `campaignRunner.ts`، زر «خلط» ومعاينة الهستوجرام وتصفير 3 أزرار لم تُضف بعد. | منفذ (مع فجوات تفصيلية موثقة) |
| **7.3** | `destinations` | `GrowthDestinationsPanel` | إدارة القنوات/المجموعات الوجهة (`destinations`)، الفحص الحي (`inspect-live`)، تنظيف رسائل الخدمة (`clean-service`)، حدود السعة اليومية والتدوير التلقائي. | منفذ فعلياً |
| **7.4** | `methods` | `GrowthMethodsAndLinksPanel` | كتالوج الـ12 طريقة نمو، إنشاء روابط دعوة فردية/جماعية/حية (`create-live`)، إلغاء حي (`revoke-live`)، وتوليد رموز **QR** (`GET /invite-links/:id/qr`). | منفذ فعلياً |
| **7.5** | `join-requests` | `GrowthJoinRequestsPanel.tsx` | فرز طلبات الانضمام (قواعد `growth_destination_rules`: صورة/يوزرنيم/اشتراك إجباري/حظر بوتات/كلمات محظورة)، موافقة/رفض فردي وجماعي وحي، اختبار البوت، وتصدير CSV. | منفذ فعلياً |
| **7.6** | `results` | `GrowthResultsPanel` + `AdderAnalyticsPanel` | جدول نتائج الأهداف (`growth_target_outcomes`)، رسم بياني دائري SVG للقائمة السوداء حسب `scope`، تتبع الاحتفاظ (Day 1 / Day 7)، تغذية راجعة للقائمة السوداء، تحليلات الإضافة (`buildAdderAnalytics`) مع طباعة `window.print()` وتصدير CSV، وسجل تدقيق النمو (`growth_audit_log`). | منفذ فعلياً |
| **7.7** | `onboarding` | `GrowthAccountsEligibilityPanel` + `GrowthOnboardingAndCompliancePanel` | استقبال الأعضاء (ترحيب، قواعد، كابتشا)، جدول أهلية الحسابات، والامتثال وحظر القُصّر (`MinorGuard`). | منفذ فعلياً |
| **7.8** | `settings` | `GrowthSettingsPanel` | إعدادات الوتيرة (`PACING_PRESETS`: `quiet/normal/fast/manual`)، سياسات معالجة الأخطاء الـ16 (`DEFAULT_ERROR_POLICIES`)، والتدرج اليومي `Ramp-Up`. | منفذ فعلياً |
| **7.9** | `auto-join-leave` | `GrowthBoostView.tsx` | انضمام/مغادرة فردي أو دُفعي لمجموعات/قنوات (`POST /api/growth/join-leave`, `/batch-join-leave`). | منفذ فعلياً |

---

### وحدة 8: حملات المراسلة والاستقطاب
- **المعرف البرمجي:** `messaging` | **الملف:** `src/components/modules/OutreachInboxView.tsx`
- **8.1 حملات الرسائل المباشرة (`dm-campaigns`)** — [منفذ فعلياً]: إنشاء وإطلاق حملة DM مع Spintax (`resolveSpintax`)، توليد Spintax بالذكاء الاصطناعي (`POST /api/ai/spintax`)، استهداف قائمة `stagedLeadIds` أو قائمة انتظار DM Fallback المحمية (`inDmFallbackQueue = true` عند `UserPrivacyRestrictedError`)، وتوسعات `OutreachCrmExtensionsPanel.tsx` (قوالب الرسائل `message_templates` وفحص جودة الرسالة الأولى `auditFirstMessagePolicy`).
- **8.2 تسلسلات المتابعة (`sequences`)** — [منفذ فعلياً]: بناء خطوات متابعة متعددة (`POST /api/settings/followup`) تُنفَّذ تلقائياً في `campaignRunner.ts` عبر `shouldSendMultiStepFollowUp` عند عدم رد العميل بعد انقضاء الساعات المحددة.

---

### وحدة 9: النشر المجدول والمحتوى
- **المعرف البرمجي:** `publishing` | **الملفات:** `GrowthBoostView.tsx`, `InfrastructureView('scheduler')`, `GrowthHubExtensionsPanel.tsx`
- **9.1 جدولة المنشورات (`scheduler`)** — [منفذ فعلياً]: تبويبان داخليان في `App.tsx:722`:
  - **طابور المنشورات المجدولة:** إضافة/حذف منشورات (`POST/DELETE /api/growth/scheduled-posts`) مع زر رابط وصورة تنشرها الحلقة الخلفية عبر Bot API.
  - **ساعات العمل والنوافذ الزمنية:** ضبط `WorkSchedule` (ساعات البداية والنهاية، المنطقة الزمنية، **7 أزرار لأيام الأسبوع**، ومفتاح **قفل الليل `00:00–06:00` `nightLockEnabled`**).
- **9.2 المشاهدات والتفاعلات (`views-reactions`)** — [منفذ فعلياً]: تفاعل ومشاهدات منشورات (`POST /api/growth/react-post`)، تعليق ذكي بالذكاء الاصطناعي (`POST /api/growth/neurocomment`)، معيد توجيه تلقائي (`forwarder_links` مع تجربة تحويل النص)، قواعد الاعتراض (`interceptor_rules`)، وسمعة القنوات (`channel_reputation`).

---

### وحدة 10: التفاعل والاستطلاعات
- **المعرف البرمجي:** `engagement` | **الملف:** `GrowthBoostView.tsx('poll-voter')`
- **10.1 التصويت في الاستطلاعات (`poll-voter`)** — [منفذ فعلياً / يتطلب جلسة حقيقية]: تصويت آلي بالأسطول في استطلاعات تيليغرام (`POST /api/growth/vote-poll`) بتحديد رابط المنشور ورقم الخيار.

---

### وحدة 11: أدوات الإنشاء والتحويل
- **المعرف البرمجي:** `creation_tools` | **الملفات:** `AdderEngineView('group-cloner')`, `AccountVaultView('converter')`, `BatchCreatorPanel.tsx`
- **11.1 استنساخ المجموعات (`group-cloner`)** — [منفذ فعلياً]: نسخ محتوى/بنية مجموعة مصدر إلى مجموعة هدف (`POST /api/adder/clone-group`).
- **11.2 محوّل الجلسات (`converter`)** — [منفذ فعلياً]: يعيد استخدام `AccountConverterBotsPanel.tsx`.
- **11.3 منشئ المجموعات بالدفعات (`batch-creator`)** — [منفذ فعلياً]: إنشاء عدة مجموعات أو قنوات دفعة واحدة عبر حساب مضيف (`POST /api/ops/creation/batch-create`).

---

### وحدة 12: منسّق الحملات والقيادة
- **المعرف البرمجي:** `campaign_orchestrator` | **الملف:** `src/components/modules/CommandCenterView.tsx`
- **12.1 نظرة عامة (`overview`)** — [منفذ فعلياً]: مؤشرات الأسطول الحقيقية (الحسابات النشطة/المقيدة/البوتات/البروكسيات/قائمة DM Fallback)، إحصائيات يومية، سجل الأحداث (`logs`) مع زر مسح (`DELETE /api/logs`) وتصدير CSV، ولوحة `WorkflowAndAlertsPanel.tsx` (سلاسل المهام المؤتمتة `workflow_chains` والتنبيهات التشغيلية `operational_alerts`).
- **12.2 المراقبة الحية (`live-monitor`)** — [منفذ فعلياً]: متابعة كافة المهام الحية (`tasks`) مع أزرار تشغيل/إيقاف (`POST /api/tasks/:id/toggle`) وحذف (`DELETE /api/tasks/:id`) وبيانات Telemetry الحقيقية.
- **12.3 خريطة صحة الحسابات (`health-map`)** — [منفذ فعلياً]: توزيع حالات الحسابات التسع (`ACCOUNT_STATE_META`)، فك الحجر الصحي المباشر، وسياسات الصحة (`HealthPolicyPanel.tsx`).

---

### وحدة 13: صندوق الوارد الموحد
- **المعرف البرمجي:** `inbox` | **الملفات:** `OutreachInboxView('unified-inbox')`, `InboxCrmPipelinePanel.tsx`
- **13.1 المحادثات والرد الذكي (`unified-inbox`)** — [منفذ فعلياً]: مزامنة الرسائل الواردة من حسابات تيليغرام (`POST /api/inbox/sync`)، إرسال ردود (`POST /api/inbox/send`)، تعيين مقروء (`read`)، تحديث الحالة والملاحظات (`PATCH /threads/:id`, `/notes`)، اقتراح رد ذكي عبر Gemini (`POST /api/ai/inbox-reply`)، ضبط الرد الآلي التلقائي (`POST /api/settings/auto-responder` وقواعد الكلمات المفتاحية `auto_responder_rules`)، ولوحة **CRM Pipeline** (`crm_thread_meta`: مرحلة الصفقة، القيمة، الموظف، التأجيل Snooze، SLA).

---

### وحدة 14: التحليلات والتقارير
- **المعرف البرمجي:** `analytics` | **الملفات:** `AnalyticsView.tsx`, `AnalyticsOperationsPanel.tsx`
- **14.1 تقارير الحملات (`campaign-reports`)** — [منفذ فعلياً]: إحصائيات يومية (`dailyStats`) ومعدلات نجاح/فشل المهام + `GET /api/ops/analytics/full` (ROI والتكلفة وجودة المصادر وقمع CRM).
- **14.2 أداء الحسابات (`account-perf`)** — [منفذ فعلياً]: مقارنة الحصص اليومية، درجات الثقة، وحالات الحسابات.
- **14.3 مركز التصدير (`export-center`)** — [منفذ فعلياً]: تصدير CSV للحملات/الأداء/البيانات (`GET /api/ops/analytics/export-csv`)، تقارير جاهزة محفوظة (`saved_reports` عبر `POST /api/ops/analytics/reports/:preset`)، وإعدادات دفتر التكاليف (`cost_ledger_settings`).

---

### وحدة 15: إدارة المنصة والنظام
- **المعرف البرمجي:** `platform` | **الملفات:** `PlatformView.tsx`, `InfrastructureView.tsx`, `SystemSettingsPanel.tsx`, `PlatformIntegrationsPanel.tsx`
- **15.1 مساحات العمل (`workspaces`)** — [منفذ فعلياً]: `WorkspacesPanel.tsx` — إنشاء/تعديل/حذف/تبديل مساحات العمل (`GET/POST/PATCH/DELETE /api/platform/workspaces`).
- **15.2 المستخدمون والمشغلون (`users`)** — [منفذ فعلياً]: `PlatformUsersPanel.tsx` — إعداد المالك، إضافة أعضاء وتحديد نطاق حسابات/مجلدات/انتهاء صلاحية، إصدار وإلغاء الدعوات، تفعيل/تعطيل `requireAuth`، إعداد والتحقق من `TOTP 2FA`، وإلغاء الجلسات.
- **15.3 الأدوار والصلاحيات (`rbac`)** — [منفذ فعلياً]: `PlatformRbacPanel.tsx` — إدارة الأدوار النظامية الـ5 وإنشاء/حذف أدوار مخصصة بصلاحيات الوحدات الـ15 والصلاحيات الحساسة الـ7.
- **15.4 الموافقات وسجل التدقيق (`approvals`)** — [منفذ فعلياً]: `ApprovalsAndAuditPanel.tsx` — طلبات الموافقة الحساسة وقراراتها (لا يمكن لمقدم الطلب اعتماد طلبه ذاتياً إلا المالك) وسجل التدقيق المرتبط بسلسلة هاش **SHA-256** (`rbac_audit_events`).
- **15.5 النسخ الاحتياطي (`backup`)** — [منفذ فعلياً]: `InfrastructureView('backup')` — تصدير لقطة قاعدة البيانات الخام (`GET /api/backup/export-raw`، يتطلب `bulk_export`)، استعادة كاملة (`POST /api/backup/restore`، يتطلب `transfer_ownership`)، وتصدير/استعادة أرشيف الحسابات المشفر (`encrypted-export` / `encrypted-restore` حتى `55mb`).
- **15.6 إعدادات النظام (`system-settings`)** — [منفذ فعلياً]: `SystemSettingsPanel.tsx` + `PlatformIntegrationsPanel.tsx`:
  - مهل الاتصال وإعادة المحاولة، `maxParallelWorkers`, `globalDelayMinMs/MaxMs`, `floodWaitErrorCap`, مزود الكابتشا وفحص الرصيد (`POST /api/system/captcha-balance`), مزود الذكاء الاصطناعي (`aiProvider`, `aiModel`, `aiBaseUrl`).
  - مفاتيح المنصة `platform_api_keys` (تبدأ بـ `ak_`)، نقاط **Webhooks** الموقعة بـ HMAC-SHA256 مع اختبار فوري، إعدادات إشعارات بوت تيليغرام الخارجية، النسخ الاحتياطي التلقائي، التنظيف حسب مدة الاحتفاظ (`retention/prune-now`)، وحزمة دعم التشخيص (`diagnostics/support-bundle`).

---

## 4. توثيق العمليات والوظائف الأساسية بالتفصيل

| العملية | نقطة البدء | المدخلات والتحقق | مسار التنفيذ والخلفية | الحفظ والنتيجة والأخطاء المحتملة |
| --- | --- | --- | --- | --- |
| **إضافة/استيراد حساب تيليغرام** | `1.1` → استيراد | هاتف/QR/StringSession/ZIP + بروكسي اختياري (`proxy-gate-check`) | `POST /api/accounts/login/start` + `complete` أو `/accounts/import-session` أو `/accounts-hub/batch-import` → `telegramService.ts` | يحفظ في `accounts` (يشفّر `sessionString` عند ضبط `OMNI_ENCRYPTION_KEY`). أخطاء: `SESSION_PASSWORD_NEEDED`, `PHONE_CODE_INVALID`, فشل البروكسي. |
| **فحص صحة الحساب الموحد** | `1.1` أو `1.3` | نطاق الحسابات (`all_active`/محددون) | `POST /api/accounts-hub/checker/run` → `runUnifiedAccountsChecker` → `computeAccountHealthAndRisk` (`includeDeepFactors`) | يحفظ في `accounts`, `account_check_reports`, `account_health_history`. يبث SSE ويُحدّث `trustScore` والمرحلة الساعية (1–4). |
| **استيراد حزمة 100 بصمة رائدة** | `1.6` | بدون مدخلات | `POST /api/fingerprints/seed-flagship` → `selectMissingFlagshipPresets` → `insertFingerprint` | يضيف البصمات الناقصة فقط في `fingerprints_db` (Idempotent) ويعيد `{ inserted, skipped, totalPresets, dbCount }`. |
| **إنشاء وتشغيل مهمة سحب** | `5.1` | الوضع (1–13)، الأهداف، الحسابات، الحدود، الفلاتر، قاعدة الوجهة | `POST /api/scraper-hub/jobs` → `scraperJobRunner.ts` (يحجز `account_busy_lock`) | يحفظ في `scrape_jobs`, `leads`, `scrape_exports`. يدعم تعديل الفلاتر حياً عبر `PATCH /jobs/:id/filters`. أخطاء: حساب مشغول/مقيّد أو قناة خاصة. |
| **تنظيف وتنقية قائمة جمهور** | `5.8` أو `6.2` | قائمة `leads` + قاعدة عدم الإضافة + رمز دولة افتراضي | `POST /api/ops/data/pipeline/run` → `runDataCleaningPipeline` | يحفظ لقطة قبل التنظيف في `data_cleaning_runs` لإتاحة `undo`. يوحّد E.164 واليوزرنيم ويصنف hot/warm/cold. |
| **إطلاق حملة إضافة/دعوة/DM** | `7.1` أو `8.1` | الوجهة، الحسابات، الأهداف، الوتيرة، طريقة الدعوة | `POST /api/growth-hub/campaigns/launch` → `campaignRunner.ts` (يحجز `account_busy_lock`، يفحص `effectiveWindow` و`computeEffectiveDailyCap` وDuty Cycle) | يحفظ في `tasks`, `campaign_checkpoints`, `growth_target_outcomes`, `growth_audit_log`. عند `UserPrivacyRestrictedError` يُفعّل `inDmFallbackQueue = true` **دون حجبه عن DM**. |
| **التحكم الحي بالمهمة** | `7.1` أو `7.2` | `action` (`pause/resume/skip_target/force_switch/set_speed`) | `POST /api/growth-hub/campaigns/:taskId/control` → يحدّث `tasks.configJson` | يُطبَّق على دورة التنفيذ التالية ويظهر فوراً عبر SSE. |
| **تفعيل إيقاف طارئ شامل** | الشريط العلوي | نقر الزر (فعّال عند وجود مهام جارية) | `POST /api/tasks/kill-switch` | يفعّل `killSwitchTriggered` ويوقف كافة المهام الجارية عبر `campaignRunner.ts`. يُستأنف عبر `POST /api/tasks/resume`. |
| **إدارة الموافقات الحساسة** | `15.4` | نوع الإجراء، المورد، السبب | `POST /api/platform/approvals` ← `POST /api/platform/approvals/:id/decision` (`canApproveRequest`) | يُحفظ في `approval_requests` ويُسجَّل في سلسلة التدقيق `rbac_audit_events` بهاش SHA-256. |
| **النسخ الاحتياطي والاستعادة** | `15.5` | ملف JSON أو أرشيف ZIP مشفر | `GET /api/backup/export-raw` (يتطلب `bulk_export`) / `POST /api/backup/restore` (`transfer_ownership`) | يصدر أو يستعيد الجداول كاملةً؛ يختم السجل في `rbac_audit_events`. |

---

## 5. سيناريوهات الاستخدام العملية الكاملة

### سيناريو 1: تجهيز أسطول جديد من الصفر حتى أول حملة إضافة آمنة
1. **البداية:** `1.6 بصمات الأجهزة` ← النقر على **«استيراد حزمة 100 جهاز رائد»** (ينشئ 100 بصمة في `fingerprints_db`).
2. **البروكسيات:** `2.1` ← لصق بروكسيات `SOCKS5` ← **فحص جميع البروكسيات** (التأكد من `online`).
3. **استيراد الحسابات:** `1.1` ← **استيراد حساب** ← ربط كل حساب ببروكسي وبصمة ← التحقق عبر `1.3 الفاحص الموحد` (تحديث `healthScore`).
4. **تعيين الأدوار:** من `1.1` تعيين `scraper_only` لحسابات الجمع، `adder_only` لحسابات الإضافة، و`reserve` للاحتياطي المعزول.
5. **التسخين:** `3.1` ← تفعيل خطة تسخين 7–14 يوماً قبل الإدخال الإنتاجي.
6. **ضبط ساعات العمل:** `9.1` ← تبويب **«ساعات العمل والنوافذ الزمنية»** ← تفعيل قفل الليل `00:00–06:00` وتحديد الأيام.
7. **النتيجة:** أسطول مؤهل ومتوافق جغرافياً وجاهز للتشغيل دون تعريض الحسابات الأساسية (`primary`).

### سيناريو 2: جمع جمهور من منافسين → تنقية → إضافة → تحويل المقيّدين لرسائل DM
1. `5.1` ← اختيار وضع `channel_comments` أو `active_writers` ← اختيار حساب `scraper_only` ← حفظ في قاعدة جديدة ← تشغيل.
2. `5.7` ← مراقبة التقدم الحي ← عند الاكتمال النقر على **التسليم إلى مختبر الجمهور/الإضافة**.
3. `6.2` ← تطبيق الفلاتر الـ12 وتشغيل خط التنظيف لإزالة البوتات والتكرارات والأرقام غير الصالحة.
4. `7.1` ← تشغيل **معاينة تجريبية (Dry-Run)** أولاً للتحقق من السقف الموحد (`computeEffectiveDailyCap`) وعدد الحسابات (تفعيل Duty Cycle 30% تلقائياً عند ≥4).
5. `7.1` ← إطلاق الحملة ومراقبتها في `LiveCampaignMonitor`؛ عند `UserPrivacyRestrictedError` يُعلَّم الهدف بـ `inDmFallbackQueue = true`.
6. `8.1` ← اختيار قائمة **DM Fallback** وإطلاق حملة رسالة لطيفة بـ Spintax ورابط الدعوة.

### سيناريو 3: حماية فريق متعدد المشغلين بصلاحيات محدودة وموافقات
1. `15.2` ← إعداد حساب المالك بكلمة مرور قوية (8 أحرف + حرف إنجليزي + رقم) وتفعيل `TOTP`.
2. `15.2` ← تفعيل **بوابة الدخول الإلزامية (`requireAuth`)**.
3. `15.2` ← إصدار دعوة بدور **`operator`** وتقييدها بمجلد أو حسابات محددة (`scopedAccountIds`/`scopedFolderIds`).
4. يحاول المشغل تصدير الجلسات ← يرفضه الخادم بـ **`403`** ويسجّل `deny` في `rbac_audit_events`.
5. يرفع المشغل طلب موافقة في `15.4` ← يراجعه `owner` أو `admin` (ليس مقدم الطلب نفسه) ويوافق أو يرفض.

---

## 6. المستخدمون والأدوار والصلاحيات

يوجد في النظام **مستويان متميزان وواضحان من الأدوار** (ولا يوجد نظام ثالث):

### 6.1 أدوار المشغلين (Platform RBAC — `src/engine/platformRbacLogic.ts`)

| الدور (`slug`) | الاسم العربي | الوحدات المسموحة (`read`/`write`) | الصلاحيات الحساسة الممنوحة |
| --- | --- | --- | --- |
| `owner` | المالك (Owner) | **الكل (15 وحدة): `read, write`** | جميع الـ 7 (`view_phones`, `export_sessions`, `view_2fa_secrets`, `delete_accounts`, `transfer_ownership`, `bulk_export`, `manage_api_keys`) |
| `admin` | مدير عام (Admin) | **الكل (15 وحدة): `read, write`** | 5 (`view_phones`, `export_sessions`, `delete_accounts`, `bulk_export`, `manage_api_keys`) — **لا يملك** `view_2fa_secrets` أو `transfer_ownership` |
| `supervisor` | مشرف عمليات (Supervisor) | الوحدات 1–13 (`read, write`)، `analytics` و`platform` (`read`) | 2 (`view_phones`, `bulk_export`) |
| `operator` | مشغل (Operator) | `accounts_hub`, `proxies_hub`, `health_protection`, `analytics` (`read`)؛ الباقي (`read, write`)؛ **`platform`: لا شيء** | لا شيء (`[]`) |
| `viewer` | مشاهد فقط (Viewer) | **الكل (15 وحدة): `read` فقط** | لا شيء (`[]`) |

**آلية المصادقة والتشفير (`server/security/platformAuth.ts`):**
- كلمات المرور: `scrypt` بملح عشوائي 16 بايت ومقارنة ثابتة الزمن `crypto.timingSafeEqual`.
- المصادقة الثنائية TOTP: معيار RFC 4648 Base32 (6 أرقام كل 30 ثانية مع نافذة تفاوت `±1`).
- الجلسات: رموز عشوائية `base64url` يُخزّن **تجزئتها SHA-256 فقط** في `platform_sessions.token_hash`.
- مفاتيح المنصة الخارجية (`platform_api_keys`): تبدأ بـ `ak_` وتتحقق بنطاقات (`read:state`, `write:leads`, `write:campaigns`, `read:inbox`, `manage:proxies`, `read:logs`).
- سلسلة التدقيق (`rbac_audit_events`): غير قابلة للتعديل (append-only) مع `entry_hash = SHA256(prev_hash|id|workspaceId|actorUserId|action|targetType|targetId|decision|detailsJson|createdAt)`.
- **ملاحظة صادقة:** دالة `enforceSensitivePermission` تُطبّق فعلياً على 16 نقطة حساسة في `server.ts` و`server/routes/accountsRoutes.ts` (تصدير/حذف/2FA/مفاتيح/نسخ احتياطي). أما نقاط الكتابة التشغيلية العامة فتعتمد أساساً على التحقق من `requireAuth` ومفاتيح API scopes عند استخدام `ak_`.

### 6.2 أدوار حسابات تيليغرام (`AccountRole` — مصدر الحقيقة الوحيد `src/engine/accountVaultLogic.ts:274`)

| الدور | الوصف العربي | الدور المشتق في النمو | الوحدات المؤهلة افتراضياً (`DEFAULT_ROLE_ELIGIBILITY_MATRIX`) |
| --- | --- | --- | --- |
| `primary` | أساسي (محمي) | `backup` | `warmer`, `publishing`, `engagement`, `creation_tools` |
| `worker` | عامل متعدد | `inviter` | **جميع الوحدات الـ 7** |
| `reserve` | احتياطي (معزول تماماً) | `backup` | **لا شيء (`[]`)** |
| `scraper_only` | سحب فقط | `assistant` | `warmer`, `scraper` |
| `adder_only` | إضافة/DM فقط | `inviter` | `warmer`, `adder`, `messaging` |
| `commenter` | معلّق | `assistant` | `warmer`, `publishing`, `engagement` |
| `sender` | مرسل | `assistant` | `warmer`, `messaging` |
| `host` | مضيف | `assistant` | `warmer`, `scraper`, `publishing`, `creation_tools` |

---

## 7. قاعدة البيانات ونموذج البيانات

- **النوع:** SQLite (Node.js v22 `node:sqlite` — `DatabaseSync`) في وضع `WAL`.
- **المسار:** `data/omni_suite.db` (مُستبعد من Git).
- **عدد الجداول الفعلي:** **78 جدولاً** | **عدد الأعمدة الإجمالي:** **952 عموداً**.
- **العزل متعدد المستأجرين:** معظم الجداول تحمل العمود `workspace_id` مفهرساً (`idx_<table>_workspace_id` / `idx_<table>_ws`).
- **التشفير عند السكون (At-Rest Encryption):** دالتا `sealSecret`/`unsealSecret` في `server/db.ts:151-179` تستخدمان **AES-256-GCM** بصيغة `enc:v1:<iv>:<tag>:<ciphertext>` **عند تعيين `OMNI_ENCRYPTION_KEY`**. إذا كان المتغير فارغاً، تُحفظ الأسرار نصاً صريحاً في SQLite!
- **ترتيب الترحيلات (تم التحقق منه على قاعدة فارغة):** `runOmniSuiteMigrations` → `runOperationsMigrations` → `runScraperMigrations` → `runGrowthMigrations` → `SECTION_A_MIGRATIONS` → `SECTION_B_MIGRATIONS`.
- **ملاحظة علاقات خارجية (Foreign Keys):** SQLite هنا تعتمد على **العلاقات المنطقية على مستوى التطبيق**؛ قيد FK فيزيائي واحد فقط موجود في الجدول `messages` (`fks=1` مرتبط بـ `threads`).

### 7.1 مخطط العلاقات الرئيسي (Mermaid ER Diagram)

```mermaid
erDiagram
  workspaces ||--o{ workspace_memberships : "يحتوي"
  platform_users ||--o{ workspace_memberships : "عضو"
  platform_roles ||--o{ workspace_memberships : "يمنح"
  workspaces ||--o{ accounts : "يملك"
  account_folders ||--o{ accounts : "يصنف"
  account_pools ||--o{ accounts : "يجمع"
  proxies ||--o{ accounts : "يوصل"
  api_keys ||--o{ accounts : "يوثق"
  accounts ||--o| growth_account_meta : "ميتا النمو"
  accounts ||--o| warming_plan_progress : "خطة تسخين"
  accounts ||--o{ account_contacts : "جهات اتصال"
  accounts ||--o{ account_profile_history : "تاريخ هوية"
  accounts ||--o{ account_security_alerts : "تنبيهات"
  threads ||--o{ messages : "رسائل (FK)"
  threads ||--o| crm_thread_meta : "بيانات CRM"
  scrape_databases ||--o{ leads : "يضم"
  scrape_jobs ||--o{ scrape_exports : "ينتج"
  destinations ||--o{ invite_links : "روابط"
  destinations ||--o{ join_requests : "طلبات انضمام"
  destinations ||--o| growth_destination_rules : "قواعد فرز"
  tasks ||--o| campaign_checkpoints : "نقطة استئناف"
  tasks ||--o{ growth_target_outcomes : "نتائج أهداف"
  webhook_endpoints ||--o{ webhook_deliveries : "تسليمات"
```

### 7.2 الجرد الكامل للجداول الـ 78 وحقولها (مستخرج آلياً من `data/omni_suite.db`)

> لإبقاء الوثيقة واضحة ومرتبة ومطابقة 100% للمخطط الفعلي، يُعرض كل جدول باسمه وعدد صفوفه الحالية وفهارسه، ثم جدول حقوله (`العمود | النوع | إلزامي؟ | مفتاح أساسي | القيمة الافتراضية`).

#### جدول `account_check_reports` (6 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_account_check_reports_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `-` |
| `scope` | `TEXT` | نعم | — | `-` |
| `total_checked` | `INTEGER` | نعم | — | `0` |
| `results_json` | `TEXT` | نعم | — | `'[]'` |
| `created_at` | `DATETIME` | لا | — | `CURRENT_TIMESTAMP` |

#### جدول `account_contacts` (8 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_account_contacts_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `INTEGER` | نعم | PK#1 | `-` |
| `account_id` | `INTEGER` | نعم | — | `-` |
| `phone` | `TEXT` | نعم | — | `-` |
| `first_name` | `TEXT` | لا | — | `-` |
| `last_name` | `TEXT` | لا | — | `-` |
| `is_mutual` | `INTEGER` | نعم | — | `0` |
| `created_at` | `DATETIME` | لا | — | `CURRENT_TIMESTAMP` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |

#### جدول `account_folders` (6 عمود · صفوف حالية: 5 · FKs: 0 · الفهارس: `idx_account_folders_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `INTEGER` | نعم | PK#1 | `-` |
| `name` | `TEXT` | نعم | — | `-` |
| `color` | `TEXT` | نعم | — | `'#0284c7'` |
| `is_system` | `INTEGER` | نعم | — | `0` |
| `created_at` | `DATETIME` | لا | — | `CURRENT_TIMESTAMP` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |

#### جدول `account_health_history` (9 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_account_health_history_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `INTEGER` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `account_id` | `TEXT` | نعم | — | `-` |
| `health_score` | `INTEGER` | نعم | — | `-` |
| `risk_score` | `INTEGER` | نعم | — | `-` |
| `circuit_state` | `TEXT` | نعم | — | `'closed'` |
| `delta` | `INTEGER` | نعم | — | `0` |
| `reason` | `TEXT` | نعم | — | `-` |
| `recorded_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `account_pools` (7 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_account_pools_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `-` |
| `name` | `TEXT` | نعم | — | `-` |
| `description` | `TEXT` | نعم | — | `''` |
| `campaign_tag` | `TEXT` | نعم | — | `''` |
| `color` | `TEXT` | نعم | — | `'#0284c7'` |
| `created_at` | `DATETIME` | لا | — | `CURRENT_TIMESTAMP` |

#### جدول `account_profile_history` (10 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_account_profile_history_acc`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `-` |
| `account_id` | `TEXT` | نعم | — | `-` |
| `first_name` | `TEXT` | نعم | — | `''` |
| `last_name` | `TEXT` | نعم | — | `''` |
| `username` | `TEXT` | نعم | — | `''` |
| `bio` | `TEXT` | نعم | — | `''` |
| `birthdate` | `TEXT` | لا | — | `-` |
| `personal_channel` | `TEXT` | لا | — | `-` |
| `created_at` | `DATETIME` | لا | — | `CURRENT_TIMESTAMP` |

#### جدول `account_profile_templates` (9 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_account_profile_templates_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `-` |
| `name` | `TEXT` | نعم | — | `-` |
| `kind` | `TEXT` | نعم | — | `'full_persona'` |
| `first_names_json` | `TEXT` | نعم | — | `'[]'` |
| `last_names_json` | `TEXT` | نعم | — | `'[]'` |
| `bio_templates_json` | `TEXT` | نعم | — | `'[]'` |
| `gender` | `TEXT` | نعم | — | `'any'` |
| `created_at` | `DATETIME` | لا | — | `CURRENT_TIMESTAMP` |

#### جدول `account_saved_views` (8 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_account_saved_views_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `-` |
| `name` | `TEXT` | نعم | — | `-` |
| `filters_json` | `TEXT` | نعم | — | `'{}'` |
| `visible_columns_json` | `TEXT` | نعم | — | `'[]'` |
| `sort_by` | `TEXT` | نعم | — | `'joinedPanelAt'` |
| `sort_dir` | `TEXT` | نعم | — | `'desc'` |
| `created_at` | `DATETIME` | لا | — | `CURRENT_TIMESTAMP` |

#### جدول `account_security_alerts` (12 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_account_security_alerts_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `-` |
| `account_id` | `TEXT` | نعم | — | `-` |
| `account_phone` | `TEXT` | نعم | — | `-` |
| `alert_type` | `TEXT` | نعم | — | `-` |
| `severity` | `TEXT` | نعم | — | `'warning'` |
| `title` | `TEXT` | نعم | — | `-` |
| `details` | `TEXT` | نعم | — | `''` |
| `session_hash` | `TEXT` | لا | — | `-` |
| `status` | `TEXT` | نعم | — | `'open'` |
| `created_at` | `DATETIME` | لا | — | `CURRENT_TIMESTAMP` |
| `resolved_at` | `DATETIME` | لا | — | `-` |

#### جدول `accounts` (66 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_accounts_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `phone` | `TEXT` | نعم | — | `-` |
| `displayName` | `TEXT` | نعم | — | `-` |
| `username` | `TEXT` | نعم | — | `-` |
| `state` | `TEXT` | نعم | — | `-` |
| `sessionFormat` | `TEXT` | نعم | — | `-` |
| `sessionString` | `TEXT` | لا | — | `-` |
| `proxyId` | `TEXT` | لا | — | `-` |
| `apiKeyId` | `TEXT` | لا | — | `-` |
| `fingerprintJson` | `TEXT` | نعم | — | `-` |
| `has2FA` | `INTEGER` | نعم | — | `0` |
| `hasAvatar` | `INTEGER` | نعم | — | `0` |
| `hasBio` | `INTEGER` | نعم | — | `0` |
| `bio` | `TEXT` | لا | — | `-` |
| `sessionAgeDays` | `INTEGER` | نعم | — | `1` |
| `warmingHours` | `INTEGER` | نعم | — | `0` |
| `trustScore` | `INTEGER` | نعم | — | `25` |
| `dailyAddsUsed` | `INTEGER` | نعم | — | `0` |
| `dailyAddsCap` | `INTEGER` | نعم | — | `35` |
| `dailyDmsUsed` | `INTEGER` | نعم | — | `0` |
| `floodWaitSeconds` | `INTEGER` | نعم | — | `0` |
| `quarantineUntilIso` | `TEXT` | لا | — | `-` |
| `spamBotSummary` | `TEXT` | نعم | — | `-` |
| `lastCheckedAt` | `TEXT` | نعم | — | `-` |
| `folder_id` | `INTEGER` | لا | — | `1` |
| `phone_country_code` | `TEXT` | لا | — | `-` |
| `unfreeze_date` | `DATETIME` | لا | — | `-` |
| `silent_check_status` | `TEXT` | لا | — | `-` |
| `app_version` | `TEXT` | لا | — | `-` |
| `profile_gender` | `TEXT` | لا | — | `-` |
| `total_invites_count` | `INTEGER` | لا | — | `0` |
| `total_dms_count` | `INTEGER` | لا | — | `0` |
| `total_joins_count` | `INTEGER` | لا | — | `0` |
| `pool_id` | `TEXT` | لا | — | `-` |
| `tags_json` | `TEXT` | لا | — | `'[]'` |
| `role` | `TEXT` | لا | — | `'worker'` |
| `is_premium` | `INTEGER` | لا | — | `0` |
| `health_score` | `INTEGER` | لا | — | `25` |
| `risk_score` | `INTEGER` | لا | — | `75` |
| `current_module` | `TEXT` | لا | — | `-` |
| `joined_panel_at` | `DATETIME` | لا | — | `-` |
| `last_profile_edit_at` | `DATETIME` | لا | — | `-` |
| `birthdate` | `TEXT` | لا | — | `-` |
| `personal_channel` | `TEXT` | لا | — | `-` |
| `hourly_budget_stage` | `INTEGER` | لا | — | `1` |
| `residential_proxy_mode` | `INTEGER` | لا | — | `0` |
| `two_fa_password_sealed` | `TEXT` | لا | — | `-` |
| `recovery_email_hint` | `TEXT` | لا | — | `-` |
| `has_recovery_email` | `INTEGER` | لا | — | `0` |
| `unknown_sessions_count` | `INTEGER` | لا | — | `0` |
| `last_audit_at` | `DATETIME` | لا | — | `-` |
| `privacy_settings_json` | `TEXT` | لا | — | `-` |
| `is_archived` | `INTEGER` | لا | — | `0` |
| `is_disabled` | `INTEGER` | لا | — | `0` |
| `daily_dms_cap` | `INTEGER` | لا | — | `25` |
| `daily_joins_used` | `INTEGER` | لا | — | `0` |
| `daily_joins_cap` | `INTEGER` | لا | — | `15` |
| `flood_wait_events_24h` | `INTEGER` | لا | — | `0` |
| `flood_wait_last_at` | `DATETIME` | لا | — | `-` |
| `total_comments_count` | `INTEGER` | لا | — | `0` |
| `stops_count` | `INTEGER` | لا | — | `0` |
| `avatar_hash` | `TEXT` | لا | — | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `dc_id` | `INTEGER` | لا | — | `-` |
| `two_fa_updated_at` | `TEXT` | لا | — | `-` |
| `overrides_json` | `TEXT` | لا | — | `-` |

#### جدول `api_keys` (7 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_api_keys_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `apiId` | `TEXT` | نعم | — | `-` |
| `apiHash` | `TEXT` | نعم | — | `-` |
| `appTitle` | `TEXT` | نعم | — | `-` |
| `boundProxyId` | `TEXT` | لا | — | `-` |
| `createdAt` | `TEXT` | نعم | — | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |

#### جدول `approval_requests` (14 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `—`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `-` |
| `action_type` | `TEXT` | نعم | — | `-` |
| `target_resource_id` | `TEXT` | نعم | — | `-` |
| `target_summary` | `TEXT` | نعم | — | `-` |
| `requested_by_user_id` | `TEXT` | نعم | — | `-` |
| `requested_by_name` | `TEXT` | نعم | — | `-` |
| `status` | `TEXT` | نعم | — | `'pending'` |
| `reviewed_by_user_id` | `TEXT` | لا | — | `-` |
| `reviewed_by_name` | `TEXT` | لا | — | `-` |
| `reason` | `TEXT` | نعم | — | `''` |
| `review_note` | `TEXT` | لا | — | `-` |
| `created_at` | `DATETIME` | لا | — | `CURRENT_TIMESTAMP` |
| `updated_at` | `DATETIME` | لا | — | `CURRENT_TIMESTAMP` |

#### جدول `auto_responder_rules` (12 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_auto_responder_rules_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `name` | `TEXT` | نعم | — | `-` |
| `match_mode` | `TEXT` | نعم | — | `'contains'` |
| `pattern` | `TEXT` | نعم | — | `-` |
| `action` | `TEXT` | نعم | — | `'auto_reply'` |
| `response_text` | `TEXT` | نعم | — | `''` |
| `business_hours_only` | `INTEGER` | نعم | — | `0` |
| `priority` | `INTEGER` | نعم | — | `10` |
| `enabled` | `INTEGER` | نعم | — | `1` |
| `hits_count` | `INTEGER` | نعم | — | `0` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `blacklist` (8 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_blacklist_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `type` | `TEXT` | نعم | — | `-` |
| `value` | `TEXT` | نعم | — | `-` |
| `reason` | `TEXT` | نعم | — | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `scope` | `TEXT` | نعم | — | `'global'` |
| `added_by` | `TEXT` | نعم | — | `'manual'` |
| `created_at` | `TEXT` | لا | — | `-` |

#### جدول `bot_tokens` (6 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_bot_tokens_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `botUsername` | `TEXT` | نعم | — | `-` |
| `botName` | `TEXT` | نعم | — | `-` |
| `token` | `TEXT` | نعم | — | `-` |
| `createdAt` | `TEXT` | نعم | — | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |

#### جدول `campaign_checkpoints` (14 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `—`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `task_id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `cursor_index` | `INTEGER` | نعم | — | `0` |
| `processed_lead_ids_json` | `TEXT` | نعم | — | `'[]'` |
| `added_count` | `INTEGER` | نعم | — | `0` |
| `skipped_count` | `INTEGER` | نعم | — | `0` |
| `failed_count` | `INTEGER` | نعم | — | `0` |
| `privacy_fallback_count` | `INTEGER` | نعم | — | `0` |
| `last_lead_id` | `TEXT` | لا | — | `-` |
| `adaptive_delay_multiplier` | `REAL` | نعم | — | `1.0` |
| `clean_ops_since_flood` | `INTEGER` | نعم | — | `0` |
| `ops_since_last_switch` | `INTEGER` | نعم | — | `0` |
| `last_worker_id` | `TEXT` | لا | — | `-` |
| `updated_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `channel_reputation` (13 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_channel_reputation_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `channel_handle` | `TEXT` | نعم | — | `-` |
| `channel_title` | `TEXT` | لا | — | `-` |
| `posted_count` | `INTEGER` | نعم | — | `0` |
| `deleted_count` | `INTEGER` | نعم | — | `0` |
| `failed_count` | `INTEGER` | نعم | — | `0` |
| `replies_count` | `INTEGER` | نعم | — | `0` |
| `auto_blacklist_threshold` | `INTEGER` | نعم | — | `3` |
| `rules_note` | `TEXT` | لا | — | `-` |
| `status` | `TEXT` | نعم | — | `'active'` |
| `last_event_at` | `TEXT` | لا | — | `-` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `cost_ledger_settings` (7 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `—`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `workspace_id` | `TEXT` | نعم | PK#1 | `-` |
| `accounts_cost_usd` | `REAL` | نعم | — | `0` |
| `proxies_cost_usd` | `REAL` | نعم | — | `0` |
| `ai_budget_usd` | `REAL` | نعم | — | `0` |
| `other_cost_usd` | `REAL` | نعم | — | `0` |
| `monthly_budget_cap_usd` | `REAL` | نعم | — | `0` |
| `updated_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `crm_thread_meta` (13 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_crm_thread_meta_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `thread_id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `deal_stage` | `TEXT` | نعم | — | `'new'` |
| `deal_value` | `REAL` | نعم | — | `0` |
| `assignee_id` | `TEXT` | لا | — | `-` |
| `assignee_name` | `TEXT` | لا | — | `-` |
| `inbox_state` | `TEXT` | نعم | — | `'open'` |
| `snooze_until` | `TEXT` | لا | — | `-` |
| `source_campaign` | `TEXT` | لا | — | `-` |
| `tags_json` | `TEXT` | نعم | — | `'[]'` |
| `custom_fields_json` | `TEXT` | نعم | — | `'{}'` |
| `sla_minutes` | `INTEGER` | نعم | — | `60` |
| `updated_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `daily_stats` (5 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `—`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `date` | `TEXT` | نعم | PK#1 | `-` |
| `adds` | `INTEGER` | نعم | — | `0` |
| `dms` | `INTEGER` | نعم | — | `0` |
| `scrapes` | `INTEGER` | نعم | — | `0` |
| `errors` | `INTEGER` | نعم | — | `0` |

#### جدول `data_cleaning_runs` (20 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_data_cleaning_runs_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `mode` | `TEXT` | نعم | — | `'applied'` |
| `quality_before` | `INTEGER` | نعم | — | `0` |
| `quality_after` | `INTEGER` | نعم | — | `0` |
| `input_count` | `INTEGER` | نعم | — | `0` |
| `output_count` | `INTEGER` | نعم | — | `0` |
| `removed_bots_deleted` | `INTEGER` | نعم | — | `0` |
| `normalized_phones` | `INTEGER` | نعم | — | `0` |
| `normalized_usernames` | `INTEGER` | نعم | — | `0` |
| `deduplicated_count` | `INTEGER` | نعم | — | `0` |
| `suppressed_count` | `INTEGER` | نعم | — | `0` |
| `invalid_count` | `INTEGER` | نعم | — | `0` |
| `hot_count` | `INTEGER` | نعم | — | `0` |
| `warm_count` | `INTEGER` | نعم | — | `0` |
| `cold_count` | `INTEGER` | نعم | — | `0` |
| `report_json` | `TEXT` | نعم | — | `'{}'` |
| `snapshot_json` | `TEXT` | لا | — | `-` |
| `undone` | `INTEGER` | نعم | — | `0` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `data_segments` (12 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_data_segments_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `name` | `TEXT` | نعم | — | `-` |
| `description` | `TEXT` | لا | — | `-` |
| `segment_type` | `TEXT` | نعم | — | `'dynamic'` |
| `rules_json` | `TEXT` | نعم | — | `'{}'` |
| `lead_ids_json` | `TEXT` | نعم | — | `'[]'` |
| `cached_count` | `INTEGER` | نعم | — | `0` |
| `legal_basis` | `TEXT` | نعم | — | `'legitimate_interest'` |
| `source_label` | `TEXT` | لا | — | `-` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |
| `updated_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `destinations` (28 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_destinations_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `title` | `TEXT` | نعم | — | `-` |
| `handle` | `TEXT` | لا | — | `-` |
| `chat_type` | `TEXT` | نعم | — | `'supergroup'` |
| `member_count` | `INTEGER` | نعم | — | `0` |
| `capacity_limit` | `INTEGER` | نعم | — | `200000` |
| `daily_growth` | `INTEGER` | نعم | — | `0` |
| `growth_7d` | `INTEGER` | نعم | — | `0` |
| `can_add_members` | `INTEGER` | نعم | — | `1` |
| `can_post` | `INTEGER` | نعم | — | `1` |
| `status` | `TEXT` | نعم | — | `'active'` |
| `rotate_after_members` | `INTEGER` | نعم | — | `0` |
| `owner_account_id` | `TEXT` | لا | — | `-` |
| `tags_json` | `TEXT` | نعم | — | `'[]'` |
| `compliance_ack` | `INTEGER` | نعم | — | `0` |
| `notes` | `TEXT` | لا | — | `-` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |
| `updated_at` | `TEXT` | نعم | — | `datetime('now')` |
| `priority` | `INTEGER` | نعم | — | `5` |
| `group_name` | `TEXT` | نعم | — | `''` |
| `rotate_target_id` | `TEXT` | لا | — | `-` |
| `age_days` | `INTEGER` | نعم | — | `0` |
| `posts_count` | `INTEGER` | نعم | — | `0` |
| `activity_score` | `INTEGER` | نعم | — | `0` |
| `daily_add_limit` | `INTEGER` | نعم | — | `150` |
| `last_perm_check_at` | `TEXT` | لا | — | `-` |
| `service_cleanup_enabled` | `INTEGER` | نعم | — | `0` |

#### جدول `external_notification_settings` (13 عمود · صفوف حالية: 1 · FKs: 0 · الفهارس: `—`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `workspace_id` | `TEXT` | نعم | PK#1 | `-` |
| `telegram_enabled` | `INTEGER` | نعم | — | `0` |
| `telegram_bot_token_sealed` | `TEXT` | لا | — | `-` |
| `telegram_chat_id` | `TEXT` | نعم | — | `''` |
| `min_severity` | `TEXT` | نعم | — | `'warning'` |
| `auto_backup_enabled` | `INTEGER` | نعم | — | `1` |
| `auto_backup_interval_hours` | `INTEGER` | نعم | — | `24` |
| `last_auto_backup_at` | `TEXT` | لا | — | `-` |
| `retention_days` | `INTEGER` | نعم | — | `90` |
| `last_retention_prune_at` | `TEXT` | لا | — | `-` |
| `auto_graduate_warming` | `INTEGER` | نعم | — | `1` |
| `auto_poll_forwarders` | `INTEGER` | نعم | — | `0` |
| `updated_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `fingerprints_db` (15 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_fingerprints_db_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `INTEGER` | نعم | PK#1 | `-` |
| `name` | `TEXT` | نعم | — | `-` |
| `platform` | `TEXT` | نعم | — | `-` |
| `api_id` | `INTEGER` | لا | — | `-` |
| `api_hash` | `TEXT` | لا | — | `-` |
| `device_model` | `TEXT` | نعم | — | `-` |
| `system_version` | `TEXT` | نعم | — | `-` |
| `app_version` | `TEXT` | نعم | — | `-` |
| `system_lang_code` | `TEXT` | نعم | — | `-` |
| `lang_pack` | `TEXT` | نعم | — | `-` |
| `lang_code` | `TEXT` | نعم | — | `-` |
| `timezone` | `TEXT` | نعم | — | `-` |
| `params_json` | `TEXT` | لا | — | `-` |
| `created_at` | `DATETIME` | لا | — | `CURRENT_TIMESTAMP` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |

#### جدول `forwarder_links` (7 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_forwarder_links_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `INTEGER` | نعم | PK#1 | `-` |
| `supergroup_id` | `TEXT` | نعم | — | `-` |
| `target_chat_id` | `TEXT` | نعم | — | `-` |
| `topic_id` | `INTEGER` | لا | — | `-` |
| `auto_reply_sync` | `INTEGER` | نعم | — | `1` |
| `is_active` | `INTEGER` | نعم | — | `1` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |

#### جدول `growth_account_meta` (23 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `—`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `account_id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `role` | `TEXT` | نعم | — | `'inviter'` |
| `is_retired` | `INTEGER` | نعم | — | `0` |
| `restriction_count` | `INTEGER` | نعم | — | `0` |
| `consecutive_errors` | `INTEGER` | نعم | — | `0` |
| `attempts_today` | `INTEGER` | نعم | — | `0` |
| `attempts_date` | `TEXT` | نعم | — | `''` |
| `mutual_contacts_only` | `INTEGER` | نعم | — | `0` |
| `locked_destination_id` | `TEXT` | لا | — | `-` |
| `paused_in_growth` | `INTEGER` | نعم | — | `0` |
| `invite_day_index` | `INTEGER` | نعم | — | `1` |
| `age_days` | `INTEGER` | نعم | — | `14` |
| `region_code` | `TEXT` | نعم | — | `''` |
| `is_premium` | `INTEGER` | نعم | — | `0` |
| `peer_flood_until` | `TEXT` | لا | — | `-` |
| `flood_wait_until` | `TEXT` | لا | — | `-` |
| `updated_at` | `TEXT` | نعم | — | `datetime('now')` |
| `queue_order` | `INTEGER` | نعم | — | `0` |
| `excluded_reason` | `TEXT` | نعم | — | `''` |
| `last_switch_at` | `TEXT` | لا | — | `-` |
| `duty_rest_until` | `TEXT` | لا | — | `-` |
| `custom_window_json` | `TEXT` | لا | — | `-` |

#### جدول `growth_audit_log` (14 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_growth_audit_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `actor_account_id` | `TEXT` | لا | — | `-` |
| `actor_phone` | `TEXT` | نعم | — | `''` |
| `target_id` | `TEXT` | لا | — | `-` |
| `target_name` | `TEXT` | نعم | — | `''` |
| `target_handle` | `TEXT` | نعم | — | `''` |
| `destination_handle` | `TEXT` | نعم | — | `''` |
| `action` | `TEXT` | نعم | — | `-` |
| `outcome` | `TEXT` | نعم | — | `-` |
| `error_code` | `TEXT` | لا | — | `-` |
| `consent_source` | `TEXT` | نعم | — | `'none'` |
| `details_ar` | `TEXT` | نعم | — | `''` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `growth_destination_rules` (16 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `—`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `destination_id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `review_mode` | `TEXT` | نعم | — | `'rules'` |
| `require_avatar` | `INTEGER` | نعم | — | `0` |
| `require_username` | `INTEGER` | نعم | — | `0` |
| `require_subscription` | `INTEGER` | نعم | — | `0` |
| `sub_channel_handle` | `TEXT` | نعم | — | `''` |
| `block_bots` | `INTEGER` | نعم | — | `1` |
| `block_scam` | `INTEGER` | نعم | — | `1` |
| `blocked_words_csv` | `TEXT` | نعم | — | `''` |
| `allowed_scripts_csv` | `TEXT` | نعم | — | `'arabic,latin'` |
| `human_delay_min_sec` | `INTEGER` | نعم | — | `5` |
| `human_delay_max_sec` | `INTEGER` | نعم | — | `15` |
| `welcome_enabled` | `INTEGER` | نعم | — | `0` |
| `welcome_message` | `TEXT` | نعم | — | `''` |
| `updated_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `growth_method_campaigns` (12 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `—`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `method_type` | `TEXT` | نعم | — | `-` |
| `title` | `TEXT` | نعم | — | `-` |
| `destination_id` | `TEXT` | لا | — | `-` |
| `source_tag` | `TEXT` | نعم | — | `''` |
| `status` | `TEXT` | نعم | — | `'active'` |
| `target_count` | `INTEGER` | نعم | — | `0` |
| `converted_count` | `INTEGER` | نعم | — | `0` |
| `rotate_every_hours` | `INTEGER` | نعم | — | `0` |
| `notes` | `TEXT` | نعم | — | `''` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `growth_settings` (3 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `—`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `workspace_id` | `TEXT` | نعم | PK#1 | `-` |
| `settings_json` | `TEXT` | نعم | — | `-` |
| `updated_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `growth_target_outcomes` (22 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_growth_outcomes_src,idx_growth_outcomes_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `task_id` | `TEXT` | لا | — | `-` |
| `destination_id` | `TEXT` | لا | — | `-` |
| `destination_handle` | `TEXT` | نعم | — | `-` |
| `account_id` | `TEXT` | لا | — | `-` |
| `account_phone` | `TEXT` | نعم | — | `''` |
| `lead_id` | `TEXT` | لا | — | `-` |
| `target_name` | `TEXT` | نعم | — | `''` |
| `target_handle` | `TEXT` | نعم | — | `''` |
| `source_list` | `TEXT` | نعم | — | `'عام'` |
| `consent_source` | `TEXT` | نعم | — | `'none'` |
| `status` | `TEXT` | نعم | — | `-` |
| `error_code` | `TEXT` | لا | — | `-` |
| `reason_ar` | `TEXT` | نعم | — | `''` |
| `member_count_before` | `INTEGER` | لا | — | `-` |
| `member_count_after` | `INTEGER` | لا | — | `-` |
| `retained_day1` | `INTEGER` | لا | — | `-` |
| `retained_day7` | `INTEGER` | لا | — | `-` |
| `left_at` | `TEXT` | لا | — | `-` |
| `reported_flag` | `INTEGER` | نعم | — | `0` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `health_policies` (14 عمود · صفوف حالية: 1 · FKs: 0 · الفهارس: `—`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `workspace_id` | `TEXT` | نعم | PK#1 | `-` |
| `flood_wait_deduction` | `INTEGER` | نعم | — | `15` |
| `flood_wait_cap` | `INTEGER` | نعم | — | `45` |
| `spam_report_deduction` | `INTEGER` | نعم | — | `30` |
| `spam_report_cap` | `INTEGER` | نعم | — | `60` |
| `failed_check_deduction` | `INTEGER` | نعم | — | `20` |
| `auth_key_error_deduction` | `INTEGER` | نعم | — | `30` |
| `clean_check_recovery` | `INTEGER` | نعم | — | `5` |
| `min_proportional_budget_pct` | `INTEGER` | نعم | — | `30` |
| `auto_rewarm_threshold` | `INTEGER` | نعم | — | `60` |
| `auto_stop_consecutive_errors` | `INTEGER` | نعم | — | `10` |
| `auto_stop_floods_per_hour` | `INTEGER` | نعم | — | `3` |
| `audit_interval_hours` | `INTEGER` | نعم | — | `6` |
| `updated_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `interceptor_rules` (10 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_interceptor_rules_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `INTEGER` | نعم | PK#1 | `-` |
| `title` | `TEXT` | نعم | — | `-` |
| `source_chat_id` | `TEXT` | نعم | — | `-` |
| `destination_chat_id` | `TEXT` | نعم | — | `-` |
| `keywords_include` | `TEXT` | لا | — | `-` |
| `keywords_exclude` | `TEXT` | لا | — | `-` |
| `replacement_rules_json` | `TEXT` | لا | — | `-` |
| `is_active` | `INTEGER` | نعم | — | `1` |
| `created_at` | `DATETIME` | لا | — | `CURRENT_TIMESTAMP` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |

#### جدول `invite_links` (22 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_invite_links_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `destination_id` | `TEXT` | لا | — | `-` |
| `label` | `TEXT` | نعم | — | `-` |
| `url` | `TEXT` | نعم | — | `-` |
| `source_tag` | `TEXT` | لا | — | `-` |
| `member_limit` | `INTEGER` | نعم | — | `0` |
| `expires_at` | `TEXT` | لا | — | `-` |
| `requires_approval` | `INTEGER` | نعم | — | `0` |
| `joins_count` | `INTEGER` | نعم | — | `0` |
| `requests_count` | `INTEGER` | نعم | — | `0` |
| `approved_count` | `INTEGER` | نعم | — | `0` |
| `rejected_count` | `INTEGER` | نعم | — | `0` |
| `status` | `TEXT` | نعم | — | `'active'` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |
| `is_primary` | `INTEGER` | نعم | — | `0` |
| `campaign_tag` | `TEXT` | نعم | — | `''` |
| `channel_tag` | `TEXT` | نعم | — | `''` |
| `rotate_every_hours` | `INTEGER` | نعم | — | `0` |
| `last_rotated_at` | `TEXT` | لا | — | `-` |
| `forced_sub_channel` | `TEXT` | نعم | — | `''` |
| `telegram_managed` | `INTEGER` | نعم | — | `0` |

#### جدول `join_requests` (17 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_join_requests_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `destination_id` | `TEXT` | لا | — | `-` |
| `invite_link_id` | `TEXT` | لا | — | `-` |
| `applicant_name` | `TEXT` | نعم | — | `-` |
| `applicant_username` | `TEXT` | لا | — | `-` |
| `has_avatar` | `INTEGER` | نعم | — | `0` |
| `applicant_bio` | `TEXT` | لا | — | `-` |
| `status` | `TEXT` | نعم | — | `'pending'` |
| `decision_reason` | `TEXT` | لا | — | `-` |
| `decided_at` | `TEXT` | لا | — | `-` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |
| `source_tag` | `TEXT` | نعم | — | `''` |
| `is_subscribed` | `INTEGER` | لا | — | `-` |
| `reviewed_by` | `TEXT` | نعم | — | `''` |
| `scheduled_approve_at` | `TEXT` | لا | — | `-` |
| `destination_title` | `TEXT` | نعم | — | `''` |

#### جدول `leads` (31 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_leads_db_id,idx_leads_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `userId` | `TEXT` | نعم | — | `-` |
| `username` | `TEXT` | نعم | — | `-` |
| `displayName` | `TEXT` | نعم | — | `-` |
| `bio` | `TEXT` | نعم | — | `''` |
| `phone` | `TEXT` | لا | — | `-` |
| `isBot` | `INTEGER` | نعم | — | `0` |
| `isAdmin` | `INTEGER` | نعم | — | `0` |
| `isDeleted` | `INTEGER` | نعم | — | `0` |
| `hasPhoto` | `INTEGER` | نعم | — | `0` |
| `isPremium` | `INTEGER` | نعم | — | `0` |
| `lastSeen` | `TEXT` | نعم | — | `'recently'` |
| `sourceGroup` | `TEXT` | نعم | — | `''` |
| `recentMessage` | `TEXT` | لا | — | `-` |
| `aiScore` | `INTEGER` | لا | — | `-` |
| `aiCategory` | `TEXT` | لا | — | `-` |
| `aiLanguage` | `TEXT` | لا | — | `-` |
| `aiReason` | `TEXT` | لا | — | `-` |
| `inDmFallbackQueue` | `INTEGER` | نعم | — | `0` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `firstName` | `TEXT` | لا | — | `-` |
| `lastName` | `TEXT` | لا | — | `-` |
| `role` | `TEXT` | نعم | — | `'member'` |
| `messageCount` | `INTEGER` | نعم | — | `0` |
| `lastMessageDate` | `TEXT` | لا | — | `-` |
| `scrapedAt` | `TEXT` | لا | — | `-` |
| `jobId` | `TEXT` | لا | — | `-` |
| `dbId` | `TEXT` | لا | — | `-` |
| `tagsJson` | `TEXT` | نعم | — | `'[]'` |
| `notes` | `TEXT` | لا | — | `-` |
| `phoneStatus` | `TEXT` | لا | — | `-` |

#### جدول `logs` (7 عمود · صفوف حالية: 1 · FKs: 0 · الفهارس: `idx_logs_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `timestamp` | `TEXT` | نعم | — | `-` |
| `scenario` | `TEXT` | نعم | — | `-` |
| `accountPhone` | `TEXT` | نعم | — | `-` |
| `actionTaken` | `TEXT` | نعم | — | `-` |
| `severity` | `TEXT` | نعم | — | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |

#### جدول `message_templates` (10 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_message_templates_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `name` | `TEXT` | نعم | — | `-` |
| `category` | `TEXT` | نعم | — | `'cold_first'` |
| `body` | `TEXT` | نعم | — | `-` |
| `variables_json` | `TEXT` | نعم | — | `'[]'` |
| `notes` | `TEXT` | لا | — | `-` |
| `usage_count` | `INTEGER` | نعم | — | `0` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |
| `updated_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `messages` (6 عمود · صفوف حالية: 0 · FKs: 1 · الفهارس: `idx_messages_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `threadId` | `TEXT` | نعم | — | `-` |
| `sender` | `TEXT` | نعم | — | `-` |
| `text` | `TEXT` | نعم | — | `-` |
| `timestamp` | `TEXT` | نعم | — | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |

#### جدول `operational_alerts` (12 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_operational_alerts_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `severity` | `TEXT` | نعم | — | `'warning'` |
| `category` | `TEXT` | نعم | — | `'system'` |
| `title` | `TEXT` | نعم | — | `-` |
| `message` | `TEXT` | نعم | — | `-` |
| `entity_type` | `TEXT` | لا | — | `-` |
| `entity_id` | `TEXT` | لا | — | `-` |
| `status` | `TEXT` | نعم | — | `'open'` |
| `snooze_until` | `TEXT` | لا | — | `-` |
| `resolved_at` | `TEXT` | لا | — | `-` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `phone_check_runs` (12 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_phone_check_runs_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `account_id` | `TEXT` | نعم | — | `-` |
| `source_label` | `TEXT` | نعم | — | `'manual'` |
| `total_count` | `INTEGER` | نعم | — | `0` |
| `registered_count` | `INTEGER` | نعم | — | `0` |
| `unregistered_count` | `INTEGER` | نعم | — | `0` |
| `invalid_count` | `INTEGER` | نعم | — | `0` |
| `unavailable_count` | `INTEGER` | نعم | — | `0` |
| `error_count` | `INTEGER` | نعم | — | `0` |
| `results_json` | `TEXT` | نعم | — | `'[]'` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `platform_api_keys` (10 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_platform_api_keys_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `name` | `TEXT` | نعم | — | `-` |
| `key_prefix` | `TEXT` | نعم | — | `-` |
| `key_hash` | `TEXT` | نعم | — | `-` |
| `scopes_json` | `TEXT` | نعم | — | `'["read:state"]'` |
| `expires_at` | `TEXT` | لا | — | `-` |
| `last_used_at` | `TEXT` | لا | — | `-` |
| `revoked` | `INTEGER` | نعم | — | `0` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `platform_invitations` (12 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `—`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `-` |
| `email` | `TEXT` | نعم | — | `-` |
| `role_id` | `TEXT` | نعم | — | `-` |
| `scoped_account_ids_json` | `TEXT` | نعم | — | `'[]'` |
| `scoped_folder_ids_json` | `TEXT` | نعم | — | `'[]'` |
| `token_hash` | `TEXT` | نعم | — | `-` |
| `expires_at` | `DATETIME` | نعم | — | `-` |
| `status` | `TEXT` | نعم | — | `'pending'` |
| `invited_by_user_id` | `TEXT` | نعم | — | `-` |
| `invited_by_name` | `TEXT` | نعم | — | `-` |
| `created_at` | `DATETIME` | لا | — | `CURRENT_TIMESTAMP` |

#### جدول `platform_roles` (8 عمود · صفوف حالية: 5 · FKs: 0 · الفهارس: `—`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `-` |
| `slug` | `TEXT` | نعم | — | `-` |
| `name_ar` | `TEXT` | نعم | — | `-` |
| `is_system` | `INTEGER` | نعم | — | `0` |
| `module_permissions_json` | `TEXT` | نعم | — | `-` |
| `sensitive_permissions_json` | `TEXT` | نعم | — | `-` |
| `created_at` | `DATETIME` | لا | — | `CURRENT_TIMESTAMP` |

#### جدول `platform_sessions` (10 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `—`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `user_id` | `TEXT` | نعم | — | `-` |
| `active_workspace_id` | `TEXT` | نعم | — | `-` |
| `token_hash` | `TEXT` | نعم | — | `-` |
| `ip_address` | `TEXT` | نعم | — | `''` |
| `user_agent` | `TEXT` | نعم | — | `''` |
| `expires_at` | `DATETIME` | نعم | — | `-` |
| `revoked_at` | `DATETIME` | لا | — | `-` |
| `last_seen_at` | `DATETIME` | لا | — | `CURRENT_TIMESTAMP` |
| `created_at` | `DATETIME` | لا | — | `CURRENT_TIMESTAMP` |

#### جدول `platform_users` (13 عمود · صفوف حالية: 1 · FKs: 0 · الفهارس: `—`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `email` | `TEXT` | نعم | — | `-` |
| `display_name` | `TEXT` | نعم | — | `-` |
| `password_hash` | `TEXT` | لا | — | `-` |
| `role_title` | `TEXT` | لا | — | `-` |
| `is_platform_owner` | `INTEGER` | نعم | — | `0` |
| `is_active` | `INTEGER` | نعم | — | `1` |
| `totp_secret_sealed` | `TEXT` | لا | — | `-` |
| `totp_enabled` | `INTEGER` | نعم | — | `0` |
| `last_login_at` | `DATETIME` | لا | — | `-` |
| `failed_login_attempts` | `INTEGER` | نعم | — | `0` |
| `locked_until_iso` | `DATETIME` | لا | — | `-` |
| `created_at` | `DATETIME` | لا | — | `CURRENT_TIMESTAMP` |

#### جدول `proxies` (12 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_proxies_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `protocol` | `TEXT` | نعم | — | `-` |
| `host` | `TEXT` | نعم | — | `-` |
| `port` | `INTEGER` | نعم | — | `-` |
| `username` | `TEXT` | لا | — | `-` |
| `password` | `TEXT` | لا | — | `-` |
| `secret` | `TEXT` | لا | — | `-` |
| `country` | `TEXT` | نعم | — | `-` |
| `latencyMs` | `INTEGER` | نعم | — | `0` |
| `status` | `TEXT` | نعم | — | `'standby'` |
| `assignedAccountCount` | `INTEGER` | نعم | — | `0` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |

#### جدول `proxy_check_history` (10 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_proxy_check_history_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `INTEGER` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `proxy_id` | `TEXT` | نعم | — | `-` |
| `status` | `TEXT` | نعم | — | `-` |
| `latency_ms` | `INTEGER` | لا | — | `-` |
| `telegram_ok` | `INTEGER` | نعم | — | `0` |
| `exit_ip` | `TEXT` | لا | — | `-` |
| `country` | `TEXT` | لا | — | `-` |
| `reason_code` | `TEXT` | لا | — | `-` |
| `checked_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `proxy_metadata` (12 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_proxy_metadata_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `proxy_id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `pool_id` | `TEXT` | لا | — | `-` |
| `provider_id` | `TEXT` | لا | — | `-` |
| `proxy_type` | `TEXT` | نعم | — | `'datacenter'` |
| `reputation_score` | `INTEGER` | نعم | — | `80` |
| `quarantine_reason` | `TEXT` | لا | — | `-` |
| `quarantined_at` | `TEXT` | لا | — | `-` |
| `expires_at` | `TEXT` | لا | — | `-` |
| `monthly_cost_usd` | `REAL` | نعم | — | `0` |
| `tags_json` | `TEXT` | نعم | — | `'[]'` |
| `disabled` | `INTEGER` | نعم | — | `0` |

#### جدول `proxy_pools` (11 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_proxy_pools_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `name` | `TEXT` | نعم | — | `-` |
| `country` | `TEXT` | لا | — | `-` |
| `proxy_type` | `TEXT` | نعم | — | `'residential'` |
| `max_accounts_per_proxy` | `INTEGER` | نعم | — | `3` |
| `rotation_mode` | `TEXT` | نعم | — | `'sticky'` |
| `rotation_interval_minutes` | `INTEGER` | نعم | — | `0` |
| `campaign_label` | `TEXT` | لا | — | `-` |
| `notes` | `TEXT` | لا | — | `-` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `proxy_providers` (14 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_proxy_providers_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `name` | `TEXT` | نعم | — | `-` |
| `plan_name` | `TEXT` | لا | — | `-` |
| `proxy_type` | `TEXT` | نعم | — | `'residential'` |
| `sharing_mode` | `TEXT` | نعم | — | `'dedicated'` |
| `max_users_per_port` | `INTEGER` | نعم | — | `1` |
| `monthly_cost_usd` | `REAL` | نعم | — | `0` |
| `expires_at` | `TEXT` | لا | — | `-` |
| `balance_note` | `TEXT` | لا | — | `-` |
| `traffic_used_gb` | `REAL` | نعم | — | `0` |
| `traffic_limit_gb` | `REAL` | نعم | — | `0` |
| `status` | `TEXT` | نعم | — | `'active'` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `rbac_audit_events` (13 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `—`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `-` |
| `actor_user_id` | `TEXT` | نعم | — | `-` |
| `actor_email` | `TEXT` | نعم | — | `-` |
| `actor_role` | `TEXT` | نعم | — | `-` |
| `action` | `TEXT` | نعم | — | `-` |
| `target_type` | `TEXT` | نعم | — | `-` |
| `target_id` | `TEXT` | نعم | — | `-` |
| `decision` | `TEXT` | نعم | — | `-` |
| `details_json` | `TEXT` | نعم | — | `'{}'` |
| `prev_hash` | `TEXT` | نعم | — | `-` |
| `entry_hash` | `TEXT` | نعم | — | `-` |
| `created_at` | `DATETIME` | لا | — | `CURRENT_TIMESTAMP` |

#### جدول `recipient_target_groups` (6 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `—`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `name` | `TEXT` | نعم | — | `-` |
| `description` | `TEXT` | نعم | — | `''` |
| `color` | `TEXT` | نعم | — | `'#0284c7'` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `recipient_targets` (11 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_recipient_targets_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `account_id` | `TEXT` | نعم | — | `-` |
| `chat_id` | `TEXT` | نعم | — | `-` |
| `title` | `TEXT` | نعم | — | `-` |
| `username` | `TEXT` | نعم | — | `''` |
| `chat_type` | `TEXT` | نعم | — | `'supergroup'` |
| `can_post` | `INTEGER` | نعم | — | `1` |
| `members_count` | `INTEGER` | نعم | — | `0` |
| `group_id` | `TEXT` | لا | — | `-` |
| `synced_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `right_to_erasure_log` (7 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_right_to_erasure_log_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `target_type` | `TEXT` | نعم | — | `-` |
| `target_value` | `TEXT` | نعم | — | `-` |
| `removed_leads_count` | `INTEGER` | نعم | — | `0` |
| `reason` | `TEXT` | نعم | — | `'right_to_erasure'` |
| `processed_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `saved_interactive_posts` (10 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_saved_interactive_posts_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `INTEGER` | نعم | PK#1 | `-` |
| `title` | `TEXT` | نعم | — | `-` |
| `account_id` | `INTEGER` | لا | — | `-` |
| `message_text` | `TEXT` | نعم | — | `-` |
| `media_path` | `TEXT` | لا | — | `-` |
| `media_type` | `TEXT` | لا | — | `-` |
| `inline_buttons_json` | `TEXT` | لا | — | `-` |
| `postbot_id` | `TEXT` | لا | — | `-` |
| `created_at` | `DATETIME` | لا | — | `CURRENT_TIMESTAMP` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |

#### جدول `saved_reports` (6 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_saved_reports_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `preset` | `TEXT` | نعم | — | `-` |
| `title_ar` | `TEXT` | نعم | — | `-` |
| `payload_json` | `TEXT` | نعم | — | `'{}'` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `scheduled_posts` (11 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_scheduled_posts_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `botId` | `TEXT` | نعم | — | `-` |
| `chatId` | `TEXT` | نعم | — | `-` |
| `text` | `TEXT` | نعم | — | `-` |
| `mediaUrl` | `TEXT` | لا | — | `-` |
| `buttonText` | `TEXT` | لا | — | `-` |
| `buttonUrl` | `TEXT` | لا | — | `-` |
| `scheduleAtIso` | `TEXT` | نعم | — | `-` |
| `status` | `TEXT` | نعم | — | `'pending'` |
| `lastError` | `TEXT` | لا | — | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |

#### جدول `scrape_databases` (11 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_scrape_dbs_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `name` | `TEXT` | نعم | — | `-` |
| `description` | `TEXT` | نعم | — | `''` |
| `tags_json` | `TEXT` | نعم | — | `'[]'` |
| `legal_basis` | `TEXT` | نعم | — | `'legitimate_interest'` |
| `provenance_json` | `TEXT` | نعم | — | `'{}'` |
| `reply_rate_pct` | `REAL` | نعم | — | `0` |
| `report_rate_pct` | `REAL` | نعم | — | `0` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |
| `updated_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `scrape_exports` (11 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_scrape_exports_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `name` | `TEXT` | نعم | — | `-` |
| `filename` | `TEXT` | نعم | — | `-` |
| `format` | `TEXT` | نعم | — | `'csv'` |
| `source_job_id` | `TEXT` | لا | — | `-` |
| `source_db_id` | `TEXT` | لا | — | `-` |
| `lead_count` | `INTEGER` | نعم | — | `0` |
| `size_bytes` | `INTEGER` | نعم | — | `0` |
| `content_text` | `TEXT` | نعم | — | `''` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `scrape_filter_presets` (6 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `—`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `name` | `TEXT` | نعم | — | `-` |
| `filters_json` | `TEXT` | نعم | — | `'{}'` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |
| `config_json` | `TEXT` | نعم | — | `'{}'` |

#### جدول `scrape_jobs` (31 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_scrape_jobs_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `name` | `TEXT` | نعم | — | `-` |
| `mode` | `TEXT` | نعم | — | `-` |
| `targets_json` | `TEXT` | نعم | — | `'[]'` |
| `account_ids_json` | `TEXT` | نعم | — | `'[]'` |
| `time_window` | `TEXT` | نعم | — | `'all'` |
| `target_limit` | `INTEGER` | نعم | — | `100` |
| `filters_json` | `TEXT` | نعم | — | `'{}'` |
| `target_db_id` | `TEXT` | لا | — | `-` |
| `target_db_name` | `TEXT` | نعم | — | `''` |
| `tags_json` | `TEXT` | نعم | — | `'[]'` |
| `export_format` | `TEXT` | نعم | — | `'csv'` |
| `dry_run` | `INTEGER` | نعم | — | `0` |
| `status` | `TEXT` | نعم | — | `'pending'` |
| `collected_count` | `INTEGER` | نعم | — | `0` |
| `excluded_count` | `INTEGER` | نعم | — | `0` |
| `duplicated_count` | `INTEGER` | نعم | — | `0` |
| `error_count` | `INTEGER` | نعم | — | `0` |
| `current_target` | `TEXT` | نعم | — | `''` |
| `page_cap_hit` | `INTEGER` | نعم | — | `0` |
| `preview_summary_json` | `TEXT` | لا | — | `-` |
| `error_message` | `TEXT` | نعم | — | `''` |
| `started_at` | `TEXT` | لا | — | `-` |
| `finished_at` | `TEXT` | لا | — | `-` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |
| `output_mode` | `TEXT` | نعم | — | `'merged'` |
| `sort_order` | `TEXT` | نعم | — | `'default'` |
| `auto_join` | `INTEGER` | نعم | — | `0` |
| `auto_leave` | `INTEGER` | نعم | — | `0` |
| `export_id` | `TEXT` | لا | — | `-` |

#### جدول `scraper_settings` (17 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `—`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `workspace_id` | `TEXT` | نعم | PK#1 | `-` |
| `default_exclude_bots` | `INTEGER` | نعم | — | `1` |
| `default_exclude_deleted` | `INTEGER` | نعم | — | `1` |
| `default_only_username` | `INTEGER` | نعم | — | `0` |
| `default_enrich_bios` | `INTEGER` | نعم | — | `0` |
| `default_account_ids_json` | `TEXT` | نعم | — | `'[]'` |
| `max_concurrent_jobs` | `INTEGER` | نعم | — | `2` |
| `fetch_delay_ms` | `INTEGER` | نعم | — | `400` |
| `max_retries` | `INTEGER` | نعم | — | `2` |
| `default_export_format` | `TEXT` | نعم | — | `'csv'` |
| `default_csv_delimiter` | `TEXT` | نعم | — | `','` |
| `default_include_bom` | `INTEGER` | نعم | — | `1` |
| `default_include_links` | `INTEGER` | نعم | — | `1` |
| `default_country_code` | `TEXT` | نعم | — | `'+966'` |
| `phone_verify_provider` | `TEXT` | نعم | — | `'mtproto'` |
| `phone_verify_api_key_enc` | `TEXT` | لا | — | `-` |
| `updated_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `settings` (2 عمود · صفوف حالية: 1 · FKs: 0 · الفهارس: `—`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `key` | `TEXT` | نعم | PK#1 | `-` |
| `value` | `TEXT` | نعم | — | `-` |

#### جدول `sms_registration_tasks` (14 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_sms_registration_tasks_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `INTEGER` | نعم | PK#1 | `-` |
| `provider` | `TEXT` | نعم | — | `-` |
| `country` | `TEXT` | نعم | — | `-` |
| `operator` | `TEXT` | لا | — | `-` |
| `phone_number` | `TEXT` | لا | — | `-` |
| `activation_id` | `TEXT` | لا | — | `-` |
| `status` | `TEXT` | نعم | — | `-` |
| `password_2fa` | `TEXT` | لا | — | `-` |
| `fingerprint_id` | `INTEGER` | لا | — | `-` |
| `account_id` | `INTEGER` | لا | — | `-` |
| `cost` | `REAL` | لا | — | `0` |
| `error_message` | `TEXT` | لا | — | `-` |
| `created_at` | `DATETIME` | لا | — | `CURRENT_TIMESTAMP` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |

#### جدول `suppression_entries` (11 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_suppression_entries_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `match_type` | `TEXT` | نعم | — | `-` |
| `match_value` | `TEXT` | نعم | — | `-` |
| `reason` | `TEXT` | نعم | — | `'opt_out'` |
| `consent_source` | `TEXT` | لا | — | `-` |
| `legal_basis` | `TEXT` | لا | — | `-` |
| `notes` | `TEXT` | لا | — | `-` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |
| `scope` | `TEXT` | نعم | — | `'global'` |
| `added_by` | `TEXT` | نعم | — | `'manual'` |

#### جدول `task_reports` (12 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_task_reports_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `INTEGER` | نعم | PK#1 | `-` |
| `task_id` | `TEXT` | نعم | — | `-` |
| `task_type` | `TEXT` | نعم | — | `-` |
| `total_items` | `INTEGER` | نعم | — | `0` |
| `success_count` | `INTEGER` | نعم | — | `0` |
| `privacy_restricted_count` | `INTEGER` | نعم | — | `0` |
| `flood_wait_count` | `INTEGER` | نعم | — | `0` |
| `error_count` | `INTEGER` | نعم | — | `0` |
| `error_log_json` | `TEXT` | لا | — | `-` |
| `execution_time_sec` | `INTEGER` | نعم | — | `0` |
| `created_at` | `DATETIME` | لا | — | `CURRENT_TIMESTAMP` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |

#### جدول `tasks` (11 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_tasks_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `title` | `TEXT` | نعم | — | `-` |
| `module` | `TEXT` | نعم | — | `-` |
| `status` | `TEXT` | نعم | — | `-` |
| `progress` | `INTEGER` | نعم | — | `0` |
| `total` | `INTEGER` | نعم | — | `0` |
| `activeAccountPhone` | `TEXT` | نعم | — | `-` |
| `algorithm` | `TEXT` | لا | — | `-` |
| `lastEvent` | `TEXT` | نعم | — | `-` |
| `configJson` | `TEXT` | لا | — | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |

#### جدول `threads` (14 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_threads_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `peerId` | `TEXT` | لا | — | `-` |
| `leadName` | `TEXT` | نعم | — | `-` |
| `leadUsername` | `TEXT` | نعم | — | `-` |
| `accountId` | `TEXT` | لا | — | `-` |
| `accountPhone` | `TEXT` | نعم | — | `-` |
| `accountName` | `TEXT` | نعم | — | `-` |
| `unreadCount` | `INTEGER` | نعم | — | `0` |
| `status` | `TEXT` | نعم | — | `'new'` |
| `lastOutboundAt` | `TEXT` | لا | — | `-` |
| `followUpSent` | `INTEGER` | نعم | — | `0` |
| `followUpStep` | `INTEGER` | نعم | — | `0` |
| `notes` | `TEXT` | لا | — | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |

#### جدول `warming_plan_progress` (9 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_warming_plan_progress_workspace_id`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `INTEGER` | نعم | PK#1 | `-` |
| `account_id` | `INTEGER` | نعم | — | `-` |
| `plan_type` | `TEXT` | نعم | — | `-` |
| `current_day` | `INTEGER` | نعم | — | `1` |
| `total_days` | `INTEGER` | نعم | — | `-` |
| `daily_matrix_json` | `TEXT` | لا | — | `-` |
| `last_executed_at` | `DATETIME` | لا | — | `-` |
| `is_completed` | `INTEGER` | نعم | — | `0` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |

#### جدول `webhook_deliveries` (10 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_webhook_deliveries_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `INTEGER` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `endpoint_id` | `TEXT` | نعم | — | `-` |
| `event_type` | `TEXT` | نعم | — | `-` |
| `payload_json` | `TEXT` | نعم | — | `-` |
| `signature` | `TEXT` | نعم | — | `-` |
| `http_status` | `INTEGER` | لا | — | `-` |
| `ok` | `INTEGER` | نعم | — | `0` |
| `error_message` | `TEXT` | لا | — | `-` |
| `delivered_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `webhook_endpoints` (12 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_webhook_endpoints_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `name` | `TEXT` | نعم | — | `-` |
| `url` | `TEXT` | نعم | — | `-` |
| `secret` | `TEXT` | نعم | — | `-` |
| `events_json` | `TEXT` | نعم | — | `'["*"]'` |
| `enabled` | `INTEGER` | نعم | — | `1` |
| `failure_count` | `INTEGER` | نعم | — | `0` |
| `last_status` | `INTEGER` | لا | — | `-` |
| `last_delivery_at` | `TEXT` | لا | — | `-` |
| `last_error` | `TEXT` | لا | — | `-` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `workflow_chains` (12 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `idx_workflow_chains_ws`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `'ws-default'` |
| `name` | `TEXT` | نعم | — | `-` |
| `description` | `TEXT` | لا | — | `-` |
| `trigger_type` | `TEXT` | نعم | — | `'manual'` |
| `steps_json` | `TEXT` | نعم | — | `'[]'` |
| `status` | `TEXT` | نعم | — | `'draft'` |
| `last_run_at` | `TEXT` | لا | — | `-` |
| `run_count` | `INTEGER` | نعم | — | `0` |
| `last_summary` | `TEXT` | لا | — | `-` |
| `created_at` | `TEXT` | نعم | — | `datetime('now')` |
| `updated_at` | `TEXT` | نعم | — | `datetime('now')` |

#### جدول `workspace_daily_stats` (6 عمود · صفوف حالية: 0 · FKs: 0 · الفهارس: `—`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `workspace_id` | `TEXT` | نعم | PK#1 | `-` |
| `date` | `TEXT` | نعم | PK#2 | `-` |
| `adds` | `INTEGER` | نعم | — | `0` |
| `dms` | `INTEGER` | نعم | — | `0` |
| `scrapes` | `INTEGER` | نعم | — | `0` |
| `errors` | `INTEGER` | نعم | — | `0` |

#### جدول `workspace_memberships` (9 عمود · صفوف حالية: 1 · FKs: 0 · الفهارس: `—`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `workspace_id` | `TEXT` | نعم | — | `-` |
| `user_id` | `TEXT` | نعم | — | `-` |
| `role_id` | `TEXT` | نعم | — | `-` |
| `scoped_account_ids_json` | `TEXT` | نعم | — | `'[]'` |
| `scoped_folder_ids_json` | `TEXT` | نعم | — | `'[]'` |
| `expires_at` | `DATETIME` | لا | — | `-` |
| `is_active` | `INTEGER` | نعم | — | `1` |
| `created_at` | `DATETIME` | لا | — | `CURRENT_TIMESTAMP` |

#### جدول `workspace_settings` (3 عمود · صفوف حالية: 1 · FKs: 0 · الفهارس: `—`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `workspace_id` | `TEXT` | نعم | PK#1 | `-` |
| `key` | `TEXT` | نعم | PK#2 | `-` |
| `value` | `TEXT` | نعم | — | `-` |

#### جدول `workspaces` (9 عمود · صفوف حالية: 1 · FKs: 0 · الفهارس: `—`)

| الحقل | النوع | إلزامي؟ | PK | القيمة الافتراضية |
| --- | --- | --- | --- | --- |
| `id` | `TEXT` | نعم | PK#1 | `-` |
| `name` | `TEXT` | نعم | — | `-` |
| `slug` | `TEXT` | نعم | — | `-` |
| `description` | `TEXT` | نعم | — | `''` |
| `timezone` | `TEXT` | نعم | — | `'UTC'` |
| `currency` | `TEXT` | نعم | — | `'USD'` |
| `status` | `TEXT` | نعم | — | `'active'` |
| `is_default` | `INTEGER` | نعم | — | `0` |
| `created_at` | `DATETIME` | لا | — | `CURRENT_TIMESTAMP` |

---

## 8. البنية البرمجية والمعمارية

### 8.1 الطبقات البرمجية ومسار تنفيذ الطلب

يتبع النظام معمارية **الطبقات المفصولة (Layered Modular Full-Stack)**:

1. **طبقة العرض (`src/components/`):** مكونات React 19 وظيفية تركز على الرسم والتفاعل دون تضمين قواعد حسابية معقدة.
2. **طبقة العميل والشبكة (`src/lib/apiClient.ts`):** تمرير ترويستي `X-Workspace-Id` و`Authorization: Bearer ...` تلقائياً، إعادة محاولة `GET/HEAD` مرة واحدة بعد `350ms` عند انقطاع الشبكة العابر، واعتراض استجابات `401 authRequired`.
3. **طبقة المنطق النقي (`src/engine/`):** 8 وحدات نقية خالية من الآثار الجانبية (Pure Functions) مشتركة بين الواجهة والخادم وقابلة للاختبار الفوري عبر `node:test + tsx` (84 اختباراً ناجحاً).
4. **طبقة التوجيه والأمان (`server.ts` + `server/routes/*.ts`):** Express 4 مع وسائط الأمان (`nosniff`, `Referrer-Policy`, `Permissions-Policy`)، عزل مساحة العمل بـ `AsyncLocalStorage` (`runWithWorkspaceScope`)، والتحقق من الصلاحيات الحساسة (`enforceSensitivePermission`).
5. **طبقة الخدمات والتنفيذ الخلفي (`server/*.ts`):**
   - `telegramService.ts` / `telegramAccountsService.ts` (MTProto عبر GramJS + Bot API).
   - `campaignRunner.ts` (محرك الحملات والتدوير والتسخين والجدولة والمتابعة).
   - `scraperJobRunner.ts` (محرك مهام السحب الـ13).
   - `accountBusyLock.ts` (قفل تزامن بالذاكرة يمنع تعارض عمليتين ثقيلتين على نفس الحساب، مهلة فك تلقائي 15 دقيقة).
   - `accountJanitor.ts`, `smsService.ts`, `netTools.ts`, `automationEvents.ts`.
6. **طبقة المستودعات والبيانات (`server/db.ts` + `server/db/*Repo.ts` + `*Migrations.ts`):** `DatabaseSync` (`node:sqlite`, WAL) مع تشفير `AES-256-GCM` اختياري للأسرار عند وجود `OMNI_ENCRYPTION_KEY`.

### 8.2 المخطط المعماري العام (Mermaid Architecture Diagram)

```mermaid
flowchart TB
  subgraph Client["الواجهة الأمامية (React 19 + Vite + Tailwind v4)"]
    UI["15 وحدة / 60 قسماً فرعياً\nSidebarNav + TopCommandBar + MobileBottomNav"]
    APP["src/App.tsx\nState + Polling (15s/4s) + EventSource"]
    API["src/lib/apiClient.ts\napiFetch + X-Workspace-Id + Bearer"]
    UI --> APP --> API
  end

  subgraph Shared["المنطق النقي المشترك (src/engine/)"]
    ENG["omniLogic | accountVaultLogic | growthLogic\nscraperLogic | operationsLogic | platformRbacLogic\nproxyPoolLogic | warmingAndScraperLogic"]
  end

  subgraph Server["الخادم الخلفي (Node 22 + Express 4 :3000)"]
    MW["وسيط /api\nAPI Key (ak_*) | Session Bearer | AsyncLocalStorage"]
    R0["server.ts (107 endpoints) + SSE /api/events"]
    R1["platformRoutes (23) | accountsRoutes (63)"]
    R2["operationsRoutes (89) | scraperRoutes (39) | growthRoutes (52)"]
    RUN["campaignRunner + scraperJobRunner + accountJanitor\n+ accountBusyLock (In-Memory)"]
    SVC["telegramService | telegramAccountsService\nnetTools | smsService | automationEvents | platformAuth"]
    MW --> R0 & R1 & R2
    R0 & R1 & R2 --> RUN & SVC
  end

  subgraph Data["طبقة البيانات (SQLite WAL)"]
    REPO["db.ts + 5 Repos + 4 Migrations"]
    DB[("data/omni_suite.db\n78 جدولاً / 952 عموداً")]
    REPO --> DB
  end

  subgraph Ext["الخدمات الخارجية"]
    TG["Telegram MTProto (DC1-DC5) + Bot API"]
    GEM["Google Gemini API"]
    SMS["SMS: sms-activate / 5sim / vak-sms"]
    CAP["Captcha: 2captcha / anti-captcha / capmonster"]
    WH["Webhooks (HMAC-SHA256)"]
  end

  API -- "HTTP JSON /api/*" --> MW
  R0 -- "SSE text/event-stream" --> APP
  APP -.-> ENG
  Server -.-> ENG
  RUN & SVC & R0 & R1 & R2 --> REPO
  SVC --> TG & GEM & SMS & CAP & WH
```

### 8.3 المهام الخلفية والمؤقتات (`setInterval`) الفعلية

| الملف والسطر | الوتيرة | الوظيفة الفعلية |
| --- | --- | --- |
| `server.ts:321` | كل `1` ثانية | عدّاد `FloodWait` التنازلي وإعادة الحساب إلى `Active`، فك الحجر الصحي تلقائياً بعد 72 ساعة (`shouldAutoReleaseQuarantine`)، وتصفير `dailyAddsUsed` و`dailyDmsUsed` عند منتصف الليل بتوقيت UTC لكل مساحة عمل. |
| `server.ts:413` | كل `20` ثانية | إرسال `: heartbeat` لإبقاء اتصال SSE `/api/events` مفتوحاً. |
| `server.ts:2844` | كل `15` دقيقة | تشغيل الفاحص الموحد (`runUnifiedAccountsChecker`) وفحص الجلسات المجهولة (`auditUnknownSessionsAcrossAccounts`) للحسابات المتصلة وفق الفترات المضبوطة لكل مساحة عمل. |
| `server/campaignRunner.ts:1227` | دوري مستمر | تنفيذ دورات حملات الإضافة/DM/التوجيه (مع Duty Cycle 30%، مهلة 30 ثانية، رصد التوقف الصامت 1/دقيقة، التسخين التلقائي، المنشورات المجدولة، ومتابعة الردود). |
| `server/telegramService.ts:84` | دوري | تنظيف عملاء/ذاكرة مؤقتة لجلسات MTProto. |
| `server/telegramAccountsService.ts:78` | دوري | تنظيف جلسات QR Login المؤقتة المنتهية. |

---

## 9. توثيق واجهات API والخدمات

> جميع نقاط API تقبل/تعيد `JSON` (باستثناء تنزيلات `CSV/ZIP/JSON Raw` وبث `SSE`)، وتُنفَّذ ضمن نطاق مساحة العمل `X-Workspace-Id` (الافتراضي `ws-default`). النقاط العامة دون اشتراط مصادقة حتى عند تفعيل `requireAuth` هي فقط: `/api/health`, `/api/events`, `/api/platform/auth/me`, `/api/platform/auth/login`, `/api/platform/invitations/accept`.

**إجمالي نقاط الاتصال الموثقة:** 373 نقطة API.

### المسارات الأساسية في `server.ts` (107 نقطة)

| السطر | الطريقة | المسار الكامل | المصادقة/النطاق |
| --- | --- | --- | --- |
| `380` | `GET` | `/api/health` | عام (Public) |
| `384` | `GET` | `/api/state` | Workspace + requireAuth / apiKey |
| `388` | `GET` | `/api/events` | عام (Public) |
| `427` | `GET` | `/api/telemetry` | Workspace + requireAuth / apiKey |
| `445` | `POST` | `/api/settings/mode` | Workspace + requireAuth / apiKey |
| `454` | `POST` | `/api/settings/schedule` | Workspace + requireAuth / apiKey |
| `463` | `POST` | `/api/settings/followup` | Workspace + requireAuth / apiKey |
| `495` | `POST` | `/api/settings/auto-responder` | Workspace + requireAuth / apiKey |
| `506` | `POST` | `/api/warmer/auto-config` | Workspace + requireAuth / apiKey |
| `528` | `GET` | `/api/system/settings` | Workspace + requireAuth / apiKey |
| `557` | `PUT` | `/api/system/settings` | Workspace + requireAuth / apiKey |
| `584` | `POST` | `/api/system/captcha-balance` | Workspace + requireAuth / apiKey |
| `617` | `POST` | `/api/tasks/kill-switch` | Workspace + requireAuth / apiKey |
| `632` | `POST` | `/api/tasks/resume` | Workspace + requireAuth / apiKey |
| `647` | `POST` | `/api/tasks/:id/toggle` | Workspace + requireAuth / apiKey |
| `663` | `DELETE` | `/api/tasks/:id` | Workspace + requireAuth / apiKey |
| `668` | `DELETE` | `/api/logs` | Workspace + requireAuth / apiKey |
| `673` | `POST` | `/api/campaigns/start` | Workspace + requireAuth / apiKey |
| `784` | `POST` | `/api/proxies` | Workspace + requireAuth / apiKey |
| `844` | `POST` | `/api/proxies/bulk` | Workspace + requireAuth / apiKey |
| `910` | `POST` | `/api/proxies/check-all` | Workspace + requireAuth / apiKey |
| `976` | `DELETE` | `/api/proxies/:id` | Workspace + requireAuth / apiKey |
| `984` | `POST` | `/api/proxies/pool-check` | Workspace + requireAuth / apiKey |
| `1078` | `POST` | `/api/proxies/export-uniques` | Workspace + requireAuth / apiKey |
| `1099` | `POST` | `/api/api-keys` | Workspace + requireAuth / apiKey |
| `1121` | `DELETE` | `/api/api-keys/:id` | Workspace + requireAuth / apiKey |
| `1127` | `POST` | `/api/bots` | Workspace + requireAuth / apiKey |
| `1138` | `DELETE` | `/api/bots/:id` | Workspace + requireAuth / apiKey |
| `1143` | `POST` | `/api/bots/:id/sync-inbox` | Workspace + requireAuth / apiKey |
| `1152` | `POST` | `/api/bots/:id/post-rich` | Workspace + requireAuth / apiKey |
| `1178` | `POST` | `/api/bots/:id/poll` | Workspace + requireAuth / apiKey |
| `1191` | `POST` | `/api/bots/:id/chat-info` | Workspace + requireAuth / apiKey |
| `1207` | `POST` | `/api/accounts/login/start` | Workspace + requireAuth / apiKey |
| `1259` | `POST` | `/api/accounts/login/complete` | Workspace + requireAuth / apiKey |
| `1274` | `POST` | `/api/accounts/import-session` | Workspace + requireAuth / apiKey |
| `1310` | `GET` | `/api/accounts/:id/export-session` | Workspace + requireAuth / apiKey |
| `1319` | `POST` | `/api/accounts/bulk-health-check` | Workspace + requireAuth / apiKey |
| `1341` | `POST` | `/api/accounts/:id/spambot` | Workspace + requireAuth / apiKey |
| `1350` | `POST` | `/api/accounts/:id/spambot-appeal` | Workspace + requireAuth / apiKey |
| `1360` | `POST` | `/api/accounts/:id/release-quarantine` | Workspace + requireAuth / apiKey |
| `1381` | `POST` | `/api/accounts/:id/warming` | Workspace + requireAuth / apiKey |
| `1404` | `PATCH` | `/api/accounts/:id/proxy` | Workspace + requireAuth / apiKey |
| `1424` | `PATCH` | `/api/accounts/:id/limits` | Workspace + requireAuth / apiKey |
| `1438` | `POST` | `/api/accounts/:id/profile` | Workspace + requireAuth / apiKey |
| `1459` | `POST` | `/api/accounts/:id/warm-action` | Workspace + requireAuth / apiKey |
| `1476` | `POST` | `/api/warmer/mesh-chat` | Workspace + requireAuth / apiKey |
| `1497` | `GET` | `/api/warmer/plans` | Workspace + requireAuth / apiKey |
| `1501` | `POST` | `/api/warmer/plans` | Workspace + requireAuth / apiKey |
| `1532` | `POST` | `/api/warmer/plans/:accountId/execute` | Workspace + requireAuth / apiKey |
| `1545` | `DELETE` | `/api/warmer/plans/:accountId` | Workspace + requireAuth / apiKey |
| `1550` | `POST` | `/api/warmer/enhanced-run` | Workspace + requireAuth / apiKey |
| `1597` | `POST` | `/api/warmer/mesh-batch` | Workspace + requireAuth / apiKey |
| `1618` | `GET` | `/api/accounts/folders` | Workspace + requireAuth / apiKey |
| `1622` | `POST` | `/api/accounts/folders` | Workspace + requireAuth / apiKey |
| `1636` | `DELETE` | `/api/accounts/folders/:id` | Workspace + requireAuth / apiKey |
| `1649` | `POST` | `/api/accounts/move-folder` | Workspace + requireAuth / apiKey |
| `1665` | `POST` | `/api/accounts/silent-check` | Workspace + requireAuth / apiKey |
| `1692` | `POST` | `/api/accounts/bulk-action` | Workspace + requireAuth / apiKey |
| `1743` | `GET` | `/api/accounts/:id/contacts` | Workspace + requireAuth / apiKey |
| `1749` | `POST` | `/api/accounts/:id/contacts/sync` | Workspace + requireAuth / apiKey |
| `1758` | `POST` | `/api/accounts/:id/contacts/import` | Workspace + requireAuth / apiKey |
| `1772` | `DELETE` | `/api/accounts/:id/contacts/:contactId` | Workspace + requireAuth / apiKey |
| `1781` | `GET` | `/api/fingerprints` | Workspace + requireAuth / apiKey |
| `1785` | `POST` | `/api/fingerprints` | Workspace + requireAuth / apiKey |
| `1809` | `DELETE` | `/api/fingerprints/:id` | Workspace + requireAuth / apiKey |
| `1818` | `GET` | `/api/fingerprints/presets` | Workspace + requireAuth / apiKey |
| `1822` | `POST` | `/api/fingerprints/seed-flagship` | Workspace + requireAuth / apiKey |
| `1848` | `GET` | `/api/sms/tasks` | Workspace + requireAuth / apiKey |
| `1858` | `POST` | `/api/sms/config` | Workspace + requireAuth / apiKey |
| `1872` | `POST` | `/api/sms/balance` | Workspace + requireAuth / apiKey |
| `1894` | `POST` | `/api/sms/register/start` | Workspace + requireAuth / apiKey |
| `1967` | `POST` | `/api/sms/register/:id/poll` | Workspace + requireAuth / apiKey |
| `2043` | `POST` | `/api/sms/register/:id/cancel` | Workspace + requireAuth / apiKey |
| `2064` | `DELETE` | `/api/accounts/:id` | Workspace + requireAuth / apiKey |
| `2073` | `POST` | `/api/scraper/extract` | Workspace + requireAuth / apiKey |
| `2099` | `POST` | `/api/scraper/batch-join` | Workspace + requireAuth / apiKey |
| `2127` | `POST` | `/api/scraper/discover` | Workspace + requireAuth / apiKey |
| `2148` | `POST` | `/api/scraper/enrich-bios` | Workspace + requireAuth / apiKey |
| `2161` | `POST` | `/api/scraper/messages` | Workspace + requireAuth / apiKey |
| `2219` | `POST` | `/api/adder/clone-group` | Workspace + requireAuth / apiKey |
| `2244` | `POST` | `/api/leads/import` | Workspace + requireAuth / apiKey |
| `2254` | `DELETE` | `/api/leads/:id` | Workspace + requireAuth / apiKey |
| `2259` | `POST` | `/api/leads/:id/dm-fallback` | Workspace + requireAuth / apiKey |
| `2273` | `POST` | `/api/leads/deduplicate` | Workspace + requireAuth / apiKey |
| `2299` | `POST` | `/api/leads/check-phones` | Workspace + requireAuth / apiKey |
| `2312` | `POST` | `/api/leads/save-phone-results` | Workspace + requireAuth / apiKey |
| `2349` | `POST` | `/api/inbox/sync` | Workspace + requireAuth / apiKey |
| `2410` | `POST` | `/api/inbox/send` | Workspace + requireAuth / apiKey |
| `2432` | `PATCH` | `/api/inbox/threads/:id` | Workspace + requireAuth / apiKey |
| `2441` | `PATCH` | `/api/inbox/threads/:id/notes` | Workspace + requireAuth / apiKey |
| `2447` | `POST` | `/api/inbox/threads/:id/read` | Workspace + requireAuth / apiKey |
| `2457` | `POST` | `/api/growth/join-leave` | Workspace + requireAuth / apiKey |
| `2478` | `POST` | `/api/growth/batch-join-leave` | Workspace + requireAuth / apiKey |
| `2499` | `POST` | `/api/growth/react-post` | Workspace + requireAuth / apiKey |
| `2522` | `POST` | `/api/growth/vote-poll` | Workspace + requireAuth / apiKey |
| `2545` | `POST` | `/api/growth/neurocomment` | Workspace + requireAuth / apiKey |
| `2591` | `POST` | `/api/growth/scheduled-posts` | Workspace + requireAuth / apiKey |
| `2623` | `DELETE` | `/api/growth/scheduled-posts/:id` | Workspace + requireAuth / apiKey |
| `2631` | `POST` | `/api/blacklist` | Workspace + requireAuth / apiKey |
| `2647` | `POST` | `/api/blacklist/bulk` | Workspace + requireAuth / apiKey |
| `2669` | `DELETE` | `/api/blacklist/:id` | Workspace + requireAuth / apiKey |
| `2674` | `GET` | `/api/backup/export-raw` | Workspace + requireAuth / apiKey |
| `2679` | `POST` | `/api/backup/restore` | Workspace + requireAuth / apiKey |
| `2697` | `POST` | `/api/ai/lead-score` | Workspace + requireAuth / apiKey |
| `2763` | `POST` | `/api/ai/spintax` | Workspace + requireAuth / apiKey |
| `2792` | `POST` | `/api/ai/inbox-reply` | Workspace + requireAuth / apiKey |
| `2835` | `GET` | `*` | Workspace + requireAuth / apiKey |

### موجّه المنصة `/api/platform` — `server/routes/platformRoutes.ts` (23 نقطة)

| السطر | الطريقة | المسار الكامل | المصادقة/النطاق |
| --- | --- | --- | --- |
| `64` | `GET` | `/api/platform/auth/me` | عام (Public) |
| `74` | `POST` | `/api/platform/auth/setup-owner` | RBAC / Owner / Session |
| `99` | `POST` | `/api/platform/auth/login` | عام (Public) |
| `149` | `POST` | `/api/platform/auth/logout` | RBAC / Owner / Session |
| `170` | `POST` | `/api/platform/auth/toggle-require` | RBAC / Owner / Session |
| `205` | `POST` | `/api/platform/auth/totp/setup` | RBAC / Owner / Session |
| `211` | `POST` | `/api/platform/auth/totp/verify` | RBAC / Owner / Session |
| `232` | `POST` | `/api/platform/auth/totp/disable` | RBAC / Owner / Session |
| `249` | `GET` | `/api/platform/workspaces` | RBAC / Owner / Session |
| `253` | `POST` | `/api/platform/workspaces` | RBAC / Owner / Session |
| `287` | `PATCH` | `/api/platform/workspaces/:id` | RBAC / Owner / Session |
| `308` | `DELETE` | `/api/platform/workspaces/:id` | RBAC / Owner / Session |
| `330` | `GET` | `/api/platform/overview` | RBAC / Owner / Session |
| `349` | `POST` | `/api/platform/members` | RBAC / Owner / Session |
| `391` | `PATCH` | `/api/platform/members/:id` | RBAC / Owner / Session |
| `414` | `POST` | `/api/platform/invitations` | RBAC / Owner / Session |
| `451` | `POST` | `/api/platform/invitations/:id/revoke` | RBAC / Owner / Session |
| `468` | `POST` | `/api/platform/invitations/accept` | عام (Public) |
| `499` | `POST` | `/api/platform/roles` | RBAC / Owner / Session |
| `521` | `DELETE` | `/api/platform/roles/:id` | RBAC / Owner / Session |
| `543` | `POST` | `/api/platform/sessions/:id/revoke` | RBAC / Owner / Session |
| `561` | `POST` | `/api/platform/approvals` | RBAC / Owner / Session |
| `598` | `POST` | `/api/platform/approvals/:id/decision` | RBAC / Owner / Session |

### موجّه الحسابات `/api/accounts-hub` — `server/routes/accountsRoutes.ts` (63 نقطة)

| السطر | الطريقة | المسار الكامل | المصادقة/النطاق |
| --- | --- | --- | --- |
| `87` | `POST` | `/api/accounts-hub/qr/start` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `106` | `POST` | `/api/accounts-hub/qr/poll` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `121` | `POST` | `/api/accounts-hub/proxy-gate-check` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `135` | `POST` | `/api/accounts-hub/batch-import` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `175` | `GET` | `/api/accounts-hub/accounts/:id/card-details` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `185` | `GET` | `/api/accounts-hub/accounts/:id/2fa-secret` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `197` | `POST` | `/api/accounts-hub/accounts/:id/2fa` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `221` | `POST` | `/api/accounts-hub/accounts/:id/sessions/terminate-others` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `231` | `POST` | `/api/accounts-hub/accounts/:id/reauth` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `242` | `POST` | `/api/accounts-hub/audit-unknown-sessions` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `252` | `POST` | `/api/accounts-hub/alerts/:id/resolve` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `278` | `POST` | `/api/accounts-hub/accounts/:id/privacy` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `288` | `POST` | `/api/accounts-hub/bulk-privacy` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `313` | `POST` | `/api/accounts-hub/accounts/:id/profile-full` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `332` | `POST` | `/api/accounts-hub/bulk-profile` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `385` | `POST` | `/api/accounts-hub/ai-generate-profile` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `441` | `POST` | `/api/accounts-hub/profile-templates` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `455` | `DELETE` | `/api/accounts-hub/profile-templates/:id` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `461` | `POST` | `/api/accounts-hub/checker/run` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `487` | `GET` | `/api/accounts-hub/checker/reports` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `491` | `POST` | `/api/accounts-hub/checker/links` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `504` | `POST` | `/api/accounts-hub/checker/phones` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `518` | `POST` | `/api/accounts-hub/auto-distribute-proxies` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `528` | `POST` | `/api/accounts-hub/accounts/:id/residential-mode` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `537` | `POST` | `/api/accounts-hub/pools` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `549` | `DELETE` | `/api/accounts-hub/pools/:id` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `554` | `POST` | `/api/accounts-hub/pools/assign` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `563` | `POST` | `/api/accounts-hub/tags` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `576` | `POST` | `/api/accounts-hub/roles` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `585` | `POST` | `/api/accounts-hub/role-matrix` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `593` | `POST` | `/api/accounts-hub/views` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `612` | `DELETE` | `/api/accounts-hub/views/:id` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `618` | `POST` | `/api/accounts-hub/bulk-operations` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `648` | `POST` | `/api/accounts-hub/telegram-actions` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `662` | `POST` | `/api/accounts-hub/convert-batch` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `730` | `POST` | `/api/accounts-hub/bulk-data-edit` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `763` | `POST` | `/api/accounts-hub/export-structured` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `824` | `GET` | `/api/accounts-hub/logs/export` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `840` | `GET` | `/api/accounts-hub/settings` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `844` | `POST` | `/api/accounts-hub/settings` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `852` | `POST` | `/api/accounts-hub/import-archive` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `863` | `POST` | `/api/accounts-hub/accounts/:id/replace-dead-proxy` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `873` | `GET` | `/api/accounts-hub/accounts/:id/photos` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `882` | `POST` | `/api/accounts-hub/accounts/:id/photos` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `892` | `DELETE` | `/api/accounts-hub/accounts/:id/photos/:photoId` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `901` | `POST` | `/api/accounts-hub/check-duplicate-avatar` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `913` | `GET` | `/api/accounts-hub/accounts/:id/profile-history` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `917` | `POST` | `/api/accounts-hub/accounts/:id/profile-rollback` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `929` | `POST` | `/api/accounts-hub/accounts/:id/warming-plan` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `947` | `GET` | `/api/accounts-hub/scheduled-status` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `958` | `GET` | `/api/accounts-hub/analytics-summary` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `964` | `POST` | `/api/accounts-hub/export-sessions-zip` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `980` | `POST` | `/api/accounts-hub/export-string-sessions` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `992` | `GET` | `/api/accounts-hub/janitor/status` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `996` | `POST` | `/api/accounts-hub/janitor/pause` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `1001` | `POST` | `/api/accounts-hub/janitor/cancel` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `1005` | `POST` | `/api/accounts-hub/janitor/start` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `1029` | `POST` | `/api/accounts-hub/accounts/:id/overrides` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `1057` | `POST` | `/api/accounts-hub/profiles/bulk-studio` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `1146` | `POST` | `/api/accounts-hub/backup/encrypted-export` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `1161` | `POST` | `/api/accounts-hub/backup/encrypted-restore` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `1190` | `GET` | `/api/accounts-hub/permissions` | Workspace + Sensitive RBAC on exports/2FA/delete |
| `1209` | `POST` | `/api/accounts-hub/permissions` | Workspace + Sensitive RBAC on exports/2FA/delete |

### موجّه العمليات `/api/ops` — `server/routes/operationsRoutes.ts` (89 نقطة)

| السطر | الطريقة | المسار الكامل | المصادقة/النطاق |
| --- | --- | --- | --- |
| `52` | `GET` | `/api/ops/overview` | Workspace + API scopes |
| `63` | `GET` | `/api/ops/proxies/pools` | Workspace + API scopes |
| `64` | `POST` | `/api/ops/proxies/pools` | Workspace + API scopes |
| `71` | `DELETE` | `/api/ops/proxies/pools/:id` | Workspace + API scopes |
| `76` | `GET` | `/api/ops/proxies/providers` | Workspace + API scopes |
| `77` | `POST` | `/api/ops/proxies/providers` | Workspace + API scopes |
| `84` | `DELETE` | `/api/ops/proxies/providers/:id` | Workspace + API scopes |
| `89` | `PATCH` | `/api/ops/proxies/:id/metadata` | Workspace + API scopes |
| `94` | `POST` | `/api/ops/proxies/smart-distribute` | Workspace + API scopes |
| `139` | `GET` | `/api/ops/proxies/history` | Workspace + API scopes |
| `145` | `GET` | `/api/ops/health/policy` | Workspace + API scopes |
| `168` | `PUT` | `/api/ops/health/policy` | Workspace + API scopes |
| `174` | `POST` | `/api/ops/health/snapshot` | Workspace + API scopes |
| `202` | `POST` | `/api/ops/data/pipeline/run` | Workspace + API scopes |
| `269` | `POST` | `/api/ops/data/pipeline/:runId/undo` | Workspace + API scopes |
| `282` | `GET` | `/api/ops/data/segments` | Workspace + API scopes |
| `283` | `POST` | `/api/ops/data/segments` | Workspace + API scopes |
| `296` | `DELETE` | `/api/ops/data/segments/:id` | Workspace + API scopes |
| `301` | `GET` | `/api/ops/data/suppression` | Workspace + API scopes |
| `302` | `POST` | `/api/ops/data/suppression` | Workspace + API scopes |
| `325` | `DELETE` | `/api/ops/data/suppression/:id` | Workspace + API scopes |
| `330` | `GET` | `/api/ops/data/source-quality` | Workspace + API scopes |
| `338` | `GET` | `/api/ops/data/erasure-log` | Workspace + API scopes |
| `342` | `POST` | `/api/ops/data/erase` | Workspace + API scopes |
| `394` | `GET` | `/api/ops/growth/destinations` | Workspace + API scopes |
| `395` | `POST` | `/api/ops/growth/destinations` | Workspace + API scopes |
| `402` | `DELETE` | `/api/ops/growth/destinations/:id` | Workspace + API scopes |
| `407` | `GET` | `/api/ops/growth/invite-links` | Workspace + API scopes |
| `421` | `POST` | `/api/ops/growth/invite-links` | Workspace + API scopes |
| `427` | `GET` | `/api/ops/growth/invite-links/:id/qr` | Workspace + API scopes |
| `434` | `POST` | `/api/ops/growth/invite-links/:id/stats` | Workspace + API scopes |
| `450` | `DELETE` | `/api/ops/growth/invite-links/:id` | Workspace + API scopes |
| `455` | `GET` | `/api/ops/growth/join-requests` | Workspace + API scopes |
| `456` | `POST` | `/api/ops/growth/join-requests` | Workspace + API scopes |
| `462` | `POST` | `/api/ops/growth/join-requests/auto-process` | Workspace + API scopes |
| `490` | `POST` | `/api/ops/growth/join-requests/:id/decide` | Workspace + API scopes |
| `498` | `POST` | `/api/ops/growth/join-requests/bulk-decide` | Workspace + API scopes |
| `514` | `POST` | `/api/ops/growth/join-requests/live-decide` | Workspace + API scopes |
| `533` | `GET` | `/api/ops/messaging/templates` | Workspace + API scopes |
| `534` | `POST` | `/api/ops/messaging/templates` | Workspace + API scopes |
| `540` | `DELETE` | `/api/ops/messaging/templates/:id` | Workspace + API scopes |
| `544` | `POST` | `/api/ops/messaging/audit-first-message` | Workspace + API scopes |
| `549` | `GET` | `/api/ops/messaging/auto-responder-rules` | Workspace + API scopes |
| `550` | `POST` | `/api/ops/messaging/auto-responder-rules` | Workspace + API scopes |
| `561` | `DELETE` | `/api/ops/messaging/auto-responder-rules/:id` | Workspace + API scopes |
| `565` | `POST` | `/api/ops/messaging/simulate-responder` | Workspace + API scopes |
| `586` | `GET` | `/api/ops/publishing/forwarders` | Workspace + API scopes |
| `587` | `POST` | `/api/ops/publishing/forwarders` | Workspace + API scopes |
| `593` | `PATCH` | `/api/ops/publishing/forwarders/:id/toggle` | Workspace + API scopes |
| `598` | `DELETE` | `/api/ops/publishing/forwarders/:id` | Workspace + API scopes |
| `602` | `POST` | `/api/ops/publishing/forwarders/test` | Workspace + API scopes |
| `607` | `GET` | `/api/ops/publishing/interceptors` | Workspace + API scopes |
| `608` | `POST` | `/api/ops/publishing/interceptors` | Workspace + API scopes |
| `614` | `PATCH` | `/api/ops/publishing/interceptors/:id/toggle` | Workspace + API scopes |
| `619` | `DELETE` | `/api/ops/publishing/interceptors/:id` | Workspace + API scopes |
| `625` | `GET` | `/api/ops/engagement/reputation` | Workspace + API scopes |
| `626` | `POST` | `/api/ops/engagement/reputation` | Workspace + API scopes |
| `640` | `POST` | `/api/ops/engagement/reputation/:id/bump` | Workspace + API scopes |
| `653` | `DELETE` | `/api/ops/engagement/reputation/:id` | Workspace + API scopes |
| `658` | `POST` | `/api/ops/publishing/forwarders/run-once` | Workspace + API scopes |
| `674` | `POST` | `/api/ops/creation/batch-create` | Workspace + API scopes |
| `692` | `GET` | `/api/ops/workflows` | Workspace + API scopes |
| `693` | `POST` | `/api/ops/workflows` | Workspace + API scopes |
| `699` | `POST` | `/api/ops/workflows/:id/run` | Workspace + API scopes |
| `797` | `DELETE` | `/api/ops/workflows/:id` | Workspace + API scopes |
| `803` | `GET` | `/api/ops/inbox/crm-meta` | Workspace + API scopes |
| `804` | `PATCH` | `/api/ops/inbox/crm-meta/:threadId` | Workspace + API scopes |
| `810` | `GET` | `/api/ops/alerts` | Workspace + API scopes |
| `811` | `POST` | `/api/ops/alerts` | Workspace + API scopes |
| `822` | `PATCH` | `/api/ops/alerts/:id` | Workspace + API scopes |
| `829` | `GET` | `/api/ops/diagnostics/support-bundle` | Workspace + API scopes |
| `861` | `GET` | `/api/ops/platform/api-keys` | Workspace + API scopes |
| `862` | `POST` | `/api/ops/platform/api-keys` | Workspace + API scopes |
| `869` | `POST` | `/api/ops/platform/api-keys/:id/revoke` | Workspace + API scopes |
| `874` | `GET` | `/api/ops/platform/webhooks` | Workspace + API scopes |
| `880` | `POST` | `/api/ops/platform/webhooks` | Workspace + API scopes |
| `900` | `POST` | `/api/ops/platform/webhooks/:id/test` | Workspace + API scopes |
| `947` | `DELETE` | `/api/ops/platform/webhooks/:id` | Workspace + API scopes |
| `953` | `GET` | `/api/ops/analytics/full` | Workspace + API scopes |
| `1009` | `GET` | `/api/ops/analytics/cost-settings` | Workspace + API scopes |
| `1012` | `PUT` | `/api/ops/analytics/cost-settings` | Workspace + API scopes |
| `1017` | `GET` | `/api/ops/analytics/reports` | Workspace + API scopes |
| `1020` | `POST` | `/api/ops/analytics/reports/:preset` | Workspace + API scopes |
| `1051` | `GET` | `/api/ops/platform/health-quotas` | Workspace + API scopes |
| `1078` | `GET` | `/api/ops/analytics/export-csv` | Workspace + API scopes |
| `1108` | `GET` | `/api/ops/platform/notifications` | Workspace + API scopes |
| `1111` | `PUT` | `/api/ops/platform/notifications` | Workspace + API scopes |
| `1115` | `POST` | `/api/ops/platform/notifications/test` | Workspace + API scopes |
| `1129` | `POST` | `/api/ops/platform/retention/prune-now` | Workspace + API scopes |

### موجّه السحب `/api/scraper-hub` — `server/routes/scraperRoutes.ts` (39 نقطة)

| السطر | الطريقة | المسار الكامل | المصادقة/النطاق |
| --- | --- | --- | --- |
| `27` | `GET` | `/api/scraper-hub/dashboard` | Workspace + requireAuth |
| `77` | `GET` | `/api/scraper-hub/jobs` | Workspace + requireAuth |
| `81` | `POST` | `/api/scraper-hub/jobs` | Workspace + requireAuth |
| `135` | `PATCH` | `/api/scraper-hub/jobs/:id/filters` | Workspace + requireAuth |
| `142` | `POST` | `/api/scraper-hub/jobs/:id/pause` | Workspace + requireAuth |
| `147` | `POST` | `/api/scraper-hub/jobs/:id/resume` | Workspace + requireAuth |
| `152` | `POST` | `/api/scraper-hub/jobs/:id/cancel` | Workspace + requireAuth |
| `157` | `POST` | `/api/scraper-hub/jobs/:id/retry` | Workspace + requireAuth |
| `165` | `DELETE` | `/api/scraper-hub/jobs/:id` | Workspace + requireAuth |
| `172` | `GET` | `/api/scraper-hub/databases` | Workspace + requireAuth |
| `176` | `POST` | `/api/scraper-hub/databases` | Workspace + requireAuth |
| `190` | `DELETE` | `/api/scraper-hub/databases/:id` | Workspace + requireAuth |
| `196` | `POST` | `/api/scraper-hub/databases/merge` | Workspace + requireAuth |
| `205` | `POST` | `/api/scraper-hub/databases/subtract` | Workspace + requireAuth |
| `218` | `POST` | `/api/scraper-hub/databases/split` | Workspace + requireAuth |
| `225` | `PATCH` | `/api/scraper-hub/databases/:id/feedback` | Workspace + requireAuth |
| `232` | `GET` | `/api/scraper-hub/databases/:id/export` | Workspace + requireAuth |
| `293` | `POST` | `/api/scraper-hub/import` | Workspace + requireAuth |
| `328` | `PATCH` | `/api/scraper-hub/leads/:id` | Workspace + requireAuth |
| `334` | `POST` | `/api/scraper-hub/wipe-all` | Workspace + requireAuth |
| `344` | `GET` | `/api/scraper-hub/presets` | Workspace + requireAuth |
| `345` | `POST` | `/api/scraper-hub/presets` | Workspace + requireAuth |
| `355` | `DELETE` | `/api/scraper-hub/presets/:id` | Workspace + requireAuth |
| `361` | `POST` | `/api/scraper-hub/check-invites` | Workspace + requireAuth |
| `376` | `GET` | `/api/scraper-hub/exports` | Workspace + requireAuth |
| `377` | `POST` | `/api/scraper-hub/exports` | Workspace + requireAuth |
| `402` | `PATCH` | `/api/scraper-hub/exports/:id` | Workspace + requireAuth |
| `409` | `GET` | `/api/scraper-hub/exports/:id/download` | Workspace + requireAuth |
| `420` | `DELETE` | `/api/scraper-hub/exports/:id` | Workspace + requireAuth |
| `426` | `GET` | `/api/scraper-hub/settings` | Workspace + requireAuth |
| `427` | `PUT` | `/api/scraper-hub/settings` | Workspace + requireAuth |
| `433` | `GET` | `/api/scraper-hub/target-groups` | Workspace + requireAuth |
| `434` | `POST` | `/api/scraper-hub/target-groups` | Workspace + requireAuth |
| `439` | `DELETE` | `/api/scraper-hub/target-groups/:id` | Workspace + requireAuth |
| `443` | `GET` | `/api/scraper-hub/targets` | Workspace + requireAuth |
| `449` | `POST` | `/api/scraper-hub/targets/sync` | Workspace + requireAuth |
| `459` | `PATCH` | `/api/scraper-hub/targets/:id/group` | Workspace + requireAuth |
| `466` | `GET` | `/api/scraper-hub/phone-checks` | Workspace + requireAuth |
| `467` | `POST` | `/api/scraper-hub/phone-checks` | Workspace + requireAuth |

### موجّه النمو والتدوير `/api/growth-hub` — `server/routes/growthRoutes.ts` (52 نقطة)

| السطر | الطريقة | المسار الكامل | المصادقة/النطاق |
| --- | --- | --- | --- |
| `76` | `GET` | `/api/growth-hub/dashboard` | Workspace + requireAuth |
| `177` | `GET` | `/api/growth-hub/settings` | Workspace + requireAuth |
| `185` | `PUT` | `/api/growth-hub/settings` | Workspace + requireAuth |
| `205` | `POST` | `/api/growth-hub/campaigns/dry-run` | Workspace + requireAuth |
| `424` | `POST` | `/api/growth-hub/campaigns/launch` | Workspace + requireAuth |
| `607` | `GET` | `/api/growth-hub/campaigns/:taskId/checkpoint` | Workspace + requireAuth |
| `614` | `POST` | `/api/growth-hub/campaigns/:taskId/control` | Workspace + requireAuth |
| `681` | `POST` | `/api/growth-hub/accounts/score` | Workspace + requireAuth |
| `746` | `POST` | `/api/growth-hub/direct-invite-ephemeral` | Workspace + requireAuth |
| `850` | `GET` | `/api/growth-hub/failed-targets` | Workspace + requireAuth |
| `855` | `POST` | `/api/growth-hub/failed-targets/blacklist` | Workspace + requireAuth |
| `881` | `POST` | `/api/growth-hub/failed-targets/retry` | Workspace + requireAuth |
| `937` | `GET` | `/api/growth-hub/failed-targets/export` | Workspace + requireAuth |
| `956` | `GET` | `/api/growth-hub/analytics` | Workspace + requireAuth |
| `975` | `GET` | `/api/growth-hub/destinations` | Workspace + requireAuth |
| `979` | `PUT` | `/api/growth-hub/destinations/:id` | Workspace + requireAuth |
| `985` | `POST` | `/api/growth-hub/destinations/:id/inspect-live` | Workspace + requireAuth |
| `1007` | `POST` | `/api/growth-hub/destinations/:id/clean-service` | Workspace + requireAuth |
| `1030` | `GET` | `/api/growth-hub/invite-links` | Workspace + requireAuth |
| `1042` | `PUT` | `/api/growth-hub/invite-links/:id` | Workspace + requireAuth |
| `1048` | `POST` | `/api/growth-hub/invite-links/bulk` | Workspace + requireAuth |
| `1089` | `POST` | `/api/growth-hub/invite-links/create-live` | Workspace + requireAuth |
| `1132` | `POST` | `/api/growth-hub/invite-links/:id/revoke-live` | Workspace + requireAuth |
| `1154` | `GET` | `/api/growth-hub/join-requests/rules` | Workspace + requireAuth |
| `1158` | `PUT` | `/api/growth-hub/join-requests/rules/:destId` | Workspace + requireAuth |
| `1163` | `POST` | `/api/growth-hub/join-requests/auto-process-advanced` | Workspace + requireAuth |
| `1231` | `GET` | `/api/growth-hub/join-requests/export` | Workspace + requireAuth |
| `1258` | `POST` | `/api/growth-hub/join-requests/test-bot` | Workspace + requireAuth |
| `1273` | `GET` | `/api/growth-hub/accounts-meta` | Workspace + requireAuth |
| `1311` | `PUT` | `/api/growth-hub/accounts-meta/:accountId` | Workspace + requireAuth |
| `1317` | `GET` | `/api/growth-hub/outcomes` | Workspace + requireAuth |
| `1339` | `PATCH` | `/api/growth-hub/outcomes/:id/retention` | Workspace + requireAuth |
| `1345` | `POST` | `/api/growth-hub/outcomes/feedback-suppression` | Workspace + requireAuth |
| `1362` | `GET` | `/api/growth-hub/outcomes/export` | Workspace + requireAuth |
| `1392` | `GET` | `/api/growth-hub/audit-log` | Workspace + requireAuth |
| `1397` | `GET` | `/api/growth-hub/methods` | Workspace + requireAuth |
| `1401` | `POST` | `/api/growth-hub/methods` | Workspace + requireAuth |
| `1410` | `DELETE` | `/api/growth-hub/methods/:id` | Workspace + requireAuth |
| `1438` | `GET` | `/api/growth-hub/suppression` | Workspace + requireAuth |
| `1445` | `POST` | `/api/growth-hub/suppression` | Workspace + requireAuth |
| `1476` | `POST` | `/api/growth-hub/suppression/import` | Workspace + requireAuth |
| `1511` | `GET` | `/api/growth-hub/suppression/export` | Workspace + requireAuth |
| `1534` | `DELETE` | `/api/growth-hub/suppression/:id` | Workspace + requireAuth |
| `1557` | `GET` | `/api/growth-hub/rotation/config` | Workspace + requireAuth |
| `1564` | `PUT` | `/api/growth-hub/rotation/config` | Workspace + requireAuth |
| `1585` | `GET` | `/api/growth-hub/rotation/queue` | Workspace + requireAuth |
| `1662` | `POST` | `/api/growth-hub/rotation/queue/reorder` | Workspace + requireAuth |
| `1676` | `POST` | `/api/growth-hub/rotation/queue/:accountId/action` | Workspace + requireAuth |
| `1728` | `POST` | `/api/growth-hub/accounts-meta/:accountId/reset-counters` | Workspace + requireAuth |
| `1739` | `POST` | `/api/growth-hub/rotation/reset-all-counters` | Workspace + requireAuth |
| `1749` | `GET` | `/api/growth-hub/rotation/analytics` | Workspace + requireAuth |
| `1753` | `GET` | `/api/growth-hub/rotation/stall-check` | Workspace + requireAuth |

---

## 10. التقارير والإحصائيات والمعادلات الحسابية الفعلية

جميع المعادلات التالية مستخرجة حرفياً من دوال `src/engine/` بدون أي افتراضات:

| المؤشر / التقرير | الدالة والملف | المعادلة الحسابية الفعلية | الفلاتر والتصدير |
| --- | --- | --- | --- |
| **مؤشر صحة الحساب (`healthScore`)** | `computeAccountHealthAndRisk` (`src/engine/accountVaultLogic.ts:444`) | الأساس `15` + عمر `min(25, round(ageDays * 0.5))` + 2FA (`+20` أو `-5`) + صورة (`+10`) + بايو (`+10`) + تسخين `min(20, round(warmingHours * 1.25))` + عوامل عميقة اختيارية (`includeDeepFactors`: مجموعات `min(6, count*0.5)` + جهات اتصال `min(5, count*0.2)` + نشاط حديث `min(4, count*0.1)`) − غياب بروكسي (`-10`) − جلسات مجهولة (`-20`) − أحداث FloodWait خلال 24س `min(25, count*8)` − تقييد PeerFlood/Quarantined (`-30`) − FloodWait/Proxy Dead (`-12`)؛ أو سقف `10` لحالات Frozen/Banned/Revoked. النطاق `0–100` و`riskScore = 100 - healthScore`. | مستويات العرض: ممتاز `90–100`، جاهز `70–89`، يحتاج تسخين `50–69`، خطر مرتفع `<50`. |
| **المرحلة الساعية (`hourlyBudgetStage`)** | `computeAccountHealthAndRisk` (`accountVaultLogic.ts:554`) | `health >= 80 && age >= 14` → مرحلة 4 (`18/ساعة`)؛ `health >= 65 && age >= 7` → مرحلة 3 (`10/ساعة`)؛ `health >= 40` → مرحلة 2 (`6/ساعة`)؛ دون ذلك → مرحلة 1 (`3/ساعة`). | مرتبط بتقارير الحسابات. |
| **درجة الثقة (`trustScore`)** | `calculateTrustScore` (`src/engine/omniLogic.ts:181`) | تستدعي `computeAccountHealthAndRisk` مباشرة مع `residentialProxyMode: true`. | تُعرض في بطاقة الحساب واختيار العاملين. |
| **السقف اليومي الموحد (`effectiveCap`)** | `computeEffectiveDailyCap` (`src/engine/growthLogic.ts:440`) | `Math.min(manualCap, ageTierCap, rampUpCap)` حيث `computeAgeTierCap`: `<30 يوم → 10`، `30–180 يوم → 20`، `>180 يوم → 35`. | يعيد السبب الحاكم (`manual_cap`, `age_tier`, `ramp_up`). |
| **دورة الراحة الشرطية (`Duty Cycle 30%`)** | `evaluateDutyCycle` (`src/engine/growthLogic.ts:1486`) | تتفعل **فقط** إذا كان `activeAccountCount >= 4`؛ عدد المستريحين `max(1, round(count * ratio))` (الافتراضي `0.3`). أقل من 4 يُتجاوز تلقائياً مع تحذير عربي. | لوحة التدوير `7.2`. |
| **التأخير البشري (`sampleTimingDelayMs`)** | `sampleTimingDelayMs` (`src/engine/growthLogic.ts:1515`) | متوسط رقمين عشوائيين `(r1 + r2) / 2` لتشكيل توزيع مثلثي/جرسي طبيعي بين `lo..hi` + فرصة توقف ميكروي (`microPauseChance`) يضيف `microPauseBonusSec * (0.5 + r1 * 0.5)`. | أنماط: `normal`, `stealth`, `fast`, `burst`, `random_human`. |
| **جودة قائمة الجمهور (`DataQualityScore`)** | `computeDataQualityScore` (`src/engine/operationsLogic.ts:328`) | `completeness (valid/n * 35) + reachability ((username||phone)/n * 30) + activity (non-bot/non-deleted recent/n * 20) + uniqueness ((1 - dupes/n) * 15)` مقصوصة على `0–100`. | خط التنظيف `6.2` والتحليلات `14.1`. |
| **اختيار الحساب العامل (`selectNextWorkerAccount`)** | `selectNextWorkerAccount` (`src/engine/omniLogic.ts:297`) | للأسلوب `weighted-health`: `trustScore * 2 + (dailyAddsCap - dailyAddsUsed)`؛ لـ `dynamic-batch`: `min(remainingCap, 2 + (idx % 4))`؛ لـ `round-robin`: `batchSize = 1`. *(فجوة موثقة: لم تُطبّق بعد صيغة الـ5 أوزان 30/25/20/15/10)*. | محرك النمو `7.1`. |
| **التكلفة والعائد (ROI) وتقارير العمليات** | `computeCostAndRoi`, `computeCrmFunnel`, `computeSourceQualityRanking` (`operationsLogic.ts`) | من `cost_ledger_settings`, `crm_thread_meta`, `leads`, `growth_target_outcomes`. | تصدير CSV عبر `GET /api/ops/analytics/export-csv` وتقارير محفوظة `saved_reports`. |
| **تحليلات الإضافة والتدوير** | `buildAdderAnalytics` / `buildRotationAnalytics` (`growthLogic.ts:1707`) | تجميع `growth_audit_log` لحساب `forcedSwitches`, `busyLockSkips`, `destinationRotations`, `deferredTimeouts` موزعة بالحساب واليوم (آخر 14 يوماً). | طباعة `window.print()` وتصدير CSV. |

---

## 11. الإعدادات والتكاملات الخارجية

### 11.1 متغيرات البيئة (Environment Variables — الأسماء فقط دون قيم سرية)

| المتغير | إلزامي؟ | الاستخدام الفعلي في الكود | أثر غيابه |
| --- | --- | --- | --- |
| `GEMINI_API_KEY` | اختياري | `server.ts:269,2357`, `accountsRoutes.ts:391` | تتعطل ميزات AI (تقييم الجمهور، Spintax، اقتراح الرد، التعليق الذكي، توليد الهوية) مع وجود حوار بديل ثابت في التسخين فقط. |
| `OMNI_ENCRYPTION_KEY` | اختياري (موصى به بشدة في الإنتاج) | `server/db.ts:146` | عند ضبطه تُشفَّر الأسرار (جلسات تيليغرام، توكنات، مفاتيح SMS/Captcha) بـ `AES-256-GCM`. عند غيابه تُحفظ **نصاً صريحاً** في SQLite. |
| `PORT` | اختياري | `server.ts:2840` | يعمل الخادم افتراضياً على المنفذ `3000`. |
| `NODE_ENV` | اختياري | `server.ts:2825` | `'production'` يقدّم `dist/` الثابتة؛ غير ذلك يشغّل Vite middleware. |
| `APP_URL` | اختياري | مذكور في `.env.example` | عنوان التطبيق المنشور للاستخدامات المرجعية. |
| `DISABLE_HMR` | اختياري | `vite.config.ts:45` | عند `'true'` يعطّل HMR ومراقبة الملفات. |

### 11.2 الإعدادات التشغيلية الرئيسية داخل قاعدة البيانات
- **وضع التشغيل العام (`executionMode`):** `conservative` (`45–90ث`)، `balanced` (`20–45ث`)، `aggressive` (`8–18ث`).
- **جدول ساعات العمل (`WorkSchedule`):** `enabled`, `startHour`, `endHour`, `timezone`, `activeDays` (7 أيام)، `nightLockEnabled` (`00:00–06:00` تُحترم دائماً في `effectiveWindow`).
- **إعدادات النظام الموسعة (`DEFAULT_EXTENDED_SYSTEM_SETTINGS`):** `connectionTimeoutMs: 5000`, `proxyRetryCount: 2`, `maxParallelWorkers: 8`, `globalDelayMinMs: 1200`, `globalDelayMaxMs: 3500`, `clientVersion: '10.14.5'`, `floodWaitErrorCap: 5`, `captchaProvider: '2captcha'`, `aiProvider: 'gemini'`, `aiModel: 'gemini-4-hydrogen'`.
- **إعدادات النمو (`PACING_PRESETS`):** `quiet` (دفعة 2، سقف 15، راحة موجات 45د)، `normal` (دفعة 3، سقف 25، راحة موجات 25د)، `fast` (دفعة 5، سقف 35، بدون موجات).
- **إعدادات التدوير (`DEFAULT_ROTATION_RUNTIME_CONFIG`):** `dutyCycleEnabled: true`, `dutyCycleRestRatio: 0.3`, `minIntervalSec >= 60` لتنبيهات البوت.

### 11.3 التكاملات الخارجية
1. **Telegram MTProto (GramJS):** لإدارة الحسابات، السحب، الإضافة، المراسلة، التسخين، `SpamBot`، فحص الأرقام. عند التعطل: تتوقف العمليات الحية فقط مع بقاء لوحة البيانات والتاريخ.
2. **Telegram Bot API:** لإدارة البوتات، النشر المجدول، الاستطلاعات، وإشعارات التنبيه الخارجية.
3. **Google Gemini API (`@google/genai`):** `gemini-4-hydrogen` و`gemini-2.5-flash` للميزات الذكية.
4. **مزودو SMS (`smsService.ts`):** `sms-activate`, `5sim`, `vak-sms`.
5. **مزودو الكابتشا (`netTools.ts`):** `2captcha`, `anti-captcha`, `capmonster`.
6. **خدمة IP الخارجي (`api.ipify.org`):** لاختبار عنوان الخروج عند فحص البروكسيات.
7. **Webhooks مخصصة (`automationEvents.ts`):** توقيع `HMAC-SHA256` مع حماية ضد SSRF (`validatePublicHost`).

---

## 12. الأخطاء والمشكلات والتعامل معها

| المشكلة / الخطأ | النوع | السبب المحتمل | مكان حدوثها | طريقة اكتشافها | طريقة معالجتها |
| --- | --- | --- | --- | --- | --- |
| `Error: no such table: scrape_filter_presets` (`SQL logic error`) | **خطأ فعلي تم اكتشافه وإصلاحه مسبقاً** | استدعاء `ensureColumn` قبل `CREATE TABLE IF NOT EXISTS` على قاعدة بيانات جديدة | `server/db/scraperMigrations.ts` و`growthMigrations.ts` | فشل إقلاع الخادم على DB فارغة | تم نقل `ALTER TABLE` / `ensureColumn` لتعمل بعد إنشاء الجداول، وتم التحقق بتهيئة قاعدة فارغة بالكامل. |
| `FloodWaitError` | خطأ تشغيل تيليغرام متوقع | كثرة الطلبات خلال مدة قصيرة | `telegramService.ts`, `campaignRunner.ts` | سجل المهمة + تحول الحالة إلى `FloodWait` | عداد تنازلي تلقائي (`server.ts:321`) + رفع `adaptiveDelayMultiplier` (+30% حتى 3.0×) + تبديل لحساب آخر. |
| `PeerFloodError` | خطأ تشغيل تيليغرام متوقع | بلاغات/قيود مراسلة على الحساب | `omniLogic.ts:346`, `campaignRunner.ts` | تحول الحالة إلى `Quarantined` | حجر صحي تلقائي **72 ساعة** + خفض `trustScore` بـ25 + اقتراح فحص `@SpamBot`. |
| `UserPrivacyRestrictedError` | خطأ خصوصية هدف | إعدادات خصوصية المستخدم تمنع إضافته للمجموعات | `campaignRunner.ts`, `omniLogic.ts:365` | زيادة عداد `privacy_fallback_count` | **يبقى `inDmFallbackQueue = true` دون مساس** ويُمنع من الإضافة فقط بـ `scope='adder_only'` لتوجيهه لاحقاً لمسار DM. |
| `Proxy Dead` / فشل اتصال TCP/SOCKS5 | خطأ شبكة | بروكسي منتهٍ أو بيانات اعتماد خاطئة | `netTools.ts`, `omniLogic.ts:378` | فحص المجمع أو استثناء أثناء التنفيذ | تحويل تلقائي إلى بروكسي `standby` متاح أو تعليم الحساب `Proxy Dead`. |
| `401 Unauthorized` (`authRequired: true`) | خطأ مصادقة | تفعيل بوابة القفل أو فقدان توكن الذاكرة بعد تحديث الصفحة | `server.ts:252`, `apiClient.ts:98` | فتح `OperatorAuthModal` تلقائياً | إعادة تسجيل الدخول بالبريد وكلمة المرور (+ TOTP إن وُجد). |
| `403 Forbidden` (صلاحية حساسة) | خطأ صلاحيات | محاولة دور غير مخوّل تنفيذ تصدير جلسات/حذف/2FA/استعادة نسخة | `platformRoutes.ts:646` | رسالة خطأ عربية وتسجيل `deny` في `rbac_audit_events` | رفع طلب موافقة في `15.4` ليراجعه `owner` أو `admin`. |
| تعارض `account_busy_lock` | حالة تزامن طبيعية | محاولة تشغيل سحب وإضافة/تنظيف على نفس الحساب آنياً | `server/accountBusyLock.ts` | تخطّي الحساب وتسجيل `busy_lock_skip` في `growth_audit_log` | انتظار انتهاء المهمة الأولى (أو الفك التلقائي بعد 15 دقيقة). |
| توقف صامت (`Dead Stall`) | مشكلة تشغيل محتملة | تعليق مهمة في حالة `running` خارج السبات واستراحة الموجات | `growthLogic.ts:1625`, `campaignRunner.ts` | فحص `GET /api/growth-hub/rotation/stall-check` كل دقيقة | تنبيه وتعديل أو إعادة تشغيل المهمة. |
| مهلة استجابة `30s` | خطأ بطء شبكة | استجابة تيليغرام/البروكسي أبطأ من 30 ثانية | `campaignRunner.ts` | تسجيل `deferred` + `latency_timeout` في `growth_audit_log` | تأجيل الهدف ومواصلة المهمة مع الحسابات الأخرى. |
| `GEMINI_API_KEY غير مضبوط` | خطأ إعداد | غياب متغير البيئة عند استدعاء ميزة AI | `server.ts:271` | استجابة `500` من `/api/ai/*` | ضبط `GEMINI_API_KEY` في `.env` أو لوحة Secrets. |

---

## 13. التشغيل والصيانة والنشر والنسخ الاحتياطي

### 13.1 متطلبات البيئة والأوامر الفعلية (`package.json`)
- **بيئة التشغيل المُتحقق منها:** Node.js `v22.24.0` (ضروري لتوفر `node:sqlite` المدمج).
- **تثبيت الاعتماديات:** `npm install`
- **تشغيل بيئة التطوير:** `npm run dev` → ينفّذ `tsx server.ts` على `http://0.0.0.0:3000` (مع Vite middleware).
- **فحص الأنواع (Lint):** `npm run lint` → ينفّذ `tsc --noEmit`.
- **تشغيل اختبارات الوحدة:** `npx --yes tsx --test src/engine/*.test.ts` (**84/84 passed**).
- **بناء نسخة الإنتاج:** `npm run build` → ينفّذ `vite build` ويُنتج مجلد `dist/`.
- **تشغيل نسخة الإنتاج:** `NODE_ENV=production npm run start` → ينفّذ `node server.ts` (يقدّم `dist/` على المنفذ `PORT` أو `3000`).
- **تنظيف البناء:** `npm run clean` → `rm -rf dist server.js`.

### 13.2 النسخ الاحتياطي والاستعادة والصيانة
- **نسخة قاعدة البيانات المادية:** نسخ `data/omni_suite.db` (يفضَّل أثناء توقف الخادم أو باستخدام `GET /api/backup/export-raw` أثناء التشغيل لأن وضع WAL قد يحمل بيانات في `omni_suite.db-wal`).
- **الاستعادة:** من `15.5 النسخ الاحتياطي` عبر `POST /api/backup/restore` (تتطلب `transfer_ownership`) أو `POST /api/accounts-hub/backup/encrypted-restore` للأرشيفات المشفرة (حتى `55mb`).
- **تقليص البيانات القديمة (Retention):** من `15.6` عبر زر التنظيف الفوري (`POST /api/ops/platform/retention/prune-now`).
- **المراقبة والتشخيص:** فحص صحة الخادم عبر `GET /api/health`، بيانات الذاكرة/الخيوط/Ping عبر `GET /api/telemetry`، وحزمة الدعم الفني عبر `GET /api/ops/diagnostics/support-bundle`.

---

## 14. دليل المطور لتعديل النظام وتوسيعه

| المهمة | الملفات التي يجب تعديلها بالترتيب | تنبيهات مهمة لتجنب كسر الوظائف |
| --- | --- | --- |
| **إضافة شاشة / قسم فرعي جديد** | 1) `src/data/navigation.ts` (إضافة العنصر في `MODULES`).<br>2) إنشاء المكون تحت `src/components/modules/`.<br>3) ربطه في `src/App.tsx` داخل `<main>`.<br>4) إن كانت وحدة رئيسية جديدة، أضفها في `src/engine/platformRbacLogic.ts` و`SidebarNav.tsx`. | حافظ على توافق `LEGACY_MAP` داخل `resolveModuleSelection`. |
| **إضافة جدول أو عمود في SQLite** | تعديل أحد ملفات `server/db/*Migrations.ts` (باستخدام `CREATE TABLE IF NOT EXISTS` أو `ALTER TABLE ADD COLUMN` مع قيمة افتراضية **بعد** إنشاء الجدول دائماً). | **ممنوع** `DROP` أو إعادة تسمية أعمدة قائمة أو تشغيل `ensureColumn` قبل `CREATE TABLE`. |
| **إضافة نقطة API جديدة** | إضافتها في أحد موجّهات `server/routes/*.ts` (أو إنشاء موجّه جديد وربطه في `server.ts:262-266`)، مع استخدام `opsRepo`/`growthRepo`/`scraperRepo`/`accountsRepo`/`platformRepo`. | لعمليات التصدير/الحذف/2FA/الاستعادة مرّر الطلب عبر `enforceSensitivePermission`. لا تعتمد على `req.body` دون تحقق. |
| **إضافة منطق حسابي جديد** | وضعه كدالة نقية في `src/engine/*.ts` وإضافة اختبارات `node:test` في `src/engine/*.test.ts`. | شغّل `npx --yes tsx --test src/engine/*.test.ts` للتحقق الفوري. |
| **إضافة صلاحية جديدة** | تحديث `SensitivePermission` في `src/types/omni.ts` + `ALL_SENSITIVE_PERMISSIONS` و`SENSITIVE_PERMISSION_LABELS` و`SYSTEM_ROLE_DEFINITIONS` في `src/engine/platformRbacLogic.ts` + استدعاء `enforceSensitivePermission` في المسار الخلفي. | لا تنسَ تحديث `platform_roles` للمساحات القائمة عند الاختبار. |
| **إضافة تقرير أو معادلة** | دالة التجميع في `src/engine/operationsLogic.ts` أو `growthLogic.ts` → نقطة `GET` في `operationsRoutes.ts`/`growthRoutes.ts` → العرض في `AnalyticsView.tsx` أو `AnalyticsOperationsPanel.tsx`. | التزم بدالة `csvEscapeCell` عند تصدير CSV لمنع ثغرة CSV Injection. |
| **الاختبار والتحقق قبل التسليم** | 1) `npx --yes tsx --test src/engine/*.test.ts`<br>2) `npm run lint` (`tsc --noEmit`)<br>3) `npm run build` (`vite build`)<br>4) اختبار تهيئة قاعدة فارغة عبر `DATA_DIR=$(mktemp -d)`. | لا تعدّل `vite.config.ts` لإضافة Express؛ الخادم دائماً في `server.ts`. |

---

## 15. قاموس المصطلحات التقنية والتشغيلية

| المصطلح | معناه باللغة البسيطة | أين يُستخدم في النظام؟ |
| --- | --- | --- |
| **MTProto** | البروتوكول الأساسي المشفر لتطبيقات تيليغرام للاتصال بحسابات المستخدمين. | `server/telegramService.ts`, `telegramAccountsService.ts` |
| **StringSession** | نص مشفر يمثل جلسة تسجيل دخول كاملة لحساب تيليغرام. | `1.1`, `1.4`, `accounts.sessionString` |
| **FloodWait** | تقييد مؤقت من تيليغرام يطلب الانتظار عدداً معيناً من الثواني قبل تكرار الطلب. | `server.ts:321`, `campaignRunner.ts`, `ACCOUNT_STATE_META` |
| **PeerFlood** | تقييد سبام يمنع الحساب من بدء محادثات جديدة مع غير جهات الاتصال. | `omniLogic.ts:346`, `1.1`, `4.1` |
| **DM Fallback** | تحويل المستخدم الذي تمنع خصوصيته إضافته للمجموعة تلقائياً إلى قائمة مراسلة خاصة لطيفة. | `leads.inDmFallbackQueue`, `7.1`, `8.1` |
| **Duty Cycle 30%** | نظام راحة شرطي يُريح ~30% من الحسابات النشطة بالتناوب بشرط وجود ≥4 حسابات نشطة. | `evaluateDutyCycle`, `7.2`, `campaignRunner.ts` |
| **Ramp-Up** | التدرج اليومي في عدد العمليات لحساب جديد بدل القفز مباشرة للحد الأقصى. | `computeEffectiveDailyCap`, `7.8` |
| **Spintax** | صيغة كتابة نصوص متغيرة مثل `{مرحباً|أهلاً}` لتوليد رسائل غير مكررة. | `resolveSpintax`, `8.1` |
| **Dry-Run** | محاكاة الحملة ومعاينة السقوف والنتائج المتوقعة دون إرسال أي طلب فعلي لتيليغرام. | `7.1` (`POST /api/growth-hub/campaigns/dry-run`) |
| **Night Lock** | قفل ليلي يمنع تشغيل الحملات بين الساعة `00:00` و`06:00` بالتوقيت المحدد. | `effectiveWindow`, `9.1` |
| **Account Busy Lock** | قفل مؤقت بالذاكرة يمنع تشغيل عمليتين ثقيلتين على نفس الحساب في نفس اللحظة. | `server/accountBusyLock.ts` |
| **Circuit Breaker** | قاطع دائرة يوقف الحساب تلقائياً عند تجاوز حد معين من الأخطاء المتتالية. | `evaluateCircuitBreaker`, `4.2` |
| **TOTP** | رمز تحقق مؤقت من 6 أرقام يتغير كل 30 ثانية (مثل Google Authenticator). | `server/security/platformAuth.ts`, `15.2` |
| **SSE** | قناة بث مستمرة من الخادم للمتصفح لعرض التحديثات وتقدم المهام فوراً. | `GET /api/events`, `src/App.tsx:222` |
| **WAL** | وضع تشغيل متقدم في SQLite يتيح القراءة والكتابة بالتوازي بسرعة عالية. | `server/db.ts:208` |
| **SSRF Protection** | فحص يمنع الخادم من الاتصال بعناوين داخلية حساسة عند استدعاء روابط خارجية أو Webhooks. | `validatePublicHost` في `server/netTools.ts` |
| **Janitor** | منظّف الحسابات الذي يغادر المجموعات الزائدة تلقائياً مع حماية الوجهات المهمة. | `server/accountJanitor.ts`, `AccountJanitorModal.tsx` |
| **Idempotent** | خاصية تعني أن تكرار تنفيذ نفس العملية (مثل استيراد البصمات) لا يكرر البيانات. | `POST /api/fingerprints/seed-flagship` |

---

## 16. خرائط النظام ومخططات التدفق (Mermaid)

### 16.1 خريطة التنقل بين الوحدات الـ 15

```mermaid
flowchart LR
  Root["Ak-TeleHup (App.tsx)"]
  Root --> M12["12. منسّق الحملات (افتراضي 12.1)"]
  Root --> M1["1. مركز الحسابات (1.1–1.8)"]
  Root --> M2["2. البروكسيات (2.1)"]
  Root --> M3["3. التسخين (3.1–3.3)"]
  Root --> M4["4. الصحة والحماية (4.1–4.3)"]
  Root --> M5["5. السحب والاكتشاف (5.0–5.9)"]
  Root --> M6["6. مختبر الجمهور (6.1–6.4)"]
  Root --> M7["7. النمو والدعوة (7.0–7.9)"]
  Root --> M8["8. المراسلة (8.1–8.2)"]
  Root --> M9["9. النشر المجدول (9.1–9.2)"]
  Root --> M10["10. التفاعل (10.1)"]
  Root --> M11["11. الإنشاء والتحويل (11.1–11.3)"]
  Root --> M13["13. صندوق الوارد (13.1)"]
  Root --> M14["14. التحليلات (14.1–14.3)"]
  Root --> M15["15. المنصة والنظام (15.1–15.6)"]
  M5 -- "Handoff" --> M6
  M6 -- "stagedLeadIds" --> M7
  M6 -- "stagedLeadIds" --> M8
  M7 -- "DM Fallback" --> M8
```

### 16.2 دورة حياة حملة النمو والإضافة والتدوير

```mermaid
flowchart TD
  A["إطلاق حملة (7.1)"] --> B{"معاينة Dry-Run؟"}
  B -- "نعم" --> C["حساب computeEffectiveDailyCap وعرض التوقعات"]
  B -- "لا" --> D["إنشاء مهمة في tasks + نقطة استئناف campaign_checkpoints"]
  D --> E["حلقة campaignRunner.ts"]
  E --> F{"Kill-Switch أو effectiveWindow مرفوض؟"}
  F -- "نعم" --> G["تعليق / scheduled_sleep"]
  F -- "لا" --> H{"عدد الحسابات النشطة >= 4؟"}
  H -- "نعم" --> I["تفعيل Duty Cycle 30%"]
  H -- "لا" --> J["تجاوز Duty Cycle مع تحذير"]
  I & J --> K["حجز account_busy_lock"]
  K --> L["تنفيذ الدعوة (مهلة 30 ثانية)"]
  L --> M{"النتيجة؟"}
  M -- "نجاح" --> N["تسجيل outcome + checkpoint + SSE"]
  M -- "UserPrivacyRestrictedError" --> O["inDmFallbackQueue = true + scope='adder_only'"]
  M -- "FloodWaitError" --> P["مؤقت FloodWait + adaptiveDelayMultiplier +30%"]
  M -- "PeerFloodError" --> Q["حجر صحي 72 ساعة"]
  M -- "Timeout 30s" --> R["outcome='deferred' + latency_timeout"]
  N & O & P & Q & R --> S["فك account_busy_lock + تأخير sampleTimingDelayMs"]
  S --> E
```

### 16.3 تدفق تسجيل الدخول والصلاحيات (RBAC)

```mermaid
sequenceDiagram
  participant U as المستخدم (المتصفح)
  participant C as apiClient.ts
  participant S as Express (/api)
  participant P as platformRepo + platformAuth
  participant DB as SQLite (omni_suite.db)

  U->>C: فتح التطبيق / طلب API
  C->>S: GET /api/state (+ X-Workspace-Id, Bearer إن وجد)
  S->>P: resolveOperatorContext()
  alt requireAuth=true وبدون جلسة
    S-->>C: 401 { authRequired: true }
    C-->>U: فتح OperatorAuthModal
    U->>S: POST /api/platform/auth/login (email, password, totpCode)
    S->>P: verifyPasswordScrypt + verifyTotpCode
    P->>DB: حفظ sha256(token) في platform_sessions
    S-->>C: 200 { token, activeWorkspaceId }
    C-->>U: حفظ التوكن بالذاكرة وإعادة تحميل الحالة
  else مسار حساس (تصدير/حذف/2FA/استعادة)
    S->>P: enforceSensitivePermission()
    P->>DB: تسجيل allow/deny في سلسلة SHA-256 (rbac_audit_events)
    alt مرفوض
      S-->>U: 403 + توجيه لطلب موافقة (15.4)
    end
  else مسموح
    S->>DB: تنفيذ داخل AsyncLocalStorage workspaceScope
    S-->>U: 200 JSON + بث SSE عند التغيير
  end
```

### 16.4 انتقال البيانات بين الواجهة والخلفية وقاعدة البيانات

```mermaid
flowchart LR
  UI["نموذج / زر في الواجهة"] -->|apiFetch| API["Express Route Handler"]
  API -->|Validation| LOGIC["src/engine/*.ts (Pure Logic)"]
  LOGIC --> SVC["server/*Service.ts / Runner"]
  SVC --> REPO["server/db/*Repo.ts"]
  REPO --> SQLITE[("data/omni_suite.db (WAL)")]
  SQLITE -->|notifyStateChanged / emitSseEvent| SSE["GET /api/events"]
  SSE -->|EventSource| APP["src/App.tsx refreshState()"]
  APP --> UI
```

---

## 17. سجل اكتمال الفحص والتوثيق والفجوات المعروفة

### 17.1 تغطية الوحدات والشاشات (15 وحدة رئيسية / 60 قسماً فرعياً)

| الوحدة | الأقسام المكتشفة | تم فحصها | تم توثيقها | الملاحظات |
| --- | --- | --- | --- | --- |
| 1. مركز الحسابات (`accounts_hub`) | 8 (1.1–1.8) | نعم | نعم | شامل حزمة الـ100 بصمة رائدة، Janitor، 2FA، QR |
| 2. البروكسيات والشبكة (`proxies_hub`) | 1 (2.1) | نعم | نعم | شامل `ProxyPoolCheckerPanel` و`ProxyHubExtensionsPanel` |
| 3. مختبر الجاهزية والتسخين (`warmer`) | 3 (3.1–3.3) | نعم | نعم | شامل الخطط التدريجية والـMesh Chat |
| 4. الصحة والحماية (`health_protection`) | 3 (4.1–4.3) | نعم | نعم | **ملاحظة:** `blacklist` و`suppression_entries` ما زالا جدولين متزامنين غير مدمجين فيزيائياً |
| 5. محرك السحب والاكتشاف (`scraper`) | 10 (5.0–5.9) | نعم | نعم | شامل الـ13 وضعاً و`cleaner-exports`؛ توجد فجوتان تفصيليتان في 5.1 (معاينة عدادات التفاعلات وجدول فحص الروابط المسبق) |
| 6. مختبر البيانات والجمهور (`audience`) | 4 (6.1–6.4) | نعم | نعم | شامل الفلاتر الـ12 وخط التنظيف وAI وفاحص الهواتف |
| 7. النمو والدعوة والإضافة (`adder`) | 10 (7.0–7.9) | نعم | نعم | شامل التدوير E1–E11 و`LiveCampaignMonitor` مع توثيق الفجوات التفصيلية |
| 8. حملات المراسلة (`messaging`) | 2 (8.1–8.2) | نعم | نعم | شامل Spintax ومتابعة متعددة الخطوات |
| 9. النشر المجدول (`publishing`) | 2 (9.1–9.2) | نعم | نعم | شامل تبويبي المنشورات وساعات العمل + المعيد/المعترض |
| 10. التفاعل والاستطلاعات (`engagement`) | 1 (10.1) | نعم | نعم | يتطلب جلسة تيليغرام حية للتجربة الفعلية |
| 11. أدوات الإنشاء والتحويل (`creation_tools`) | 3 (11.1–11.3) | نعم | نعم | الاستنساخ، المحول، منشئ الدفعات |
| 12. منسّق الحملات (`campaign_orchestrator`) | 3 (12.1–12.3) | نعم | نعم | شامل سلاسل العمل والتنبيهات |
| 13. صندوق الوارد الموحد (`inbox`) | 1 (13.1) | نعم | نعم | شامل CRM Pipeline وAI Reply |
| 14. التحليلات والتقارير (`analytics`) | 3 (14.1–14.3) | نعم | نعم | شامل ROI وتصدير CSV |
| 15. إدارة المنصة (`platform`) | 6 (15.1–15.6) | نعم | نعم | شامل مساحات العمل، RBAC، TOTP، الموافقات، Webhooks، النسخ الاحتياطي |

### 17.2 العناصر التي تم فحصها على مستوى البنية التحتية والبيانات

| الفئة | العدد المكتشف | تم فحصه | تم توثيقه | نسبة التغطية |
| --- | --- | --- | --- | --- |
| الوحدات الرئيسية | 15 | 15 | 15 | 100% |
| الشاشات/الأقسام الفرعية | 60 | 60 | 60 | 100% (تغطية وصفية وربط برمجي) |
| نقاط API (Express) | 373 | 373 (استخراج آلي كامل من الكود) | 373 (جدول كامل بسطر وطريقة ومسار ومصادقة) | 100% |
| جداول SQLite | 78 | 78 (استخراج آلي عبر `PRAGMA`) | 78 (952 عموداً بكامل الأنواع والمفاتيح والافتراضيات) | 100% |
| محركات المنطق النقي (`src/engine/*.ts`) | 8 | 8 | 8 (أهم المعادلات والقواعد) | 100% |
| اختبارات الوحدة (`src/engine/*.test.ts`) | 10 ملفات (84 اختباراً) | 84 | نتائج التحقق (84/84 passed) | 100% |
| ملفات الخدمات الخلفية (`server/*.ts`) | 10 | 10 | 10 | 100% |

### 17.3 العناصر التي تعذر التحقق منها عملياً والفجوات المعروفة (شفافية كاملة)

1. **العمليات الحية أمام خوادم تيليغرام (`MTProto` / `Bot API`):** قاعدة البيانات الحالية لا تحتوي حسابات تيليغرام أو توكنات بوت متصلة (`accounts: 0 rows`)؛ لذا تم التحقق من هذه الوظائف **بالفحص الساكن للكود والاختبارات الآلية** وليس بإرسال طلبات حقيقية إلى تيليغرام.
2. **مزودو SMS والكابتشا وGemini API الخارجيون:** يتطلب التحقق من استجاباتهم الحية مفاتيح API مهيأة في متغيرات البيئة (`GEMINI_API_KEY`, مفاتيح SMS/Captcha).
3. **الفجوات الوظيفية الفرعية المرصودة في الكود الحالي:**
   - **قرار القائمة السوداء الموحدة فيزيائياً:** لا يزال الجدولان `blacklist` و`suppression_entries` منفصلين ومتزامنين.
   - **معادلة وزن الحساب الخمسية (D5/D6):** `selectNextWorkerAccount` لا تزال تستخدم الصيغة البسيطة `trustScore * 2 + headroom` دون أوزان `30/25/20/15/10` الكاملة.
   - **التدوير (`RotationControlPanel` و`campaignRunner.ts`):** لم يُربط `meta.queue_order` فعلياً بترتيب الاختيار داخل `campaignRunner.ts`؛ ولم تُضف أزرار «خلط»، «إيقاف X دقيقة» لكل صف، معاينة الهستوجرام، و3 أزرار تصفير متخصصة. كما أن مهلة `30s` ثابتة وليست قابلة للتخصيص من الواجهة، وإجراء `reintegrate` لا يصفر `flood_wait_until` صراحةً.
   - **معالج السحب (`5.1`):** لا يعرض عدادات التفاعل لكل رمز قبل السحب، ولا جدول فحص الروابط المسبق مع زر إزالة غير الصالحة.
   - **المراقبة الحية (`7.1`):** أزرار `+30%/-30%` الفورية، تعديل الحدود أثناء التشغيل، شاشة استراحة الموجات مع «تخطي»، وتبويب مستقل لاستئناف/حذف `campaign_checkpoints` غير مكتملة بالكامل.
   - **استعادة كلمة المرور للمشغلين:** غير منفذة (إعادة التعيين إدارية فقط).
   - **تغطية التوثيق التفصيلي لكل زر فردي في الملفات الضخمة:** بينما تم فحص وتوثيق جميع الـ 60 شاشة وجميع الـ 373 نقطة API وجميع الـ 78 جدولاً، لم يتم سرد كل حقل HTML فرعي في بعض المكونات الكبيرة جداً (مثل `AccountsTableExplorer.tsx` ذي 1,985 سطراً و`AccountSecurityCheckerPanel.tsx` ذي 1,568 سطراً) عنصراً بعنصر كقائمة حقل-بحقل، لذا فإن **مستوى التوثيق التفصيلي لكل زر فرعي داخل تلك اللوحات الضخمة يُقدَّر بـ ~85%** مقابل **100%** لجرد الشاشات والـ API والجداول.

---

*نهاية الوثيقة المرجعية `COMPLETE_SYSTEM_DOCUMENTATION.md`.*
