---
category: general
date: 2026-11-28
description: 使用 Aspose.Cells for .NET 在 SVG 中嵌入字体，并学习如何将 Excel 导出为 PowerPoint、将工作簿保存为
  SVG，以及在 C# 中从 JSON 填充 Excel。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- embed fonts in svg
- export excel to powerpoint
- save workbook as svg
- populate excel from json
language: zh
lastmod: 2026-11-28
og_description: 使用 Aspose.Cells for .NET 将字体嵌入 SVG，然后将 Excel 导出为 PowerPoint，将工作簿保存为
  SVG，并使用 C# 从 JSON 填充 Excel。
og_image_alt: Screenshot showing an SVG file with embedded fonts generated from a
  C# workbook
og_title: 在 SVG 中嵌入字体并将 Excel 导出到 PowerPoint – C# 指南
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
title: 在 SVG 中嵌入字体并使用 C# 将 Excel 导出到 PowerPoint
url: /zh/net/converting-excel-files-to-other-formats/embed-fonts-in-svg-and-export-excel-to-powerpoint-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 在 C# 中将字体嵌入 SVG 并将 Excel 导出为 PowerPoint

如果您需要在使用 C# 处理 Excel 文件时 **在 SVG 中嵌入字体**，本指南将为您展示一个完整的端到端解决方案。您还将学习如何 **将 Excel 导出为 PowerPoint**、**将工作簿保存为 SVG**，以及使用 Aspose.Cells for .NET **从 JSON 填充 Excel**。

这些场景在构建报表仪表板、生成可打印图形或自动化数据驱动的演示文稿时非常常见。教程结束时，您将拥有四个可运行的代码示例，您可以将其直接放入任何 .NET 项目中。

## 前提条件

- .NET 6.0 或更高（代码同样适用于 .NET Framework 4.7+）
- Aspose.Cells for .NET NuGet 包（`Install-Package Aspose.Cells`）
- 对 C# 和 JSON 语法有基本了解
- 如 Visual Studio 2022 等 IDE（任何支持 .cs 文件的编辑器均可）

---

![在 SVG 中嵌入字体示例](/images/embed-fonts-svg.png){: .align-center }

*上图展示了一个包含嵌入字体数据的 SVG 文件，确保文本在任何设备上均能正确渲染。*

## 1. 使用 Aspose.Cells 在 SVG 中嵌入字体

嵌入字体可确保您生成的 SVG 在每个浏览器中看起来完全相同，即使目标机器缺少原始字体。Aspose.Cells 在 `SvgSaveOptions` 上提供了两个属性来实现此功能：

- `EmbedFonts` – 将字体文件包含在 SVG 中。
- `FontVariationSelectors` – 添加 Unicode 变体选择器支持（对复杂脚本有用）。

### 步骤实现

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

**工作原理：**  
`EmbedFonts` 将工作簿引用的字体文件复制到 SVG 的 `<defs>` 部分。当浏览器加载文件时，会读取嵌入的 `<font-face>` 定义，并将文本渲染得与 Excel 中完全一致。`FontVariationSelectors` 确保需要 Unicode 变体选择器的字符（例如表情符号或某些亚洲文字）得以保留。

**常见陷阱**

- 源工作簿必须使用已在运行代码的机器上安装的字体；否则 Aspose 无法嵌入。
- 大字体文件会增加 SVG 大小。仅使用真正需要的字体。

---

## 2. 将工作簿保存为 SVG（不嵌入字体）

有时您只需要一个轻量级的 SVG，并愿意依赖查看器已安装的字体。同一个 `SvgSaveOptions` 类可以关闭嵌入功能。

### 代码示例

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

**结果：** 生成的 `Sample.svg` 包含引用原始字体族名称的普通文本元素。如果查看器缺少这些字体，文本将回退到系统默认字体。

---

## 3. 将 Excel 导出为 PowerPoint 并保持 OLE 对象可编辑

PowerPoint 演示文稿通常需要嵌入图表、表格或其他在导出后仍可编辑的 OLE 对象。Aspose.Cells 的 `PresentationExportOptions` 提供了一个开关来保留 OLE 内容。

### 步骤实现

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

**说明：**  
当 `ExportOleObjects` 为 `true` 时，工作表中的每个 OLE 对象都会转换为原生 PowerPoint 形状，保留原始嵌入文件。用户可以在 PowerPoint 中双击该形状，以在其源应用程序（Word、Excel 等）中打开 OLE 内容并直接编辑。

**提示**

- 确认目标 PowerPoint 查看器支持 OLE 编辑（桌面版 PowerPoint 支持；某些在线查看器可能不支持）。
- 大 OLE 对象会增加 PPTX 大小；在嵌入前考虑压缩图像。

---

## 4. 使用 Smart Marker（主从）从 JSON 填充 Excel

Smart Marker 允许您将 JSON、XML 或 DataTable 数据合并到 Excel 模板中，而无需编写任何循环代码。`RepeatWorksheet` 选项会为每个主记录创建一个新工作表，非常适合订单及其明细行等主从报表。

### 完整演练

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

**工作原理：**  
Smart Marker 会扫描模板中 `${}` 包围的占位符。当 `RepeatWorksheet` 为 `true` 时，处理器会为每个顶层 JSON 对象（每个订单）克隆模板工作表。在每个克隆的工作表中，`Lines` 数组会展开为表格，形成经典的主从布局。

**需要考虑的边缘情况**

- 如果 JSON 结构包含 null 值，Smart Marker 会写入空单元格；您可以使用 `sm.Options.NullValue` 自定义此行为。
- 大型 JSON 负载可能导致高内存使用；考虑流式读取数据或分批处理。

---

## 5. 综合示例 – 完整的示例项目

下面是一个最小的控制台应用程序，演示了所有四个场景的完整可执行文件。调整文件路径后即可运行。



## 接下来您应该学习什么？

以下教程涵盖了与本指南演示的技术密切相关的主题。每个资源都包含完整的可运行代码示例和逐步说明，帮助您掌握更多 API 功能，并在自己的项目中探索替代实现方案。

- [在将 Excel 文件转换为 SVG 和 PowerPoint 时如何在 SVG 中嵌入字体](/cells/english/net/converting-excel-files-to-other-formats/how-to-embed-fonts-in-svg-when-converting-excel-files-to-svg/)
- [使用 Aspose.Cells for .NET 将 Excel 工作簿保存为带自定义字体的 PDF](/cells/english/net/workbook-operations/save-excel-workbook-pdf-custom-fonts-aspose-cells-net/)
- [在 HTML 中嵌入字体 – 使用 Aspose.Cells 将 Excel 工作簿导出为 HTML](/cells/english/net/exporting-excel-to-html-with-advanced-options/embed-fonts-in-html-export-excel-workbook-to-html-with-aspos/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}