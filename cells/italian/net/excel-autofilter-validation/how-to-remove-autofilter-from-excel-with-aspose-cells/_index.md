---
category: general
date: 2026-12-28
description: Rimuovere l'autofiltro da Excel usando C# e Aspose.Cells. Scopri come
  eliminare l'autofiltro, disattivare l'autofiltro e cancellare il filtro della tabella
  Excel in pochi semplici passaggi.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from excel
- how to delete autofilter
- turn off autofilter
- delete excel table filter
language: it
lastmod: 2026-12-28
og_description: Rimuovi l'autofiltro da Excel istantaneamente. Segui questa guida
  per eliminare l'autofiltro, disattivare l'autofiltro e pulire le tabelle Excel usando
  Aspose.Cells.
og_image_alt: Screenshot showing Excel worksheet after remove autofilter from excel
og_title: Rimuovi l'autofiltro da Excel con Aspose.Cells – guida rapida C#
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: remove autofilter from excel using C# and Aspose.Cells. Learn how to
    delete autofilter, turn off autofilter, and delete excel table filter in a few
    simple steps.
  headline: How to remove autofilter from Excel with Aspose.Cells
  type: TechArticle
tags:
- Aspose.Cells
- C#
- Excel automation
title: Come rimuovere l'autofiltro da Excel con Aspose.Cells
url: /it/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-with-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come rimuovere l'autofiltro da Excel con Aspose.Cells

Se hai bisogno di **rimuovere l'autofiltro da Excel**, questa guida ti mostra una soluzione completa, pronta all'uso. Che tu stia pulendo un report, preparando dati per l'importazione, o semplicemente voglia un workbook ordinato, imparerai come eliminare l'autofiltro, disattivare l'autofiltro e cancellare il filtro di una tabella Excel usando l'API Aspose.Cells.

Il tutorial copre tutto ciò di cui hai bisogno: i pacchetti NuGet richiesti, una walkthrough passo‑a‑passo del codice e consigli per gestire casi particolari come più tabelle nello stesso foglio. Alla fine avrai un metodo C# riutilizzabile che rimuove l'interfaccia AutoFilter mantenendo intatti i dati della tabella sottostante.

## Rimuovere l'autofiltro da Excel – panoramica

Questa sezione riassume brevemente il problema e la soluzione ad alto livello. Caricherai il workbook, individuerai la tabella target, cancellerai il suo AutoFilter e salverai il file su disco. Lo stesso schema può essere applicato a qualsiasi workbook che contiene un filtro a livello di tabella.

## Prerequisiti

Prima di iniziare, assicurati di avere:

* .NET 6.0 o versioni successive (il codice funziona anche con .NET Core 3.1 e .NET Framework 4.7+)
* Visual Studio 2022 o qualsiasi IDE C# tu preferisca
* Una licenza Aspose.Cells (la valutazione gratuita è sufficiente per i test)
* Un workbook che contenga già un AutoFilter (nel esempio viene usato il file di esempio `TableWithAutoFilter.xlsx`)

## Installare Aspose.Cells

Aggiungi il pacchetto Aspose.Cells al tuo progetto:

```bash
dotnet add package Aspose.Cells
```

Oppure utilizza l'interfaccia NuGet Package Manager in Visual Studio. Il pacchetto fornisce le classi `Workbook`, `Worksheet` e `Table` necessarie per manipolare i file Excel.

## Passo 1: Caricare il workbook che contiene la tabella con un AutoFilter

```csharp
using Aspose.Cells;

// Provide the full path to the source workbook
string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";

Workbook workbook = new Workbook(sourcePath);
```

*Perché questo passo è importante*: il caricamento del workbook crea una rappresentazione in memoria del file Excel, consentendoti di ispezionare e modificare il contenuto senza aprire Excel.

## Passo 2: Accedere al foglio di lavoro che contiene la tabella

```csharp
// Index 0 refers to the first worksheet; adjust if your table is elsewhere
Worksheet worksheet = workbook.Worksheets[0];
```

Se hai più fogli di lavoro, puoi individuare quello corretto per nome:

```csharp
Worksheet worksheet = workbook.Worksheets["DataSheet"];
```

## Passo 3: Recuperare la tabella (ListObject) che vuoi pulire

```csharp
// The first ListObject on the sheet is accessed with index 0
Table table = worksheet.ListObjects[0];
```

*Consiglio*: quando un foglio contiene diverse tabelle, itera su `worksheet.ListObjects` e scegli quella il cui `DisplayName` corrisponde al tuo target.

## Passo 4: Rimuovere l'AutoFilter mantenendo intatta la tabella

```csharp
// Clear any filter criteria applied to the table
if (table.AutoFilter != null)
{
    // Remove all filter columns – this effectively turns off the AutoFilter UI
    table.AutoFilter.FilterColumns.Clear();
}
```

Il codice sopra **disattiva l'autofiltro** per la tabella selezionata senza eliminare la tabella stessa. Tutte le righe rimangono visibili e le formule che fanno riferimento alla tabella continuano a funzionare.

### Come eliminare l'autofiltro da più tabelle

```csharp
foreach (Table tbl in worksheet.ListObjects)
{
    if (tbl.AutoFilter != null)
    {
        tbl.AutoFilter.FilterColumns.Clear(); // delete autofilter for each table
    }
}
```

Il ciclo garantisce che **come eliminare l'autofiltro** da ogni tabella nel foglio venga gestito in un unico passaggio.

## Passo 5: Salvare il workbook senza l'interfaccia AutoFilter

```csharp
// Choose a new file name to avoid overwriting the original
string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";
workbook.Save(outputPath);
```

Dopo il salvataggio, aprendo `Output_NoAutoFilter.xlsx` in Excel vedrai la tabella senza alcun menu a discesa del filtro—esattamente ciò che ti aspetti quando **rimuovi l'autofiltro da excel**.

## Esempio completo, eseguibile

Di seguito trovi il programma completo che unisce tutti i passaggi. Copialo in un'applicazione console e avvialo.

```csharp
using System;
using Aspose.Cells;

namespace RemoveAutoFilterDemo
{
    class Program
    {
        static void Main()
        {
            // Paths – adjust to your environment
            string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";
            string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";

            // 1. Load workbook
            Workbook workbook = new Workbook(sourcePath);

            // 2. Get the first worksheet
            Worksheet worksheet = workbook.Worksheets[0];

            // 3. Ensure the worksheet contains at least one table
            if (worksheet.ListObjects.Count == 0)
            {
                Console.WriteLine("No tables found on the worksheet.");
                return;
            }

            // 4. Access the first table (ListObject)
            Table table = worksheet.ListObjects[0];

            // 5. Remove the AutoFilter – this **turns off autofilter** for the table
            if (table.AutoFilter != null)
            {
                table.AutoFilter.FilterColumns.Clear();
            }

            // Optional: remove autofilter from all tables on the sheet
            // foreach (Table tbl in worksheet.ListObjects)
            // {
            //     if (tbl.AutoFilter != null) tbl.AutoFilter.FilterColumns.Clear();
            // }

            // 6. Save the modified workbook
            workbook.Save(outputPath);

            Console.WriteLine($"AutoFilter removed. Saved file: {outputPath}");
        }
    }
}
```

**Output previsto**  
Quando esegui il programma, la console stampa:

```
AutoFilter removed. Saved file: C:\Data\Output_NoAutoFilter.xlsx
```

Aprendo il file Excel risultante vedrai la tabella senza frecce di filtro, confermando che l'operazione **delete excel table filter** è riuscita.

## Domande comuni e


## Cosa dovresti imparare dopo?


I tutorial seguenti trattano argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑a‑passo per aiutarti a padroneggiare ulteriori funzionalità dell'API e a esplorare approcci alternativi di implementazione nei tuoi progetti.

- [How to remove autofilter from Excel tables using C#](/cells/english/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-tables-using-c/)
- [Remove AutoFilter from Excel – Complete C# Guide](/cells/english/net/excel-autofilter-validation/remove-autofilter-from-excel-complete-c-guide/)
- [Clear filter UI in Excel with C# – Remove AutoFilter Button](/cells/english/net/excel-autofilter-validation/clear-filter-ui-in-excel-with-c-remove-autofilter-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}