---
category: general
date: 2026-12-20
description: 使用 C# 在 Excel 中创建多个工作表，包括一个主工作表，使用可重复的友好名称，并以编程方式将工作簿保存为 XLSX。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create multiple sheets in Excel using C#
- create master sheet
- save workbook xlsx
- allow duplicate sheet names
- generate excel sheets programmatically
language: zh
lastmod: 2026-12-20
og_description: Create multiple sheets in Excel using C#. Learn to build a master
  sheet, allow duplicate sheet names, and save the workbook XLSX programmatically.
og_image_alt: Diagram illustrating how to create multiple sheets in an Excel workbook
  with a master sheet
og_title: 使用 C# 在 Excel 中创建多个工作表 – 步骤指南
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
title: 如何使用 C# 和 Smart Markers 在 Excel 中创建多个工作表
url: /zh/net/excel-worksheet-csharp-tutorials/how-to-create-multiple-sheets-in-excel-using-c-and-smart-mar/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 C# 和 Smart Markers 在 Excel 中创建多个工作表

如果您需要 **使用 C# 在 Excel 中创建多个工作表**，本指南将向您展示如何通过主工作表、支持重复的工作表名称以及最终的 **保存工作簿为 XLSX** 步骤来实现。您将看到一个完整、可运行的示例，使用 Aspose.Cells .NET API，解释每个配置为何重要，并涵盖常见的边缘情况。

阅读完本教程后，您将能够以编程方式生成 Excel 工作表、控制工作表命名，并生成一个干净的 XLSX 文件，供后续处理使用。

## 您将学到的内容

* 如何 **创建一个主工作表** 来驱动明细工作表的生成。  
* 如何配置 **SmartMarkerOptions** 以允许重复的工作表名称。  
* 如何 **保存工作簿为 XLSX** 文件到磁盘，只需一次方法调用。  
* 在 **允许重复工作表名称** 时，处理大数据集和避免命名冲突的技巧。  

### 前置条件

* 已安装 .NET 6.0 或更高版本。  
* 有效的 Aspose.Cells for .NET 许可证（免费试用版可用于开发）。  
* 对 C# 和 Excel 概念有基本了解。  

> **注意：** 所有代码片段均可直接编译，无需额外的 NuGet 包，除 `Aspose.Cells` 之外。

![Diagram showing create multiple sheets workflow](/images/create-multiple-sheets-workflow.png){.align-center alt="Diagram illustrating how to create multiple sheets in an Excel workbook with a master sheet"}

## 使用 C# 在 Excel 中创建多个工作表

以下章节将逐步演示构建工作簿所需的每一步。

### 步骤 1：设置项目并添加 Aspose.Cells

1. 创建一个新的控制台项目：

   ```bash
   dotnet new console -n ExcelSmartMarkerDemo
   cd ExcelSmartMarkerDemo
   ```

2. 添加 Aspose.Cells 包：

   ```bash
   dotnet add package Aspose.Cells
   ```

3. 打开 `Program.cs`。后续所有代码都写在此文件中。

### 步骤 2：创建包含 Smart Marker 的主工作表

主工作表保存一个引用数据源的 Smart Marker 表达式。当引擎处理工作簿时，它会为源集合中的每条记录创建一个新的明细工作表。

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

**工作原理说明：**  
`Workbook` 在内存中创建一个 Excel 文件。将第一个工作表重命名为 **Master** 可以明确其意图。Smart Marker 字符串 `&=SmartMarker:Orders` 告诉 Aspose.Cells 遍历名为 `Orders` 的集合，并为每个元素生成一个单独的工作表。

### 步骤 3：准备数据源

Smart Markers 可以读取实现了 `IEnumerable` 的任何对象。这里我们使用一个简单的匿名对象列表。

```csharp
        // 3: Build a sample data source
        var orders = new List<object>
        {
            new { OrderID = 1001, CustomerName = "Alice",   Total = 250.75 },
            new { OrderID = 1002, CustomerName = "Bob",     Total = 120.00 },
            new { OrderID = 1003, CustomerName = "Charlie", Total = 560.40 }
        };
```

**工作原理说明：**  
Aspose.Cells 会检查每个对象的公共属性。属性名称（`OrderID`、`CustomerName`、`Total`）与主工作表中定义的占位符相匹配，因而引擎能够自动替换它们。

### 步骤 4：使用 SmartMarkerOptions 允许重复工作表名称

默认情况下，引擎会创建唯一的工作表名称（`OrderDetail1`、`OrderDetail2` …）。若要对每个生成的工作表使用相同的名称，必须启用 `IsSameNameAllowed` 标志，并可选地使用 `DetailSheetNewName` 设置基准名称。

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

**工作原理说明：**  
`IsSameNameAllowed = true` 告诉引擎不要自动重命名重复的工作表。`DetailSheetNewName` 定义了将被重复使用的确切名称。

### 步骤 5：处理 Smart Marker 并生成工作表

不要使用不存在的 `CalculateFormula` 方法，正确的做法是使用 `WorkbookDesigner`。

```csharp
        // 5: Process the Smart Marker using the configured options and data source
        WorkbookDesigner designer = new WorkbookDesigner(workbook);
        designer.SetDataSource(new { Orders = orders });
        designer.Process(options);
```

**工作原理说明：**  
`WorkbookDesigner` 是 Smart Marker 处理的入口点。`SetDataSource` 提供数据上下文（`Orders`）。`Process(options)` 评估所有标记，遵循我们定义的 `options`，并创建重复命名的 **OrderDetail** 工作表。

### 步骤 6：保存工作簿为 XLSX 文件

```csharp
        // 6: Save the workbook as an XLSX file
        string outputPath = "./DuplicatedSheets.xlsx";
        workbook.Save(outputPath, SaveFormat.Xlsx);
        System.Console.WriteLine($"Workbook saved to {outputPath}");
    }
}
```

**工作原理说明：**  
接受文件路径和 `SaveFormat.Xlsx` 的 `Save` 重载会写入符合标准的 XLSX 包。该文件可在 Excel、Google Sheets 或任何支持 OpenXML 格式的库中打开。

#### 预期结果

运行 `dotnet run` 将生成 `DuplicatedSheets.xlsx`，其中包含：

* 一个名为 **Master** 的工作表，内含原始 Smart Marker 模板。  
* 三个全部命名为 **OrderDetail** 的工作表，每个工作表填充了一条订单的数据。

在 Excel 中打开文件，验证每个 **OrderDetail** 工作表都显示正确的 `Order ID`、`Customer` 和 `Total`。

## 常见陷阱与最佳实践

| 问题 | 产生原因 | 规避方法 |
|------|----------|----------|
| 重复的工作表名称会相互覆盖 | Excel 本身不允许在同一工作簿中存在同名工作表。 | 仅在您打算替换之前的工作表时使用 `IsSameNameAllowed = true`（例如，生成工作簿后在其他地方处理，然后丢弃旧版本）。如果需要保留所有工作表，请让 Aspose 生成唯一名称或手动追加索引。 |
| 大数据集导致内存压力 | Smart Marker 引擎在处理前会将整个工作簿加载到内存中。 | 将数据分批处理，或增加进程的内存限制。对于超大文件，可考虑使用带流式选项的 `WorkbookDesigner`。 |
| Smart Marker 占位符拼写错误 | 引擎无法将占位符匹配到属性，导致单元格为空。 | 确认占位符名称与属性名称完全一致。 |

## 接下来您应该学习什么？

以下教程涵盖与本指南技术紧密相关的主题，帮助您进一步掌握 API 功能并探索在项目中的其他实现方式。

- [Master Excel Sheet Manipulation: Copy & Move Sheets Using Aspose.Cells .NET](/cells/english/net/worksheet-management/excel-manipulation-aspose-cells-dotnet/)
- [Create duplicated detail sheets in Excel using C#](/cells/english/net/excel-copy-worksheet/create-duplicated-detail-sheets-in-excel-using-c/)
- [Create Excel workbook programmatically using Smart Markers](/cells/english/net/smart-markers-dynamic-data/create-excel-workbook-programmatically-using-smart-markers/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}