---
date: '2026-12-05'
description: 了解如何在 Excel 中添加切片器并使用 Aspose.Cells for Java 刷新它，涵盖 Maven 设置、切片器自定义和动态刷新。
keywords:
- how to add slicer
- customize excel slicer
- maven aspose cells
- refresh excel slicer
- dynamic excel slicer
lastmod: '2026-12-05'
og_description: 了解如何在 Excel 中添加切片器并使用 Aspose.Cells for Java 刷新它。指南包括 Maven 依赖设置、切片器自定义以及动态刷新步骤。
og_image_alt: Step‑by‑step guide for adding and refreshing Excel slicers with Aspose.Cells
  Java SDK
og_title: 如何在 Excel 中使用 Aspose.Cells for Java 添加切片器
schemas:
- author: Aspose
  dateModified: '2026-12-05'
  description: Learn how to add slicer to Excel and refresh it using Aspose.Cells
    for Java, covering Maven setup, slicer customization, and dynamic refresh.
  headline: How to add slicer to Excel with Aspose.Cells for Java
  type: TechArticle
- description: Learn how to add slicer to Excel and refresh it using Aspose.Cells
    for Java, covering Maven setup, slicer customization, and dynamic refresh.
  name: How to add slicer to Excel with Aspose.Cells for Java
  steps:
  - name: '**Java Development Kit** – JDK 8 or newer installed.'
    text: '**Java Development Kit** – JDK 8 or newer installed.'
  - name: '**Maven** – for dependency management (or Gradle if you prefer).'
    text: '**Maven** – for dependency management (or Gradle if you prefer).'
  - name: '**Aspose.Cells for Java** – either a free trial or a licensed version.'
    text: '**Aspose.Cells for Java** – either a free trial or a licensed version.'
  - name: '**Basic Java knowledge** – you should be comfortable creating Maven projects
      and running Java applications.'
    text: '**Basic Java knowledge** – you should be comfortable creating Maven projects
      and running Java applications.'
  - name: Retrieve the `Worksheet` that contains the table.
    text: Retrieve the `Worksheet` that contains the table.
  - name: Call `worksheet.getSlicers().add()` with the table name and column you want
      to filter.
    text: Call `worksheet.getSlicers().add()` with the table name and column you want
      to filter.
  - name: Adjust properties such as `setTop`, `setLeft`, `setHeight`, `setWidth`,
      and `setTitle`.
    text: Adjust properties such as `setTop`, `setLeft`, `setHeight`, `setWidth`,
      and `setTitle`.
  - name: '**Data analysis portals** – Provide analysts with one‑click filters that
      mirror the underlying data model.'
    text: '**Data analysis portals** – Provide analysts with one‑click filters that
      mirror the underlying data model.'
  - name: '**Automated reporting pipelines** – Generate daily dashboards where slicers
      are pre‑positioned and titled for executive consumption.'
    text: '**Automated reporting pipelines** – Generate daily dashboards where slicers
      are pre‑positioned and titled for executive consumption.'
  - name: '**Embedded Excel dashboards** – When Excel files are embedded in SharePoint
      or Teams, slicers let users explore data without leaving the host application.'
    text: '**Embedded Excel dashboards** – When Excel files are embedded in SharePoint
      or Teams, slicers let users explore data without leaving the host application.'
  type: HowTo
- questions:
  - answer: Add a slicer to Excel and refresh its view programmatically.
    question: What is the main goal?
  - answer: Aspose.Cells for Java (available via Maven).
    question: Which library provides the API?
  - answer: Yes—a commercial license is required; a free trial works for evaluation.
    question: Do I need a license for production?
  - answer: JDK 8 or higher.
    question: Which Java versions are supported?
  - answer: Absolutely—just add the Aspose.Cells dependency shown below.
    question: Can I use this in a Maven project?
  type: FAQPage
tags:
- add slicer to excel
- aspose.cells
- java excel automation
title: 如何在 Excel 中使用 Aspose.Cells for Java 添加切片器
url: /zh/java/advanced-features/customize-slicers-excel-aspose-cells-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 掌握使用 Aspose.Cells for Java 定制 Excel 切片器

## 介绍

当您需要为最终用户提供一种直观的方式来筛选大型数据表时，**向 Excel 添加切片器** 是最直观的解决方案。在许多企业报告中，切片器必须自动创建、定位并刷新，以便工作簿始终反映最新数据。本教程向您展示**如何向 Excel 添加切片器** 并使用 Aspose.Cells for Java 保持同步。您将看到从 Maven 依赖安装到工作簿保存的全部过程，并提供实际报告场景的实用技巧。

**您将学习**
- 安装并配置 Aspose.Cells Maven 包  
- 创建切片器，设置其大小、标题和位置  
- 在数据更改后以编程方式刷新切片器  
- 为大型工作簿优化性能  

准备好让您的 Excel 仪表板交互化了吗？让我们开始吧。

## 快速回答
- **主要目标是什么？** 向 Excel 添加切片器并以编程方式刷新其视图。  
- **哪个库提供了 API？** Aspose.Cells for Java（可通过 Maven 获取）。  
- **生产环境是否需要许可证？** 是的，需要商业许可证；免费试用可用于评估。  
- **支持哪些 Java 版本？** JDK 8 或更高。  
- **我可以在 Maven 项目中使用吗？** 当然——只需添加下面显示的 Aspose.Cells 依赖即可。  

## 什么是“向 Excel 添加切片器”？

切片器是一种交互式按钮式控件，允许用户单击即可筛选表格数据。向 Excel 添加切片器为最终用户提供了一种可视化的方式来切分和筛选数据，而无需打开筛选对话框。**Aspose.Cells 让您可以完全通过 Java 代码创建和设置切片器的样式**，这对于自动化报告生成和批处理非常理想。

## 为什么使用 Aspose.Cells 定制切片器？

当您需要**完整的编程控制**、一致的品牌形象以及**动态更新**时，应该定制切片器。Aspose.Cells 支持**50 多种文件格式**，并且能够在不将整个文件加载到内存的情况下处理包含**超过 100 万行**的工作簿，使其非常适合大规模报告流水线。定制切片器还可以让您：
- 将颜色和字体与公司样式指南保持一致  
- 在工作表上精确定位切片器，以实现精致的布局  
- 在数据刷新后自动刷新切片器，保持仪表板的准确性  

## 先决条件

1. **Java 开发工具包** – 已安装 JDK 8 或更高版本。  
2. **Maven** – 用于依赖管理（如果您喜欢，也可以使用 Gradle）。  
3. **Aspose.Cells for Java** – 可使用免费试用版或已授权版本。  
4. **基本的 Java 知识** – 您应熟悉创建 Maven 项目并运行 Java 应用程序。  

## 设置 Aspose.Cells for Java

### Maven Aspose.Cells 依赖

在 `<dependencies>` 元素内部的 `pom.xml` 中添加以下代码段：

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>25.3</version>
    <classifier>jdk17</classifier>
</dependency>
```

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>25.3</version>
</dependency>
```

### Gradle 配置

如果您使用 Gradle，请在 `build.gradle` 文件中放置以下行：

```groovy
implementation 'com.aspose:aspose-cells:25.3:jdk17'
```

```gradle
compile(group: 'com.aspose', name: 'aspose-cells', version: '25.3')
```

### 获取许可证

首先使用 Aspose.Cells 的**免费试用**来探索其功能：

- [免费试用](https://releases.aspose.com/cells/java/)  

对于生产使用，购买许可证或请求临时许可证：

- [购买](https://purchase.aspose.com/buy)  
- [临时许可证](https://purchase.aspose.com/temporary-license/)  

### 基本初始化

在添加依赖后，您可以开始使用工作簿。第一步是创建一个 `License` 对象（如果您有许可证文件），然后加载工作簿：

```java
import com.aspose.cells.*;

public class SlicerDemo {
    public static void main(String[] args) throws Exception {
        // Apply license if you have one
        License license = new License();
        license.setLicense("Aspose.Cells.lic");

        // Load an existing workbook
        Workbook workbook = new Workbook("input.xlsx");
        // Your code will continue here...
    }
}
```

```java
import com.aspose.cells.Workbook;
```

## 如何使用 Aspose.Cells for Java 向 Excel 添加切片器

加载工作簿，定位要筛选的表格，然后调用切片器创建 API。本节直接展示核心步骤的两行代码：实例化带有目标列名的 `Slicer` 对象并将其添加到工作表。之后您可以调整其视觉属性。

### 加载并访问工作簿

`Workbook` 是 Aspose.Cells 的顶层对象，表示内存中的单个 Excel 文件。一旦拥有 `Workbook` 实例，您即可操作其工作表、表格和切片器。

```java
// Load sample Excel file containing a table.
Workbook workbook = new Workbook("sampleCreateSlicerToExcelTable.xlsx");

// Access first worksheet.
Worksheet worksheet = workbook.getWorksheets().get(0);
```

### 添加并定制切片器

`Slicer` 类提供创建切片器、设置位置、大小、标题和可见性的方式。以下是典型工作流：

1. 检索包含该表的 `Worksheet`。  
2. 使用表名和要筛选的列调用 `worksheet.getSlicers().add()`。  
3. 调整属性，如 `setTop`、`setLeft`、`setHeight`、`setWidth` 和 `setTitle`。  

```java
// Access the first table in the worksheet.
ListObject table = worksheet.getListObjects().get(0);

// Add a slicer for the first column.
int idx = worksheet.getSlicers().add(table, 0, "H5");
Slicer slicer = worksheet.getSlicers().get(idx);
```

#### 位置

您可以通过设置左上坐标（以点为单位）来控制切片器出现的位置。例如，`slicer.setTop(50); slicer.setLeft(300);` 将切片器放置在距工作表顶部 50 点、左侧 300 点的位置。

```java
slicer.setPlacement(PlacementType.FREE_FLOATING); // Free-floating placement
```

#### 大小和标题

切片器的可视占位由高度和宽度决定。使用 `slicer.setHeight(150); slicer.setWidth(200);` 可使其足够大，便于点击。标题显示在按钮上方，可通过 `slicer.setTitle("Region");` 设置，以明确指示切片器控制的内容。

```java
slicer.setRowHeightPixel(50);
slicer.setWidthPixel(500);
slicer.setTitle("Aspose");
slicer.setAlternativeText("Alternate Text");
```

#### 可见性和锁定

如果需要临时隐藏切片器或防止用户移动它，可分别调用 `slicer.setVisible(false);` 或 `slicer.setLocked(true);`。这些属性在生成后期以只读文件分发的报告时非常有用。

```java
slicer.setPrintable(false); // Do not include slicer in prints
slicer.setLocked(false);    // Allow edits to the slicer
```

## 如何刷新 Excel 切片器

在修改数据或更改切片器属性后，您必须**刷新 Excel 切片器**，以便可视化反映最新状态。对每个已更改的切片器调用 `slicer.refresh();`。此单一方法会重新计算过滤按钮并更新关联的表格，无需用户打开 Excel。

```java
slicer.refresh();
```

## 保存工作簿

当所有定制完成后，以所需格式保存工作簿。Aspose.Cells 能写入 XLSX、XLS、CSV、PDF 等多种格式。使用 `workbook.save("output.xlsx", SaveFormat.XLSX);` 生成保留切片器功能的标准 Excel 文件。

```java
workbook.save("outputChangeSlicerProperties.xlsx", SaveFormat.XLSX);
```

## 实际应用

定制切片器在多个真实场景中大放异彩：

1. **数据分析门户** – 为分析师提供一键过滤，映射底层数据模型。  
2. **自动化报告流水线** – 生成每日仪表板，切片器预先定位并命名，供高层使用。  
3. **嵌入式 Excel 仪表板** – 当 Excel 文件嵌入 SharePoint 或 Teams 时，切片器让用户无需离开宿主应用即可探索数据。  

## 性能考虑

处理大型工作簿或大量切片器时，请牢记以下最佳实践：

- **内存管理** – 在完成后立即释放工作簿对象（`workbook.dispose();`），以释放本机内存。  
- **批量属性更新** – 先更改所有切片器属性，然后一次性调用 `refresh()`，以避免重复重新计算。  
- **选择性刷新** – 仅刷新底层数据已更改的切片器；在高负载场景下可将 CPU 使用率降低至 40 % 以内。  

## 常见问题

**问：** 如果在添加切片器时遇到错误怎么办？  
**答：** 请确认工作表包含有效的 Excel 表（ListObject）。切片器 API 仅适用于表格，而不适用于原始范围。

**问：** 我可以根据用户输入动态更改切片器吗？  
**答：** 可以——提供一个简单的 UI（例如 Java Swing 对话框）收集过滤值，然后调用 `slicer.setSelectedItems(...)` 并随后调用 `slicer.refresh();`。

**问：** 定制切片器时常见的陷阱有哪些？  
**答：** 在属性更改后忘记调用 `slicer.refresh()` 会导致可视化过时。此外，使用包含特殊字符的列名可能需要转义。

**问：** 如何处理包含多个切片器的大型 Excel 文件？  
**答：** 使用 Aspose.Cells 的流式 API（`WorkbookFactory.create(InputStream, LoadOptions)`）仅加载所需部分，并选择性刷新切片器。

**问：** 如果需要帮助，是否有支持？  
**答：** 当然——访问 [Aspose 支持论坛](https://forum.aspose.com/c/cells/9) 获取产品团队和社区的帮助。

## 资源
- **文档：** [Aspose.Cells Java 文档](https://reference.aspose.com/cells/java/)  
- **下载：** [Aspose.Cells Java 发布版](https://releases.aspose.com/cells/java/)  
- **购买与授权：** [购买 Aspose Cells](https://purchase.aspose.com/buy)  
- **试用与许可证：** [免费试用](https://releases.aspose.com/cells/java/) | [临时许可证](https://purchase.aspose.com/temporary-license/)  

踏上使用 Aspose.Cells for Java 掌握 Excel 切片器定制的旅程，让您的数据展示更上一层楼！

**最后更新：** 2026-12-05  
**测试版本：** Aspose.Cells 25.3 for Java  
**作者：** Aspose

## 相关教程

- [保存 Excel 文件 Java 并使用 Aspose.Cells for Java 更新切片器](/cells/java/advanced-features/update-slicers-java-excel-aspose-cells/)  
- [如何在 Java 中使用 Aspose Cells 刷新 Excel 工作簿](/cells/java/calculation-engine/how-to-refresh-excel-workbooks-in-java-using-aspose-cells/)  
- [如何使用 Aspose.Cells for Java – 向 Excel 添加按钮](/cells/java/automation-batch-processing/create-excel-workbook-button-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}