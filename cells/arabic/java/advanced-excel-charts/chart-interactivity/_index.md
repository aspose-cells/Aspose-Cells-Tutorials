---
date: 2026-12-28
description: تعلم كيفية إضافة تلميحات الأدوات، وعلامات البيانات، وتغيير نوع المخطط
  في مخططات Excel باستخدام Aspose.Cells for Java – دليل خطوة بخطوة مع أمثلة تفاعلية.
images:
- /java/advanced-excel-charts/chart-interactivity/og-image.png
keywords:
- how to add tooltips
- how to change chart
- add data labels excel
- how to add labels
- export chart to html
lastmod: 2026-12-28
linktitle: تغيير نوع مخطط Excel
og_description: تعلم كيفية إضافة تلميحات الأدوات، وعلامات البيانات، وتغيير نوع المخطط
  في مخططات Excel باستخدام Aspose.Cells for Java – دليل مفصل خطوة بخطوة يوضح لك كيفية
  إنشاء مخططات تفاعلية جاهزة للتصدير للوحة معلومات الويب.
og_image_alt: 'Developer guide: Adding tooltips and data labels to Excel charts with
  Aspose.Cells for Java'
og_title: كيفية إضافة تلميحات الأدوات وعلامات البيانات إلى مخططات Excel في Java
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Learn how to add tooltips, data labels, and change chart type in Excel
    charts using Aspose.Cells for Java – step‑by‑step guide with interactive examples.
  headline: How to add tooltips and data labels to Excel charts in Java
  type: TechArticle
- questions:
  - answer: You need to create a new chart with the desired `ChartType`. Aspose.Cells
      does not provide an in‑place type conversion, so remove the old chart and add
      a new one.
    question: How can I change the chart type after it’s created?
  - answer: Yes. Use the `DataLabel` properties such as `setFontSize`, `setFontColor`,
      and `setBackgroundColor` to style the tooltip text.
    question: Can I customize the appearance of tooltips?
  - answer: Export the workbook to an HTML or XLSX file and use JavaScript on the
      client side to capture click events on chart elements.
    question: How do I handle user interactions in a web application?
  - answer: Visit the [Aspose.Cells Java API Reference](https://reference.aspose.com/cells/java/)
      for a full list of chart‑related classes and methods.
    question: Where can I find more examples and documentation?
  type: FAQPage
second_title: Aspose.Cells Java Excel Processing API
tags:
- Aspose.Cells
- Java chart
- Excel interactivity
- tooltips
- data labels
title: كيفية إضافة تلميحات الأدوات وعلامات البيانات إلى مخططات Excel في Java
url: /ar/java/advanced-excel-charts/chart-interactivity/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# إضافة تسميات البيانات إلى مخطط Excel وتغيير نوع المخطط – Aspose.Cells Java

تمنح المخططات التفاعلية تقارير Excel الخاصة بك مستوى جديدًا من الفهم، وتساعد **how to add tooltips** على جعل المعلومات قابلة للقراءة فورًا. في هذا الدرس ستتعلم كيفية **add data labels to Excel chart**، **change the chart type**، وإنشاء حلول Java تفاعلية باستخدام Aspose.Cells. سنظهر لك أيضًا كيفية إضافة تلميحات أدوات ورابط بسيط للتنقيب (drill‑down) حتى يتمكن جمهورك من استكشاف البيانات بعمق.

## إجابات سريعة
- **ما المكتبة المستخدمة؟** Aspose.Cells for Java  
- **هل يمكنني تغيير نوع المخطط؟** نعم – فقط عدل تعداد `ChartType` عند إنشاء المخطط.  
- **كيف يمكنني إضافة تلميحات أدوات إلى مخطط؟** استخدم واجهة برمجة تطبيقات تسمية البيانات (`setHasDataLabels(true)`) ومكّن عرض القيمة.  
- **هل يدعم التنقيب (drill‑down)؟** يمكنك إرفاق روابط تشعبية بنقاط البيانات لسلوك تنقيب أساسي.  
- **المتطلبات المسبقة؟** Java IDE، Aspose.Cells JAR، وملف Excel يحتوي على بيانات نموذجية.

## ما هو كيفية إضافة تلميحات الأدوات؟
**How to add tooltips** هو عملية تمكين نص يظهر عند التحويم يعرض قيمة نقطة البيانات أو معلومات مخصصة على مخطط Excel. في Aspose.Cells يتم تحقيق ذلك من خلال إعدادات تسمية البيانات للمخطط. تساعد التلميحات المستخدمين على فهم البيانات بسرعة دون إغراق المخطط، ويمكن تخصيصها للخط واللون والتنسيق.

## لماذا استخدام المخططات التفاعلية مع Aspose.Cells؟
يدعم Aspose.Cells **50+ input and output formats** — بما في ذلك XLSX و CSV و PDF و HTML — ويمكنه معالجة دفاتر العمل التي تحتوي على **over 1 000 sheets** دون تحميل الملف بالكامل في الذاكرة، مما يوفر توليد مخططات سريع على الخادم لتقارير المؤسسات. كما تسمح المخططات التفاعلية بإدراج روابط تشعبية، وتحديثات بيانات ديناميكية، وتصدير إلى صيغ صديقة للويب، مما يجعلها مثالية للوحة التحكم وبوابات التقارير.

## المتطلبات المسبقة

قبل أن نبدأ، تأكد من أن لديك ما يلي:

- بيئة تطوير Java (يفضل JDK 8+)  
- مكتبة Aspose.Cells for Java (حمّلها من [Aspose.Cells for Java download page](https://releases.aspose.com/cells/java/))  
- دفتر عمل تجريبي (`data.xlsx`) يحتوي على البيانات التي تريد تصورها  

## الخطوة 1: إعداد مشروع Java الخاص بك

1. أنشئ مشروع Java جديد في بيئة التطوير المفضلة لديك (IntelliJ IDEA، Eclipse، إلخ).  
2. أضف ملف Aspose.Cells JAR إلى مسار بناء المشروع أو إلى تبعيات Maven/Gradle.

## الخطوة 2: تحميل البيانات

للعمل مع المخططات تحتاج أولاً إلى تحميل دفتر عمل في الذاكرة.

تمثل الفئة `Workbook` ملف Excel، وتمثل `Worksheet` ورقة واحدة داخل ذلك الملف.

```java
// Load the Excel file
Workbook workbook = new Workbook("data.xlsx");
Worksheet worksheet = workbook.getWorksheets().get(0);
```

## كيفية تغيير نوع المخطط في Aspose.Cells؟

أنشئ مخططًا جديدًا باستخدام تعداد `ChartType` المطلوب؛ لا تقوم Aspose.Cells بتعديل نوع مخطط موجود في‑المكان، لذا يجب إضافة مخطط جديد من النوع الصحيح وإزالة المخطط القديم إذا رغبت. يضمن هذا النهج إعادة بناء جميع السلاسل والمحاور بشكل صحيح للتمثيل البصري الجديد.

## الخطوة 3: إنشاء مخطط (وتغيير نوعه)

يمكنك اختيار أي نوع مخطط يناسب تحليلك. أدناه نقوم بإنشاء **column chart**، ولكن يمكنك بسهولة التحويل إلى مخطط خطي أو دائري أو شريطي عن طريق تغيير تعداد `ChartType`.

يقدم كائن `Chart` طرقًا لتكوين التمثيل البصري للبيانات في ورقة العمل.

```java
// Create a column chart
int chartIndex = worksheet.getCharts().add(ChartType.COLUMN, 5, 0, 15, 5);
Chart chart = worksheet.getCharts().get(chartIndex);
```

> **نصيحة احترافية:** لت **change Excel chart type**، استبدل `ChartType.COLUMN` بـ `ChartType.LINE` أو `ChartType.PIE`، إلخ.

## كيفية إضافة تلميحات أدوات إلى مخطط Excel؟

حمّل مخططك، فعّل تسميات البيانات، واضبط علامة `showValue`. سيعرض التلميح قيمة الخلية الأساسية كلما مر المستخدم فوق نقطة البيانات في ملف Excel المُصدّر أو عرض HTML. يمكنك أيضًا تخصيص خط التلميح ولونه وخلفيته لتتناسب مع نمط تقريرك.

تتحكم الفئة `DataLabel` في مظهر ومحتوى تسميات البيانات، والتي تعمل أيضًا كتلميحات أدوات.

```java
// Enable tooltips for data points
chart.getNSeries().get(0).getPoints().setHasDataLabels(true);
chart.getNSeries().get(0).getPoints().getDataLabels().setShowValue(true);
```

## الخطوة 4: إضافة التفاعلية

### 4.1. إضافة تلميحات أدوات (add tooltips to chart)

تظهر التلميحات عندما يمر المستخدم فوق نقطة البيانات. يتيح الكود التالي تفعيل تسميات البيانات وعرض القيمة كتلميح.

```java
// Enable data labels for data points
chart.getNSeries().get(0).getPoints().setHasDataLabels(true);
chart.getNSeries().get(0).getPoints().getDataLabels().setShowLabelAsDataCallout(true);
```

### 4.2. إضافة تسميات البيانات – **add data labels to excel chart**

توفر تسميات البيانات إشارة بصرية دائمة على المخطط نفسه. يمكنك عرضها كتعليقات لتسهيل القراءة.

تتحكم الفئة `DataLabel` في مظهر التسميات لكل سلسلة. من خلال استدعاء `setHasDataLabels(true)` وتكوين خصائص مثل `setShowValue(true)`، تقوم بدمج القيمة الرقمية مباشرة على المخطط، مما يجعلها مرئية فورًا دون أي تفاعل. تسمح الخيارات الإضافية بإظهار أسماء السلاسل أو النسب المئوية أو نص مخصص لتوفير سياق أغنى.

> **Why add data labels?** تضمين تسميات البيانات مباشرة على المخطط يلغي الحاجة إلى أن يمر المستخدم أو يخمن القيم، مما يحسن وضوح التقرير.

### 4.3. تنفيذ التنقيب (hyperlink on a data point)

طريقة بسيطة لإضافة قدرة التنقيب هي إرفاق رابط تشعبي بنقطة معينة. عند النقر على النقطة يفتح صفحة ويب تحتوي على معلومات مفصلة.

تقوم الفئة `Hyperlink` بإرفاق رابط قابل للنقر إلى عنصر المخطط، مما يتيح التنقل عبر التنقيب.

```java
// Add a hyperlink to a data point
String url = "https://example.com/data-details";
chart.getNSeries().get(0).getPoints().get(0).getHyperlinks().add(url);
```

## كيفية إضافة تسميات البيانات إلى مخطط Excel؟

تتحكم الفئة `DataLabel` في مظهر التسميات لكل سلسلة. من خلال استدعاء `setHasDataLabels(true)` وتكوين خصائص مثل `setShowValue(true)`، تقوم بدمج القيمة الرقمية مباشرة على المخطط، مما يجعلها مرئية فورًا دون أي تفاعل. تسمح الخيارات الإضافية بإظهار أسماء السلاسل أو النسب المئوية أو نص مخصص لتوفير سياق أغنى.

## الخطوة 5: حفظ دفتر العمل

بعد تكوين المخطط، احفظ دفتر العمل بحيث تُحفظ الميزات التفاعلية في ملف الإخراج.

يقوم استدعاء `workbook.save` بكتابة دفتر العمل المعدل إلى ملف بالصيغ المختارة.

```java
// Save the workbook
workbook.save("interactive_chart_output.xlsx");
```

## المشكلات الشائعة والحلول

| المشكلة | الحل |
|-------|----------|
| **Tooltips not showing** | تأكد من استدعاء `setHasDataLabels(true)` قبل تكوين `setShowValue(true)`. |
| **Hyperlink not clickable** | تحقق من أن صيغة الإخراج تدعم الروابط التشعبية (مثلاً XLSX، وليس CSV). |
| **Chart type doesn’t change** | تحقق مرة أخرى من تعديل تعداد `ChartType` الصحيح عند إضافة المخطط. |

## الأسئلة المتكررة

**س: كيف يمكنني تغيير نوع المخطط بعد إنشائه؟**  
ج: تحتاج إلى إنشاء مخطط جديد باستخدام `ChartType` المطلوب. لا توفر Aspose.Cells تحويل النوع في‑المكان، لذا احذف المخطط القديم وأضف جديدًا.

**س: هل يمكنني تخصيص مظهر التلميحات؟**  
ج: نعم. استخدم خصائص `DataLabel` مثل `setFontSize` و `setFontColor` و `setBackgroundColor` لتنسيق نص التلميح.

**س: كيف أتعامل مع تفاعلات المستخدم في تطبيق ويب؟**  
ج: صدّر دفتر العمل إلى ملف HTML أو XLSX واستخدم JavaScript على جانب العميل لالتقاط أحداث النقر على عناصر المخطط.

**س: أين يمكنني العثور على المزيد من الأمثلة والوثائق؟**  
ج: زر [Aspose.Cells Java API Reference](https://reference.aspose.com/cells/java/) للحصول على قائمة كاملة ...

## الخلاصة

أنت الآن تعرف كيفية **add data labels to Excel chart**، **change Excel chart type**، **create interactive chart Java**، وإثرائها بالتلميحات، وتسميات البيانات، وروابط التنقيب باستخدام Aspose.Cells for Java. تجعل هذه التحسينات تقارير Excel أكثر جاذبية وبصيرة للمستخدمين النهائيين.

---

**آخر تحديث:** 2026-12-28  
**تم الاختبار مع:** Aspose.Cells for Java 24.12  
**المؤلف:** Aspose

## دروس ذات صلة

- [كيفية تعديل مخططات Excel وتسميات البيانات باستخدام Aspose.Cells for Java](/cells/java/charts-graphs/aspose-cells-java-modify-excel-charts-data-labels/)
- [استخراج تسميات محاور مخطط Excel باستخدام Aspose.Cells Java: دليل شامل](/cells/java/charts-graphs/aspose-cells-java-excel-chart-axis-labels/)
- [إنشاء مخططات الفقاعات في Excel باستخدام Aspose.Cells for Java: دليل خطوة بخطوة](/cells/java/charts-graphs/aspose-cells-java-create-bubble-charts/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}