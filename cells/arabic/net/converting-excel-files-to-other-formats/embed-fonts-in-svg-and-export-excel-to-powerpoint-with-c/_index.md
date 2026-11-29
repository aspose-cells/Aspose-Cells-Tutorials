---
category: general
date: 2026-11-28
description: دمج الخطوط في SVG باستخدام Aspose.Cells لـ .NET وتعلم كيفية تصدير Excel
  إلى PowerPoint، وحفظ المصنف كملف SVG، وتعبئة Excel من JSON باستخدام C#.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- embed fonts in svg
- export excel to powerpoint
- save workbook as svg
- populate excel from json
language: ar
lastmod: 2026-11-28
og_description: تضمين الخطوط في SVG باستخدام Aspose.Cells لـ .NET، ثم تصدير Excel
  إلى PowerPoint، حفظ المصنف كـ SVG، وتعبئة Excel من JSON باستخدام C#.
og_image_alt: Screenshot showing an SVG file with embedded fonts generated from a
  C# workbook
og_title: تضمين الخطوط في SVG وتصدير Excel إلى PowerPoint – دليل C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  headline: Embed fonts in SVG and export Excel to PowerPoint with C#
  type: TechArticle
- description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  name: Embed fonts in SVG and export Excel to PowerPoint with C#
  steps:
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Rendering;'
  - name: Code example
    text: '```csharp using Aspose.Cells;'
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Export;'
  - name: Full walkthrough
    text: '```csharp using Aspose.Cells; using Aspose.Cells.SmartMarkers;'
  type: HowTo
tags:
- Aspose.Cells
- C#
- Excel automation
title: دمج الخطوط في SVG وتصدير Excel إلى PowerPoint باستخدام C#
url: /ar/net/converting-excel-files-to-other-formats/embed-fonts-in-svg-and-export-excel-to-powerpoint-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# إدراج الخطوط في SVG وتصدير Excel إلى PowerPoint باستخدام C#

إذا كنت بحاجة إلى **إدراج الخطوط في SVG** أثناء العمل مع ملفات Excel في C#، فإن هذا الدليل يوضح لك حلاً كاملاً من البداية إلى النهاية. ستتعلم أيضًا كيفية **تصدير Excel إلى PowerPoint**، **حفظ المصنف كـ SVG**، و**ملء Excel من JSON** باستخدام Aspose.Cells for .NET.

هذه السيناريوهات شائعة عند بناء لوحات تقارير، إنشاء رسومات قابلة للطباعة، أو أتمتة العروض التقديمية المدفوعة بالبيانات. بنهاية هذا الشرح ستحصل على أربع عينات شفرة قابلة للتنفيذ يمكنك إدراجها في أي مشروع .NET.

## المتطلبات المسبقة

- .NET 6.0 أو أحدث (الكود يعمل أيضًا مع .NET Framework 4.7+)
- حزمة NuGet الخاصة بـ Aspose.Cells for .NET (`Install-Package Aspose.Cells`)
- إلمام أساسي بـ C# وصيغة JSON
- بيئة تطوير مثل Visual Studio 2022 (أي محرر يدعم ملفات .cs يعمل)

---

![مثال على إدراج الخطوط في SVG](/images/embed-fonts-svg.png){: .align-center }

*الصورة أعلاه توضح ملف SVG يحتوي على بيانات خطوط مدمجة، مما يضمن عرض النص بشكل صحيح على أي جهاز.*

## 1. إدراج الخطوط في SVG باستخدام Aspose.Cells

يضمن إدراج الخطوط أن ملف SVG الذي تُنشئه يبدو متطابقًا على كل المتصفحات، حتى عندما لا يتوفر الخط الأصلي على الجهاز المستهدف. توفر Aspose.Cells خاصيتين في `SvgSaveOptions` لتحقيق ذلك:

- `EmbedFonts` – يضمن تضمين ملفات الخط داخل SVG.
- `FontVariationSelectors` – يضيف دعم محددات التباين Unicode (مفيد للخطوط المعقدة).

### تنفيذ خطوة بخطوة

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// 1️⃣ Create a workbook (or load an existing one)
Workbook workbook = new Workbook();               // starts with a blank workbook
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells["A1"].PutValue("Hello, world!");

// 2️⃣ Configure SVG save options to embed fonts
SvgSaveOptions svgOptions = new SvgSaveOptions
{
    EmbedFonts = true,                     // embed the font data
    FontVariationSelectors = true         // enable variation selector support (v25.9)
};

// 3️⃣ Save the workbook as an SVG file
string svgPath = @"C:\Temp\EmbeddedFont.svg";
workbook.Save(svgPath, svgOptions);
```

**لماذا يعمل:**  
`EmbedFonts` ينسخ ملفات الخطوط المشار إليها في المصنف إلى قسم `<defs>` داخل SVG. عندما يقوم المتصفح بتحميل الملف، يقرأ تعريفات `<font-face>` المدمجة ويعرض النص تمامًا كما هو في Excel. `FontVariationSelectors` يضمن الحفاظ على الأحرف التي تتطلب محددات تباين Unicode (مثل الرموز التعبيرية أو بعض الخطوط الآسيوية).

**مشكلات شائعة**

- يجب أن يستخدم المصنف الأصلي خطًا مثبتًا على الجهاز الذي يشغل الكود؛ وإلا لن تتمكن Aspose من دمجه.
- ملفات الخطوط الكبيرة تزيد من حجم SVG. استخدم فقط الخطوط التي تحتاجها فعليًا.

---

## 2. حفظ المصنف كـ SVG (بدون دمج الخطوط)

أحيانًا تحتاج فقط إلى SVG خفيف الوزن وتكون مستعدًا للاعتماد على الخطوط المثبتة لدى المشاهد. تسمح لك فئة `SvgSaveOptions` نفسها بإيقاف دمج الخطوط.

### مثال على الكود

```csharp
using Aspose.Cells;

Workbook wb = new Workbook(@"C:\Data\Sample.xlsx");

// Disable font embedding for a smaller file
SvgSaveOptions opts = new SvgSaveOptions
{
    EmbedFonts = false,
    FontVariationSelectors = false
};

wb.Save(@"C:\Output\Sample.svg", opts);
```

**النتيجة:** الملف `Sample.svg` الناتج يحتوي على عناصر نصية عادية تشير إلى أسماء عائلات الخط الأصلية. إذا لم يتوفر تلك الخطوط لدى المشاهد، سيتراجع النص إلى الخط الافتراضي للنظام.

---

## 3. تصدير Excel إلى PowerPoint مع الحفاظ على قابلية تحرير كائنات OLE

غالبًا ما تحتاج عروض PowerPoint إلى دمج مخططات، جداول أو كائنات OLE أخرى تظل قابلة للتحرير بعد التصدير. يوفر `PresentationExportOptions` في Aspose.Cells مفتاحًا واحدًا للحفاظ على محتوى OLE.

### تنفيذ خطوة بخطوة

```csharp
using Aspose.Cells;
using Aspose.Cells.Export;

// Load a workbook that contains an OLE object (e.g., an embedded Word document)
Workbook wb = new Workbook(@"C:\Data\OleObject.xlsx");

// Configure export options to retain OLE objects
PresentationExportOptions pptOptions = new PresentationExportOptions
{
    ExportOleObjects = true   // keep OLE objects editable in the PPTX
};

// Save as PowerPoint presentation
wb.Save(@"C:\Output\ExcelToPpt.pptx", SaveFormat.Pptx, pptOptions);
```

**شرح:**  
عند ضبط `ExportOleObjects` على `true`، يتم تحويل كل كائن OLE من ورقة العمل إلى شكل PowerPoint أصلي يحافظ على الملف المدمج الأصلي. يمكن للمستخدمين النقر مزدوجًا على الشكل في PowerPoint لفتح محتوى OLE في تطبيقه الأصلي (Word، Excel، إلخ) وتعديله مباشرة.

**نصائح**

- تأكد من أن عارض PowerPoint المستهدف يدعم تحرير OLE (PowerPoint على سطح المكتب يدعم ذلك؛ بعض العارضات على الإنترنت قد لا تدعم).
- كائنات OLE الكبيرة تزيد من حجم ملف PPTX؛ فكر في ضغط الصور قبل دمجها.

---

## 4. ملء Excel من JSON باستخدام Smart Marker (الرئيس‑التفصيل)

يتيح لك Smart Marker دمج بيانات JSON أو XML أو DataTable في قالب Excel دون كتابة أي حلقات برمجية. تُنشئ الخاصية `RepeatWorksheet` ورقة عمل جديدة لكل سجل رئيسي، وهو مثالي لتقارير الرئيس‑التفصيل مثل الطلبات مع بنودها.

### شرح كامل

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;

// 1️⃣ Sample JSON representing master records with detail lines
string json = @"
[
  {
    ""OrderId"": 1,
    ""Customer"": ""Acme Corp"",
    ""Lines"": [
      { ""Item"": ""Widget A"", ""Qty"": 2, ""Price"": 9.99 },
      { ""Item"": ""Widget B"", ""Qty"": 1, ""Price"": 19.99 }
    ]
  },
  {
    ""OrderId"": 2,
    ""Customer"": ""Beta Ltd"",
    ""Lines"": [
      { ""Item"": ""Gadget C"", ""Qty"": 5, ""Price"": 4.99 }
    ]
  }
]";

// 2️⃣ Load the Excel template that contains Smart Marker tags
// Example tags in TemplateSheet.xlsx:
//   ${OrderId}   ${Customer}
//   ${Lines.Item}   ${Lines.Qty}   ${Lines.Price}
SmartMarkerProcessor sm = new SmartMarkerProcessor(new Workbook(@"C:\Templates\TemplateSheet.xlsx"));

// Enable worksheet repetition for each master record
sm.Options.RepeatWorksheet = true;

// 3️⃣ Process the JSON and generate the result workbook
sm.Process(json);

// 4️⃣ Save the populated workbook
sm.Workbook.Save(@"C:\Output\MasterDetailResult.xlsx");
```

**كيف يعمل:**  
يقوم Smart Marker بمسح القالب للعثور على العناصر النائبة المحاطة بـ `${}`. عندما تكون `RepeatWorksheet` مساوية لـ `true`، يقوم المعالج باستنساخ ورقة العمل القالب لكل كائن JSON من المستوى الأعلى (كل طلب). داخل كل ورقة مستنسخة، يتم توسيع مصفوفة `Lines` إلى جدول، مما ينتج تخطيطًا كلاسيكيًا للرئيس‑التفصيل.

**حالات حافة يجب مراعاتها**

- إذا كان هيكل JSON يحتوي على قيم `null`، يكتب Smart Marker خلايا فارغة؛ يمكنك تخصيص هذا السلوك باستخدام `sm.Options.NullValue`.
- الأحمال الكبيرة من JSON قد تؤدي إلى استهلاك عالي للذاكرة؛ فكر في تدفق البيانات أو المعالجة على دفعات.

---

## 5. تجميع كل شيء معًا – مشروع مثال كامل

فيما يلي تطبيق console بسيط يوضح جميع السيناريوهات الأربعة في ملف تنفيذي واحد. يمكنك تشغيله بعد تعديل مسارات الملفات.



## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات التي تم توضيحها في هذا الدليل. كل مورد يتضمن أمثلة شفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك الخاصة.

- [How to embed fonts in SVG when converting Excel files to SVG and PowerPoint](/cells/english/net/converting-excel-files-to-other-formats/how-to-embed-fonts-in-svg-when-converting-excel-files-to-svg/)
- [Save Excel Workbook as PDF with Custom Fonts using Aspose.Cells for .NET](/cells/english/net/workbook-operations/save-excel-workbook-pdf-custom-fonts-aspose-cells-net/)
- [Embed Fonts in HTML – Export Excel Workbook to HTML with Aspose.Cells](/cells/english/net/exporting-excel-to-html-with-advanced-options/embed-fonts-in-html-export-excel-workbook-to-html-with-aspos/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}