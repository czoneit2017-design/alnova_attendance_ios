# ALNOVA Attendance - iOS Flutter WebView

هذا المشروع تطبيق Flutter بسيط واحترافي يفتح نظام الدوام مباشرة داخل تطبيق iOS.

الرابط الحالي داخل التطبيق:

```text
https://alnova24.com/Multiattendance/login.php?company=jamtech&lang=en
```

اسم التطبيق:

```text
ALNOVA Attendance
```

## الملفات المهمة

- `lib/main.dart` كود التطبيق الأساسي.
- `pubspec.yaml` الحزم والإعدادات.
- `assets/images/alnova_logo.jpg` شعار التطبيق.
- `codemagic.yaml` ملف جاهز للبناء على Codemagic.

## التشغيل على Windows

يمكنك تجربة المشروع على Android أو Web من Windows، لكن لا يمكن بناء IPA مباشرة من Windows.

```bash
flutter pub get
flutter run
```

## استخراج IPA من Windows باستخدام Codemagic

1. ارفع هذا المشروع إلى GitHub.
2. افتح Codemagic.
3. اربط مستودع GitHub.
4. اختر workflow باسم:

```text
ios-debug-build
```

هذا يبني نسخة iOS بدون توقيع للتأكد من أن المشروع صحيح.

للحصول على IPA قابل للتثبيت على iPhone تحتاج Apple Developer certificate/provisioning profile، ثم شغّل workflow:

```text
ios-signed-ipa
```

## تغيير الشركة أو اللغة

افتح الملف:

```text
lib/main.dart
```

وعدّل:

```dart
static const String companyCode = 'jamtech';
static const String language = 'en';
```

مثال عربي:

```dart
static const String language = 'ar';
```

مثال شركة أخرى:

```dart
static const String companyCode = 'nakhla';
```

## ملاحظات مهمة

- iOS يحتاج عملية build على macOS/Xcode، لذلك Codemagic هو الحل المناسب من جهاز Windows.
- التطبيق يحافظ على الجلسة داخل WebView مثل المتصفح.
- جميع الروابط http/https تبقى داخل التطبيق ولا تفتح Safari.
