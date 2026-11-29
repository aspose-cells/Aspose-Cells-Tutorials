---
category: general
date: 2026-11-28
description: 如何使用 Aspose.Cells 将 Excel 导出为 txt。学习设置有效数字、保留有效数字，并在几步内将工作簿保存为 txt。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export txt
- set significant digits
- keep significant digits
- export excel to txt
- save workbook as txt
language: zh
lastmod: 2026-11-28
og_description: 如何使用 Aspose.Cells 从 Excel 导出 txt。本指南展示了如何设置有效数字、保留有效数字，以及高效地将工作簿保存为
  txt。
og_image_alt: Screenshot of Java code that demonstrates how to export txt from Excel
  while preserving significant digits
og_title: 如何使用 Java 从 Excel 导出 txt – 完整分步指南
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  headline: How to export txt from Excel using Java and Aspose.Cells
  type: TechArticle
- description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  name: How to export txt from Excel using Java and Aspose.Cells
  steps:
  - name: Expected output
    text: 'After execution, open `output/SigDigits.txt`. You should see:'
  - name: Exporting an entire range
    text: If you need to **export excel to txt** for a specific range rather than
      the whole sheet, set the `setRange` property on `TxtSaveOptions`.
  - name: Using a custom delimiter
    text: 'By default Aspose.Cells separates columns with a tab character. To change
      the delimiter (e.g., to a comma), use:'
  - name: Handling empty cells
    text: 'Empty cells are written as empty strings. If you prefer a placeholder such
      as `NULL`, configure:'
  - name: Large workbooks
    text: 'When dealing with worksheets that contain millions of rows, enable streaming
      to reduce memory consumption:'
  type: HowTo
tags:
- Aspose.Cells
- Java
- TXT export
- Excel automation
title: 如何使用 Java 和 Aspose.Cells 从 Excel 导出 txt 文件
url: /zh/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 Java 和 Aspose.Cells 将 Excel 导出为 txt

如果您需要 **如何导出 txt** 从 Excel 工作簿，本指南提供完整的解决方案。您将看到如何设置有效数字、保留有效数字，最后只需几行 Java 代码即可将工作簿保存为 txt。

将数据导出为纯文本文件是数据管道、遗留系统或简单报表的常见需求。下面的示例使用 Aspose.Cells for Java 库，该库提供对 TXT 转换过程的细粒度控制。完成本教程后，您将拥有一个可运行的程序，能够创建 Excel 文件、使用特定的有效数字格式化数值，并将结果写入 TXT 文件。

## 前置条件

在开始之前，请确保您拥有：

* 已安装 Java Development Kit 17（或更高版本）。
* 用于管理依赖的 Maven 或 Gradle。
* 有效的 Aspose.Cells for Java 许可证（免费试用版可用于评估）。
* 对 Java 语法和 Maven 项目结构的基本了解。

## 第一步：设置 Maven 项目

创建一个新的 Maven 项目或在已有项目中添加 Aspose.Cells 依赖。

```xml
<!-- pom.xml snippet -->
<dependencies>
    <dependency>
        <groupId>com.aspose</groupId>
        <artifactId>aspose-cells</artifactId>
        <version>24.10</version> <!-- Use the latest stable version -->
    </dependency>
</dependencies>
```

添加依赖后会下载库及其传递性 JAR，您即可无需手动处理 JAR 文件而使用 API。

## 第二步：创建工作簿并写入一个小数值

以下代码块创建一个新的 `Workbook` 对象，访问默认工作表，并在单元格 **A1** 中放入一个极小的数字。该数值将演示 **设置有效数字** 选项如何影响输出。

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);
```

`putValue` 方法存储原始的双精度数值。此时工作簿仍仅存在于内存中。

## 第三步：配置 TXT 保存选项以保留有效数字

Aspose.Cells 提供 `TxtSaveOptions` 类，可让您控制数字写入纯文本文件的方式。`setSignificantDigitsCount` 方法指示导出器 **保留有效数字**，而不是使用固定的小数格式。

```java
        // Configure TXT save options
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        // Retain 5 significant digits when exporting
        txtOptions.setSignificantDigitsCount(5); // keep significant digits
```

将计数设置为 `5` 表示输出将包含原始值的前五个非零数字，无论其数量级如何。这正是 **将 Excel 导出为 txt** 时在精度重要时的核心需求。

## 第四步：使用配置好的选项将工作簿保存为 txt

现在调用 `save` 方法，传入目标文件路径和 `TxtSaveOptions` 实例。此步骤完成 **将工作簿保存为 txt** 的操作。

```java
        // Save the workbook as a TXT file
        String outputPath = "output/SigDigits.txt";
        workbook.save(outputPath, txtOptions);
    }
}
```

运行程序后，会在 `output` 文件夹生成名为 `SigDigits.txt` 的文件。文件内容为单行：

```
0.00012346
```

请注意，数字已四舍五入为五个有效数字（`12346`），这与 **第 3 步** 的配置相匹配。如果将 `setSignificantDigitsCount` 改为 `3`，文件将显示 `0.000123`。

## 完整工作示例

下面是完整的 Java 源文件，已准备好编译运行。无需额外代码。

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new workbook and access the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Step 2: Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);

        // Step 3: Configure TXT save options to keep a specific number of significant digits
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        txtOptions.setSignificantDigitsCount(5); // retain 5 significant digits

        // Step 4: Save the workbook as a TXT file using the configured options
        workbook.save("output/SigDigits.txt", txtOptions);
    }
}
```

### 预期输出

执行后，打开 `output/SigDigits.txt`，您应看到：

```
0.00012346
```

文件中数值已使用恰好五个有效数字格式化，证明 **设置有效数字** 功能如预期工作。

## 为什么使用有效数字而不是固定小数？

* **数据完整性** – 某些科学或金融数据集需要在跨越多个数量级时保持相同的相对精度。固定小数可能会截断重要信息或添加不必要的尾随零。
* **兼容性** – 消费纯文本的遗留系统通常期望数字采用科学计数法或特定精度。控制有效数字可让您满足这些期望，而无需后期处理。
* **可读性** – 向终端用户展示数据时，少而有意义的数字能够提升清晰度。

## 常见变体和边缘情况

### 导出整个范围

如果您需要 **将 Excel 导出为 txt** 仅针对特定范围，而不是整张工作表，可在 `TxtSaveOptions` 上设置 `setRange` 属性。

```java
txtOptions.setRange("A1:B10"); // only export cells A1 through B10
```

### 使用自定义分隔符

默认情况下，Aspose.Cells 使用制表符分隔列。若要更改分隔符（例如改为逗号），使用：

```java
txtOptions.setSeparator(',');
```

### 处理空单元格

空单元格会写入空字符串。如果您希望使用占位符（如 `NULL`），可进行如下配置：

```java
txtOptions.setEmptyCellString("NULL");
```

### 大型工作簿

处理包含数百万行的工作表时，启用流式写入以降低内存消耗：

```java
txtOptions.setEnableMemoryOptimization(true);
```

## 专业技巧

* **复用同一个 `TxtSaveOptions`** 对象进行多次保存（前提是格式规则保持不变）。这可避免重复创建对象。
* **验证输出**：将生成的 TXT 文件重新读取到 `BufferedReader`，检查数字位数。自动化测试有助于确保 **保留有效数字** 设置不会回退。
* **许可证放置** – 将 Aspose.Cells 许可证文件（`Aspose.Total.lic`）放在类路径根目录。创建工作簿前调用 `License license = new License(); license.setLicense("Aspose.Total.lic");` 以避免评估水印。

## 结论

现在，您已经掌握了使用 Java 和 Aspose.Cells **如何导出 txt** 从 Excel 工作簿、**设置有效数字**、**保留有效数字** 于导出文件以及 **将工作簿保存为 txt** 并完全控制输出格式的技巧。这种方法适用于单元格示例，也适用于大规模数据集，为您在各种下游系统中灵活适配导出过程提供了可能。

接下来，您可以探索相关主题，如 **将 Excel 导出为 csv**、**使用 Aspose.Cells 将 Excel 转换为 JSON**，或 **在导出前应用自定义数字格式**。这些内容均基于相同的 API，可进一步简化您的数据交换工作流。

欢迎尝试不同的位数、分隔符和范围选择，以满足项目的精确需求。祝编码愉快！

## 接下来您应该学习什么？

以下教程涵盖与本指南技术紧密相关的主题，每篇资源都提供完整的可运行代码示例和逐步解释，帮助您掌握更多 API 功能并在项目中探索替代实现方式。

- [将 Excel 保存为 txt – 完整的 C# 指南：使用有效数字导出数字](/cells/english/net/converting-excel-files-to-other-formats/save-excel-as-txt-complete-c-guide-to-export-numbers-with-si/)
- [如何使用 Java 将 Excel 导出为 TXT 并限制有效数字](/cells/english/java/excel-import-export/how-to-export-excel-to-txt-with-limited-significant-digits-u/)
- [设置自定义单元格分隔符 – 将 Excel 表导出为 TXT](/cells/english/java/excel-import-export/set-custom-cell-separator-export-excel-table-to-txt/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}