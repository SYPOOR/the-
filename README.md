# Variable Lite 🎨

ثيم متجر سلة بسيط وأنيق مطور باستخدام Twilight Engine

![Variable Lite Preview](preview.png)

## ✨ المميزات

- 🚀 **سرعة وأداء**: محسّن للسرعة وتجربة المستخدم
- 📱 **متجاوب تماماً**: يعمل بشكل مثالي على جميع الأجهزة والشاشات
- 🎨 **قابل للتخصيص**: خيارات تخصيص متنوعة عبر لوحة التحكم
- 🛒 **Twilight SDK**: مدعوم بأحدث تقنيات سلة ومحرك Twilight
- 🔧 **اختبار SDK**: أداة مدمجة لاختبار Twilight SDK
- 🌙 **دعم RTL/LTR**: يدعم الكتابة من اليمين لليسار والعكس
- ♿ **إمكانية الوصول**: مطور وفقاً لمعايير الوصول العالمية

## 🎛️ خيارات التخصيص

يمكنك تخصيص الثيم من لوحة التحكم:

- **اللون الأساسي**: اختر اللون الأساسي للثيم
- **شعار المتجر**: رفع شعار مخصص
- **نص البانر**: تخصيص النص الترحيبي في الصفحة الرئيسية
- **النص الفرعي**: وصف قصير يظهر أسفل العنوان الرئيسي

## 📁 بنية المشروع

```
variable-lite/
├── src/
│   ├── views/
│   │   ├── layouts/
│   │   │   └── master.twig
│   │   ├── pages/
│   │   │   └── index.twig
│   │   └── components/
│   │       └── home/
│   │           └── hello-variable.twig
│   └── assets/
│       ├── js/
│       │   ├── app.js
│       │   └── hello-variable.js
│       └── scss/
│           └── app.scss
├── theme.json
├── package.json
├── webpack.mix.js
└── README.md
```

## 🛠️ التطوير

### المتطلبات

- Node.js (الإصدار 16 أو أحدث)
- npm أو yarn
- Salla CLI

### البدء

1. **استنساخ المشروع**
   ```bash
   git clone <repository-url>
   cd variable-lite
   ```

2. **تثبيت التبعيات**
   ```bash
   npm install
   ```

3. **بناء الملفات**
   ```bash
   npm run dev    # للتطوير
   npm run build  # للإنتاج
   ```

4. **معاينة الثيم**
   ```bash
   salla theme preview
   ```

### الأوامر المتاحة

- `npm run dev` - بناء ملفات التطوير
- `npm run build` - بناء ملفات الإنتاج
- `npm run watch` - مراقبة التغييرات وإعادة البناء تلقائياً

## 🧪 اختبار Twilight SDK

يحتوي الثيم على مكون مدمج لاختبار Twilight SDK:

- يتحقق من تحميل SDK
- يختبر توفر Cart API
- يستمع لأحداث السلة (إضافة/تحديث/حذف منتجات)
- يظهر النتائج بشكل تفاعلي

## 📦 النشر

### على GitHub

```bash
git add .
git commit -m "Variable Lite v1.0.0"
git push origin main
```

### استيراد في سلة

1. اذهب إلى [Salla Partners Portal](https://partners.salla.sa)
2. اختر **Themes** → **Import Theme from GitHub**
3. حدد المستودع
4. انتظر الاستيراد والمراجعة

## 🎨 التخصيص المتقدم

### تغيير الألوان

عدّل المتغيرات في `src/assets/scss/app.scss`:

```scss
:root {
  --primary-color: #3B82F6;
  --primary-dark: #1E40AF;
  --primary-light: #DBEAFE;
  // ...
}
```

### إضافة مكونات جديدة

1. أنشئ ملف Twig في `src/views/components/`
2. أضف الأنماط في `src/assets/scss/`
3. أضف JavaScript في `src/assets/js/`
4. استورد في `app.js`

## 📝 الترخيص

هذا المشروع مرخص تحت رخصة MIT - راجع ملف [LICENSE](LICENSE) للتفاصيل.

## 🤝 المساهمة

نرحب بالمساهمات! يرجى:

1. Fork المشروع
2. إنشاء branch للميزة الجديدة
3. Commit التغييرات
4. Push إلى Branch
5. فتح Pull Request

## 📞 الدعم

- 📧 Email: support@variable.com
- 🌐 Website: https://variable.com
- 📚 Documentation: [Salla Developers](https://docs.salla.dev)

---

**مطور بـ ❤️ باستخدام Salla Twilight Engine**
