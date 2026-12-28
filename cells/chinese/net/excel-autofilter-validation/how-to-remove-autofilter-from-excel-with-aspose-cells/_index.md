---
category: general
date: 2026-12-28
description: 使用 C# 和 Aspose.Cells 从 Excel 中移除自动筛选。学习如何删除自动筛选、关闭自动筛选以及删除 Excel 表格筛选，只需几个简单步骤。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from excel
- how to delete autofilter
- turn off autofilter
- delete excel table filter
language: zh
lastmod: 2026-12-28
og_description: 立即从 Excel 中移除自动筛选。按照本指南删除自动筛选、关闭自动筛选，并使用 Aspose.Cells 清理 Excel 表格。
og_image_alt: Screenshot showing Excel worksheet after remove autofilter from excel
og_title: 使用 Aspose.Cells 从 Excel 中移除自动筛选 – 快速 C# 指南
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
title: 如何使用 Aspose.Cells 从 Excel 中删除自动筛选
url: /zh/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-with-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 Aspose.Cells 从 Excel 中删除自动筛选

如果您需要**从 Excel 中删除自动筛选**，本指南提供了一个完整、可直接运行的解决方案。无论是清理报告、准备导入数据，还是仅仅想要一个整洁的工作簿，您都将学习如何使用 Aspose.Cells API 删除自动筛选、关闭自动筛选以及删除 Excel 表格筛选。

本教程涵盖了您所需的全部内容：必需的 NuGet 包、一步一步的代码演示，以及处理诸如同一工作表上存在多个表格等边缘情况的技巧。完成后，您将拥有一个可复用的 C# 方法，能够在保留底层表格数据的同时移除 AutoFilter 界面。

## 从 Excel 中删除自动筛选 – 概述

本节简要重述问题及其高级解决方案。您将加载工作簿、定位目标表格、清除其 AutoFilter，并将文件保存回磁盘。相同的模式可应用于任何包含表级筛选的工作簿。

## 前置条件

在开始之前，请确保您具备：

* .NET 6.0 或更高版本（代码同样适用于 .NET Core 3.1 和 .NET Framework 4.7+）
* Visual Studio 2022 或您喜欢的任何 C# IDE
* Aspose.Cells 许可证（免费评估版可用于测试）
* 包含 AutoFilter 的工作簿（示例文件 `TableWithAutoFilter.xlsx` 在示例中使用）

## 安装 Aspose.Cells

将 Aspose.Cells 包添加到您的项目中：

```bash
dotnet add package Aspose.Cells
```

或者在 Visual Studio 中使用 NuGet 包管理器 UI。该包提供了操作 Excel 文件所需的 `Workbook`、`Worksheet` 和 `Table` 类。

## 步骤 1：加载包含带有 AutoFilter 表格的工作簿

```csharp
using Aspose.Cells;

// Provide the full path to the source workbook
string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";

Workbook workbook = new Workbook(sourcePath);
```

*此步骤重要原因*：加载工作簿会在内存中创建 Excel 文件的表示，使您能够在不打开 Excel 本身的情况下检查和修改其内容。

## 步骤 2：访问包含该表格的工作表

```csharp
// Index 0 refers to the first worksheet; adjust if your table is elsewhere
Worksheet worksheet = workbook.Worksheets[0];
```

如果您有多个工作表，可以通过名称定位正确的工作表：

```csharp
Worksheet worksheet = workbook.Worksheets["DataSheet"];
```

## 步骤 3：检索您想要清理的表格（ListObject）

```csharp
// The first ListObject on the sheet is accessed with index 0
Table table = worksheet.ListObjects[0];
```

*提示*：当工作表包含多个表格时，遍历 `worksheet.ListObjects` 并挑选 `DisplayName` 与目标匹配的表格。

## 步骤 4：在保持表格完整的情况下移除 AutoFilter

```csharp
// Clear any filter criteria applied to the table
if (table.AutoFilter != null)
{
    // Remove all filter columns – this effectively turns off the AutoFilter UI
    table.AutoFilter.FilterColumns.Clear();
}
```

上述代码为所选表格**关闭自动筛选**，但不删除表格本身。所有行仍然可见，引用该表格的公式仍然有效。

### 如何从多个表格中删除自动筛选

```csharp
foreach (Table tbl in worksheet.ListObjects)
{
    if (tbl.AutoFilter != null)
    {
        tbl.AutoFilter.FilterColumns.Clear(); // delete autofilter for each table
    }
}
```

该循环确保在一次遍历中处理工作表上每个表格的**删除自动筛选**。

## 步骤 5：保存没有 AutoFilter 界面的工作簿

```csharp
// Choose a new file name to avoid overwriting the original
string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";
workbook.Save(outputPath);
```

保存后，在 Excel 中打开 `Output_NoAutoFilter.xlsx`，表格将不再显示任何筛选下拉框——这正是您在**从 Excel 中删除自动筛选**时所期望的效果。

## 完整、可运行的示例

下面是将所有步骤组合在一起的完整程序。将其复制到控制台应用程序中并运行。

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

**预期输出**  
运行程序时，控制台会打印：

```
AutoFilter removed. Saved file: C:\Data\Output_NoAutoFilter.xlsx
```

打开生成的 Excel 文件，表格将不再显示任何筛选箭头，确认**删除 Excel 表格筛选**操作成功。

## 常见问题与

## 接下来您应该学习什么？

以下教程涵盖了与本指南技术紧密相关的主题，构建在本指南演示的技巧之上。每个资源都包含完整的可运行代码示例和逐步解释，帮助您掌握更多 API 功能，并在自己的项目中探索替代实现方案。

- [如何使用 C# 从 Excel 表格中删除自动筛选](/cells/english/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-tables-using-c/)
- [从 Excel 中删除 AutoFilter – 完整 C# 指南](/cells/english/net/excel-autofilter-validation/remove-autofilter-from-excel-complete-c-guide/)
- [使用 C# 清除 Excel 中的筛选 UI – 删除 AutoFilter 按钮](/cells/english/net/excel-autofilter-validation/clear-filter-ui-in-excel-with-c-remove-autofilter-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}