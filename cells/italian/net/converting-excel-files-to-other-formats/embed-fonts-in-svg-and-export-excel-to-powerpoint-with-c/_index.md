---
category: general
date: 2026-11-28
description: Incorpora i font in SVG usando Aspose.Cells per .NET e scopri come esportare
  Excel in PowerPoint, salvare la cartella di lavoro come SVG e popolare Excel da
  JSON in C#.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- embed fonts in svg
- export excel to powerpoint
- save workbook as svg
- populate excel from json
language: it
lastmod: 2026-11-28
og_description: Incorpora i font in SVG con Aspose.Cells per .NET, quindi esporta
  Excel in PowerPoint, salva la cartella di lavoro come SVG e popola Excel da JSON
  usando C#.
og_image_alt: Screenshot showing an SVG file with embedded fonts generated from a
  C# workbook
og_title: Incorpora i font in SVG ed esporta Excel in PowerPoint – Guida C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  headline: Embed fonts in SVG and export Excel to PowerPoint with C#
  type: TechArticle
- description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  name: Embed fonts in SVG and export Excel to PowerPoint with C#
  steps:
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Rendering;'
  - name: Code example
    text: '```csharp using Aspose.Cells;'
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Export;'
  - name: Full walkthrough
    text: '```csharp using Aspose.Cells; using Aspose.Cells.SmartMarkers;'
  type: HowTo
tags:
- Aspose.Cells
- C#
- Excel automation
title: Incorpora i font in SVG ed esporta Excel in PowerPoint con C#
url: /it/net/converting-excel-files-to-other-formats/embed-fonts-in-svg-and-export-excel-to-powerpoint-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Incorporare i font in SVG ed esportare Excel in PowerPoint con C#

Se hai bisogno di **incorporare i font in SVG** mentre lavori con file Excel in C#, questa guida ti mostra una soluzione completa, end‑to‑end. Imparerai anche come **esportare Excel in PowerPoint**, **salvare la cartella di lavoro come SVG** e **popolare Excel da JSON** usando Aspose.Cells per .NET.

Questi scenari sono comuni quando si costruiscono dashboard di reporting, si generano grafiche stampabili o si automatizzano presentazioni basate sui dati. Alla fine del tutorial avrai quattro esempi di codice eseguibili che potrai inserire in qualsiasi progetto .NET.

## Prerequisiti

- .NET 6.0 o versioni successive (il codice funziona anche con .NET Framework 4.7+)
- Pacchetto NuGet Aspose.Cells for .NET (`Install-Package Aspose.Cells`)
- Familiarità di base con C# e la sintassi JSON
- Un IDE come Visual Studio 2022 (qualsiasi editor che supporti file .cs va bene)

---

![Esempio di incorporamento di font in SVG](/images/embed-fonts-svg.png){: .align-center }

*L'immagine sopra illustra un file SVG che contiene dati di font incorporati, garantendo che il testo venga visualizzato correttamente su qualsiasi dispositivo.*

## 1. Incorporare i font in SVG con Aspose.Cells

Incorporare i font garantisce che l'SVG generato abbia lo stesso aspetto su tutti i browser, anche quando la macchina di destinazione non dispone del tipo di carattere originale. Aspose.Cells fornisce due proprietà su `SvgSaveOptions` per ottenere questo risultato:

- `EmbedFonts` – include i file dei font all'interno dell'SVG.
- `FontVariationSelectors` – aggiunge il supporto ai selettori di variazione Unicode (utile per script complessi).

### Implementazione passo‑per‑passo

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// 1️⃣ Create a workbook (or load an existing one)
Workbook workbook = new Workbook();               // starts with a blank workbook
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells["A1"].PutValue("Hello, world!");

// 2️⃣ Configure SVG save options to embed fonts
SvgSaveOptions svgOptions = new SvgSaveOptions
{
    EmbedFonts = true,                     // embed the font data
    FontVariationSelectors = true         // enable variation selector support (v25.9)
};

// 3️⃣ Save the workbook as an SVG file
string svgPath = @"C:\Temp\EmbeddedFont.svg";
workbook.Save(svgPath, svgOptions);
```

**Perché funziona:**  
`EmbedFonts` copia i file dei font referenziati dalla cartella di lavoro nella sezione `<defs>` dell'SVG. Quando un browser carica il file, legge le definizioni `<font-face>` incorporate e rende il testo esattamente come appare in Excel. `FontVariationSelectors` assicura che i caratteri che richiedono selettori di variazione Unicode (ad esempio emoji o alcuni script asiatici) vengano preservati.

**Problemi comuni**

- La cartella di lavoro di origine deve utilizzare un font installato sulla macchina che esegue il codice; altrimenti Aspose non può incorporarlo.
- I file di font di grandi dimensioni aumentano la dimensione dell'SVG. Usa solo i font realmente necessari.

---

## 2. Salvare la cartella di lavoro come SVG (senza incorporare i font)

A volte è sufficiente un SVG leggero e si è disposti a fare affidamento sui font installati sul visualizzatore. La stessa classe `SvgSaveOptions` consente di disattivare l'incorporamento.

### Esempio di codice

```csharp
using Aspose.Cells;

Workbook wb = new Workbook(@"C:\Data\Sample.xlsx");

// Disable font embedding for a smaller file
SvgSaveOptions opts = new SvgSaveOptions
{
    EmbedFonts = false,
    FontVariationSelectors = false
};

wb.Save(@"C:\Output\Sample.svg", opts);
```

**Risultato:** L'`Sample.svg` generato contiene elementi di testo semplici che fanno riferimento ai nomi di famiglia dei font originali. Se il visualizzatore non dispone di quei font, il testo ricadrà sul font di sistema predefinito.

---

## 3. Esportare Excel in PowerPoint mantenendo gli oggetti OLE modificabili

Le presentazioni PowerPoint spesso necessitano di incorporare grafici, tabelle o altri oggetti OLE che rimangano modificabili dopo l'esportazione. `PresentationExportOptions` di Aspose.Cells fornisce un unico interruttore per preservare il contenuto OLE.

### Implementazione passo‑per‑passo

```csharp
using Aspose.Cells;
using Aspose.Cells.Export;

// Load a workbook that contains an OLE object (e.g., an embedded Word document)
Workbook wb = new Workbook(@"C:\Data\OleObject.xlsx");

// Configure export options to retain OLE objects
PresentationExportOptions pptOptions = new PresentationExportOptions
{
    ExportOleObjects = true   // keep OLE objects editable in the PPTX
};

// Save as PowerPoint presentation
wb.Save(@"C:\Output\ExcelToPpt.pptx", SaveFormat.Pptx, pptOptions);
```

**Spiegazione:**  
Quando `ExportOleObjects` è `true`, ogni oggetto OLE del foglio di lavoro viene convertito in una forma nativa di PowerPoint che conserva il file incorporato originale. Gli utenti possono fare doppio clic sulla forma in PowerPoint per aprire il contenuto OLE nella sua applicazione di origine (Word, Excel, ecc.) e modificarlo direttamente.

**Suggerimenti**

- Verifica che il visualizzatore PowerPoint di destinazione supporti la modifica OLE (PowerPoint desktop lo fa; alcuni visualizzatori online potrebbero no).
- Oggetti OLE di grandi dimensioni aumentano la dimensione del PPTX; considera di comprimere le immagini prima di incorporarle.

---

## 4. Popolare Excel da JSON usando Smart Marker (master‑detail)

Smart Marker ti consente di unire dati JSON, XML o DataTable in un modello Excel senza scrivere codice di iterazione. L'opzione `RepeatWorksheet` crea un nuovo foglio di lavoro per ogni record master, ideale per report master‑detail come ordini con righe di dettaglio.

### Walkthrough completo

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;

// 1️⃣ Sample JSON representing master records with detail lines
string json = @"
[
  {
    ""OrderId"": 1,
    ""Customer"": ""Acme Corp"",
    ""Lines"": [
      { ""Item"": ""Widget A"", ""Qty"": 2, ""Price"": 9.99 },
      { ""Item"": ""Widget B"", ""Qty"": 1, ""Price"": 19.99 }
    ]
  },
  {
    ""OrderId"": 2,
    ""Customer"": ""Beta Ltd"",
    ""Lines"": [
      { ""Item"": ""Gadget C"", ""Qty"": 5, ""Price"": 4.99 }
    ]
  }
]";

// 2️⃣ Load the Excel template that contains Smart Marker tags
// Example tags in TemplateSheet.xlsx:
//   ${OrderId}   ${Customer}
//   ${Lines.Item}   ${Lines.Qty}   ${Lines.Price}
SmartMarkerProcessor sm = new SmartMarkerProcessor(new Workbook(@"C:\Templates\TemplateSheet.xlsx"));

// Enable worksheet repetition for each master record
sm.Options.RepeatWorksheet = true;

// 3️⃣ Process the JSON and generate the result workbook
sm.Process(json);

// 4️⃣ Save the populated workbook
sm.Workbook.Save(@"C:\Output\MasterDetailResult.xlsx");
```

**Come funziona:**  
Smart Marker analizza il modello alla ricerca di segnaposto racchiusi tra `${}`. Quando `RepeatWorksheet` è `true`, il processore clona il foglio di lavoro modello per ogni oggetto JSON di livello superiore (ogni ordine). All'interno di ogni foglio clonato, l'array `Lines` viene espanso in una tabella, creando un layout master‑detail classico.

**Casi limite da considerare**

- Se la struttura JSON contiene valori null, Smart Marker scrive celle vuote; è possibile personalizzare questo comportamento con `sm.Options.NullValue`.
- Payload JSON di grandi dimensioni possono causare un elevato utilizzo di memoria; valuta lo streaming dei dati o l'elaborazione in batch.

---

## 5. Mettere tutto insieme – un progetto di esempio completo

Di seguito è riportata una minima applicazione console che dimostra tutti e quattro gli scenari in un unico eseguibile. Puoi eseguirla dopo aver adeguato i percorsi dei file.



## Cosa dovresti imparare dopo?


I tutorial seguenti coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑per‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [How to embed fonts in SVG when converting Excel files to SVG and PowerPoint](/cells/english/net/converting-excel-files-to-other-formats/how-to-embed-fonts-in-svg-when-converting-excel-files-to-svg/)
- [Save Excel Workbook as PDF with Custom Fonts using Aspose.Cells for .NET](/cells/english/net/workbook-operations/save-excel-workbook-pdf-custom-fonts-aspose-cells-net/)
- [Embed Fonts in HTML – Export Excel Workbook to HTML with Aspose.Cells](/cells/english/net/exporting-excel-to-html-with-advanced-options/embed-fonts-in-html-export-excel-workbook-to-html-with-aspos/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}