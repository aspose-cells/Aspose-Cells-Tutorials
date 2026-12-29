---
category: general
date: 2026-12-28
description: إزالة الفلتر التلقائي من Excel باستخدام C# و Aspose.Cells. تعلّم كيفية
  حذف الفلتر التلقائي، إيقاف تشغيل الفلتر التلقائي، وحذف فلتر جدول Excel في بضع خطوات
  بسيطة.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from excel
- how to delete autofilter
- turn off autofilter
- delete excel table filter
language: ar
lastmod: 2026-12-28
og_description: إزالة الفلتر التلقائي من إكسل فورًا. اتبع هذا الدليل لحذف الفلتر التلقائي،
  وإيقاف تشغيله، وتنظيف جداول إكسل باستخدام Aspose.Cells.
og_image_alt: Screenshot showing Excel worksheet after remove autofilter from excel
og_title: إزالة الفلتر التلقائي من Excel باستخدام Aspose.Cells – دليل C# سريع
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: remove autofilter from excel using C# and Aspose.Cells. Learn how to
    delete autofilter, turn off autofilter, and delete excel table filter in a few
    simple steps.
  headline: How to remove autofilter from Excel with Aspose.Cells
  type: TechArticle
tags:
- Aspose.Cells
- C#
- Excel automation
title: كيفية إزالة الفلتر التلقائي من إكسل باستخدام Aspose.Cells
url: /ar/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-with-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية إزالة الفلتر التلقائي من Excel باستخدام Aspose.Cells

إذا كنت بحاجة إلى **إزالة الفلتر التلقائي من Excel**، فإن هذا الدليل يوضح لك حلاً كاملاً جاهزًا للتنفيذ. سواءً كنت تقوم بتنظيف تقرير، أو إعداد بيانات للاستيراد، أو تريد مجرد مصنف مرتب، ستتعلم كيفية حذف الفلتر التلقائي، إيقاف تشغيله، وحذف فلتر جدول Excel باستخدام Aspose.Cells API.

يغطي البرنامج التعليمي كل ما تحتاجه: حزم NuGet المطلوبة، شرح خطوة‑ بخطوة للكود، ونصائح للتعامل مع الحالات الخاصة مثل وجود جداول متعددة في نفس الورقة. في النهاية ستحصل على طريقة C# قابلة لإعادة الاستخدام تزيل واجهة AutoFilter مع الحفاظ على بيانات الجدول الأساسية.

## إزالة الفلتر التلقائي من Excel – نظرة عامة

تُعيد هذه الفقرة تلخيص المشكلة والحل على مستوى عالٍ. ستقوم بتحميل المصنف، تحديد الجدول المستهدف، مسح AutoFilter الخاص به، ثم حفظ الملف مرة أخرى على القرص. يمكن تطبيق النمط نفسه على أي مصنف يحتوي على فلتر على مستوى الجدول.

## المتطلبات المسبقة

قبل أن تبدأ، تأكد من توفر ما يلي:

* .NET 6.0 أو أحدث (الكود يعمل أيضًا مع .NET Core 3.1 و .NET Framework 4.7+)
* Visual Studio 2022 أو أي بيئة تطوير C# تفضلها
* رخصة Aspose.Cells (التقييم المجاني يكفي للاختبار)
* مصنف يحتوي بالفعل على AutoFilter (يُستخدم ملف العينة `TableWithAutoFilter.xlsx` في المثال)

## تثبيت Aspose.Cells

أضف حزمة Aspose.Cells إلى مشروعك:

```bash
dotnet add package Aspose.Cells
```

أو استخدم واجهة مدير الحزم NuGet في Visual Studio. توفر الحزمة الفئات `Workbook` و `Worksheet` و `Table` اللازمة للتعامل مع ملفات Excel.

## الخطوة 1: تحميل المصنف الذي يحتوي على الجدول مع AutoFilter

```csharp
using Aspose.Cells;

// Provide the full path to the source workbook
string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";

Workbook workbook = new Workbook(sourcePath);
```

*لماذا هذه الخطوة مهمة*: تحميل المصنف يُنشئ تمثيلًا في الذاكرة لملف Excel، مما يتيح لك فحص محتوياته وتعديلها دون فتح Excel نفسه.

## الخطوة 2: الوصول إلى الورقة التي تحتوي على الجدول

```csharp
// Index 0 refers to the first worksheet; adjust if your table is elsewhere
Worksheet worksheet = workbook.Worksheets[0];
```

إذا كان لديك عدة أوراق عمل، يمكنك تحديد الورقة الصحيحة بالاسم:

```csharp
Worksheet worksheet = workbook.Worksheets["DataSheet"];
```

## الخطوة 3: استرجاع الجدول (ListObject) الذي تريد تنظيفه

```csharp
// The first ListObject on the sheet is accessed with index 0
Table table = worksheet.ListObjects[0];
```

*نصيحة*: عندما تحتوي ورقة على عدة جداول، قم بالتكرار عبر `worksheet.ListObjects` واختر الجدول الذي يتطابق `DisplayName` الخاص به مع هدفك.

## الخطوة 4: إزالة AutoFilter مع الحفاظ على الجدول سليمًا

```csharp
// Clear any filter criteria applied to the table
if (table.AutoFilter != null)
{
    // Remove all filter columns – this effectively turns off the AutoFilter UI
    table.AutoFilter.FilterColumns.Clear();
}
```

الكود أعلاه **يقوم بإيقاف تشغيل الفلتر التلقائي** للجدول المحدد دون حذف الجدول نفسه. تظل جميع الصفوف مرئية، وتستمر الصيغ التي تشير إلى الجدول في العمل.

### كيفية حذف الفلتر التلقائي من جداول متعددة

```csharp
foreach (Table tbl in worksheet.ListObjects)
{
    if (tbl.AutoFilter != null)
    {
        tbl.AutoFilter.FilterColumns.Clear(); // delete autofilter for each table
    }
}
```

تضمن الحلقة أن **كيفية حذف الفلتر التلقائي** من كل جدول في الورقة يتم معالجتها في تمريرة واحدة.

## الخطوة 5: حفظ المصنف بدون واجهة AutoFilter

```csharp
// Choose a new file name to avoid overwriting the original
string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";
workbook.Save(outputPath);
```

بعد الحفظ، عند فتح `Output_NoAutoFilter.xlsx` في Excel سترى الجدول بدون أي قوائم منسدلة للفلتر — تمامًا ما تتوقعه عندما **تزيل الفلتر التلقائي من Excel**.

## مثال كامل قابل للتنفيذ

فيما يلي البرنامج الكامل الذي يجمع جميع الخطوات معًا. انسخه إلى تطبيق Console وشغّله.

```csharp
using System;
using Aspose.Cells;

namespace RemoveAutoFilterDemo
{
    class Program
    {
        static void Main()
        {
            // Paths – adjust to your environment
            string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";
            string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";

            // 1. Load workbook
            Workbook workbook = new Workbook(sourcePath);

            // 2. Get the first worksheet
            Worksheet worksheet = workbook.Worksheets[0];

            // 3. Ensure the worksheet contains at least one table
            if (worksheet.ListObjects.Count == 0)
            {
                Console.WriteLine("No tables found on the worksheet.");
                return;
            }

            // 4. Access the first table (ListObject)
            Table table = worksheet.ListObjects[0];

            // 5. Remove the AutoFilter – this **turns off autofilter** for the table
            if (table.AutoFilter != null)
            {
                table.AutoFilter.FilterColumns.Clear();
            }

            // Optional: remove autofilter from all tables on the sheet
            // foreach (Table tbl in worksheet.ListObjects)
            // {
            //     if (tbl.AutoFilter != null) tbl.AutoFilter.FilterColumns.Clear();
            // }

            // 6. Save the modified workbook
            workbook.Save(outputPath);

            Console.WriteLine($"AutoFilter removed. Saved file: {outputPath}");
        }
    }
}
```

**الناتج المتوقع**  
عند تشغيل البرنامج، يطبع الـ console ما يلي:

```
AutoFilter removed. Saved file: C:\Data\Output_NoAutoFilter.xlsx
```

فتح ملف Excel الناتج يُظهر الجدول بدون أي أسهم للفلتر، مما يؤكد أن عملية **حذف فلتر جدول Excel** نجحت.

## أسئلة شائعة و

## ماذا يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مصدر يتضمن أمثلة كود كاملة مع شروحات خطوة‑ بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك الخاصة.

- [How to remove autofilter from Excel tables using C#](/cells/english/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-tables-using-c/)
- [Remove AutoFilter from Excel – Complete C# Guide](/cells/english/net/excel-autofilter-validation/remove-autofilter-from-excel-complete-c-guide/)
- [Clear filter UI in Excel with C# – Remove AutoFilter Button](/cells/english/net/excel-autofilter-validation/clear-filter-ui-in-excel-with-c-remove-autofilter-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}