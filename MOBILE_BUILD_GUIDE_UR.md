# KMS APK — موبائل سے Cloud Build

1. Chrome میں GitHub کھولیں اور اپنا اکاؤنٹ بنائیں/لاگ اِن کریں۔
2. ایک نیا **Private repository** بنائیں، مثلاً `kamran-medical-store`۔
3. ZIP کو فون میں Extract کریں۔
4. GitHub repository میں **Add file → Upload files** سے پروجیکٹ کے تمام فولڈرز اور فائلیں اپ لوڈ کریں۔ پوشیدہ `.github` فولڈر بھی لازماً شامل کریں۔ اگر موبائل براؤزر پوشیدہ فولڈر نہیں دکھاتا تو GitHub میں `.github/workflows/build-apk.yml` راستہ بنا کر اس فائل کا مواد الگ سے شامل کریں۔
5. **Commit changes** دبائیں۔
6. Repository کے **Actions** ٹیب میں `Build KMS Android APK` منتخب کریں۔
7. **Run workflow** دبائیں اور build مکمل ہونے دیں۔
8. کامیاب run کھولیں، نیچے **Artifacts** میں `Kamran-Medical-Store-APK` ڈاؤن لوڈ کریں۔
9. ZIP artifact کو Extract کریں، `app-debug.apk` کھولیں اور Android کی اجازت کے بعد انسٹال کریں۔

## نوٹ
- یہ workflow صرف debug/test APK بناتا ہے، Play Store release نہیں۔
- اس سورس میں موجودہ وقت میں ابتدائی ڈیش بورڈ، مقامی Room ڈیٹابیس کی بنیاد اور کچھ ابتدائی صفحات ہیں؛ مکمل سیلز/پرچیز/پرنٹنگ/رپورٹس کا عملی نظام ابھی مکمل نہیں۔
- APK بنانے سے ایپ کے نامکمل فیچرز خود بخود مکمل نہیں ہوں گے۔
- اپنے GitHub repository کو Private رکھیں؛ کاروباری ڈیٹا ابھی اس ایپ میں داخل نہ کریں جب تک مکمل نظام کی جانچ نہ ہو۔
