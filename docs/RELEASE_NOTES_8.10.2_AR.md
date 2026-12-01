# OUSSAMA Cutter 8.10.2-ultimate — إصدار أمان وخط إصدار

_التاريخ: 2026-12-01 · النطاق: إصلاح ثغرة معروفة، وتحديثات تبعيات، وتصلب خط الإصدار (build-exe)_

هذا إصدار صيانة: لا ميزات جديدة. تركيزه على الأمان، تبعيات النسخة المجمّدة،
وجعل بناء `exe` النهائي يمرّ فحص الإقلاع الذاتي (preflight) بنجاح.

## 1. الأمان

- **opentelemetry-api 1.45.1 ← 1.45.3**: إغلاق
  [GHSA-mf5v-w3w3-f6cg / CVE-2026-126360](https://github.com/advisories/GHSA-mf5v-w3w3-f6cg)
  — ثغرة إنكار خدمة عبر تحليل `traceparent` بعُقد تربيعية؛ مُصلَحة في
  1.45.2. المكتبة تصل عبر gradio، فكانت مغلّفة داخل `exe` الإصدار السابق.
- قائمة الأمان v10 (2026-11-22) وأخواتها v9/v8: تحديث حزم المصطلحات
  بلا تغيير في السلوك التشغيلي (التفاصيل في changelog).

## 2. التبعيات (uv.lock متزامن مع requirements-locked.txt)

- fastapi 0.141.1 ← 0.165.0، tqdm 4.70.0 ← 4.70.1 (مواءمة `uv.lock`
  مع `requirements-locked.txt` — القفل كان يتقدم بينما الملف الجامد
  يتراجع، فكل التدقيق الآن من مصدر واحد).
- تحديثات Dependabot المدمجة: cryptography، pyannote-audio (3.x يبقى
  المدعوم — توقف ترقية 4.x لأن whisperx 3.3.1 يطلب `pyannote.audio==3.3.2`
  حرفياً على PyPI)، websockets (بقي `<17` لأن `ensure_websockets.py`
  يعالج ضمن هذا النطاق)، وdocker actions في الـ workflows.

## 3. خط الإصدار (build-exe)

الإصدار السابق تعطّل في فحص إقلاع الـ `exe`. خمس فئات إصلاح:

1. **ملفات `requirements*.txt` تُغلَّف في الـ exe** — كانت مطلوبة
   بجانبه عند التشغيل (`app_assets.RUNTIME_ASSETS`) وغائبة من
   `viralcutter.spec`، ففشل فحص `Packaged assets` عند الإقلاع.
2. **metadata الإصدارات (`dist-info`) للمكتبات المثبتة بحدود دقيقة**
   — in-onefile لا يفك الحزم لقراءة الإصدارات؛ `copy_metadata` تغلف
   التسعة المطلوبة (`numpy`، `huggingface-hub`، `setuptools`…).
3. **وحدة `ffmpeg-python` تُغلَّف ضمنياً** — كانت مطلوبة في
   `REQUIRED_IMPORTS` وغير مُستوردة في أي ملف مصدري.
4. **فحص `websockets.ConnectionClosed` يعمل داخل العملية عند التجميد**
   — `sys.executable` هو الـ exe نفسه؛ إطلاقه بـ`-c` كان يقلع بالتطبيق
   كاملاً بعلم مجهول فينكسر الفحص.
5. **build-exe يثبّت `requirements-locked.txt`** قبل البناء —
   huggingface-hub 2.5.0 وsetuptools 65.5.0 غير الملزمتين كنّ تفشلان
   في فحص `check_pin` عند إقلاع الـ exe المجمّد.

كذلك: **macos-test أصبح شرطاً مانعاً في CI** بعد أول تشغيل أخضر كامل
(5000 ناجحة، 5 مخطاة بعدم توفر فلتر libass في brew ffmpeg)، وإصلاح
اختبار كاشف للوقت في بوابة النشر المجدول (ثُبّت على السبت 18:00 UTC).

## 4. للترقية من 8.10.1

- عبر خيار المصدر: `update_project.bat` (fetch/fast-forward فقط،
  بلا دمج أو reset).
- تحميل الـ exe الجديد من صفحة الإصدار مع `checksums.txt`
  للتحقق قبل التشغيل.
