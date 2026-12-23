---
category: general
date: 2026-12-20
description: Export Excel to HTML using Java and Grid.js for an interactive web page.
  Follow this step‑by‑step guide with complete code and explanations.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to html
- Grid.js rendering
- collaborative mode
- Aspose.Cells
- interactive HTML table
language: en
lastmod: 2026-12-20
og_description: Export Excel to HTML using Java and Grid.js. Learn how to create an
  interactive HTML table with collaborative mode in just a few steps.
og_image_alt: Screenshot of an Excel file rendered as an interactive Grid.js HTML
  table
og_title: Export Excel to HTML with Grid.js in Java – complete guide
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Export Excel to HTML using Java and Grid.js for an interactive web
    page. Follow this step‑by‑step guide with complete code and explanations.
  headline: How to export Excel to HTML with Grid.js in Java
  type: TechArticle
- description: Export Excel to HTML using Java and Grid.js for an interactive web
    page. Follow this step‑by‑step guide with complete code and explanations.
  name: How to export Excel to HTML with Grid.js in Java
  steps:
  - name: Open a terminal and navigate to the project root.
    text: Open a terminal and navigate to the project root.
  - name: Execute `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"`.
    text: Execute `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"`.
  - name: After the console prints “Export complete…”, open `gridjs.html` in a browser.
    text: After the console prints “Export complete…”, open `gridjs.html` in a browser.
  - name: '**Memory consumption** – Aspose.Cells streams data, but enabling `setPageSize`
      reduces the amount of HTML generated at once.'
    text: '**Memory consumption** – Aspose.Cells streams data, but enabling `setPageSize`
      reduces the amount of HTML generated at once.'
  - name: '**Formula evaluation** – By default, formulas are calculated before export.
      If you want the raw formula text, call `workbook.calculateFormula()` **after**
      loading, then set `renderOptions.setShowFormulas(true)`.'
    text: '**Formula evaluation** – By default, formulas are calculated before export.
      If you want the raw formula text, call `workbook.calculateFormula()` **after**
      loading, then set `renderOptions.setShowFormulas(true)`.'
  - name: '**Images and charts** – Grid.js does not render embedded images or charts.
      If you need them, export the workbook to a static HTML page (`HtmlSaveOptions`)
      as a fallback.'
    text: '**Images and charts** – Grid.js does not render embedded images or charts.
      If you need them, export the workbook to a static HTML page (`HtmlSaveOptions`)
      as a fallback.'
  type: HowTo
tags:
- excel
- html
- java
- gridjs
- file conversion
title: How to export Excel to HTML with Grid.js in Java
url: /java/excel-import-export/how-to-export-excel-to-html-with-grid-js-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to export Excel to HTML with Grid.js in Java

If you need to **export Excel to HTML** for a web‑ready, interactive view, this guide shows you exactly how to do it with Java. Using the Aspose.Cells library together with Grid.js rendering options, you can turn a standard `.xlsx` workbook into a fully functional HTML page that supports sorting, paging, and collaborative editing.

Exporting Excel to HTML is a common requirement when you want to share reports, dashboards, or data tables without forcing users to install Microsoft Excel. The solution below works out‑of‑the‑box, requires only a single Maven dependency, and produces an HTML file that can be dropped into any web server.

In this tutorial you will learn:

* How to load an Excel workbook from disk.
* How to configure **Grid.js rendering** and enable **collaborative mode**.
* How to save the workbook as an **interactive HTML table**.
* Tips for customizing the output and handling large workbooks.

## Prerequisites

Before you start, make sure you have:

* JDK 17 or newer installed.
* Maven 3.6+ for dependency management.
* A basic understanding of Java programming.
* An Excel file (`Data.xlsx`) you want to convert.

> **Pro tip:** The Aspose.Cells for Java library is commercial, but it provides a free evaluation mode that adds a watermark to the generated HTML. For production use, obtain a license to remove the watermark.

## Step 1: Add the Aspose.Cells dependency

Add the following entry to your `pom.xml`. This brings in the **Aspose.Cells** API, which includes the `GridJsRenderOptions` class used for **Grid.js rendering**.

```xml
<dependencies>
    <!-- Aspose.Cells for Java -->
    <dependency>
        <groupId>com.aspose</groupId>
        <artifactId>aspose-cells</artifactId>
        <version>24.10</version>
        <classifier>jdk17</classifier>
    </dependency>
</dependencies>
```

> **Why this step matters:** Without the library you cannot access the `Workbook` class or the rendering options that enable the **interactive HTML table** output.

## Step 2: Create a Java class to perform the conversion

Below is a complete, runnable Java program named `ExcelToHtmlExporter`. It demonstrates the three‑step process to **export Excel to HTML** using Grid.js.

```java
package com.example.excelhtml;

import com.aspose.cells.*;

import java.io.IOException;

/**
 * Demonstrates how to export Excel to HTML with Grid.js rendering and collaborative mode.
 */
public class ExcelToHtmlExporter {

    /**
     * Main entry point.
     *
     * @param args command‑line arguments (not used)
     * @throws IOException if the output file cannot be written
     */
    public static void main(String[] args) throws IOException {
        // --------------------------------------------------------------------
        // Step 1: Load the workbook from a file
        // --------------------------------------------------------------------
        // Replace YOUR_DIRECTORY with the absolute or relative path where Data.xlsx resides.
        String inputPath = "YOUR_DIRECTORY/Data.xlsx";
        Workbook workbook = new Workbook(inputPath);
        System.out.println("Workbook loaded successfully.");

        // --------------------------------------------------------------------
        // Step 2: Configure Grid.js rendering options
        // --------------------------------------------------------------------
        GridJsRenderOptions renderOptions = new GridJsRenderOptions();

        // Enable collaborative mode so multiple users can edit the table simultaneously.
        renderOptions.setCollaborativeMode(true);

        // Optional: customize the theme (default is "light")
        // renderOptions.setTheme(GridJsRenderOptions.Theme.DARK);

        // Optional: limit the number of rows per page for better performance on large files.
        // renderOptions.setPageSize(500);

        System.out.println("Render options configured (collaborative mode enabled).");

        // --------------------------------------------------------------------
        // Step 3: Save the workbook as an interactive Grid.js HTML page
        // --------------------------------------------------------------------
        // The output HTML will include all necessary CSS/JS to render the table in a browser.
        String outputPath = "YOUR_DIRECTORY/gridjs.html";
        workbook.save(outputPath, renderOptions);
        System.out.println("Export complete. HTML saved to: " + outputPath);
    }
}
```

### Explanation of the code

| Section | What it does | Why it matters |
|---------|--------------|----------------|
| **Load the workbook** | `new Workbook(inputPath)` reads the `.xlsx` file into memory. | This is the first step in any **Excel to HTML** conversion; the library parses formulas, styles, and data. |
| **Configure Grid.js rendering** | `GridJsRenderOptions` tells Aspose.Cells to generate **Grid.js**‑compatible markup. Enabling `setCollaborativeMode(true)` adds real‑time collaboration scripts. | Without these options you would get a static HTML table. Collaborative mode turns the page into a live editing surface, which is useful for dashboards shared among teams. |
| **Save as HTML** | `workbook.save(outputPath, renderOptions)` writes the interactive page. | This single call replaces dozens of lines of manual HTML generation and guarantees that the output mirrors the original Excel layout. |

## Step 3: Run the program and verify the result

1. Open a terminal and navigate to the project root.
2. Execute `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"`.
3. After the console prints “Export complete…”, open `gridjs.html` in a browser.

You should see an interactive table that:

* Allows column sorting by clicking the header.
* Supports pagination if you enabled `setPageSize`.
* Lets multiple users edit cells simultaneously when the page is served from a web server (collaborative mode).

**Expected output screenshot** (illustrative only):

![Interactive Grid.js table generated from Excel](/images/gridjs-screenshot.png){alt="Interactive Grid.js table generated from Excel"}

*If the screenshot does not load, simply open the generated HTML file to view the live table.*

## Customizing the HTML output

While the default settings already produce a clean, responsive table, you might want to tailor the appearance or behavior:

| Customization | Code snippet | Effect |
|---------------|--------------|--------|
| Change theme to dark | `renderOptions.setTheme(GridJsRenderOptions.Theme.DARK);` | Applies a dark color scheme that matches night‑mode websites. |
| Add custom CSS | `renderOptions.setCustomCss(".gridjs-table {font-size:14px;}");` | Lets you fine‑tune fonts, borders, or spacing. |
| Restrict columns | `renderOptions.setColumns(new int[]{0, 2, 4});` | Exports only the first, third, and fifth columns, useful for privacy. |
| Enable server‑side pagination | `renderOptions.setServerSidePaging(true);` | Delegates paging to the backend for massive datasets. |

> **Why these options are useful:** Real‑world projects often need to align the table’s look with an existing UI framework (e.g., Bootstrap) or limit data exposure for security reasons. The **Grid.js rendering** API gives you that control without extra JavaScript.

## Handling large workbooks and edge cases

When converting workbooks with thousands of rows, consider the following:

1. **Memory consumption** – Aspose.Cells streams data, but enabling `setPageSize` reduces the amount of HTML generated at once.
2. **Formula evaluation** – By default, formulas are calculated before export. If you want the raw formula text, call `workbook.calculateFormula()` **after** loading, then set `renderOptions.setShowFormulas(true)`.
3. **Images and charts** – Grid.js does not render embedded images or charts. If you need them, export the workbook to a static HTML page (`HtmlSaveOptions`) as a fallback.

## Full source code recap

For quick copy‑and‑paste, here is the entire program again without comments:

```java
package com.example.excelhtml;

import com.aspose.cells.*;

import java.io.IOException;

public class ExcelToHtmlExporter {
    public static void main(String[] args) throws IOException {
        String inputPath = "YOUR_DIRECTORY/Data.xlsx";
        Workbook workbook = new Workbook(inputPath);

        GridJsRenderOptions renderOptions = new GridJsRenderOptions();
        renderOptions.setCollaborativeMode(true);

        String outputPath = "YOUR_DIRECTORY/gridjs.html";
        workbook.save(outputPath, renderOptions);
    }
}
```

Save this as `ExcelToHtmlExporter.java`, adjust the `YOUR_DIRECTORY` placeholders, and run the Maven command shown earlier.

## Conclusion

You now know how to **export Excel to HTML** using Java, Aspose.Cells, and **Grid.js rendering** with **collaborative mode** enabled. The process boils down to loading the workbook, configuring rendering options, and saving the result as an interactive HTML page. From here you can explore further customizations—such as dark themes, server‑side paging, or selective column export—to fit your project’s exact needs.

**Next steps** you might try:

* Integrate the generated HTML into a Spring Boot web application.
* Use the `HtmlSaveOptions` class for a static export that includes images and charts.
* Combine the **interactive HTML table** with a WebSocket backend to persist edits back to the original Excel file.

Happy coding, and enjoy turning spreadsheets into web‑ready, collaborative experiences!


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Export Excel to HTML Preserving Border Styles Using Aspose.Cells for Java](/cells/english/java/workbook-operations/aspose-cells-java-export-excel-html-border-styles/)
- [Export Excel to HTML using IStreamProvider & Aspose.Cells for Java: A Comprehensive Guide](/cells/english/java/workbook-operations/export-excel-html-streamprovider-aspose-cells-java/)
- [How to Export Excel Data to HTML5 Using Aspose.Cells Java](/cells/english/java/import-export/aspose-cells-java-export-excel-html5/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}