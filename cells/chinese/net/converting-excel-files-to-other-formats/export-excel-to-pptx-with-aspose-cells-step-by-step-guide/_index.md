---
category: general
date: 2026-12-28
description: 使用 Aspose.Cells 在 C# 中将 Excel 导出为 PPTX。了解如何在几分钟内将 Excel 工作表转换为 PowerPoint，并生成可编辑的形状。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to pptx
- convert excel worksheet to powerpoint
- how to export excel as powerpoint
- generate pptx from excel
language: zh
lastmod: 2026-12-28
og_description: 使用 Aspose.Cells 在 C# 中将 Excel 导出为 PPTX。本教程将指导您将 Excel 工作表转换为 PowerPoint，保留可编辑的形状和布局。
og_image_alt: Screenshot of a PowerPoint slide generated from an Excel sheet using
  Aspose.Cells
og_title: 将 Excel 导出为 PPTX – 完整的 C# 开发者教程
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
title: 使用 Aspose.Cells 将 Excel 导出为 PPTX – 步骤指南
url: /zh/net/converting-excel-files-to-other-formats/export-excel-to-pptx-with-aspose-cells-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 使用 Aspose.Cells 将 Excel 导出为 PPTX – 步骤指南

如果您需要 **export Excel to PPTX**，本指南将向您展示如何在 C# 中使用 Aspose.Cells 完成此操作。无论是想要 *convert an Excel worksheet to PowerPoint* 用于销售演示，还是在演示文稿中嵌入实时数据，以下步骤都能帮助您生成保留可编辑文本框和形状的 PPTX 文件。

您将学习如何配置导出选项、定义工作表区域，并生成与源范围完全相同的幻灯片。教程还涵盖了常见的陷阱，例如保持形状可编辑性以及将大范围内容适配到单张幻灯片。完成后，您即可在任何 .NET 应用程序中 **generate PPTX from Excel**。

## Prerequisites

开始之前，请确保您拥有：

* 已安装 .NET 6.0（或 .NET Framework 4.7.2+）  
* 已获取 **Aspose.Cells** 与 **Aspose.Slides** 的授权副本（免费评估版可用于测试）  
* 如 Visual Studio 2022 或带 C# 扩展的 VS Code 等 IDE  
* 包含要导出的数据和形状的 Excel 文件（`input.xlsx`）  

> **Pro tip:** 将 Excel 工作簿放在与项目相同的文件夹中，可避免开发期间的路径解析问题。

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

   您的文件结构应如下所示：

   ```
   ExcelToPptxDemo/
   ├─ Program.cs
   ├─ input.xlsx
   └─ ExcelToPptxDemo.csproj
   ```

## Step 1: Load the Excel workbook that contains shapes

第一行代码打开工作簿。Aspose.Cells 在不需要安装 Microsoft Office 的情况下读取文件。

```csharp
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

// Load the workbook
Workbook workbook = new Workbook("input.xlsx");
```

*Why this matters:* 加载工作簿后，您即可访问工作表、图表以及后续希望在 PowerPoint 中保持可编辑的任何绘图对象（形状、文本框）。

## Step 2: Configure export options to keep shapes editable

在将 Excel 转换为 PowerPoint 时，通常希望形状保持可编辑；否则它们会变成静态图像。`ImageOrPrintOptions` 类可让您控制此行为。

```csharp
// Configure export options
ImageOrPrintOptions exportOptions = new ImageOrPrintOptions
{
    SaveFormat = SaveFormat.Pptx,          // Target format
    ExportEditableShapes = true            // Preserve TextBox/Shape editability
};
```

*Why this matters:* 将 `ExportEditableShapes = true` 设置为 true，可确保生成的 PPTX 幻灯片包含原生 PowerPoint 形状，而不是扁平化的图像。这对需要在导出后进一步调整幻灯片的用户至关重要。

## Step 3: Define the worksheet area to export and fit it to a single slide

您可以导出整个工作表或指定范围。这里我们设置打印区域 (`A1:G20`) 并强制内容适配到一张幻灯片。

```csharp
// Choose the first worksheet
Worksheet sheet = workbook.Worksheets[0];

// Define the printable area (adjust as needed)
sheet.PageSetup.PrintArea = "A1:G20";

// Fit the range to a single slide (1 page wide, 1 page tall)
sheet.PageSetup.FitToPages(1, 1);
```

*Why this matters:* `PrintArea` 限定了导出范围，仅包含您关心的单元格；`FitToPages(1, 1)` 则将内容缩放，使其不会溢出到额外的幻灯片。这是 *how to export Excel as PowerPoint* 时常见的需求，适用于简洁的演示文稿。

## Step 4: Export the range as a PPTX slide

现在我们调用工作表 `Cells` 集合的 `ExportToImage` 方法。虽然方法名中包含 “image”，但它会遵循我们设置的 `SaveFormat`，并可生成 PPTX 文件。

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

*Why this matters:* `ExportToImage` 读取单元格矩阵，使用已配置的选项进行渲染，并将完整可编辑的 PowerPoint 幻灯片写入 `output.pptx`。该方法会根据页面设置自动创建幻灯片，配合 `FitToPages(1,1)` 可得到恰好一张幻灯片。

### Expected output

在 Microsoft PowerPoint 中打开 `output.pptx`：

* 幻灯片与原始 Excel 文件中 `A1:G20` 的布局完全一致。  
* 所有文本框、形状和图表均以原生 PowerPoint 对象形式出现，可进一步编辑。  
* 格式无损——字体、颜色和边框均得以保留。

## Step 5: Verify editability and troubleshoot common issues

1. **Check shape editability** – 在 PowerPoint 中右键单击形状，选择 **Edit Text**。若该选项可用，则导出成功。  
2. **Missing shapes** – 确认原始 Excel 中的形状未与图片分组；分组对象可能会被渲染为单个图像。  
3. **Large ranges** – 若内容显得拥挤，可扩大打印区域或将 `FitToPages` 调整为 `(2,1)`，使内容横向分布到两张幻灯片。  

> **Pro tip:** 当您 *generate PPTX from Excel* 用于企业模板时，请将工作表的页面边距设置为与幻灯片的边距相匹配。这可减少后期手动重新定位的工作量。

## Full working example

下面是完整的 `Program.cs` 文件，您可以直接复制、粘贴并运行。



## What Should You Learn Next?

以下教程涵盖与本指南技术紧密相关的主题，帮助您进一步掌握 API 功能并探索在项目中的其他实现方式。

- [Copy pivot table and export Excel to PPTX with Aspose.Cells](/cells/english/net/converting-excel-files-to-other-formats/copy-pivot-table-and-export-excel-to-pptx-with-aspose-cells/)
- [Export Excel Workbook and Worksheet Properties to HTML Using Aspose.Cells for .NET](/cells/english/net/workbook-operations/export-excel-properties-to-html-aspose-cells-net/)
- [How to Export Excel to HTML with Grid Lines Using Aspose.Cells for .NET](/cells/english/net/workbook-operations/export-excel-to-html-grid-lines-aspose-cells-net/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}