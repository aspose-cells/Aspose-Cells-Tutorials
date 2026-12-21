---
category: general
date: 2026-12-20
description: Save excel file c# and apply alternating row colors by importing a DataTable
  and styling rows in just a few steps.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save excel file c#
- apply alternating row colors
- import datatable to excel
- generate excel with alternating colors
- how to set row background color
language: pl
lastmod: 2026-12-20
og_description: Save excel file c# and instantly add alternating row colors. Learn
  to import a DataTable, style rows, and generate a styled workbook.
og_image_alt: C# console app saving an Excel workbook with alternating row colors
og_title: Zapisz plik Excel w C# – szybki przewodnik po naprzemiennych kolorach wierszy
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
title: Zapisz plik Excel w C# z naprzemiennymi kolorami wierszy
url: /pl/net/excel-colors-and-background-settings/save-excel-file-c-with-alternating-row-colors/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Zapisz plik Excel c# z naprzemiennymi kolorami wierszy

Jeśli potrzebujesz **save excel file c#** i ułatwić czytelność wierszy, ten przewodnik pokazuje, jak zaimportować `DataTable`, zastosować naprzemienne kolory tła i zapisać skoroszyt na dysku. Zobaczysz kompletny, uruchamialny przykład, który używa wyłącznie Aspose.Cells i podstawowych API .NET.

Eksportowanie danych tabelarycznych do Excela jest częstym zadaniem w raportowaniu, analizie i funkcjach pobierania przez użytkownika. Po zakończeniu tego samouczka będziesz w stanie **import datatable to excel**, **apply alternating row colors** i **save excel file c#** jednym wywołaniem metody.

## Wymagania wstępne

* .NET 6.0 lub nowszy zainstalowany.  
* Licencja Aspose.Cells dla .NET (bezpłatna wersja próbna działa w środowisku deweloperskim).  
* Podstawowa znajomość `DataTable`.  
* Visual Studio 2022 lub dowolne IDE kompatybilne z C#.

## Krok 1: Skonfiguruj projekt i dodaj Aspose.Cells

Utwórz projekt konsolowy i dodaj pakiet NuGet Aspose.Cells:

```bash
dotnet new console -n ExcelStyler
cd ExcelStyler
dotnet add package Aspose.Cells
```

Pakiet dostarcza `Workbook`, `Style` oraz powiązane typy potrzebne do **save excel file c#** z niestandardowym formatowaniem.

## Krok 2: Przygotuj przykładową DataTable

Dla demonstracji tworzymy małą `DataTable`. W razie potrzeby zamień ją na własne źródło danych.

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

## Krok 3: Utwórz skoroszyt i zdefiniuj style wierszy

Sednem **how to set row background color** jest budowanie `Style[]`, które naprzemiennie używa dwóch odcieni. Aspose.Cells pozwala utworzyć nowy obiekt `Style` dla każdego wiersza i dostosować jego wypełnienie.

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

**Dlaczego to działa**

* `CreateStyle()` zwraca odizolowany styl, który nie wpłynie na inne komórki.  
* Ustawienie `ForegroundColor` wraz z `Pattern = BackgroundType.Solid` wypełnia tło komórki.  
* Operacja modulo (`i % 2`) tworzy naprzemienny efekt wymagany dla **apply alternating row colors**.

## Krok 4: Zaimportuj DataTable z tablicą stylów

Teraz zaimportuj dane do pierwszego arkusza, dołączając wcześniej zbudowaną tablicę stylów. Przeciążenie `ImportDataTable` przyjmujące `Style[]` stosuje każdy styl do odpowiedniego wiersza.

```csharp
// Import the DataTable into the first worksheet, applying the style array
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells.ImportDataTable(dataTable, true, "A1", rowStyles);
```

Kluczowe punkty:

* `true` informuje Aspose.Cells, aby zapisał nagłówki kolumn.  
* `"A1"` oznacza lewą górną komórkę, w której zaczynają się dane.  
* Dostarczenie `rowStyles` zapewnia, że każdy zaimportowany wiersz otrzyma właściwy kolor tła.

## Krok 5: Zapisz sformatowany skoroszyt na dysku

Na koniec zapisz skoroszyt. Ten krok spełnia cel **save excel file c#**.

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

Po otwarciu `StyledReport.xlsx` zobaczysz wiersz nagłówka z domyślnym formatowaniem oraz każdy wiersz danych pomalowany naprzemiennie na LightYellow i LightCyan.

## Pełny działający przykład

Skopiuj, wklej i uruchom poniższy samodzielny program:



## Co powinieneś nauczyć się dalej?

Poniższe samouczki obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każde źródło zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Zastosuj naprzemienne kolory wierszy w Excelu z C# – Kompletny przewodnik](/cells/english/net/excel-colors-and-background-settings/apply-alternating-row-colors-in-excel-with-c-complete-guide/)
- [Dodaj kolor tła w Excelu – Naprzemienne style wierszy w C#](/cells/english/net/excel-colors-and-background-settings/add-background-color-excel-alternating-row-styles-in-c/)
- [Jak dodać naprzemienne kolory kolumn w Excelu przy użyciu C#](/cells/english/net/excel-colors-and-background-settings/how-to-add-alternating-column-colors-in-excel-using-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}