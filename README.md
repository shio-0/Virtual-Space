# INFINITY OS 12
## رفع المشروع إلى GitHub Pages
1. فك ضغط `INFINITY-OS-12.zip`.
2. ارفع كل محتويات المجلد إلى جذر مستودع `Virtual-Space` مع الحفاظ على مجلد `store`.
3. تأكد أن `index.html` في الجذر، وليس داخل مجلد فرعي.
4. من GitHub: Settings → Pages → Deploy from a branch → main → /(root).
5. افتح https://shio-0.github.io/Virtual-Space/ ثم حدّث الصفحة.

## متجر الإنترنت
القائمة الافتراضية موجودة في `store/catalog.json`. لإضافة تطبيق، أضف كائناً إلى مصفوفة `apps`:
{
  "id":"my-app",
  "name":"My App",
  "icon":"✨",
  "category":"أدوات",
  "desc":"وصف مختصر",
  "url":"https://example.com",
  "version":"1.0",
  "publisher":"Publisher"
}
التثبيت في هذا الإصدار يسجل التطبيق داخل مكتبة INFINITY ويفتح موقعه الخارجي؛ لا ينزّل ملفات تنفيذية عشوائية. بيانات الملاحظات والمهام تحفظ محلياً في المتصفح. النسخ الاحتياطي يصدر ملف JSON.
