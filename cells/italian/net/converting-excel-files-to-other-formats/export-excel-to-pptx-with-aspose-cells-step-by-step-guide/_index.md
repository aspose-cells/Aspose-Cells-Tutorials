---
category: general
date: 2026-12-28
description: Esporta Excel in PPTX usando Aspose.Cells in C#. Scopri come convertire
  un foglio di lavoro Excel in PowerPoint con forme modificabili in pochi minuti.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to pptx
- convert excel worksheet to powerpoint
- how to export excel as powerpoint
- generate pptx from excel
language: it
lastmod: 2026-12-28
og_description: Esporta Excel in PPTX con Aspose.Cells in C#. Questo tutorial ti guida
  nella conversione di un foglio di lavoro Excel in PowerPoint, preservando forme
  e layout modificabili.
og_image_alt: Screenshot of a PowerPoint slide generated from an Excel sheet using
  Aspose.Cells
og_title: Esporta Excel in PPTX – tutorial completo C# per sviluppatori
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  headline: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  name: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  steps:
  - name: '**Create a new console project**'
    text: '**Create a new console project**'
  - name: '**Add the required NuGet packages**'
    text: '**Add the required NuGet packages**'
  - name: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
    text: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
  - name: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
    text: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
  - name: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
    text: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
  - name: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
    text: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
  type: HowTo
tags:
- Aspose.Cells
- C#
- PowerPoint automation
title: Esporta Excel in PPTX con Aspose.Cells – guida passo‑passo
url: /it/net/converting-excel-files-to-other-formats/export-excel-to-pptx-with-aspose-cells-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Esporta Excel in PPTX con Aspose.Cells – guida passo‑passo

Se hai bisogno di **esportare Excel in PPTX**, questa guida ti mostra come farlo con Aspose.Cells in C#. Che tu voglia *convertire un foglio di lavoro Excel in PowerPoint* per una presentazione di vendita o incorporare dati in tempo reale in una presentazione, i passaggi seguenti ti consentono di generare un file PPTX che conserva caselle di testo e forme modificabili.

Imparerai a configurare le opzioni di esportazione, definire l'area del foglio di lavoro e produrre una diapositiva che appare esattamente come l'intervallo di origine. Il tutorial copre anche le difficoltà comuni, come preservare la modificabilità delle forme e adattare grandi intervalli a una singola diapositiva. Alla fine, sarai in grado di **generare PPTX da Excel** in qualsiasi applicazione .NET.

## Prerequisiti

* .NET 6.0 (o .NET Framework 4.7.2+) installato  
* Una copia con licenza di **Aspose.Cells** e **Aspose.Slides** (la valutazione gratuita funziona per i test)  
* Un IDE come Visual Studio 2022 o VS Code con l'estensione C#  
* Un file Excel (`input.xlsx`) che contiene i dati e le forme che desideri esportare  

> **Suggerimento:** Mantieni il tuo workbook Excel nella stessa cartella del progetto per evitare problemi di risoluzione dei percorsi durante lo sviluppo.

## Esporta Excel in PPTX – configurazione del progetto

1. **Crea un nuovo progetto console**  

   ```bash
   dotnet new console -n ExcelToPptxDemo
   cd ExcelToPptxDemo
   ```

2. **Aggiungi i pacchetti NuGet richiesti**  

   ```bash
   dotnet add package Aspose.Cells
   dotnet add package Aspose.Slides
   ```

3. **Copia `input.xlsx`** nella radice del progetto o in una cartella dedicata `data`.  

   La struttura dei file dovrebbe apparire così:

   ```
   ExcelToPptxDemo/
   ├─ Program.cs
   ├─ input.xlsx
   └─ ExcelToPptxDemo.csproj
   ```

## Passo 1: Carica il workbook Excel che contiene le forme

La prima riga di codice apre il workbook. Aspose.Cells legge il file senza richiedere l'installazione di Microsoft Office.

```csharp
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

// Load the workbook
Workbook workbook = new Workbook("input.xlsx");
```

*Perché è importante:* Caricare il workbook ti dà accesso a fogli di lavoro, grafici e a qualsiasi oggetto di disegno (forme, caselle di testo) che in seguito desideri mantenere modificabili in PowerPoint.

## Passo 2: Configura le opzioni di esportazione per mantenere le forme modificabili

Quando converti Excel in PowerPoint, di solito vuoi che le forme rimangano modificabili; altrimenti diventano immagini statiche. La classe `ImageOrPrintOptions` ti consente di controllare questo comportamento.

```csharp
// Configure export options
ImageOrPrintOptions exportOptions = new ImageOrPrintOptions
{
    SaveFormat = SaveFormat.Pptx,          // Target format
    ExportEditableShapes = true            // Preserve TextBox/Shape editability
};
```

*Perché è importante:* Impostare `ExportEditableShapes = true` garantisce che la diapositiva PPTX risultante contenga forme native di PowerPoint, non immagini appiattite. Questo è essenziale per chiunque intenda modificare la diapositiva dopo l'esportazione.

## Passo 3: Definisci l'area del foglio di lavoro da esportare e adattala a una singola diapositiva

Puoi esportare l'intero foglio o un intervallo specifico. Qui impostiamo un'area di stampa (`A1:G20`) e forziamo il contenuto a stare in una sola diapositiva.

```csharp
// Choose the first worksheet
Worksheet sheet = workbook.Worksheets[0];

// Define the printable area (adjust as needed)
sheet.PageSetup.PrintArea = "A1:G20";

// Fit the range to a single slide (1 page wide, 1 page tall)
sheet.PageSetup.FitToPages(1, 1);
```

*Perché è importante:* `PrintArea` limita l'esportazione alle celle di interesse, mentre `FitToPages(1, 1)` scala il contenuto in modo che non si estenda su diapositive aggiuntive. Questo è un requisito comune quando *si desidera esportare Excel come PowerPoint* per una presentazione concisa.

## Passo 4: Esporta l'intervallo come diapositiva PPTX

Ora chiamiamo il metodo `ExportToImage` sulla collezione `Cells` del foglio di lavoro. Sebbene il nome del metodo menzioni “image”, rispetta il `SaveFormat` impostato e può produrre un file PPTX.

```csharp
// Export the defined range to PPTX
sheet.Cells.ExportToImage(
    startRow: 0,
    startColumn: 0,
    totalRows: sheet.Cells.MaxDataRow + 1,
    totalColumns: sheet.Cells.MaxDataColumn + 1,
    exportOptions,
    "output.pptx");
```

*Perché è importante:* `ExportToImage` legge la matrice delle celle, la rende usando le opzioni configurate e scrive una diapositiva PowerPoint completamente modificabile in `output.pptx`. Il metodo crea automaticamente una diapositiva per ogni configurazione di impaginazione, quindi con `FitToPages(1,1)` ottieni esattamente una diapositiva.

### Output previsto

Apri `output.pptx` in Microsoft PowerPoint:

* La diapositiva rispecchia il layout di `A1:G20` dal file Excel originale.  
* Tutte le caselle di testo, le forme e i grafici appaiono come oggetti nativi di PowerPoint, pronti per ulteriori modifiche.  
* Nessuna perdita di formattazione — caratteri, colori e bordi sono preservati.

## Passo 5: Verifica la modificabilità e risolvi i problemi comuni

1. **Verifica la modificabilità della forma** – Fai clic destro su una forma in PowerPoint e scegli **Edit Text**. Se l'opzione è disponibile, l'esportazione è riuscita.  
2. **Forme mancanti** – Assicurati che le forme Excel originali non siano raggruppate con immagini; gli oggetti raggruppati potrebbero essere renderizzati come un'unica immagine.  
3. **Intervalli grandi** – Se il contenuto appare stipato, aumenta l'area di stampa o regola `FitToPages` a `(2,1)` per distribuire su due diapositive orizzontalmente.  

> **Suggerimento:** Quando *generi PPTX da Excel* per un modello aziendale, imposta i margini di pagina del foglio di lavoro per corrispondere alle impostazioni dei margini della diapositiva. Questo riduce la necessità di riposizionamento manuale in seguito.

## Esempio completo funzionante

Di seguito trovi il file `Program.cs` completo che puoi copiare, incollare ed eseguire direttamente.



## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Copia tabella pivot ed esporta Excel in PPTX con Aspose.Cells](/cells/english/net/converting-excel-files-to-other-formats/copy-pivot-table-and-export-excel-to-pptx-with-aspose-cells/)
- [Esporta le proprietà del workbook e del foglio di lavoro Excel in HTML usando Aspose.Cells per .NET](/cells/english/net/workbook-operations/export-excel-properties-to-html-aspose-cells-net/)
- [Come esportare Excel in HTML con linee della griglia usando Aspose.Cells per .NET](/cells/english/net/workbook-operations/export-excel-to-html-grid-lines-aspose-cells-net/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}