# Life OS — نسخة الصفحة الواحدة

## محتويات المشروع
- `index.html`: التطبيق كاملًا؛ HTML + CSS + JavaScript كلها داخل ملف واحد. لو عايز تعدّل شكل التطبيق أو وظائفه، عدّل هذا الملف فقط.
- `manifest.webmanifest`: بيانات تعريف تطبيق الويب المطلوبة للتثبيت كـ PWA.
- `sw.js`: Service Worker مطلوب للكاش والعمل دون اتصال واستقبال Web Push.
- `icons/`: أيقونات التطبيق.

**ملاحظة مهمة:** واجهة التطبيق وكل كودها في `index.html`، لكن لا يمكن وضع الـ manifest والـ Service Worker داخل HTML وحده مع الاحتفاظ بتثبيت PWA وPush Notifications على iPhone؛ المتصفح يتطلب ملفات مستقلة لهما.

## رفعه على GitHub Pages
1. أنشئ Repository جديدًا.
2. ارفع `index.html` و`manifest.webmanifest` و`sw.js` ومجلد `icons` إلى جذر الـ Repository.
3. افتح Settings → Pages.
4. اختر Deploy from a branch ثم `main` و`/ (root)` ثم Save.
5. افتح رابط GitHub Pages بعد نشره، وتأكد أنه HTTPS.

## تثبيته على iPhone
1. افتح رابط الموقع من Safari.
2. اضغط Share → Add to Home Screen.
3. فعّل Open as Web App إن ظهر الخيار، ثم Add.
4. افتح Life OS من الأيقونة.

## حفظ البيانات والتقييم
البيانات محفوظة محليًا على الجهاز والمتصفح باستخدام Local Storage. كل تاريخ له مهامه وتقييمه المستقل. استخدم زر تصدير البيانات لعمل نسخة احتياطية. لا توجد مزامنة سحابية في النسخة الحالية.

## الإشعارات
ملف `sw.js` يستقبل إشعار Push عند إرساله من خادم. طلب إذن الإشعارات وحده لا يجدول تنبيهات مستقبلية. يلزم Backend/Push provider مع مفاتيح VAPID وجدولة للإرسال. GitHub Pages لا يشغّل Backend أو Scheduler. لا تضع المفاتيح السرية في `index.html` أو أي ملف عام.
