---
category: general
date: 2026-12-28
description: Create excel workbook in C# and name excel worksheet while writing custom
  metadata. Follow this step‑by‑step guide to generate an XLSB file.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook
- set worksheet name
- name excel worksheet
- create worksheet with name
- write custom metadata
language: en
lastmod: 2026-12-28
og_description: Create excel workbook in C# and name excel worksheet while writing
  custom metadata. This tutorial shows a complete, runnable solution.
og_image_alt: Create excel workbook illustration showing a saved XLSB file with custom
  metadata
og_title: Create excel workbook and set worksheet name in C# – full guide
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
title: Create an XLSB workbook and set worksheet name in C# using Aspose.Cells
url: /net/excel-workbook/create-excel-workbook-and-set-worksheet-name-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Create an XLSB workbook and set worksheet name in C# using Aspose.Cells

If you need to **create excel workbook** programmatically, this guide shows you exactly how. You’ll learn to set the worksheet name, add custom metadata, and save the file as a binary XLSB workbook—all in a few concise steps.

Working with Excel files is a common requirement for reporting, data export, or automated document generation. This tutorial covers everything you need, from project setup to the final saved file, and it uses the Aspose.Cells library because it handles XLSB format without requiring Microsoft Office on the host machine.

## Prerequisites

Before you start, make sure you have:

* .NET 6.0 SDK or later (the code also works with .NET Framework 4.6+).  
* A development environment such as Visual Studio 2022 or VS Code.  
* The **Aspose.Cells for .NET** NuGet package (`Install-Package Aspose.Cells`).  
* Write permission to the output directory you’ll specify.

No additional configuration is required; the library ships with all the codecs needed for XLSB.

## Step 1: Create excel workbook with Aspose.Cells

The first operation is to instantiate a **Workbook** object. This object represents the entire Excel file and gives you access to its worksheets collection.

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

Creating the workbook this way ensures the file is **in memory** and ready for further modifications before you write it to disk.

## Step 2: Set worksheet name (set worksheet name)

Now that you have a worksheet reference, you can **set worksheet name**. Giving a meaningful name improves readability when users open the file later.

```csharp
            // Step 2: Rename the default worksheet
            sheet.Name = "DataSheet";

            // Alternative: create a new worksheet with a specific name
            // Worksheet newSheet = workbook.Worksheets.Add("Summary");
```

The `Name` property is the most direct way to **name excel worksheet**. If you need to **create worksheet with name** later, use the `Add(string)` overload as shown in the comment.

## Step 3: Write custom metadata (write custom metadata)

Excel workbooks can store arbitrary key‑value pairs called *custom document properties*. These are useful for tracking report IDs, author information, or any other business context.

```csharp
            // Step 3: Add custom document properties to the workbook
            workbook.CustomDocumentProperties.Add("ReportId", 12345);
            workbook.CustomDocumentProperties.Add("GeneratedBy", "MyApp");
```

The `CustomDocumentProperties` collection behaves like a dictionary. Each entry is persisted inside the XLSX/XLSB file and can be read back by other tools or later runs of your application.

## Step 4: Save the workbook in binary XLSB format

Finally, persist the workbook to disk using the `Save` method. The `SaveFormat.Xlsb` enum tells Aspose.Cells to write a binary XLSB file, which is more compact than the standard XLSX.

```csharp
            // Step 4: Save the workbook as an XLSB file
            string outputPath = @"YOUR_DIRECTORY\output.xlsb";
            workbook.Save(outputPath, SaveFormat.Xlsb);

            Console.WriteLine($"Workbook saved successfully to {outputPath}");
        }
    }
}
```

When you run the program, you’ll see a console message confirming the location of the newly created file.

### Expected result

* A file named `output.xlsb` appears in the specified directory.  
* Opening the file in Excel shows a single sheet titled **DataSheet**.  
* In **File → Info → Properties → Advanced Properties → Custom**, you’ll find the two custom properties (`ReportId` = 12345, `GeneratedBy` = MyApp).

![Create excel workbook illustration](image.png){.align-center alt="Create excel workbook illustration showing a saved XLSB file with custom metadata"}

## Common variations and edge cases

### Adding multiple worksheets with specific names

If your report needs several sheets, repeat the `Add` method:

```csharp
Worksheet summary = workbook.Worksheets.Add("Summary");
Worksheet details = workbook.Worksheets.Add("Details");
```

### Handling existing files

Attempting to overwrite a file that is open in Excel throws an `IOException`. Wrap the `Save` call in a `try/catch` block and either close the file or choose a new name.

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

### Setting worksheet‑level data

To populate cells, use the `Cells` collection of a worksheet:

```csharp
sheet.Cells["A1"].PutValue("Hello, world!");
sheet.Cells["B2"].PutValue(2024);
```

### Setting workbook‑level custom properties

If you need metadata that applies to the whole workbook (as shown in Step 3), keep using `workbook.CustomDocumentProperties`. There is no separate worksheet‑level custom‑property collection in Aspose.Cells.

## Pro tips

* **Performance tip:** When creating large workbooks, disable automatic calculation (`workbook.Settings.CalculateFormula = false`) until after you have populated all data.  
* **Memory tip:** For very large XLSB files, consider streaming APIs (`Workbook.CreateStream`) to avoid loading the entire file into memory.  
* **Compatibility tip:** XLSB is supported by Excel 2007 and later. If you need to support older versions, switch to `SaveFormat.Xlsx`.

## Conclusion

You now know how to **create excel workbook**, **set worksheet name**, and **write custom metadata** using Aspose.Cells in C#. The complete solution demonstrates a clean, reusable pattern that you can extend for multi‑sheet reports, richer metadata, or alternative output formats such as XLSX or CSV.

Next, you might explore:

* **populate cells with data** (`sheet.Cells["A1"].PutValue("Hello")`);
* **apply styling** (`Style style = workbook.CreateStyle(); style.Font.Color = System.Drawing.Color.Blue;`);
* **export to PDF** (`workbook.Save("report.pdf", SaveFormat.Pdf)`).

These topics build directly on the concepts covered here and will help you create robust, automated Excel solutions for any .NET application. Happy coding!

## What should you learn next?

The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step‑by‑step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Create Excel Workbook – Add Custom Properties and Save as XLSB](/cells/english/net/document-properties/create-excel-workbook-add-custom-properties-and-save-as-xlsb/)
- [Create Excel Workbook and Write Data in C# – Full Step‑by‑Step Guide](/cells/english/net/excel-workbook/create-excel-workbook-and-write-data-in-c-full-step-by-step/)
- [Create excel workbook and add date to worksheet in C#](/cells/english/net/excel-workbook/create-excel-workbook-and-add-date-to-worksheet-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}