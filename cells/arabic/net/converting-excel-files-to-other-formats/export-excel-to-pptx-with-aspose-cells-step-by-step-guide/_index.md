---
category: general
date: 2026-12-28
description: تصدير Excel إلى PPTX باستخدام Aspose.Cells في C#. تعلّم كيفية تحويل ورقة
  عمل Excel إلى PowerPoint بأشكال قابلة للتحرير في دقائق.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to pptx
- convert excel worksheet to powerpoint
- how to export excel as powerpoint
- generate pptx from excel
language: ar
lastmod: 2026-12-28
og_description: تصدير Excel إلى PPTX باستخدام Aspose.Cells في C#. يشرح هذا الدرس خطوة
  بخطوة كيفية تحويل ورقة عمل Excel إلى PowerPoint مع الحفاظ على الأشكال القابلة للتحرير
  والتخطيط.
og_image_alt: Screenshot of a PowerPoint slide generated from an Excel sheet using
  Aspose.Cells
og_title: تصدير Excel إلى PPTX – دليل C# كامل للمطورين
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  headline: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  name: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  steps:
  - name: '**Create a new console project**'
    text: '**Create a new console project**'
  - name: '**Add the required NuGet packages**'
    text: '**Add the required NuGet packages**'
  - name: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
    text: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
  - name: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
    text: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
  - name: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
    text: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
  - name: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
    text: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
  type: HowTo
tags:
- Aspose.Cells
- C#
- PowerPoint automation
title: تصدير Excel إلى PPTX باستخدام Aspose.Cells – دليل خطوة بخطوة
url: /ar/net/converting-excel-files-to-other-formats/export-excel-to-pptx-with-aspose-cells-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# تصدير Excel إلى PPTX باستخدام Aspose.Cells – دليل خطوة بخطوة

إذا كنت بحاجة إلى **تصدير Excel إلى PPTX**، يوضح لك هذا الدليل كيفية القيام بذلك باستخدام Aspose.Cells في C#. سواء كنت تريد *تحويل ورقة عمل Excel إلى PowerPoint* لعرض مبيعات أو تضمين بيانات حية في عرض تقديمي، فإن الخطوات التالية تتيح لك إنشاء ملف PPTX يحتفظ بمربعات النص القابلة للتحرير والأشكال.

سوف تتعلم كيفية تكوين خيارات التصدير، وتحديد نطاق ورقة العمل، وإنتاج شريحة تبدو تمامًا مثل النطاق الأصلي. يغطي الدليل أيضًا المشكلات الشائعة، مثل الحفاظ على قابلية تحرير الأشكال وتناسب النطاقات الكبيرة على شريحة واحدة. في النهاية، ستكون قادرًا على **إنشاء PPTX من Excel** في أي تطبيق .NET.

## المتطلبات المسبقة

* .NET 6.0 (or .NET Framework 4.7.2+) مثبت  
* نسخة مرخصة من **Aspose.Cells** و **Aspose.Slides** (التقييم المجاني يعمل للاختبار)  
* بيئة تطوير متكاملة مثل Visual Studio 2022 أو VS Code مع إضافة C#  
* ملف Excel (`input.xlsx`) يحتوي على البيانات والأشكال التي تريد تصديرها  

> **نصيحة احترافية:** احتفظ بملف Excel الخاص بك في نفس مجلد المشروع لتجنب مشاكل حل المسارات أثناء التطوير.

## تصدير Excel إلى PPTX – إعداد المشروع

1. **إنشاء مشروع وحدة تحكم جديد**  

   ```bash
   dotnet new console -n ExcelToPptxDemo
   cd ExcelToPptxDemo
   ```

2. **إضافة حزم NuGet المطلوبة**  

   ```bash
   dotnet add package Aspose.Cells
   dotnet add package Aspose.Slides
   ```

3. **نسخ `input.xlsx`** إلى جذر المشروع أو إلى مجلد `data` مخصص.  

   يجب أن يكون هيكل الملفات كما يلي:

   ```
   ExcelToPptxDemo/
   ├─ Program.cs
   ├─ input.xlsx
   └─ ExcelToPptxDemo.csproj
   ```

## الخطوة 1: تحميل ملف Excel الذي يحتوي على الأشكال

السطر الأول من الكود يفتح ملف العمل. تقوم Aspose.Cells بقراءة الملف دون الحاجة إلى تثبيت Microsoft Office.

```csharp
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

// Load the workbook
Workbook workbook = new Workbook("input.xlsx");
```

*لماذا هذا مهم:* تحميل ملف العمل يمنحك الوصول إلى أوراق العمل، المخططات، وأي كائنات رسم (أشكال، مربعات نص) تريد الاحتفاظ بها قابلة للتحرير لاحقًا في PowerPoint.

## الخطوة 2: تكوين خيارات التصدير للحفاظ على قابلية تحرير الأشكال

عند تحويل Excel إلى PowerPoint، عادةً ما تريد أن تظل الأشكال قابلة للتحرير؛ وإلا فإنها تتحول إلى صور ثابتة. تسمح لك فئة `ImageOrPrintOptions` بالتحكم في هذا السلوك.

```csharp
// Configure export options
ImageOrPrintOptions exportOptions = new ImageOrPrintOptions
{
    SaveFormat = SaveFormat.Pptx,          // Target format
    ExportEditableShapes = true            // Preserve TextBox/Shape editability
};
```

*لماذا هذا مهم:* ضبط `ExportEditableShapes = true` يضمن أن الشريحة الناتجة بصيغة PPTX تحتوي على أشكال PowerPoint الأصلية، وليس صورًا مسطحة. هذا أمر أساسي لأي شخص يخطط لتعديل الشريحة بعد التصدير.

## الخطوة 3: تحديد نطاق ورقة العمل للتصدير وتكييفه على شريحة واحدة

يمكنك تصدير الورقة بأكملها أو نطاق محدد. هنا نحدد منطقة طباعة (`A1:G20`) ونفرض أن المحتوى يتناسب مع شريحة واحدة.

```csharp
// Choose the first worksheet
Worksheet sheet = workbook.Worksheets[0];

// Define the printable area (adjust as needed)
sheet.PageSetup.PrintArea = "A1:G20";

// Fit the range to a single slide (1 page wide, 1 page tall)
sheet.PageSetup.FitToPages(1, 1);
```

*لماذا هذا مهم:* `PrintArea` يحد من التصدير إلى الخلايا التي تهتم بها، بينما `FitToPages(1, 1)` يضبط مقياس المحتوى بحيث لا ينتقل إلى شرائح إضافية. هذا طلب شائع عندما *تريد تصدير Excel كـ PowerPoint* لعرض تقديمي مختصر.

## الخطوة 4: تصدير النطاق كشريحة PPTX

الآن نستدعي طريقة `ExportToImage` على مجموعة `Cells` في ورقة العمل. على الرغم من أن اسم الطريقة يشير إلى “image”، إلا أنها تحترم `SaveFormat` الذي حددناه ويمكنها إنتاج ملف PPTX.

```csharp
// Export the defined range to PPTX
sheet.Cells.ExportToImage(
    startRow: 0,
    startColumn: 0,
    totalRows: sheet.Cells.MaxDataRow + 1,
    totalColumns: sheet.Cells.MaxDataColumn + 1,
    exportOptions,
    "output.pptx");
```

*لماذا هذا مهم:* `ExportToImage` تقرأ مصفوفة الخلايا، وتقوم برسمها باستخدام الخيارات التي قمنا بتكوينها، وتكتب شريحة PowerPoint قابلة للتحرير بالكامل إلى `output.pptx`. تنشئ الطريقة شريحة تلقائيًا لكل إعداد صفحة، لذا مع `FitToPages(1,1)` ستحصل على شريحة واحدة بالضبط.

### النتيجة المتوقعة

افتح `output.pptx` في Microsoft PowerPoint:

* الشريحة تعكس تخطيط `A1:G20` من ملف Excel الأصلي.  
* جميع مربعات النص، الأشكال، والمخططات تظهر ككائنات PowerPoint أصلية، جاهزة للتحرير الإضافي.  
* لا فقدان في التنسيق — الخطوط، الألوان، والحدود محفوظة.

## الخطوة 5: التحقق من قابلية التحرير وحل المشكلات الشائعة

1. **تحقق من قابلية تحرير الشكل** – انقر بزر الماوس الأيمن على شكل في PowerPoint واختر **Edit Text**. إذا كان الخيار متاحًا، فإن التصدير نجح.  
2. **الأشكال المفقودة** – تأكد من أن الأشكال الأصلية في Excel ليست مجمعة مع الصور؛ قد يتم عرض الكائنات المجمعة كصورة واحدة.  
3. **النطاقات الكبيرة** – إذا كان المحتوى ضيقًا، قم بزيادة منطقة الطباعة أو ضبط `FitToPages` إلى `(2,1)` لتوزيع المحتوى على شريحتين أفقيًا.  

> **نصيحة احترافية:** عندما *تنشئ PPTX من Excel* لقالب شركة، اضبط هوامش صفحة ورقة العمل لتطابق إعدادات هوامش الشريحة. هذا يقلل الحاجة إلى إعادة تموضع يدوية لاحقًا.

## مثال كامل يعمل

فيما يلي ملف `Program.cs` الكامل الذي يمكنك نسخه، لصقه، وتشغيله مباشرة.



## ماذا يجب أن تتعلم بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مورد يتضمن أمثلة كود كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك الخاصة.

- [نسخ جدول محوري وتصدير Excel إلى PPTX باستخدام Aspose.Cells](/cells/english/net/converting-excel-files-to-other-formats/copy-pivot-table-and-export-excel-to-pptx-with-aspose-cells/)
- [تصدير خصائص مصنف Excel وورقة العمل إلى HTML باستخدام Aspose.Cells لـ .NET](/cells/english/net/workbook-operations/export-excel-properties-to-html-aspose-cells-net/)
- [كيفية تصدير Excel إلى HTML مع خطوط الشبكة باستخدام Aspose.Cells لـ .NET](/cells/english/net/workbook-operations/export-excel-to-html-grid-lines-aspose-cells-net/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}