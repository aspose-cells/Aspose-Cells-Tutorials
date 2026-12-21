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
language: sv
lastmod: 2026-12-20
og_description: Exportera Excel till HTML med Java och Grid.js. Lär dig hur du skapar
  en interaktiv HTML-tabell med samarbetsläge på bara några steg.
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
title: Hur man exporterar Excel till HTML med Grid.js i Java
url: /sv/java/excel-import-export/how-to-export-excel-to-html-with-grid-js-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur du exporterar Excel till HTML med Grid.js i Java

Om du behöver **exportera Excel till HTML** för en webb‑klar, interaktiv vy, visar den här guiden exakt hur du gör det med Java. Genom att använda Aspose.Cells‑biblioteket tillsammans med Grid.js‑renderingsalternativ kan du omvandla en standard `.xlsx`‑arbetsbok till en fullt funktionell HTML‑sida som stödjer sortering, paginering och samarbetsredigering.

Att exportera Excel till HTML är ett vanligt krav när du vill dela rapporter, instrumentpaneler eller datatabeller utan att tvinga användare att installera Microsoft Excel. Lösningen nedan fungerar direkt, kräver endast ett enda Maven‑beroende och producerar en HTML‑fil som kan placeras på vilken webbserver som helst.

I den här handledningen kommer du att lära dig:

* Hur du laddar en Excel‑arbetsbok från disk.
* Hur du konfigurerar **Grid.js rendering** och aktiverar **collaborative mode**.
* Hur du sparar arbetsboken som en **interaktiv HTML‑tabell**.
* Tips för att anpassa utdata och hantera stora arbetsböcker.

## Förutsättningar

Innan du börjar, se till att du har:

* JDK 17 eller nyare installerat.
* Maven 3.6+ för beroendehantering.
* Grundläggande förståelse för Java‑programmering.
* En Excel‑fil (`Data.xlsx`) som du vill konvertera.

> **Proffstips:** Aspose.Cells för Java‑biblioteket är kommersiellt, men det erbjuder ett gratis utvärderingsläge som lägger till ett vattenmärke i den genererade HTML‑koden. För produktionsbruk, skaffa en licens för att ta bort vattenmärket.

## Steg 1: Lägg till Aspose.Cells‑beroendet

Lägg till följande post i din `pom.xml`. Detta hämtar **Aspose.Cells**‑API:et, som inkluderar klassen `GridJsRenderOptions` som används för **Grid.js rendering**.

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

> **Varför detta steg är viktigt:** Utan biblioteket kan du inte komma åt `Workbook`‑klassen eller renderingsalternativen som möjliggör **interaktiv HTML‑tabell**‑utdata.

## Steg 2: Skapa en Java‑klass för att utföra konverteringen

Nedan är ett komplett, körbart Java‑program med namnet `ExcelToHtmlExporter`. Det demonstrerar den trestegsprocess som behövs för att **exportera Excel till HTML** med hjälp av Grid.js.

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

### Förklaring av koden

| Avsnitt | Vad den gör | Varför det är viktigt |
|---------|--------------|------------------------|
| **Ladda arbetsboken** | `new Workbook(inputPath)` läser in `.xlsx`‑filen i minnet. | Detta är det första steget i alla **Excel till HTML**‑konverteringar; biblioteket parsar formler, stilar och data. |
| **Konfigurera Grid.js rendering** | `GridJsRenderOptions` instruerar Aspose.Cells att generera **Grid.js**‑kompatibel markup. Att aktivera `setCollaborativeMode(true)` lägger till real‑tids‑samarbetsskript. | Utan dessa alternativ får du en statisk HTML‑tabell. Samarbetsläget gör sidan till en live‑redigeringsyta, vilket är användbart för instrumentpaneler som delas mellan team. |
| **Spara som HTML** | `workbook.save(outputPath, renderOptions)` skriver den interaktiva sidan. | Detta enkla anrop ersätter dussintals rader med manuell HTML‑generering och garanterar att utdata speglar den ursprungliga Excel‑layouten. |

## Steg 3: Kör programmet och verifiera resultatet

1. Öppna en terminal och navigera till projektets rot.
2. Kör `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"`.
3. När konsolen skriver ut “Export complete…”, öppna `gridjs.html` i en webbläsare.

Du bör se en interaktiv tabell som:

* Tillåter kolumnsortering genom att klicka på rubriken.
* Stöder paginering om du har aktiverat `setPageSize`.
* Låter flera användare redigera celler samtidigt när sidan levereras från en webbserver (collaborative mode).

**Förväntad utskriftsbild** (endast illustrativ):

![Interaktiv Grid.js‑tabell genererad från Excel](/images/gridjs-screenshot.png){alt="Interaktiv Grid.js‑tabell genererad från Excel"}

*Om skärmbilden inte laddas, öppna helt enkelt den genererade HTML‑filen för att se den levande tabellen.*

## Anpassa HTML‑utdata

Även om standardinställningarna redan ger en ren, responsiv tabell, kan du vilja anpassa utseendet eller beteendet:

| Anpassning | Kodsnutt | Effekt |
|------------|----------|--------|
| Byt tema till mörkt | `renderOptions.setTheme(GridJsRenderOptions.Theme.DARK);` | Tillämpar ett mörkt färgschema som matchar webbplatser i nattläge. |
| Lägg till anpassad CSS | `renderOptions.setCustomCss(".gridjs-table {font-size:14px;}");` | Gör att du kan finjustera teckensnitt, ramar eller avstånd. |
| Begränsa kolumner | `renderOptions.setColumns(new int[]{0, 2, 4});` | Exporterar endast den första, tredje och femte kolumnen, användbart för sekretess. |
| Aktivera server‑sidig paginering | `renderOptions.setServerSidePaging(true);` | Delegerar paginering till backend för enorma dataset. |

> **Varför dessa alternativ är användbara:** Verkliga projekt behöver ofta anpassa tabellens utseende till ett befintligt UI‑ramverk (t.ex. Bootstrap) eller begränsa datatillgång av säkerhetsskäl. **Grid.js rendering**‑API:et ger dig den kontrollen utan extra JavaScript.

## Hantera stora arbetsböcker och kantfall

När du konverterar arbetsböcker med tusentals rader, överväg följande:

1. **Minnesanvändning** – Aspose.Cells strömmar data, men att aktivera `setPageSize` minskar mängden HTML som genereras på en gång.
2. **Formelutvärdering** – Som standard beräknas formler innan export. Om du vill ha den råa formeltexten, anropa `workbook.calculateFormula()` **efter** inläsning, och sätt sedan `renderOptions.setShowFormulas(true)`.
3. **Bilder och diagram** – Grid.js renderar inte inbäddade bilder eller diagram. Om du behöver dem, exportera arbetsboken till en statisk HTML‑sida (`HtmlSaveOptions`) som en reservlösning.

## Fullständig källkodssammanfattning

För snabb kopiering och inklistring, här är hela programmet igen utan kommentarer:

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

Spara detta som `ExcelToHtmlExporter.java`, justera `YOUR_DIRECTORY`‑platshållarna, och kör Maven‑kommandot som visades tidigare.

## Slutsats

Du vet nu hur du **exporterar Excel till HTML** med Java, Aspose.Cells och **Grid.js rendering** med **collaborative mode** aktiverat. Processen reduceras till att ladda arbetsboken, konfigurera renderingsalternativ och spara resultatet som en interaktiv HTML‑sida. Härifrån kan du utforska ytterligare anpassningar — som mörka teman, server‑sidig paginering eller selektiv kolumnexport — för att passa ditt projekts exakta behov.

**Nästa steg** du kan prova:

* Integrera den genererade HTML‑koden i en Spring Boot‑webbapplikation.
* Använd klassen `HtmlSaveOptions` för en statisk export som inkluderar bilder och diagram.
* Kombinera den **interaktiva HTML‑tabellen** med en WebSocket‑backend för att spara redigeringar tillbaka till den ursprungliga Excel‑filen.

Lycka till med kodningen, och njut av att förvandla kalkylblad till webbklara, samarbetsinriktade upplevelser!

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Exportera Excel till HTML med bevarade kantstilar med Aspose.Cells för Java](/cells/english/java/workbook-operations/aspose-cells-java-export-excel-html-border-styles/)
- [Exportera Excel till HTML med IStreamProvider & Aspose.Cells för Java: En omfattande guide](/cells/english/java/workbook-operations/export-excel-html-streamprovider-aspose-cells-java/)
- [Hur du exporterar Excel‑data till HTML5 med Aspose.Cells Java](/cells/english/java/import-export/aspose-cells-java-export-excel-html5/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}