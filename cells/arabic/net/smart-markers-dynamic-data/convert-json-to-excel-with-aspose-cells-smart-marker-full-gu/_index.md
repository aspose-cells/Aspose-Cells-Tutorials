---
category: document-processing
date: 2026-12-20
description: Convert JSON to Excel using Aspose.Cells Smart Marker and export the
  worksheet to TXT, creating a result text file in minutes.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert JSON to Excel
- aspose cells smart marker
- export worksheet to txt
- generate txt from excel
- export result text file
language: ar
lastmod: 2026-12-20
og_description: تحويل JSON إلى Excel باستخدام Aspose.Cells Smart Marker. تعلّم كيفية
  تصدير ورقة العمل إلى TXT وإنشاء ملف نصي للنتيجة بسرعة.
og_image_alt: Illustration of JSON data flowing into an Excel sheet and being saved
  as a TXT file
og_title: تحويل JSON إلى Excel باستخدام Aspose.Cells Smart Marker – خطوة بخطوة
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Convert JSON to Excel using Aspose.Cells Smart Marker and export the
    worksheet to TXT, creating a result text file in minutes.
  headline: Convert JSON to Excel with Aspose.Cells Smart Marker – full guide
  type: TechArticle
- description: Convert JSON to Excel using Aspose.Cells Smart Marker and export the
    worksheet to TXT, creating a result text file in minutes.
  name: Convert JSON to Excel with Aspose.Cells Smart Marker – full guide
  steps:
  - name: '**Define the JSON source** – a simple array of objects.'
    text: '**Define the JSON source** – a simple array of objects.'
  - name: '**Create a workbook and add a Smart Marker** that expects a single value
      (the whole JSON array).'
    text: '**Create a workbook and add a Smart Marker** that expects a single value
      (the whole JSON array).'
  - name: '**Configure Smart Marker options** so the array is treated as one entity
      (`ArrayAsSingle = true`).'
    text: '**Configure Smart Marker options** so the array is treated as one entity
      (`ArrayAsSingle = true`).'
  - name: '**Process the Smart Marker** and **export the worksheet to TXT** using
      `ExportDataTable` and `File.WriteAllText`.'
    text: '**Process the Smart Marker** and **export the worksheet to TXT** using
      `ExportDataTable` and `File.WriteAllText`.'
  - name: '**Verify** that the generated text file contains the expected output.'
    text: '**Verify** that the generated text file contains the expected output.'
  type: HowTo
tags:
- Aspose.Cells
- JSON
- Excel automation
- Text export
title: تحويل JSON إلى Excel باستخدام Aspose.Cells Smart Marker – دليل كامل
url: /ar/net/smart-markers-dynamic-data/convert-json-to-excel-with-aspose-cells-smart-marker-full-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# تحويل JSON إلى Excel باستخدام Aspose.Cells Smart Marker – دليل كامل

إذا كنت بحاجة إلى **تحويل JSON إلى Excel**، فإن هذا الدرس يوضح لك طريقة مختصرة للقيام بذلك باستخدام Aspose.Cells Smart Marker. ستتعلم أيضًا كيفية **تصدير ورقة العمل إلى TXT** و**إنشاء ملف نصي للنتيجة** دون مغادرة مشروع .NET الخاص بك.

التعامل مع بيانات JSON في جداول البيانات هو طلب شائع — سواء كنت تبني لوحة تقارير، أو تستورد نتائج API، أو تُعد البيانات للتحليلات اللاحقة. يتيح لك Aspose.Cells Smart Marker ربط هياكل JSON مباشرةً بخلايا Excel، ويمكن لنفس الـ API كتابة الورقة النهائية إلى ملف نصي عادي. بنهاية هذا الدليل ستحصل على برنامج قابل للتنفيذ يقوم بـ:

* قراءة مصفوفة JSON،
* إدراج Smart Marker يعامل المصفوفة بأكملها كقيمة واحدة،
* معالجة Smart Marker، و
* تصدير ملف النص الناتج إلى موقع تختاره.

## المتطلبات المسبقة

| المتطلب | السبب |
|-------------|--------|
| .NET 6.0 أو أحدث | Aspose.Cells for .NET يدعم .NET 6+ ويوفر الفئة `SmartMarkerOptions`. |
| حزمة NuGet لـ Aspose.Cells for .NET | المكتبة تحتوي على `Workbook` و `Worksheet` ووظائف Smart Marker. |
| معرفة أساسية بـ C# | الكود يستخدم تراكيب C# القياسية (`string`، تهيئة الكائنات). |
| بيئة تطوير متكاملة (Visual Studio، Rider، أو VS Code) | لتحويل وتجميع المثال. |

Install the package via the .NET CLI:

```bash
dotnet add package Aspose.Cells
```

## نظرة عامة على الحل

1. **تحديد مصدر JSON** – مصفوفة بسيطة من الكائنات.  
2. **إنشاء مصنف وإضافة Smart Marker** يتوقع قيمة واحدة (مصفوفة JSON بأكملها).  
3. **تهيئة خيارات Smart Marker** بحيث تُعامل المصفوفة ككيان واحد (`ArrayAsSingle = true`).  
4. **معالجة Smart Marker** و**تصدير ورقة العمل إلى TXT** باستخدام `ExportDataTable` و `File.WriteAllText`.  
5. **التحقق** من أن ملف النص الناتج يحتوي على النتيجة المتوقعة.

أسفل كل خطوة ستشاهد الكود الدقيق وتفسيرًا مختصرًا لـ **سبب** أهمية الخطوة.

## الخطوة 1: تحديد مصدر JSON الذي سيُستخدم بواسطة Smart Marker

```csharp
// Step 1: Define the JSON source that will be used by the Smart Marker
string jsonString = "[{\"Name\":\"Alice\"},{\"Name\":\"Bob\"}]";
```

*لماذا هذا مهم*:  
Smart Marker يقرأ سلسلة JSON في وقت التشغيل. من خلال إبقاء JSON في متغير `string` يمكنك استبداله لاحقًا بقراءة ملف (`File.ReadAllText`) أو استجابة HTTP دون تغيير باقي الكود.

## الخطوة 2: إنشاء مصنف جديد والحصول على ورقة العمل الأولى

```csharp
// Step 2: Create a new workbook and get the first worksheet
Workbook workbook = new Workbook();                     // an empty Excel file in memory
Worksheet worksheet = workbook.Worksheets[0];           // the default first sheet
```

*لماذا هذا مهم*:  
`Workbook` يمثل ملف Excel. الوصول إلى `Worksheets[0]` يمنحك مقبضًا للورقة الأولى حيث سيتم وضع Smart Marker.

## الخطوة 3: إدراج Smart Marker يتوقع قيمة واحدة (مصفوفة JSON بأكملها)

```csharp
// Step 3: Insert a Smart Marker that expects a single value (the whole JSON array)
worksheet.Cells["A1"].PutValue("&=SmartMarker:JsonArray");
```

*لماذا هذا مهم*:  
المؤشر `&=SmartMarker:JsonArray` يخبر Aspose.Cells باستبدال الخلية بقيمة المتغير `JsonArray` (سلسلة JSON من الخطوة 1). لأننا سنضبط `ArrayAsSingle = true`، تُدرج المصفوفة بالكامل كقيمة خلية واحدة بدلاً من التوسيع إلى صفوف.

## الخطوة 4: تهيئة خيارات Smart Marker لمعالجة المصفوفة بأكملها كقيمة واحدة

```csharp
// Step 4: Configure Smart Marker options to treat the entire array as one value
SmartMarkerOptions smartMarkerOptions = new SmartMarkerOptions
{
    ArrayAsSingle = true   // The whole JSON array is processed as a single entity
};
```

*لماذا هذا مهم*:  
`ArrayAsSingle` هو الإعداد الرئيسي لـ **تحويل JSON إلى Excel** عندما تريد ظهور نص JSON الخام في خلية. بدون هذا الإعداد، سيحاول Aspose.Cells ربط كل عنصر من المصفوفة بصفوف منفصلة، وهذا ليس ما نحتاجه لتصدير بسيط.

## الخطوة 5: معالجة Smart Marker وتصدير ورقة العمل إلى ملف TXT

```csharp
// Step 5: Process the Smart Marker and export the worksheet to a TXT file
workbook.CalculateFormula(smartMarkerOptions); // runs the Smart Marker engine

// Export the used range of the worksheet to a DataTable
DataTable dt = worksheet.ExportDataTable(0, 0, true);

// Write the DataTable content to a plain‑text file (tab‑delimited by default)
string outputPath = Path.Combine(Environment.CurrentDirectory, "Result.txt");
File.WriteAllText(outputPath, ConvertDataTableToText(dt));

Console.WriteLine($"Result text file created at: {outputPath}");
```

```csharp
// Helper method that converts a DataTable to a tab‑delimited string
static string ConvertDataTableToText(DataTable table)
{
    var lines = new List<string>();

    // Optional: include column headers
    lines.Add(string.Join("\t", table.Columns.Cast<DataColumn>()
                                          .Select(col => col.ColumnName)));

    foreach (DataRow row in table.Rows)
    {
        lines.Add(string.Join("\t", row.ItemArray));
    }

    return string.Join(Environment.NewLine, lines);
}
```

*لماذا هذا مهم*:  

* `Workbook.CalculateFormula` يشغّل محرك Smart Marker باستخدام الخيارات التي عرّفناها.  
* `Worksheet.ExportDataTable` يستخرج النطاق المستخدم إلى `DataTable`.  
* `File.WriteAllText` يكتب تلك البيانات إلى `Result.txt`، مُلبيًا متطلب **تصدير ملف النص الناتج**.  
* طريقة المساعدة (helper) تُنسّق الجدول كملف نصي مفصول بعلامات تبويب، وهو التخطيط الافتراضي عند التصدير إلى TXT.

### النتيجة المتوقعة

بعد تشغيل البرنامج، افتح `Result.txt`. يجب أن ترى سطرًا واحدًا يحتوي على مصفوفة JSON:

```
[{"Name":"Alice"},{"Name":"Bob"}]
```

إذا قمت أيضًا بحفظ المصنف (`workbook.Save("Output.xlsx")`) فسترى نفس سلسلة JSON في الخلية **A1**.

## مثال كامل قابل للتنفيذ

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.IO;
using Aspose.Cells;

class JsonToExcelDemo
{
    static void Main()
    {
        // 1. JSON source
        string jsonString = "[{\"Name\":\"Alice\"},{\"Name\":\"Bob\"}]";

        // 2. Create workbook and worksheet
        Workbook workbook = new Workbook();
        Worksheet worksheet = workbook.Worksheets[0];

        // 3. Insert Smart Marker that expects the whole JSON array
        worksheet.Cells["A1"].PutValue("&=SmartMarker:JsonArray");

        // 4. Configure Smart Marker to treat the array as a single value
        SmartMarkerOptions options = new SmartMarkerOptions
        {
            ArrayAsSingle = true
        };

        // 5. Process Smart Marker
        workbook.CalculateFormula(options);

        // 6. Export worksheet content to a TXT file
        DataTable dt = worksheet.ExportDataTable(0, 0, true);
        string txtPath = Path.Combine(Environment.CurrentDirectory, "Result.txt");
        File.WriteAllText(txtPath, ConvertDataTableToText(dt));

        Console.WriteLine($"JSON has been converted to Excel and exported to: {txtPath}");
    }

    // Helper: convert DataTable to tab‑delimited text
    static string ConvertDataTableToText(DataTable table)
    {
        var lines = new List<string>();
        lines.Add(string.Join("\t", table.Columns.Cast<DataColumn>()
                                                .Select(col => col.ColumnName)));
        foreach (DataRow row in table.Rows)
        {
            lines.Add(string.Join("\t", row.ItemArray));
        }
        return string.Join(Environment.NewLine, lines);
    }
}
```

انسخ الكود إلى مشروع وحدة تحكم جديد، استعد حزمة NuGet الخاصة بـ Aspose.Cells، وشغّله. سيقوم البرنامج بـ **تحويل JSON إلى Excel**، وضع سلسلة JSON في الخلية **A1**، و**إنشاء ملف TXT من Excel** باسم `Result.txt`.

## التغييرات الشائعة وحالات الحافة

| السيناريو | التعديل |
|----------|------------|
| **حجم JSON كبير** (ميغابايت) | زيادة `Workbook.Settings.MaxRows` إذا كنت بحاجة لتوسيع الصفوف، أو كتابة JSON مباشرةً إلى ملف نصي دون إشراك Excel. |
| **كائنات متداخلة** (مثال: `[{ "User": {"Name":"Alice"}}]`) | استخدام Smart Marker أكثر تحديدًا مثل `&=SmartMarker:User.Name` وضبط `ArrayAsSingle = false` لتوسيع الصفوف. |
| **الحاجة إلى رؤوس أعمدة** | كتابة صف رأس قبل المؤشر (`worksheet.Cells["A1"].PutValue("UserData");`) وبدء المؤشر عند `A2`. |
| **التصدير إلى CSV بدلاً من TXT** | استبدال المساعدة بـ `workbook.Save("Result.csv", SaveFormat.CSV);`. |
| **مصفوفات JSON متعددة** | تعريف مؤشرات إضافية (`&=SmartMarker:AnotherArray`) ومعالجتها باستخدام `SmartMarkerOptions` منفصلة إذا كانت تحتاج إلى معالجة مختلفة. |

### نصيحة احترافية

عند **تصدير ورقة العمل إلى TXT**، الفاصل الافتراضي هو حرف تبويب. إذا كنت بحاجة إلى ملف مفصول بفواصل، عدل المساعدة لاستخدام `,` كفاصل:

```csharp
lines.Add(string.Join(",", row.ItemArray));
```

## الخلاصة

أصبح لديك الآن نمط كامل وجاهز للإنتاج لـ **تحويل JSON إلى Excel** باستخدام Aspose.Cells Smart Marker، وتعرف كيف **تصدير ورقة العمل إلى TXT** لإنشاء **ملف نصي للنتيجة**. هذه الطريقة تحافظ على قصر الكود، وتجنب التحليل اليدوي، وتعمل مع أي JSON يمكن تمثيله كسلسلة.

التالي، فكر في استكشاف:

* ميزات **Aspose.Cells Smart Marker** المتقدمة مثل التكرار على المجموعات،
* كتابة ملف Excel إلى صيغ أخرى (`XLSX`، `CSV`) لتوافق أوسع،
* استخدام **ملف النص الناتج** كخطوة وسيطة لسلاسل البيانات التي تستهلك مدخلات نصية عادية.

لا تتردد في تجربة هياكل JSON مختلفة، إضافة تنسيق إلى ورقة Excel، أو ربط عدة Smart Markers معًا. برمجة سعيدة!

## ما الذي ينبغي أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات التي تم توضيحها في هذا الدليل. كل مصدر يتضمن أمثلة كود كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [إنشاء Excel من بيانات JSON باستخدام Aspose.Cells Smart Marker في .NET](/cells/english/net/smart-markers-dynamic-data/how-to-create-excel-from-json-data-with-aspose-cells-and-sma/)
- [كيفية تحويل JSON إلى Excel وتعبئة Excel من JSON باستخدام Aspose.Cells](/cells/english/java/excel-import-export/how-to-convert-json-to-excel-and-populate-excel-from-json-us/)
- [كيفية تصدير txt من Excel باستخدام Java و Aspose.Cells](/cells/english/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}