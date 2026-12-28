---
category: general
date: 2026-12-28
description: 如何在 Java 中使用 Aspose.Cells 复制范围。学习导出选定单元格、复制 Excel 单元格以及在工作簿之间复制工作表数据。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy range
- export selected cells
- copy excel cells
- copy range between workbooks
- duplicate worksheet data
language: zh
lastmod: 2026-12-28
og_description: 如何在 Java 中使用 Aspose.Cells 复制范围。本指南向您展示如何导出选定的单元格、复制 Excel 单元格以及在工作簿之间复制工作表数据。
og_image_alt: Screenshot of Java code that copies a range of cells between Excel workbooks
og_title: 如何在 Java 中复制范围 – 完整的 Aspose.Cells 教程
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  headline: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  name: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  steps:
  - name: Load the source workbook
    text: '```java import com.aspose.cells.*;'
  - name: Define the range you want to export selected cells
    text: '```java private static Range getSourceRange(Workbook source, String address)
      { // Access the first worksheet (index 0) – adjust if you need a different sheet.
      Worksheet sheet = source.getWorksheets().get(0); // Create a Range object that
      covers the address you specify. return sheet.getCells().create'
  - name: Copy the range to a new workbook
    text: '```java private static Workbook copyRangeToNewWorkbook(Range sourceRange)
      throws Exception { // Create an empty workbook that will receive the copied
      data. Workbook dest = new Workbook(); // Add a new worksheet named "Copy". The
      default sheet can be removed if you prefer. Worksheet destSheet = dest.'
  - name: Save the destination workbook
    text: '```java private static void saveDestination(Workbook dest, String outPath)
      throws Exception { // Saves the workbook in XLSX format. You can change the
      format by using a different extension. dest.save(outPath); } ```'
  - name: Full working example
    text: 'Putting the pieces together yields a concise program that demonstrates
      **copy range between workbooks**:'
  - name: Copying merged cells
    text: Merged cells are part of the range metadata. The `copyRange` call automatically
      reproduces the merge information. If you later need to unmerge them, call `destSheet.getCells().unmerge()`
      on the relevant area.
  - name: Preserving conditional formatting
    text: Conditional formatting rules attached to the source range travel with the
      copy operation. No extra code is required, but be aware that rules referencing
      external ranges may need adjustment after the copy.
  - name: Working with large files
    text: 'When copying ranges from workbooks larger than 100 MB, consider enabling
      **memory‑optimized loading**:'
  - name: Copying between different file formats
    text: Aspose.Cells supports XLS, XLSX, CSV, and ODS. The same code works; just
      change the file extensions in the `save` call. For CSV output, use `dest.save("out.csv",
      SaveFormat.CSV);`.
  type: HowTo
- questions:
  - answer: '`copyRange` works on a single worksheet at a time. To copy across sheets,
      repeat the process for each sheet and adjust the destination address accordingly.'
    question: Can I copy a range that spans multiple worksheets?
  - answer: The `copyRange` method overwrites any existing cells in the target area.
      If you need to preserve existing data, choose a destination address that does
      not intersect with populated cells.
    question: What if the destination workbook already contains data?
  - answer: 'Charts are not copied by `copyRange`. To duplicate charts, you must copy
      the entire worksheet (`sourceWorksheet.copy(destinationWorksheet)`) or recreate
      the chart programmatically. ## Recap You now know **how to copy range** in Java
      with Aspose.Cells, how to **export selected cells**, how to **copy '
    question: Does this approach keep chart objects linked to the copied cells?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
title: 如何在 Java 中使用 Aspose.Cells 复制范围——一步一步的指南
url: /zh/java/range-management/how-to-copy-range-in-java-using-aspose-cells-step-by-step-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Java 中使用 Aspose.Cells 复制范围 – 步骤指南

如果您需要在 Java 应用程序中 **复制范围**，本教程提供了一个可直接运行的解决方案。您将看到如何从一个工作簿导出选定的单元格，将 excel 单元格复制到另一个文件，并保持公式和格式不变。

示例使用 Aspose.Cells for Java 23.12（最新稳定版）。无需额外的第三方库，代码可在任何 Java 11+ 运行时上运行。

## 前提条件

在开始之前，请确保您具备以下条件：

* 已安装 Java 11 或更高版本。
* Maven 3.6+（或其他构建工具）用于管理依赖。
* IntelliJ IDEA、Eclipse 等 IDE——任何能够编译 Java 代码的编辑器均可。

在您的 `pom.xml` 中添加 Aspose.Cells 依赖：

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.12</version>
    <classifier>jdk17</classifier> <!-- use jdk11 if you run on Java 11 -->
</dependency>
```

> **Pro tip:** 如果您更喜欢 Gradle，等价的条目是 `implementation "com.aspose:aspose-cells:23.12"`。

## 在 Java 中复制范围的步骤（核心步骤）

该过程包括三个逻辑阶段：

1. 加载源工作簿。
2. 定义并复制所需的范围。
3. 保存目标工作簿。

每个阶段都封装在各自的方法中，便于在更大的项目中复用。

### 步骤 1：加载源工作簿

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    private static Workbook loadSource(String path) throws Exception {
        // Loads the source Excel file from the given file system location.
        return new Workbook(path);
    }
}
```

*为什么这很重要*：加载工作簿会在内存中创建所有工作表、样式和公式的表示。Aspose.Cells 只解析一次文件，后续操作因此非常快速。

### 步骤 2：定义要导出选定单元格的范围

```java
private static Range getSourceRange(Workbook source, String address) {
    // Access the first worksheet (index 0) – adjust if you need a different sheet.
    Worksheet sheet = source.getWorksheets().get(0);
    // Create a Range object that covers the address you specify.
    return sheet.getCells().createRange(address);
}
```

您可以传入任意 A1 样式的地址，例如 `"A1:G20"` 或 `"B2:D5"`。该方法适用于包含公式、合并区域或数据透视表的 **复制 excel 单元格**，并保留底层数据结构。

### 步骤 3：将范围复制到新工作簿

```java
private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
    // Create an empty workbook that will receive the copied data.
    Workbook dest = new Workbook();
    // Add a new worksheet named "Copy". The default sheet can be removed if you prefer.
    Worksheet destSheet = dest.getWorksheets().add("Copy");
    // Perform the actual copy. The destination address "A1" marks the top‑left corner.
    destSheet.getCells().copyRange(sourceRange, "A1");
    return dest;
}
```

`copyRange` 方法会复制 **重复的工作表数据**，包括单元格值、公式、格式和批注。如果源范围包含数据透视表，透视缓存也会一起转移，使目标工作簿能够正确重新计算。

### 步骤 4：保存目标工作簿

```java
private static void saveDestination(Workbook dest, String outPath) throws Exception {
    // Saves the workbook in XLSX format. You can change the format by using a different extension.
    dest.save(outPath);
}
```

### 完整可运行示例

将上述代码组合在一起即可得到一个简洁的程序，演示 **在工作簿之间复制范围**：

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    public static void main(String[] args) throws Exception {
        // Adjust these paths to match your environment.
        String sourcePath = "YOUR_DIRECTORY/source.xlsx";
        String destinationPath = "YOUR_DIRECTORY/copied.xlsx";

        // 1. Load the source workbook.
        Workbook sourceWorkbook = loadSource(sourcePath);

        // 2. Define the range you want to copy (including any pivot tables).
        Range sourceRange = getSourceRange(sourceWorkbook, "A1:G20");

        // 3. Copy the range into a new workbook.
        Workbook destinationWorkbook = copyRangeToNewWorkbook(sourceRange);

        // 4. Save the result.
        saveDestination(destinationWorkbook, destinationPath);

        System.out.println("Range copied successfully to " + destinationPath);
    }

    private static Workbook loadSource(String path) throws Exception {
        return new Workbook(path);
    }

    private static Range getSourceRange(Workbook source, String address) {
        Worksheet sheet = source.getWorksheets().get(0);
        return sheet.getCells().createRange(address);
    }

    private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
        Workbook dest = new Workbook();
        Worksheet destSheet = dest.getWorksheets().add("Copy");
        destSheet.getCells().copyRange(sourceRange, "A1");
        return dest;
    }

    private static void saveDestination(Workbook dest, String outPath) throws Exception {
        dest.save(outPath);
    }
}
```

**预期输出**

运行程序后会打印：

```
Range copied successfully to YOUR_DIRECTORY/copied.xlsx
```

文件 `copied.xlsx` 现在包含一个名为 **Copy** 的工作表，里面的数据显示、格式和公式与原始 `source.xlsx` 中 `"A1:G20"` 区块完全一致。

## 处理常见变体和边缘情况

### 复制合并单元格

合并单元格是范围元数据的一部分。`copyRange` 调用会自动复制合并信息。如果之后需要取消合并，可在相应区域调用 `destSheet.getCells().unmerge()`。

### 保留条件格式

附加在源范围上的条件格式规则会随复制操作一起迁移。无需额外代码，但请注意，引用外部范围的规则在复制后可能需要调整。

### 处理大文件

当复制的工作簿大小超过 100 MB 时，建议启用 **内存优化加载**：

```java
LoadOptions opts = new LoadOptions(LoadOptions.XLSX);
opts.setMemorySetting(LoadOptions.MemorySetting.MEMORY_PREFERENCE);
Workbook largeWorkbook = new Workbook("bigfile.xlsx", opts);
```

### 在不同文件格式之间复制

Aspose.Cells 支持 XLS、XLSX、CSV 和 ODS。相同代码均可使用，只需在 `save` 调用中更改文件扩展名。若需输出 CSV，可使用 `dest.save("out.csv", SaveFormat.CSV);`。

## 常见问题

**Q: 我可以复制跨多个工作表的范围吗？**  
A: `copyRange` 每次只能作用于单个工作表。若需跨工作表复制，请对每个工作表重复该过程，并相应调整目标地址。

**Q: 如果目标工作簿已经包含数据怎么办？**  
A: `copyRange` 方法会覆盖目标区域内的任何已有单元格。若需保留现有数据，请选择一个不与已填充单元格相交的目标地址。

**Q: 这种方式会保留与复制单元格关联的图表对象吗？**  
A: `copyRange` 不会复制图表。若要复制图表，必须复制整个工作表（`sourceWorksheet.copy(destinationWorksheet)`）或通过代码重新创建图表。

## 小结

现在您已经掌握了 **在 Java 中使用 Aspose.Cells 复制范围** 的方法，了解了如何 **导出选定单元格**、在 **复制 excel 单元格** 时保留公式和格式，以及如何在工作簿之间 **复制工作表数据**。完整的可运行示例可直接放入任何 Java 项目中使用。

## 后续步骤

* 探索使用 `sourceWorksheet.copy(destinationWorksheet)` 对整个工作表进行 **在工作簿之间复制范围** 的操作。  
* 尝试使用 `SaveFormat.CSV` 或 `SaveFormat.PDF` 将复制的范围导出为 CSV 或 PDF。  
* 将此逻辑集成到接受上传 Excel 文件并返回过滤后工作簿的 Web 服务中。

欢迎尝试不同的范围地址、工作簿格式以及错误处理策略。如果遇到本文未覆盖的场景，Aspose.Cells API 文档提供了更高级的复制选项的详细指南。祝编码愉快！

## 接下来您应该学习什么？

以下教程涵盖了与本指南技术紧密相关的主题，帮助您进一步掌握 API 功能并探索替代实现方式：

- [How to copy cells between Excel workbooks in Java](/cells/english/java/workbook-operations/how-to-copy-cells-between-excel-workbooks-in-java/)
- [Create new worksheet and copy Excel range with Aspose.Cells](/cells/english/java/range-management/create-new-worksheet-and-copy-excel-range-with-aspose-cells/)
- [How to export Excel range as image in Java with Aspose.Cells](/cells/english/java/images-shapes/how-to-export-excel-range-as-image-in-java-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}