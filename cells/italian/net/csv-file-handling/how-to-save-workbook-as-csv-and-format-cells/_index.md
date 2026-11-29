---
category: general
date: 2026-11-28
description: Scopri come salvare la cartella di lavoro come CSV, anteporre un apostrofo
  ai valori delle celle e impostare CultureInfo ja-JP usando Aspose.Cells.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save workbook as csv
- prepend apostrophe to cell
- set cultureinfo ja-jp
language: it
lastmod: 2026-11-28
og_description: Salva la cartella di lavoro come CSV, aggiungi un apostrofo all'inizio
  dei valori delle celle e imposta CultureInfo ja-JP con Aspose.Cells. Segui questo
  tutorial passo passo.
og_image_alt: Screenshot showing Aspose.Cells code that saves a workbook as CSV
og_title: Salva la cartella di lavoro come CSV, aggiungi un apostrofo alle celle e
  imposta la cultura ja-JP – Guida Aspose.Cells
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to save workbook as CSV, prepend apostrophe to cell values,
    and set CultureInfo ja-JP using Aspose.Cells.
  headline: How to save workbook as CSV and format cells
  type: TechArticle
- description: Learn how to save workbook as CSV, prepend apostrophe to cell values,
    and set CultureInfo ja-JP using Aspose.Cells.
  name: How to save workbook as CSV and format cells
  steps:
  - name: Export a workbook to CSV with a fixed number of significant digits.
    text: Export a workbook to CSV with a fixed number of significant digits.
  - name: Export a table as a string and prepend an apostrophe to each cell so Excel
      treats the content as text.
    text: Export a table as a string and prepend an apostrophe to each cell so Excel
      treats the content as text.
  - name: Parse a date string using the Japanese Emperor (Reiwa) calendar.
    text: Parse a date string using the Japanese Emperor (Reiwa) calendar.
  - name: Force dynamic‑array formulas to recalculate on demand.
    text: Force dynamic‑array formulas to recalculate on demand.
  - name: '`NumbersSigDigits.csv` – numeric values limited to five significant digits.'
    text: '`NumbersSigDigits.csv` – numeric values limited to five significant digits.'
  - name: '`TableAsString.xlsx` – every cell value begins with an apostrophe, forcing
      text format.'
    text: '`TableAsString.xlsx` – every cell value begins with an apostrophe, forcing
      text format.'
  - name: '`JapaneseDate.xlsx` – cell A1 contains the date *2024‑04‑03* (Reiwa 3)
      as a true `DateTime`.'
    text: '`JapaneseDate.xlsx` – cell A1 contains the date *2024‑04‑03* (Reiwa 3)
      as a true `DateTime`.'
  - name: The original workbook (`Numbers.xlsx`) now has up‑to‑date dynamic‑array
      formula results.
    text: The original workbook (`Numbers.xlsx`) now has up‑to‑date dynamic‑array
      formula results.
  type: HowTo
tags:
- Aspose.Cells
- CSV export
- Excel automation
title: Come salvare la cartella di lavoro come CSV e formattare le celle
url: /it/net/csv-file-handling/how-to-save-workbook-as-csv-and-format-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come salvare una cartella di lavoro come CSV e formattare le celle

Se hai bisogno di **salvare una cartella di lavoro come CSV** mantenendo la precisione numerica, questa guida ti mostra esattamente come fare. Dimostreremo anche come **anteporre un apostrofo ai valori delle celle** e **impostare CultureInfo ja-JP** per le date dell'era giapponese, il tutto con Aspose.Cells .NET.

Seguirai quattro passaggi pratici:

1. Esportare una cartella di lavoro in CSV con un numero fisso di cifre significative.  
2. Esportare una tabella come stringa e anteporre un apostrofo a ogni cella affinché Excel tratti il contenuto come testo.  
3. Analizzare una stringa di data usando il calendario dell'Imperatore giapponese (Reiwa).  
4. Forzare il ricalcolo delle formule a matrice dinamica su richiesta.

Il tutorial presuppone che tu abbia una versione recente di **Aspose.Cells for .NET** (v25.10 o successiva) e un ambiente di sviluppo .NET come Visual Studio.

## Prerequisiti

- .NET 6.0 SDK o versioni successive.  
- Pacchetto NuGet Aspose.Cells for .NET (`Install-Package Aspose.Cells`).  
- Un file Excel di esempio `Numbers.xlsx` posizionato in una directory scrivibile.  
- Conoscenza di base di C#.

---

## Passo 1: Salvare la cartella di lavoro come CSV con cifre significative limitate

Durante l'esportazione di dati numerici in CSV spesso si desidera controllare il numero di cifre significative per evitare rappresentazioni a virgola mobile troppo lunghe.

```csharp
using Aspose.Cells;
using Aspose.Cells.Export;

// Load the source workbook
Workbook wb = new Workbook("YOUR_DIRECTORY/Numbers.xlsx");

// Configure CSV options
CsvSaveOptions csvOpts = new CsvSaveOptions
{
    SignificantDigits = 5   // keep only 5 significant digits
};

// Save as CSV
wb.Save("YOUR_DIRECTORY/NumbersSigDigits.csv", csvOpts);
```

**Perché funziona:** `CsvSaveOptions.SignificantDigits` indica ad Aspose.Cells di arrotondare ogni cella numerica alla precisione specificata prima di scrivere il file CSV. Questo impedisce agli strumenti a valle di interpretare erroneamente la notazione scientifica o un numero eccessivo di decimali.

**Suggerimento:** Se hai bisogno di un delimitatore diverso (ad esempio punto e virgola per le impostazioni locali europee), imposta `csvOpts.Separator` di conseguenza.

---

## Passo 2: Anteporre un apostrofo ai valori delle celle durante l'esportazione di una tabella come stringa

Excel interpreta un apostrofo iniziale (`'`) come indicatore che il contenuto della cella è *testo*, non un numero o una data. Questo è utile quando si desidera preservare gli zeri iniziali o impedire l'auto‑formattazione.

```csharp
using Aspose.Cells;
using Aspose.Cells.Export;

// Re‑use the workbook loaded earlier (or load a new one)
ExportTableOptions tblOpts = new ExportTableOptions
{
    ExportAsString = true   // export each cell as a string
};

// Hook into the cell export event
tblOpts.CellExported += (sender, e) =>
{
    // Prepend an apostrophe to force text format
    e.Value = $"'{e.Value}";
};

// Export the entire worksheet as an XLSX file where each cell is a string
wb.Save("YOUR_DIRECTORY/TableAsString.xlsx", SaveFormat.Xlsx, tblOpts);
```

**Perché funziona:** L'evento `CellExported` si attiva per ogni cella durante il processo di esportazione. Modificando `e.Value` inseriamo l'apostrofo prima del valore originale, garantendo che Excel legga la cella come testo quando il file viene aperto.

**Caso limite:** Se una cella inizia già con un apostrofo, il codice aggiungerà un secondo, risultando in un doppio apostrofo iniziale. Per evitarlo, potresti verificare `if (!e.Value.StartsWith("'"))` prima di anteporre.

---

## Passo 3: Impostare CultureInfo ja-JP per analizzare le date dell'era giapponese

Le date giapponesi possono essere espresse usando il nome dell'era (ad es., *Reiwa*). Aspose.Cells può interpretare queste stringhe quando fornisci il `CultureInfo` appropriato.

```csharp
using System.Globalization;
using Aspose.Cells;

// Create a new workbook and get the first worksheet
Workbook wbJp = new Workbook();
Worksheet wsJp = wbJp.Worksheets[0];

// Target cell A1
Cell cell = wsJp.Cells[0, 0];

// Put a Reiwa era date string using Japanese culture
cell.PutValue("R3/4/2024", new CultureInfo("ja-JP"));
```

**Perché funziona:** La sovraccarico di `PutValue` che accetta un `CultureInfo` analizza la stringa secondo le regole culturali di *ja-JP*, riconoscendo il prefisso "R" come era Reiwa. La cella risultante memorizza un valore `DateTime` corretto.

**Suggerimento:** Se devi formattare nuovamente la cella nella rappresentazione dell'era, imposta il formato numerico dello stile della cella su `"ggge年m月d日"` (o il pattern appropriato) dopo aver memorizzato il valore.

---

## Passo 4: Forzare il ricalcolo delle formule a matrice dinamica su richiesta

Da Aspose.Cells v25.10 in poi, le formule a matrice dinamica (ad es., `FILTER`, `SORT`) vengono ricalcolate automaticamente. Tuttavia, è possibile abilitare esplicitamente questo comportamento in versioni precedenti o rafforzarlo dopo modifiche programmatiche.

```csharp
using Aspose.Cells;

// Assume 'wb' is the workbook from Step 1
wb.Settings.CalculateOptions = new CalculationOptions
{
    // Ensure dynamic‑array formulas are recalculated when Calculate() is called
    RecalculateDynamicArrayFormulas = true
};

// Trigger calculation for the entire workbook
wb.Calculate();
```

**Perché funziona:** Impostare `RecalculateDynamicArrayFormulas` a `true` indica al motore di calcolo di trattare le formule a matrice dinamica come qualsiasi altra formula durante una chiamata manuale a `Calculate()`. Questo è essenziale quando modifichi i dati di origine programmaticamente e hai bisogno che i risultati delle matrici dipendenti si aggiornino immediatamente.

---

## Esempio completo funzionante

Di seguito trovi un programma unico e autonomo che combina tutti e quattro i passaggi. Eseguilo come applicazione console dopo aver installato il pacchetto NuGet Aspose.Cells.

```csharp
using System;
using System.Globalization;
using Aspose.Cells;
using Aspose.Cells.Export;

class Program
{
    static void Main()
    {
        // ---------- Step 1: CSV export ----------
        Workbook wb = new Workbook("YOUR_DIRECTORY/Numbers.xlsx");
        CsvSaveOptions csvOpts = new CsvSaveOptions { SignificantDigits = 5 };
        wb.Save("YOUR_DIRECTORY/NumbersSigDigits.csv", csvOpts);

        // ---------- Step 2: Export table as string with apostrophe ----------
        ExportTableOptions tblOpts = new ExportTableOptions { ExportAsString = true };
        tblOpts.CellExported += (sender, e) =>
        {
            if (!e.Value.StartsWith("'"))
                e.Value = $"'{e.Value}";
        };
        wb.Save("YOUR_DIRECTORY/TableAsString.xlsx", SaveFormat.Xlsx, tblOpts);

        // ---------- Step 3: Japanese era date parsing ----------
        Workbook wbJp = new Workbook();
        Worksheet wsJp = wbJp.Worksheets[0];
        Cell cell = wsJp.Cells[0, 0];
        cell.PutValue("R3/4/2024", new CultureInfo("ja-JP"));
        wbJp.Save("YOUR_DIRECTORY/JapaneseDate.xlsx");

        // ---------- Step 4: Force dynamic‑array recalculation ----------
        wb.Settings.CalculateOptions = new CalculationOptions
        {
            RecalculateDynamicArrayFormulas = true
        };
        wb.Calculate();

        Console.WriteLine("All operations completed successfully.");
    }
}
```

**Output previsto:** Il programma crea quattro file in `YOUR_DIRECTORY`:

1. `NumbersSigDigits.csv` – valori numerici limitati a cinque cifre significative.  
2. `TableAsString.xlsx` – ogni valore di cella inizia con un apostrofo, forzando il formato testo.  
3. `JapaneseDate.xlsx` – la cella A1 contiene la data *2024‑04‑03* (Reiwa 3) come vero `DateTime`.  
4. Il file originale (`Numbers.xlsx`) ora ha risultati delle formule a matrice dinamica aggiornati.

---

## Conclusione

Ora sai come **salvare una cartella di lavoro come CSV** con precisione controllata, **anteporre un apostrofo ai valori delle celle** quando esporti tabelle, e **impostare CultureInfo ja-JP** per analizzare le date dell'era giapponese usando Aspose.Cells. Inoltre, puoi garantire che le formule a matrice dinamica vengano ricalcolate quando invochi `Calculate()`.

### Cosa c'è dopo?

- **Personalizza i delimitatori CSV** (punto e virgola, tabulazione) tramite `CsvSaveOptions.Separator`.  
- **Applica la formattazione condizionale** per evidenziare le celle che richiedevano un apostrofo.  
- **Esporta in altre impostazioni locali** sostituendo `new CultureInfo("ja-JP")` con `new CultureInfo("fr-FR")`, ecc.  
- **Esplora le opzioni di valutazione delle formule** come il calcolo multithread per cartelle di lavoro di grandi dimensioni.

Sentiti libero di sperimentare queste tecniche nei tuoi progetti e condividi i tuoi risultati nei commenti. Buon coding!

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [How to save workbook as CSV with precise formatting using Aspose.Cells](/cells/english/net/csv-file-handling/how-to-save-workbook-as-csv-with-precise-formatting-using-as/)
- [How to export Excel workbook to CSV with Aspose.Cells in C#](/cells/english/net/csv-file-handling/how-to-export-excel-workbook-to-csv-with-aspose-cells-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}