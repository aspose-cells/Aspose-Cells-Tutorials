---
category: general
date: 2027-01-01
description: Come copiare le tabelle pivot in Java usando Aspose.Cells. Impara a duplicare
  le tabelle pivot, definire l’intervallo della tabella pivot e copiare l’intervallo
  tra cartelle di lavoro.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy pivot
- duplicate pivot table
- duplicate excel pivot
- define pivot table range
- copy range between workbooks
language: it
lastmod: 2027-01-01
og_description: Come copiare le tabelle pivot in Java con Aspose.Cells. Questa guida
  ti mostra come duplicare le tabelle pivot, definire l’intervallo della tabella pivot
  e copiare l’intervallo tra cartelle di lavoro.
og_image_alt: Screenshot showing how to copy pivot tables between Excel workbooks
  in Java
og_title: Come copiare le tabelle pivot tra cartelle di lavoro Excel in Java
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  headline: How to copy pivot tables between Excel workbooks in Java
  type: TechArticle
- description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  name: How to copy pivot tables between Excel workbooks in Java
  steps:
  - name: '**Loads** the source file (`source.xlsx`).'
    text: '**Loads** the source file (`source.xlsx`).'
  - name: '**Defines** the exact area that holds the pivot (`A1:G20`).'
    text: '**Defines** the exact area that holds the pivot (`A1:G20`).'
  - name: '**Creates** a brand‑new workbook to avoid cache collisions.'
    text: '**Creates** a brand‑new workbook to avoid cache collisions.'
  - name: '**Copies** the range from source to destination, preserving the pivot definition.'
    text: '**Copies** the range from source to destination, preserving the pivot definition.'
  - name: '**Saves** the result as `dest.xlsx`.'
    text: '**Saves** the result as `dest.xlsx`.'
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel automation
- Pivot tables
title: Come copiare le tabelle pivot tra cartelle di lavoro Excel in Java
url: /it/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/
---

# Come copiare le tabelle pivot tra cartelle di lavoro Excel in Java

Se hai bisogno di **how to copy pivot** tabelle da una cartella di lavoro all'altra, questa guida ti offre una soluzione completa, pronta all'uso. Che tu stia costruendo un motore di reporting o automatizzando la consolidazione dei dati, vedrai esattamente come duplicare una tabella pivot senza perdere la sua definizione o formattazione.

Copiare una tabella pivot è più che spostare celle grezze; è necessario preservare la cache pivot e l'intervallo sottostante. Nei passaggi seguenti **duplicate pivot table** oggetti, **define pivot table range**, e **copy range between workbooks** usando la libreria Aspose.Cells for Java.

## Cosa ti servirà

- Java 17 o versioni successive (il codice si compila anche con JDK 8+)
- Aspose.Cells for Java (versione 23.10 o successiva) – aggiungi la dipendenza Maven mostrata nel primo blocco di codice
- Due file Excel: una cartella di lavoro sorgente contenente la tabella pivot e una cartella di lavoro di destinazione vuota (il tutorial crea automaticamente la destinazione)

## Passo 1: Aggiungi Aspose.Cells al tuo progetto

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.10</version>
</dependency>
```

Aggiungere la dipendenza rende disponibili le classi `Workbook`, `Worksheet` e `Range`. Dopo che la compilazione è terminata, puoi iniziare a scrivere codice Java che **how to copy pivot** dati.

## Passo 2: Carica la cartella di lavoro sorgente e individua l'intervallo della tabella pivot

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // Load the source workbook that already contains a pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");

        // Get the first worksheet (adjust the index if your pivot lives elsewhere)
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // Define the range that encloses the entire pivot table.
        // This is the essential part of "define pivot table range".
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // -------------------------------------------------------------
        // From here we will duplicate the pivot table into a new workbook.
        // -------------------------------------------------------------
```

**Why we define the range**: Aspose.Cells tratta una tabella pivot come un insieme raggruppato di celle. Creando esplicitamente un `Range` che copre la pivot, garantiamo che la cache e le impostazioni dei campi viaggino con i dati. Saltare questo passaggio spesso porta a una semplice copia dei valori, il che vanifica lo scopo delle operazioni **duplicate excel pivot**.

## Passo 3: Crea la cartella di lavoro di destinazione

```java
        // Create an empty workbook that will receive the copied pivot
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);
```

Creare una nuova cartella di lavoro garantisce che la destinazione non contenga già una cache pivot in conflitto. Questo approccio è il modo più sicuro per **duplicate pivot table** oggetti.

## Passo 4: Copia l'intervallo definito – il cuore di "copy range between workbooks"

```java
        // Perform the actual copy. The source range includes the pivot definition.
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // Save the new workbook
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");
    }
}
```

Il metodo `copyRange` copia tutto ciò che è dentro `pivotRange`, inclusa la cache pivot, le impostazioni dei campi e la formattazione. Dopo questa chiamata, la cartella di lavoro di destinazione contiene un **duplicate excel pivot** che si comporta esattamente come l'originale.

### Cosa fa il codice, passo per passo

1. **Loads** il file sorgente (`source.xlsx`).  
2. **Defines** l'area esatta che contiene la pivot (`A1:G20`).  
3. **Creates** una nuova cartella di lavoro per evitare collisioni di cache.  
4. **Copies** l'intervallo dalla sorgente alla destinazione, preservando la definizione della pivot.  
5. **Saves** il risultato come `dest.xlsx`.

## Passo 5: Verifica la pivot duplicata

Apri `dest.xlsx` in Excel:

- La tabella pivot appare nella cella `A1` del primo foglio.  
- Aggiornare la pivot mostra la stessa origine dati dell'originale.  
- La formattazione (larghezze colonne, formati numerici) è intatta.

Se hai bisogno di copiare più pivot, ripeti **Step 2** con gli indirizzi di intervallo appropriati e chiama `copyRange` per ciascuna.

## Gestione dei casi limite comuni

| Situation | How to address it |
|-----------|-------------------|
| **Pivot uses an external data source** | Dopo la copia, chiama `pivotTable.refresh()` per ristabilire il collegamento, oppure imposta manualmente l'origine dati con `pivotTable.setDataSource("Sheet1!A1:D100")`. |
| **Multiple worksheets contain related pivots** | Crea un foglio di destinazione per ogni foglio sorgente, quindi copia l'intervallo nel foglio corrispondente. |
| **Preserving slicers or timelines** | Gli slicer sono oggetti separati; copiali con `destinationWorksheet.getShapes().addCopy(sourceWorksheet.getShapes().get(i))`. |
| **Large workbooks ( > 10 MB )** | Usa `WorkbookSettings.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` prima del caricamento per ridurre la pressione sulla memoria. |

Queste varianti mantengono la tua logica **duplicate excel pivot** robusta in scenari reali.

## Consiglio professionale: Usa intervalli denominati per una copia a prova di futuro

Invece di codificare rigidamente `"A1:G20"`, definisci un intervallo denominato nella cartella di lavoro sorgente (ad esempio, `PivotArea`). Quindi recuperalo con:

```java
Name pivotName = sourceWorkbook.getWorksheets().getNames().get("PivotArea");
Range pivotRange = pivotName.getRange();
```

Gli intervalli denominati si adattano automaticamente se la pivot si espande, così il tuo script **how to copy pivot** rimane valido senza modifiche al codice.

## Esempio completo e eseguibile

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // 1️⃣ Load the source workbook containing the pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // 2️⃣ Define the range that includes the pivot table (define pivot table range)
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // 3️⃣ Create a fresh destination workbook
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);

        // 4️⃣ Copy the defined range – this is the core of copy range between workbooks
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // 5️⃣ Save the result
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");

        System.out.println("Pivot table successfully duplicated!");
    }
}
```

Eseguendo il programma stampa *“Pivot table successfully duplicated!”* e produce `dest.xlsx` con una copia esatta della pivot originale. Questo snippet completo soddisfa il requisito **how to copy pivot** senza necessità di script esterni.

## Conclusione

Ora sai **how to copy pivot** tabelle tra cartelle di lavoro Excel in Java. Definendo l'**pivot table range**, usando **copy range between workbooks**, e salvando il risultato, ottieni un flusso di lavoro affidabile per **duplicate pivot table**. Da qui puoi:

- Estendere lo script per gestire più pivot o fogli di lavoro.  
- Incorporare la copia dei slicer per una maggiore interattività.  
- Automatizzare il processo in un job batch che consolida decine di report.

Sentiti libero di sperimentare con le varianti discusse e condividi le tue storie di successo nei commenti. Buon coding!

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Copia Tabella Pivot tra Cartelle di Lavoro – Guida Java Passo‑per‑Passo](/cells/english/java/excel-pivot-tables/copy-pivot-table-between-workbooks-step-by-step-java-guide/)
- [Come duplicare tabelle pivot usando Aspose.Cells Java](/cells/english/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/)
- [Come copiare una tabella pivot tra fogli di lavoro in Java](/cells/english/java/excel-pivot-tables/how-to-copy-a-pivot-table-between-worksheets-in-java/)