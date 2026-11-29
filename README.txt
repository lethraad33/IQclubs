# IQclubs Website

واجهة أولية لموقع IQclubs مرتبطة بمشروع Supabase المحدد.

## الملفات
- `index.html`: الموقع.

## النشر
يمكن رفع `index.html` إلى مستودع GitHub ثم ربط المستودع مع Vercel.

## إعدادات مهمة
- عنوان Supabase ومفتاح Publishable موجودان في الواجهة. المفتاح Publishable مصمم للاستخدام العام، ويجب أن تبقى سياسات RLS مفعلة.
- لا تضع أبداً `service_role` أو Secret API key في ملفات الواجهة.
- تسجيل الدخول عبر Google يحتاج أن يكون Google Provider مفعلاً في Supabase.
- بعد أول تسجيل دخول، يجب تعيين حساب المدير من SQL Editor باستخدام بريد الحساب محلياً داخل لوحة Supabase، دون مشاركة البريد أو الأسرار في المحادثة.
- تأكد من أن Redirect URLs تشمل عنوان النشر النهائي قبل اختبار OAuth على Vercel.
