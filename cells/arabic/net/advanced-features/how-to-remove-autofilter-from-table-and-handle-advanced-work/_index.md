---
category: general
date: 2026-11-28
description: تعلم كيفية إزالة الفلتر التلقائي من الجدول، نسخ النطاق إلى المصنف، تصدير
  المخططات إلى PowerPoint، وحفظ المصنف كملف pptx مع أمثلة كاملة للكود.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from table
- copy range to workbook
- export charts to powerpoint
- save workbook as pptx
language: ar
lastmod: 2026-11-28
og_description: إزالة الفلتر التلقائي من الجدول، نسخ النطاق إلى المصنف، تصدير المخططات
  إلى PowerPoint، وحفظ المصنف كملف pptx مع كود C# واضح وقابل للتنفيذ.
og_image_alt: Code editor showing removal of autofilter from table in a C# Aspose.Cells
  project
og_title: إزالة الفلتر التلقائي من تصدير الجداول وملف العمل الرئيسي في C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to remove autofilter from table, copy range to workbook,
    export charts to Powerpoint, and save workbook as pptx with full code examples.
  headline: How to remove autofilter from table and handle advanced workbook tasks
    in C#
  type: TechArticle
tags:
- Aspose.Cells
- C#
- Excel automation
title: كيفية إزالة الفلتر التلقائي من الجدول ومعالجة مهام المصنف المتقدمة في C#
url: /ar/net/advanced-features/how-to-remove-autofilter-from-table-and-handle-advanced-work/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية إزالة الفلتر التلقائي من الجدول ومعالجة مهام دفتر العمل المتقدمة في C#

إذا كنت بحاجة إلى **إزالة الفلتر التلقائي من الجدول** في ملف Excel، يوضح هذا الدليل الخطوات الدقيقة باستخدام Aspose.Cells for .NET. سترى أيضًا كيفية **نسخ النطاق إلى دفتر العمل**، **تصدير المخططات إلى PowerPoint**، و**حفظ دفتر العمل كملف pptx** مع الحفاظ على قابلية تحرير الأشكال. يتضمن الكود الكامل القابل للتنفيذ بحيث يمكنك إدراجه في مشروعك ورؤية النتائج فورًا.

العمل مع Excel برمجيًا غالبًا ما يتضمن عدة إجراءات مرتبطة—جداول Pivot، المخططات، ومعالجة SmartMarker. يغطي هذا البرنامج التعليمي أربعة سيناريوهات شائعة، يشرح لماذا كل خطوة مهمة، ويسلط الضوء على الحالات الخاصة التي قد تواجهها في خطوط الأتمتة الواقعية.

## المتطلبات المسبقة

- .NET 6.0 أو أحدث (الكود يعمل أيضًا مع .NET Framework 4.7+)
- Aspose.Cells for .NET (الإصدار 25.11 أو أحدث لاستخدام `ExportEditableTextBoxes`)
- إلمام أساسي بـ C# و Visual Studio أو بيئة التطوير المتكاملة التي تفضلها
- دفاتر عمل نموذجية موجودة في مجلد تتحكم فيه (استبدل `YOUR_DIRECTORY` بالمسار الفعلي الخاص بك)

---

## كيفية إزالة الفلتر التلقائي من الجدول

المهمة الأولى هي مسح AutoFilter الذي قد يكون المستخدم قد طبقه على جدول Excel. يضمن إزالته أن عمليات المعالجة اللاحقة (مثل تصدير البيانات أو SmartMarker) تعمل على مجموعة البيانات الكاملة.

```csharp
using Aspose.Cells;

// Load the workbook that contains the table
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Access the first worksheet and its first table
Worksheet ws = wb.Worksheets[0];
Table table = ws.Tables[0];

// Clear the AutoFilter by setting the property to null
table.AutoFilter = null;

// Save the workbook (optional, to verify the change)
wb.Save("YOUR_DIRECTORY/NoAutoFilter.xlsx");
```

**لماذا هذا يعمل:**  
`Table.AutoFilter` يحتوي على تعريف الفلتر. تعيينه إلى `null` يزيل الفلتر بالكامل، وليس فقط الصفوف المرئية. يبقى هيكل الجدول سليمًا، لذا تستمر أي صيغ أو مراجع في العمل.

**مشكلة شائعة:**  
إذا قمت باستدعاء `table.AutoFilter.Clear()` بدلاً من تعيين الخاصية إلى `null`، سيختفي واجهة الفلتر لكن كائن الفلتر الأساسي سيظل موجودًا، مما قد يؤثر على العمليات اللاحقة. يجب دائمًا تعيين `null` لإزالته بالكامل.

---

## كيفية نسخ النطاق إلى دفتر العمل مع الحفاظ على جدول Pivot

نسخ نطاق يحتوي على جدول Pivot قد يكون صعبًا لأن ذاكرة التخزين المؤقت للـ Pivot يجب أن تظل مرتبطة ببيانات المصدر. يتعامل Aspose.Cells مع ذلك عبر استدعاء واحد لـ `CopyRange` يحافظ على سلامة جدول Pivot.

```csharp
using Aspose.Cells;

// Load the source workbook that holds the pivot table
Workbook srcWb = new Workbook("YOUR_DIRECTORY/Source.xlsx");

// Define the range that includes the pivot table (e.g., A1:G20)
Worksheet srcSheet = srcWb.Worksheets[0];
Range srcRange = srcSheet.Cells.CreateRange("A1:G20");

// Create a fresh workbook for the destination
Workbook dstWb = new Workbook();
Worksheet dstSheet = dstWb.Worksheets[0];

// Copy the range; the last parameter 'true' copies all objects, including the pivot
dstSheet.Cells.CopyRange(srcRange, 0, 0, true);

// Save the destination workbook
dstWb.Save("YOUR_DIRECTORY/CopyWithPivot.xlsx");
```

**لماذا علم `true` مهم:**  
عندما تتلقى `CopyRange` القيمة `true` للمعامل `copyStyle`، فإنها تنسخ أيضًا الكائنات المدمجة مثل جداول Pivot، المخططات، والصور. حذف هذا سيؤدي إلى إنشاء نسخة ثابتة بدون وظيفة الـ Pivot.

**حالة خاصة:**  
إذا كان دفتر العمل المصدر يستخدم اتصالات بيانات خارجية للـ Pivot، تأكد من أن الوجهة لديها إمكانية الوصول إلى نفس مصدر البيانات؛ وإلا سيظهر الـ Pivot أخطاء `#REF!`.

---

## كيفية تصدير المخططات إلى PowerPoint والحفاظ على قابلية تحرير الأشكال

يمكن تصدير ورقة عمل تحتوي على مخططات، مربعات نصية، أو أشكال أخرى إلى PowerPoint عبر استدعاء واحد. تعيين `ExportEditableTextBoxes` يجعل ملف PPTX الناتج قابلًا للتحرير، وهو أمر أساسي لتعديلات التصميم لاحقًا.

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// Load the workbook with charts and shapes
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Configure export options to keep text boxes editable (available from v25.11)
PresentationExportOptions pptOptions = new PresentationExportOptions
{
    ExportEditableTextBoxes = true
};

// Export the first worksheet as an editable PowerPoint file
wb.Save("YOUR_DIRECTORY/EditableShapes.pptx", SaveFormat.Pptx, pptOptions);
```

**لماذا تحتاج `ExportEditableTextBoxes`:**  
بشكل افتراضي، يقوم Aspose.Cells بتحويل مربعات النص إلى صور، مما يقفل المحتوى. تمكين هذا العلم يحافظ على كائنات الرسم الأصلية في Office، مما يسمح للمستخدمين النهائيين بتحرير النص مباشرة في PowerPoint.

**نصيحة:**  
إذا كان لديك عدة أوراق عمل لتصديرها، قم بالتكرار عبر `wb.Worksheets` واستدعِ `Save` مع اسم ملف فريد لكل ورقة.

---

## كيفية حفظ دفتر العمل كملف pptx بجودة كاملة

حفظ دفتر عمل كامل كملف PPTX مفيد للعروض التقديمية السريعة. نفس كائن `PresentationExportOptions` المستخدم للأشكال القابلة للتحرير يتحكم أيضًا في جودة التحويل العامة.

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// Load the source workbook
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Use the same options to keep shapes editable
PresentationExportOptions options = new PresentationExportOptions
{
    ExportEditableTextBoxes = true
};

// Save the workbook as PPTX (each worksheet becomes a slide)
wb.Save("YOUR_DIRECTORY/WorkbookAsPresentation.pptx", SaveFormat.Pptx, options);
```

**النتيجة:**  
كل ورقة عمل تظهر كشريحة منفصلة. تحتفظ المخططات والجداول والأشكال بتنسيقها الأصلي، وتظل أي مربعات نصية قابلة للتحرير بفضل `ExportEditableTextBoxes`.

**متى تستخدم هذا:**  
- إنشاء مجموعة شرائح من النماذج المالية تلقائيًا  
- إنشاء عروض تقديمية للتقارير دون الحاجة إلى النسخ واللصق يدويًا  

---

## إضافي: Smart Marker – تصدير مصفوفة JSON كقيمة خلية واحدة

أحيانًا تحتاج إلى تضمين حمولة JSON مباشرةً في خلية للمعالجة اللاحقة. العلم الجديد `ArrayAsSingle` يعامل مصفوفة JSON كاملة كقيمة خلية واحدة بدلاً من توسيعها إلى عدة صفوف.

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarker;

// Prepare JSON data (array of objects)
string json = "[{'Name':'John','Age':30},{'Name':'Anna','Age':28}]";

// Create a new workbook that will host the result
Workbook smartWb = new Workbook();
Worksheet smartSheet = smartWb.Worksheets[0];

// Initialise the SmartMarker processor
SmartMarkerProcessor smProcessor = new SmartMarkerProcessor(smartWb)
{
    Options = { ArrayAsSingle = true }   // Treat the whole array as one cell
};

// Process a template workbook (you can create a template with a Smart Marker placeholder)
smProcessor.Process("YOUR_DIRECTORY/Template.xlsx", json);

// Save the processed workbook
smartWb.Save("YOUR_DIRECTORY/SmartMarkerResult.xlsx");
```

**لماذا `ArrayAsSingle` مفيد:**  
بدون هذا العلم، سيقوم Aspose.Cells بتوسيع مصفوفة JSON إلى عدة صفوف، وهو ما قد لا يكون مرغوبًا عندما تحتاج فقط إلى سلسلة JSON الخام لاستدعاءات API أو التسجيل.

**التحقق:**  
افتح `SmartMarkerResult.xlsx` وسترى سلسلة JSON معروضة في الخلية التي تم وضع عنصر نائب Smart Marker فيها.

---

## النتيجة المتوقعة والتحقق

| الخطوة | الملف المتوقع | ما يجب التحقق منه |
|------|----------------|----------------|
| إزالة الفلتر التلقائي | `NoAutoFilter.xlsx` | لا توجد قوائم منسدلة للفلتر على الجدول؛ جميع الصفوف مرئية |
| نسخ النطاق | `CopyWithPivot.xlsx` | جدول Pivot يعمل ويعكس نفس بيانات المصدر |
| تصدير المخططات | `EditableShapes.pptx` | فتح في PowerPoint → مربعات النص قابلة للتحديد والتحرير |
| حفظ كـ PPTX | `WorkbookAsPresentation.pptx` | كل ورقة عمل تظهر كشريحة؛ المخططات تحتفظ بالتنسيق |
| Smart Marker | `SmartMarkerResult.xlsx` | الخلية تحتوي على سلسلة مصفوفة JSON الكاملة |

---

## الخلاصة

أنت الآن تعرف كيفية **إزالة الفلتر التلقائي من الجدول**، **نسخ النطاق إلى دفتر العمل**، **تصدير المخططات إلى PowerPoint**، و**حفظ دفتر العمل كملف pptx** باستخدام Aspose.Cells for .NET. تغطي هذه المقاطع الحالات الخاصة الأكثر شيوعًا—الحفاظ على جداول Pivot، إبقاء مربعات النص قابلة للتحرير، ومعالجة مصفوفات JSON كقيمة خلية واحدة—وبالتالي يمكنك دمجها في تدفقات عمل أتمتة أكبر بثقة.

**الخطوات التالية**

- استكشف خيارات `PresentationExportOptions` الإضافية مثل `ExportChartAsImage` إذا كنت تحتاج إلى مخططات مصورة.  
- اجمع منطق `copy range` مع `SmartMarker` لإنشاء تقارير قالبية تشمل جداول Pivot.  
- جرّب تحميلات `Workbook.Save` لتصدير مباشرة إلى PDF أو HTML لتقارير متعددة الصيغ.

لا تتردد في تعديل المسارات، مؤشرات أوراق العمل، وحمولات JSON لتتناسب مع بيئتك. برمجة سعيدة!

## ماذا يجب أن تتعلم بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مورد يتضمن أمثلة كود كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [كيفية إزالة الفلتر التلقائي من الجدول في Excel باستخدام Java](/cells/english/java/spreadsheet-automation/how-to-remove-autofilter-from-table-in-excel-using-java/)
- [كيفية نسخ النطاق من Excel وتصديره إلى PowerPoint باستخدام Java](/cells/english/java/integration-interoperability/how-to-copy-range-from-excel-and-export-it-to-powerpoint-usi/)
- [كيفية حفظ PPTX من Excel – دليل كامل لتصدير ورقة Excel إلى PowerPoint](/cells/english/java/integration-interoperability/how-to-save-pptx-from-excel-complete-guide-to-export-excel-s/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}