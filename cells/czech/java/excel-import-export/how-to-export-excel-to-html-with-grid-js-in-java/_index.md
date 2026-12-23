---
category: general
date: 2026-12-20
description: Exportujte Excel do HTML pomocí Javy a Grid.js pro interaktivní webovou
  stránku. Postupujte podle tohoto krok‑za‑krokem průvodce s kompletním kódem a vysvětleními.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to html
- Grid.js rendering
- collaborative mode
- Aspose.Cells
- interactive HTML table
language: cs
lastmod: 2026-12-20
og_description: Exportujte Excel do HTML pomocí Javy a Grid.js. Naučte se, jak vytvořit
  interaktivní HTML tabulku s kolaborativním režimem během několika kroků.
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
title: Jak exportovat Excel do HTML pomocí Grid.js v Javě
url: /cs/java/excel-import-export/how-to-export-excel-to-html-with-grid-js-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak exportovat Excel do HTML pomocí Grid.js v Javě

Pokud potřebujete **exportovat Excel do HTML** pro web‑připravený, interaktivní pohled, tento návod vám přesně ukáže, jak to provést v Javě. Pomocí knihovny Aspose.Cells spolu s možnostmi renderování Grid.js můžete převést standardní sešit `.xlsx` na plně funkční HTML stránku, která podporuje řazení, stránkování a kolaborativní úpravy.

Exportování Excelu do HTML je běžná potřeba, když chcete sdílet zprávy, dashboardy nebo datové tabulky, aniž byste nutili uživatele instalovat Microsoft Excel. Níže uvedené řešení funguje ihned, vyžaduje pouze jedinou Maven závislost a vytváří HTML soubor, který lze nasadit na libovolný webový server.

V tomto tutoriálu se naučíte:

* Jak načíst Excel sešit z disku.
* Jak nakonfigurovat **renderování Grid.js** a povolit **kolaborativní režim**.
* Jak uložit sešit jako **interaktivní HTML tabulku**.
* Tipy pro přizpůsobení výstupu a práci s velkými sešity.

## Požadavky

Než začnete, ujistěte se, že máte:

* Nainstalovaný JDK 17 nebo novější.
* Maven 3.6+ pro správu závislostí.
* Základní znalost programování v Javě.
* Excel soubor (`Data.xlsx`), který chcete převést.

> **Tip:** Knihovna Aspose.Cells pro Java je komerční, ale poskytuje bezplatný evaluační režim, který přidává vodoznak do vygenerovaného HTML. Pro produkční použití si pořiďte licenci k odstranění vodoznaku.

## Krok 1: Přidejte závislost Aspose.Cells

Přidejte následující položku do vašeho `pom.xml`. Tím se načte API **Aspose.Cells**, které obsahuje třídu `GridJsRenderOptions` používanou pro **renderování Grid.js**.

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

> **Proč je tento krok důležitý:** Bez knihovny nemáte přístup ke třídě `Workbook` ani k možnostem renderování, které umožňují výstup **interaktivní HTML tabulky**.

## Krok 2: Vytvořte Java třídu pro provedení konverze

Níže je kompletní, spustitelný Java program s názvem `ExcelToHtmlExporter`. Ukazuje tříkrokový proces **exportu Excelu do HTML** pomocí Grid.js.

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

### Vysvětlení kódu

| Sekce | Co dělá | Proč je důležité |
|-------|---------|------------------|
| **Načtení sešitu** | `new Workbook(inputPath)` načte soubor `.xlsx` do paměti. | Toto je první krok v každé **konverzi Excel do HTML**; knihovna parsuje vzorce, styly a data. |
| **Konfigurace renderování Grid.js** | `GridJsRenderOptions` říká Aspose.Cells, aby generoval markup kompatibilní s **Grid.js**. Povolení `setCollaborativeMode(true)` přidá skripty pro spolupráci v reálném čase. | Bez těchto možností byste získali statickou HTML tabulku. Kolaborativní režim promění stránku na živý editační povrch, což je užitečné pro dashboardy sdílené mezi týmy. |
| **Uložení jako HTML** | `workbook.save(outputPath, renderOptions)` zapíše interaktivní stránku. | Toto jediné volání nahrazuje desítky řádků ručního generování HTML a zajišťuje, že výstup odpovídá původnímu rozložení Excelu. |

## Krok 3: Spusťte program a ověřte výsledek

1. Otevřete terminál a přejděte do kořenového adresáře projektu.  
2. Spusťte `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"`.  
3. Po vytištění zprávy “Export complete…” v konzoli otevřete `gridjs.html` v prohlížeči.

Měli byste vidět interaktivní tabulku, která:

* Umožňuje řazení sloupců kliknutím na záhlaví.  
* Podporuje stránkování, pokud jste povolili `setPageSize`.  
* Umožňuje více uživatelům současně upravovat buňky, když je stránka nasazena na webovém serveru (kolaborativní režim).

**Očekávaný snímek výstupu** (ilustrační pouze):

![Interaktivní tabulka Grid.js vygenerovaná z Excelu](/images/gridjs-screenshot.png){alt="Interaktivní tabulka Grid.js vygenerovaná z Excelu"}

*Pokud se snímek nenačte, jednoduše otevřete vygenerovaný HTML soubor a zobrazte živou tabulku.*

## Přizpůsobení HTML výstupu

Zatímco výchozí nastavení již vytváří čistou, responzivní tabulku, možná budete chtít upravit vzhled nebo chování:

| Přizpůsobení | Ukázka kódu | Efekt |
|--------------|-------------|-------|
| Změna motivu na tmavý | `renderOptions.setTheme(GridJsRenderOptions.Theme.DARK);` | Použije tmavé barevné schéma, které odpovídá webům v režimu noc. |
| Přidání vlastního CSS | `renderOptions.setCustomCss(".gridjs-table {font-size:14px;}");` | Umožňuje jemně doladit písma, okraje nebo mezery. |
| Omezení sloupců | `renderOptions.setColumns(new int[]{0, 2, 4});` | Exportuje pouze první, třetí a pátý sloupec, užitečné pro soukromí. |
| Povolení stránkování na serveru | `renderOptions.setServerSidePaging(true);` | Přenáší stránkování na backend pro obrovské datové sady. |

> **Proč jsou tyto možnosti užitečné:** Reálné projekty často potřebují sladit vzhled tabulky s existujícím UI frameworkem (např. Bootstrap) nebo omezit vystavení dat z bezpečnostních důvodů. API **renderování Grid.js** vám poskytuje tuto kontrolu bez extra JavaScriptu.

## Práce s velkými sešity a okrajovými případy

Při konverzi sešitů s tisíci řádky zvažte následující:

1. **Spotřeba paměti** – Aspose.Cells streamuje data, ale povolení `setPageSize` snižuje množství HTML generovaného najednou.  
2. **Vyhodnocování vzorců** – Ve výchozím nastavení jsou vzorce vypočítány před exportem. Pokud chcete surový text vzorce, zavolejte `workbook.calculateFormula()` **po** načtení a poté nastavte `renderOptions.setShowFormulas(true)`.  
3. **Obrázky a grafy** – Grid.js nerenderuje vložené obrázky ani grafy. Pokud je potřebujete, exportujte sešit do statické HTML stránky (`HtmlSaveOptions`) jako záložní řešení.

## Kompletní přehled zdrojového kódu

Pro rychlé kopírování a vložení je zde celý program znovu bez komentářů:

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

Uložte tento soubor jako `ExcelToHtmlExporter.java`, upravte zástupné řetězce `YOUR_DIRECTORY` a spusťte Maven příkaz uvedený výše.

## Závěr

Nyní víte, jak **exportovat Excel do HTML** pomocí Javy, Aspose.Cells a **renderování Grid.js** s povoleným **kolaborativním režimem**. Proces se zjednoduší na načtení sešitu, konfiguraci možností renderování a uložení výsledku jako interaktivní HTML stránky. Odtud můžete dále zkoumat přizpůsobení – například tmavé motivy, stránkování na serveru nebo selektivní export sloupců – aby vyhovovaly přesným potřebám vašeho projektu.

**Další kroky**, které můžete vyzkoušet:

* Integrovat vygenerované HTML do Spring Boot webové aplikace.  
* Použít třídu `HtmlSaveOptions` pro statický export, který zahrnuje obrázky a grafy.  
* Kombinovat **interaktivní HTML tabulku** s WebSocket backendem pro uložení úprav zpět do původního Excel souboru.

Šťastné programování a užijte si převod tabulek do web‑připravených, kolaborativních zážitků!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto návodu. Každý zdroj obsahuje kompletní funkční příklady kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Exportovat Excel do HTML se zachováním stylů ohraničení pomocí Aspose.Cells pro Java](/cells/english/java/workbook-operations/aspose-cells-java-export-excel-html-border-styles/)
- [Exportovat Excel do HTML pomocí IStreamProvider a Aspose.Cells pro Java: Komplexní průvodce](/cells/english/java/workbook-operations/export-excel-html-streamprovider-aspose-cells-java/)
- [Jak exportovat data z Excelu do HTML5 pomocí Aspose.Cells Java](/cells/english/java/import-export/aspose-cells-java-export-excel-html5/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}