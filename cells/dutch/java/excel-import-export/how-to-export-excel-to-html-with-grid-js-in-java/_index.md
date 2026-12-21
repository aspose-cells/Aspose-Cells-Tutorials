---
category: general
date: 2026-12-20
description: Exporteer Excel naar HTML met Java en Grid.js voor een interactieve webpagina.
  Volg deze stapsgewijze handleiding met volledige code en uitleg.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to html
- Grid.js rendering
- collaborative mode
- Aspose.Cells
- interactive HTML table
language: nl
lastmod: 2026-12-20
og_description: Exporteer Excel naar HTML met Java en Grid.js. Leer hoe je in slechts
  een paar stappen een interactieve HTML‑tabel met samenwerkingsmodus maakt.
og_image_alt: Screenshot of an Excel file rendered as an interactive Grid.js HTML
  table
og_title: Excel exporteren naar HTML met Grid.js in Java – volledige gids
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
title: Hoe Excel naar HTML exporteren met Grid.js in Java
url: /nl/java/excel-import-export/how-to-export-excel-to-html-with-grid-js-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe Excel naar HTML exporteren met Grid.js in Java

Als je **Excel naar HTML wilt exporteren** voor een web‑klare, interactieve weergave, laat deze gids je precies zien hoe je dat doet met Java. Met de Aspose.Cells‑bibliotheek in combinatie met Grid.js‑renderopties kun je een standaard `.xlsx`‑werkmap omzetten naar een volledig functionele HTML‑pagina die sorteren, pagineren en collaboratieve bewerking ondersteunt.

Excel naar HTML exporteren is een veelvoorkomende behoefte wanneer je rapporten, dashboards of datatabellen wilt delen zonder dat gebruikers Microsoft Excel hoeven te installeren. De onderstaande oplossing werkt direct, vereist slechts één Maven‑dependency en produceert een HTML‑bestand dat je in elke webserver kunt plaatsen.

In deze tutorial leer je:

* Hoe je een Excel‑werkmap van schijf laadt.
* Hoe je **Grid.js‑rendering** configureert en **collaboratieve modus** inschakelt.
* Hoe je de werkmap opslaat als een **interactieve HTML‑tabel**.
* Tips voor het aanpassen van de output en het verwerken van grote werkmappen.

## Vereisten

Voordat je begint, zorg dat je het volgende hebt:

* JDK 17 of nieuwer geïnstalleerd.
* Maven 3.6+ voor dependency‑beheer.
* Een basisbegrip van Java‑programmeren.
* Een Excel‑bestand (`Data.xlsx`) dat je wilt converteren.

> **Pro tip:** De Aspose.Cells for Java‑bibliotheek is commercieel, maar biedt een gratis evaluatiemodus die een watermerk toevoegt aan de gegenereerde HTML. Voor productiegebruik moet je een licentie aanschaffen om het watermerk te verwijderen.

## Stap 1: Voeg de Aspose.Cells‑dependency toe

Voeg de volgende entry toe aan je `pom.xml`. Hiermee haal je de **Aspose.Cells**‑API binnen, die de `GridJsRenderOptions`‑klasse bevat die wordt gebruikt voor **Grid.js‑rendering**.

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

> **Waarom deze stap belangrijk is:** Zonder de bibliotheek kun je de `Workbook`‑klasse of de renderopties die de **interactieve HTML‑tabel** mogelijk maken, niet gebruiken.

## Stap 2: Maak een Java‑klasse om de conversie uit te voeren

Hieronder staat een volledig, uitvoerbaar Java‑programma genaamd `ExcelToHtmlExporter`. Het demonstreert het drie‑stappen‑proces om **Excel naar HTML te exporteren** met Grid.js.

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

### Uitleg van de code

| Sectie | Wat het doet | Waarom het belangrijk is |
|--------|--------------|--------------------------|
| **Werkmap laden** | `new Workbook(inputPath)` leest het `.xlsx`‑bestand in het geheugen. | Dit is de eerste stap in elke **Excel‑naar‑HTML**‑conversie; de bibliotheek parseert formules, stijlen en data. |
| **Grid.js‑rendering configureren** | `GridJsRenderOptions` vertelt Aspose.Cells om **Grid.js**‑compatibele markup te genereren. Het inschakelen van `setCollaborativeMode(true)` voegt realtime‑collaboratiescripts toe. | Zonder deze opties krijg je een statische HTML‑tabel. Collaboratieve modus maakt van de pagina een live bewerkingsoppervlak, wat handig is voor dashboards die door teams worden gedeeld. |
| **Opslaan als HTML** | `workbook.save(outputPath, renderOptions)` schrijft de interactieve pagina weg. | Deze enkele aanroep vervangt tientallen regels handmatige HTML‑generatie en garandeert dat de output overeenkomt met de oorspronkelijke Excel‑lay-out. |

## Stap 3: Voer het programma uit en controleer het resultaat

1. Open een terminal en navigeer naar de project‑root.
2. Voer `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"` uit.
3. Nadat de console “Export complete…” heeft weergegeven, open je `gridjs.html` in een browser.

Je zou een interactieve tabel moeten zien die:

* Kolomsortering mogelijk maakt door op de header te klikken.
* Paginering ondersteunt als je `setPageSize` hebt ingeschakeld.
* Meerdere gebruikers tegelijkertijd cellen laat bewerken wanneer de pagina vanaf een webserver wordt bediend (collaboratieve modus).

**Verwachte output‑screenshot** (enkel illustratief):

![Interactieve Grid.js-tabel gegenereerd vanuit Excel](/images/gridjs-screenshot.png){alt="Interactieve Grid.js-tabel gegenereerd vanuit Excel"}

*Als de screenshot niet laadt, open dan simpelweg het gegenereerde HTML‑bestand om de live tabel te bekijken.*

## De HTML‑output aanpassen

Hoewel de standaardinstellingen al een nette, responsieve tabel opleveren, wil je misschien het uiterlijk of gedrag afstemmen:

| Aanpassing | Code‑fragment | Effect |
|------------|---------------|--------|
| Thema wijzigen naar donker | `renderOptions.setTheme(GridJsRenderOptions.Theme.DARK);` | Past een donker kleurenpalet toe dat past bij nacht‑mode websites. |
| Aangepaste CSS toevoegen | `renderOptions.setCustomCss(".gridjs-table {font-size:14px;}");` | Hiermee kun je lettergroottes, randen of marges fijn afstellen. |
| Kolommen beperken | `renderOptions.setColumns(new int[]{0, 2, 4});` | Exporteert alleen de eerste, derde en vijfde kolom, handig voor privacy. |
| Server‑side paginering inschakelen | `renderOptions.setServerSidePaging(true);` | Deelt paginering uit aan de backend voor enorme datasets. |

> **Waarom deze opties nuttig zijn:** Real‑world projecten moeten vaak de uitstraling van de tabel afstemmen op een bestaand UI‑framework (bijv. Bootstrap) of de datablootstelling beperken om veiligheidsredenen. De **Grid.js‑rendering**‑API geeft je die controle zonder extra JavaScript.

## Grote werkmappen en randgevallen verwerken

Bij het converteren van werkmappen met duizenden rijen, houd rekening met het volgende:

1. **Geheugengebruik** – Aspose.Cells streamt data, maar het inschakelen van `setPageSize` vermindert de hoeveelheid HTML die in één keer wordt gegenereerd.
2. **Formule‑evaluatie** – Standaard worden formules berekend vóór export. Als je de ruwe formule‑tekst wilt, roep dan `workbook.calculateFormula()` **na** het laden aan en zet `renderOptions.setShowFormulas(true)`.
3. **Afbeeldingen en grafieken** – Grid.js rendert geen ingesloten afbeeldingen of grafieken. Als je die nodig hebt, exporteer de werkmap dan naar een statische HTML‑pagina (`HtmlSaveOptions`) als fallback.

## Volledige broncode‑overzicht

Voor snel copy‑and‑paste, hier nogmaals het volledige programma zonder commentaar:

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

Sla dit op als `ExcelToHtmlExporter.java`, pas de `YOUR_DIRECTORY`‑plaatsvervangers aan, en voer de eerder genoemde Maven‑opdracht uit.

## Conclusie

Je weet nu hoe je **Excel naar HTML kunt exporteren** met Java, Aspose.Cells en **Grid.js‑rendering** met ingeschakelde **collaboratieve modus**. Het proces bestaat uit het laden van de werkmap, het configureren van renderopties en het opslaan van het resultaat als een interactieve HTML‑pagina. Vanaf hier kun je verdere aanpassingen verkennen — zoals donkere thema’s, server‑side paginering of selectieve kolom‑export — om precies aan de behoeften van je project te voldoen.

**Volgende stappen** die je kunt proberen:

* De gegenereerde HTML integreren in een Spring Boot‑webapplicatie.
* De `HtmlSaveOptions`‑klasse gebruiken voor een statische export die afbeeldingen en grafieken bevat.
* De **interactieve HTML‑tabel** combineren met een WebSocket‑backend om bewerkingen terug te schrijven naar het originele Excel‑bestand.

Happy coding, en veel plezier met het omzetten van spreadsheets naar web‑klare, collaboratieve ervaringen!


## Wat moet je hierna leren?


De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat complete werkende code‑voorbeelden met stap‑voor‑stap uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Export Excel to HTML Preserving Border Styles Using Aspose.Cells for Java](/cells/english/java/workbook-operations/aspose-cells-java-export-excel-html-border-styles/)
- [Export Excel to HTML using IStreamProvider & Aspose.Cells for Java: A Comprehensive Guide](/cells/english/java/workbook-operations/export-excel-html-streamprovider-aspose-cells-java/)
- [How to Export Excel Data to HTML5 Using Aspose.Cells Java](/cells/english/java/import-export/aspose-cells-java-export-excel-html5/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}