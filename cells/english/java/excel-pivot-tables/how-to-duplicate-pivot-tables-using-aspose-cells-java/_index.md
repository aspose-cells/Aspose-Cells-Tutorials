---
category: general
date: 2026-12-02
description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
  how to copy rows, preserve pivots, and save the workbook efficiently.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to duplicate pivot
- how to copy rows
- copy rows excel workbook
- copy rows with pivot
- aspose.cells copy rows
language: en
lastmod: 2026-12-02
og_description: How to duplicate pivot tables using Aspose.Cells Java. Follow this
  step‑by‑step guide to copy rows, keep the pivot intact, and save the workbook.
og_image_alt: Screenshot showing how to duplicate pivot tables by copying rows in
  an Excel workbook
og_title: Duplicate pivot tables in Excel with Aspose.Cells Java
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
title: How to duplicate pivot tables using Aspose.Cells Java
url: /java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to duplicate pivot tables using Aspose.Cells Java

If you need to **how to duplicate pivot** tables in an Excel workbook, this guide shows you a complete, ready‑to‑run solution. By copying rows that contain the original pivot, Aspose.Cells automatically creates a duplicate pivot in the new location, preserving all data connections and formatting.

Copying rows in Excel can be tricky when a pivot table is involved, but Aspose.Cells handles the underlying range logic for you. In the sections below you’ll see how to **how to copy rows**, keep the pivot intact, and save the modified file—all with plain Java code.

## Prerequisites

Before you start, make sure you have:

- Java 17 (or later) installed and configured in your IDE.
- Aspose.Cells for Java 23.9 or newer. You can obtain it from the [Aspose website](https://purchase.aspose.com/).
- An Excel workbook (`input.xlsx`) that contains at least one pivot table on the first worksheet.
- Basic familiarity with Java project structure and Maven/Gradle dependency management.

## Step 1: Load the workbook that contains the pivot table

The first operation is to open the source workbook. Aspose.Cells reads the file into a `Workbook` object, giving you access to every worksheet, cell, and pivot table.

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");
```

**Why this matters:** Loading the file creates an in‑memory representation, so subsequent operations like **copy rows with pivot** are performed without altering the original file on disk.

## Step 2: Access the worksheet where the pivot resides

Most workbooks place the pivot on the first sheet, but you can select any sheet by index or name. Here we grab the first worksheet (`0`‑based index).

```java
        // Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

**Tip:** If you have multiple pivots, use `worksheet.getPivotTables().get(index)` to target a specific one before copying rows.

## Step 3: Copy rows 0‑20 to start at row 30 (duplicate the pivot)

The `copyRows` method copies an entire block of rows, including any embedded pivot tables. The call below copies rows 0‑20 and inserts the duplicate starting at row 30.

```java
        // Copy rows 0‑20 to start at row 30.
        // This range copy also duplicates the pivot table within the new area.
        worksheet.getCells().copyRows(0, 20, 30);
```

**How it works:**  
- `firstRow` = 0 – the index of the first row to copy (zero‑based).  
- `totalRows` = 20 – number of rows to copy.  
- `newRowIndex` = 30 – the destination start row.  

Because the source range contains a pivot, Aspose.Cells automatically creates a new pivot definition in the destination range. This is the core of **how to duplicate pivot** without manually recreating the pivot cache.

### Common variations

| Variation | Code snippet | When to use |
|-----------|--------------|-------------|
| Copy a different range | `worksheet.getCells().copyRows(5, 10, 50);` | When the pivot starts at a later row. |
| Preserve original formatting only | `CopyOptions options = new CopyOptions(); options.setPasteType(PasteType.ALL); worksheet.getCells().copyRows(0, 20, 30, options);` | If you need fine‑grained control over what gets copied. |
| Duplicate multiple pivots | Loop over `worksheet.getPivotTables()` and call `copyRows` for each pivot’s range. | Workbooks with several pivot tables on the same sheet. |

## Step 4: Save the modified workbook

After the copy operation, write the workbook back to disk. You can overwrite the original file or create a new one.

```java
        // Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Result verification:** Open `output.xlsx` in Excel. You will see the original pivot table unchanged, plus a second pivot starting at row 31 (since rows are zero‑based, row 30 is the 31st row). All data fields, filters, and calculated items are preserved.

## Full, runnable example

Putting the pieces together, here’s the complete program you can paste into a Java class and run immediately:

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

**Expected output:**  
- `output.xlsx` contains the original pivot at its original location.  
- A second pivot appears beginning at row 31, mirroring the original layout and data source.  

You can now use the duplicated pivot for comparative analysis, reporting different time periods, or simply as a backup copy.

## Edge cases and best‑practice tips

### 1. Multiple pivot tables on the same sheet
If the source range includes more than one pivot, `copyRows` duplicates **all** pivots in that range. To copy a single pivot, isolate its range first:

```java
int pivotStart = worksheet.getPivotTables().get(0).getRow();
int pivotRows = worksheet.getPivotTables().get(0).getRowCount();
worksheet.getCells().copyRows(pivotStart, pivotRows, newRow);
```

### 2. Large workbooks
Copying thousands of rows can consume memory. Use `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` to let Aspose.Cells work in a low‑memory mode.

### 3. Preserving formulas that reference the original pivot
Formulas that point to the original pivot remain unchanged. If you need them to reference the new pivot, adjust the formulas after copying:

```java
worksheet.getCells().replace("\\$A\\$1", "$A$31", new ReplaceOptions(ReplaceOptions.REGEX));
```

### 4. When the pivot uses an external data source
The duplicated pivot continues to use the same external connection. Ensure the connection is still valid, or recreate it using `PivotTable.setDataSource()`.

### 5. Copying rows without a pivot
If the source range does **not** contain a pivot, `copyRows` behaves like a normal row copy. This is useful when you want to **copy rows excel workbook** for other purposes, such as moving header rows.

## Frequently asked questions

**Q: Does `copyRows` also copy cell styles?**  
A: Yes. By default Aspose.Cells copies values, formulas, formats, and merged cells. Use `CopyOptions` to change this behavior.

**Q: Can I copy rows to a different worksheet?**  
A: Not directly with `copyRows`. Instead, copy the range to a `Range` object and then use `range.copy(anotherWorksheet.getCells())`.

**Q: What if the destination row already contains data?**  
A: The method overwrites existing rows starting at the destination index. Clear the target rows first if you need to preserve them.

## Conclusion

You now know **how to duplicate pivot** tables in an Excel workbook by using Aspose.Cells Java’s `copyRows` method


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to copy pivot table in Java with Aspose.Cells – step‑by‑step guide](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-table-in-java-with-aspose-cells-step-by-st/)
- [How to copy pivot tables between Excel workbooks in Java](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/)
- [How to Create Pivot Tables in Excel Using Aspose.Cells for Java&#58; A Comprehensive Guide](/cells/english/java/data-analysis/create-pivot-tables-excel-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}