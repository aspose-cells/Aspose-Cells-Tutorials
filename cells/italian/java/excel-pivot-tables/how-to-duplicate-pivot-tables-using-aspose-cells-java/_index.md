---
category: general
date: 2026-12-02
description: Come duplicare le tabelle pivot in Excel con Aspose.Cells Java. Scopri
  come copiare le righe, preservare le pivot e salvare il workbook in modo efficiente.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to duplicate pivot
- how to copy rows
- copy rows excel workbook
- copy rows with pivot
- aspose.cells copy rows
language: it
lastmod: 2026-12-02
og_description: Come duplicare le tabelle pivot usando Aspose.Cells Java. Segui questa
  guida passo‑passo per copiare le righe, mantenere intatta la pivot e salvare la
  cartella di lavoro.
og_image_alt: Screenshot showing how to duplicate pivot tables by copying rows in
  an Excel workbook
og_title: Duplica le tabelle pivot in Excel con Aspose.Cells Java
schemas:
- author: Aspose
  dateModified: '2026-12-02'
  description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  headline: How to duplicate pivot tables using Aspose.Cells Java
  type: TechArticle
- description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  name: How to duplicate pivot tables using Aspose.Cells Java
  steps:
  - name: Common variations
    text: '| Variation | Code snippet | When to use | |-----------|--------------|-------------|
      | Copy a different range | `worksheet.getCells().copyRows(5, 10, 50);` | When
      the pivot starts at a later row. | | Preserve original formatting only | `CopyOptions
      options = new CopyOptions(); options.setPasteType('
  - name: 1. Multiple pivot tables on the same sheet
    text: 'If the source range includes more than one pivot, `copyRows` duplicates
      **all** pivots in that range. To copy a single pivot, isolate its range first:'
  - name: 2. Large workbooks
    text: Copying thousands of rows can consume memory. Use `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)`
      to let Aspose.Cells work in a low‑memory mode.
  - name: 3. Preserving formulas that reference the original pivot
    text: 'Formulas that point to the original pivot remain unchanged. If you need
      them to reference the new pivot, adjust the formulas after copying:'
  - name: 4. When the pivot uses an external data source
    text: The duplicated pivot continues to use the same external connection. Ensure
      the connection is still valid, or recreate it using `PivotTable.setDataSource()`.
  - name: 5. Copying rows without a pivot
    text: If the source range does **not** contain a pivot, `copyRows` behaves like
      a normal row copy. This is useful when you want to **copy rows excel workbook**
      for other purposes, such as moving header rows.
  type: HowTo
- questions:
  - answer: Yes. By default Aspose.Cells copies values, formulas, formats, and merged
      cells. Use `CopyOptions` to change this behavior.
    question: Does `copyRows` also copy cell styles?
  - answer: Not directly with `copyRows`. Instead, copy the range to a `Range` object
      and then use `range.copy(anotherWorksheet.getCells())`.
    question: Can I copy rows to a different worksheet?
  - answer: 'The method overwrites existing rows starting at the destination index.
      Clear the target rows first if you need to preserve them. ## Conclusion You
      now know **how to duplicate pivot** tables in an Excel workbook by using Aspose.Cells
      Java’s `copyRows` method {{< /blocks/products/pf/tutorial-page-sect'
    question: What if the destination row already contains data?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
- Pivot tables
title: Come duplicare le tabelle pivot utilizzando Aspose.Cells Java
url: /it/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come duplicare le tabelle pivot usando Aspose.Cells Java

Se hai bisogno di **come duplicare le pivot** in una cartella di lavoro Excel, questa guida ti mostra una soluzione completa, pronta‑da‑eseguire. Copiando le righe che contengono la pivot originale, Aspose.Cells crea automaticamente una pivot duplicata nella nuova posizione, preservando tutte le connessioni dati e la formattazione.

Copiare righe in Excel può essere complicato quando è coinvolta una tabella pivot, ma Aspose.Cells gestisce la logica dell’intervallo sottostante per te. Nelle sezioni seguenti vedrai come **come copiare le righe**, mantenere intatta la pivot e salvare il file modificato — tutto con codice Java semplice.

## Prerequisiti

Prima di iniziare, assicurati di avere:

- Java 17 (o successiva) installata e configurata nel tuo IDE.  
- Aspose.Cells per Java 23.9 o più recente. Puoi ottenerla dal [sito Aspose](https://purchase.aspose.com/).  
- Una cartella di lavoro Excel (`input.xlsx`) che contenga almeno una tabella pivot nel primo foglio.  
- Familiarità di base con la struttura di un progetto Java e la gestione delle dipendenze Maven/Gradle.

## Passo 1: Caricare la cartella di lavoro che contiene la tabella pivot

La prima operazione è aprire la cartella di lavoro sorgente. Aspose.Cells legge il file in un oggetto `Workbook`, dandoti accesso a ogni foglio, cella e tabella pivot.

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");
```

**Perché è importante:** Il caricamento del file crea una rappresentazione in memoria, così le operazioni successive come **copiare righe con pivot** vengono eseguite senza modificare il file originale su disco.

## Passo 2: Accedere al foglio dove risiede la pivot

La maggior parte delle cartelle di lavoro posiziona la pivot sul primo foglio, ma puoi selezionare qualsiasi foglio per indice o nome. Qui preleviamo il primo foglio (`indice basato su 0`).

```java
        // Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

**Suggerimento:** Se hai più pivot, usa `worksheet.getPivotTables().get(index)` per puntare a una specifica prima di copiare le righe.

## Passo 3: Copiare le righe 0‑20 per iniziare alla riga 30 (duplicare la pivot)

Il metodo `copyRows` copia un intero blocco di righe, incluse le eventuali tabelle pivot incorporate. La chiamata qui sotto copia le righe 0‑20 e inserisce il duplicato a partire dalla riga 30.

```java
        // Copy rows 0‑20 to start at row 30.
        // This range copy also duplicates the pivot table within the new area.
        worksheet.getCells().copyRows(0, 20, 30);
```

**Come funziona:**  
- `firstRow` = 0 – indice della prima riga da copiare (base zero).  
- `totalRows` = 20 – numero di righe da copiare.  
- `newRowIndex` = 30 – riga di destinazione di partenza.  

Poiché l’intervallo sorgente contiene una pivot, Aspose.Cells crea automaticamente una nuova definizione di pivot nell’intervallo di destinazione. Questo è il cuore di **come duplicare le pivot** senza ricreare manualmente la cache della pivot.

### Variazioni comuni

| Variazione | Snippet di codice | Quando usarlo |
|-----------|--------------|-------------|
| Copia un intervallo diverso | `worksheet.getCells().copyRows(5, 10, 50);` | Quando la pivot inizia in una riga più avanzata. |
| Preserva solo la formattazione originale | `CopyOptions options = new CopyOptions(); options.setPasteType(PasteType.ALL); worksheet.getCells().copyRows(0, 20, 30, options);` | Se hai bisogno di un controllo fine su ciò che viene copiato. |
| Duplica più pivot | Loop su `worksheet.getPivotTables()` e chiama `copyRows` per ogni intervallo della pivot. | Cartelle di lavoro con diverse tabelle pivot nello stesso foglio. |

## Passo 4: Salvare la cartella di lavoro modificata

Dopo l’operazione di copia, scrivi la cartella di lavoro su disco. Puoi sovrascrivere il file originale o crearne uno nuovo.

```java
        // Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Verifica del risultato:** Apri `output.xlsx` in Excel. Vedrai la tabella pivot originale invariata, più una seconda pivot che inizia alla riga 31 (poiché le righe sono indicizzate da zero, la riga 30 è la 31ª). Tutti i campi dati, i filtri e gli elementi calcolati sono preservati.

## Esempio completo, eseguibile

Mettendo insieme tutti i pezzi, ecco il programma completo che puoi incollare in una classe Java e avviare subito:

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");

        // 2️⃣ Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);

        // 3️⃣ Copy rows 0‑20 to start at row 30.
        //    This duplicates the pivot table together with its data.
        worksheet.getCells().copyRows(0, 20, 30);

        // 4️⃣ Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Output previsto:**  
- `output.xlsx` contiene la pivot originale nella sua posizione iniziale.  
- Una seconda pivot appare a partire dalla riga 31, replicando layout e origine dati della pivot originale.  

Ora puoi usare la pivot duplicata per analisi comparative, report su periodi diversi o semplicemente come copia di backup.

## Casi particolari e consigli di buona pratica

### 1. Più tabelle pivot nello stesso foglio
Se l’intervallo sorgente include più di una pivot, `copyRows` duplica **tutte** le pivot presenti in quell’intervallo. Per copiare una singola pivot, isola prima il suo intervallo:

```java
int pivotStart = worksheet.getPivotTables().get(0).getRow();
int pivotRows = worksheet.getPivotTables().get(0).getRowCount();
worksheet.getCells().copyRows(pivotStart, pivotRows, newRow);
```

### 2. Cartelle di lavoro di grandi dimensioni
Copiare migliaia di righe può consumare memoria. Usa `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` per far operare Aspose.Cells in modalità a bassa memoria.

### 3. Conservare le formule che fanno riferimento al pivot originale
Le formule che puntano alla pivot originale rimangono invariate. Se desideri che facciano riferimento alla nuova pivot, modifica le formule dopo la copia:

```java
worksheet.getCells().replace("\\$A\\$1", "$A$31", new ReplaceOptions(ReplaceOptions.REGEX));
```

### 4. Quando il pivot utilizza una fonte dati esterna
La pivot duplicata continua a usare la stessa connessione esterna. Assicurati che la connessione sia ancora valida, o ricreala usando `PivotTable.setDataSource()`.

### 5. Copiare righe senza un pivot
Se l’intervallo sorgente **non** contiene una pivot, `copyRows` si comporta come una normale copia di righe. Questo è utile quando vuoi **copiare righe cartella di lavoro Excel** per altri scopi, ad esempio spostare le righe di intestazione.

## Domande frequenti

**Q: `copyRows` copia anche gli stili delle celle?**  
A: Sì. Per impostazione predefinita Aspose.Cells copia valori, formule, formati e celle unite. Usa `CopyOptions` per modificare questo comportamento.

**Q: Posso copiare le righe in un foglio di lavoro diverso?**  
A: Non direttamente con `copyRows`. Invece, copia l’intervallo in un oggetto `Range` e poi usa `range.copy(anotherWorksheet.getCells())`.

**Q: Cosa succede se la riga di destinazione contiene già dei dati?**  
A: Il metodo sovrascrive le righe esistenti a partire dall’indice di destinazione. Cancella le righe target prima se devi preservarle.

## Conclusione

Ora sai **come duplicare le pivot** in una cartella di lavoro Excel usando il metodo `copyRows` di Aspose.Cells Java.

## Cosa dovresti imparare dopo?

I tutorial seguenti trattano argomenti strettamente correlati che approfondiscono le tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi con spiegazioni passo‑passo per aiutarti a padroneggiare ulteriori funzionalità dell’API e a esplorare approcci alternativi nei tuoi progetti.

- [Come copiare una tabella pivot in Java con Aspose.Cells – guida passo‑passo](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-table-in-java-with-aspose-cells-step-by-st/)
- [Come copiare tabelle pivot tra cartelle di lavoro Excel in Java](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/)
- [Come creare tabelle pivot in Excel usando Aspose.Cells per Java&#58; una guida completa](/cells/english/java/data-analysis/create-pivot-tables-excel-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}