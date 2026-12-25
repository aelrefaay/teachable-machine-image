# Teachable Machine Image Demo

صفحة عربية لتشغيل نموذج Teachable Machine لتصنيف الصور باستخدام كاميرا الجهاز.

## إضافة ملفات النموذج

ضع ملفات النموذج المُصدَّرة من Teachable Machine داخل `my_model/` مع الحفاظ على أسمائها، ويجب أن تتضمن:

- `model.json`
- `metadata.json`
- ملف الأوزان المشار إليه من `model.json` (غالبًا `weights.bin`)

بعد رفع الملفات، سيُنشر الموقع تلقائيًا عبر GitHub Pages. يلزم فتح الصفحة عبر HTTPS والسماح باستخدام الكاميرا.

رابط الموقع بعد نجاح أول تشغيل لـ GitHub Actions:

https://aelrefaay.github.io/teachable-machine-image/
