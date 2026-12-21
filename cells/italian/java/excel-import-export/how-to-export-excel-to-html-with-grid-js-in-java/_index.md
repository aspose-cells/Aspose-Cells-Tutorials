---
category: general
date: 2026-12-20
description: Esporta Excel in HTML usando Java e Grid.js per una pagina web interattiva.
  Segui questa guida passo‑passo con codice completo e spiegazioni.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to html
- Grid.js rendering
- collaborative mode
- Aspose.Cells
- interactive HTML table
language: it
lastmod: 2026-12-20
og_description: Esporta Excel in HTML usando Java e Grid.js. Scopri come creare una
  tabella HTML interattiva con modalità collaborativa in pochi passaggi.
og_image_alt: Screenshot of an Excel file rendered as an interactive Grid.js HTML
  table
og_title: Esporta Excel in HTML con Grid.js in Java – guida completa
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
url: /it/java/excel-import-export/how-to-export-excel-to-html-with-grid-js-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come esportare Excel in HTML con Grid.js in Java

Se hai bisogno di **esportare Excel in HTML** per una visualizzazione web‑ready e interattiva, questa guida ti mostra esattamente come farlo con Java. Utilizzando la libreria Aspose.Cells insieme alle opzioni di rendering di Grid.js, puoi trasformare una cartella di lavoro `.xlsx` standard in una pagina HTML completamente funzionale che supporta ordinamento, paginazione e modifica collaborativa.

Esportare Excel in HTML è una necessità comune quando vuoi condividere report, dashboard o tabelle di dati senza costringere gli utenti a installare Microsoft Excel. La soluzione qui sotto funziona subito, richiede solo una singola dipendenza Maven e produce un file HTML che può essere inserito in qualsiasi server web.

In questo tutorial imparerai:

* Come caricare una cartella di lavoro Excel dal disco.
* Come configurare **il rendering Grid.js** e abilitare la **modalità collaborativa**.
* Come salvare la cartella di lavoro come una **tabella HTML interattiva**.
* Suggerimenti per personalizzare l'output e gestire cartelle di lavoro di grandi dimensioni.

## Prerequisiti

* JDK 17 o versioni successive installato.
* Maven 3.6+ per la gestione delle dipendenze.
* Una conoscenza di base della programmazione Java.
* Un file Excel (`Data.xlsx`) che desideri convertire.

> **Pro tip:** La libreria Aspose.Cells per Java è commerciale, ma offre una modalità di valutazione gratuita che aggiunge una filigrana all'HTML generato. Per l'uso in produzione, ottieni una licenza per rimuovere la filigrana.

## Passo 1: Aggiungi la dipendenza Aspose.Cells

Aggiungi la seguente voce al tuo `pom.xml`. Questo introduce l'API **Aspose.Cells**, che include la classe `GridJsRenderOptions` utilizzata per il **rendering Grid.js**.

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

> **Perché questo passo è importante:** Senza la libreria non puoi accedere alla classe `Workbook` né alle opzioni di rendering che abilitano l'output della **tabella HTML interattiva**.

## Passo 2: Crea una classe Java per eseguire la conversione

Di seguito trovi un programma Java completo e eseguibile chiamato `ExcelToHtmlExporter`. Dimostra il processo in tre passaggi per **esportare Excel in HTML** usando Grid.js.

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

### Spiegazione del codice

| Sezione | Cosa fa | Perché è importante |
|---------|---------|---------------------|
| **Carica la cartella di lavoro** | `new Workbook(inputPath)` legge il file `.xlsx` in memoria. | Questo è il primo passo in qualsiasi conversione **Excel to HTML**; la libreria analizza formule, stili e dati. |
| **Configura il rendering Grid.js** | `GridJsRenderOptions` indica ad Aspose.Cells di generare markup compatibile con **Grid.js**. Abilitare `setCollaborativeMode(true)` aggiunge script di collaborazione in tempo reale. | Senza queste opzioni otterresti una tabella HTML statica. La modalità collaborativa trasforma la pagina in una superficie di modifica live, utile per dashboard condivise tra team. |
| **Salva come HTML** | `workbook.save(outputPath, renderOptions)` scrive la pagina interattiva. | Questa singola chiamata sostituisce decine di righe di generazione manuale di HTML e garantisce che l'output rispecchi il layout originale di Excel. |

## Passo 3: Esegui il programma e verifica il risultato

1. Apri un terminale e naviga nella radice del progetto.  
2. Esegui `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"`.  
3. Dopo che la console stampa “Export complete…”, apri `gridjs.html` in un browser.

Dovresti vedere una tabella interattiva che:

* Consente l'ordinamento delle colonne facendo clic sull'intestazione.  
* Supporta la paginazione se hai abilitato `setPageSize`.  
* Permette a più utenti di modificare le celle simultaneamente quando la pagina è servita da un server web (modalità collaborativa).

**Screenshot dell'output previsto** (solo a scopo illustrativo):

![Tabella interattiva Grid.js generata da Excel](/images/gridjs-screenshot.png){alt="Tabella interattiva Grid.js generata da Excel"}

*Se lo screenshot non viene caricato, apri semplicemente il file HTML generato per visualizzare la tabella live.*

## Personalizzare l'output HTML

Mentre le impostazioni predefinite producono già una tabella pulita e responsiva, potresti voler adattare l'aspetto o il comportamento:

| Personalizzazione | Frammento di codice | Effetto |
|-------------------|---------------------|--------|
| Cambia tema in scuro | `renderOptions.setTheme(GridJsRenderOptions.Theme.DARK);` | Applica uno schema di colori scuro che si abbina ai siti in modalità notte. |
| Aggiungi CSS personalizzato | `renderOptions.setCustomCss(".gridjs-table {font-size:14px;}");` | Ti consente di affinare font, bordi o spaziature. |
| Limita le colonne | `renderOptions.setColumns(new int[]{0, 2, 4});` | Esporta solo la prima, terza e quinta colonna, utile per motivi di privacy. |
| Abilita paginazione lato server | `renderOptions.setServerSidePaging(true);` | Delega la paginazione al backend per dataset molto grandi. |

> **Perché queste opzioni sono utili:** I progetti reali spesso devono allineare l'aspetto della tabella a un framework UI esistente (ad es. Bootstrap) o limitare l'esposizione dei dati per motivi di sicurezza. L'API **Grid.js rendering** ti dà questo controllo senza JavaScript aggiuntivo.

## Gestire cartelle di lavoro grandi e casi limite

Quando converti cartelle di lavoro con migliaia di righe, considera quanto segue:

1. **Consumo di memoria** – Aspose.Cells trasmette i dati in streaming, ma abilitare `setPageSize` riduce la quantità di HTML generata in una singola volta.  
2. **Valutazione delle formule** – Per impostazione predefinita, le formule vengono calcolate prima dell'esportazione. Se vuoi il testo grezzo della formula, chiama `workbook.calculateFormula()` **dopo** il caricamento, poi imposta `renderOptions.setShowFormulas(true)`.  
3. **Immagini e grafici** – Grid.js non rende immagini o grafici incorporati. Se ti servono, esporta la cartella di lavoro in una pagina HTML statica (`HtmlSaveOptions`) come fallback.

## Riepilogo completo del codice sorgente

Per un rapido copia‑incolla, ecco nuovamente l'intero programma senza commenti:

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

Salva questo file come `ExcelToHtmlExporter.java`, modifica i segnaposto `YOUR_DIRECTORY` e esegui il comando Maven mostrato in precedenza.

## Conclusione

Ora sai come **esportare Excel in HTML** usando Java, Aspose.Cells e **il rendering Grid.js** con **modalità collaborativa** abilitata. Il processo si riduce a caricare la cartella di lavoro, configurare le opzioni di rendering e salvare il risultato come pagina HTML interattiva. Da qui puoi esplorare ulteriori personalizzazioni — come temi scuri, paginazione lato server o esportazione selettiva delle colonne — per soddisfare esattamente le esigenze del tuo progetto.

**Prossimi passi** che potresti provare:

* Integrare l'HTML generato in un'applicazione web Spring Boot.  
* Utilizzare la classe `HtmlSaveOptions` per un'esportazione statica che includa immagini e grafici.  
* Combinare la **tabella HTML interattiva** con un backend WebSocket per persistere le modifiche nel file Excel originale.

Buon coding e divertiti a trasformare i fogli di calcolo in esperienze web‑ready e collaborative!

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Esporta Excel in HTML preservando gli stili dei bordi usando Aspose.Cells per Java](/cells/english/java/workbook-operations/aspose-cells-java-export-excel-html-border-styles/)
- [Esporta Excel in HTML usando IStreamProvider e Aspose.Cells per Java: Guida completa](/cells/english/java/workbook-operations/export-excel-html-streamprovider-aspose-cells-java/)
- [Come esportare i dati di Excel in HTML5 usando Aspose.Cells Java](/cells/english/java/import-export/aspose-cells-java-export-excel-html5/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}