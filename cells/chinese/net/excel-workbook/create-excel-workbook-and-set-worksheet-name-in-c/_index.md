---
category: general
date: 2026-12-28
description: 在 C# 中创建 Excel 工作簿并在写入自定义元数据时命名 Excel 工作表。请按照此分步指南生成 XLSB 文件。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook
- set worksheet name
- name excel worksheet
- create worksheet with name
- write custom metadata
language: zh
lastmod: 2026-12-28
og_description: 在 C# 中创建 Excel 工作簿并在写入自定义元数据时命名工作表。本教程展示了一个完整的可运行解决方案。
og_image_alt: Create excel workbook illustration showing a saved XLSB file with custom
  metadata
og_title: 在 C# 中创建 Excel 工作簿并设置工作表名称 – 完整指南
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
title: 在 C# 中创建 Excel 工作簿并设置工作表名称
url: /zh/net/excel-workbook/create-excel-workbook-and-set-worksheet-name-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 在 C# 中创建 Excel 工作簿并设置工作表名称

如果您需要 **以编程方式创建 Excel 工作簿**，本指南将手把手教您如何实现。您将学习如何设置工作表名称、添加自定义元数据，并将文件保存为二进制 XLSB 工作簿——全部只需几个简洁的步骤。

处理 Excel 文件是报表、数据导出或自动化文档生成的常见需求。本教程涵盖从项目搭建到最终保存文件的全部要点，并使用 Aspose.Cells 库，因为它能够在不依赖 Microsoft Office 的情况下处理 XLSB 格式。

## 前置条件

开始之前，请确保您具备以下条件：

* .NET 6.0 SDK 或更高版本（代码同样适用于 .NET Framework 4.6+）。  
* Visual Studio 2022、VS Code 或其他开发环境。  
* **Aspose.Cells for .NET** NuGet 包（`Install-Package Aspose.Cells`）。  
* 对您将指定的输出目录拥有写入权限。

无需额外配置；该库已内置处理 XLSB 所需的所有编解码器。

## 第一步：使用 Aspose.Cells 创建 Excel 工作簿

第一步是实例化一个 **Workbook** 对象。该对象代表整个 Excel 文件，并提供对其工作表集合的访问。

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

以这种方式创建工作簿可确保文件 **在内存中**，并在写入磁盘之前可以进行进一步的修改。

## 第二步：设置工作表名称（set worksheet name）

拥有工作表引用后，您可以 **设置工作表名称**。为工作表起一个有意义的名称，可提升用户后续打开文件时的可读性。

```csharp
            // Step 2: Rename the default worksheet
            sheet.Name = "DataSheet";

            // Alternative: create a new worksheet with a specific name
            // Worksheet newSheet = workbook.Worksheets.Add("Summary");
```

`Name` 属性是 **为 Excel 工作表命名** 的最直接方式。如果您以后需要 **创建带名称的工作表**，请使用注释中示例的 `Add(string)` 重载。

## 第三步：写入自定义元数据（write custom metadata）

Excel 工作簿可以存储任意键值对，称为 *自定义文档属性*。这些属性对于追踪报告 ID、作者信息或其他业务上下文非常有用。

```csharp
            // Step 3: Add custom document properties to the workbook
            workbook.CustomDocumentProperties.Add("ReportId", 12345);
            workbook.CustomDocumentProperties.Add("GeneratedBy", "MyApp");
```

`CustomDocumentProperties` 集合的行为类似字典。每个条目都会持久化在 XLSX/XLSB 文件内部，后续可被其他工具或程序再次读取。

## 第四步：以二进制 XLSB 格式保存工作簿

最后，使用 `Save` 方法将工作簿写入磁盘。`SaveFormat.Xlsb` 枚举指示 Aspose.Cells 生成二进制 XLSB 文件，其体积比标准 XLSX 更紧凑。

```csharp
            // Step 4: Save the workbook as an XLSB file
            string outputPath = @"YOUR_DIRECTORY\output.xlsb";
            workbook.Save(outputPath, SaveFormat.Xlsb);

            Console.WriteLine($"Workbook saved successfully to {outputPath}");
        }
    }
}
```

运行程序后，您将在控制台看到一条消息，确认新创建文件的保存位置。

### 预期结果

* 在指定目录中出现名为 `output.xlsb` 的文件。  
* 用 Excel 打开该文件时，只会看到一个名为 **DataSheet** 的工作表。  
* 在 **文件 → 信息 → 属性 → 高级属性 → 自定义** 中，您会看到两个自定义属性（`ReportId` = 12345，`GeneratedBy` = MyApp）。

![创建 Excel 工作簿示意图](image.png){.align-center alt="创建 Excel 工作簿示意图，显示带有自定义元数据的已保存 XLSB 文件"}

## 常见变体与边缘情况

### 添加具有特定名称的多个工作表

如果报告需要多个工作表，可重复使用 `Add` 方法：

```csharp
Worksheet summary = workbook.Worksheets.Add("Summary");
Worksheet details = workbook.Worksheets.Add("Details");
```

### 处理已存在的文件

尝试覆盖正在 Excel 中打开的文件会抛出 `IOException`。请将 `Save` 调用包装在 `try/catch` 块中，关闭文件或改用新文件名。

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

### 设置工作表级别的数据

要向单元格写入数据，请使用工作表的 `Cells` 集合：

```csharp
sheet.Cells["A1"].PutValue("Hello, world!");
sheet.Cells["B2"].PutValue(2024);
```

### 设置工作簿级别的自定义属性

如果需要对整个工作簿生效的元数据（如步骤 3 所示），继续使用 `workbook.CustomDocumentProperties`。Aspose.Cells 中没有单独的工作表级自定义属性集合。

## 专业技巧

* **性能技巧：** 创建大型工作簿时，先将自动计算关闭（`workbook.Settings.CalculateFormula = false`），待全部数据填充完毕后再启用。  
* **内存技巧：** 对于非常大的 XLSB 文件，考虑使用流式 API（`Workbook.CreateStream`），以避免一次性将整个文件加载到内存。  
* **兼容性技巧：** XLSB 被 Excel 2007 及更高版本支持。如果需兼容更旧版本，请切换为 `SaveFormat.Xlsx`。

## 结论

现在，您已经掌握了使用 Aspose.Cells 在 C# 中 **创建 Excel 工作簿**、**设置工作表名称**、以及 **写入自定义元数据** 的完整流程。完整示例展示了一种简洁、可复用的模式，您可以在此基础上扩展为多工作表报告、更丰富的元数据，或输出为 XLSX、CSV 等其他格式。

接下来，您可以进一步探索：

* **向单元格写入数据** (`sheet.Cells["A1"].PutValue("Hello")`)；  
* **应用样式** (`Style style = workbook.CreateStyle(); style.Font.Color = System.Drawing.Color.Blue;`)；  
* **导出为 PDF** (`workbook.Save("report.pdf", SaveFormat.Pdf)`)。

这些主题直接基于本教程的概念，帮助您为任何 .NET 应用程序构建强大、自动化的 Excel 解决方案。祝编码愉快！

## 接下来您应该学习什么？

以下教程涵盖与本指南密切相关的主题，帮助您在实际项目中进一步掌握 API 功能并探索替代实现方式。

- [Create Excel Workbook – Add Custom Properties and Save as XLSB](/cells/english/net/document-properties/create-excel-workbook-add-custom-properties-and-save-as-xlsb/)
- [Create Excel Workbook and Write Data in C# – Full Step‑by‑Step Guide](/cells/english/net/excel-workbook/create-excel-workbook-and-write-data-in-c-full-step-by-step/)
- [Create excel workbook and add date to worksheet in C#](/cells/english/net/excel-workbook/create-excel-workbook-and-add-date-to-worksheet-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}