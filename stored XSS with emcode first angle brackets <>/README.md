# شرح شامل: Stored XSS اللي كنا شغالين عليها (نظام التعليقات)

## السياق الكامل

كنا شغالين على **Stored DOM XSS** في نظام تعليقات، موجود في الكود ده:

```js
function loadComments(postCommentPath) {
    ...
    function escapeHTML(html) {
        return html.replace('<', '&lt;').replace('>', '&gt;');
    }

    function displayComments(comments) {
        ...
        if (comment.website) {
            let websiteElement = document.createElement("a");
            websiteElement.setAttribute("id", "author");
            websiteElement.setAttribute("href", comment.website);  // ⚠️ من غير تعقيم
            firstPElement.appendChild(websiteElement)
        }
        ...
        commentBodyPElement.innerHTML = escapeHTML(comment.body);  // معقّم، بس بشكل ناقص
    }
}
```

## اكتشفنا نقطتين ضعف مختلفتين

### النقطة الأولى: حقل `website` — مفيش تعقيم خالص

```js
websiteElement.setAttribute("href", comment.website);
```

القيمة دي بتتحط مباشرة في `href` من غير أي معالجة.

**حاولنا نستغلها بـ:**

```
javascript:alert(document.domain)
```

**لكن اتصدّينا** — لما بعتنا الطلب عن طريق Burp Repeater، السيرفر رجّع:

```
HTTP/2 400 Bad Request
"Invalid website."
```

يعني فيه **server-side validation محكم** بيرفض أي قيمة مش بتبدأ بـ `http:` أو `https:` فعليًا (مش بس client-side `pattern` زي ما كنا متخيلين الأول). جربنا كذا تقنية تحايل (newline injection، إلخ) وكلها فشلت. **الطريق ده اتقفل.**

### النقطة الثانية: حقل `comment` (نص التعليق) — تعقيم ناقص (الحل الناجح) ✅

```js
function escapeHTML(html) {
    return html.replace('<', '&lt;').replace('>', '&gt;');
}
```

اكتشفنا إن `.replace()` من غير `/g` flag **بتستبدل أول تطابق بس**، مش كل التطابقات.

**استغلينا كده:**

```html
<img src=1><img src=1 onerror=alert(document.domain)>
```

**إزاي بتشتغل:**

1. أول `<` و أول `>` (بتوع الصورة الأولى) بتتشفر: `&lt;img src=1&gt;`
2. القوسين التانيين (بتوع الصورة الثانية اللي فيها الـ payload الحقيقي) **بيفلتوا من غير تشفير خالص**
3. النتيجة: `&lt;img src=1&gt;<img src=1 onerror=alert(document.domain)>`
4. العنصر الثاني بيتفسّر كـ `<img>` حقيقي، الصورة بتفشل تحمّل (`src=1` مش رابط صحيح)، فـ `onerror` بيشتغل **تلقائيًا من غير أي تفاعل من المستخدم**

## ليه الثغرة دي "Stored" بالذات

لأن التعليق بيتحفظ في السيرفر (عن طريق POST request فيه CSRF token صحيح)، وبعد كده **أي حد يفتح الصفحة** (مش بس اللي بعت التعليق) هيشوف الـ payload وينفّذ عنده — من غير ما يحتاج يضغط على لينك خارجي أو حاجة.

## باقي الرحلة

- اتكلمنا عن الـ **CSRF token** وأكدنا إنه مش عائق — لأنك بتاخده من جلستك الشخصية الحقيقية وبتعدّل بس حقل واحد قبل ما تبعت الطلب
- اتكلمنا عن تقنيات بديلة زي `print()` كـ بديل لـ `alert()` في إثبات الثغرة (PoC)

## الحالة النهائية

- حقل **website**: محمي بإحكام من السيرفر (رفضنا)
- حقل **comment**: عرضة للاستغلال بسبب ثغرة في دالة `escapeHTML` الناقصة (ده اللي نجحنا فيه)

هل عايز تكمل معايا خطوات تجربة الـ payload ده فعليًا في Burp على حقل الـ `comment`؟
