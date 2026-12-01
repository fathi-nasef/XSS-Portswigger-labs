# شرح: Reflected DOM XSS عبر `eval()` باستخدام Payload من غير أقواس `()`

## السياق

دي امتداد لنفس الثغرة اللي شرحناها في الكود اللي فيه `eval()` — بس هنا بنفترض سيناريو أصعب شوية: إن التطبيق أو جدار حماية (WAF) بيعمل **فلترة لعلامات الأقواس `(` و`)`**، فالطرق العادية اللي بتستدعي دالة زي `alert(document.domain)` مش هتعدي.

## الكود الأصلي (نفس الكود اللي اتكلمنا عنه)

```js
function search(path) {
    var xhr = new XMLHttpRequest();
    xhr.onreadystatechange = function() {
        if (this.readyState == 4 && this.status == 200) {
            eval('var searchResultsObj = ' + this.responseText);
            displaySearchResults(searchResultsObj);
        }
    };
    xhr.open("GET", path + window.location.search);
    xhr.send();
    ...
}
```

### تذكير بالمصدر والمِصرف

- **المصدر (Source):** `window.location.search` — بتتبعت كاملة للسيرفر
- **المِصرف (Sink):** `eval('var searchResultsObj = ' + this.responseText)` — بينفذ أي كود JS موجود جوه رد السيرفر، لأن السيرفر بيعمل echo لمصطلح البحث (`searchTerm`) جوه الـ JSON response من غير تعقيم كافي

## ليه الـ Payloads العادية (اللي فيها أقواس) ممكن تفشل

الـ payloads اللي استخدمناها قبل كده:

```js
";alert(document.domain)//
```

بتعتمد على استدعاء الدالة `alert` بالطريقة التقليدية — يعني اسم الدالة متبوع بقوسين `()` فيهم الـ argument.

**المشكلة:** لو التطبيق أو أي طبقة حماية (WAF، أو فلتر مخصص في الكود) بتفحص وتمنع أو تحذف أي string فيها `(` أو `)`، الـ payload ده **مش هيوصل كامل للسيرفر أصلًا**، أو هيتحذف منه الجزء الخطير، وبالتالي الهجوم هيفشل حتى لو الـ `eval()` نفسه موجود وقابل للاستغلال.

## الحل: استدعاء الدالة من غير أقواس خالص

### التقنية: Tagged Template Literals

JavaScript بتدعم ميزة اسمها **tagged template literal** — صيغة خاصة بتسمح لك تستدعي دالة وتمررلها نص، باستخدام علامات الـ backtick (`` ` ``) بدل الأقواس العادية:

```js
alert`document.domain`
```

ده **مكافئ تمامًا** لـ:

```js
alert(document.domain)
```

لكن من غير أي قوس `(` أو `)` خالص! الـ JavaScript engine بيتعرف على الصيغة دي ويستدعي الدالة تلقائيًا ويمرر لها محتوى الـ template كـ argument.

## الـ Payload الكامل

```
";alert`document.domain`//
```

## تتبع الـ Payload خطوة بخطوة

### 1. إرسال الـ Payload

بيتبعت كـ باراميتر بحث في الـ URL:

```
https://vulnerable-website.com/?search=";alert`document.domain`//
```

### 2. السيرفر بيعمل echo للقيمة

بما إن الـ endpoint بيرجّع الـ searchTerm زي ما هو جوه الـ JSON:

```json
{"searchTerm":"";alert`document.domain`//","results":[]}
```

### 3. القيمة بتتحط جوه الـ `eval()`

```js
eval('var searchResultsObj = ' + '{"searchTerm":"";alert`document.domain`//","results":[]}');
```

يعني الكود الفعلي اللي هينفذ هو:

```js
var searchResultsObj = {"searchTerm":"";alert`document.domain`//","results":[]}
```

payload lab in portswiger
```js
\"};alert(1)//
```
### 4. تفسير الـ JavaScript Engine للكود

- `{"searchTerm":""` → بداية تعريف object، والقيمة فاضية (الـ quotes اتقفلت بسرعة بسبب علامة الاقتباس اللي حقناها)
- `;` → بتنهي الجملة الحالية (حتى لو الـ object مش مكتمل syntactically، الـ `;` بتقفل الجملة دي وتبدأ جملة جديدة)
- `` alert`document.domain` `` → استدعاء الدالة `alert` بصيغة الـ tagged template، بيتنفذ فورًا وتظهر الـ alert
- `//` → بتحول باقي السطر (`","results":[]}`) لتعليق، فيتجاهله الـ parser تمامًا ومايسببش أي syntax error

## ليه الطريقة دي بتنجح تقنيًا

النقطة الجوهرية: الـ JS parser مابيحتاجش شكل معين من الأقواس عشان "يفهم" إن فيه استدعاء دالة — المهم إن الـ **syntax** يكون مفهوم وصحيح. وTagged template literals هي جزء أصيل من لغة JavaScript (مش حيلة أو bug)، فبتشتغل في أي محرك JS حديث من غير أي مشكلة.

## طريقة الاختبار العملي

1. ابعت قيمة اختبار عشوائية في باراميتر البحث، وتأكد إنها بترجع (reflected) جوه الـ JSON response
2. افحص هل فيه فلترة شكلية على الأقواس `(` `)` عن طريق إرسال payload فيه أقواس عادية وشوف لو اتحذفت أو اتعدلت
3. لو تأكدت إن الأقواس ممنوعة، جرب الـ payload البديل باستخدام backticks
4. استخدم Burp Repeater لتجربة الطلب وفحص الـ response
5. أكّد النجاح في متصفح حقيقي — المفروض تظهر alert فيها الـ domain بتاع الموقع

## مقارنة شاملة مع التقنيات التانية اللي اتكلمنا عنها

|التقنية|بتحتاج أقواس؟|مناسبة لإيه بالظبط|
|---|---|---|
|`'-alert(document.domain)-'`|أيوه|كسر string جوه سياق حسابي|
|`';alert(document.domain)//`|أيوه|استدعاء مباشر جوه سياق JS عادي|
|`onerror=alert;throw 1`|لأ|سياق attributes (event handlers) تحديدًا|
|`` alert`document.domain` ``|لأ|أي سياق JS عادي، بما فيه جوه `eval()` — بديل مباشر لأي استدعاء دالة بقوسين|

## الدرس المستفاد

الثغرة الأساسية هنا برضو هي **استخدام `eval()` بدل `JSON.parse()`** — ده السبب الجذري. لكن الدرس الإضافي المهم هنا: حتى لو التطبيق حاول يحميك بفلترة شكليات معينة زي الأقواس، JavaScript كلغة فيها **طرق بديلة كتير لتنفيذ نفس المنطق** (زي tagged templates هنا)، فالاعتماد على فلترة حروف معينة كطبقة حماية وحيدة مش كافي أبدًا — الحل الحقيقي هو تجنب استخدام `eval()` من الأساس.
