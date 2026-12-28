# Persian Calendar for Confluence Data Center — Releases

مخزن عمومی انتشار و دانلود فایل‌های نصب افزونه **تقویم شمسی کانفلونس (Persian Calendar for Confluence Data Center)** محصول [DesktopCenter.ir](https://desktopcenter.ir/).

## آخرین نسخه: `v0.2.11`

فایل متناسب با نسخه Confluence Data Center خود را از بخش [Releases](https://github.com/Hossein558/confluence-persian-calendar-releases/releases/tag/v0.2.11) دانلود و از مسیر **Manage apps → Upload app** نصب کنید:

| نسخه کانفلونس | نام فایل | لینک دانلود مستقیم | SHA-256 |
|---|---|---|---|
| **Confluence Data Center 10.x** | `persian-calendar-0.2.11-confluence10.jar` | [دانلود نسخه ۱۰](https://github.com/Hossein558/confluence-persian-calendar-releases/releases/download/v0.2.11/persian-calendar-0.2.11-confluence10.jar) | `E89ECF55C88B9B9388ED5B368A231795D51247DA43634CCCCD066155AE59331A` |
| **Confluence Data Center 9.2.x** | `persian-calendar-0.2.11-confluence9.jar` | [دانلود نسخه ۹.۲](https://github.com/Hossein558/confluence-persian-calendar-releases/releases/download/v0.2.11/persian-calendar-0.2.11-confluence9.jar) | `F87632756A2147BCCFA8BBC93F6BD14CDAAB10C504A3D690238DB5E1C38BD644` |

## امکانات و بخش‌های پشتیبانی‌شده در `v0.2.11`

- **داشبورد:** `All updates`، `Popular` (زمان‌های نسبی) و `Recently worked on` (برچسب‌های `امروز` / `دیروز` و دوره‌های زمانی)
- **ویرایشگر (TinyMCE):** باز شدن انتخاب‌گر تاریخ شمسی با تایپ `//` و درج لوژینج تاریخ شمسی
- **مشاهده صفحه و کامنت‌ها:** تاریخ هدر صفحه، لوژینج تاریخ شمسی با ایزوله‌سازی صحیح BiDi، و تاریخ نسبی/کامل کامنت‌ها (`<span class="comment-date">`)
- **تاریخچه و اطلاعات صفحه:** `Page History` (با حفظ دست‌نخورده ستون شماره نسخه مثل `CURRENT (v. 1)`) و `Page Information` (`Author`، `Last Changed by` و `Recent Changes`)
- **Analytics:** فیلدهای بازه تاریخ شمسی، انتخاب‌گر تاریخ شمسی و محور افقی فارسی نمودار
- **Team Calendars:** عنوان ماه شمسی (`آذر / دی ۱۴۰۵`)، نام روزهای هفته به فارسی، شماره روزهای شمسی (شامل `۱ دی` در ابتدای هر ماه شمسی) و به‌روزرسانی پویا هنگام تغییر ماه — **بدون تغییر در `data-date` میلادی ذخیره‌شده**
- **مدیریت لایسنس:** صفحه اختصاصی `/plugins/servlet/persian-calendar/license` (برای دریافت لایسنس به [DesktopCenter.ir](https://desktopcenter.ir/) مراجعه کنید)

## سازگاری فنی

- **`persian-calendar-0.2.11-confluence10.jar`:** سازگار با Confluence Data Center **10.x** (Jakarta EE 10 / `jakarta.servlet` 6 / `jakarta.ws.rs` 3.1)
- **`persian-calendar-0.2.11-confluence9.jar`:** سازگار با Confluence Data Center **9.2.x** (Platform 7 / Tomcat 9 / `javax.servlet` 4 / `javax.ws.rs` 2.1 + پیکربندی صریح Spring/OSGi)

> **نکته:** تاریخ‌های ذخیره‌شده در دیتابیس، APIهای داخلی، CQL، ISO-8601 و `data-date` بدون تغییر باقی می‌مانند؛ تبدیل تاریخ تنها در لایه نمایش و ورود داده انجام می‌شود.
