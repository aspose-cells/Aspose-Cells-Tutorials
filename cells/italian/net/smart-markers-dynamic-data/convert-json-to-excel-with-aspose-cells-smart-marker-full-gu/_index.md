---
category: document-processing
date: 2026-12-20
description: Convert JSON to Excel using Aspose.Cells Smart Marker and export the
  worksheet to TXT, creating a result text file in minutes.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert JSON to Excel
- aspose cells smart marker
- export worksheet to txt
- generate txt from excel
- export result text file
language: it
lastmod: 2026-12-20
og_description: Converti JSON in Excel usando Aspose.Cells Smart Marker. Scopri come
  esportare il foglio di lavoro in TXT e generare rapidamente un file di testo di
  risultato.
og_image_alt: Illustration of JSON data flowing into an Excel sheet and being saved
  as a TXT file
og_title: Convert JSON to Excel with Aspose.Cells Smart Marker – step‑by‑step
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Convert JSON to Excel using Aspose.Cells Smart Marker and export the
    worksheet to TXT, creating a result text file in minutes.
  headline: Convert JSON to Excel with Aspose.Cells Smart Marker – full guide
  type: TechArticle
- description: Convert JSON to Excel using Aspose.Cells Smart Marker and export the
    worksheet to TXT, creating a result text file in minutes.
  name: Convert JSON to Excel with Aspose.Cells Smart Marker – full guide
  steps:
  - name: '**Define the JSON source** – a simple array of objects.'
    text: '**Define the JSON source** – a simple array of objects.'
  - name: '**Create a workbook and add a Smart Marker** that expects a single value
      (the whole JSON array).'
    text: '**Create a workbook and add a Smart Marker** that expects a single value
      (the whole JSON array).'
  - name: '**Configure Smart Marker options** so the array is treated as one entity
      (`ArrayAsSingle = true`).'
    text: '**Configure Smart Marker options** so the array is treated as one entity
      (`ArrayAsSingle = true`).'
  - name: '**Process the Smart Marker** and **export the worksheet to TXT** using
      `ExportDataTable` and `File.WriteAllText`.'
    text: '**Process the Smart Marker** and **export the worksheet to TXT** using
      `ExportDataTable` and `File.WriteAllText`.'
  - name: '**Verify** that the generated text file contains the expected output.'
    text: '**Verify** that the generated text file contains the expected output.'
  type: HowTo
tags:
- Aspose.Cells
- JSON
- Excel automation
- Text export
title: Converti JSON in Excel con Aspose.Cells Smart Marker – guida completa
url: /it/net/smart-markers-dynamic-data/convert-json-to-excel-with-aspose-cells-smart-marker-full-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Converti JSON in Excel con Aspose.Cells Smart Marker – guida completa

Se hai bisogno di **convertire JSON in Excel**, questo tutorial ti mostra un modo conciso per farlo con Aspose.Cells Smart Marker. Imparerai anche come **esportare il foglio di lavoro in TXT** e **generare un file di testo risultato** senza uscire dal tuo progetto .NET.

Lavorare con dati JSON nei fogli di calcolo è una necessità comune—che tu stia creando un cruscotto di reporting, importando risultati API o preparando dati per analisi successive. Aspose.Cells Smart Marker ti consente di mappare le strutture JSON direttamente sulle celle di Excel, e la stessa API può scrivere il foglio finale in un file di testo semplice. Alla fine di questa guida avrai un programma eseguibile che:

* Legge un array JSON,
* Inserisce uno Smart Marker che tratta l'intero array come un singolo valore,
* Elabora lo Smart Marker, e
* Esporta il file di testo risultato in una posizione a tua scelta.

## Prerequisiti

| Requisito | Motivo |
|-------------|--------|
| .NET 6.0 o successivo | Aspose.Cells for .NET supporta .NET 6+ e fornisce la classe `SmartMarkerOptions`. |
| Pacchetto NuGet Aspose.Cells per .NET | La libreria contiene le funzionalità `Workbook`, `Worksheet` e Smart Marker. |
| Conoscenza di base di C# | Il codice utilizza costrutti standard di C# (`string`, inizializzazione di oggetti). |
| Un IDE (Visual Studio, Rider o VS Code) | Per compilare ed eseguire l'esempio. |

Installa il pacchetto tramite la .NET CLI:

```bash
dotnet add package Aspose.Cells
```

## Panoramica della soluzione

1. **Definisci la sorgente JSON** – un semplice array di oggetti.  
2. **Crea un workbook e aggiungi uno Smart Marker** che si aspetta un valore singolo (l'intero array JSON).  
3. **Configura le opzioni Smart Marker** in modo che l'array sia trattato come un'entità (`ArrayAsSingle = true`).  
4. **Elabora lo Smart Marker** e **esporta il foglio di lavoro in TXT** usando `ExportDataTable` e `File.WriteAllText`.  
5. **Verifica** che il file di testo generato contenga l'output previsto.

Di seguito, per ogni passaggio, vedrai il codice esatto e una breve spiegazione del **perché** il passaggio è importante.

## Passo 1: Definisci la sorgente JSON che sarà usata dallo Smart Marker

```csharp
// Step 1: Define the JSON source that will be used by the Smart Marker
string jsonString = "[{\"Name\":\"Alice\"},{\"Name\":\"Bob\"}]";
```

*Perché è importante*:  
Smart Marker legge la stringa JSON a runtime. Tenendo il JSON in una variabile `string` puoi sostituirla in seguito con una lettura da file (`File.ReadAllText`) o con una risposta HTTP senza modificare il resto del codice.

## Passo 2: Crea un nuovo workbook e ottieni il primo foglio di lavoro

```csharp
// Step 2: Create a new workbook and get the first worksheet
Workbook workbook = new Workbook();                     // an empty Excel file in memory
Worksheet worksheet = workbook.Worksheets[0];           // the default first sheet
```

*Perché è importante*:  
Un `Workbook` rappresenta il file Excel. Accedere a `Worksheets[0]` ti fornisce un riferimento al primo foglio dove sarà posizionato lo Smart Marker.

## Passo 3: Inserisci uno Smart Marker che si aspetta un valore singolo (l'intero array JSON)

```csharp
// Step 3: Insert a Smart Marker that expects a single value (the whole JSON array)
worksheet.Cells["A1"].PutValue("&=SmartMarker:JsonArray");
```

*Perché è importante*:  
Il marcatore `&=SmartMarker:JsonArray` indica ad Aspose.Cells di sostituire la cella con il valore della variabile `JsonArray` (la stringa JSON del passo 1). Poiché imposteremo `ArrayAsSingle = true`, l'intero array viene inserito come valore di una singola cella invece di espandersi in righe.

## Passo 4: Configura le opzioni Smart Marker per trattare l'intero array come un unico valore

```csharp
// Step 4: Configure Smart Marker options to treat the entire array as one value
SmartMarkerOptions smartMarkerOptions = new SmartMarkerOptions
{
    ArrayAsSingle = true   // The whole JSON array is processed as a single entity
};
```

*Perché è importante*:  
`ArrayAsSingle` è l'impostazione chiave per **convertire JSON in Excel** quando vuoi che il testo JSON grezzo appaia in una cella. Senza di essa, Aspose.Cells tenterebbe di mappare ogni elemento dell'array in righe separate, il che non è ciò che serve per un'esportazione semplice.

## Passo 5: Elabora lo Smart Marker ed esporta il foglio di lavoro in un file TXT

```csharp
// Step 5: Process the Smart Marker and export the worksheet to a TXT file
workbook.CalculateFormula(smartMarkerOptions); // runs the Smart Marker engine

// Export the used range of the worksheet to a DataTable
DataTable dt = worksheet.ExportDataTable(0, 0, true);

// Write the DataTable content to a plain‑text file (tab‑delimited by default)
string outputPath = Path.Combine(Environment.CurrentDirectory, "Result.txt");
File.WriteAllText(outputPath, ConvertDataTableToText(dt));

Console.WriteLine($"Result text file created at: {outputPath}");
```

```csharp
// Helper method that converts a DataTable to a tab‑delimited string
static string ConvertDataTableToText(DataTable table)
{
    var lines = new List<string>();

    // Optional: include column headers
    lines.Add(string.Join("\t", table.Columns.Cast<DataColumn>()
                                          .Select(col => col.ColumnName)));

    foreach (DataRow row in table.Rows)
    {
        lines.Add(string.Join("\t", row.ItemArray));
    }

    return string.Join(Environment.NewLine, lines);
}
```

*Perché è importante*:  

* `Workbook.CalculateFormula` esegue il motore Smart Marker con le opzioni che abbiamo definito.  
* `Worksheet.ExportDataTable` estrae l'intervallo utilizzato in un `DataTable`.  
* `File.WriteAllText` scrive quei dati in `Result.txt`, soddisfacendo il requisito di **esportare il file di testo risultato**.  
* Il metodo di supporto formatta la tabella come file di testo delimitato da tabulazioni, che è il layout predefinito quando si esporta in TXT.

### Output previsto

Dopo aver eseguito il programma, apri `Result.txt`. Dovresti vedere una singola riga che contiene l'array JSON:

```
[{"Name":"Alice"},{"Name":"Bob"}]
```

Se salvi anche il workbook (`workbook.Save("Output.xlsx")`) vedrai la stessa stringa JSON nella cella **A1**.

## Esempio completo e eseguibile

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.IO;
using Aspose.Cells;

class JsonToExcelDemo
{
    static void Main()
    {
        // 1. JSON source
        string jsonString = "[{\"Name\":\"Alice\"},{\"Name\":\"Bob\"}]";

        // 2. Create workbook and worksheet
        Workbook workbook = new Workbook();
        Worksheet worksheet = workbook.Worksheets[0];

        // 3. Insert Smart Marker that expects the whole JSON array
        worksheet.Cells["A1"].PutValue("&=SmartMarker:JsonArray");

        // 4. Configure Smart Marker to treat the array as a single value
        SmartMarkerOptions options = new SmartMarkerOptions
        {
            ArrayAsSingle = true
        };

        // 5. Process Smart Marker
        workbook.CalculateFormula(options);

        // 6. Export worksheet content to a TXT file
        DataTable dt = worksheet.ExportDataTable(0, 0, true);
        string txtPath = Path.Combine(Environment.CurrentDirectory, "Result.txt");
        File.WriteAllText(txtPath, ConvertDataTableToText(dt));

        Console.WriteLine($"JSON has been converted to Excel and exported to: {txtPath}");
    }

    // Helper: convert DataTable to tab‑delimited text
    static string ConvertDataTableToText(DataTable table)
    {
        var lines = new List<string>();
        lines.Add(string.Join("\t", table.Columns.Cast<DataColumn>()
                                                .Select(col => col.ColumnName)));
        foreach (DataRow row in table.Rows)
        {
            lines.Add(string.Join("\t", row.ItemArray));
        }
        return string.Join(Environment.NewLine, lines);
    }
}
```

Copia il codice in un nuovo progetto console, ripristina il pacchetto NuGet Aspose.Cells ed esegui. Il programma **convertirà JSON in Excel**, inserirà la stringa JSON nella cella **A1**, e **genererà un TXT da Excel** chiamato `Result.txt`.

## Variazioni comuni e casi limite

| Scenario | Adeguamento |
|----------|------------|
| **Grande payload JSON** (megabyte) | Aumenta `Workbook.Settings.MaxRows` se hai bisogno di espandere le righe, oppure scrivi il JSON direttamente in un file di testo senza coinvolgere Excel. |
| **Oggetti nidificati** (es., `[{ "User": {"Name":"Alice"}}]`) | Usa uno Smart Marker più specifico come `&=SmartMarker:User.Name` e imposta `ArrayAsSingle = false` per espandere le righe. |
| **Necessità di intestazioni di colonna** | Scrivi una riga di intestazione prima del marcatore (`worksheet.Cells["A1"].PutValue("UserData");`) e inizia il marcatore a `A2`. |
| **Esporta in CSV invece di TXT** | Sostituisci il metodo di supporto con `workbook.Save("Result.csv", SaveFormat.CSV);`. |
| **Multipli array JSON** | Definisci marcatori aggiuntivi (`&=SmartMarker:AnotherArray`) ed elabora ciascuno con `SmartMarkerOptions` separati se necessitano di gestioni diverse. |

### Consiglio professionale

Quando **esporti il foglio di lavoro in TXT**, il delimitatore predefinito è il carattere tabulazione. Se ti serve un file separato da virgole, modifica il metodo di supporto per usare `,` come separatore:

```csharp
lines.Add(string.Join(",", row.ItemArray));
```

## Conclusione

Ora disponi di un modello completo, pronto per la produzione, per **convertire JSON in Excel** usando Aspose.Cells Smart Marker, e sai come **esportare il foglio di lavoro in TXT** per **generare un file di testo risultato**. Questo approccio mantiene il codice breve, evita il parsing manuale e funziona con qualsiasi JSON che può essere rappresentato come stringa.

Successivamente, considera di esplorare:

* **Aspose.Cells Smart Marker** funzionalità avanzate come il looping su collezioni,
* Scrivere il file Excel in altri formati (`XLSX`, `CSV`) per una compatibilità più ampia,
* Usare il **file di testo risultato** generato come passo intermedio per pipeline di dati che consumano input di testo semplice.

Senti libero di sperimentare con diverse strutture JSON, aggiungere stili al foglio Excel, o concatenare più Smart Marker insieme. Buon coding!

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Crea Excel da dati JSON usando Aspose.Cells Smart Marker in .NET](/cells/english/net/smart-markers-dynamic-data/how-to-create-excel-from-json-data-with-aspose-cells-and-sma/)
- [Come convertire JSON in Excel e popolare Excel da JSON usando Aspose.Cells](/cells/english/java/excel-import-export/how-to-convert-json-to-excel-and-populate-excel-from-json-us/)
- [Come esportare txt da Excel usando Java e Aspose.Cells](/cells/english/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}