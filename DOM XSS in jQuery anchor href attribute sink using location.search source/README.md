
## السياق في المستند الأصلي

دي جزء من قسم "**DOM XSS in jQuery**" — يعني ثغرات DOM XSS اللي بتحصل بسبب استخدام مكتبة jQuery بشكل غير آمن.

## الفكرة

jQuery فيها دالة اسمها `attr()` بتستخدم لتغيير قيمة attribute في عنصر HTML. المشكلة إن لو التطبيق بياخد بيانات من مصدر يتحكم فيه المستخدم (زي الـ URL) ويحطها في `attr()` من غير تعقيم، ممكن تستغلها.

## المثال من المستند

```js
$(function() {
    $('#backLink').attr("href", (new URLSearchParams(window.location.search)).get('returnUrl'));
});
```

### تفكيك الكود:

- `window.location.search` → ده بياخد الـ query string من الـ URL (يعني الجزء بعد الـ `?`)
- `.get('returnUrl')` → بيستخرج قيمة الباراميتر اللي اسمه `returnUrl`
- `$('#backLink').attr("href", ...)` → بيحط القيمة دي مباشرة جوه الـ `href` بتاع عنصر الـ anchor (`<a>`) اللي الـ id بتاعه `backLink`

### ليه الموضوع خطير؟

الـ `href` بتاع أي `<a>` ممكن يقبل بروتوكول `javascript:` بدل رابط عادي. يعني لو المهاجم حط:

```
?returnUrl=javascript:alert(document.domain)
```

الكود هيحط القيمة دي في الـ `href` زي ما هي، فيبقى الـ HTML كده:

```html
<a id="backLink" href="javascript:alert(document.domain)">
```

### الاستغلال الفعلي

- لازم الضحية **يضغط على اللينك** (الـ "back link") بعد ما الـ JavaScript يغيّر قيمة الـ `href`
- لما يضغط، المتصفح هينفذ الكود بدل ما يروح لصفحة تانية

## ليه النوع ده مهم

- ده مثال كويس إزاي مكتبات زي jQuery بتوفر "sinks" إضافية (نقط خطيرة) غير الـ sinks الأساسية بتاعة JavaScript العادية زي `innerHTML`.
- بيوضح إن مش بس `<script>` و `innerHTML` هم الخطر — أي attribute ممكن ينفذ كود لو كانت قيمته بروتوكول قابل للتنفيذ زي `javascript:`.

## الفرق عن المثال اللي اتكلمنا عنه قبل كده

المثال اللي بعتهولي إنت فيه الباراميتر اسمه `returnPath` بدل `returnUrl` — بس **نفس المنطق بالظبط**، لأن المصدر (source) والمصرف (sink) والطريقة متطابقين تمامًا.
