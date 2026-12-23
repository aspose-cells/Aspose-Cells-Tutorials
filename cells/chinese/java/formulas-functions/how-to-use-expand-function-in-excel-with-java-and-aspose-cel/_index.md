---
category: general
date: 2026-12-20
description: Use expand function in Excel with Java to build dynamic array formulas—step‑by‑step
  guide for Excel automation.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- use expand function in excel
- Aspose.Cells Java
- Excel dynamic array
- Java Excel automation
- EXPAND formula example
- calculate formulas programmatically
language: zh
lastmod: 2026-12-20
og_description: 使用 Java 在 Excel 中使用 EXPAND 函数创建动态数组。学习完整的工作流程，从工作簿创建到公式评估。
og_image_alt: Screenshot of Java code creating an Excel workbook that uses the EXPAND
  function
og_title: Use expand function in Excel with Java – complete programming guide
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Use expand function in Excel with Java to build dynamic array formulas—step‑by‑step
    guide for Excel automation.
  headline: How to use expand function in Excel with Java and Aspose.Cells
  type: TechArticle
tags:
- Excel
- Java
- Aspose.Cells
title: 如何在 Excel 中使用 Java 和 Aspose.Cells 的 expand 函数
url: /zh/java/formulas-functions/how-to-use-expand-function-in-excel-with-java-and-aspose-cel/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Excel 中使用 EXPAND 函数（Java 与 Aspose.Cells）

如果您需要在 Java 中生成电子表格时 **使用 Excel 的 EXPAND 函数**，本指南将为您展示完整步骤。您将看到如何创建工作簿、插入 `EXPAND` 动态数组公式、强制计算以及读取结果——全部使用 Aspose.Cells for Java。

本教程涵盖了自动化 Excel 公式所需的全部内容，帮助您在报告、仪表盘或数据处理流水线中嵌入动态数组，而无需手动操作。

## 前置条件

在开始之前，请确保您已具备：

* 已安装 Java 17 或更高版本。
* 用于管理依赖的 Maven 或 Gradle。
* 有效的 Aspose.Cells for Java 许可证（或用于测试的评估版）。
* 对 Java 语法和 Excel 公式有基本了解。

以下章节默认使用标准的 Maven 项目。

## 第 1 步：将 Aspose.Cells 添加到项目中

在 `pom.xml`（或等效的 Gradle 配置）中加入 Aspose.Cells 依赖。该库提供后续使用的 `Workbook` 和 `Worksheet` 类。

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest stable version -->
</dependency>
```

> **专业提示：** 保持库的最新版本；新版会加入对最新 Excel 函数（包括 `EXPAND`）的支持。

## 第 2 步：创建新工作簿并选择第一个工作表

下面的第一行代码创建一个空工作簿。Aspose.Cells 会自动添加默认工作表，您可以通过索引 0 获取它。

```java
import com.aspose.cells.*;

public class ExpandFunctionDemo {
    public static void main(String[] args) throws Exception {
        // Step 2: Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();               // creates an empty .xlsx file in memory
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

在内存中创建工作簿意味着在显式保存之前不会触及文件系统，这可以加快单元测试和服务器端处理的速度。

## 第 3 步：填充 EXPAND 函数将引用的源单元格 (B1)

`EXPAND` 需要一个源值。本示例在单元格 **B1** 中放入数字 **42**。您可以将该值替换为对其他范围、公式或命名范围的引用。

```java
        // Populate source cell B1 with a sample value
        worksheet.getCells().get("B1").putValue(42);
```

> **为什么重要：** `EXPAND` 函数会将 B1 的 *值* 扩展为更大的数组；如果 B1 包含返回范围的公式，`EXPAND` 将传播该范围。

## 第 4 步：在 A1 中设置 EXPAND 公式

现在插入 `EXPAND` 动态数组公式。语法 `=EXPAND(B1,5,3)` 告诉 Excel 创建一个 **5 行 3 列** 的数组，重复 B1 的值。

```java
        // Step 4: Set a formula that expands the range of B1 to a 5‑row by 3‑column array
        worksheet.getCells().get("A1").setFormula("=EXPAND(B1,5,3)");
```

`EXPAND` 函数是 Excel 在 Office 365 中引入的动态数组系列的一部分。Aspose.Cells 版本 24.9+ 能够解析并计算该函数，无需实际的 Excel 实例。

## 第 5 步：强制计算所有公式

Aspose.Cells 在设置公式后 **不会** 自动计算。您必须显式调用计算引擎。

```java
        // Step 5: Force calculation of all formulas in the workbook
        workbook.calculateFormula();
```

调用 `calculateFormula()` 可确保 `EXPAND` 的结果被写入工作表单元格，从而可以通过 API 访问。

## 第 6 步：获取展开后的数组值

计算完成后，展开区域的每个单元格都包含重复的源值。您可以读取任意单元格；示例读取左上角单元格 **A1**。

```java
        // Step 6: Retrieve and display the result of the formula in A1
        String result = worksheet.getCells().get("A1").getStringValue();
        System.out.println("A1 = " + result); // Expected output: A1 = 42

        // Optionally, iterate over the whole 5x3 block to verify the expansion
        for (int row = 0; row < 5; row++) {
            for (int col = 0; col < 3; col++) {
                String cellRef = new CellArea(row, col).format(new Style()));
                // Simpler: use cell name conversion
                String address = CellsHelper.cellIndexToName(row, col);
                String value = worksheet.getCells().get(address).getStringValue();
                System.out.print(value + "\t");
            }
            System.out.println();
        }
    }
}
```

**预期的控制台输出**

```
A1 = 42
42	42	42	
42	42	42	
42	42	42	
42	42	42	
42	42	42	
```

循环打印整个 5 × 3 矩阵，验证 `EXPAND` 函数已在请求的维度上复制源值。

## 第 7 步：保存工作簿（可选）

如果想在 Excel 中检查文件，请将其保存到磁盘。打开后，文件会显示相同的展开数组（前提是使用较新版本的 Excel）。

```java
        // Save the workbook for manual inspection
        workbook.save("ExpandFunctionDemo.xlsx");
    }
}
```

对于自动化流水线来说，保存是可选的；内存中的工作簿已足以进行后续处理（例如流式传输到 Web 客户端）。

## 常见变体和边缘情况

| 场景 | 如何调整代码 |
|----------|-----------------------|
| **源单元格包含范围** | 将 `B1` 设置为类似 `=A10:C12` 的公式，保持相同的 `EXPAND` 调用；结果数组将在展开前匹配源范围的大小。 |
| **行数或列数动态** | 用单元格引用替代硬编码数字，例如 `=EXPAND(B1, D1, E1)`，其中 `D1`、`E1` 保存所需的维度。 |
| **使用命名范围** | 在工作簿中定义命名范围 (`workbook.getNames().add("Source", "Sheet1!B1")`)，并在公式中引用：`=EXPAND(Source,5,3)`。 |
| **大数组** | 对于超过 10 000 单元格的数组，提升计算引擎的内存预算：`workbook.getSettings().setMemorySetting(MemorySetting.MEMORY_PREFERENCE);`。 |
| **公式错误** | 在 `calculateFormula()` 之后，检查 `worksheet.getCells().get("A1").getErrorValue()` 以捕获可能出现的 `#VALUE!` 或 `#SPILL!` 错误（通常因空间不足导致）。 |

## 稳健的 Java Excel 自动化技巧

* **验证 Excel 版本** – `EXPAND` 仅在 Excel 365/2021 或更高版本可用。如目标用户可能使用旧版，请考虑手动构建数组作为备选方案。  
* **提前授权** – 在创建工作簿前应用 Aspose.Cells 许可证 (`License lic = new License(); lic.setLicense("Aspose.Total.Java.lic");`) 以避免评估水印。  
* **线程安全** – 每个 `Workbook` 实例仅限单线程使用。仅在同一线程内复用实例，以防止竞争条件。  
* **性能优化** – 处理大量工作簿时，复用单个 `CalculationEngine` (`workbook.getSettings().setCalculateFormulaEngine(CalculationEngineType.JAVA);`) 可降低开销。  

## 结论

现在您已经掌握了如何通过 Java 使用 Aspose.Cells **调用 Excel 的 EXPAND 函数**。本教程带您完成了工作簿的创建、插入 `EXPAND` 动态数组公式、强制计算以及读取展开值的全过程。遵循这些步骤，您可以在任何基于 Java 的报表或数据处理工作流中嵌入强大的 Excel 公式。

接下来，您可以进一步探索 **Excel 动态数组** 技术（如 `SEQUENCE`、`FILTER`、`SORT`）以及更深入的 **Java Excel 自动化** 模式，例如流式处理大数据集或与 Apache POI 集成以支持旧版格式。尝试不同的源范围、可变维度和错误处理，全面掌握 Java 中的 Excel 公式自动化。

## 接下来该学习什么？

以下教程紧密围绕本指南中演示的技术，帮助您进一步扩展技能。每篇资源都提供完整可运行的代码示例和逐步解释，助您掌握更多 API 功能并探索项目中的替代实现方案。

- [使用 Java 在 Excel 中展开数组 – 步骤指南](/cells/english/java/spreadsheet-automation/expand-array-in-excel-with-java-step-by-step-guide/)
- [Java 动态数组公式：创建 Excel 工作簿并计算所有公式](/cells/english/java/calculation-engine/dynamic-array-formulas-in-java-create-excel-workbook-and-cal/)
- [如何在 Java Excel 工作簿中使用 SEQUENCE – 步骤指南](/cells/english/java/formulas-functions/how-to-use-sequence-in-java-excel-workbook-step-by-step-guid/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}