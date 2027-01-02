---
category: general
date: 2027-01-01
description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
  pivot tables, define pivot table range, and copy range between workbooks.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy pivot
- duplicate pivot table
- duplicate excel pivot
- define pivot table range
- copy range between workbooks
language: en
lastmod: 2027-01-01
og_description: How to copy pivot tables in Java with Aspose.Cells. This guide shows
  you how to duplicate pivot tables, define pivot table range, and copy range between
  workbooks.
og_image_alt: Screenshot showing how to copy pivot tables between Excel workbooks
  in Java
og_title: How to copy pivot tables between Excel workbooks in Java
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  headline: How to copy pivot tables between Excel workbooks in Java
  type: TechArticle
- description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  name: How to copy pivot tables between Excel workbooks in Java
  steps:
  - name: '**Loads** the source file (`source.xlsx`).'
    text: '**Loads** the source file (`source.xlsx`).'
  - name: '**Defines** the exact area that holds the pivot (`A1:G20`).'
    text: '**Defines** the exact area that holds the pivot (`A1:G20`).'
  - name: '**Creates** a brand‑new workbook to avoid cache collisions.'
    text: '**Creates** a brand‑new workbook to avoid cache collisions.'
  - name: '**Copies** the range from source to destination, preserving the pivot definition.'
    text: '**Copies** the range from source to destination, preserving the pivot definition.'
  - name: '**Saves** the result as `dest.xlsx`.'
    text: '**Saves** the result as `dest.xlsx`.'
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel automation
- Pivot tables
title: How to copy pivot tables between Excel workbooks in Java
url: /java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/
---

# How to copy pivot tables between Excel workbooks in Java

If you need to **how to copy pivot** tables from one workbook to another, this guide gives you a complete, ready‑to‑run solution. Whether you are building a reporting engine or automating data consolidation, you’ll see exactly how to duplicate a pivot table without losing its definition or formatting.

Copying a pivot table is more than moving raw cells; you must preserve the pivot cache and the underlying range. In the steps below we’ll **duplicate pivot table** objects, **define pivot table range**, and **copy range between workbooks** using the Aspose.Cells for Java library.

## What you’ll need

- Java 17 or newer (the code compiles with JDK 8+ as well)
- Aspose.Cells for Java (version 23.10 or later) – add the Maven dependency shown in the first code block
- Two Excel files: a source workbook containing the pivot table and an empty destination workbook (the tutorial creates the destination automatically)

## Step 1: Add Aspose.Cells to your project

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.10</version>
</dependency>
```

Adding the dependency makes the `Workbook`, `Worksheet`, and `Range` classes available. After the build finishes, you can start writing Java code that **how to copy pivot** data.

## Step 2: Load the source workbook and locate the pivot table range

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // Load the source workbook that already contains a pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");

        // Get the first worksheet (adjust the index if your pivot lives elsewhere)
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // Define the range that encloses the entire pivot table.
        // This is the essential part of "define pivot table range".
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // -------------------------------------------------------------
        // From here we will duplicate the pivot table into a new workbook.
        // -------------------------------------------------------------
```

**Why we define the range**: Aspose.Cells treats a pivot table as a grouped set of cells. By explicitly creating a `Range` that covers the pivot, we guarantee that the cache and field settings travel with the data. Skipping this step often results in a plain copy of values, which defeats the purpose of **duplicate excel pivot** operations.

## Step 3: Create the destination workbook

```java
        // Create an empty workbook that will receive the copied pivot
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);
```

Creating a fresh workbook ensures that the destination does not already contain a conflicting pivot cache. This approach is the safest way to **duplicate pivot table** objects.

## Step 4: Copy the defined range – the core of "copy range between workbooks"

```java
        // Perform the actual copy. The source range includes the pivot definition.
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // Save the new workbook
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");
    }
}
```

The `copyRange` method copies everything inside `pivotRange`, including the pivot cache, field settings, and formatting. After this call, the destination workbook contains a **duplicate excel pivot** that behaves exactly like the original.

### What the code does, step by step

1. **Loads** the source file (`source.xlsx`).  
2. **Defines** the exact area that holds the pivot (`A1:G20`).  
3. **Creates** a brand‑new workbook to avoid cache collisions.  
4. **Copies** the range from source to destination, preserving the pivot definition.  
5. **Saves** the result as `dest.xlsx`.

## Step 5: Verify the duplicated pivot

Open `dest.xlsx` in Excel:

- The pivot table appears in cell `A1` of the first sheet.  
- Refreshing the pivot shows the same data source as the original.  
- Formatting (column widths, number formats) is intact.

If you need to copy multiple pivots, repeat **Step 2** with the appropriate range addresses and call `copyRange` for each one.

## Handling common edge cases

| Situation | How to address it |
|-----------|-------------------|
| **Pivot uses an external data source** | After copying, call `pivotTable.refresh()` to re‑establish the link, or manually set the data source with `pivotTable.setDataSource("Sheet1!A1:D100")`. |
| **Multiple worksheets contain related pivots** | Create a destination worksheet for each source sheet, then copy the range to the matching sheet. |
| **Preserving slicers or timelines** | Slicers are separate objects; copy them with `destinationWorksheet.getShapes().addCopy(sourceWorksheet.getShapes().get(i))`. |
| **Large workbooks ( > 10 MB )** | Use `WorkbookSettings.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` before loading to reduce memory pressure. |

These variations keep your **duplicate excel pivot** logic robust across real‑world scenarios.

## Pro tip: Use named ranges for future‑proof copying

Instead of hard‑coding `"A1:G20"`, define a named range in the source workbook (e.g., `PivotArea`). Then retrieve it with:

```java
Name pivotName = sourceWorkbook.getWorksheets().getNames().get("PivotArea");
Range pivotRange = pivotName.getRange();
```

Named ranges adapt automatically if the pivot expands, so your **how to copy pivot** script stays valid without code changes.

## Full, runnable example

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // 1️⃣ Load the source workbook containing the pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // 2️⃣ Define the range that includes the pivot table (define pivot table range)
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // 3️⃣ Create a fresh destination workbook
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);

        // 4️⃣ Copy the defined range – this is the core of copy range between workbooks
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // 5️⃣ Save the result
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");

        System.out.println("Pivot table successfully duplicated!");
    }
}
```

Running the program prints *“Pivot table successfully duplicated!”* and produces `dest.xlsx` with an exact copy of the original pivot. This complete snippet satisfies the requirement **how to copy pivot** without needing any external scripts.

## Conclusion

You now know **how to copy pivot** tables between Excel workbooks in Java. By **defining the pivot table range**, using **copy range between workbooks**, and saving the result, you achieve a reliable **duplicate pivot table** workflow. From here you can:

- Extend the script to handle multiple pivots or worksheets.  
- Incorporate slicer copying for richer interactivity.  
- Automate the process in a batch job that consolidates dozens of reports.

Feel free to experiment with the variations discussed, and share your success stories in the comments. Happy coding!
## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Copy Pivot Table Between Workbooks – Step‑by‑Step Java Guide](/cells/english/java/excel-pivot-tables/copy-pivot-table-between-workbooks-step-by-step-java-guide/)
- [How to duplicate pivot tables using Aspose.Cells Java](/cells/english/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/)
- [How to copy a pivot table between worksheets in Java](/cells/english/java/excel-pivot-tables/how-to-copy-a-pivot-table-between-worksheets-in-java/)