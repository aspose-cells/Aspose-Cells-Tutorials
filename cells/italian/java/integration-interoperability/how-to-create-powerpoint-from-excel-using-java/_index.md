---
category: general
date: 2027-01-01
description: Crea PowerPoint da Excel con Java. Converti Excel in PPTX, esporta Excel
  in PPTX e salva Excel come PowerPoint in pochi passaggi chiari.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create powerpoint from excel
- convert excel to pptx
- convert xlsx to pptx
- save excel as powerpoint
- export excel to pptx
language: it
lastmod: 2027-01-01
og_description: Crea PowerPoint da Excel usando Java. Questo tutorial mostra come
  convertire Excel in PPTX, esportare Excel in PPTX e salvare Excel come PowerPoint
  con Aspose.Cells.
og_image_alt: Screenshot of Java code that creates a PowerPoint file from an Excel
  workbook
og_title: Crea PowerPoint da Excel usando Java – guida passo‑passo
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: Create PowerPoint from Excel with Java. Convert Excel to PPTX, export
    Excel to PPTX, and save Excel as PowerPoint in a few clear steps.
  headline: How to create PowerPoint from Excel using Java
  type: TechArticle
- description: Create PowerPoint from Excel with Java. Convert Excel to PPTX, export
    Excel to PPTX, and save Excel as PowerPoint in a few clear steps.
  name: How to create PowerPoint from Excel using Java
  steps:
  - name: Expected output
    text: 'When you run the program, you should see:'
  - name: Converting a large workbook
    text: 'If the source Excel file contains many sheets or high‑resolution images,
      you may run into memory pressure. Consider enabling streaming mode:'
  - name: Preserving sheet order
    text: 'Aspose.Cells follows the original sheet order when creating slides. If
      you need a custom order, rearrange the sheets before saving:'
  - name: Converting only selected sheets
    text: 'You can limit the conversion to specific worksheets:'
  - name: Exporting to PDF instead of PPTX
    text: 'If you later decide to **convert xlsx to pptx** and then to PDF, you can
      reuse the same `PdfSaveOptions` but change the format:'
  - name: Next steps
    text: '* Explore **convert xlsx to pptx** with custom slide layouts by using `Worksheet.getPageSetup()`
      to control slide dimensions. * Combine this conversion with **Apache POI** if
      you need to manipulate Excel files before exporting. * Automate batch processing:
      loop over a directory of `.xlsx` files and '
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel
- PowerPoint
- File conversion
title: Come creare PowerPoint da Excel usando Java
url: /it/java/integration-interoperability/how-to-create-powerpoint-from-excel-using-java/
---

# Come creare PowerPoint da Excel usando Java

Se hai bisogno di **creare PowerPoint da Excel** in un'applicazione Java, questa guida ti fornisce una soluzione completa, pronta‑da‑eseguire. Vedrai come **convertire Excel in PPTX**, esportare i grafici e le tabelle della cartella di lavoro e salvare il risultato come una presentazione PowerPoint—tutto con la libreria Aspose.Cells per Java.

Il tutorial copre tutto ciò di cui hai bisogno: dipendenze richieste, un elenco completo di codice, spiegazioni sul perché ogni riga è importante e suggerimenti per gestire casi limite comuni, come cartelle di lavoro di grandi dimensioni o layout di fogli personalizzati. Alla fine, sarai in grado di integrare la conversione in qualsiasi progetto Java.

## Prerequisiti

* Java Development Kit 17 o versioni successive.  
* Maven 3.6+ (o Gradle, se preferisci).  
* Una licenza valida di Aspose.Cells per Java (la valutazione gratuita è sufficiente per i test).  
* Un file Excel (`.xlsx`) che contiene i dati o i grafici che desideri far apparire nel file PowerPoint.

> **Consiglio professionale:** Mantieni il file Excel nella stessa directory della cartella `resources` del tuo progetto per evitare errori legati ai percorsi.

## Aggiungi Aspose.Cells al tuo progetto

Se usi Maven, aggiungi la seguente dipendenza al tuo `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest version -->
</dependency>
```

Per Gradle, inserisci questa riga in `build.gradle`:

```gradle
implementation 'com.aspose:aspose-cells:24.9'
```

Queste coordinate importano la libreria **Aspose.Cells**, che fornisce le classi `Workbook`, `PdfSaveOptions` e `SaveFormat` utilizzate nel codice di conversione.

## Passo 1: Carica la cartella di lavoro che contiene i grafici

La prima operazione è aprire la cartella di lavoro Excel. `Workbook` legge l'intero file in memoria, consentendoti di accedere a fogli, grafici e formattazioni.

```java
import com.aspose.cells.Workbook;
import com.aspose.cells.SaveFormat;

public class ExcelToPowerPoint {
    public static void main(String[] args) throws Exception {
        // Load the workbook containing the charts and data
        Workbook workbook = new Workbook("src/main/resources/charts.xlsx");
```

*Perché è importante:* Caricare la cartella di lavoro valida il formato del file e prepara tutti gli oggetti interni. Se il file è mancante o corrotto, Aspose.Cells genera una chiara `FileNotFoundException` o `CellsException`, che puoi catturare per fornire un messaggio di errore più comprensibile all'utente.

## Passo 2: Configura le opzioni di salvataggio per l'esportazione in PowerPoint

Aspose.Cells utilizza `PdfSaveOptions` per controllare come il contenuto di Excel viene tradotto quando il formato di destinazione è PowerPoint (`.pptx`). Abilitare le **caselle di testo modificabili** garantisce che le forme di testo nel PPTX risultante possano essere modificate direttamente in PowerPoint.

```java
        // Create save options specific to PPTX conversion
        com.aspose.cells.PdfSaveOptions saveOptions = new com.aspose.cells.PdfSaveOptions();
        // Export shapes as editable text boxes so users can modify them later
        saveOptions.setExportEditableTextBoxes(true);
```

*Perché è importante:* Per impostazione predefinita, le forme vengono renderizzate come immagini statiche, impedendo agli utenti finali di modificare titoli o etichette. Impostare `setExportEditableTextBoxes(true)` conserva il testo originale come riquadri di testo PowerPoint, rendendo la conversione **save excel as powerpoint** davvero utile per la modifica successiva.

## Passo 3: Salva la cartella di lavoro come file PowerPoint

Ora chiedi ad Aspose.Cells di scrivere la cartella di lavoro come file `.pptx`. Il metodo `save` accetta il percorso di output e la costante `SaveFormat.PPTX`.

```java
        // Save the workbook as a PowerPoint presentation
        workbook.save("output/presentation.pptx", SaveFormat.PPTX, saveOptions);
        System.out.println("PowerPoint file created successfully.");
    }
}
```

*Perché è importante:* La chiamata `save` esegue il lavoro pesante: ogni foglio di lavoro viene trasformato in una diapositiva, i grafici diventano oggetti grafico PowerPoint e le tabelle diventano tabelle PowerPoint modificabili. Il metodo rispetta le opzioni impostate nel passo precedente, così il file risultante è completamente modificabile.

## Esempio completo e eseguibile

Unendo i tre passaggi ottieni una classe Java autonoma che puoi compilare ed eseguire subito:

```java
import com.aspose.cells.Workbook;
import com.aspose.cells.SaveFormat;
import com.aspose.cells.PdfSaveOptions;

public class ExcelToPowerPoint {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook containing the charts
        Workbook workbook = new Workbook("src/main/resources/charts.xlsx");

        // 2️⃣ Configure export options to keep text editable
        PdfSaveOptions saveOptions = new PdfSaveOptions();
        saveOptions.setExportEditableTextBoxes(true);   // makes shapes editable in PPTX

        // 3️⃣ Convert Excel to PPTX and write the file
        workbook.save("output/presentation.pptx", SaveFormat.PPTX, saveOptions);

        System.out.println("PowerPoint file created successfully at output/presentation.pptx");
    }
}
```

### Output previsto

Quando esegui il programma, dovresti vedere:

```
PowerPoint file created successfully at output/presentation.pptx
```

Apri `output/presentation.pptx` in Microsoft PowerPoint. Ogni foglio di lavoro appare come una diapositiva separata, i grafici sono pienamente funzionali e qualsiasi casella di testo può essere modificata direttamente.

## Gestione di variazioni comuni e casi limite

### Conversione di una cartella di lavoro grande

Se il file Excel di origine contiene molti fogli o immagini ad alta risoluzione, potresti incontrare problemi di memoria. Considera di abilitare la modalità streaming:

```java
PdfSaveOptions saveOptions = new PdfSaveOptions();
saveOptions.setExportEditableTextBoxes(true);
saveOptions.setUseMemoryCache(true); // reduces heap usage
```

### Conservare l'ordine dei fogli

Aspose.Cells segue l'ordine originale dei fogli quando crea le diapositive. Se ti serve un ordine personalizzato, riordina i fogli prima di salvare:

```java
workbook.getWorksheets().moveTo(2, 0); // move sheet at index 2 to the first position
```

### Convertire solo i fogli selezionati

Puoi limitare la conversione a fogli di lavoro specifici:

```java
saveOptions.setSheetIndex(0); // export only the first sheet as a slide
```

### Esportare in PDF invece di PPTX

Se in seguito decidi di **convertire xlsx in pptx** e poi in PDF, puoi riutilizzare lo stesso `PdfSaveOptions` ma cambiare il formato:

```java
workbook.save("output/presentation.pdf", SaveFormat.PDF, saveOptions);
```

## Best practice e risoluzione dei problemi

| Situation                              | Recommended action |
|----------------------------------------|--------------------|
| `java.lang.OutOfMemoryError`           | Abilita `setUseMemoryCache(true)` e aumenta il flag JVM `-Xmx`. |
| Text boxes appear as images            | Verifica che `setExportEditableTextBoxes(true)` sia impostato prima di `save`. |
| Slides are missing charts              | Assicurati che i grafici non siano nascosti nel file Excel; Aspose.Cells ignora gli oggetti nascosti. |
| License exception                      | Applica una licenza valida di Aspose.Cells con `License license = new License(); license.setLicense("Aspose.Cells.lic");` prima di caricare la cartella di lavoro. |

## Conclusione

Ora sai come **creare PowerPoint da Excel** usando Java e Aspose.Cells. Il tutorial ti ha mostrato come **convertire Excel in PPTX**, **esportare Excel in PPTX** e **salvare Excel come PowerPoint** preservando il testo modificabile. Regolando `PdfSaveOptions` e gestendo le considerazioni sulla memoria, puoi adattare questa soluzione a una vasta gamma di scenari reali.

### Prossimi passi

* Esplora **convert xlsx to pptx** con layout di diapositiva personalizzati usando `Worksheet.getPageSetup()` per controllare le dimensioni della diapositiva.  
* Combina questa conversione con **Apache POI** se devi manipolare i file Excel prima dell'esportazione.  
* Automatizza l'elaborazione batch: itera su una directory di file `.xlsx` e genera un PowerPoint per ciascuno.

Sentiti libero di sperimentare con diversi tipi di grafico, stili di tabella e transizioni di diapositiva. Lo stesso schema funziona per altri formati di documento, così puoi estenderlo per generare PDF, immagini o persino report HTML dai dati Excel. Buon coding!

## Cosa dovresti imparare dopo?

I tutorial seguenti trattano argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Crea PowerPoint da Excel – Guida Java completa](/cells/english/java/integration-interoperability/create-powerpoint-from-excel-full-java-guide/)
- [Come esportare un foglio Excel in PowerPoint con Aspose.Cells in Java](/cells/english/java/excel-import-export/how-to-export-excel-sheet-to-powerpoint-with-aspose-cells-in/)
- [Come esportare una forma da Excel a PowerPoint usando Java](/cells/english/java/integration-interoperability/how-to-export-shape-from-excel-to-powerpoint-using-java/)