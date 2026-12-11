# وظيفة الأسبوع الأول – هندسة الأوامر

## الأمر 1 – تحويل كود الرواتب إلى OOP مقاونية بين نموذجين ChatGPT AND Gemini

### الأمر الضعيف

حوّل هالكود لـ OOP.

### ملخّص الرد الأول:

- ChatGPT حوّل الكود إلى صنف أساسي مجرّد اسمه `Employee` وصنفين للدوام الكامل والجزئي. كل صنف بيحسب الراتب بطريقته عبر `calculate_salary()`.
- Gemini كمان أنشأ صنفين للدوام الكامل والجزئي، وسمّى أجر الساعة `HOURLY_RATE` وفصل طباعة الرواتب بدالة `print_salaries()`.
- لاحظت إنّ النموذجين حافظوا على نفس الرواتب. الفرق إنّ ChatGPT فرض على كل صنف فرعي يعرّف دالة حساب الراتب، أمّا بحل Gemini فإذا نسي المطوّر يعرّفها بيظهر الخطأ وقت استدعائها.

### الأمر المحسّن

أرسلتُ أمر المتابعة التالي في نفس المحادثة مع ChatGPT:

> Act as a senior Python engineer reviewing your previous payroll solution. Keep the abstract `Employee` class and the polymorphic `calculate_salary()` methods you already implemented.
>
> Give the hourly rates and the full-time bonus meaningful constant names. Preserve the original salary results for Ahmad, Sarah, and Omar.
>
> Show the revised code first. Then add a short before-and-after table comparing the coach’s original parallel-list script with the revised OOP design. Include one row explaining how I could add a new employee type with its own salary formula without changing the existing classes or the payroll loop.

### ملخّص الرد الجديد

- أعطى ChatGPT أجر الساعة اسم `HOURLY_RATE` والمكافأة اسم `FIXED_BONUS`، وجمع طباعة الرواتب في دالة `print_payroll()`.
- بقيت نتائج حساب الرواتب نفسها: `Ahmad 4500`، `Sarah 1600`، `Omar 4250`.
- عرض الكود أولًا، ثم جدولًا يقارن الحلّ الأصلي بالتصميم الجديد. وشرح كيف يمكن إضافة `ContractorEmployee` بتعريف `calculate_salary()` فيه وإضافة موظف من هذا النوع إلى القائمة.

### شو لاحظت؟ شو عدّلت؟ وليش صار الأمر أفضل؟

لاحظت أن الرد الأول طبّق الصنف المجرّد وتعدّد الأشكال بالفعل، لكن معنى الأرقام `25` و`20` و`500` كان يحتاج إلى قراءة المعادلات لفهمه. لذلك طلبت تسمية أجر الساعة والمكافأة، وحدّدت شكل الرد المطلوب: الكود أولًا ثم جدول قبل/بعد. صارت المعادلات أسهل للقراءة، ووضّح الجدول كيف أضيف نوع موظف جديد مع إبقاء حلقة الرواتب كما هي.

## الأمر 2 – تحسين كفاءة خوارزمية Two Sum

### الأمر الضعيف

سرع هاد الكود.

### ملخّص الرد الأول

استخدم ChatGPT قاموسًا لتخزين الأرقام ومواقعها، ومرّ على القائمة مرة واحدة من اليمين لليسار. أعطى المثال النتيجة `[0, 1]`. الرد احتوى على الكود ومثال واحد، وبقيت مقارنة التعقيد واختبارات الحالات الخاصة.

### الأمر المحسّن

> Review your previous Python solution for two_sum. Keep the one-pass approach using a dictionary (dict) as a hash map, with O(n) average time complexity.
>
> Return two distinct indices whose values add up to target. Return None if no pair exists. If several pairs are valid, return the same pair as the original nested-loop code.
>
> Present your answer in this order:
>
> 1.  Show the complete function.
> 2.  Provide a short table comparing the time complexity and extra space of the original and optimized solutions. Briefly explain why each differs.
> 3.  Write one Python assert test for each case: an empty list, a non-empty list with no solution, negative numbers, and a repeated number at two different indices. Add one test for multiple valid pairs: two_sum([1, 2, 3, 4], 5) should return [0, 3].

### ملخّص الرد الجديد

عرض ChatGPT الدالة باستخدام `dict` وبمرور واحد على القائمة، ثم قارن الوقت والذاكرة في جدول. الحل الأصلي يستغرق `O(n²)` في أسوأ حالة ويستخدم ذاكرة إضافية `O(1)`. الحل المحسّن يستغرق `O(n)` بالمتوسط ويستخدم ذاكرة إضافية تصل إلى `O(n)`. أضاف خمسة اختبارات `assert` تغطّي القائمة الفارغة، وعدم وجود حل، والأعداد السالبة، والرقم المكرّر، ووجود أكثر من زوج صحيح.

### شو لاحظت؟ شو عدّلت؟ وليش صار الأمر أفضل؟

الرد الأول حقّق هدف السرعة، لكنّه عرض مثالًا واحدًا فقط. لذلك طلبت جدولًا يوضّح كلفة التسريع بالذاكرة، واختبارات أقدر أتحقّق فيها من سلوك الدالة. مثلًا، في القائمة `[1, 2, 3, 4]` والهدف `5`، في زوجان صحيحان. حدّدت إنّي بدي نفس اختيار الكود الأصلي، وأكّد الاختبار أنّ الدالة ترجع الفهرسين `[0, 3]`.

## الأمر 3 – تحسين استعلام عرض أحدث السجلات في مشروع الأرشفة

تمرين من دراستي لمشروع الأرشفة، مبني على جدول `archive_list` في ملف `otas_db.sql`. الهدف هو عرض أحدث خمسة سجلات أُضيفت إلى الأرشيف خلال عام 2022.

### الأمر الضعيف

حسّن أداء هالاستعلام.

```sql
SELECT *
FROM archive_list
WHERE YEAR(date_created) = 2022
ORDER BY date_created DESC, id DESC
LIMIT 5;
```

### ملخّص الرد الأول

استبدل ChatGPT شرط `YEAR(date_created) = 2022` بمجال يبدأ من `2022-01-01` ويشمل التواريخ السابقة لـ `2023-01-01`. حافظ على ترتيب أحدث خمسة سجلات، واقترح فهرسًا على `(date_created, id)` وشرح كيف أتحقّق من اختياره باستخدام `EXPLAIN`. بقي الاستعلام يعرض كل الأعمدة لأنّي ما حدّدت شو بتحتاج صفحة الأرشيف.

### الأمر المحسّن

> Refine the previous query for an archive listing page using MariaDB 10.4.19. For this exercise, assume archive_list has 5 million rows.
>
> Return the five records most recently added during 2022. Filter on date_created using >= '2022-01-01' and < '2023-01-01'. Select only id, archive_code, title, and date_created. Sort by date_created DESC, id DESC so ties are resolved consistently.

> Show the optimized SELECT, one CREATE INDEX statement, and exactly three short explanation points. Explain (1) how the date range helps index use compared with YEAR(date_created), (2) why the listing needs only the four selected columns, and (3) how the proposed index supports this query.

### ملخّص الرد الجديد

حدّد ChatGPT الأعمدة الأربعة المطلوبة لصفحة الأرشيف: `id` و`archive_code` و`title` و`date_created`. استخدم مجالًا زمنيًا يشمل سنة 2022 كاملة، ورتّب السجلات من الأحدث للأقدم، مع تقديم `id` الأكبر عند تساوي وقت الإضافة. اقترح فهرسًا على `(date_created, id)` وشرح فائدته، ثم أعطاني أمر `EXPLAIN SELECT` لفحص الفهرس الذي تختاره قاعدة البيانات في عمود `key`.

### شو لاحظت؟ شو عدّلت؟ وليش صار الأمر أفضل؟

الرد الأول حسّن شرط التاريخ واقترح فهرسًا، لكنّه أبقى `SELECT *`. بالأمر المحسّن حدّدت الأعمدة التي تحتاجها صفحة الأرشيف، ونسخة MariaDB، وافترضت خمسة ملايين سجل لأغراض التمرين. صار الاستعلام يرجّع بيانات العرض المطلوبة فقط، وحصلت على أمر جاهز لفحص خطة التنفيذ.

## الأمر 4 – تحليل سجلّ نظام الطباعة الجامعي باستخدام Gemini

استخدمتُ ملفًا تدريبيًا اسمه `campus_print.log` يسجّل أحداث ثلاث خدمات: استقبال طلبات الطباعة (`queue`)، وتجهيز المستندات (`renderer`)، وتشغيل الطابعات (`printer`).

### الأمر الضعيف

أرفقتُ ملف السجلّ وكتبتُ:

> شو المشاكل اللي مبينة بهالسجل؟

### ملخّص الرد الأول

ميّز Gemini بين تحذير انخفاض الورق (`PAPER_LOW`) والأخطاء، وشرح أربع مشكلات: غياب الخط `CampusSerif`، وانحشار الورق، وتعطّل مخزن المهام، ورفض ملف PDF غير صالح. وربط الأحداث برقم الطلب؛ مثلًا، تتبّع `J106` من انحشار الورق حتى اكتمال طباعة صفحتين. عرض النتائج كشرح نصّي، من دون حقل موحّد يبيّن عدد أسطر كل خطأ.

### الأمر المحسّن

> Analyze the same campus printing log from the `queue`, `renderer`, and `printer` services. Include only lines whose log level is `ERROR`. Group them by service and error code. For each group, count the matching log lines.
>
> Assign severity based on the recorded impact: `high` for `all_submissions_blocked`, `medium` for `device_paused`, and `low` for `job_rejected`. Sort the groups by severity first, then by count in descending order.
>
> Return only a valid JSON array, with no Markdown fences or surrounding text. Each object must contain `service`, `error_code`, `count`, `impact`, `severity`, and `possible_cause`. Give one plausible cause per group, clearly phrased as a hypothesis.

### ملخّص الرد الجديد

أعاد Gemini مصفوفة JSON صالحة، وجمّع أسطر `ERROR` حسب الخدمة ورمز الخطأ. طابقت الأعداد السجلّ: `STORE_UNAVAILABLE` مرتين، و`PAPER_JAM` مرتين، و`FONT_MISSING` ثلاث مرات، و`INVALID_PDF` مرة واحدة. المجموع 8 أسطر خطأ. وضع عطل مخزن الطباعة أولًا لأنّه منع استقبال جميع الطلبات.

### شو لاحظت؟ شو عدّلت؟ وليش صار الأمر أفضل؟

الرد الأول ساعدني أفهم شو صار للطلبات. بالأمر المحسّن حدّدت شو ينعدّ بالضبط: كل سطر بمستوى `ERROR`. مثلًا، ظهور عطل التخزين بسطرين بيعطيني `count = 2`، وممكن السطران يوصفوا نفس الانقطاع. وحدّدت ترتيب الخطورة وحقول JSON، فصار فيني أراجع الأعداد والترتيب مقابل السجلّ. لاحظت أيضًا أنّ Gemini قدّم أكثر من سبب محتمل لبعض الأخطاء رغم أنّي طلبت فرضية واحدة لكل مجموعة.

## الأمر 5 – فهم سلوك `append()` في قوائم Python باستخدام Gemini

### الأمر الضعيف

> ليش هالكود عم يطبع `None`؟

```python
documents = ["report.pdf"]
documents = documents.append("notes.pdf")
print(documents)
```

### ملخّص الرد الأول

شرح Gemini إنّ `append()` أضافت `"notes.pdf"` للقائمة الأصلية ورجّعت `None`. وبسبب الإسناد `documents = documents.append("notes.pdf")`، صار المتغيّر `documents` يشير إلى `None`، وهي القيمة اللي طبعها الكود.

صحّح Gemini السطر إلى `documents.append("notes.pdf")`، ووضّح إنّ `print(documents)` بعدها بتطبع `['report.pdf', 'notes.pdf']`.

### الأمر المحسّن

> Act as a Python tutor. I’m a beginner learning about lists. Use my `documents` example to show what `append()` changes and what it returns. Store the return value in `result`. Print `documents` and `result` on separate lines and show the exact output. Then explain in two short sentences why my original code printed `None`.

### ملخّص الرد الجديد

خزّن Gemini القيمة اللي رجّعتها `append()` بمتغيّر اسمه `result`، ثم طبع `documents` و`result` على سطرين. عرض الناتج التالي:

```text
['report.pdf', 'notes.pdf']
None
```

السطر الأول بيبيّن إنّ `"notes.pdf"` انضافت للقائمة، والسطر التاني بيبيّن إنّ القيمة اللي رجّعتها `append()` هي `None`.

### شو لاحظت؟ شو عدّلت؟ وليش صار الأمر أفضل؟

الرد الأول شرح سبب الخطأ وعطاني التصحيح. بالأمر المحسّن طلبت تخزين القيمة الراجعة بمتغيّر منفصل وطباعة القيمتين. هيك صار فيني أشوف بنفس المثال شو صار للقائمة وشو رجّعت الدالة، وأفهم ليش كتبت `documents.append("notes.pdf")` لحالها بالتصحيح.
