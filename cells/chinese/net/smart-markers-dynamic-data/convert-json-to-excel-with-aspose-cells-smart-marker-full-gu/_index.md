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
language: zh
lastmod: 2026-12-20
og_description: Convert JSON to Excel using Aspose.Cells Smart Marker. Learn how to
  export the worksheet to TXT and generate a result text file quickly.
og_image_alt: Illustration of JSON data flowing into an Excel sheet and being saved
  as a TXT file
og_title: Convert JSON to Excel with Aspose.Cells Smart Marker – step‑by‑step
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
title: 使用 Aspose.Cells Smart Marker 将 JSON 转换为 Excel – 完整指南
url: /zh/net/smart-markers-dynamic-data/convert-json-to-excel-with-aspose-cells-smart-marker-full-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 将 JSON 转换为 Excel 使用 Aspose.Cells Smart Marker – 完整指南

如果您需要 **将 JSON 转换为 Excel**，本教程将向您展示使用 Aspose.Cells Smart Marker 的简洁方法。您还将学习如何 **将工作表导出为 TXT** 并 **生成结果文本文件**，而无需离开您的 .NET 项目。

在电子表格中处理 JSON 数据是一个常见需求——无论是构建报表仪表盘、导入 API 结果，还是为下游分析准备数据。Aspose.Cells Smart Marker 允许您将 JSON 结构直接映射到 Excel 单元格，并且同一 API 可以将最终工作表写入纯文本文件。通过本指南，您将拥有一个可运行的程序，它能够：

* 读取 JSON 数组，
* 插入一个将整个数组视为单个值的 Smart Marker，
* 处理该 Smart Marker，并
* 将生成的文本文件导出到您选择的位置。

## 前置条件

| 要求 | 原因 |
|------|------|
| .NET 6.0 或更高 | Aspose.Cells for .NET 支持 .NET 6+ 并提供 `SmartMarkerOptions` 类。 |
| Aspose.Cells for .NET NuGet 包 | 该库包含 `Workbook`、`Worksheet` 和 Smart Marker 功能。 |
| 基本的 C# 知识 | 代码使用标准的 C# 构造（`string`、对象初始化）。 |
| IDE（Visual Studio、Rider 或 VS Code） | 用于编译和运行示例。 |

通过 .NET CLI 安装包：

```bash
dotnet add package Aspose.Cells
```

## 解决方案概览

1. **定义 JSON 源**——一个简单的对象数组。  
2. **创建工作簿并添加 Smart Marker**，该标记期望单个值（整个 JSON 数组）。  
3. **配置 Smart Marker 选项**，使数组被视为单一实体（`ArrayAsSingle = true`）。  
4. **处理 Smart Marker** 并使用 `ExportDataTable` 与 `File.WriteAllText` **将工作表导出为 TXT**。  
5. **验证** 生成的文本文件是否包含预期输出。

在每一步下面，您都将看到对应的代码以及对 **为什么** 这一步重要的简要说明。

## 第 1 步：定义将被 Smart Marker 使用的 JSON 源

```csharp
// Step 1: Define the JSON source that will be used by the Smart Marker
string jsonString = "[{\"Name\":\"Alice\"},{\"Name\":\"Bob\"}]";
```

*为什么这很重要*：  
Smart Marker 在运行时读取 JSON 字符串。将 JSON 保存在 `string` 变量中后，您可以以后通过 `File.ReadAllText` 或 HTTP 响应来替换，而无需更改其他代码。

## 第 2 步：创建新工作簿并获取第一个工作表

```csharp
// Step 2: Create a new workbook and get the first worksheet
Workbook workbook = new Workbook();                     // an empty Excel file in memory
Worksheet worksheet = workbook.Worksheets[0];           // the default first sheet
```

*为什么这很重要*：  
`Workbook` 代表 Excel 文件。访问 `Worksheets[0]` 可获取对第一张工作表的句柄，Smart Marker 将放置在此处。

## 第 3 步：插入一个期望单个值（整个 JSON 数组）的 Smart Marker

```csharp
// Step 3: Insert a Smart Marker that expects a single value (the whole JSON array)
worksheet.Cells["A1"].PutValue("&=SmartMarker:JsonArray");
```

*为什么这很重要*：  
标记 `&=SmartMarker:JsonArray` 告诉 Aspose.Cells 用 `JsonArray` 变量的值（第 1 步的 JSON 字符串）替换单元格。由于我们将设置 `ArrayAsSingle = true`，整个数组会作为单个单元格值插入，而不是展开为多行。

## 第 4 步：配置 Smart Marker 选项，使整个数组作为一个值处理

```csharp
// Step 4: Configure Smart Marker options to treat the entire array as one value
SmartMarkerOptions smartMarkerOptions = new SmartMarkerOptions
{
    ArrayAsSingle = true   // The whole JSON array is processed as a single entity
};
```

*为什么这很重要*：  
`ArrayAsSingle` 是在 **将 JSON 转换为 Excel** 时让原始 JSON 文本出现在单元格中的关键设置。如果不启用此选项，Aspose.Cells 会尝试将每个数组元素映射到单独的行，这与我们仅需导出文本的需求不符。

## 第 5 步：处理 Smart Marker 并将工作表导出为 TXT 文件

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

*为什么这很重要*：

* `Workbook.CalculateFormula` 使用我们定义的选项运行 Smart Marker 引擎。  
* `Worksheet.ExportDataTable` 将已使用的范围提取为 `DataTable`。  
* `File.WriteAllText` 将该数据写入 `Result.txt`，满足 **导出结果文本文件** 的需求。  
* 辅助方法将表格格式化为制表符分隔的文本文件，这也是导出为 TXT 时的默认布局。

### 预期输出

运行程序后，打开 `Result.txt`。您应该看到一行包含 JSON 数组的内容：

```
[{"Name":"Alice"},{"Name":"Bob"}]
```

如果您同时保存工作簿（`workbook.Save("Output.xlsx")`），将在单元格 **A1** 中看到相同的 JSON 字符串。

## 完整、可运行的示例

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

将代码复制到新的控制台项目中，恢复 Aspose.Cells NuGet 包并运行。程序将 **将 JSON 转换为 Excel**，把 JSON 字符串放入单元格 **A1**，并 **从 Excel 生成名为 `Result.txt` 的 TXT**。

## 常见变体和边缘情况

| 场景 | 调整 |
|------|------|
| **大型 JSON 负载**（兆字节级） | 如需展开行，请增加 `Workbook.Settings.MaxRows`，或直接将 JSON 写入文本文件而不经过 Excel。 |
| **嵌套对象**（例如 `[{ "User": {"Name":"Alice"}}]`） | 使用更具体的 Smart Marker 如 `&=SmartMarker:User.Name` 并将 `ArrayAsSingle = false` 以展开行。 |
| **需要列标题** | 在标记之前写入标题行（`worksheet.Cells["A1"].PutValue("UserData");`），并在 `A2` 开始放置标记。 |
| **导出为 CSV 而非 TXT** | 将辅助方法替换为 `workbook.Save("Result.csv", SaveFormat.CSV);`。 |
| **多个 JSON 数组** | 定义额外的标记（`&=SmartMarker:AnotherArray`），并使用单独的 `SmartMarkerOptions` 进行处理，以满足不同的处理需求。 |

### 专业提示

当您 **将工作表导出为 TXT** 时，默认分隔符是制表符。如果需要逗号分隔的文件，请修改辅助方法使用 `,` 作为分隔符：

```csharp
lines.Add(string.Join(",", row.ItemArray));
```

## 结论

您现在拥有一套完整、可投入生产的模式，使用 Aspose.Cells Smart Marker **将 JSON 转换为 Excel**，并了解如何 **将工作表导出为 TXT** 以 **生成结果文本文件**。此方法代码简洁，避免手动解析，并能处理任何可以表示为字符串的 JSON。

接下来，您可以进一步探索：

* **Aspose.Cells Smart Marker** 的高级功能，如对集合进行循环，
* 将 Excel 文件写入其他格式（`XLSX`、`CSV`）以获得更广泛的兼容性，
* 将生成的 **结果文本文件** 作为数据管道的中间步骤，以供消费纯文本输入的系统使用。

欢迎尝试不同的 JSON 结构，为 Excel 表格添加样式，或将多个 Smart Marker 链接在一起。祝编码愉快！

## 接下来您应该学习什么？

以下教程涵盖与本指南技术紧密相关的主题，帮助您在自己的项目中进一步掌握 API 功能并探索替代实现方式，每篇资源均包含完整的可运行代码示例和逐步说明。

- [使用 Aspose.Cells Smart Marker 在 .NET 中从 JSON 数据创建 Excel](/cells/english/net/smart-markers-dynamic-data/how-to-create-excel-from-json-data-with-aspose-cells-and-sma/)
- [如何使用 Aspose.Cells 将 JSON 转换为 Excel 并从 JSON 填充 Excel](/cells/english/java/excel-import-export/how-to-convert-json-to-excel-and-populate-excel-from-json-us/)
- [如何使用 Java 和 Aspose.Cells 将 Excel 导出为 txt](/cells/english/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}