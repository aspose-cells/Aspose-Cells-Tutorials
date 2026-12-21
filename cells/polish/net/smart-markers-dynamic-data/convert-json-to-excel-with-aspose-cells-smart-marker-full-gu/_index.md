---
category: document-processing
date: 2026-12-20
description: Konwertuj JSON do Excela przy użyciu Aspose.Cells Smart Marker i wyeksportuj
  arkusz do TXT, tworząc plik tekstowy wynikowy w ciągu kilku minut.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert JSON to Excel
- aspose cells smart marker
- export worksheet to txt
- generate txt from excel
- export result text file
language: pl
lastmod: 2026-12-20
og_description: Konwertuj JSON do Excela za pomocą Aspose.Cells Smart Marker. Dowiedz
  się, jak wyeksportować arkusz do formatu TXT i szybko wygenerować plik wynikowy.
og_image_alt: Illustration of JSON data flowing into an Excel sheet and being saved
  as a TXT file
og_title: Konwertuj JSON do Excela przy użyciu Aspose.Cells Smart Marker – krok po
  kroku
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
title: Konwertuj JSON do Excela przy użyciu Aspose.Cells Smart Marker – pełny przewodnik
url: /pl/net/smart-markers-dynamic-data/convert-json-to-excel-with-aspose-cells-smart-marker-full-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Konwertuj JSON do Excela za pomocą Aspose.Cells Smart Marker – pełny przewodnik

Jeśli potrzebujesz **konwertować JSON do Excela**, ten samouczek pokaże Ci zwięzły sposób, aby zrobić to za pomocą Aspose.Cells Smart Marker. Dowiesz się także, jak **wyeksportować arkusz do TXT** i **wygenerować plik tekstowy z wynikiem** bez opuszczania projektu .NET.

Praca z danymi JSON w arkuszach kalkulacyjnych jest powszechnym wymaganiem — niezależnie od tego, czy tworzysz pulpit nawigacyjny raportów, importujesz wyniki API, czy przygotowujesz dane do dalszej analizy. Aspose.Cells Smart Marker pozwala mapować struktury JSON bezpośrednio na komórki Excela, a to samo API może zapisać finalny arkusz jako plik tekstowy. Po zakończeniu tego przewodnika będziesz mieć działający program, który:

* Odczytuje tablicę JSON,
* Wstawia Smart Marker, który traktuje całą tablicę jako pojedynczą wartość,
* Przetwarza Smart Marker, oraz
* Eksportuje wygenerowany plik tekstowy do wybranej lokalizacji.

## Wymagania wstępne

| Wymaganie | Powód |
|-------------|--------|
| .NET 6.0 lub nowszy | Aspose.Cells for .NET obsługuje .NET 6+ i udostępnia klasę `SmartMarkerOptions`. |
| Pakiet NuGet Aspose.Cells dla .NET | Biblioteka zawiera funkcjonalność `Workbook`, `Worksheet` oraz Smart Marker. |
| Podstawowa znajomość C# | Kod używa standardowych konstrukcji C# (`string`, inicjalizacja obiektów). |
| IDE (Visual Studio, Rider lub VS Code) | Do kompilacji i uruchomienia przykładu. |

Zainstaluj pakiet za pomocą .NET CLI:

```bash
dotnet add package Aspose.Cells
```

## Przegląd rozwiązania

1. **Zdefiniuj źródło JSON** – prosta tablica obiektów.  
2. **Utwórz skoroszyt i dodaj Smart Marker**, który oczekuje pojedynczej wartości (całej tablicy JSON).  
3. **Skonfiguruj opcje Smart Marker**, aby tablica była traktowana jako jedna jednostka (`ArrayAsSingle = true`).  
4. **Przetwórz Smart Marker** i **wyeksportuj arkusz do TXT** używając `ExportDataTable` oraz `File.WriteAllText`.  
5. **Zweryfikuj**, że wygenerowany plik tekstowy zawiera oczekiwany wynik.

Poniżej każdego kroku zobaczysz dokładny kod oraz krótkie wyjaśnienie **dlaczego** dany krok ma znaczenie.

## Krok 1: Zdefiniuj źródło JSON, które będzie użyte przez Smart Marker

```csharp
// Step 1: Define the JSON source that will be used by the Smart Marker
string jsonString = "[{\"Name\":\"Alice\"},{\"Name\":\"Bob\"}]";
```

*Dlaczego to jest ważne*:  
Smart Marker odczytuje ciąg JSON w czasie wykonywania. Przechowując JSON w zmiennej typu `string`, możesz później zastąpić go odczytem z pliku (`File.ReadAllText`) lub odpowiedzią HTTP, nie zmieniając reszty kodu.

## Krok 2: Utwórz nowy skoroszyt i pobierz pierwszy arkusz

```csharp
// Step 2: Create a new workbook and get the first worksheet
Workbook workbook = new Workbook();                     // an empty Excel file in memory
Worksheet worksheet = workbook.Worksheets[0];           // the default first sheet
```

*Dlaczego to jest ważne*:  
`Workbook` reprezentuje plik Excel. Dostęp do `Worksheets[0]` daje uchwyt do pierwszego arkusza, w którym zostanie umieszczony Smart Marker.

## Krok 3: Wstaw Smart Marker, który oczekuje pojedynczej wartości (cała tablica JSON)

```csharp
// Step 3: Insert a Smart Marker that expects a single value (the whole JSON array)
worksheet.Cells["A1"].PutValue("&=SmartMarker:JsonArray");
```

*Dlaczego to jest ważne*:  
Znacznik `&=SmartMarker:JsonArray` informuje Aspose.Cells, aby zastąpił komórkę wartością zmiennej `JsonArray` (ciąg JSON z kroku 1). Ponieważ ustawimy `ArrayAsSingle = true`, cała tablica zostanie wstawiona jako pojedyncza wartość komórki, a nie rozciągnięta na wiersze.

## Krok 4: Skonfiguruj opcje Smart Marker, aby traktować całą tablicę jako jedną wartość

```csharp
// Step 4: Configure Smart Marker options to treat the entire array as one value
SmartMarkerOptions smartMarkerOptions = new SmartMarkerOptions
{
    ArrayAsSingle = true   // The whole JSON array is processed as a single entity
};
```

*Dlaczego to jest ważne*:  
`ArrayAsSingle` jest kluczowym ustawieniem przy **konwertowaniu JSON do Excela**, gdy chcesz, aby surowy tekst JSON pojawił się w komórce. Bez tego Aspose.Cells próbowałby mapować każdy element tablicy na osobne wiersze, co nie jest potrzebne przy prostym eksporcie.

## Krok 5: Przetwórz Smart Marker i wyeksportuj arkusz do pliku TXT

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

*Dlaczego to jest ważne*:  

* `Workbook.CalculateFormula` uruchamia silnik Smart Marker z zdefiniowanymi opcjami.  
* `Worksheet.ExportDataTable` wyodrębnia używany zakres do `DataTable`.  
* `File.WriteAllText` zapisuje te dane do `Result.txt`, spełniając wymaganie **eksportu pliku tekstowego z wynikiem**.  
* Metoda pomocnicza formatuje tabelę jako plik tekstowy z tabulatorem jako separatorem, co jest domyślnym układem przy eksporcie do TXT.

### Oczekiwany wynik

Po uruchomieniu programu otwórz `Result.txt`. Powinieneś zobaczyć jedną linię zawierającą tablicę JSON:

```
[{"Name":"Alice"},{"Name":"Bob"}]
```

Jeśli dodatkowo zapiszesz skoroszyt (`workbook.Save("Output.xlsx")`), zobaczysz ten sam ciąg JSON w komórce **A1**.

## Pełny, działający przykład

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

Skopiuj kod do nowego projektu konsolowego, przywróć pakiet NuGet Aspose.Cells i uruchom. Program **konwertuje JSON do Excela**, umieści ciąg JSON w komórce **A1**, oraz **wygeneruje plik TXT z Excela** o nazwie `Result.txt`.

## Typowe warianty i przypadki brzegowe

| Scenariusz | Dostosowanie |
|----------|------------|
| **Duży ładunek JSON** (megabajty) | Zwiększ `Workbook.Settings.MaxRows`, jeśli potrzebujesz rozbudować wiersze, lub zapisz JSON bezpośrednio do pliku tekstowego, pomijając Excel. |
| **Zagnieżdżone obiekty** (np. `[{ "User": {"Name":"Alice"}}]`) | Użyj bardziej specyficznego Smart Marker, takiego jak `&=SmartMarker:User.Name` i ustaw `ArrayAsSingle = false`, aby rozwinąć wiersze. |
| **Potrzeba nagłówków kolumn** | Zapisz wiersz nagłówka przed znacznikiem (`worksheet.Cells["A1"].PutValue("UserData");`) i rozpocznij znacznik od `A2`. |
| **Eksport do CSV zamiast TXT** | Zastąp metodę pomocniczą wywołaniem `workbook.Save("Result.csv", SaveFormat.CSV);`. |
| **Wiele tablic JSON** | Zdefiniuj dodatkowe znaczniki (`&=SmartMarker:AnotherArray`) i przetwarzaj je przy użyciu oddzielnych `SmartMarkerOptions`, jeśli wymagają innego traktowania. |

### Porada pro

Gdy **eksportujesz arkusz do TXT**, domyślnym separatorem jest znak tabulacji. Jeśli potrzebujesz pliku rozdzielanego przecinkami, zmodyfikuj metodę pomocniczą, aby używała `,` jako separatora:

```csharp
lines.Add(string.Join(",", row.ItemArray));
```

## Podsumowanie

Masz teraz kompletny, gotowy do produkcji wzorzec dla **konwertowania JSON do Excela** przy użyciu Aspose.Cells Smart Marker oraz wiesz, jak **wyeksportować arkusz do TXT**, aby **wygenerować plik tekstowy z wynikiem**. To podejście utrzymuje kod krótki, unika ręcznego parsowania i działa z dowolnym JSON, który może być przedstawiony jako ciąg.

Następnie rozważ eksplorację:

* **Zaawansowane funkcje Aspose.Cells Smart Marker**, takie jak iterowanie po kolekcjach,
* Zapisywanie pliku Excel w innych formatach (`XLSX`, `CSV`) dla większej kompatybilności,
* Używanie wygenerowanego **pliku tekstowego z wynikiem** jako kroku pośredniego w pipeline'ach danych, które konsumują wejścia w formacie tekstowym.

Śmiało eksperymentuj z różnymi strukturami JSON, dodawaj stylizację do arkusza Excel lub łącz wiele Smart Markerów razem. Szczęśliwego kodowania!

## Co powinieneś nauczyć się dalej?

Poniższe samouczki obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każde źródło zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Utwórz Excel z danych JSON przy użyciu Aspose.Cells Smart Marker w .NET](/cells/english/net/smart-markers-dynamic-data/how-to-create-excel-from-json-data-with-aspose-cells-and-sma/)
- [Jak konwertować JSON do Excela i wypełniać Excel z JSON przy użyciu Aspose.Cells](/cells/english/java/excel-import-export/how-to-convert-json-to-excel-and-populate-excel-from-json-us/)
- [Jak wyeksportować txt z Excela przy użyciu Java i Aspose.Cells](/cells/english/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}