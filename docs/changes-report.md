# گزارش جامع تغییرات و ماژولارسازی پروژه (StoreMesh)

این سند خلاصه کامل تغییراتی است که نسبت به شاخه پایه (`main` در کامیت `f6c220a`) روی شاخه‌های این مخزن انجام شده است.

---

## ۱. نقشه شاخه‌ها در مخزن

| شاخه | توضیح | وضعیت |
|---|---|---|
| `main` | نسخه پایه اصلی (Upstream Baseline) | دست‌نخورده |
| `feat/ui-modularization` | نسخه ماژولارشده با UI کلاسیک (`packages/ui-core`) + ۱۲ فیچر عملیاتی + فیکس سشن | فعال و آماده اجرا |
| `feat/react-production-ui` | تمام قابلیت‌های `feat/ui-modularization` + **UI تولیدی React/TypeScript منطبق با فیگما** در `apps/react-clients/` + دکمه بازگشت مرحله‌ای ترمینال | فعال و آماده اجرا |

---

## ۲. خلاصه ۱۲ فیچر عملیاتی اضافه‌شده (Step 1 تا Step 6 + تکمیلی)

این فیچرها در لایه بک‌اند (`apps/site-server/src/domain.js`, `server.js`, `auth.js`, `postgres-repository.js`), قراردادها (`packages/contracts/openapi/storemesh.yaml`), مایگریشن‌های SQL (`081`–`083`) و کلاینت‌ها پیاده‌سازی شده‌اند:

1. **پشتیبانی چندباسکوله هم‌زمان (`scale-selector` / `scaleId`):** اتصال به چند باسکول فعال و ثبت شناسه باسکول روی اندازه‌گیری‌ها و `containerId` (کامیت `f8ad532`).
2. **ردیف‌های داینامیک وزن و گرید مورد انتظار در تحویل (`expectedGradeWeights`):** تعریف چند گرید و وزن مورد انتظار در شروع تحویل به جای تعداد کانتینر (کامیت `f8ad532`, مایگریشن `081`).
3. **ویرایش خطی سبدها (بدون `prompt`/`confirm`) و کانتینر اصلی ثابت (`rootBatchCode` / `stageCode`):** ویرایش سبد پیش از تأیید، ردیابی مسیر کانتینرها در `containerTrail` و حفظ کد ریشه و مرحله روی بچ‌ها (کامیت‌های `f8ad532` و `4006a47`, مایگریشن `081`).
4. **بخش‌بندی گرید و جابه‌جایی شستشو (`WASH` swap):** مدیریت سرنوشت گریدها و قوانین مرحله شستشو در جریان عملیات (کامیت `f8ad532`).
5. **دریافت تک‌سبدی (`per-basket`), سیاست ویرایش پس از تأیید (`postConfirmEdit`) و گزارش تحقق تأمین‌کننده:** امکان ویرایش با دلیل و حسابرسی پس از تأیید تحویل + مسیرهای گزارش تحقق تأمین‌کننده (`supplier-fulfillment`) (کامیت `4006a47`, مایگریشن `082`).
6. **هشدار کمبود وزن بحرانی (Critical Shortage Alerts):** ثبت و نمایش هشدار اختلاف وزن تحویلی با وزن مورد انتظار (کامیت `4006a47`, مایگریشن `082`).
7. **بازنویسی استثنایی بچ و سیاست قابل تنظیم سرپرست (`SUPERVISOR`):** ثبت `exceptionalOverrides` روی بچ با دلیل اجباری و نقش `SUPERVISOR` و گزارش `/api/reports/exceptional-overrides` (کامیت `bb9816b`, مایگریشن `083`).
8. **پنجره‌های مودال و انتخابگر جستجوپذیر (`ui-core-dialog`, `ui-core-select`):** حذف کامل دیالوگ‌های بومی مرورگر (`alert`/`confirm`/`prompt`) و جستجوی زنده تأمین‌کنندگان، محصولات و گریدها (کامیت `bb9816b`).
9. **نوار سخت‌افزار زنده و اتصال کامل `PDA` به `ui-core`:** نمایش وضعیت زنده اسکنر، باسکول و چاپگر و یکپارچه‌سازی احراز هویت، تغییر رمز، زون‌ها و انتقال داخلی در `apps/pda` (کامیت‌های `f43805b` و `24f0116`).
10. **شروع روند اولویت با اسکن و حفظ کد سبد در بازگشت (`priority scan` & `restoreLastScan`):** اسکن مستقیم کد برای شروع فوری کار اولویت‌دار و نگه‌داری آخرین اسکن معتبر هنگام بازگشت به مرحله قبل (کامیت `ae485eb`).
11. **تغییرات حسابرسی و ایمنی توزیع (`nonBlocking`, `lastActivityAt` در `RESUME`):** رعایت پرچم `nonBlocking` در `assertShipmentItemEligible` (`f0a87d9`) و به‌روزرسانی `lastActivityAt` هنگام ازسرگیری سشن معلق (`cabb411`) برای جلوگیری از خطای `409 Session is not active`.
12. **خودکارسازی اجرا روی سیستم همکاران (`launcher.mjs` & `seed` scripts):** پشتیبانی از پورت‌های جایگزین در ویندوز، تزریق تنظیمات `CORS` داینامیک، نصب خودکار وابستگی‌های بک‌اند (`apps/site-server`, `apps/cloud`) و امن‌سازی اجرای اختیاری پروتوتایپ (کامیت‌های `30211ed` و `a4863fa`).

### مایگریشن‌های جدید PostgreSQL (بزرگ‌تر از `080`)
- `apps/site-server/migrations/081_step2_delivery_expected_and_batch_trail.sql`
- `apps/site-server/migrations/082_step3_post_confirm_edit_and_critical_shortage.sql`
- `apps/site-server/migrations/083_step4_exceptional_overrides_and_supervisor.sql`

---

## ۳. گزارش ماژولارسازی (`packages/ui-core/` و کلاینت‌ها)

### قبل از ماژولارسازی (`main`)
- توابع فرمت‌دهی، کلاینت HTTP و کلید `Idempotency-Key`، مدیریت تاریخچه ناوبری، فیلتر اسکنر، منطق دیالوگ و ساختارهای سخت‌افزار به‌صورت تکراری و پراکنده در فایل‌های تک‌فایلی بزرگ داخل `apps/web/app.js`، `apps/terminal/terminal-ui.js` و `apps/pda/app.js` نوشته شده بودند.
- در `apps/figma-make-ui` فایل‌های تک‌فایلی بزرگ (`imports/index.tsx`, `public/WebApp.txt`, `WebApp.baseline.txt`) وجود داشت.

### بعد از ماژولارسازی (`feat/ui-modularization`)
- **پکیج مشترک `packages/ui-core/`** ایجاد شد شامل ماژول‌های مستقل و تست‌پذیر:
  - `http.js` (فراخوانی API، تولید UUID ایمن، مدیریت خطا و `Idempotency-Key`)
  - `format.js` (فرمت ۳ رقم اعشار کیلوگرم، ساعت تهران، `esc()` ضد XSS، بومی‌سازی نقش‌ها)
  - `nav-history.js` (تاریخچه بازگشت مرحله‌ای بدون از دست رفتن پیش‌نویس)
  - `terminal-shell.js` (پوسته یکپارچه ماژول‌های ترمینال، دکمه بازگشت و خروج)
  - `dialog.js` (مودال‌های غیربومی و حسابرسی‌شده)
  - `entity-select.js` (انتخابگر جستجوپذیر موجودیت‌ها)
  - `dynamic-rows.js` (مدیریت ردیف‌های داینامیک تحویل)
  - `scale-selector.js` (انتخاب باسکول فعال و نگاشت ایستگاه)
  - `scanner-capture.js` (اعتبارسنجی اسکن سخت‌افزاری و `restoreLastScan`)
  - `operations.js` و `workflows.js` (بازنویسی استثنایی، ویرایش پس از تأیید، قوانین QC، چاپ مجدد و انتقال داخلی)
  - `widgets.js` و `tokens.css` (کارت‌های KPI، نوار سخت‌افزار، جدول لجر و توکن‌های طراحی)
- **اسکریپت همگام‌سازی `scripts/sync-ui-core.mjs`:** کپی یکسان ماژول‌ها به `apps/web/`، `apps/terminal/src/` و `apps/pda/` و بررسی تطابق با `--check`.
- **تمیزکاری `apps/figma-make-ui/`:** استخراج کامپوننت‌های مشترک `PrototypeUI.tsx`، `ScaleConsole.tsx` و `ProductionSubflows.tsx` و حذف فایل‌های اضافه و تکراری بزرگ.

---

## ۴. تفاوت اختصاصی در شاخه `feat/react-production-ui`

در شاخه دیگر مخزن (`feat/react-production-ui`) علاوه بر تمام موارد بالا، نسخه تولیدی React برای هر سه کلاینت در مسیر `apps/react-clients/` پیاده‌سازی شده است:
- **تطابق ۱:۱ با طراحی فیگما (۱۳ ایستگاه کامل ترمینال، ۲۱ صفحه پنل وب، و ۷ تب PDA با صف آفلاین)** بدون شبیه‌سازی `localStorage`.
- **خروج خودکار روی خطای `401` یا انقضای JWT** و **ازسرگیری خودکار سشن معلق (`SUSPENDED`)** در `src/core/auth.tsx`.
- **دکمه `→ بازگشت` مرحله‌ای در هدر ترمینال** (`TerminalApp.tsx` و `ReceivingStation.tsx`) که به جای `history.back()` مرورگر، به مرحله عملیاتی قبلی برمی‌گردد.
- **بیلد خودکار `apps/react-clients/dist/{web,terminal,pda}`** در اولین اجرای `launcher.mjs` روی سیستم همکاران.
