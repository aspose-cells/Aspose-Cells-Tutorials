---
category: general
date: 2026-12-28
description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert an
  Excel worksheet to PowerPoint with editable shapes in minutes.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to pptx
- convert excel worksheet to powerpoint
- how to export excel as powerpoint
- generate pptx from excel
language: en
lastmod: 2026-12-28
og_description: Export Excel to PPTX with Aspose.Cells in C#. This tutorial walks
  you through converting an Excel worksheet to PowerPoint, preserving editable shapes
  and layout.
og_image_alt: Screenshot of a PowerPoint slide generated from an Excel sheet using
  Aspose.Cells
og_title: Export Excel to PPTX – complete C# tutorial for developers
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
title: How to Export Excel to PPTX using Aspose.Cells for .NET – step‑by‑step guide
url: /net/converting-excel-files-to-other-formats/export-excel-to-pptx-with-aspose-cells-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Export Excel to PPTX with Aspose.Cells – step‑by‑step guide

If you need to **export Excel to PPTX**, this guide shows you how to do it with Aspose.Cells in C#. Whether you want to *convert an Excel worksheet to PowerPoint* for a sales deck or embed live data in a presentation, the following steps let you generate a PPTX file that retains editable text boxes and shapes.

You’ll learn how to configure the export options, define the worksheet area, and produce a slide that looks exactly like the source range. The tutorial also covers common pitfalls, such as preserving shape editability and fitting large ranges onto a single slide. By the end, you’ll be able to **generate PPTX from Excel** in any .NET application.

## Prerequisites

Before you start, make sure you have:

* .NET 6.0 (or .NET Framework 4.7.2+) installed  
* A licensed copy of **Aspose.Cells** and **Aspose.Slides** (the free evaluation works for testing)  
* An IDE such as Visual Studio 2022 or VS Code with the C# extension  
* An Excel file (`input.xlsx`) that contains the data and shapes you want to export  

> **Pro tip:** Keep your Excel workbook in the same folder as the project to avoid path‑resolution issues during development.

## Export Excel to PPTX – setting up the project

1. **Create a new console project**  

   ```bash
   dotnet new console -n ExcelToPptxDemo
   cd ExcelToPptxDemo
   ```

2. **Add the required NuGet packages**  

   ```bash
   dotnet add package Aspose.Cells
   dotnet add package Aspose.Slides
   ```

3. **Copy `input.xlsx`** into the project root or a dedicated `data` folder.  

   Your file structure should look like:

   ```
   ExcelToPptxDemo/
   ├─ Program.cs
   ├─ input.xlsx
   └─ ExcelToPptxDemo.csproj
   ```

## Step 1: Load the Excel workbook that contains shapes

The first line of code opens the workbook. Aspose.Cells reads the file without requiring Microsoft Office to be installed.

```csharp
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

// Load the workbook
Workbook workbook = new Workbook("input.xlsx");
```

*Why this matters:* Loading the workbook gives you access to worksheets, charts, and any drawing objects (shapes, text boxes) that you later want to keep editable in PowerPoint.

## Step 2: Configure export options to keep shapes editable

When converting Excel to PowerPoint, you usually want the shapes to remain editable; otherwise they become static images. The `ImageOrPrintOptions` class lets you control this behavior.

```csharp
// Configure export options
ImageOrPrintOptions exportOptions = new ImageOrPrintOptions
{
    SaveFormat = SaveFormat.Pptx,          // Target format
    ExportEditableShapes = true            // Preserve TextBox/Shape editability
};
```

*Why this matters:* Setting `ExportEditableShapes = true` ensures that the resulting PPTX slide contains native PowerPoint shapes, not flattened images. This is essential for anyone who plans to tweak the slide after export.

## Step 3: Define the worksheet area to export and fit it to a single slide

You can export the entire sheet or a specific range. Here we set a print area (`A1:G20`) and force the content to fit on one slide.

```csharp
// Choose the first worksheet
Worksheet sheet = workbook.Worksheets[0];

// Define the printable area (adjust as needed)
sheet.PageSetup.PrintArea = "A1:G20";

// Fit the range to a single slide (1 page wide, 1 page tall)
sheet.PageSetup.FitToPages(1, 1);
```

*Why this matters:* The `PrintArea` limits the export to the cells you care about, while `FitToPages(1, 1)` scales the content so that it doesn’t spill over to additional slides. This is a common requirement when you *how to export Excel as PowerPoint* for a concise presentation.

## Step 4: Export the range as a PPTX slide

Now we call the `ExportToImage` method on the worksheet’s `Cells` collection. Although the method name mentions “image”, it respects the `SaveFormat` we set and can produce a PPTX file.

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

*Why this matters:* `ExportToImage` reads the cell matrix, renders it using the options we configured, and writes a fully editable PowerPoint slide to `output.pptx`. The method automatically creates a slide per page‑setup configuration, so with `FitToPages(1,1)` you get exactly one slide.

### Expected output

Open `output.pptx` in Microsoft PowerPoint:

* The slide mirrors the layout of `A1:G20` from the original Excel file.  
* All text boxes, shapes, and charts appear as native PowerPoint objects, ready for further editing.  
* No loss of formatting—fonts, colors, and borders are preserved.

## Step 5: Verify editability and troubleshoot common issues

1. **Check shape editability** – Right‑click a shape in PowerPoint and choose **Edit Text**. If the option is available, the export succeeded.  
2. **Missing shapes** – Ensure the original Excel shapes are not grouped with images; grouped objects may be rendered as a single image.  
3. **Large ranges** – If the content looks cramped, increase the print area or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.  

> **Pro tip:** When you *generate PPTX from Excel* for a corporate template, set the worksheet’s page margins to match the slide’s margin settings. This reduces the need for manual repositioning later.

## Full working example

Below is the complete `Program.cs` file that you can copy, paste, and run directly.

```csharp
using System;
using Aspose.Cells;
using Aspose.Slides; // required for PPTX output

namespace ExcelToPptxDemo
{
    class Program
    {
        static void Main()
        {
            // Load workbook
            Workbook workbook = new Workbook("input.xlsx");
            Worksheet sheet = workbook.Worksheets[0];

            // Set print area and fit to one slide
            sheet.PageSetup.PrintArea = "A1:G20";
            sheet.PageSetup.FitToPages(1, 1);

            // Export options
            ImageOrPrintOptions exportOptions = new ImageOrPrintOptions
            {
                SaveFormat = SaveFormat.Pptx,
                ExportEditableShapes = true
            };

            // Export to PPTX
            sheet.Cells.ExportToImage(
                startRow: 0,
                startColumn: 0,
                totalRows: sheet.Cells.MaxDataRow + 1,
                totalColumns: sheet.Cells.MaxDataColumn + 1,
                exportOptions,
                "output.pptx");

            Console.WriteLine("Export completed: output.pptx");
        }
    }
}
```

## What should you learn next?

The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Copy pivot table and export Excel to PPTX with Aspose.Cells](/cells/english/net/converting-excel-files-to-other-formats/copy-pivot-table-and-export-excel-to-pptx-with-aspose-cells/)
- [Export Excel Workbook and Worksheet Properties to HTML Using Aspose.Cells for .NET](/cells/english/net/workbook-operations/export-excel-properties-to-html-aspose-cells-net/)
- [How to Export Excel to HTML with Grid Lines Using Aspose.Cells for .NET](/cells/english/net/workbook-operations/export-excel-to-html-grid-lines-aspose-cells-net/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}