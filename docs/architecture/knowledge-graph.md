# Trade Panel Knowledge Graph — Future UI

~~~mermaid
flowchart TD
  USER[عضو دارای هویت مرکزی]
  USER --> SSO[Core SSO در آینده]
  SSO --> ORG[سازمان و نقش مجاز]
  ORG --> DASH[Trade Workspace]
  DASH --> NEED[نیاز خرید]
  NEED --> TENDER[Tender / RFQ]
  DASH --> BIDS[پیشنهادهای تأمین]
  BIDS --> EVAL[مقایسه قابل توضیح]
  EVAL --> AWARD[نتیجه واگذاری]
  AWARD --> CONTRACT[قرارداد تأمین]
  CONTRACT --> ORDER[Reference سفارش در Business]
  CONTRACT --> SERVICE[Reference عملیات در Service]
~~~

## قواعد نمایش

- این نمودار target future است؛ UI فعلی وجود ندارد.
- داده پیشنهاد رقبا فقط در scope مجاز و طبق محرمانگی نمایش داده می‌شود.
- پنل وضعیت فاکتور، پرداخت، موجودی یا تحویل را حدس نمی‌زند؛ سرویس مالک مرجع است.
- SSO و capabilityها باید قبل از فعال‌سازی آماده و تست شوند.
