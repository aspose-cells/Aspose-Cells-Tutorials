---
category: general
date: 2026-12-28
description: remove autofilter from excel using C# and Aspose.Cells. Learn how to
  delete autofilter, turn off autofilter, and delete excel table filter in a few simple
  steps.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from excel
- how to delete autofilter
- turn off autofilter
- delete excel table filter
language: en
lastmod: 2026-12-28
og_description: remove autofilter from excel instantly. Follow this guide to delete
  autofilter, turn off autofilter, and clean Excel tables using Aspose.Cells.
og_image_alt: Screenshot showing Excel worksheet after remove autofilter from excel
og_title: Remove autofilter from Excel with Aspose.Cells – quick C# guide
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
title: How to remove autofilter from Excel using Aspose.Cells API in C#
url: /net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-with-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to remove autofilter from Excel with Aspose.Cells

If you need to **remove autofilter from Excel**, this guide shows you a complete, ready‑to‑run solution. Whether you are cleaning up a report, preparing data for import, or just want a tidy workbook, you’ll learn how to delete autofilter, turn off autofilter, and delete excel table filter using the Aspose.Cells API.

The tutorial covers everything you need: required NuGet packages, a step‑by‑step code walk‑through, and tips for handling edge cases such as multiple tables on the same sheet. By the end you’ll have a reusable C# method that removes the AutoFilter UI while preserving the underlying table data.

## Remove autofilter from Excel – overview

This section briefly restates the problem and the high‑level solution. You will load the workbook, locate the target table, clear its AutoFilter, and save the file back to disk. The same pattern can be applied to any workbook that contains a table‑level filter.

## Prerequisites

Before you start, make sure you have:

* .NET 6.0 or later (the code also works with .NET Core 3.1 and .NET Framework 4.7+)
* Visual Studio 2022 or any C# IDE you prefer
* An Aspose.Cells license (the free evaluation works for testing)
* A workbook that already contains an AutoFilter (the sample file `TableWithAutoFilter.xlsx` is used in the example)

## Install Aspose.Cells

Add the Aspose.Cells package to your project:

```bash
dotnet add package Aspose.Cells
```

Or use the NuGet Package Manager UI in Visual Studio. The package provides the `Workbook`, `Worksheet`, and `ListObject` classes needed to manipulate Excel files.

## Step 1: Load the workbook that contains the table with an AutoFilter

```csharp
using Aspose.Cells;

// Provide the full path to the source workbook
string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";

Workbook workbook = new Workbook(sourcePath);
```

*Why this step matters*: Loading the workbook creates an in‑memory representation of the Excel file, allowing you to inspect and modify its contents without opening Excel itself.

## Step 2: Access the worksheet that holds the table

```csharp
// Index 0 refers to the first worksheet; adjust if your table is elsewhere
Worksheet worksheet = workbook.Worksheets[0];
```

If you have multiple worksheets, you can locate the correct one by name:

```csharp
Worksheet worksheet = workbook.Worksheets["DataSheet"];
```

## Step 3: Retrieve the table (ListObject) you want to clean

```csharp
// The first ListObject on the sheet is accessed with index 0
ListObject table = worksheet.ListObjects[0];
```

*Tip*: When a sheet contains several tables, iterate through `worksheet.ListObjects` and pick the one whose `DisplayName` matches your target.

## Step 4: Remove the AutoFilter while keeping the table intact

```csharp
// Clear any filter criteria applied to the table
if (table.AutoFilter != null)
{
    // Remove all filter columns – this effectively turns off the AutoFilter UI
    table.AutoFilter.FilterColumns.Clear();
}
```

The code above **turns off autofilter** for the selected table without deleting the table itself. All rows remain visible, and formulas that reference the table continue to work.

### How to delete autofilter from multiple tables

```csharp
foreach (ListObject tbl in worksheet.ListObjects)
{
    if (tbl.AutoFilter != null)
    {
        tbl.AutoFilter.FilterColumns.Clear(); // delete autofilter for each table
    }
}
```

The loop ensures that **how to delete autofilter** from every table on the sheet is handled in a single pass.

## Step 5: Save the workbook without the AutoFilter UI

```csharp
// Choose a new file name to avoid overwriting the original
string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";
workbook.Save(outputPath);
```

After saving, opening `Output_NoAutoFilter.xlsx` in Excel shows the table without any filter dropdowns—exactly what you expect when you **remove autofilter from excel**.

## Full, runnable example

Below is the complete program that puts all steps together. Copy it into a console application and run it.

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
            ListObject table = worksheet.ListObjects[0];

            // 5. Remove the AutoFilter – this **turns off autofilter** for the table
            if (table.AutoFilter != null)
            {
                table.AutoFilter.FilterColumns.Clear();
            }

            // Optional: remove autofilter from all tables on the sheet
            // foreach (ListObject tbl in worksheet.ListObjects)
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

**Expected output**  
When you run the program, the console prints:

```
AutoFilter removed. Saved file: C:\Data\Output_NoAutoFilter.xlsx
```

Opening the resulting Excel file shows the table without any filter arrows, confirming that the **delete excel table filter** operation succeeded.

## Common questions and


## What should you learn next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to remove autofilter from Excel tables using C#](/cells/english/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-tables-using-c/)
- [Remove AutoFilter from Excel – Complete C# Guide](/cells/english/net/excel-autofilter-validation/remove-autofilter-from-excel-complete-c-guide/)
- [Clear filter UI in Excel with C# – Remove AutoFilter Button](/cells/english/net/excel-autofilter-validation/clear-filter-ui-in-excel-with-c-remove-autofilter-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}