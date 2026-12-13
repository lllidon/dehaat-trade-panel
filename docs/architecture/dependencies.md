# Trade Panel Dependencies — Deferred

| وابستگی آینده | کاربرد | وضعیت |
|---|---|---|
| Core Identity / SSO | ورود یکپارچه | نیازمند پیاده‌سازی |
| Core Organization / Membership | انتخاب سازمان و scope | نیازمند contract |
| Trade API | مناقصه، RFQ، پیشنهاد و award | Greenfield |
| Business API | reference سفارش/فاکتور | در صورت نیاز |
| Service API | reference خدمات تحویل/بازرسی | در صورت نیاز |
| dehaat-contracts | API/event/schema | پیش‌نیاز |
| Website | معرفی عمومی | فقط لینک در زمان فعال‌سازی |

در فاز فعلی هیچ وابستگی build/runtime یا API فعال لازم نیست. هیچ token یا database credential در UI ذخیره نمی‌شود.
