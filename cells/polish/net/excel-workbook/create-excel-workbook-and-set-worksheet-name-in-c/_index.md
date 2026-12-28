---
category: general
date: 2026-12-28
description: Utwórz skoroszyt Excel w C# i nazwij arkusz Excel, jednocześnie zapisując
  niestandardowe metadane. Postępuj zgodnie z tym przewodnikiem krok po kroku, aby
  wygenerować plik XLSB.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook
- set worksheet name
- name excel worksheet
- create worksheet with name
- write custom metadata
language: pl
lastmod: 2026-12-28
og_description: Utwórz skoroszyt Excela w C# i nazwij arkusz Excela, zapisując przy
  tym niestandardowe metadane. Ten samouczek pokazuje kompletną, działającą wersję
  rozwiązania.
og_image_alt: Create excel workbook illustration showing a saved XLSB file with custom
  metadata
og_title: Utwórz skoroszyt Excel i ustaw nazwę arkusza w C# – pełny przewodnik
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Create excel workbook in C# and name excel worksheet while writing
    custom metadata. Follow this step‑by‑step guide to generate an XLSB file.
  headline: Create excel workbook and set worksheet name in C#
  type: TechArticle
- description: Create excel workbook in C# and name excel worksheet while writing
    custom metadata. Follow this step‑by‑step guide to generate an XLSB file.
  name: Create excel workbook and set worksheet name in C#
  steps:
  - name: Expected result
    text: '* A file named `output.xlsb` appears in the specified directory. * Opening
      the file in Excel shows a single sheet titled **DataSheet**. * In **File → Info
      → Properties → Advanced Properties → Custom**, you’ll find the two custom properties
      (`ReportId` = 12345, `GeneratedBy` = MyApp).'
  - name: Adding multiple worksheets with specific names
    text: 'If your report needs several sheets, repeat the `Add` method:'
  - name: Handling existing files
    text: Attempting to overwrite a file that is open in Excel throws an `IOException`.
      Wrap the `Save` call in a `try/catch` block and either close the file or choose
      a new name.
  - name: Setting worksheet‑level data
    text: 'To populate cells, use the `Cells` collection of a worksheet:'
  - name: Setting workbook‑level custom properties
    text: If you need metadata that applies to the whole workbook (as shown in Step
      3), keep using `workbook.CustomDocumentProperties`. There is no separate worksheet‑level
      custom‑property collection in Aspose.Cells.
  type: HowTo
tags:
- C#
- Aspose.Cells
- Excel automation
title: Utwórz skoroszyt Excel i ustaw nazwę arkusza w C#
url: /pl/net/excel-workbook/create-excel-workbook-and-set-worksheet-name-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Utwórz skoroszyt Excel i ustaw nazwę arkusza w C#

Jeśli potrzebujesz **create excel workbook** programowo, ten przewodnik pokaże Ci dokładnie, jak to zrobić. Nauczysz się ustawiać nazwę arkusza, dodawać niestandardowe metadane i zapisywać plik jako binarny skoroszyt XLSB — wszystko w kilku zwięzłych krokach.

Praca z plikami Excel jest powszechnym wymogiem przy raportowaniu, eksporcie danych lub automatycznym generowaniu dokumentów. Ten tutorial obejmuje wszystko, czego potrzebujesz, od konfiguracji projektu po ostatecznie zapisaną plik, i wykorzystuje bibliotekę Aspose.Cells, ponieważ obsługuje format XLSB bez konieczności instalacji Microsoft Office na maszynie docelowej.

## Wymagania wstępne

Before you start, make sure you have:

* .NET 6.0 SDK lub nowszy (kod działa również z .NET Framework 4.6+).  
* Środowisko programistyczne, takie jak Visual Studio 2022 lub VS Code.  
* Pakiet NuGet **Aspose.Cells for .NET** (`Install-Package Aspose.Cells`).  
* Uprawnienia do zapisu w katalogu wyjściowym, który określisz.

Nie wymagana jest dodatkowa konfiguracja; biblioteka dostarcza wszystkie kodeki potrzebne do obsługi XLSB.

## Krok 1: Utwórz skoroszyt Excel przy użyciu Aspose.Cells

Pierwszą operacją jest utworzenie obiektu **Workbook**. Obiekt ten reprezentuje cały plik Excel i zapewnia dostęp do kolekcji arkuszy.

```csharp
using System;
using Aspose.Cells;

namespace ExcelDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Create a new workbook instance
            Workbook workbook = new Workbook();

            // The workbook automatically contains one default worksheet at index 0
            Worksheet sheet = workbook.Worksheets[0];
```

Tworzenie skoroszytu w ten sposób zapewnia, że plik jest **in memory** i gotowy do dalszych modyfikacji przed zapisaniem go na dysk.

## Krok 2: Ustaw nazwę arkusza (set worksheet name)

Teraz, gdy masz odwołanie do arkusza, możesz **set worksheet name**. Nadanie sensownej nazwy poprawia czytelność, gdy użytkownicy otwierają plik później.

```csharp
            // Step 2: Rename the default worksheet
            sheet.Name = "DataSheet";

            // Alternative: create a new worksheet with a specific name
            // Worksheet newSheet = workbook.Worksheets.Add("Summary");
```

Właściwość `Name` jest najprostszym sposobem na **name excel worksheet**. Jeśli później będziesz potrzebować **create worksheet with name**, użyj przeciążenia `Add(string)` jak pokazano w komentarzu.

## Krok 3: Zapisz niestandardowe metadane (write custom metadata)

Skoroszyty Excel mogą przechowywać dowolne pary klucz‑wartość zwane *custom document properties*. Są przydatne do śledzenia identyfikatorów raportów, informacji o autorze lub innych kontekstów biznesowych.

```csharp
            // Step 3: Add custom document properties to the workbook
            workbook.CustomDocumentProperties.Add("ReportId", 12345);
            workbook.CustomDocumentProperties.Add("GeneratedBy", "MyApp");
```

Kolekcja `CustomDocumentProperties` zachowuje się jak słownik. Każdy wpis jest zapisywany wewnątrz pliku XLSX/XLSB i może być odczytany przez inne narzędzia lub przy kolejnych uruchomieniach aplikacji.

## Krok 4: Zapisz skoroszyt w binarnym formacie XLSB

Na koniec zapisz skoroszyt na dysku przy użyciu metody `Save`. Enum `SaveFormat.Xlsb` instruuje Aspose.Cells, aby zapisał binarny plik XLSB, który jest bardziej zwarty niż standardowy XLSX.

```csharp
            // Step 4: Save the workbook as an XLSB file
            string outputPath = @"YOUR_DIRECTORY\output.xlsb";
            workbook.Save(outputPath, SaveFormat.Xlsb);

            Console.WriteLine($"Workbook saved successfully to {outputPath}");
        }
    }
}
```

Po uruchomieniu programu zobaczysz komunikat w konsoli potwierdzający lokalizację nowo utworzonego pliku.

### Oczekiwany wynik

* Plik o nazwie `output.xlsb` pojawia się w określonym katalogu.  
* Otwierając plik w Excelu, widzisz pojedynczy arkusz zatytułowany **DataSheet**.  
* W **File → Info → Properties → Advanced Properties → Custom** znajdziesz dwie niestandardowe właściwości (`ReportId` = 12345, `GeneratedBy` = MyApp).

![Ilustracja tworzenia skoroszytu Excel](image.png){.align-center alt="Ilustracja tworzenia skoroszytu Excel pokazująca zapisany plik XLSB z niestandardowymi metadanymi"}

## Typowe warianty i przypadki brzegowe

### Dodawanie wielu arkuszy z określonymi nazwami

Jeśli raport wymaga kilku arkuszy, powtórz metodę `Add`:

```csharp
Worksheet summary = workbook.Worksheets.Add("Summary");
Worksheet details = workbook.Worksheets.Add("Details");
```

### Obsługa istniejących plików

Próba nadpisania pliku otwartego w Excelu powoduje wyrzucenie `IOException`. Owiń wywołanie `Save` w blok `try/catch` i zamknij plik lub wybierz nową nazwę.

```csharp
try
{
    workbook.Save(outputPath, SaveFormat.Xlsb);
}
catch (IOException ex)
{
    Console.WriteLine("File is in use. Choose a different name or close the file.");
}
```

### Ustawianie danych na poziomie arkusza

Aby wypełnić komórki, użyj kolekcji `Cells` arkusza:

```csharp
sheet.Cells["A1"].PutValue("Hello, world!");
sheet.Cells["B2"].PutValue(2024);
```

### Ustawianie niestandardowych właściwości na poziomie skoroszytu

Jeśli potrzebujesz metadanych dotyczących całego skoroszytu (jak pokazano w Kroku 3), kontynuuj używanie `workbook.CustomDocumentProperties`. W Aspose.Cells nie ma osobnej kolekcji niestandardowych właściwości na poziomie arkusza.

## Porady profesjonalne

* **Performance tip:** Przy tworzeniu dużych skoroszytów wyłącz automatyczne obliczenia (`workbook.Settings.CalculateFormula = false`) aż po wypełnieniu wszystkich danych.  
* **Memory tip:** Dla bardzo dużych plików XLSB rozważ użycie API strumieniowych (`Workbook.CreateStream`), aby uniknąć ładowania całego pliku do pamięci.  
* **Compatibility tip:** XLSB jest obsługiwany przez Excel 2007 i nowsze. Jeśli musisz obsługiwać starsze wersje, przełącz się na `SaveFormat.Xlsx`.

## Zakończenie

Teraz wiesz, jak **create excel workbook**, **set worksheet name** i **write custom metadata** przy użyciu Aspose.Cells w C#. Pełne rozwiązanie demonstruje czysty, wielokrotnego użytku wzorzec, który możesz rozbudować o raporty wielo‑arkuszowe, bogatsze metadane lub alternatywne formaty wyjściowe, takie jak XLSX lub CSV.

Następnie możesz zbadać:

* **populate cells with data** (`sheet.Cells["A1"].PutValue("Hello")`);
* **apply styling** (`Style style = workbook.CreateStyle(); style.Font.Color = System.Drawing.Color.Blue;`);
* **export to PDF** (`workbook.Save("report.pdf", SaveFormat.Pdf)`).

Tematy te opierają się bezpośrednio na omówionych tutaj koncepcjach i pomogą Ci tworzyć solidne, zautomatyzowane rozwiązania Excel dla każdej aplikacji .NET. Szczęśliwego kodowania!

## Co powinieneś nauczyć się dalej?

Poniższe tutoriale obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każde źródło zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Utwórz skoroszyt Excel – Dodaj własne właściwości i zapisz jako XLSB](/cells/english/net/document-properties/create-excel-workbook-add-custom-properties-and-save-as-xlsb/)
- [Utwórz skoroszyt Excel i zapisz dane w C# – Pełny przewodnik krok po kroku](/cells/english/net/excel-workbook/create-excel-workbook-and-write-data-in-c-full-step-by-step/)
- [Utwórz skoroszyt Excel i dodaj datę do arkusza w C#](/cells/english/net/excel-workbook/create-excel-workbook-and-add-date-to-worksheet-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}