---
category: general
date: 2026-12-20
description: Salva un file Excel in C# e applica colori alternati alle righe importando
  una DataTable e formattando le righe in pochi passaggi.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save excel file c#
- apply alternating row colors
- import datatable to excel
- generate excel with alternating colors
- how to set row background color
language: it
lastmod: 2026-12-20
og_description: Salva un file Excel in C# e aggiungi subito colori alternati alle
  righe. Impara a importare un DataTable, formattare le righe e generare una cartella
  di lavoro stilizzata.
og_image_alt: C# console app saving an Excel workbook with alternating row colors
og_title: Save excel file c# – quick guide to alternating row colors
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Save excel file c# and apply alternating row colors by importing a
    DataTable and styling rows in just a few steps.
  headline: Save excel file c# with alternating row colors
  type: TechArticle
tags:
- C#
- Excel automation
- Aspose.Cells
title: Save excel file c# with alternating row colors
url: /it/net/excel-colors-and-background-settings/save-excel-file-c-with-alternating-row-colors/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Salva file excel c# con colori di riga alternati

Se hai bisogno di **save excel file c#** e rendere le righe più facili da leggere, questa guida ti mostra come importare una `DataTable`, applicare colori di sfondo alternati e scrivere la cartella di lavoro su disco. Vedrai un esempio completo e eseguibile che utilizza solo Aspose.Cells e le API core di .NET.

Esportare dati tabulari in Excel è un compito frequente per reporting, analisi e funzionalità di download da parte dell'utente. Alla fine di questo tutorial sarai in grado di **import datatable to excel**, **apply alternating row colors**, e **save excel file c#** con una singola chiamata di metodo.

## Prerequisiti

* .NET 6.0 o versioni successive installate.  
* Una licenza Aspose.Cells per .NET (la versione di prova gratuita funziona per lo sviluppo).  
* Conoscenza di base di `DataTable`.  
* Visual Studio 2022 o qualsiasi IDE compatibile con C#.

## Passo 1: Configura il progetto e aggiungi Aspose.Cells

Crea un progetto console e aggiungi il pacchetto NuGet Aspose.Cells:

```bash
dotnet new console -n ExcelStyler
cd ExcelStyler
dotnet add package Aspose.Cells
```

Il pacchetto fornisce `Workbook`, `Style` e tipi correlati necessari per **save excel file c#** con formattazione personalizzata.

## Passo 2: Prepara un DataTable di esempio

Per dimostrazione creiamo un piccolo `DataTable`. Sostituiscilo con la tua fonte dati quando necessario.

```csharp
using System;
using System.Data;

DataTable GetSampleData()
{
    var table = new DataTable("Report");
    table.Columns.Add("Id", typeof(int));
    table.Columns.Add("Name", typeof(string));
    table.Columns.Add("Score", typeof(double));

    table.Rows.Add(1, "Alice", 85.5);
    table.Rows.Add(2, "Bob", 92.0);
    table.Rows.Add(3, "Charlie", 78.3);
    table.Rows.Add(4, "Diana", 88.8);
    table.Rows.Add(5, "Ethan", 91.2);

    return table;
}
```

## Passo 3: Crea la cartella di lavoro e definisci gli stili di riga

Il nucleo di **how to set row background color** consiste nel creare un `Style[]` che alterna due tonalità. Aspose.Cells ti permette di creare un nuovo oggetto `Style` per ogni riga e personalizzarne il riempimento.

```csharp
using Aspose.Cells;
using System.Drawing;

// Create a new workbook
var workbook = new Workbook();

// Retrieve the source data
DataTable dataTable = GetSampleData();

// Build a style array – one style per data row
Style[] rowStyles = new Style[dataTable.Rows.Count];
for (int i = 0; i < rowStyles.Length; i++)
{
    // Create a new style instance
    rowStyles[i] = workbook.CreateStyle();

    // Alternate between LightYellow and LightCyan
    rowStyles[i].ForegroundColor = (i % 2 == 0) ? Color.LightYellow : Color.LightCyan;
    rowStyles[i].Pattern = BackgroundType.Solid;
}
```

**Perché funziona**

* `CreateStyle()` restituisce uno stile isolato che non influenzerà altre celle.  
* Impostare `ForegroundColor` insieme a `Pattern = BackgroundType.Solid` riempie lo sfondo della cella.  
* L'operazione modulo (`i % 2`) crea l'effetto alternato richiesto per **apply alternating row colors**.

## Passo 4: Importa il DataTable con l'array di stili

Ora importa i dati nel primo foglio di lavoro allegando l'array di stili pre‑costruito. La sovraccarico di `ImportDataTable` che accetta `Style[]` applica ogni stile alla riga corrispondente.

```csharp
// Import the DataTable into the first worksheet, applying the style array
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells.ImportDataTable(dataTable, true, "A1", rowStyles);
```

Punti chiave:

* `true` indica ad Aspose.Cells di scrivere le intestazioni di colonna.  
* `"A1"` indica la cella in alto a sinistra dove i dati iniziano.  
* Fornire `rowStyles` garantisce che ogni riga importata riceva il colore di sfondo corretto.

## Passo 5: Salva la cartella di lavoro formattata su disco

Infine persisti la cartella di lavoro. Questo passaggio soddisfa l'obiettivo di **save excel file c#**.

```csharp
using System.IO;

// Define the output path – adjust as needed
string outputPath = Path.Combine(
    Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
    "StyledReport.xlsx");

// Save the workbook
workbook.Save(outputPath);

Console.WriteLine($"Workbook saved to: {outputPath}");
```

Quando apri `StyledReport.xlsx` vedrai la riga di intestazione con lo stile predefinito e ogni riga di dati colorata alternativamente in LightYellow e LightCyan.

## Esempio completo funzionante

Copia, incolla ed esegui il seguente programma autonomo:



## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Applica colori di riga alternati in Excel con C# – Guida completa](/cells/english/net/excel-colors-and-background-settings/apply-alternating-row-colors-in-excel-with-c-complete-guide/)
- [Aggiungi colore di sfondo in Excel – Stili di riga alternati in C#](/cells/english/net/excel-colors-and-background-settings/add-background-color-excel-alternating-row-styles-in-c/)
- [Come aggiungere colori di colonna alternati in Excel usando C#](/cells/english/net/excel-colors-and-background-settings/how-to-add-alternating-column-colors-in-excel-using-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}