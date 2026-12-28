---
category: general
date: 2026-12-28
description: Usuń autofiltr z Excela przy użyciu C# i Aspose.Cells. Dowiedz się, jak
  usunąć autofiltr, wyłączyć autofiltr i usunąć filtr tabeli w Excelu w kilku prostych
  krokach.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from excel
- how to delete autofilter
- turn off autofilter
- delete excel table filter
language: pl
lastmod: 2026-12-28
og_description: usuń autofilter z Excela natychmiast. Skorzystaj z tego przewodnika,
  aby usunąć autofilter, wyłączyć autofilter i oczyścić tabele Excela przy użyciu
  Aspose.Cells.
og_image_alt: Screenshot showing Excel worksheet after remove autofilter from excel
og_title: Usuń autofilter z Excela przy użyciu Aspose.Cells – szybki przewodnik C#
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
title: Jak usunąć autofilter z Excela przy użyciu Aspose.Cells
url: /pl/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-with-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak usunąć autofilter z Excela przy użyciu Aspose.Cells

Jeśli potrzebujesz **usunąć autofilter z Excela**, ten przewodnik pokaże Ci kompletną, gotową do uruchomienia rozwiązanie. Niezależnie od tego, czy czyszczysz raport, przygotowujesz dane do importu, czy po prostu chcesz mieć schludny skoroszyt, dowiesz się, jak usunąć autofilter, wyłączyć autofilter oraz usunąć filtr tabeli w Excelu przy użyciu API Aspose.Cells.

Tutorial obejmuje wszystko, co jest potrzebne: wymagane pakiety NuGet, krok‑po‑kroku przegląd kodu oraz wskazówki dotyczące obsługi przypadków brzegowych, takich jak wiele tabel na tym samym arkuszu. Po zakończeniu będziesz mieć wielokrotnego użytku metodę C#, która usuwa interfejs AutoFilter, zachowując jednocześnie dane tabeli.

## Usunięcie autofilter z Excela – przegląd

Ta sekcja krótko opisuje problem i rozwiązanie na wysokim poziomie. Załadujesz skoroszyt, zlokalizujesz docelową tabelę, wyczyścisz jej AutoFilter i zapiszesz plik z powrotem na dysk. Ten sam schemat można zastosować do dowolnego skoroszytu zawierającego filtr na poziomie tabeli.

## Wymagania wstępne

Zanim rozpoczniesz, upewnij się, że masz:

* .NET 6.0 lub nowszy (kod działa również z .NET Core 3.1 i .NET Framework 4.7+)
* Visual Studio 2022 lub dowolne IDE C#, którego używasz
* Licencję Aspose.Cells (darmowa wersja ewaluacyjna wystarczy do testów)
* Skoroszyt, który już zawiera AutoFilter (w przykładzie używany jest plik `TableWithAutoFilter.xlsx`)

## Instalacja Aspose.Cells

Dodaj pakiet Aspose.Cells do swojego projektu:

```bash
dotnet add package Aspose.Cells
```

Lub użyj interfejsu NuGet Package Manager w Visual Studio. Pakiet dostarcza klasy `Workbook`, `Worksheet` i `Table` niezbędne do manipulacji plikami Excel.

## Krok 1: Załaduj skoroszyt zawierający tabelę z AutoFilter

```csharp
using Aspose.Cells;

// Provide the full path to the source workbook
string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";

Workbook workbook = new Workbook(sourcePath);
```

*Dlaczego ten krok jest ważny*: Załadowanie skoroszytu tworzy reprezentację pliku Excel w pamięci, co pozwala przeglądać i modyfikować jego zawartość bez otwierania samego Excela.

## Krok 2: Uzyskaj dostęp do arkusza, w którym znajduje się tabela

```csharp
// Index 0 refers to the first worksheet; adjust if your table is elsewhere
Worksheet worksheet = workbook.Worksheets[0];
```

Jeśli masz wiele arkuszy, możesz zlokalizować właściwy, odwołując się do jego nazwy:

```csharp
Worksheet worksheet = workbook.Worksheets["DataSheet"];
```

## Krok 3: Pobierz tabelę (ListObject), którą chcesz oczyścić

```csharp
// The first ListObject on the sheet is accessed with index 0
Table table = worksheet.ListObjects[0];
```

*Wskazówka*: Gdy arkusz zawiera kilka tabel, przeiteruj `worksheet.ListObjects` i wybierz tę, której `DisplayName` odpowiada Twojemu celowi.

## Krok 4: Usuń AutoFilter, zachowując tabelę nienaruszoną

```csharp
// Clear any filter criteria applied to the table
if (table.AutoFilter != null)
{
    // Remove all filter columns – this effectively turns off the AutoFilter UI
    table.AutoFilter.FilterColumns.Clear();
}
```

Powyższy kod **wyłącza autofilter** dla wybranej tabeli, nie usuwając samej tabeli. Wszystkie wiersze pozostają widoczne, a formuły odwołujące się do tabeli nadal działają.

### Jak usunąć autofilter z wielu tabel

```csharp
foreach (Table tbl in worksheet.ListObjects)
{
    if (tbl.AutoFilter != null)
    {
        tbl.AutoFilter.FilterColumns.Clear(); // delete autofilter for each table
    }
}
```

Pętla zapewnia, że **jak usunąć autofilter** z każdej tabeli na arkuszu zostanie obsłużone w jednym przebiegu.

## Krok 5: Zapisz skoroszyt bez interfejsu AutoFilter

```csharp
// Choose a new file name to avoid overwriting the original
string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";
workbook.Save(outputPath);
```

Po zapisaniu, otwarcie `Output_NoAutoFilter.xlsx` w Excelu pokazuje tabelę bez żadnych rozwijanych filtrów – dokładnie to, czego oczekujesz, **usuwając autofilter z excela**.

## Pełny, działający przykład

Poniżej znajduje się kompletny program, który łączy wszystkie kroki. Skopiuj go do aplikacji konsolowej i uruchom.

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

**Oczekiwany wynik**  
Po uruchomieniu programu konsola wyświetli:

```
AutoFilter removed. Saved file: C:\Data\Output_NoAutoFilter.xlsx
```

Otwarcie wygenerowanego pliku Excel pokazuje tabelę bez strzałek filtrów, potwierdzając, że operacja **delete excel table filter** zakończyła się sukcesem.

## Częste pytania i

## Co powinieneś nauczyć się dalej?

Poniższe tutoriale obejmują tematy ściśle powiązane, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne, działające przykłady kodu wraz z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [How to remove autofilter from Excel tables using C#](/cells/english/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-tables-using-c/)
- [Remove AutoFilter from Excel – Complete C# Guide](/cells/english/net/excel-autofilter-validation/remove-autofilter-from-excel-complete-c-guide/)
- [Clear filter UI in Excel with C# – Remove AutoFilter Button](/cells/english/net/excel-autofilter-validation/clear-filter-ui-in-excel-with-c-remove-autofilter-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}