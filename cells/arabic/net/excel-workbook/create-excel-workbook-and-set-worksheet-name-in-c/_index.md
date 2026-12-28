---
category: general
date: 2026-12-28
description: إنشاء مصنف إكسل في C# وتسمية ورقة عمل إكسل أثناء كتابة بيانات تعريف مخصصة.
  اتبع هذا الدليل خطوة بخطوة لإنشاء ملف XLSB.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook
- set worksheet name
- name excel worksheet
- create worksheet with name
- write custom metadata
language: ar
lastmod: 2026-12-28
og_description: إنشاء مصنف إكسل في C# وتسمية ورقة العمل في إكسل أثناء كتابة بيانات
  تعريف مخصصة. يوضح هذا الدرس حلاً كاملاً قابلاً للتنفيذ.
og_image_alt: Create excel workbook illustration showing a saved XLSB file with custom
  metadata
og_title: إنشاء مصنف إكسل وتعيين اسم ورقة العمل في C# – دليل كامل
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Create excel workbook in C# and name excel worksheet while writing
    custom metadata. Follow this step‑by‑step guide to generate an XLSB file.
  headline: Create excel workbook and set worksheet name in C#
  type: TechArticle
- description: Create excel workbook in C# and name excel worksheet while writing
    custom metadata. Follow this step‑by‑step guide to generate an XLSB file.
  name: Create excel workbook and set worksheet name in C#
  steps:
  - name: Expected result
    text: '* A file named `output.xlsb` appears in the specified directory. * Opening
      the file in Excel shows a single sheet titled **DataSheet**. * In **File → Info
      → Properties → Advanced Properties → Custom**, you’ll find the two custom properties
      (`ReportId` = 12345, `GeneratedBy` = MyApp).'
  - name: Adding multiple worksheets with specific names
    text: 'If your report needs several sheets, repeat the `Add` method:'
  - name: Handling existing files
    text: Attempting to overwrite a file that is open in Excel throws an `IOException`.
      Wrap the `Save` call in a `try/catch` block and either close the file or choose
      a new name.
  - name: Setting worksheet‑level data
    text: 'To populate cells, use the `Cells` collection of a worksheet:'
  - name: Setting workbook‑level custom properties
    text: If you need metadata that applies to the whole workbook (as shown in Step
      3), keep using `workbook.CustomDocumentProperties`. There is no separate worksheet‑level
      custom‑property collection in Aspose.Cells.
  type: HowTo
tags:
- C#
- Aspose.Cells
- Excel automation
title: إنشاء مصنف إكسل وتعيين اسم ورقة العمل في C#
url: /ar/net/excel-workbook/create-excel-workbook-and-set-worksheet-name-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# إنشاء دفتر عمل إكسل وتعيين اسم ورقة العمل في C#

إذا كنت بحاجة إلى **إنشاء دفتر عمل إكسل** برمجيًا، يوضح لك هذا الدليل بالضبط كيفية القيام بذلك. ستتعلم كيفية تعيين اسم ورقة العمل، إضافة بيانات تعريف مخصصة، وحفظ الملف كدفتر عمل ثنائي XLSB—كل ذلك في بضع خطوات مختصرة.

العمل مع ملفات إكسل هو طلب شائع للتقارير، تصدير البيانات، أو توليد المستندات تلقائيًا. يغطي هذا البرنامج التعليمي كل ما تحتاجه، من إعداد المشروع إلى الملف المحفوظ النهائي، ويستخدم مكتبة Aspose.Cells لأنها تتعامل مع تنسيق XLSB دون الحاجة إلى Microsoft Office على الجهاز المضيف.

## المتطلبات المسبقة

قبل أن تبدأ، تأكد من أن لديك:

* .NET 6.0 SDK أو أحدث (الكود يعمل أيضًا مع .NET Framework 4.6+).  
* بيئة تطوير مثل Visual Studio 2022 أو VS Code.  
* حزمة NuGet **Aspose.Cells for .NET** (`Install-Package Aspose.Cells`).  
* إذن كتابة إلى دليل الإخراج الذي ستحدده.

لا يلزم أي تكوين إضافي؛ المكتبة تأتي مع جميع الترميزات المطلوبة لتنسيق XLSB.

## الخطوة 1: إنشاء دفتر عمل إكسل باستخدام Aspose.Cells

العملية الأولى هي إنشاء كائن **Workbook**. هذا الكائن يمثل ملف إكسل بالكامل ويمنحك الوصول إلى مجموعة أوراق العمل الخاصة به.

```csharp
using System;
using Aspose.Cells;

namespace ExcelDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Create a new workbook instance
            Workbook workbook = new Workbook();

            // The workbook automatically contains one default worksheet at index 0
            Worksheet sheet = workbook.Worksheets[0];
```

إنشاء دفتر العمل بهذه الطريقة يضمن أن الملف **في الذاكرة** وجاهز للمزيد من التعديلات قبل كتابته إلى القرص.

## الخطوة 2: تعيين اسم ورقة العمل (set worksheet name)

الآن بعد أن لديك مرجعًا لورقة العمل، يمكنك **تعيين اسم ورقة العمل**. إعطاء اسم ذو معنى يحسن من قابلية القراءة عندما يفتح المستخدمون الملف لاحقًا.

```csharp
            // Step 2: Rename the default worksheet
            sheet.Name = "DataSheet";

            // Alternative: create a new worksheet with a specific name
            // Worksheet newSheet = workbook.Worksheets.Add("Summary");
```

خاصية `Name` هي الطريقة الأكثر مباشرة لـ **تسمية ورقة إكسل**. إذا احتجت إلى **إنشاء ورقة عمل باسم** لاحقًا، استخدم التحميل الزائد `Add(string)` كما هو موضح في التعليق.

## الخطوة 3: كتابة بيانات تعريف مخصصة (write custom metadata)

يمكن لدفاتر إكسل تخزين أزواج مفتاح‑قيمة عشوائية تُسمى *خصائص المستند المخصصة*. هذه مفيدة لتتبع معرفات التقارير، معلومات المؤلف، أو أي سياق تجاري آخر.

```csharp
            // Step 3: Add custom document properties to the workbook
            workbook.CustomDocumentProperties.Add("ReportId", 12345);
            workbook.CustomDocumentProperties.Add("GeneratedBy", "MyApp");
```

مجموعة `CustomDocumentProperties` تتصرف كقاموس. كل إدخال يُحفظ داخل ملف XLSX/XLSB ويمكن قراءته لاحقًا بواسطة أدوات أخرى أو تشغيلات لاحقة لتطبيقك.

## الخطوة 4: حفظ دفتر العمل بتنسيق XLSB الثنائي

أخيرًا، احفظ دفتر العمل إلى القرص باستخدام طريقة `Save`. يحدد تعداد `SaveFormat.Xlsb` لـ Aspose.Cells كتابة ملف XLSB ثنائي، وهو أكثر ضغطًا من XLSX القياسي.

```csharp
            // Step 4: Save the workbook as an XLSB file
            string outputPath = @"YOUR_DIRECTORY\output.xlsb";
            workbook.Save(outputPath, SaveFormat.Xlsb);

            Console.WriteLine($"Workbook saved successfully to {outputPath}");
        }
    }
}
```

عند تشغيل البرنامج، سترى رسالة في وحدة التحكم تؤكد موقع الملف الذي تم إنشاؤه حديثًا.

### النتيجة المتوقعة

* ملف باسم `output.xlsb` يظهر في الدليل المحدد.  
* فتح الملف في Excel يظهر ورقة واحدة بعنوان **DataSheet**.  
* في **File → Info → Properties → Advanced Properties → Custom**، ستجد الخاصيتين المخصصتين (`ReportId` = 12345, `GeneratedBy` = MyApp).

![Create excel workbook illustration](image.png){.align-center alt="رسم توضيحي لإنشاء دفتر عمل إكسل يُظهر ملف XLSB محفوظ مع بيانات تعريف مخصصة"}

## الاختلافات الشائعة وحالات الحافة

### إضافة عدة أوراق عمل بأسماء محددة

إذا كان تقريرك يحتاج إلى عدة أوراق، كرر طريقة `Add`:

```csharp
Worksheet summary = workbook.Worksheets.Add("Summary");
Worksheet details = workbook.Worksheets.Add("Details");
```

### التعامل مع الملفات الموجودة

محاولة الكتابة فوق ملف مفتوح في Excel تُسبب استثناء `IOException`. غلف استدعاء `Save` داخل كتلة `try/catch` وأغلق الملف أو اختر اسمًا جديدًا.

```csharp
try
{
    workbook.Save(outputPath, SaveFormat.Xlsb);
}
catch (IOException ex)
{
    Console.WriteLine("File is in use. Choose a different name or close the file.");
}
```

### تعيين بيانات على مستوى ورقة العمل

لملء الخلايا، استخدم مجموعة `Cells` الخاصة بورقة العمل:

```csharp
sheet.Cells["A1"].PutValue("Hello, world!");
sheet.Cells["B2"].PutValue(2024);
```

### تعيين خصائص مخصصة على مستوى دفتر العمل

إذا كنت بحاجة إلى بيانات تعريف تنطبق على كامل دفتر العمل (كما هو موضح في الخطوة 3)، استمر في استخدام `workbook.CustomDocumentProperties`. لا توجد مجموعة خصائص مخصصة منفصلة على مستوى ورقة العمل في Aspose.Cells.

## نصائح احترافية

* **نصيحة الأداء:** عند إنشاء دفاتر عمل كبيرة، عطل الحساب التلقائي (`workbook.Settings.CalculateFormula = false`) حتى بعد تعبئة جميع البيانات.  
* **نصيحة الذاكرة:** لملفات XLSB الكبيرة جدًا، فكر في استخدام واجهات برمجة التطبيقات المتدفقة (`Workbook.CreateStream`) لتجنب تحميل الملف بالكامل في الذاكرة.  
* **نصيحة التوافق:** XLSB مدعوم من Excel 2007 وما بعده. إذا كنت بحاجة لدعم إصدارات أقدم، انتقل إلى `SaveFormat.Xlsx`.

## الخلاصة

أنت الآن تعرف كيف **تنشئ دفتر عمل إكسل**، **تعيّن اسم ورقة العمل**، و**تكتب بيانات تعريف مخصصة** باستخدام Aspose.Cells في C#. تُظهر الحل الكامل نمطًا نظيفًا وقابلًا لإعادة الاستخدام يمكنك توسيعه لتقارير متعددة الأوراق، بيانات تعريف أغنى، أو صيغ إخراج بديلة مثل XLSX أو CSV.

بعد ذلك، قد تستكشف:

* **ملء الخلايا بالبيانات** (`sheet.Cells["A1"].PutValue("Hello")`);
* **تطبيق التنسيق** (`Style style = workbook.CreateStyle(); style.Font.Color = System.Drawing.Color.Blue;`);
* **تصدير إلى PDF** (`workbook.Save("report.pdf", SaveFormat.Pdf)`).

هذه المواضيع تبني مباشرةً على المفاهيم التي تم تغطيتها هنا وستساعدك على إنشاء حلول إكسل قوية ومؤتمتة لأي تطبيق .NET. Happy coding!

## ماذا يجب أن تتعلم بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات التي تم توضيحها في هذا الدليل. كل مورد يتضمن أمثلة شفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك الخاصة.

- [إنشاء دفتر عمل إكسل – إضافة خصائص مخصصة وحفظ كـ XLSB](/cells/english/net/document-properties/create-excel-workbook-add-custom-properties-and-save-as-xlsb/)
- [إنشاء دفتر عمل إكسل وكتابة البيانات في C# – دليل خطوة بخطوة كامل](/cells/english/net/excel-workbook/create-excel-workbook-and-write-data-in-c-full-step-by-step/)
- [إنشاء دفتر عمل إكسل وإضافة تاريخ إلى ورقة العمل في C#](/cells/english/net/excel-workbook/create-excel-workbook-and-add-date-to-worksheet-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}