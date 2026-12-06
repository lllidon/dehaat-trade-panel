# Trade Panel Knowledge Graph

~~~mermaid
flowchart TD
  USER[Authenticated Partner User]
  USER --> ORG[Active Organization]
  ORG --> ROLES[Trade Roles]
  ROLES --> DASH[Partner Dashboard]
  DASH --> REL[Relationships]
  DASH --> OFFERS[Offers]
  DASH --> OPP[Opportunities]
  OPP --> MATCH[Matches]
  DASH --> ATTR[Referrals / Attribution]
  ATTR --> COMM[Commission Status]
  DASH --> PERF[Performance]
  DASH --> NOTIF[Notifications]
  OFFERS --> CORE[Core Product Reference]
  MATCH --> ORDER[Order Reference]
  COMM --> FIN[Financial Posting Reference]
~~~

## قواعد نمایش

- پنل فقط داده‌ای را نمایش می‌دهد که Trade API برای سازمان فعال و نقش کاربر مجاز کرده است.
- داده مشتری، قیمت اختصاصی، حاشیه سود و قرارداد شریک دیگر قابل مشاهده نیست.
- وضعیت سفارش، کمیسیون و تسویه باید از سرویس مالک خوانده شود؛ UI وضعیت را حدس نمی‌زند.
- تغییرات مهم باید تاریخچه actor/time و نتیجه API داشته باشند.
- رابط پنل مالک محاسبه نهایی مبلغ یا تعیین فروشنده رسمی نیست.
