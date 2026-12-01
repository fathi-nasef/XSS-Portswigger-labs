# 🎯 PortSwigger Lab: Reflected XSS with some SVG markup allowed

---

## 📌 1. نظرة عامة على التحدي (Lab Overview)

* **الاسم:** `Reflected XSS with some SVG markup allowed`
* **المستوى:** Practitioner
* **المفهوم الأساسي:** حظر معظم وسوم `HTML` والأحداث العادية (`Event Handlers`) بوساطة جدار حماية التطبيقات (WAF)، مع السماح بنطاق محدّد من وسوم **SVG** وأحداث **SMIL Animations**.

---

## 🔍 2. تحليل السلوك الأمني للتطبيق (Reconnaissance)

عند إدخال حمولات `XSS` كلاسيكية في خانة البحث (Search Parameter):

```html
<script>alert(1)</script>
<img src=x onerror=alert(1)>
```

* **النتيجة:** يقوم التطبيق بفلترة أو حجب هذه الوسوم والأحداث (`onload`, `onerror`, `onclick`).

### آلية الفلترة (WAF Behavior):
1. **القائمة السوداء (Blacklist):** تحظر كافة الوسوم التفاعلية الشهيرة وسوم الـ `HTML` القياسية.
2. **الثغرة في الفلتر:** يغفل الفلتر عن معالجة بعض وسوم الرسوم المتجهة **SVG** المتقدمة والأحداث الزمنية الخاصة بـ **SMIL Animations**.

---

## 🚀 3. رحلة الوصول للبايلود الناجح (Bypass Strategy)

### ❌ المحاولات غير الناجحة:
* `<svg onbegin=alert(1)>`:
  * **السبب:** الحدث `onbegin` لا يعمل مباشرة كعنصر رئيسي على وسم `<svg>`، بل يتطلب عنصراً حركياً بداخله.
* `<math><mi onresize=alert(1)></math>`:
  * **السبب:** الحدث يحتاج لتفاعل يدوّي (تغيير حجم الشاشة) ولا يعمل تلقائياً بمجرد التحميل.

### 💡 الحل التقني الناجح:
استغلال عنصر الرسوم المتحركة `<animatetransform>` مع حدث `onbegin`:

```html
<svg><animatetransform onbegin=alert(1)></animatetransform></svg>
```

---

## 🛠️ 4. تفكيك البايلود الشامل (Payload Breakdown)

| الجزء | الوظيفة التقنية |
| :--- | :--- |
| `</h1>` | إغلاق وسم العنوان المفتوح داخل الصفحة للترخيص بالحقن المباشر في الـ DOM. |
| `<svg>` | إنشاء بيئة الرسوم المتجهة المسموح بها في الفلتر والتي تستوعب حركات SMIL. |
| `<animatetransform>` | عنصر SVG مخصص للتحويلات الهندسية (Scale, Rotate, Translate). |
| `onbegin=alert(1)` | حدث زمني يُنفّذ الكود برمجياً وبشكل تلقائي بمجرد بدء معالجة الحركة. |

---

## 🏁 5. خطوات الحل النهائية (Steps to Reproduce)

1. افتح رابط اللاب وانتقل إلى حقل البحث (**Search Field**).
2. قم بإدخال البايلود التالي:
   ```html
   </h1><svg><animatetransform onbegin=alert(1)></animatetransform></svg>
   ```
3. اضغط على **Search**.
4. سينعكس البايلود داخل استجابة الخادم وتنفذ نافذة التنبيه `alert(1)` تلقائياً، ليظهر إشعار حل اللاب بنجاح (**Congratulations, you solved the lab!**).
```

تم إنشاء الملف بتنسيق جميل ومرتب. هل تريد تحويل البايلود لاستخراج بيانات حساسة مثل `document.cookie`؟
