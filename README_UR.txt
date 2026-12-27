KMS Android Project — Infinix Hot 60 Pro
========================================

یہ ایک آف لائن Android Studio پروجیکٹ ہے، تیار شدہ APK نہیں۔

APK بنانے کا طریقہ:
1) کمپیوٹر پر Android Studio انسٹال کریں۔
2) ZIP فائل Extract کریں۔
3) Android Studio میں Open منتخب کریں اور KMS_Android_Project فولڈر کھولیں۔
4) Gradle Sync مکمل ہونے دیں۔ پہلی مرتبہ انٹرنیٹ درکار ہوگا تاکہ Android Gradle Plugin اور SDK ڈاؤن لوڈ ہو سکیں۔
5) Android SDK Platform 35 انسٹال کریں (SDK Manager سے)۔
6) Build > Build Bundle(s) / APK(s) > Build APK(s) منتخب کریں۔
7) APK عموماً app/build/outputs/apk/debug/app-debug.apk میں ملے گی۔
8) APK موبائل میں منتقل کریں اور انسٹال کریں۔ Android کی اجازت مانگنے پر صرف اپنے بنائے ہوئے APK کے لیے Install unknown apps کی اجازت دیں۔

آف لائن استعمال:
- ایپ کا مرکزی ڈیٹا موبائل کے WebView local storage میں محفوظ ہوتا ہے۔
- انٹرنیٹ/اکاؤنٹ/کلاؤڈ کی ضرورت نہیں۔
- ایپ کا ڈیٹا صاف کرنے یا اَن انسٹال کرنے سے پہلے Backup سیکشن سے JSON بیک اپ نکالیں۔
- اسی ایپ میں JSON بیک اپ بحال کیا جا سکتا ہے۔

موجودہ ورژن کی حدود:
- یہ ابتدائی ورژن ہے؛ کاروباری استعمال سے پہلے فرضی ڈیٹا کے ساتھ ہر حساب، ایکسپائری، بل اور بیک اپ کی جانچ کریں۔
- خرید/فروخت کے لیے بنیادی اسٹاک اور بیچ منطق موجود ہے۔
- مکمل کمپنی لیجر، خودکار پارٹی بقایا، بارکوڈ اسکین، تفصیلی پرنٹ لے آؤٹ، متعدد ٹیکس/ڈسکاؤنٹ، Excel XLSX، اور ڈیٹا بیس کی مضبوط native encryption اگلے ورژن کے کام ہیں۔
- WebView local storage کا ڈیٹا Android ایپ کے اندر محفوظ ہے؛ باقاعدہ بیک اپ ضروری ہے۔

CLOUD BUILD (Windows 7 کے لیے آسان راستہ):
1) اس پروجیکٹ کو GitHub پر ایک نئے repository میں upload کریں۔
2) Repository کے Actions tab میں "Build KMS Android APK" workflow کھولیں۔
3) Run workflow دبائیں، پھر چلنے والی build مکمل ہونے دیں۔
4) کامیاب build کے بعد workflow run کے نیچے Artifacts میں KMS-debug-APK.zip ڈاؤن لوڈ کریں۔
5) ZIP کھول کر app-debug.apk موبائل میں منتقل کریں۔
یہ طریقہ APK کو GitHub کے cloud computer پر بناتا ہے، اس لیے آپ کے Windows 7 PC پر Android Studio درکار نہیں۔
