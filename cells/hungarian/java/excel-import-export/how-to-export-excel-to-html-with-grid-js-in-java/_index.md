---
category: general
date: 2026-12-20
description: Exportálja az Excelt HTML-re Java és a Grid.js használatával egy interaktív
  weboldalhoz. Kövesse ezt a lépésről‑lépésre útmutatót a teljes kóddal és magyarázatokkal.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to html
- Grid.js rendering
- collaborative mode
- Aspose.Cells
- interactive HTML table
language: hu
lastmod: 2026-12-20
og_description: Exportálja az Excelt HTML-be Java és Grid.js használatával. Tanulja
  meg, hogyan hozhat létre interaktív HTML táblázatot együttműködő móddal néhány lépésben.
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
url: /hu/java/excel-import-export/how-to-export-excel-to-html-with-grid-js-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan exportáljunk Excel-t HTML-re Grid.js használatával Java-ban

Ha **Excel-t HTML-re** kell exportálni egy web‑kész, interaktív megjelenítéshez, ez az útmutató pontosan megmutatja, hogyan teheted ezt Java-val. Az Aspose.Cells könyvtár és a Grid.js renderelési beállítások használatával egy szabványos `.xlsx` munkafüzetet teljesen funkcionális HTML oldalra alakíthatsz, amely támogatja a rendezést, az oldalakra bontást és az együttműködő szerkesztést.

Az Excel HTML-re exportálása gyakori igény, ha jelentéseket, műszerfalakat vagy adat táblázatokat szeretnél megosztani anélkül, hogy a felhasználókat a Microsoft Excel telepítésére kényszerítenéd. Az alábbi megoldás azonnal működik, csak egy Maven függőséget igényel, és egy olyan HTML fájlt hoz létre, amely bármely webszerverre feltölthető.

Ebben a tutorialban megtanulod:

* Hogyan tölts be egy Excel munkafüzetet a lemezről.
* Hogyan konfiguráld a **Grid.js renderelést** és engedélyezd a **collaborative mode**‑t.
* Hogyan mentsd el a munkafüzetet **interaktív HTML táblázatként**.
* Tippek a kimenet testreszabásához és nagy munkafüzetek kezeléséhez.

## Előfeltételek

Mielőtt elkezdenéd, győződj meg róla, hogy rendelkezel:

* JDK 17 vagy újabb verzióval.
* Maven 3.6+ verzióval a függőségkezeléshez.
* Alapvető Java programozási ismeretekkel.
* Egy Excel fájllal (`Data.xlsx`), amelyet konvertálni szeretnél.

> **Pro tipp:** Az Aspose.Cells for Java könyvtár kereskedelmi termék, de ingyenes értékelő módot kínál, amely vízjelet helyez a generált HTML-re. Éles környezetben licencet kell beszerezni a vízjel eltávolításához.

## 1. lépés: Add the Aspose.Cells függőség

Add a következő bejegyzést a `pom.xml` fájlodhoz. Ez hozza be a **Aspose.Cells** API-t, amely tartalmazza a `GridJsRenderOptions` osztályt, amely a **Grid.js renderelés**‑hez szükséges.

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

> **Miért fontos ez a lépés:** A könyvtár nélkül nem férsz hozzá a `Workbook` osztályhoz vagy a renderelési beállításokhoz, amelyek lehetővé teszik a **interaktív HTML táblázat** kimenetet.

## 2. lépés: Hozzon létre egy Java osztályt a konverzió végrehajtásához

Az alábbiakban egy teljes, futtatható Java program látható `ExcelToHtmlExporter` néven. Bemutatja a háromlépéses folyamatot a **Excel HTML-re exportálásához** Grid.js használatával.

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

### A kód magyarázata

| Section | What it does | Why it matters |
|---------|--------------|----------------|
| **Load the workbook** | `new Workbook(inputPath)` reads the `.xlsx` file into memory. | This is the first step in any **Excel to HTML** conversion; the library parses formulas, styles, and data. |
| **Configure Grid.js rendering** | `GridJsRenderOptions` tells Aspose.Cells to generate **Grid.js**‑compatible markup. Enabling `setCollaborativeMode(true)` adds real‑time collaboration scripts. | Without these options you would get a static HTML table. Collaborative mode turns the page into a live editing surface, which is useful for dashboards shared among teams. |
| **Save as HTML** | `workbook.save(outputPath, renderOptions)` writes the interactive page. | This single call replaces dozens of lines of manual HTML generation and guarantees that the output mirrors the original Excel layout. |

## 3. lépés: Futtassa a programot és ellenőrizze az eredményt

1. Nyiss egy terminált, és navigálj a projekt gyökérkönyvtárába.  
2. Futtasd a `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"` parancsot.  
3. Miután a konzol kiírja a “Export complete…” üzenetet, nyisd meg a `gridjs.html` fájlt egy böngészőben.

Egy interaktív táblázatot kell látnod, amely:

* Lehetővé teszi az oszlopok rendezését a fejlécre kattintva.  
* Támogatja az oldalakra bontást, ha engedélyezted a `setPageSize` beállítást.  
* Több felhasználó számára egyszerre engedélyezi a cellák szerkesztését, ha az oldal webszerverről szolgál ki (collaborative mode).

**Várható kimenet képernyőképe** (csak illusztráció):

![Interaktív Grid.js táblázat, amely Excelből lett generálva](/images/gridjs-screenshot.png){alt="Interaktív Grid.js táblázat, amely Excelből lett generálva"}

*Ha a képernyőkép nem tölt be, egyszerűen nyisd meg a generált HTML fájlt a live táblázat megtekintéséhez.*

## A HTML kimenet testreszabása

Miközben az alapértelmezett beállítások már tiszta, reszponzív táblázatot eredményeznek, előfordulhat, hogy a megjelenést vagy a viselkedést szeretnéd finomhangolni:

| Customization | Code snippet | Effect |
|---------------|--------------|--------|
| Change theme to dark | `renderOptions.setTheme(GridJsRenderOptions.Theme.DARK);` | Applies a dark color scheme that matches night‑mode websites. |
| Add custom CSS | `renderOptions.setCustomCss(".gridjs-table {font-size:14px;}");` | Lets you fine‑tune fonts, borders, or spacing. |
| Restrict columns | `renderOptions.setColumns(new int[]{0, 2, 4});` | Exports only the first, third, and fifth columns, useful for privacy. |
| Enable server‑side pagination | `renderOptions.setServerSidePaging(true);` | Delegates paging to the backend for massive datasets. |

> **Miért hasznosak ezek a beállítások:** A valós projektek gyakran igénylik, hogy a táblázat kinézete illeszkedjen egy meglévő UI keretrendszerhez (pl. Bootstrap), vagy adatvédelmi okokból korlátozni kell a megjelenített adatokat. A **Grid.js renderelés** API lehetővé teszi ezt a kontrollt extra JavaScript nélkül.

## Nagy munkafüzetek és szélsőséges esetek kezelése

Amikor több ezer soros munkafüzeteket konvertálsz, vedd figyelembe a következőket:

1. **Memory consumption** – Aspose.Cells streams data, but enabling `setPageSize` reduces the amount of HTML generated at once.  
2. **Formula evaluation** – By default, formulas are calculated before export. If you want the raw formula text, call `workbook.calculateFormula()` **after** loading, then set `renderOptions.setShowFormulas(true)`.  
3. **Images and charts** – Grid.js does not render embedded images or charts. If you need them, export the workbook to a static HTML page (`HtmlSaveOptions`) as a fallback.

## Teljes forráskód összefoglaló

Gyors másoláshoz és beillesztéshez itt van a teljes program újra, megjegyzések nélkül:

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

Mentsd el `ExcelToHtmlExporter.java` néven, állítsd be a `YOUR_DIRECTORY` helyőrzőket, és futtasd a korábban bemutatott Maven parancsot.

## Következtetés

Most már tudod, hogyan **exportálj Excel-t HTML-re** Java, Aspose.Cells és **Grid.js renderelés** használatával, a **collaborative mode** engedélyezésével. A folyamat lényegében a munkafüzet betöltése, a renderelési beállítások konfigurálása és az eredmény interaktív HTML oldalként való mentése. Innen tovább testreszabhatod – például sötét témákkal, szerver‑oldali oldalakra bontással vagy szelektív oszlopexporttal – hogy pontosan illeszkedjen a projekted igényeihez.

**Következő lépések**, amelyeket kipróbálhatsz:

* Integráld a generált HTML-t egy Spring Boot webalkalmazásba.  
* Használd a `HtmlSaveOptions` osztályt egy statikus exporthoz, amely tartalmazza a képeket és diagramokat.  
* Kombináld az **interaktív HTML táblázatot** egy WebSocket háttérrel, hogy a szerkesztéseket visszaírja az eredeti Excel fájlba.

Boldog kódolást, és élvezd a táblázatok web‑kész, együttműködő élménnyé alakítását!

## Mit érdemes még megtanulni?

Az alábbi tutorialok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás tartalmaz teljes, működő kódrészleteket lépésről‑lépésre magyarázatokkal, hogy segítsenek elsajátítani további API funkciókat és alternatív megvalósítási megközelítéseket a saját projektjeidben.

- [Export Excel to HTML Preserving Border Styles Using Aspose.Cells for Java](/cells/english/java/workbook-operations/aspose-cells-java-export-excel-html-border-styles/)
- [Export Excel to HTML using IStreamProvider & Aspose.Cells for Java: A Comprehensive Guide](/cells/english/java/workbook-operations/export-excel-html-streamprovider-aspose-cells-java/)
- [How to Export Excel Data to HTML5 Using Aspose.Cells Java](/cells/english/java/import-export/aspose-cells-java-export-excel-html5/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}