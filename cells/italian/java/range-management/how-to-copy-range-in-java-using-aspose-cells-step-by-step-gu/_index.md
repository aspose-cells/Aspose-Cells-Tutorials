---
category: general
date: 2026-12-28
description: Come copiare un intervallo in Java con Aspose.Cells. Impara a esportare
  celle selezionate, copiare celle Excel e duplicare i dati del foglio di lavoro tra
  cartelle di lavoro.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy range
- export selected cells
- copy excel cells
- copy range between workbooks
- duplicate worksheet data
language: it
lastmod: 2026-12-28
og_description: Come copiare un intervallo in Java con Aspose.Cells. Questa guida
  ti mostra come esportare celle selezionate, copiare celle Excel e duplicare i dati
  del foglio di lavoro tra cartelle di lavoro.
og_image_alt: Screenshot of Java code that copies a range of cells between Excel workbooks
og_title: Come copiare un intervallo in Java – tutorial completo di Aspose.Cells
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
title: Come copiare un intervallo in Java usando Aspose.Cells – guida passo passo
url: /it/java/range-management/how-to-copy-range-in-java-using-aspose-cells-step-by-step-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come copiare un intervallo in Java usando Aspose.Cells – guida passo‑passo

Se hai bisogno di **come copiare un intervallo** in un'applicazione Java, questo tutorial fornisce una soluzione pronta all'uso. Vedrai come esportare celle selezionate da una cartella di lavoro, copiare celle Excel in un altro file e mantenere intatti formule e formattazione.

L'esempio funziona con Aspose.Cells per Java 23.12, l'ultima versione stabile. Non sono necessarie librerie di terze parti aggiuntive e il codice viene eseguito su qualsiasi runtime Java 11+.

## Prerequisiti

* Java 11 o versioni successive installato.
* Maven 3.6+ (o un altro strumento di build) per gestire le dipendenze.
* Un IDE come IntelliJ IDEA o Eclipse – qualsiasi editor in grado di compilare codice Java funziona.

Aggiungi la dipendenza Aspose.Cells al tuo `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.12</version>
    <classifier>jdk17</classifier> <!-- use jdk11 if you run on Java 11 -->
</dependency>
```

> **Consiglio:** Se preferisci Gradle, la voce equivalente è `implementation "com.aspose:aspose-cells:23.12"`.

## Come copiare un intervallo in Java (passaggi fondamentali)

Il processo consiste in tre fasi logiche:

1. Carica la cartella di lavoro di origine.
2. Definisci e copia l'intervallo desiderato.
3. Salva la cartella di lavoro di destinazione.

Ogni fase è racchiusa nel proprio metodo, così puoi riutilizzare la logica in progetti più grandi.

### Passo 1: Carica la cartella di lavoro di origine

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    private static Workbook loadSource(String path) throws Exception {
        // Loads the source Excel file from the given file system location.
        return new Workbook(path);
    }
}
```

*Perché è importante*: Caricare la cartella di lavoro crea una rappresentazione in memoria di tutti i fogli di lavoro, stili e formule. Aspose.Cells analizza il file una sola volta, quindi le operazioni successive sono rapide.

### Passo 2: Definisci l'intervallo da cui vuoi esportare le celle selezionate

```java
private static Range getSourceRange(Workbook source, String address) {
    // Access the first worksheet (index 0) – adjust if you need a different sheet.
    Worksheet sheet = source.getWorksheets().get(0);
    // Create a Range object that covers the address you specify.
    return sheet.getCells().createRange(address);
}
```

Puoi passare qualsiasi indirizzo in stile A1, ad esempio `"A1:G20"` o `"B2:D5"`. Il metodo funziona per **copiare celle Excel** che contengono formule, regioni unite o tabelle pivot, preservando le strutture dati sottostanti.

### Passo 3: Copia l'intervallo in una nuova cartella di lavoro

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

Il metodo `copyRange` copia **dati del foglio di lavoro duplicati** includendo valori delle celle, formule, formattazione e commenti. Se l'intervallo di origine contiene una tabella pivot, anche la cache della pivot viene trasferita, consentendo alla cartella di lavoro di destinazione di ricalcolare correttamente.

### Passo 4: Salva la cartella di lavoro di destinazione

```java
private static void saveDestination(Workbook dest, String outPath) throws Exception {
    // Saves the workbook in XLSX format. You can change the format by using a different extension.
    dest.save(outPath);
}
```

### Esempio completo funzionante

Mettendo insieme i pezzi si ottiene un programma conciso che dimostra **copiare intervalli tra cartelle di lavoro**:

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

**Output previsto**

Eseguendo il programma stampa:

```
Range copied successfully to YOUR_DIRECTORY/copied.xlsx
```

Il file `copied.xlsx` ora contiene un foglio di lavoro chiamato **Copy** con i dati, la formattazione e le formule esatti presenti nel blocco originale `"A1:G20"` di `source.xlsx`.

## Gestione di variazioni comuni e casi limite

### Copia di celle unite

Le celle unite fanno parte dei metadati dell'intervallo. La chiamata `copyRange` riproduce automaticamente le informazioni di unione. Se in seguito è necessario separarle, chiama `destSheet.getCells().unmerge()` sull'area pertinente.

### Preservare la formattazione condizionale

Le regole di formattazione condizionale associate all'intervallo di origine viaggiano con l'operazione di copia. Non è necessario alcun codice aggiuntivo, ma tieni presente che le regole che fanno riferimento a intervalli esterni potrebbero richiedere aggiustamenti dopo la copia.

### Lavorare con file di grandi dimensioni

Quando copi intervalli da cartelle di lavoro più grandi di 100 MB, considera l'abilitazione del **caricamento ottimizzato per la memoria**:

```java
LoadOptions opts = new LoadOptions(LoadOptions.XLSX);
opts.setMemorySetting(LoadOptions.MemorySetting.MEMORY_PREFERENCE);
Workbook largeWorkbook = new Workbook("bigfile.xlsx", opts);
```

### Copia tra diversi formati di file

Aspose.Cells supporta XLS, XLSX, CSV e ODS. Lo stesso codice funziona; basta cambiare le estensioni dei file nella chiamata `save`. Per l'output CSV, usa `dest.save("out.csv", SaveFormat.CSV);`.

## Domande frequenti

**D: Posso copiare un intervallo che si estende su più fogli di lavoro?**  
R: `copyRange` funziona su un singolo foglio alla volta. Per copiare tra fogli, ripeti il processo per ogni foglio e regola l'indirizzo di destinazione di conseguenza.

**D: E se la cartella di lavoro di destinazione contiene già dei dati?**  
R: Il metodo `copyRange` sovrascrive qualsiasi cella esistente nell'area di destinazione. Se è necessario preservare i dati esistenti, scegli un indirizzo di destinazione che non si sovrapponga a celle popolate.

**D: Questo approccio mantiene gli oggetti grafico collegati alle celle copiate?**  
R: I grafici non vengono copiati da `copyRange`. Per duplicare i grafici, devi copiare l'intero foglio di lavoro (`sourceWorksheet.copy(destinationWorksheet)`) o ricreare il grafico programmaticamente.

## Riepilogo

Ora sai **come copiare un intervallo** in Java con Aspose.Cells, come **esportare celle selezionate**, come **copiare celle Excel** preservando formule e formattazione, e come **duplicare i dati del foglio di lavoro** tra cartelle di lavoro. L'esempio completo e eseguibile può essere inserito in qualsiasi progetto Java.

## Prossimi passi

* Esplora **copiare intervalli tra cartelle di lavoro** per fogli interi usando `sourceWorksheet.copy(destinationWorksheet)`.
* Prova a esportare l'intervallo copiato in CSV o PDF con `SaveFormat.CSV` o `SaveFormat.PDF`.
* Integra questa logica in un servizio web che accetta un file Excel caricato e restituisce una cartella di lavoro filtrata.

Sentiti libero di sperimentare con diversi indirizzi di intervallo, formati di cartelle di lavoro e strategie di gestione degli errori. Se incontri uno scenario non coperto qui, il riferimento API di Aspose.Cells fornisce indicazioni dettagliate per opzioni di copia avanzate. Buon coding!

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Come copiare celle tra cartelle di lavoro Excel in Java](/cells/english/java/workbook-operations/how-to-copy-cells-between-excel-workbooks-in-java/)
- [Crea nuovo foglio di lavoro e copia intervallo Excel con Aspose.Cells](/cells/english/java/range-management/create-new-worksheet-and-copy-excel-range-with-aspose-cells/)
- [Come esportare intervallo Excel come immagine in Java con Aspose.Cells](/cells/english/java/images-shapes/how-to-export-excel-range-as-image-in-java-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}