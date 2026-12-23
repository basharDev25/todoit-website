موقع To Do It — تعليمات النشر على GitHub Pages

1) أنشئ مستودعاً عاماً (Public) على GitHub باسم todoit-website.
2) ارفع ملف index.html إلى المجلد الرئيسي (Root) للمستودع.
3) افتح Settings ثم Pages.
4) ضمن Build and deployment اختر Deploy from a branch.
5) اختر Branch: main و Folder: /(root)، ثم Save.
6) انتظر حتى يظهر رابط الموقع في صفحة Pages.

ربط زر التحميل:
- ارفع نسخة APK الموقعة Release إلى GitHub Releases في مستودع التطبيق.
- انسخ رابط تنزيل ملف APK المباشر من Release.
- افتح index.html وابحث عن:
  const APK_DOWNLOAD_URL = "";
- ضع الرابط بين علامتي الاقتباس، ثم احفظ وارفع التعديل إلى GitHub.

مهم:
- لا ترفع keystore أو key.properties أو كلمات المرور إلى GitHub.
- لا تستخدم APK من نوع Debug للنشر العام.
- قبل مشاركة الموقع، اختبر رابط التحميل على هاتف Android.
