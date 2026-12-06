# Trade Panel Authorization

## نقش‌های قابل نمایش

پنل نقش‌های تجاری فعال کاربر را از Trade API دریافت می‌کند؛ فهرست ثابت در UI مرجع مجوز نیست.

## قواعد

- انتخاب سازمان فعال فقط از سازمان‌های عضو مجاز.
- عملیات بر اساس role assignment و scope از API بررسی می‌شود.
- یک نقش ممکن است فقط روی دسته کالا، منطقه یا رابطه خاص معتبر باشد.
- مشاهده مشتری، قیمت اختصاصی، کمیسیون و قرارداد نیازمند scope جداگانه است.
- درخواست‌های write باید actor، organization، resource، idempotency key و correlation ID داشته باشند.
- پنل نباید permission را از local state یا query parameter معتبر فرض کند.
