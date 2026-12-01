# شرح شامل: Reflected XSS with AngularJS Sandbox Escape and CSP

## السياق

ده من أصعب لابات XSS — مستوى **Expert** — ويجمع تحديّين مع بعض في نفس الوقت:

1. **Content Security Policy (CSP)**: سياسة صارمة بتمنع تنفيذ أي `<script>` tags أو inline JavaScript تقليدي
2. **AngularJS Sandbox**: آلية حماية داخلية في AngularJS بتمنع الوصول المباشر لكائن `window` (عشان تمنع تنفيذ كود عشوائي)

الهدف هو تنفيذ هجوم XSS يتخطى الـ CSP، ويفلت من الـ AngularJS sandbox، ويعرض alert لـ document.cookie.

## الحل الكامل (النسخة المُحدَّثة)

نظرًا لأن خاصية path الخاصة بـ $event اتشالت من Chrome بداية من الإصدار 109، الحل البديل هو استخدام composedPath() بدلاً منها.

### في خانة Body بالـ Exploit Server

```html
<script>
location='https://YOUR-LAB-ID.web-security-academy.net/?search=%3Cinput%20id=x%20ng-focus=$event.composedPath()|orderBy:%27(z=alert)(document.cookie)%27%3E#x';
</script>
```

### الـ Payload الفعلي بعد فك الترميز

```html
<input id=x ng-focus=$event.composedPath()|orderBy:'(z=alert)(document.cookie)'>#x
```

## تفكيك الفكرة بالتفصيل

### لماذا `<input>` و `ng-focus` تحديدًا (تخطّي الـ CSP)

الاستغلال بيستخدم حدث ng-focus في AngularJS عشان ينشئ focus event بيتخطى الـ CSP. بما إن الـ CSP بتمنع `<script>` tags وinline JS التقليدي، لكن مش بتمنع استخدام **directives** خاصة بـ AngularJS نفسه (زي `ng-focus`)، لأن AngularJS نفسه هو جزء موثوق من التطبيق.

### لماذا `#x` في نهاية الـ URL

زي تقنية الـ custom tags اللي شرحناها قبل كده، الـ `#x` بيخلي المتصفح يعمل focus تلقائيًا للعنصر اللي `id="x"` بمجرد تحميل الصفحة، وده بيفعّل حدث `ng-focus` **من غير أي تفاعل فعلي من المستخدم**.

### لماذا `$event.composedPath()` (الوصول غير المباشر لـ `window`)

composedPath() دالة متاحة في $event، بترجع مسار العناصر من اللي حصل فيه الحدث لحد أعلى مستوى في الصفحة، على هيئة array. مثلاً لو حصل focus event على عنصر input، الـ array هيرجع العناصر بالترتيب: input، body، html، document، window. وآخر عنصر في الـ array ده دايمًا بيكون كائن window.

الـ AngularJS sandbox بيمنع الوصول المباشر لكائن window، لكن عن طريق الـ array اللي بترجعه composedPath()، تقدر توصل لكائن window بشكل غير مباشر.

### لماذا `orderBy` و الـ `|` (فلتر بدل bitwise OR)

عادةً | بتكون bitwise or operation في JavaScript، لكن في AngularJS دي بترمز لعملية filter — هنا فلتر orderBy. النقطتين بترمز لـ argument بيتبعت للفلتر.

### لماذا `(z=alert)` بدل `alert` مباشرة (تخطّي فحص الـ window)

في الـ argument، بدل ما نستدعي دالة alert مباشرة، بنحطها في متغير z. الدالة هتتنفذ بس لما عملية orderBy توصل لكائن window في الـ array بتاع $event.path. ده معناه إنها تقدر تتنفذ في نطاق window من غير ما نشير لكائن window صراحة، وده بشكل فعّال بيتخطى فحص window بتاع AngularJS.

استخدام عملية الإسناد (assignment) بالتحديد هو اللي بيتخطى آلية كشف كائن window بتاعة AngularJS.

## السياق التاريخي للتقنية

هذه التقنية طوّرها باحث في PortSwigger، وكانت في الأصل 63 حرفًا باستخدام map function، وتم تقليصها لاحقًا باستخدام أسلوب الإسناد ليصبح الـ payload أقصر وأبسط. ده مثال على إزاي أبحاث الأمان بتتطور باستمرار لتقليل حجم الـ payloads وزيادة فعاليتها.

## خطوات التنفيذ

1. روح لتاب **Exploit Server**
2. امسح أي كود قديم في خانة **Body**
3. الصق الكود، واستبدل `YOUR-LAB-ID` بالـ domain الحقيقي بتاع اللاب عندك
4. اضغط **Store**
5. اضغط **Deliver exploit to victim**
6. الـ lab هيتحول تلقائيًا لـ **Solved** بمجرد تنفيذ الـ `alert(document.cookie)` بنجاح جوه جلسة الضحية

## الدرس المستفاد

> **الجمع بين CSP و AngularJS sandbox يبدو حماية مزدوجة قوية، لكن كل طبقة حماية لها افتراضات محددة يمكن كسرها بشكل منفصل — CSP تفترض منع الـ scripts المباشرة لكنها لا تمنع directives التطبيق الموثوقة، وAngularJS sandbox تمنع الوصول المباشر لـ `window` لكنها لا تتوقع الوصول غير المباشر عبر خصائص الـ DOM events نفسها (مثل `composedPath()`).**

### ملاحظة تقنية مهمة

هذه التقنية حساسة لإصدار المتصفح — خاصية `path` كانت تعمل في إصدارات Chrome الأقدم، لكن اعتبارًا من Chrome 109 تم إزالتها، والحل البديل الموثوق حاليًا هو استخدام `composedPath()`. هذا يوضح أهمية التأكد من تحديث تقنيات الاستغلال بما يتماشى مع آخر إصدارات المتصفحات.
