---
category: general
date: 2027-01-01
description: 学习如何通过创建 Excel 工作簿、在 Excel 中设置公式以及使用 EXPAND 函数处理动态数组，在 Java 中计算公式。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to calculate formulas
- set formula in excel
- add formula to cell
- how to use expand
- create excel workbook java
language: zh
lastmod: 2027-01-01
og_description: 如何在 Java 中计算公式？本指南向您展示如何创建 Excel 工作簿、在 Excel 中设置公式，以及使用 EXPAND 函数处理动态数组。
og_image_alt: Screenshot showing how to calculate formulas in Java with EXPAND
og_title: 如何在 Java 中使用 Excel 和 EXPAND 计算公式
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: Learn how to calculate formulas in Java by creating an Excel workbook,
    setting a formula in Excel, and using the EXPAND function for dynamic arrays.
  headline: How to calculate formulas in Java with Excel and EXPAND
  type: TechArticle
- description: Learn how to calculate formulas in Java by creating an Excel workbook,
    setting a formula in Excel, and using the EXPAND function for dynamic arrays.
  name: How to calculate formulas in Java with Excel and EXPAND
  steps:
  - name: Expected output
    text: '``` Expanded values from A1:C5: 42 42 42 42 42 42 42 42 42 42 42 42 42
      42 42 ```'
  - name: Does `EXPAND` work on older Excel versions?
    text: '`EXPAND` is part of the dynamic‑array functions introduced in Office 365.
      If you open the generated file in Excel 2016 or earlier, the cell will display
      `#NAME?`. The calculation in Java still succeeds because Aspose.Cells implements
      the function internally.'
  - name: What if I need a different size?
    text: Change the second and third arguments of `EXPAND`. For example, `=EXPAND(B1,2,4)`
      creates a 2‑row by 4‑column block. The same Java code works; only the formula
      string changes.
  - name: Can I expand a range instead of a single cell?
    text: Yes. Use
  type: HowTo
tags:
- Java
- Excel
- Aspose.Cells
- Formulas
title: 如何在 Java 中使用 Excel 和 EXPAND 计算公式
url: /zh/java/formulas-functions/how-to-calculate-formulas-in-java-with-excel-and-expand/
---

# 如何在 Java 中使用 Excel 和 EXPAND 计算公式

如果你需要在 Java 中 **如何计算公式**，本指南提供了一个完整、可运行的解决方案。你将创建一个 Excel 工作簿，**在 Excel 中设置公式**，并查看 `EXPAND` 函数的结果——全部在你的 Java 代码中完成。

在 Java 中操作 Excel 是报告、数据验证或自动生成电子表格的常见需求。完成本教程后，你将能够 **向单元格** A1 **添加公式**，让引擎进行计算，并读取展开后的数组。

## 前提条件

- Java 17 或更高（代码在早期版本也能编译，但 Java 17 是当前的 LTS）
- 用于依赖管理的 Maven 或 Gradle
- Aspose.Cells for Java 库的副本（免费试用版或授权版）
- 对 Java 语法和 Excel 公式有基本了解

> **专业提示：** Aspose.Cells 支持完整的 Excel 计算引擎，包括 Excel 365 中引入的动态数组 `EXPAND` 函数。如果你的目标是旧版 Excel，建议改用传统函数。

## 步骤 1：在 Java 中创建 Excel 工作簿  

要编写 **create excel workbook java** 代码，首先必须实例化 `Workbook` 类。该对象在内存中表示整个 .xlsx 文件。

```java
import com.aspose.cells.*;

public class ExpandFormulaDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new workbook
        Workbook workbook = new Workbook();

        // The workbook now contains a default worksheet (index 0)
        // Continue with the next steps...
```

创建工作簿后，你将拥有一个干净的空白，可以以编程方式 **在 Excel 中设置公式** 到单元格。

## 步骤 2：访问第一个工作表  

大多数示例使用第一个工作表，但你也可以通过名称或索引检索任意工作表。

```java
        // Step 2: Access the first worksheet (index 0)
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

`Worksheet` 对象提供 `Cells` 集合，你可以在其中 **向单元格添加公式**。

## 步骤 3：填充源数据（可选）  

`EXPAND` 需要一个源值来展开。我们在 **B1** 放置一个简单的数字。

```java
        // Optional: put a source value in B1
        worksheet.getCells().get("B1").putValue(42);
```

你也可以用多个值填充一个范围；`EXPAND` 会将源值复制到所请求的维度中。

## 步骤 4：在单元格中设置 EXPAND 公式  

现在我们在单元格 A1 **在 Excel 中设置公式**。该公式将 B1 的值展开为一个 5 行 3 列的数组。

```java
        // Step 4: Set a formula that uses the EXPAND function
        // The formula expands the array from cell B1 to a 5‑row by 3‑column range
        worksheet.getCells().get("A1").setFormula("=EXPAND(B1,5,3)");
```

字符串 `=EXPAND(B1,5,3)` 完全遵循 Excel 语法，因此 **how to use expand** 只需传入正确的参数即可。

## 步骤 5：重新计算工作簿  

在内存中操作文件时，Excel 不会自动计算公式。必须显式触发计算引擎。

```java
        // Step 5: Recalculate the workbook so the formula is evaluated
        workbook.calculateFormula();
```

调用此方法后，展开范围的值会存储在工作表单元格中，准备读取。

## 步骤 6：读取展开结果  

为了验证公式是否正确计算，遍历目标范围并打印每个值。

```java
        // Step 6: Read and display the expanded array (A1:C5)
        System.out.println("Expanded values from A1:C5:");
        for (int row = 0; row < 5; row++) {          // 5 rows
            for (int col = 0; col < 3; col++) {      // 3 columns
                Cell cell = worksheet.getCells().get(row, col);
                System.out.print(cell.getStringValue() + "\t");
            }
            System.out.println();
        }

        // Optional: save the workbook to verify in Excel
        workbook.save("ExpandDemo.xlsx");
    }
}
```

### 预期输出

```
Expanded values from A1:C5:
42	42	42	
42	42	42	
42	42	42	
42	42	42	
42	42	42	
```

`A1:C5` 区域的全部 15 个单元格都包含源值 **42**，确认 `EXPAND` 函数按预期工作。

## 为什么每一步都很重要

| 步骤 | 原因 |
|------|------|
| **创建工作簿** | 提供 .xlsx 文件的内存表示；如果没有它，你就无法 **向单元格添加公式**。 |
| **访问工作表** | 允许你定位特定工作表；默认工作表对大多数演示已足够。 |
| **填充源数据** | `EXPAND` 需要一个源；使用单个单元格使示例专注于公式本身。 |
| **设置公式** | 这是涉及动态数组的 **how to calculate formulas** 的核心。 |
| **重新计算** | Aspose.Cells 不会自动计算；调用 `calculateFormula()` 可确保引擎计算每个公式，包括 `EXPAND`。 |
| **读取结果** | 验证计算并演示如何 **在 Excel 中设置公式**，随后获取计算结果。 |

## 常见问题与边缘情况

### `EXPAND` 在旧版 Excel 中是否可用？

`EXPAND` 是 Office 365 引入的动态数组函数之一。如果在 Excel 2016 或更早版本中打开生成的文件，单元格会显示 `#NAME?`。Java 中的计算仍然成功，因为 Aspose.Cells 在内部实现了该函数。

### 如果需要不同的尺寸怎么办？

修改 `EXPAND` 的第二和第三个参数。例如，`=EXPAND(B1,2,4)` 会创建一个 2 行 4 列的块。Java 代码保持不变，只需更改公式字符串。

### 能否展开一个范围而不是单个单元格？

可以。使用

## 接下来你应该学习什么？

以下教程涵盖与本指南紧密相关的主题，构建在所示技术之上。每个资源都包含完整的可运行代码示例和逐步说明，帮助你掌握更多 API 功能并在项目中探索替代实现方案。

- [Java 中的动态数组公式：创建 Excel 工作簿并计算所有公式](/cells/english/java/calculation-engine/dynamic-array-formulas-in-java-create-excel-workbook-and-cal/)
- [如何在 Java 与 Aspose.Cells 中使用 Excel 的 expand 函数](/cells/english/java/formulas-functions/how-to-use-expand-function-in-excel-with-java-and-aspose-cel/)
- [在 Java 中使用 WRAPCOLS – Excel 数组公式完整指南](/cells/english/java/integration-interoperability/how-to-use-wrapcols-in-java-complete-guide-to-excel-array-fo/)