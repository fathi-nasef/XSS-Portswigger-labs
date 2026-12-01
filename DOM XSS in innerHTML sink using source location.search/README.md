# شرح: DOM XSS في `innerHTML` sink باستخدام المصدر `location.search`

## الفكرة العامة

دي ثغرة DOM-based XSS بتحصل لما كود JavaScript في الصفحة بياخد بيانات من الـ query string بتاعة الـ URL (`location.search`) ويحطها مباشرة جوه `innerHTML` لعنصر HTML من غير أي تعقيم.

## مثال توضيحي

تخيل الكود ده موجود في الصفحة:

```js
function trackSearch(query) {
    document.getElementById('searchMessage').innerHTML = 'You searched for: ' + query;
}
var query = (new URLSearchParams(window.location.search)).get('search');
if (query) {
    trackSearch(query);
}
```

هنا:

- **المصدر (Source):** `location.search` → بيقرأ الباراميتر `search` من الـ URL
- **المِصرف (Sink):** `innerHTML` → بيحط القيمة دي مباشرة جوه الـ DOM كـ HTML حقيقي (مش كنص عادي)

## ليه الموضوع خطير

`innerHTML` بيفسّر أي حاجة تتحط فيه كـ **HTML فعلي**، يعني لو حطيت تاج زي `<img>` هيتفسر كعنصر صورة حقيقي، مش كنص.

## نقطة مهمة: `innerHTML` بيرفض `<script>`

على عكس بعض الـ sinks التانية، `innerHTML` في المتصفحات الحديثة **مابيسمحش** بتنفيذ:

- عناصر `<script>` (حتى لو حطيتها، مش هتنفذ)
- حدث `onload` بتاع عناصر `<svg>`

**عشان كده لازم تستخدم عناصر بديلة** فيها event handlers بتشتغل تلقائيًا، زي:

```html
<img src=1 onerror=alert(document.domain)>
```

هنا `src=1` ده مصدر غير صحيح للصورة، فهيفشل التحميل، وده بيخلي `onerror` يشتغل تلقائيًا وينفذ الكود.

## الاستغلال

لو الـ URL شكله:

```
https://vulnerable-website.com/?search=<img src=1 onerror=alert(document.domain)>
```

الكود هيحط القيمة دي في الـ `innerHTML`، فتبقى الصفحة فيها:

```html
<div id="searchMessage">You searched for: <img src=1 onerror=alert(document.domain)></div>
```

المتصفح هيحاول يحمّل الصورة، هيفشل (لأن `src=1` مش رابط صورة حقيقي)، فـ `onerror` هيشتغل تلقائيًا وتظهر الـ alert — **من غير ما المستخدم يضغط على أي حاجة**.

## طريقة الاختبار اليدوي

1. حط قيمة عشوائية (زي `test1234`) في الباراميتر `search` في الـ URL
2. افتح dev tools → دور عليها جوه الـ DOM (Ctrl/Cmd+F)
3. لو لقيتها ظاهرة جوه عنصر HTML عادي (نص بين تاجات)، جرب تحقن تاج فعلي بدل النص العادي
4. استخدم `<img src=1 onerror=alert(document.domain)>` بالذات، مش `<script>`، لأن `innerHTML` بيرفض الـ script
5. لو اشتغلت الـ alert في المتصفح، يبقى الثغرة مؤكدة

## الفرق عن `document.write`

- `document.write` → بيقبل `<script>` عادي
- `innerHTML` → **لازم** تستخدم تقنية بديلة زي `onerror`/`onload` مع عناصر زي `img` أو `iframe`، لأنه بيرفض تنفيذ `<script>` أو أحداث `onload` بتاعة `svg`
