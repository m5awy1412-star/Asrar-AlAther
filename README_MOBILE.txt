
Asrar AlAther - GitHub-ready Package (Build + Sign)
==================================================

الملفات في الحزمة:
- www/index.html   (محتوى التطبيق)
- config.xml
- .github/workflows/build-and-sign.yml  (بناء وتوقيع APK تلقائياً)

قبل رفع المشروع إلى GitHub:
1) أنشئ ملف keystore على جهازك (أو استخدم Termux أو موقع توليد keystore).
   مثال للأمر (على كمبيوتر): 
     keytool -genkey -v -keystore m5awy_allil.keystore -alias m5awy -keyalg RSA -keysize 2048 -validity 10000

2) حول ملف keystore إلى Base64 (من الجوال يمكنك استخدام موقع: https://base64.guru/converter/encode/file )
   ثم انسخ النص الناتج بالكامل.

3) اذهب إلى مستودع GitHub الذي ستنشئه (Settings → Secrets and variables → Actions):
   أضف الأسرار التالية (القيم هي التي قمت بتوليدها):
   - KEYSTORE_FILE_BASE64  : (الصق النص Base64 هنا)
   - KEY_ALIAS              : m5awy
   - KEYSTORE_PASSWORD      : (كلمة مرور keystore، مثلاً Romoz1412)
   - KEY_PASSWORD           : (كلمة مرور المفتاح، عادةً نفس كلمة المرور)

4) ادفع (push) الملفات إلى الفرع main أو master في GitHub. بعد ذلك اذهب إلى صفحة Actions.
   شغّل الـ workflow يدوياً أو انتظر الـ push ليبدأ البناء.
   بعد اكتمال الـ workflow، ستجد artifact باسم: app-signed-apk.
   حمّله وثبّته على جوالك.

ملاحظة أمان:
- لا تُشارك أسرارك (مثل كلمة المرور) في مكان عام. استخدم Secrets في GitHub كما هو مُوضّح.
- الـ APK الناتج هنا يكون موقّعاً ويمكن تثبيته على الأجهزة. إذا أردت رفعه لمتجر Google Play ستحتاج إجراءات إضافية لتوقيع الإصدار النهائي.
