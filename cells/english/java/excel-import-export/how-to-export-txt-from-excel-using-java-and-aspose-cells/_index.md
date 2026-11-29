---
category: general
date: 2026-11-28
description: How to export txt from Excel with Aspose.Cells. Learn to set significant
  digits, keep significant digits, and save workbook as txt in a few steps.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export txt
- set significant digits
- keep significant digits
- export excel to txt
- save workbook as txt
language: en
lastmod: 2026-11-28
og_description: How to export txt from Excel using Aspose.Cells. This guide shows
  you how to set significant digits, keep significant digits, and save workbook as
  txt efficiently.
og_image_alt: Screenshot of Java code that demonstrates how to export txt from Excel
  while preserving significant digits
og_title: How to export txt from Excel with Java – full step‑by‑step guide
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
title: How to export txt from Excel using Java and Aspose.Cells
url: /java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to export txt from Excel using Java and Aspose.Cells

If you need to **how to export txt** from an Excel workbook, this guide provides a complete solution. You will see how to set significant digits, keep significant digits, and finally save workbook as txt with just a few lines of Java code.

Exporting data to plain‑text files is a common requirement for data pipelines, legacy systems, or simple reporting. The example below uses the Aspose.Cells for Java library, which offers fine‑grained control over the TXT conversion process. By the end of this tutorial you will have a runnable program that creates an Excel file, formats numeric values with a specific number of significant digits, and writes the result to a TXT file.

## Prerequisites

Before you start, make sure you have:

* Java Development Kit 17 (or later) installed.
* Maven or Gradle to manage dependencies.
* An active Aspose.Cells for Java license (a free trial works for evaluation).
* Basic familiarity with Java syntax and Maven project structure.

## Step 1: Set up the Maven project

Create a new Maven project or add the Aspose.Cells dependency to an existing one.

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

Adding the dependency downloads the library and its transitive jars, so you can use the API without manual JAR handling.

## Step 2: Create a workbook and write a small numeric value

The first code block creates a new `Workbook` object, accesses the default worksheet, and puts a tiny number into cell **A1**. This value will demonstrate how the **set significant digits** option influences the output.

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

The `putValue` method stores the raw double‑precision number. At this point the workbook still resides only in memory.

## Step 3: Configure TXT save options to keep significant digits

Aspose.Cells provides the `TxtSaveOptions` class, which lets you control how numbers are written to a plain‑text file. The `setSignificantDigitsCount` method tells the exporter to **keep significant digits** instead of using a fixed decimal format.

```java
        // Configure TXT save options
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        // Retain 5 significant digits when exporting
        txtOptions.setSignificantDigitsCount(5); // keep significant digits
```

Setting the count to `5` means the output will contain the first five non‑zero digits of the original value, regardless of its magnitude. This is the core of the **export excel to txt** requirement when precision matters.

## Step 4: Save the workbook as txt using the configured options

Now you invoke the `save` method, passing the desired file path and the `TxtSaveOptions` instance. This step completes the **save workbook as txt** operation.

```java
        // Save the workbook as a TXT file
        String outputPath = "output/SigDigits.txt";
        workbook.save(outputPath, txtOptions);
    }
}
```

Running the program produces a file named `SigDigits.txt` in the `output` folder. The file contains a single line:

```
0.00012346
```

Notice that the number is rounded to five significant digits (`12346`), which matches the configuration from **step 3**. If you change `setSignificantDigitsCount` to `3`, the file would contain `0.000123`.

## Full working example

Below is the complete Java source file, ready to compile and run. No additional code is required.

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

### Expected output

After execution, open `output/SigDigits.txt`. You should see:

```
0.00012346
```

The file contains the numeric value formatted with exactly five significant digits, demonstrating that the **set significant digits** feature works as intended.

## Why use significant digits instead of fixed decimals?

* **Data integrity** – Some scientific or financial datasets require the same relative precision across many orders of magnitude. Fixed decimals can either truncate important information or add unnecessary trailing zeros.
* **Compatibility** – Legacy systems that consume plain‑text often expect numbers in scientific notation or with a specific precision. Controlling significant digits lets you meet those expectations without post‑processing.
* **Readability** – When presenting data to end users, fewer but meaningful digits improve clarity.

## Common variations and edge cases

### Exporting an entire range

If you need to **export excel to txt** for a specific range rather than the whole sheet, set the `setRange` property on `TxtSaveOptions`.

```java
txtOptions.setRange("A1:B10"); // only export cells A1 through B10
```

### Using a custom delimiter

By default Aspose.Cells separates columns with a tab character. To change the delimiter (e.g., to a comma), use:

```java
txtOptions.setSeparator(',');
```

### Handling empty cells

Empty cells are written as empty strings. If you prefer a placeholder such as `NULL`, configure:

```java
txtOptions.setEmptyCellString("NULL");
```

### Large workbooks

When dealing with worksheets that contain millions of rows, enable streaming to reduce memory consumption:

```java
txtOptions.setEnableMemoryOptimization(true);
```

## Pro tips

* **Reuse the same `TxtSaveOptions`** object for multiple saves if the formatting rules stay constant. This avoids repeated object creation.
* **Validate the output** by reading the generated TXT file back into a `BufferedReader` and checking the number of digits. Automated tests help guarantee that the **keep significant digits** setting never regresses.
* **License placement** – Put your Aspose.Cells license file (`Aspose.Total.lic`) in the classpath root. Call `License license = new License(); license.setLicense("Aspose.Total.lic");` before creating the workbook to avoid evaluation watermarks.

## Conclusion

You now know **how to export txt** from an Excel workbook using Java and Aspose.Cells, how to **set significant digits**, how to **keep significant digits** in the exported file, and how to **save workbook as txt** with full control over the output format. This approach works for single‑cell examples as well as large data sets, and it gives you the flexibility to adapt the export process to a variety of downstream systems.

Next, explore related topics such as **export excel to csv**, **convert Excel to JSON with Aspose.Cells**, or **apply custom number formats before export**. Each of these builds on the same API surface and can further streamline your data‑exchange workflows.

Feel free to experiment with different digit counts, delimiters, and range selections to match the exact requirements of your project. Happy coding!


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Save Excel as txt – Complete C# Guide to Export Numbers with Significant Digits](/cells/english/net/converting-excel-files-to-other-formats/save-excel-as-txt-complete-c-guide-to-export-numbers-with-si/)
- [How to export Excel to TXT with limited significant digits using Java](/cells/english/java/excel-import-export/how-to-export-excel-to-txt-with-limited-significant-digits-u/)
- [Set Custom Cell Separator – Export Excel Table to TXT](/cells/english/java/excel-import-export/set-custom-cell-separator-export-excel-table-to-txt/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}