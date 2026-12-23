---
category: general
date: 2026-12-20
description: Eksportuj Excel do HTML przy użyciu Javy i Grid.js, aby uzyskać interaktywną
  stronę internetową. Skorzystaj z tego przewodnika krok po kroku, zawierającego kompletny
  kod i wyjaśnienia.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to html
- Grid.js rendering
- collaborative mode
- Aspose.Cells
- interactive HTML table
language: pl
lastmod: 2026-12-20
og_description: Export Excel to HTML using Java and Grid.js. Learn how to create an
  interactive HTML table with collaborative mode in just a few steps.
og_image_alt: Screenshot of an Excel file rendered as an interactive Grid.js HTML
  table
og_title: Eksportuj Excel do HTML przy użyciu Grid.js w Javie – kompletny przewodnik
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
title: Jak wyeksportować Excel do HTML przy użyciu Grid.js w Javie
url: /pl/java/excel-import-export/how-to-export-excel-to-html-with-grid-js-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak wyeksportować Excel do HTML przy użyciu Grid.js w Javie

Jeśli potrzebujesz **wyeksportować Excel do HTML** dla gotowego do sieci, interaktywnego widoku, ten przewodnik pokaże Ci dokładnie, jak to zrobić w Javie. Korzystając z biblioteki Aspose.Cells wraz z opcjami renderowania Grid.js, możesz przekształcić standardowy skoroszyt `.xlsx` w w pełni funkcjonalną stronę HTML, która obsługuje sortowanie, stronicowanie i współpracę w czasie rzeczywistym.

Eksportowanie Excela do HTML jest powszechnym wymogiem, gdy chcesz udostępniać raporty, pulpity nawigacyjne lub tabele danych bez wymuszania instalacji Microsoft Excel u użytkowników. Poniższe rozwiązanie działa od razu, wymaga tylko jednej zależności Maven i generuje plik HTML, który można umieścić na dowolnym serwerze WWW.

W tym samouczku dowiesz się:

* Jak wczytać skoroszyt Excel z dysku.
* Jak skonfigurować **renderowanie Grid.js** i włączyć **tryb współpracy**.
* Jak zapisać skoroszyt jako **interaktywną tabelę HTML**.
* Wskazówek dotyczących dostosowywania wyjścia i obsługi dużych skoroszytów.

## Wymagania wstępne

Zanim rozpoczniesz, upewnij się, że masz:

* Zainstalowany JDK 17 lub nowszy.
* Maven 3.6+ do zarządzania zależnościami.
* Podstawową znajomość programowania w Javie.
* Plik Excel (`Data.xlsx`), który chcesz przekonwertować.

> **Pro tip:** Biblioteka Aspose.Cells for Java jest komercyjna, ale oferuje darmowy tryb ewaluacji, który dodaje znak wodny do wygenerowanego HTML. W środowisku produkcyjnym uzyskaj licencję, aby usunąć znak wodny.

## Krok 1: Dodaj zależność Aspose.Cells

Dodaj następujący wpis do swojego `pom.xml`. Spowoduje to pobranie API **Aspose.Cells**, które zawiera klasę `GridJsRenderOptions` używaną do **renderowania Grid.js**.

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

> **Dlaczego ten krok ma znaczenie:** Bez biblioteki nie masz dostępu do klasy `Workbook` ani opcji renderowania, które umożliwiają wyjście w postaci **interaktywnej tabeli HTML**.

## Krok 2: Utwórz klasę Java do wykonania konwersji

Poniżej znajduje się kompletny, gotowy do uruchomienia program Java o nazwie `ExcelToHtmlExporter`. Demonstracja obejmuje trzy‑etapowy proces **wyeksportowania Excela do HTML** przy użyciu Grid.js.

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

### Wyjaśnienie kodu

| Sekcja | Co robi | Dlaczego ma znaczenie |
|--------|----------|------------------------|
| **Wczytaj skoroszyt** | `new Workbook(inputPath)` odczytuje plik `.xlsx` do pamięci. | To pierwszy krok w każdej konwersji **Excel do HTML**; biblioteka analizuje formuły, style i dane. |
| **Skonfiguruj renderowanie Grid.js** | `GridJsRenderOptions` instruuje Aspose.Cells, aby wygenerował znacznik zgodny z **Grid.js**. Włączenie `setCollaborativeMode(true)` dodaje skrypty współpracy w czasie rzeczywistym. | Bez tych opcji otrzymasz statyczną tabelę HTML. Tryb współpracy zamienia stronę w interaktywną powierzchnię edycji, co jest przydatne w pulpitach współdzielonych w zespołach. |
| **Zapisz jako HTML** | `workbook.save(outputPath, renderOptions)` zapisuje interaktywną stronę. | To pojedyncze wywołanie zastępuje dziesiątki linii ręcznego generowania HTML i gwarantuje, że wyjście odzwierciedla oryginalny układ Excela. |

## Krok 3: Uruchom program i zweryfikuj wynik

1. Otwórz terminal i przejdź do katalogu głównego projektu.  
2. Wykonaj `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"`.  
3. Po wyświetleniu w konsoli komunikatu „Export complete…”, otwórz `gridjs.html` w przeglądarce.

Powinieneś zobaczyć interaktywną tabelę, która:

* Umożliwia sortowanie kolumn po kliknięciu nagłówka.  
* Obsługuje paginację, jeśli włączyłeś `setPageSize`.  
* Pozwala wielu użytkownikom jednocześnie edytować komórki, gdy strona jest serwowana z serwera WWW (tryb współpracy).

**Oczekiwany zrzut ekranu** (wyłącznie ilustracyjny):

![Interaktywna tabela Grid.js wygenerowana z Excela](/images/gridjs-screenshot.png){alt="Interaktywna tabela Grid.js wygenerowana z Excela"}

*Jeśli zrzut ekranu się nie załaduje, po prostu otwórz wygenerowany plik HTML, aby zobaczyć żywą tabelę.*

## Dostosowywanie wyjścia HTML

Choć domyślne ustawienia już tworzą czystą, responsywną tabelę, możesz chcieć dopasować wygląd lub zachowanie:

| Dostosowanie | Fragment kodu | Efekt |
|--------------|---------------|-------|
| Zmiana motywu na ciemny | `renderOptions.setTheme(GridJsRenderOptions.Theme.DARK);` | Nakłada ciemny schemat kolorów pasujący do stron w trybie nocnym. |
| Dodanie własnego CSS | `renderOptions.setCustomCss(".gridjs-table {font-size:14px;}");` | Pozwala precyzyjnie dostosować czcionki, obramowania lub odstępy. |
| Ograniczenie kolumn | `renderOptions.setColumns(new int[]{0, 2, 4});` | Eksportuje tylko pierwszą, trzecią i piątą kolumnę, przydatne ze względów prywatności. |
| Włączenie paginacji po stronie serwera | `renderOptions.setServerSidePaging(true);` | Przekazuje stronicowanie do backendu przy bardzo dużych zestawach danych. |

> **Dlaczego te opcje są przydatne:** Projekty w rzeczywistym świecie często muszą dopasować wygląd tabeli do istniejącego frameworka UI (np. Bootstrap) lub ograniczyć udostępnianie danych ze względów bezpieczeństwa. API **renderowania Grid.js** daje taką kontrolę bez dodatkowego JavaScriptu.

## Obsługa dużych skoroszytów i przypadków brzegowych

Podczas konwersji skoroszytów zawierających tysiące wierszy, rozważ następujące kwestie:

1. **Zużycie pamięci** – Aspose.Cells strumieniuje dane, ale włączenie `setPageSize` zmniejsza ilość generowanego jednocześnie HTML.  
2. **Ewaluacja formuł** – Domyślnie formuły są obliczane przed eksportem. Jeśli chcesz zachować surowy tekst formuły, wywołaj `workbook.calculateFormula()` **po** wczytaniu, a następnie ustaw `renderOptions.setShowFormulas(true)`.  
3. **Obrazy i wykresy** – Grid.js nie renderuje osadzonych obrazów ani wykresów. Jeśli są potrzebne, wyeksportuj skoroszyt do statycznej strony HTML (`HtmlSaveOptions`) jako rozwiązanie awaryjne.

## Pełny przegląd kodu źródłowego

Dla szybkiego kopiowania i wklejania, oto cały program ponownie, tym razem bez komentarzy:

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

Zapisz go jako `ExcelToHtmlExporter.java`, dostosuj miejsca `YOUR_DIRECTORY` i uruchom polecenie Maven podane wcześniej.

## Zakończenie

Teraz wiesz, jak **wyeksportować Excel do HTML** przy użyciu Javy, Aspose.Cells i **renderowania Grid.js** z włączonym **trybem współpracy**. Proces sprowadza się do wczytania skoroszytu, skonfigurowania opcji renderowania i zapisania wyniku jako interaktywnej strony HTML. Od tego momentu możesz eksplorować dalsze dostosowania — takie jak ciemne motywy, paginacja po stronie serwera czy selektywny eksport kolumn — aby idealnie dopasować rozwiązanie do potrzeb projektu.

**Kolejne kroki**, które możesz podjąć:

* Zintegruj wygenerowany HTML z aplikacją webową Spring Boot.  
* Skorzystaj z klasy `HtmlSaveOptions` do statycznego eksportu, który zawiera obrazy i wykresy.  
* Połącz **interaktywną tabelę HTML** z backendem WebSocket, aby zapisywać edycje z powrotem do oryginalnego pliku Excel.

Miłego kodowania i ciesz się przekształcaniem arkuszy kalkulacyjnych w gotowe do sieci, współpracujące doświadczenia!

## Co powinieneś nauczyć się dalej?

Poniższe samouczki obejmują tematy ściśle powiązane, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Export Excel to HTML Preserving Border Styles Using Aspose.Cells for Java](/cells/english/java/workbook-operations/aspose-cells-java-export-excel-html-border-styles/)
- [Export Excel to HTML using IStreamProvider & Aspose.Cells for Java: A Comprehensive Guide](/cells/english/java/workbook-operations/export-excel-html-streamprovider-aspose-cells-java/)
- [How to Export Excel Data to HTML5 Using Aspose.Cells Java](/cells/english/java/import-export/aspose-cells-java-export-excel-html5/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}