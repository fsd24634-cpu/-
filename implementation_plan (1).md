# خطة تنفيذ مشروع كيبورد سعودي — SAUDI KEYBOARD
**اسم صاحب المشروع:** سعد فرحان اذعار  
**معرف التطبيق (`applicationId`):** `com.aistudio.saudikeyboard.sfa729`  
**البيئة التقنية:** Kotlin + Android SDK (`InputMethodService` + Custom Canvas View) + Jetpack Compose (Material 3) + Gradle Kotlin DSL  

---

## ١. المراحل التنفيذية للمشروع (مكتملة ومُحقَّقة)

### المرحلة الأولى: البنية الأساسية وإعدادات Gradle والهوية البصرية
- ضبط ملفات Gradle (`settings.gradle.kts`، `build.gradle.kts`، `app/build.gradle.kts`، `gradle/libs.versions.toml`) مع تفعيل Jetpack Compose وCoil وتحديد `compileSdk = 36` و`minSdk = 24`.
- إنشاء أيقونة تطبيق تكيفية مخصصة (`Adaptive Icon`) باللون الأسود الملكي (`#0C0B10`) والذهب عيار ٢٤ لجميع الدقات (`mipmap-mdpi` إلى `mipmap-xxxhdpi` و`mipmap-anydpi-v26`).
- تضمين خطوط Google محلياً (`cairo.ttf` و`cinzel.ttf` في `res/font/`) وخلفية ملكية افتراضية (`img_default_kb_bg.jpg`) وبانر الواجهة (`img_luxury_hero.jpg`).

### المرحلة الثانية: خدمة لوحة المفاتيح الأصلية (`InputMethodService`)
- تسجيل `SaudiInputMethodService` في `app/src/main/AndroidManifest.xml` بإذن النظام `android.permission.BIND_INPUT_METHOD` وربطه بملف التعريف `app/src/main/res/xml/method.xml` الذي يعرّف لغتي الإدخال:
  - العربية (السعودية) `ar_SA`
  - الإنجليزية (الولايات المتحدة) `en_US`
- بناء `SaudiKeyboardView.kt` بالرسم المباشر على `Canvas` مع دعم:
  - عرض الخلفية الشخصية أو الخلفية الملكية الافتراضية مع طبقة تعتيم قابلة للتعديل لوضوح الحروف.
  - معاينة الحرف العائمة (`PopupWindow`) عند الضغط، والنقر المطوّل لإظهار الحروف البديلة والهمزات (`ا -> أ إ آ ى`، `ه -> ة`، `ي -> ئ ى` وغيرها).
  - التبديل السريع بين العربية والإنجليزية بالسحب على زر المسافة أو الضغط على زر اللغة (`EN` / `ع`).
  - تخطيطات كاملة: العربية، العربية بالتشكيل، الإنجليزية (صغيرة/كبيرة مع Caps Lock)، الرموز (صفحتان تشمل رمز الريال `﷼` وعلامات الترقيم العربية `،` `؛` `؟`)، ولوحة الإيموجي (`EmojiPanelView.kt`).

### المرحلة الثالثة: الاقتراحات، التصحيح التلقائي، الصوت، والاهتزاز، والخصوصية
- محرك اقتراح وتصحيح تلقائي محلي بالكامل بدون إنترنت (`SuggestionEngine.kt`):
  - توقع الكلمة التالية باللغتين العربية والإنجليزية.
  - مطابقة الهمزات والتاء المربوطة والألف المقصورة وتصحيح الأخطاء الإملائية بمسافة تحرير (Levenshtein).
- دعم الكتابة بالصوت عبر `SpeechRecognizer` باللغتين (`ar-SA` و`en-US`) مع طلب إذن الميكروفون (`RECORD_AUDIO`) بأمان عند التفعيل.
- دعم الأصوات (`AudioManager`) و٣ أنماط نقر والاهتزاز اللمسي (`Vibrator` / `VibrationEffect` مع إذن `VIBRATE`).
- **وضع الخصوصية الكاملة (`Privacy Mode`)**: مفعّل افتراضياً؛ يمنع حفظ أي كلمات يكتبها المستخدم ويمسح أي قاموس محلي متعلم فوراً عند التفعيل، ولا يرسل أي بيانات خارج الجهاز.

### المرحلة الرابعة: واجهة الإعدادات الفاخرة وتجربة اللوحة (`Jetpack Compose`)
- واجهة ثلاثية التبويبات بتصميم أسود وذهبي ملكي ودعم RTL:
  1. **الرئيسية والتجربة (`HomeAndTestScreen.kt`)**: التحقق الحي من حالة تفعيل الكيبورد في النظام، أزرار التفعيل والاختيار المباشر، وصندوق اختبار حقيقي (`OutlinedTextField`) + معاينة فورية.
  2. **المظهر والخلفيات (`ThemeAndBackgroundScreen.kt`)**: اختيار صورة شخصية من الاستوديو عبر Android Photo Picker (`PickVisualMedia` بدون صلاحيات تخزين)، ضبط التعتيم، اختيار من ٤ ثيمات سوداء وذهبية وسعودية، وتعديل صف الأرقام وارتفاع الأزرار.
  3. **الإعدادات والخصوصية (`SettingsAndPrivacyScreen.kt`)**: اللغة الافتراضية، الاقتراحات والتصحيح التلقائي، الكتابة بالصوت وإذن الميكروفون، الصوت والاهتزاز، ودرع الخصوصية.

---

## ٢. ملفات المشروع الفعلية المتوفرة في مساحة العمل

### ملفات Gradle والإعداد والتعريف
- `settings.gradle.kts`
- `build.gradle.kts`
- `gradle/libs.versions.toml`
- `gradle/wrapper/gradle-wrapper.properties`
- `app/build.gradle.kts`
- `app/src/main/AndroidManifest.xml`
- `app/src/main/res/xml/method.xml`
- `app/src/main/res/values/strings.xml`
- `app/src/main/res/values/themes.xml`

### ملفات الكود المصدري (Kotlin)
- `app/src/main/java/com/example/MainActivity.kt`
- `app/src/main/java/com/example/data/KeyboardSettings.kt`
- `app/src/main/java/com/example/data/KeyboardPreferencesRepository.kt`
- `app/src/main/java/com/example/ime/SaudiInputMethodService.kt`
- `app/src/main/java/com/example/ime/SaudiKeyboardView.kt`
- `app/src/main/java/com/example/ime/KeyboardLayouts.kt`
- `app/src/main/java/com/example/ime/EmojiPanelView.kt`
- `app/src/main/java/com/example/ime/engine/SuggestionEngine.kt`
- `app/src/main/java/com/example/ui/KeyboardSettingsViewModel.kt`
- `app/src/main/java/com/example/ui/components/LuxuryKeyboardPreview.kt`
- `app/src/main/java/com/example/ui/screens/HomeAndTestScreen.kt`
- `app/src/main/java/com/example/ui/screens/ThemeAndBackgroundScreen.kt`
- `app/src/main/java/com/example/ui/screens/SettingsAndPrivacyScreen.kt`
- `app/src/main/java/com/example/ui/theme/Color.kt`
- `app/src/main/java/com/example/ui/theme/Type.kt`
- `app/src/main/java/com/example/ui/theme/Theme.kt`

### ملفات الاختبارات
- `app/src/test/java/com/example/SaudiKeyboardUnitTest.kt`
- `app/src/test/java/com/example/ExampleUnitTest.kt`
- `app/src/test/java/com/example/ExampleRobolectricTest.kt`
- `app/src/test/java/com/example/SaudiKeyboardRobolectricTest.kt`

---

## ٣. حالة التحقق وبناء حزمة APK

| الفحص | النتيجة | التفاصيل |
| :--- | :--- | :--- |
| بناء المشروع (`compile_applet`) | **ناجح** | تم تجميع Kotlin والموارد بدون أخطاء |
| بناء ملف APK التجريبي (`./gradlew :app:assembleDebug`) | **ناجح** | تم إنشاء الحزمة في `app/build/outputs/apk/debug/app-debug.apk` (بحجم 19 MB) موقّعة بمفتاح Debug وجاهزة للتثبيت |
| فحص Android Lint (`lint_applet`) | **ناجح** | تم فحص المشروع ومعالجة ملاحظات الرسم (`DrawAllocation`) والبيان (`RedundantLabel`) |
| اختبارات الوحدة (`SaudiKeyboardUnitTest`) | **ناجحة** | تحققت من الاقتراحات العربية/الإنجليزية، التصحيح التلقائي، التخطيطات، ووضع الخصوصية |
| اختبارات Robolectric | **غير مكتملة محلياً** | تحتاج حزمة `android-all` من الإنترنت غير المتاح في بيئة الاختبار المنفصلة |
| بناء Release APK / AAB للنشر | **يحتاج إعداد توقيع** | يتطلب توفير مفتاح التوقيع (`KEYSTORE_PATH`, `STORE_PASSWORD`, `KEY_PASSWORD`) أو التصدير من قائمة توليد APK/AAB في AI Studio |
