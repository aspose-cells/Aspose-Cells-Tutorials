---
category: general
date: 2026-12-28
description: How to copy range in Java with Aspose.Cells. Learn to export selected
  cells, copy excel cells, and duplicate worksheet data between workbooks.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy range
- export selected cells
- copy excel cells
- copy range between workbooks
- duplicate worksheet data
language: en
lastmod: 2026-12-28
og_description: How to copy range in Java with Aspose.Cells. This guide shows you
  how to export selected cells, copy excel cells, and duplicate worksheet data across
  workbooks.
og_image_alt: Screenshot of Java code that copies a range of cells between Excel workbooks
og_title: How to copy range in Java – complete Aspose.Cells tutorial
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
title: How to copy range in Java using Aspose.Cells – step‑by‑step guide
url: /java/range-management/how-to-copy-range-in-java-using-aspose-cells-step-by-step-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to copy range in Java using Aspose.Cells – step‑by‑step guide

If you need to **how to copy range** in a Java application, this tutorial provides a ready‑to‑run solution. You’ll see how to export selected cells from one workbook, copy excel cells into another file, and keep formulas and formatting intact.

The example works with Aspose.Cells for Java 23.12, the latest stable release. No additional third‑party libraries are required, and the code runs on any Java 11+ runtime.

## Prerequisites

Before you start, make sure you have:

* Java 11 or newer installed.
* Maven 3.6+ (or another build tool) to manage dependencies.
* An IDE such as IntelliJ IDEA or Eclipse – any editor that can compile Java code works.

Add the Aspose.Cells dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.12</version>
    <classifier>jdk17</classifier> <!-- use jdk11 if you run on Java 11 -->
</dependency>
```

> **Pro tip:** If you prefer Gradle, the equivalent entry is `implementation "com.aspose:aspose-cells:23.12"`.

## How to copy range in Java (core steps)

The process consists of three logical phases:

1. Load the source workbook.
2. Define and copy the desired range.
3. Save the destination workbook.

Each phase is wrapped in its own method so you can reuse the logic in larger projects.

### Step 1: Load the source workbook

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    private static Workbook loadSource(String path) throws Exception {
        // Loads the source Excel file from the given file system location.
        return new Workbook(path);
    }
}
```

*Why this matters*: Loading the workbook creates an in‑memory representation of all worksheets, styles, and formulas. Aspose.Cells parses the file once, so subsequent operations are fast.

### Step 2: Define the range you want to export selected cells

```java
private static Range getSourceRange(Workbook source, String address) {
    // Access the first worksheet (index 0) – adjust if you need a different sheet.
    Worksheet sheet = source.getWorksheets().get(0);
    // Create a Range object that covers the address you specify.
    return sheet.getCells().createRange(address);
}
```

You can pass any A1‑style address, for example `"A1:G20"` or `"B2:D5"`. The method works for **copy excel cells** that contain formulas, merged regions, or pivot tables, preserving the underlying data structures.

### Step 3: Copy the range to a new workbook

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

The `copyRange` method copies **duplicate worksheet data** including cell values, formulas, formatting, and comments. If the source range contains a pivot table, the pivot cache is also transferred, enabling the destination workbook to recalculate correctly.

### Step 4: Save the destination workbook

```java
private static void saveDestination(Workbook dest, String outPath) throws Exception {
    // Saves the workbook in XLSX format. You can change the format by using a different extension.
    dest.save(outPath);
}
```

### Full working example

Putting the pieces together yields a concise program that demonstrates **copy range between workbooks**:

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

**Expected output**

Running the program prints:

```
Range copied successfully to YOUR_DIRECTORY/copied.xlsx
```

The file `copied.xlsx` now contains a worksheet named **Copy** with the exact data, formatting, and formulas that were present in the original `"A1:G20"` block of `source.xlsx`.

## Handling common variations and edge cases

### Copying merged cells

Merged cells are part of the range metadata. The `copyRange` call automatically reproduces the merge information. If you later need to unmerge them, call `destSheet.getCells().unmerge()` on the relevant area.

### Preserving conditional formatting

Conditional formatting rules attached to the source range travel with the copy operation. No extra code is required, but be aware that rules referencing external ranges may need adjustment after the copy.

### Working with large files

When copying ranges from workbooks larger than 100 MB, consider enabling **memory‑optimized loading**:

```java
LoadOptions opts = new LoadOptions(LoadOptions.XLSX);
opts.setMemorySetting(LoadOptions.MemorySetting.MEMORY_PREFERENCE);
Workbook largeWorkbook = new Workbook("bigfile.xlsx", opts);
```

### Copying between different file formats

Aspose.Cells supports XLS, XLSX, CSV, and ODS. The same code works; just change the file extensions in the `save` call. For CSV output, use `dest.save("out.csv", SaveFormat.CSV);`.

## Frequently asked questions

**Q: Can I copy a range that spans multiple worksheets?**  
A: `copyRange` works on a single worksheet at a time. To copy across sheets, repeat the process for each sheet and adjust the destination address accordingly.

**Q: What if the destination workbook already contains data?**  
A: The `copyRange` method overwrites any existing cells in the target area. If you need to preserve existing data, choose a destination address that does not intersect with populated cells.

**Q: Does this approach keep chart objects linked to the copied cells?**  
A: Charts are not copied by `copyRange`. To duplicate charts, you must copy the entire worksheet (`sourceWorksheet.copy(destinationWorksheet)`) or recreate the chart programmatically.

## Recap

You now know **how to copy range** in Java with Aspose.Cells, how to **export selected cells**, how to **copy excel cells** while preserving formulas and formatting, and how to **duplicate worksheet data** across workbooks. The complete, runnable example can be dropped into any Java project.

## Next steps

* Explore **copy range between workbooks** for entire sheets using `sourceWorksheet.copy(destinationWorksheet)`.
* Try exporting the copied range to CSV or PDF with `SaveFormat.CSV` or `SaveFormat.PDF`.
* Integrate this logic into a web service that accepts an uploaded Excel file and returns a filtered workbook.

Feel free to experiment with different range addresses, workbook formats, and error‑handling strategies. If you encounter a scenario not covered here, the Aspose.Cells API reference provides detailed guidance for advanced copying options. Happy coding!


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to copy cells between Excel workbooks in Java](/cells/english/java/workbook-operations/how-to-copy-cells-between-excel-workbooks-in-java/)
- [Create new worksheet and copy Excel range with Aspose.Cells](/cells/english/java/range-management/create-new-worksheet-and-copy-excel-range-with-aspose-cells/)
- [How to export Excel range as image in Java with Aspose.Cells](/cells/english/java/images-shapes/how-to-export-excel-range-as-image-in-java-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}