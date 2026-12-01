# شرح: DOM XSS في `document.write` Sink باستخدام `location.search` جوه عنصر `<select>`

## السياق

دي نسخة أصعب شوية من المثال البسيط بتاع `document.write` اللي اتكلمنا عنه قبل كده. الفرق الأساسي هنا إن البيانات بترجع **جوه عنصر `<select>`** (قائمة منسدلة)، يعني فيه "سياق محيط" (surrounding context) لازم تاخده بالحسبان قبل ما تحقن الكود بتاعك.

## مثال على الكود الضعيف

تخيل صفحة فيها قائمة منسدلة لاختيار مقاس أو فئة منتج، والقيمة المختارة افتراضيًا بتتحدد من الـ URL:

```html
<script>
    var selectedStore = location.search.match(/storeId=(\d+)/)[1];
    document.write('<select name="storeId"><option value="' + selectedStore + '">Selected Store</option></select>');
</script>
```

أو ممكن يكون أبسط من كده:

```js
document.write('<select><option selected>' + location.search.substring(1) + '</option></select>');
```

## ليه المثال ده أصعب من المثال البسيط؟

في المثال البسيط اللي اتكلمنا عنه قبل كده:

```js
document.write('... <script>alert(document.domain)</script> ...');
```

كان سهل تحط `<script>` مباشرة وتخلص.

لكن هنا، لو حقنت `<script>` بشكل مباشر **جوه عنصر `<select>`**، المتصفح هيتعامل معاها كجزء من محتوى الـ `<select>` — وعناصر `<select>` بتتصرف بشكل خاص مع محتواها (بتتوقع بس `<option>` جواها)، فالـ `<script>` ممكن متتنفذش زي ما توقعت، أو الـ HTML يتكسر بشكل غريب.

## الحل: اقفل الـ `<select>` الأول قبل ما تحقن الكود

المفتاح هنا إنك لازم **تقفل عنصر الـ `<select>` (والـ `<option>` اللي جواه لو موجود) الأول**، وبعدين تحط الـ payload بتاعك كـ HTML عادي خارج السياق ده.

### الـ Payload المتوقع:

```html
</select><img src=1 onerror=alert(document.domain)>
```

أو لو محتاج تقفل `<option>` كمان:

```html
</option></select><img src=1 onerror=alert(document.domain)>
```

### إزاي بيشتغل:

1. `</select>` (أو `</option></select>`) → بتقفل العنصر المفتوح بشكل سليم، عشان الـ HTML اللي بعده يتفسر في سياق طبيعي برا الـ `<select>`
2. `<img src=1 onerror=alert(document.domain)>` → زي ما اتعودنا، صورة بمصدر غلط فـ`onerror` بيشتغل تلقائيًا

## ليه مينفعش نستخدم `<script>` هنا برضو

زي ما ذكرنا في الموضوع العام، `document.write` بيقبل `<script>` عادةً، لكن **السياق المحيط** (إنك جوه `<select>`) هو اللي بيعقّد الموضوع، مش `document.write` نفسه. فممكن برضو تستخدم:

```html
</select><script>alert(document.domain)</script>
```

بس الأكثر أمانًا واستخدامًا في الـ labs دي هو نمط الـ `<img onerror>` لأنه بيشتغل في كل الحالات.

## طريقة الاختبار اليدوي

1. حط قيمة عشوائية في الباراميتر (`location.search`) وشوف فين بتظهر في الـ DOM (مش View Source)
2. افحص بالظبط هي جوه إيه — جوه `<option>`؟ جوه `<select>` مباشرة؟
3. جرب تحقن `</select>` بس الأول وشوف هل الـ HTML اتكسر صح (يعني قفلت العنصر بنجاح)
4. لو نجحت، كمّل بإضافة الـ payload بتاعك بعدها
5. اختبر في Burp Repeater الأول، وبعدين أكّد في متصفح حقيقي

## الدرس المستفاد من الـ lab ده

النقطة الأساسية هنا: **مش كل حقن DOM XSS بسيط زي "حط السكريبت وخلاص"** — لازم دايمًا تاخد بالك من **السياق الكامل المحيط** بمكان الحقن (مش بس نوع الـ sink)، وتتأكد إنك بتقفل أي عناصر مفتوحة قبلك بشكل صحيح قبل ما تضيف الـ payload بتاعك، وإلا الـ HTML ممكن يتكسر ومايشتغلش زي ما متوقع.
