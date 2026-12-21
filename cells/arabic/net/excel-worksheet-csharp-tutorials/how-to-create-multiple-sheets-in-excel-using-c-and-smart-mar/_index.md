---
category: general
date: 2026-12-20
description: إنشاء عدة أوراق في Excel باستخدام C# مع ورقة رئيسية، أسماء صديقة للتكرار،
  وحفظ المصنف بصيغة XLSX برمجيًا.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create multiple sheets in Excel using C#
- create master sheet
- save workbook xlsx
- allow duplicate sheet names
- generate excel sheets programmatically
language: ar
lastmod: 2026-12-20
og_description: إنشاء عدة أوراق في Excel باستخدام C#. تعلم كيفية بناء ورقة رئيسية،
  السماح بأسماء أوراق مكررة، وحفظ المصنف بصيغة XLSX برمجيًا.
og_image_alt: Diagram illustrating how to create multiple sheets in an Excel workbook
  with a master sheet
og_title: Create multiple sheets in Excel with C# – step‑by‑step guide
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create multiple sheets in Excel using C# with a master sheet, duplicate‑friendly
    names, and save the workbook XLSX programmatically.
  headline: How to create multiple sheets in Excel using C# and Smart Markers
  type: TechArticle
- description: Create multiple sheets in Excel using C# with a master sheet, duplicate‑friendly
    names, and save the workbook XLSX programmatically.
  name: How to create multiple sheets in Excel using C# and Smart Markers
  steps:
  - name: Prerequisites
    text: '* .NET 6.0 or later installed. * A valid Aspose.Cells for .NET license
      (the free trial works for development). * Basic familiarity with C# and Excel
      concepts.'
  - name: Set up the project and add Aspose.Cells
    text: '1. Create a new console project:'
  - name: Create a master sheet that contains the Smart Marker
    text: The master sheet holds a Smart Marker expression that references the data
      source. When the engine processes the workbook, it creates a new detail sheet
      for each record in the source collection.
  - name: Prepare the data source
    text: Smart Markers read from any object that implements `IEnumerable`. Here we
      use a simple list of anonymous objects.
  - name: Allow duplicate sheet names with SmartMarkerOptions
    text: By default the engine creates unique sheet names (`OrderDetail1`, `OrderDetail2`,
      …). To reuse the same name for every generated sheet you must enable the `IsSameNameAllowed`
      flag and optionally set a base name with `DetailSheetNewName`.
  - name: Process the Smart Marker and generate the sheets
    text: Instead of the non‑existent `CalculateFormula` method, the correct approach
      uses `WorkbookDesigner`.
  - name: Save the workbook XLSX file
    text: '```csharp // 6: Save the workbook as an XLSX file string outputPath = "./DuplicatedSheets.xlsx";
      workbook.Save(outputPath, SaveFormat.Xlsx); System.Console.WriteLine($"Workbook
      saved to {outputPath}"); } } ```'
  type: HowTo
tags:
- C#
- Aspose.Cells
- Excel automation
title: How to create multiple sheets in Excel using C# and Smart Markers
url: /ar/net/excel-worksheet-csharp-tutorials/how-to-create-multiple-sheets-in-excel-using-c-and-smart-mar/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية إنشاء أوراق متعددة في Excel باستخدام C# و Smart Markers

إذا كنت بحاجة إلى **إنشاء أوراق متعددة في Excel باستخدام C#**، فإن هذا الدليل يوضح لك كيفية القيام بذلك باستخدام ورقة رئيسية، وأسماء أوراق صديقة للتكرار، وخطوة نهائية **حفظ المصنف XLSX**. سترى مثالًا كاملاً قابلاً للتنفيذ يستخدم Aspose.Cells .NET API، يشرح لماذا كل إعداد مهم، ويغطي الحالات الحدية الشائعة.

بنهاية هذا الدليل ستكون قادرًا على إنشاء أوراق Excel برمجيًا، والتحكم في تسمية الأوراق، وإنتاج ملف XLSX نظيف جاهز للمعالجة اللاحقة.

## ما ستتعلمه

* كيفية **إنشاء ورقة رئيسية** تُدير إنشاء أوراق التفصيل.  
* كيفية تكوين **SmartMarkerOptions** بحيث يُسمح بأسماء أوراق مكررة.  
* كيفية **حفظ ملف المصنف XLSX** إلى القرص باستدعاء طريقة واحدة.  
* نصائح للتعامل مع مجموعات بيانات كبيرة وتجنب تصادم الأسماء عندما **تسمح بأسماء أوراق مكررة**.  

### المتطلبات المسبقة

* .NET 6.0 أو أحدث مثبت.  
* رخصة صالحة لـ Aspose.Cells for .NET (الإصدار التجريبي المجاني يعمل للتطوير).  
* إلمام أساسي بـ C# ومفاهيم Excel.  

> **ملاحظة:** جميع مقتطفات الشيفرة تُجمع كما هي؛ لا توجد حزم NuGet إضافية مطلوبة بخلاف `Aspose.Cells`.

![Diagram showing create multiple sheets workflow](/images/create-multiple-sheets-workflow.png){.align-center alt="مخطط يوضح كيفية إنشاء أوراق متعددة في مصنف Excel باستخدام ورقة رئيسية"}

## إنشاء أوراق متعددة في Excel باستخدام C#

الأقسام التالية تستعرض كل خطوة مطلوبة لبناء المصنف.

### الخطوة 1: إعداد المشروع وإضافة Aspose.Cells

1. إنشاء مشروع وحدة تحكم جديد:

   ```bash
   dotnet new console -n ExcelSmartMarkerDemo
   cd ExcelSmartMarkerDemo
   ```

2. إضافة حزمة Aspose.Cells:

   ```bash
   dotnet add package Aspose.Cells
   ```

3. فتح `Program.cs`. جميع الشيفرات اللاحقة موجودة في هذا الملف.

### الخطوة 2: إنشاء ورقة رئيسية تحتوي على Smart Marker

تحتوي الورقة الرئيسية على تعبير Smart Marker يشير إلى مصدر البيانات. عندما يعالج المحرك المصنف، ينشئ ورقة تفصيل جديدة لكل سجل في مجموعة المصدر.

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        // 2.1: Create a new workbook and get the first worksheet (master sheet)
        Workbook workbook = new Workbook();
        Worksheet masterSheet = workbook.Worksheets[0];
        masterSheet.Name = "Master";

        // 2.2: Insert a Smart Marker that will generate detail sheets for each order
        // The marker uses the syntax &=SmartMarker:Orders to repeat the block for each item.
        masterSheet.Cells["A1"].PutValue("&=SmartMarker:Orders");
        masterSheet.Cells["A2"].PutValue("Order ID:");
        masterSheet.Cells["B2"].PutValue("&=Orders.OrderID");
        masterSheet.Cells["A3"].PutValue("Customer:");
        masterSheet.Cells["B3"].PutValue("&=Orders.CustomerName");
        masterSheet.Cells["A4"].PutValue("Total:");
        masterSheet.Cells["B4"].PutValue("&=Orders.Total");
```

**لماذا يعمل هذا:**  
`Workbook` ينشئ ملف Excel في الذاكرة. إعادة تسمية ورقة العمل الأولى إلى **Master** تجعل النية واضحة. سلسلة Smart Marker `&=SmartMarker:Orders` تخبر Aspose.Cells بالتكرار عبر مجموعة تسمى `Orders` وإنشاء ورقة منفصلة لكل عنصر.

### الخطوة 3: إعداد مصدر البيانات

Smart Markers تقرأ من أي كائن يطبق `IEnumerable`. هنا نستخدم قائمة بسيطة من الكائنات المجهولة.

```csharp
        // 3: Build a sample data source
        var orders = new List<object>
        {
            new { OrderID = 1001, CustomerName = "Alice",   Total = 250.75 },
            new { OrderID = 1002, CustomerName = "Bob",     Total = 120.00 },
            new { OrderID = 1003, CustomerName = "Charlie", Total = 560.40 }
        };
```

**لماذا يعمل هذا:**  
Aspose.Cells يفحص الخصائص العامة لكل كائن. أسماء الخصائص (`OrderID`, `CustomerName`, `Total`) تتطابق مع العناصر النائبة المعرفة في الورقة الرئيسية، لذا يستطيع المحرك استبدالها تلقائيًا.

### الخطوة 4: السماح بأسماء أوراق مكررة باستخدام SmartMarkerOptions

بشكل افتراضي، ينشئ المحرك أسماء أوراق فريدة (`OrderDetail1`, `OrderDetail2`, …). لإعادة استخدام نفس الاسم لكل ورقة مُنشأة، يجب تمكين علم `IsSameNameAllowed` واختيارياً تعيين اسم أساسي باستخدام `DetailSheetNewName`.

```csharp
        // 4: Configure SmartMarkerOptions to allow duplicate detail sheet names
        SmartMarkerOptions options = new SmartMarkerOptions
        {
            // Allow the same name for every generated sheet
            IsSameNameAllowed = true,
            // Base name for each detail sheet (all will be "OrderDetail")
            DetailSheetNewName = "OrderDetail"
        };
```

**لماذا يعمل هذا:**  
`IsSameNameAllowed = true` يخبر المحرك بعدم إعادة تسمية الأوراق المكررة تلقائيًا. `DetailSheetNewName` يحدد الاسم الدقيق الذي سيُعاد استخدامه.

### الخطوة 5: معالجة Smart Marker وإنشاء الأوراق

بدلاً من طريقة `CalculateFormula` غير الموجودة، النهج الصحيح يستخدم `WorkbookDesigner`.

```csharp
        // 5: Process the Smart Marker using the configured options and data source
        WorkbookDesigner designer = new WorkbookDesigner(workbook);
        designer.SetDataSource(new { Orders = orders });
        designer.Process(options);
```

**لماذا يعمل هذا:**  
`WorkbookDesigner` هو نقطة الدخول لمعالجة Smart Marker. `SetDataSource` يزود بسياق البيانات (`Orders`). `Process(options)` يقيم جميع العلامات، ويحترم `options` التي عرفناها، وينشئ أوراق **OrderDetail** ذات الأسماء المكررة.

### الخطوة 6: حفظ ملف المصنف XLSX

```csharp
        // 6: Save the workbook as an XLSX file
        string outputPath = "./DuplicatedSheets.xlsx";
        workbook.Save(outputPath, SaveFormat.Xlsx);
        System.Console.WriteLine($"Workbook saved to {outputPath}");
    }
}
```

**لماذا يعمل هذا:**  
الإصدار الزائد من `Save` الذي يأخذ مسار ملف و`SaveFormat.Xlsx` يكتب حزمة XLSX متوافقة مع المعايير. يمكن فتح الملف في Excel أو Google Sheets أو أي مكتبة تدعم تنسيق OpenXML.

#### النتيجة المتوقعة

تشغيل `dotnet run` ينشئ `DuplicatedSheets.xlsx` يحتوي على:

* ورقة باسم **Master** تحتوي على قالب Smart Marker الأصلي.  
* ثلاث أوراق جميعها باسم **OrderDetail**، كل واحدة مملوءة ببيانات طلب واحد.

افتح الملف في Excel للتحقق من أن كل ورقة **OrderDetail** تعرض `Order ID`، `Customer`، و`Total` الصحيح.

## المشكلات الشائعة وأفضل الممارسات

| المشكلة | سبب حدوثه | كيفية تجنبه |
|-------|----------------|-----------------|
| أسماء الأوراق المكررة تكتب فوق بعضها | Excel نفسه لا يسمح بوجود ورقتين بنفس الاسم في مصنف واحد. | استخدم `IsSameNameAllowed = true` فقط عندما تكون نيتك استبدال الورقة السابقة (مثلاً، تولد المصنف، تعالجه في مكان آخر، ثم تتخلص من النسخة القديمة). إذا كنت تحتاج جميع الأوراق تبقى، دع Aspose يولد أسماء فريدة أو أضف فهرس يدويًا. |
| مجموعات البيانات الكبيرة تسبب ضغطًا على الذاكرة | محرك Smart Marker يحمل المصنف بالكامل في الذاكرة قبل المعالجة. | عالج البيانات على دفعات، أو زد حد الذاكرة للعملية. فكر في استخدام `WorkbookDesigner` مع خيارات البث للملفات الكبيرة جدًا. |
| العناصر النائبة في Smart Marker مكتوبة بشكل خاطئ | المحرك لا يستطيع مطابقة العنصر النائب مع خاصية، فيترك الخلية فارغة. | تحقق من أن أسماء العناصر النائبة تتطابق تمامًا مع الخاصية |

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مورد يتضمن أمثلة شيفرة كاملة تعمل مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [إدارة ورقة Excel الرئيسية: نسخ ونقل الأوراق باستخدام Aspose.Cells .NET](/cells/english/net/worksheet-management/excel-manipulation-aspose-cells-dotnet/)
- [إنشاء أوراق تفصيل مكررة في Excel باستخدام C#](/cells/english/net/excel-copy-worksheet/create-duplicated-detail-sheets-in-excel-using-c/)
- [إنشاء مصنف Excel برمجيًا باستخدام Smart Markers](/cells/english/net/smart-markers-dynamic-data/create-excel-workbook-programmatically-using-smart-markers/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}