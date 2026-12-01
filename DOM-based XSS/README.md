# ملخص: DOM-based XSS (الثغرة من نوع DOM)

## التعريف

بتحصل لما الـ JavaScript ياخد بيانات من **مصدر (source)** يقدر المهاجم يتحكم فيه (زي الـ URL)، ويمررها لـ **مِصرف (sink)** بيدعم تنفيذ كود ديناميكي (زي `eval()` أو `innerHTML`). الثغرة ممكن تكون **كلها في جانب العميل (client-side)** بالكامل من غير تدخل من السيرفر.

أشهر مصدر: الـ URL (`window.location`) — سواء في الـ query string أو الـ fragment (الهاش)، وأحيانًا في الـ path (زي صفحات 404 أو مواقع PHP).

## طريقة الاختبار

**ابدأ بـ Burp Suite's scanner** — بيكتشف أغلب ثغرات DOM XSS تلقائيًا. للاختبار اليدوي، استخدم متصفح فيه dev tools (زي Chrome).

### اختبار HTML sinks

1. حط قيمة عشوائية (حروف وأرقام) في المصدر (مثلاً `location.search`)
2. افتح الـ dev tools وافحص الـ DOM الفعلي (استخدم Ctrl/Cmd+F للبحث) — **مش "View Source"** لأنه مش بيعكس التغييرات اللي بتعملها الـ JavaScript
3. حدد السياق اللي القيمة ظهرت فيه (جوه نص، جوه attribute، إلخ)
4. عدّل المدخل حسب السياق (مثلاً جرب تكسر الـ attribute لو القيمة ظهرت جواها)
5. ملاحظة: Chrome وFirefox وSafari بيعملوا URL-encoding لـ `location.search`/`location.hash`، أما IE11 والـ Edge القديم لأ. لو البيانات بتتشفر، الهجوم غالبًا مش هيشتغل.

### اختبار JavaScript execution sinks

أصعب — لأن مدخلك ممكن ميظهرش في الـ DOM خالص.

1. دور في كود الصفحة على أماكن استخدام المصدر (Ctrl+Shift+F / Cmd+Alt+F في Chrome)
2. حط breakpoint في الـ debugger وتابع إزاي قيمة المصدر بتتحرك (ممكن تتخزن في متغيرات تانية — تابعها هي كمان)
3. لما توصل لمِصرف بياخد قيمة أصلها من المصدر، افحص القيمة وجرب تطورها لـ payload شغال

### DOM Invader

إضافة مدمجة في متصفح Burp بتسهّل كتير عملية البحث في كود JS المعقد أو المضغوط (minified) — موصى بيها للاستغلال الواقعي.

## أهم الـ Sinks

**JavaScript عادي:**

- `document.write()` / `document.writeln()`
- `document.domain`
- `element.innerHTML` / `outerHTML` / `insertAdjacentHTML`
- `element.onevent` (event handlers)

**jQuery:** `html()`, `append()`, `prepend()`, `before()`, `after()`, `replaceWith()`, `wrap()`, `$()` selector، `$.parseHTML()`، وغيرها

## ملاحظات على سينكات معينة

- **`document.write`**: لسه بيقبل `<script>` — payload بسيط: `<script>alert(document.domain)</script>`، بس خلي بالك من أي HTML محيط ممكن تحتاج تقفله الأول
- **`innerHTML`**: بيرفض `<script>` و`onload` بتاع SVG في المتصفحات الحديثة — استخدم بدلاً منه `<img src=1 onerror=alert(document.domain)>`
- **jQuery `attr()`**: ممكن تستغلها لو مدخل المستخدم بيتحكم في `href` باستخدام روابط `javascript:`، مثلاً: `?returnUrl=javascript:alert(document.domain)`
- **jQuery `$()` selector + `location.hash`**: ثغرة كلاسيكية عبر handlers خاصة بـ `hashchange`؛ النسخ الحديثة من jQuery بتمنع المدخلات اللي بتبدأ بـ `#`، لكن ممكن تلاقي كود قديم لسه فيه الثغرة؛ ممكن تستغلها من غير تفاعل من المستخدم عن طريق iframe بيضيف للهاش بتاعه لما يحمّل

## DOM XSS مع بيانات Reflected أو Stored

مش كل ثغرات DOM XSS بتكون client-side بالكامل:

- **Reflected DOM XSS**: السيرفر بيستقبل بيانات من الطلب ويرجعها في الـ response (مثلاً جوه JS string أو form field)، وبعدين سكريبت في الصفحة بيعالجها بشكل غير آمن ويوديها لـ sink
- **Stored DOM XSS**: السيرفر بيخزن بيانات من طلب، وبعدين بيحطها في response لاحق، وسكريبت في الصفحة دي بيعالجها بشكل غير آمن (مثال: `element.innerHTML = comment.author`)

## الحماية

امنع إن أي بيانات من مصدر غير موثوق تتكتب ديناميكيًا جوه مستند الـ HTML (بالإضافة للإجراءات العامة الخاصة بثغرات DOM-based بشكل عام).


