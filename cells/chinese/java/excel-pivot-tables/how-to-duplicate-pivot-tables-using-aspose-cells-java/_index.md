---
category: general
date: 2026-12-02
description: 如何使用 Aspose.Cells Java 在 Excel 中复制数据透视表。学习如何复制行、保留数据透视表，并高效保存工作簿。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to duplicate pivot
- how to copy rows
- copy rows excel workbook
- copy rows with pivot
- aspose.cells copy rows
language: zh
lastmod: 2026-12-02
og_description: 如何使用 Aspose.Cells Java 复制数据透视表。请按照本分步指南复制行，保持数据透视表完整，并保存工作簿。
og_image_alt: Screenshot showing how to duplicate pivot tables by copying rows in
  an Excel workbook
og_title: 使用 Aspose.Cells Java 在 Excel 中复制数据透视表
schemas:
- author: Aspose
  dateModified: '2026-12-02'
  description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  headline: How to duplicate pivot tables using Aspose.Cells Java
  type: TechArticle
- description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  name: How to duplicate pivot tables using Aspose.Cells Java
  steps:
  - name: Common variations
    text: '| Variation | Code snippet | When to use | |-----------|--------------|-------------|
      | Copy a different range | `worksheet.getCells().copyRows(5, 10, 50);` | When
      the pivot starts at a later row. | | Preserve original formatting only | `CopyOptions
      options = new CopyOptions(); options.setPasteType('
  - name: 1. Multiple pivot tables on the same sheet
    text: 'If the source range includes more than one pivot, `copyRows` duplicates
      **all** pivots in that range. To copy a single pivot, isolate its range first:'
  - name: 2. Large workbooks
    text: Copying thousands of rows can consume memory. Use `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)`
      to let Aspose.Cells work in a low‑memory mode.
  - name: 3. Preserving formulas that reference the original pivot
    text: 'Formulas that point to the original pivot remain unchanged. If you need
      them to reference the new pivot, adjust the formulas after copying:'
  - name: 4. When the pivot uses an external data source
    text: The duplicated pivot continues to use the same external connection. Ensure
      the connection is still valid, or recreate it using `PivotTable.setDataSource()`.
  - name: 5. Copying rows without a pivot
    text: If the source range does **not** contain a pivot, `copyRows` behaves like
      a normal row copy. This is useful when you want to **copy rows excel workbook**
      for other purposes, such as moving header rows.
  type: HowTo
- questions:
  - answer: Yes. By default Aspose.Cells copies values, formulas, formats, and merged
      cells. Use `CopyOptions` to change this behavior.
    question: Does `copyRows` also copy cell styles?
  - answer: Not directly with `copyRows`. Instead, copy the range to a `Range` object
      and then use `range.copy(anotherWorksheet.getCells())`.
    question: Can I copy rows to a different worksheet?
  - answer: 'The method overwrites existing rows starting at the destination index.
      Clear the target rows first if you need to preserve them. ## Conclusion You
      now know **how to duplicate pivot** tables in an Excel workbook by using Aspose.Cells
      Java’s `copyRows` method {{< /blocks/products/pf/tutorial-page-sect'
    question: What if the destination row already contains data?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
- Pivot tables
title: 如何使用 Aspose.Cells Java 复制数据透视表
url: /zh/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 使用 Aspose.Cells Java 复制数据透视表

如果您需要 **如何复制数据透视表**，本指南提供了完整、可直接运行的解决方案。通过复制包含原始数据透视表的行，Aspose.Cells 会自动在新位置创建一个复制的数据透视表，保留所有数据连接和格式。

在 Excel 中复制行时涉及数据透视表可能比较棘手，但 Aspose.Cells 会为您处理底层范围逻辑。下面的章节将展示如何 **复制行**、保持数据透视表完整，并使用纯 Java 代码保存修改后的文件。

## 前置条件

在开始之前，请确保您具备以下条件：

- 已在 IDE 中安装并配置 Java 17（或更高版本）。
- Aspose.Cells for Java 23.9 或更高版本。您可以从 [Aspose 网站](https://purchase.aspose.com/) 获取。
- 包含至少一个数据透视表的 Excel 工作簿（`input.xlsx`），位于第一个工作表。
- 对 Java 项目结构以及 Maven/Gradle 依赖管理有基本了解。

## 步骤 1：加载包含数据透视表的工作簿

首先打开源工作簿。Aspose.Cells 将文件读取为 `Workbook` 对象，您即可访问每个工作表、单元格和数据透视表。

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");
```

**为什么重要：** 加载文件后会在内存中创建表示，这样后续的 **复制带数据透视表的行** 操作就可以在不修改磁盘上原始文件的情况下完成。

## 步骤 2：访问数据透视表所在的工作表

大多数工作簿将数据透视表放在第一张工作表，但您也可以通过索引或名称选择任意工作表。这里我们获取第一张工作表（基于 `0` 的索引）。

```java
        // Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

**提示：** 如果工作簿中有多个数据透视表，可使用 `worksheet.getPivotTables().get(index)` 在复制行之前定位特定的表。

## 步骤 3：将第 0‑20 行复制到第 30 行开始处（复制数据透视表）

`copyRows` 方法会复制整块行，包括其中嵌入的数据透视表。下面的调用将第 0‑20 行复制并在第 30 行插入副本。

```java
        // Copy rows 0‑20 to start at row 30.
        // This range copy also duplicates the pivot table within the new area.
        worksheet.getCells().copyRows(0, 20, 30);
```

**工作原理：**  
- `firstRow` = 0 – 要复制的首行索引（从 0 开始）。  
- `totalRows` = 20 – 要复制的行数。  
- `newRowIndex` = 30 – 目标起始行。  

由于源范围包含数据透视表，Aspose.Cells 会自动在目标范围创建新的数据透视表定义。这就是 **如何复制数据透视表** 而无需手动重新创建数据透视缓存的核心。

### 常见变体

| 变体 | 代码片段 | 适用场景 |
|-----------|--------------|-------------|
| 复制不同范围 | `worksheet.getCells().copyRows(5, 10, 50);` | 当数据透视表起始行较晚时。 |
| 仅保留原始格式 | `CopyOptions options = new CopyOptions(); options.setPasteType(PasteType.ALL); worksheet.getCells().copyRows(0, 20, 30, options);` | 需要对复制内容进行细粒度控制时。 |
| 复制多个数据透视表 | 循环 `worksheet.getPivotTables()` 并对每个数据透视表的范围调用 `copyRows`。 | 同一工作表上有多个数据透视表的工作簿。 |

## 步骤 4：保存修改后的工作簿

复制操作完成后，将工作簿写回磁盘。您可以覆盖原文件，也可以创建新文件。

```java
        // Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**结果验证：** 在 Excel 中打开 `output.xlsx`。您会看到原始数据透视表保持不变，另有第二个数据透视表从第 31 行开始（因为行索引从 0 开始，第 30 行对应第 31 行）。所有数据字段、筛选器和计算项均被保留。

## 完整、可运行的示例

将上述代码片段组合起来，下面是可以直接粘贴到 Java 类中并立即运行的完整程序：

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");

        // 2️⃣ Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);

        // 3️⃣ Copy rows 0‑20 to start at row 30.
        //    This duplicates the pivot table together with its data.
        worksheet.getCells().copyRows(0, 20, 30);

        // 4️⃣ Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**预期输出：**  
- `output.xlsx` 包含原始位置的原始数据透视表。  
- 第二个数据透视表从第 31 行开始，布局和数据源与原表相同。  

现在，您可以使用复制的数据透视表进行对比分析、不同时间段的报告，或仅作为备份副本。

## 边缘情况和最佳实践提示

### 1. 同一工作表上有多个数据透视表
如果源范围包含多个数据透视表，`copyRows` 会复制 **所有** 位于该范围内的表。若只想复制单个数据透视表，请先将其范围单独抽取：

```java
int pivotStart = worksheet.getPivotTables().get(0).getRow();
int pivotRows = worksheet.getPivotTables().get(0).getRowCount();
worksheet.getCells().copyRows(pivotStart, pivotRows, newRow);
```

### 2. 大型工作簿
复制成千上万行可能会消耗大量内存。使用 `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` 让 Aspose.Cells 以低内存模式工作。

### 3. 保留引用原始数据透视表的公式
指向原始数据透视表的公式保持不变。如需让它们引用新复制的表，请在复制后调整公式：

```java
worksheet.getCells().replace("\\$A\\$1", "$A$31", new ReplaceOptions(ReplaceOptions.REGEX));
```

### 4. 数据透视表使用外部数据源时
复制后的数据透视表仍使用相同的外部连接。请确保该连接仍然有效，或使用 `PivotTable.setDataSource()` 重新创建连接。

### 5. 复制不含数据透视表的行
如果源范围 **不** 包含数据透视表，`copyRows` 的行为与普通行复制相同。这在您想 **复制 Excel 工作簿中的行** 用于其他目的（例如移动标题行）时非常有用。

## 常见问题

**问：`copyRows` 是否也会复制单元格样式？**  
答：是的。默认情况下，Aspose.Cells 会复制数值、公式、格式和合并单元格。可使用 `CopyOptions` 更改此行为。

**问：我可以将行复制到不同的工作表吗？**  
答：`copyRows` 不能直接跨工作表复制。可以先将范围复制到 `Range` 对象，然后使用 `range.copy(anotherWorksheet.getCells())`。

**问：如果目标行已经有数据会怎样？**  
答：该方法会覆盖目标索引开始的现有行。如需保留目标行，请先清除目标区域。

## 结论

现在您已经了解了如何通过 Aspose.Cells Java 的 `copyRows` 方法 **复制数据透视表**。

## 接下来应该学习什么？

以下教程涵盖了与本指南技术密切相关的主题，帮助您进一步掌握 API 功能并在项目中探索替代实现方式，每篇资源均提供完整的代码示例和逐步解释。

- [使用 Aspose.Cells Java 复制数据透视表的分步指南](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-table-in-java-with-aspose-cells-step-by-st/)
- [在 Java 中跨 Excel 工作簿复制数据透视表](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/)
- [使用 Aspose.Cells for Java 在 Excel 中创建数据透视表：全面指南](/cells/english/java/data-analysis/create-pivot-tables-excel-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}