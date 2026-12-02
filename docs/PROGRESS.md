# حالة العمل — MacStudioMLX

_آخر تحديث: 2026-12-03_

## الوضع الحالي (مرفوع على GitHub)

| العنصر | القيمة |
|---|---|
| VERSION | `5.0.106` |
| `main` | رأس الريبو الحالي (آخر كوميت توثيقي) — استخدم `git log -1` |
| كوميت استعادة الستوري بورد | `2403a18` |
| كوميت استعادة خيارات اللغة | `1cb9fe0` |
| tag اللقطة | `v5.0.106-arabic` (يُحدَّث لرأس `main`) |
| tag الـ sync الأصلي | `v5.0.106` → `cb73fa0` (بدون باتشات العربية القديمة) |
| حالة الشجرة | نظيفة، `main...origin/main` متطابقان |

## شو رجعناه في هذه الجلسة

### 1) حوار الستوري بورد العربي + مخارج الحروف (lip-sync)
الملف: `storyboard_planner.py` — كوميت `2403a18`

- `_detect_arabic_brief()`: يكشف النص العربي ويحدد اللهجة
  (أردني / شامي / مصري / خليجي / عربي عام).
- `_build_system_prompt(..., arabic_mode, dialect)`: يحقن قوانين
  «ARABIC DIALOGUE & NATURAL SPEECH ARTICULATION LAWS» ومخارج الحروف،
  والأسطر بصيغة `<d>[Arabic] ...</d>`.
- `_build_user_prompt` / `_build_screenplay_prompt`: قواعد أمانة القصة
  واللهجة (مثال: ليلى والذئب).
- `_SCREENPLAY_LINE_RE`: يقبل أسماء المتكلمين بالعربي (`ليلى:`, `الذئب:`).
- `_convert_prose_dialogue`: يوسم الحوار المقتبس `[Arabic]` تلقائيًا لو عربي.
- المسار الإنجليزي لم يتغيّر.

### 2) خيارات اللغة في الواجهة: Arabic + Jordanian Arabic
الملفات: `webapp/index.html` + `webapp/js/engines.js` — كوميت `1cb9fe0`

- قائمة `#h3DialogueLang` صار فيها:
  - `Arabic` → «العربية (Arabic)»
  - `Jordanian Arabic` → «اللهجة الأردنية العامية (Jordanian)»
- عند اختيار أي لهجة عربية، الـ placeholder لسطر الحوار يصير:
  `اكتب جملة الحوار هنا`
- التحويل للصيغة النهائية يتم في `voice_pass.plain_dialogue` باستخدام
  `dialogue_lang`، فالنتيجة:
  `ليلى: <d>[Jordanian Arabic] وين رايحة يا حلوة؟</d>`

### 3) الحماية من الضياع مستقبلًا
الملف: `apply_patches.py`

- `patch_storyboard_arabic()` — تُستدعى من `main()`.
- `patch_index_html()` — تضيف خيارَي اللغة العربي.
- `patch_engines_js()` — تضيف placeholder العربي.
- كل الدوال idempotent (تشغيلها أكثر من مرة آمن).

## تاريخ ضياع الباتشات (مرجع)

| الجزء | أُضيف في | ضاع في |
|---|---|---|
| حوار الستوري بورد + اللهجة + lip-sync | `83ebc64` (v5.0.73) | `8d2bbac` (v5.0.98) |
| خيار Arabic في قائمة الحوار | `5508040` | `36eb42c` (v5.0.71) |
| خيار Jordanian Arabic | `86dd190` (v5.0.26) | `36eb42c` (v5.0.71) |
| placeholder «اكتب جملة الحوار هنا» | `86dd190` | `88e54bd` (v5.0.68) |

السبب: كل sync لنسخة upstream يستبدل الملفات كاملة، وكان `apply_patches.py`
لا يعالج `storyboard_planner.py` ولا خيارات اللغة في الواجهة.

## اللي اتأكد منه فعليًا

- `py_compile` ناجح لـ `storyboard_planner.py` و`apply_patches.py`.
- اختبارات وقت التشغيل: كشف عربي/أردني/إنجليزي، توليد prompt، regex الأسماء،
  تحويل `<d>[Arabic]` — كلها نجحت.
- `plain_dialogue` + `dialogue_phrases` يعملان مع `Arabic` و`Jordanian Arabic`.
- طُبّقت الباتشات على نسخة التطبيق الشغّالة:
  `/Users/mk/Library/Application Support/Phosphene/app/v5.0.106`
  (الملفات متطابقة مع الريبو، وتشغيل السكربت مرة ثانية لا يغيّر شيئًا).
- تأكدت من وجود كل التعديلات على `origin/main` بـ `git grep`.

## الخطوات الجاية (لما نكمل)

1. **إعادة تشغيل Phosphene** (أو `Cmd+R` في نافذة الاستوديو) لتظهر الخيارات
   الجديدة؛ تعديل الـ HTML/JS لا يظهر قبل reload.
2. اختبار end-to-end: فيلم قصير ببرومبت أردني ومشاهدة هل الحوار بالعربي
   والـ lip-sync مضبوط (تأكيد أن عدّاد 8/12 كلمات الحوار ما يعيق الأسطر).
3. (اختياري) إضافة مفاتيح i18n للخيارين الجديدين في `i18n/studio/*.json`
   بدل تركهما كنص مباشر.
4. (اختياري) التأكد إن `dialogue_phrases` / بطاقات الـ Replay تسترجع
   `Jordanian Arabic` بدون تحويلها إلى `Arabic`.
5. مراجعة باقي مسارات الـ sync: `apply_patches.py` ما زال لا يغطي كل الملفات؛
   أي ملف آخر عُدّل يدويًا يجب أن يُضاف كدالة patch.

## نسخ احتياطية أخرى على GitHub (تمت سابقًا)

| المستودع | الحالة |
|---|---|
| `MacStudioMLX` | نظيف ومرفوع، 209 tags |
| `qr-studio-pro` | `3b67207` مرفوع |
| `local-video-analysis` | `5861ef04` على `main` و`reeldna-studio` |
| `qr-world-saas` | مطابق لـ `35ea604` على `origin/main` |
| `reeldna-studio` | fast-forward إلى `main` ومرفوع |

## ملاحظات مهمة

- **الأمان:** باسورد سوبر أدمن `Kaedhm@123654` كان موجودًا في نسخة محلية قديمة
  من `qr-world-saas` — يُنصح بتغييره.
- **الاستعادة:** الريبو يعتمد على symlinks بمسارات مطلقة داخل
  `/Users/mk/Library/Application Support/Phosphene/` (datasets, examples, presets,
  projects, training, voices) — تعمل على نفس الجهاز فقط.
- حذف مجلد الريبو لا يمسّ بيانات Phosphene (التي تقارب 141GB).
- **للاستعادة على جهاز/نسخة جديدة:**
  ```
  git clone https://github.com/kayed85/MacStudioMLX.git
  git checkout v5.0.106-arabic      # أو main
  python3 apply_patches.py "<مسار نسخة التطبيق>"
  ```
