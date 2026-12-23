---
category: general
date: 2026-12-20
description: Learn how to create Excel workbook Python, insert dates, format cells
  with mm/dd/yyyy, color cells based on date, and save workbook as XLSX.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook python
- color cells based on date
- save workbook as xlsx
- insert dates into excel cells
- format cells with mm/dd/yyyy
language: ar
lastmod: 2026-12-20
og_description: إنشاء مصنف إكسل باستخدام بايثون، إدراج تواريخ، تطبيق تنسيق mm/dd/yyyy،
  تلوين الخلايا بناءً على التاريخ وحفظه كملف XLSX – دليل كامل خطوة بخطوة.
og_image_alt: Screenshot of an Excel sheet where rows are colored pink for dates that
  fall on yesterday
og_title: إنشاء مصنف إكسل في بايثون – إضافة تواريخ، تنسيق، وتلوين الخلايا
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Learn how to create Excel workbook Python, insert dates, format cells
    with mm/dd/yyyy, color cells based on date, and save workbook as XLSX.
  headline: How to create Excel workbook in Python and format dates
  type: TechArticle
- description: Learn how to create Excel workbook Python, insert dates, format cells
    with mm/dd/yyyy, color cells based on date, and save workbook as XLSX.
  name: How to create Excel workbook in Python and format dates
  steps:
  - name: Open `TimePeriodExample.xlsx` in Microsoft Excel or LibreOffice Calc.
    text: Open `TimePeriodExample.xlsx` in Microsoft Excel or LibreOffice Calc.
  - name: Check that cells `I19` and `K20` display dates in the `mm/dd/yyyy` format.
    text: Check that cells `I19` and `K20` display dates in the `mm/dd/yyyy` format.
  - name: If one of the dates equals yesterday’s date, the cell background should
      be pink.
    text: If one of the dates equals yesterday’s date, the cell background should
      be pink.
  - name: The label “Yesterday” appears in cell `I20`.
    text: The label “Yesterday” appears in cell `I20`.
  type: HowTo
tags:
- Python
- Excel automation
- Aspose.Cells
- Date formatting
title: كيفية إنشاء مصنف إكسل في بايثون وتنسيق التواريخ
url: /ar/python/formatting/how-to-create-excel-workbook-in-python-and-format-dates/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية إنشاء مصنف Excel في Python وتنسيق التواريخ

إذا كنت بحاجة إلى **إنشاء مصنف Excel Python** وتطبيق إشارات بصرية بناءً على التواريخ، يوضح لك هذا الدليل الخطوات الدقيقة. ستتعرف على كيفية إدراج تواريخ في خلايا Excel، تنسيق تلك الخلايا بـ `mm/dd/yyyy`، تلوين الخلايا بناءً على التاريخ، وأخيرًا **حفظ المصنف بصيغة XLSX**.

التعامل مع التواريخ في جداول البيانات هو مطلب شائع للتقارير، لوحات المعلومات، والتحقق من صحة البيانات. بنهاية هذا الدرس ستحصل على سكريبت جاهز للتنفيذ ينتج مصنفًا يتم تمييز تواريخ الأمس فيه باللون الوردي، مما يجعل الاتجاهات مرئية فورًا.

## المتطلبات المسبقة

قبل أن تبدأ، تأكد من وجود ما يلي:

* Python 3.8+ مثبت  
* حزمة `aspose-cells` للـ Python (المكتبة التجارية المستخدمة في المثال)  
* إلمام أساسي بدوال Python والبرمجة الكائنية  

يمكنك تثبيت حزمة Aspose.Cells باستخدام pip:

```bash
pip install aspose-cells
```

> **ملاحظة:** يقدم Aspose.Cells وضع تقييم مجاني يعمل بدون ترخيص لأغراض الاختبار.

## الخطوة 1: إعداد هيكل المشروع

أنشئ مجلدًا جديدًا للدليل، مثلاً `excel_date_demo`. داخل هذا المجلد أضف ملفًا باسم `main.py`. عزل السكريبت يجعل تشغيله وإعادة استخدامه أمرًا سهلًا.

```text
excel_date_demo/
├── main.py
└── README.md   # optional documentation
```

## الخطوة 2: إنشاء مصنف Excel في Python

الخطوة العملية الأولى هي **إنشاء مصنف Excel Python** باستخدام Aspose.Cells. كائن `Workbook` يمثل الملف بالكامل، والورقة الأولى جاهزة لإدخال البيانات.

```python
# main.py
from aspose.cells import Workbook, FormatConditionType, BackgroundType, TimePeriodType, SaveFormat
from aspose.pydrawing import Color
from datetime import datetime

# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.worksheets[0]
```

إنشاء المصنف بهذه الطريقة يمنحك تحكمًا كاملًا في الأوراق، الخلايا، والتنسيق دون الحاجة لتشغيل Excel نفسه.

## الخطوة 3: إدراج تواريخ في خلايا Excel

بعد ذلك، **إدراج تواريخ في خلايا Excel**. يكتب المثال تاريخين تجريبيين—30 يوليو 2008 و3 أغسطس 2008—في الخلايا `I19` و `K20`. يمكنك توسيع القاموس بأي تاريخ تحتاجه.

```python
# Insert sample dates and apply a standard date number format (mm/dd/yyyy)
sample_dates = {
    "I19": datetime(2008, 7, 30),
    "K20": datetime(2008, 8, 3)
}

for address, date_value in sample_dates.items():
    cell = worksheet.cells[address]
    cell.put_value(date_value)          # place the datetime object
    style = cell.get_style()
    style.number = 30                    # 30 = "mm/dd/yyyy"
    cell.set_style(style)                # apply the mm/dd/yyyy format
```

السطر `style.number = 30` يطبق متطلب **تنسيق الخلايا بـ mm/dd/yyyy**، مما يضمن أن Excel يعرض التاريخ بالصيغة المطلوبة بالضبط.

## الخطوة 4: تعريف تنسيق شرطي لتلوين الخلايا بناءً على التاريخ

الآن نتعامل مع متطلب **تلوين الخلايا بناءً على التاريخ**. يدعم Aspose.Cells أنواعًا من التنسيق الشرطي، بما في ذلك `TIME_PERIOD`. سنُبرز أي خلية تحتوي على تاريخ يطابق “الأمس”.

```python
# Add a Time‑Period conditional format (Yesterday) to the range I19:K20
cond_range = worksheet.conditional_formattings.add_range("I19:K20")
cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
condition = cond_range[cond_index]

# Define the visual style applied when the condition matches
condition.style.background_color = Color.pink
condition.style.pattern = BackgroundType.SOLID
condition.time_period = TimePeriodType.YESTERDAY
```

السطر `condition.time_period = TimePeriodType.YESTERDAY` يخبر Excel بتقييم كل خلية في النطاق وتطبيق خلفية وردية عندما يساوي التاريخ تاريخ الأمس.

### تسمية اختيارية للتوضيح

إضافة تسمية تساعد القارئ على فهم سبب تلوين الخلية.

```python
# Optional: add a label indicating the condition
worksheet.cells["I20"].put_value("Yesterday")
```

## الخطوة 5: ضبط عرض الأعمدة تلقائيًا لتظهر الخلايا المنسقة بالكامل

قد يقتطع Excel محتوى الخلية إذا كان عرض العمود ضيقًا. الضبط التلقائي يضمن ظهور التواريخ والخلفية الورديّة بالكامل.

```python
# Auto‑fit column L (index 12) to show the formatted cells
worksheet.auto_fit_column(12)
```

## الخطوة 6: حفظ المصنف بصيغة XLSX

أخيرًا، **حفظ المصنف بصيغة XLSX**. اختر دليلًا لديك صلاحية كتابة فيه؛ سيطبع السكريبت المسار الكامل بمجرد الحفظ.

```python
# Save the workbook
output_path = "TimePeriodExample.xlsx"   # adjust path as needed
workbook.save(output_path, SaveFormat.XLSX)

print(f"Workbook saved to: {output_path}")
```

تشغيل `main.py` ينشئ الملف `TimePeriodExample.xlsx` في نفس المجلد. عند فتح الملف في Excel ستظهر التاريخين، كلاهما منسقًا بـ `mm/dd/yyyy`. إذا كان أحدهما يطابق تاريخ الأمس، ستظهر خلفية الخلية باللون الوردي.

## الخطوة 7: التحقق من النتيجة

لتأكيد أن كل شيء عمل كما هو متوقع:

1. افتح `TimePeriodExample.xlsx` في Microsoft Excel أو LibreOffice Calc.  
2. تأكد من أن الخلايا `I19` و `K20` تعرض التواريخ بصيغة `mm/dd/yyyy`.  
3. إذا كان أحد التاريخين يساوي تاريخ الأمس، يجب أن تكون خلفية الخلية وردية.  
4. تظهر التسمية “Yesterday” في الخلية `I20`.

إذا لم تظهر الألوان، تأكد من أن نطاق التنسيق الشرطي (`I19:K20`) يغطي الخلايا المستهدفة وأن الثابت `TimePeriodType.YESTERDAY` مضبوط بشكل صحيح.

## الاختلافات الشائعة وحالات الحافة

| الحالة | التعديل |
|-----------|------------|
| **نطاق تاريخ مختلف** | غيّر سلسلة النطاق في `add_range("I19:K20")` لتتناسب مع بياناتك. |
| **فترات زمنية أخرى** | استبدل `TimePeriodType.YESTERDAY` بـ `TODAY`، `LAST_WEEK`، `NEXT_MONTH`، إلخ. |
| **ألوان متعددة** | أضف شروطًا إضافية إلى نفس `cond_range` بقيم `background_color` مختلفة. |
| **مجموعات بيانات كبيرة** | قم بالتكرار عبر الصفوف برمجيًا وطبق التنسيق الشرطي على العمود بأكمله (مثال: `"A2:A1000"`). |
| **بدون ترخيص Aspose** | وضع التقييم يعمل، لكن سيظهر علامة مائية في الملف المحفوظ. احصل على ترخيص للاستخدام الإنتاجي. |

## نصيحة احترافية: إعادة استخدام منطق التنسيق

إذا كنت بحاجة لتطبيق قاعدة **تلوين الخلايا بناءً على التاريخ** نفسها عبر أوراق عمل متعددة، قم بتغليف المنطق في دالة:

```python
def apply_yesterday_highlight(worksheet, address_range):
    cond_range = worksheet.conditional_formattings.add_range(address_range)
    cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
    condition = cond_range[cond_index]
    condition.style.background_color = Color.pink
    condition.style.pattern = BackgroundType.SOLID
    condition.time_period = TimePeriodType.YESTERDAY
```

استدعِ `apply_yesterday_highlight(worksheet, "I19:K20")` أينما احتجت القاعدة.

## الخلاصة

أنت الآن تعرف كيف **تنشئ مصنف Excel Python**، **تدخل تواريخ في خلايا Excel**، **تنسق الخلايا بـ mm/dd/yyyy**، **تلون الخلايا بناءً على التاريخ**، و**تحفظ المصنف بصيغة XLSX** باستخدام Aspose.Cells. يعمل السكريبت الكامل دون الحاجة لتثبيت Excel خارجي ويُنتج ملفًا احترافيًا جاهزًا للتقارير أو للأتمتة الإضافية.

بعد ذلك، استكشف المواضيع ذات الصلة مثل:

* إضافة مخططات تتفاعل مع التنسيق الشرطي  
* تصدير المصنف إلى PDF باستخدام `SaveFormat.PDF`  
* استخدام بدائل مفتوحة المصدر مثل `openpyxl` للتنسيق الأساسي  

جرّب نطاقات تواريخ مختلفة، ألوانًا مختلفة، وقواعد شرطية متنوعة لتلائم حالتك الخاصة. برمجة سعيدة!

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات التي تم توضيحها في هذا الدليل. كل مورد يتضمن أمثلة شاملة مع شروح خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف نهج تنفيذ بديلة في مشاريعك.

- [Create Excel Workbook Python with Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-with-aspose-cells/)
- [Create Excel Workbook Python – Step‑by‑Step Guide with Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-step-by-step-guide-with-aspose/)
- [Create Excel Workbook Python – Full Guide with Aspose.Cells](/cells/english/python/formatting/create-excel-workbook-python-full-guide-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}