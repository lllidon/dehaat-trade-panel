# Trade Panel Permissions — Future

مجوزها صرفاً نمونه‌های هدف هستند و در فاز فعلی قابل استفاده نیستند.

- trade.workspace.access
- trade.requirement.create / trade.requirement.read
- trade.tender.create / trade.tender.manage
- trade.bid.submit / trade.bid.read
- trade.bid.evaluate
- trade.award.decide
- trade.contract.manage
- trade.supplier.qualify
- trade.audit.read

## قواعد

- مجوز در Trade API enforce می‌شود.
- سازمان و scope فعال از Core Identity/Membership می‌آیند.
- پیشنهاد رقبا محرمانه است و فقط برای ارزیاب مجاز قابل مشاهده است.
- پنل هرگز مجوز را از نام نقش یا شناسه ارسالی مرورگر استنتاج نمی‌کند.
- فعال‌سازی نیازمند permission review و تست tenant isolation است.
