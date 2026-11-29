---
category: general
date: 2026-11-28
description: Come esportare txt da Excel con Aspose.Cells. Impara a impostare le cifre
  significative, mantenere le cifre significative e salvare la cartella di lavoro
  come txt in pochi passaggi.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export txt
- set significant digits
- keep significant digits
- export excel to txt
- save workbook as txt
language: it
lastmod: 2026-11-28
og_description: Come esportare txt da Excel usando Aspose.Cells. Questa guida ti mostra
  come impostare le cifre significative, mantenere le cifre significative e salvare
  la cartella di lavoro come txt in modo efficiente.
og_image_alt: Screenshot of Java code that demonstrates how to export txt from Excel
  while preserving significant digits
og_title: Come esportare file txt da Excel con Java – guida completa passo passo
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
title: Come esportare txt da Excel usando Java e Aspose.Cells
url: /it/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come esportare txt da Excel usando Java e Aspose.Cells

Se hai bisogno di **come esportare txt** da una cartella di lavoro Excel, questa guida fornisce una soluzione completa. Vedrai come impostare le cifre significative, mantenere le cifre significative e infine salvare la cartella di lavoro come txt con poche righe di codice Java.

Esportare dati in file di testo semplice è una necessità comune per pipeline di dati, sistemi legacy o reportistica semplice. L'esempio qui sotto utilizza la libreria Aspose.Cells per Java, che offre un controllo fine sulla conversione in TXT. Alla fine di questo tutorial avrai un programma eseguibile che crea un file Excel, formatta i valori numerici con un numero specifico di cifre significative e scrive il risultato in un file TXT.

## Prerequisiti

* Java Development Kit 17 (o successivo) installato.
* Maven o Gradle per gestire le dipendenze.
* Una licenza attiva di Aspose.Cells per Java (una prova gratuita è sufficiente per la valutazione).
* Familiarità di base con la sintassi Java e la struttura di un progetto Maven.

## Passo 1: Configurare il progetto Maven

Crea un nuovo progetto Maven o aggiungi la dipendenza Aspose.Cells a uno esistente.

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

Aggiungere la dipendenza scarica la libreria e i relativi JAR transitivi, così puoi usare l'API senza gestire manualmente i JAR.

## Passo 2: Creare una cartella di lavoro e scrivere un piccolo valore numerico

Il primo blocco di codice crea un nuovo oggetto `Workbook`, accede al foglio di lavoro predefinito e inserisce un numero molto piccolo nella cella **A1**. Questo valore dimostrerà come l'opzione **set significant digits** influisce sull'output.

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

Il metodo `putValue` memorizza il numero a doppia precisione grezzo. A questo punto la cartella di lavoro risiede solo in memoria.

## Passo 3: Configurare le opzioni di salvataggio TXT per mantenere le cifre significative

Aspose.Cells fornisce la classe `TxtSaveOptions`, che consente di controllare come i numeri vengono scritti in un file di testo semplice. Il metodo `setSignificantDigitsCount` indica all'esportatore di **mantenere le cifre significative** invece di usare un formato decimale fisso.

```java
        // Configure TXT save options
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        // Retain 5 significant digits when exporting
        txtOptions.setSignificantDigitsCount(5); // keep significant digits
```

Impostare il conteggio a `5` significa che l'output conterrà le prime cinque cifre non zero del valore originale, indipendentemente dalla sua magnitudine. Questo è il fulcro del requisito **esportare excel in txt** quando la precisione è importante.

## Passo 4: Salvare la cartella di lavoro come txt usando le opzioni configurate

Ora invochi il metodo `save`, passando il percorso file desiderato e l'istanza `TxtSaveOptions`. Questo passaggio completa l'operazione **salvare la cartella di lavoro come txt**.

```java
        // Save the workbook as a TXT file
        String outputPath = "output/SigDigits.txt";
        workbook.save(outputPath, txtOptions);
    }
}
```

L'esecuzione del programma produce un file chiamato `SigDigits.txt` nella cartella `output`. Il file contiene una singola riga:

```
0.00012346
```

Nota che il numero è arrotondato a cinque cifre significative (`12346`), corrispondente alla configurazione del **passo 3**. Se cambi `setSignificantDigitsCount` a `3`, il file conterrà `0.000123`.

## Esempio completo funzionante

Di seguito il file sorgente Java completo, pronto per essere compilato ed eseguito. Non è richiesto altro codice.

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

### Output previsto

Dopo l'esecuzione, apri `output/SigDigits.txt`. Dovresti vedere:

```
0.00012346
```

Il file contiene il valore numerico formattato con esattamente cinque cifre significative, dimostrando che la funzionalità **set significant digits** funziona come previsto.

## Perché usare le cifre significative invece dei decimali fissi?

* **Data integrity** – Alcuni dataset scientifici o finanziari richiedono la stessa precisione relativa su molti ordini di grandezza. I decimali fissi possono troncare informazioni importanti o aggiungere zeri superflui.
* **Compatibility** – I sistemi legacy che consumano testo semplice spesso si aspettano numeri in notazione scientifica o con una precisione specifica. Controllare le cifre significative ti permette di soddisfare queste aspettative senza post‑processing.
* **Readability** – Quando presenti dati agli utenti finali, meno cifre ma significative migliorano la chiarezza.

## Varianti comuni e casi limite

### Esportare un intervallo intero

Se hai bisogno di **esportare excel in txt** per un intervallo specifico anziché per l'intero foglio, imposta la proprietà `setRange` su `TxtSaveOptions`.

```java
txtOptions.setRange("A1:B10"); // only export cells A1 through B10
```

### Usare un delimitatore personalizzato

Per impostazione predefinita Aspose.Cells separa le colonne con un carattere di tabulazione. Per cambiare il delimitatore (ad es., in una virgola), usa:

```java
txtOptions.setSeparator(',');
```

### Gestire celle vuote

Le celle vuote vengono scritte come stringhe vuote. Se preferisci un segnaposto come `NULL`, configura:

```java
txtOptions.setEmptyCellString("NULL");
```

### Cartelle di lavoro di grandi dimensioni

Quando lavori con fogli che contengono milioni di righe, abilita lo streaming per ridurre il consumo di memoria:

```java
txtOptions.setEnableMemoryOptimization(true);
```

## Suggerimenti professionali

* **Reuse the same `TxtSaveOptions`** object for multiple saves if the formatting rules stay constant. This avoids repeated object creation.
* **Validate the output** by reading the generated TXT file back into a `BufferedReader` and checking the number of digits. Automated tests help guarantee that the **keep significant digits** setting never regresses.
* **License placement** – Put your Aspose.Cells license file (`Aspose.Total.lic`) in the classpath root. Call `License license = new License(); license.setLicense("Aspose.Total.lic");` before creating the workbook to avoid evaluation watermarks.

## Conclusione

Ora sai **come esportare txt** da una cartella di lavoro Excel usando Java e Aspose.Cells, come **impostare le cifre significative**, come **mantenere le cifre significative** nel file esportato e come **salvare la cartella di lavoro come txt** con pieno controllo sul formato di output. Questo approccio funziona sia per esempi a cella singola sia per grandi insiemi di dati, e ti offre la flessibilità di adattare il processo di esportazione a una varietà di sistemi downstream.

Successivamente, esplora argomenti correlati come **esportare excel in csv**, **convertire Excel in JSON con Aspose.Cells**, o **applicare formati numerici personalizzati prima dell'esportazione**. Ognuno di questi si basa sulla stessa superficie API e può ulteriormente semplificare i tuoi flussi di lavoro di scambio dati.

Sentiti libero di sperimentare con diversi conteggi di cifre, delimitatori e selezioni di intervalli per soddisfare i requisiti esatti del tuo progetto. Buon coding!

## Cosa dovresti imparare dopo?

I tutorial seguenti coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Salvare Excel come txt – Guida completa C# per esportare numeri con cifre significative](/cells/english/net/converting-excel-files-to-other-formats/save-excel-as-txt-complete-c-guide-to-export-numbers-with-si/)
- [Come esportare Excel in TXT con cifre significative limitate usando Java](/cells/english/java/excel-import-export/how-to-export-excel-to-txt-with-limited-significant-digits-u/)
- [Impostare separatore di cella personalizzato – Esportare tabella Excel in TXT](/cells/english/java/excel-import-export/set-custom-cell-separator-export-excel-table-to-txt/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}