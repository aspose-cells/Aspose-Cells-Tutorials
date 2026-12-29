---
category: general
date: 2026-12-28
description: Eksportuj Excel do PPTX przy użyciu Aspose.Cells w C#. Dowiedz się, jak
  w kilka minut przekonwertować arkusz Excel na PowerPoint z edytowalnymi kształtami.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to pptx
- convert excel worksheet to powerpoint
- how to export excel as powerpoint
- generate pptx from excel
language: pl
lastmod: 2026-12-28
og_description: Eksportuj Excel do PPTX przy użyciu Aspose.Cells w C#. Ten samouczek
  przeprowadzi Cię przez konwersję arkusza Excel do PowerPoint, zachowując edytowalne
  kształty i układ.
og_image_alt: Screenshot of a PowerPoint slide generated from an Excel sheet using
  Aspose.Cells
og_title: Eksportuj Excel do PPTX – kompletny samouczek C# dla programistów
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
title: Eksportuj Excel do PPTX przy użyciu Aspose.Cells – przewodnik krok po kroku
url: /pl/net/converting-excel-files-to-other-formats/export-excel-to-pptx-with-aspose-cells-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Eksportuj Excel do PPTX przy użyciu Aspose.Cells – przewodnik krok po kroku

Jeśli potrzebujesz **eksportować Excel do PPTX**, ten przewodnik pokaże Ci, jak zrobić to przy użyciu Aspose.Cells w C#. Niezależnie od tego, czy chcesz *przekonwertować arkusz Excel na PowerPoint* do prezentacji sprzedażowej, czy osadzić aktualne dane w prezentacji, poniższe kroki pozwolą Ci wygenerować plik PPTX, który zachowuje edytowalne pola tekstowe i kształty.

Dowiesz się, jak skonfigurować opcje eksportu, określić obszar arkusza oraz wygenerować slajd, który wygląda dokładnie tak jak wybrany zakres źródłowy. Poradnik omawia także typowe pułapki, takie jak zachowanie edytowalności kształtów oraz dopasowanie dużych zakresów do jednego slajdu. Po zakończeniu będziesz w stanie **generować PPTX z Excela** w dowolnej aplikacji .NET.

## Wymagania wstępne

Przed rozpoczęciem upewnij się, że masz:

* .NET 6.0 (lub .NET Framework 4.7.2+) zainstalowany  
* Licencjonowaną kopię **Aspose.Cells** i **Aspose.Slides** (darmowa wersja ewaluacyjna wystarczy do testów)  
* IDE, takie jak Visual Studio 2022 lub VS Code z rozszerzeniem C#  
* Plik Excel (`input.xlsx`) zawierający dane i kształty, które chcesz wyeksportować  

> **Pro tip:** Trzymaj skoroszyt Excel w tym samym folderze co projekt, aby uniknąć problemów z rozwiązywaniem ścieżek podczas programowania.

## Eksport Excel do PPTX – przygotowanie projektu

1. **Utwórz nowy projekt konsolowy**  

   ```bash
   dotnet new console -n ExcelToPptxDemo
   cd ExcelToPptxDemo
   ```

2. **Dodaj wymagane pakiety NuGet**  

   ```bash
   dotnet add package Aspose.Cells
   dotnet add package Aspose.Slides
   ```

3. **Skopiuj `input.xlsx`** do katalogu głównego projektu lub do dedykowanego folderu `data`.  

   Struktura plików powinna wyglądać tak:

   ```
   ExcelToPptxDemo/
   ├─ Program.cs
   ├─ input.xlsx
   └─ ExcelToPptxDemo.csproj
   ```

## Krok 1: Załaduj skoroszyt Excel zawierający kształty

Pierwsza linia kodu otwiera skoroszyt. Aspose.Cells odczytuje plik bez konieczności instalacji Microsoft Office.

```csharp
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

// Load the workbook
Workbook workbook = new Workbook("input.xlsx");
```

*Dlaczego to ważne:* Ładowanie skoroszytu daje dostęp do arkuszy, wykresów i wszelkich obiektów rysunkowych (kształtów, pól tekstowych), które później chcesz zachować edytowalne w PowerPoint.

## Krok 2: Skonfiguruj opcje eksportu, aby kształty pozostały edytowalne

Podczas konwersji Excel do PowerPoint zazwyczaj chcesz, aby kształty pozostały edytowalne; w przeciwnym razie zostaną zamienione w statyczne obrazy. Klasa `ImageOrPrintOptions` pozwala kontrolować to zachowanie.

```csharp
// Configure export options
ImageOrPrintOptions exportOptions = new ImageOrPrintOptions
{
    SaveFormat = SaveFormat.Pptx,          // Target format
    ExportEditableShapes = true            // Preserve TextBox/Shape editability
};
```

*Dlaczego to ważne:* Ustawienie `ExportEditableShapes = true` zapewnia, że wygenerowany slajd PPTX zawiera natywne kształty PowerPoint, a nie spłaszczone obrazy. Jest to kluczowe dla osób, które planują później modyfikować slajd po eksporcie.

## Krok 3: Określ obszar arkusza do eksportu i dopasuj go do jednego slajdu

Możesz wyeksportować cały arkusz lub wybrany zakres. Tutaj ustawiamy obszar wydruku (`A1:G20`) i wymuszamy dopasowanie zawartości do jednego slajdu.

```csharp
// Choose the first worksheet
Worksheet sheet = workbook.Worksheets[0];

// Define the printable area (adjust as needed)
sheet.PageSetup.PrintArea = "A1:G20";

// Fit the range to a single slide (1 page wide, 1 page tall)
sheet.PageSetup.FitToPages(1, 1);
```

*Dlaczego to ważne:* `PrintArea` ogranicza eksport do komórek, które Cię interesują, natomiast `FitToPages(1, 1)` skaluje zawartość tak, aby nie rozlewała się na dodatkowe slajdy. To częste wymaganie, gdy *jak wyeksportować Excel jako PowerPoint* dla zwięzłej prezentacji.

## Krok 4: Wyeksportuj zakres jako slajd PPTX

Teraz wywołujemy metodę `ExportToImage` na kolekcji `Cells` arkusza. Mimo że nazwa metody sugeruje „obraz”, respektuje ona ustawiony `SaveFormat` i może wygenerować plik PPTX.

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

*Dlaczego to ważne:* `ExportToImage` odczytuje macierz komórek, renderuje ją przy użyciu skonfigurowanych opcji i zapisuje w pełni edytowalny slajd PowerPoint do `output.pptx`. Metoda automatycznie tworzy slajd zgodnie z konfiguracją ustawień strony, więc przy `FitToPages(1,1)` otrzymujesz dokładnie jeden slajd.

### Oczekiwany wynik

Otwórz `output.pptx` w Microsoft PowerPoint:

* Slajd odzwierciedla układ `A1:G20` z oryginalnego pliku Excel.  
* Wszystkie pola tekstowe, kształty i wykresy pojawiają się jako natywne obiekty PowerPoint, gotowe do dalszej edycji.  
* Brak utraty formatowania — czcionki, kolory i obramowania są zachowane.

## Krok 5: Zweryfikuj edytowalność i rozwiąż typowe problemy

1. **Sprawdź edytowalność kształtów** – Kliknij prawym przyciskiem myszy kształt w PowerPoint i wybierz **Edit Text**. Jeśli opcja jest dostępna, eksport się powiódł.  
2. **Brakujące kształty** – Upewnij się, że oryginalne kształty w Excelu nie są zgrupowane z obrazami; zgrupowane obiekty mogą zostać wyrenderowane jako pojedynczy obraz.  
3. **Duże zakresy** – Jeśli zawartość wygląda na zbyt ciasną, zwiększ obszar wydruku lub dostosuj `FitToPages` do `(2,1)`, aby rozłożyć ją na dwa slajdy poziomo.  

> **Pro tip:** Gdy *generujesz PPTX z Excela* dla szablonu korporacyjnego, ustaw marginesy strony arkusza tak, aby odpowiadały ustawieniom marginesów slajdu. To zmniejsza potrzebę ręcznego przestawiania elementów później.

## Pełny działający przykład

Poniżej znajduje się kompletny plik `Program.cs`, który możesz skopiować, wkleić i uruchomić od razu.



Poniższe samouczki dotyczą ściśle powiązanych tematów, które rozwijają techniki przedstawione w tym przewodniku. Każde źródło zawiera kompletne przykłady kodu wraz z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i poznać alternatywne podejścia implementacyjne w własnych projektach.

- [Kopiowanie tabel przestawnych i eksport Excel do PPTX przy użyciu Aspose.Cells](/cells/english/net/converting-excel-files-to-other-formats/copy-pivot-table-and-export-excel-to-pptx-with-aspose-cells/)
- [Eksport właściwości skoroszytu i arkusza Excel do HTML przy użyciu Aspose.Cells dla .NET](/cells/english/net/workbook-operations/export-excel-properties-to-html-aspose-cells-net/)
- [Jak eksportować Excel do HTML z liniami siatki przy użyciu Aspose.Cells dla .NET](/cells/english/net/workbook-operations/export-excel-to-html-grid-lines-aspose-cells-net/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}