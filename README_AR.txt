Electrical Master - Android APK wrapper

هذا مشروع Android يغلّف الموقع المنشور في Vercel كتطبيق APK قابل للتثبيت.

رابط الموقع المضمّن:
https://electrical-master-vercel-1.vercel.app

لإنشاء APK عبر GitHub Actions:
1) أنشئ Repository جديد على GitHub.
2) ارفع جميع ملفات هذا المجلد إلى المستودع (بما فيها .github/workflows).
3) افتح تبويب Actions، وشغّل Build Android APK (أو انتظر تشغيله بعد push).
4) افتح نتيجة التشغيل الناجحة، ونزّل Artifact باسم Electrical-Master-APK.
5) فك ZIP الناتج، ثم ثبّت app-debug.apk على هاتف Android (قد يطلب السماح بالتثبيت من مصدر خارجي).

ملاحظة: هذا APK يحمّل محتوى الموقع من الإنترنت، لذلك يحتاج اتصال إنترنت. ليس تطبيقًا يعمل دون اتصال في هذه النسخة.
