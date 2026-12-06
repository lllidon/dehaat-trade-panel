# Trade Panel Dependencies

## وابستگی‌ها

| سرویس | نیاز |
|---|---|
| dehaat-trade API | ضروری؛ تمام عملیات Trade |
| dehaat-core Identity | ورود و عضویت |
| dehaat-core Organization | سازمان فعال و مجوز پایه |
| dehaat-core Catalog | جستجوی محصول مرجع |
| dehaat-contracts | API/event schemas |
| Notification API | اختیاری |
| Analytics API | اختیاری و فقط داده مجاز |

## نیازمندی‌های فنی

- client API type-safe بر پایه قرارداد نسخه‌بندی‌شده.
- پشتیبانی از چند سازمان/چند نقش با انتخاب workspace فعال.
- تمام داده‌ها با scope سازمان و role دریافت شوند.
- loading/empty/error states برای عملیات شبکه تجاری.
- فرم‌های حساس دارای validation، idempotency و feedback واقعی API باشند.
- فارسی، RTL، responsive و دسترس‌پذیر.
- تاریخ و زمان نمایشی با timezone و تقویم مشخص.
- پنل به دیتابیس یا مدل داخلی هیچ backend وصل نمی‌شود.

## ممنوعیت‌ها

- فراخوانی مستقیم Business DB/Core DB.
- نگهداری قواعد محاسبه کمیسیون در client.
- اتکا به hidden menu برای امنیت.
- استفاده از شناسه سازمان/شریک بدون اعتبارسنجی API.
