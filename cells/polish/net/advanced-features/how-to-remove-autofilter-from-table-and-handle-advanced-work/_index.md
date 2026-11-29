---
category: general
date: 2026-11-28
description: Dowiedz się, jak usunąć autofilter z tabeli, skopiować zakres do skoroszytu,
  wyeksportować wykresy do PowerPointa i zapisać skoroszyt jako plik pptx, z pełnymi
  przykładami kodu.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from table
- copy range to workbook
- export charts to powerpoint
- save workbook as pptx
language: pl
lastmod: 2026-11-28
og_description: Usuń autofilter z tabeli, skopiuj zakres do skoroszytu, wyeksportuj
  wykresy do PowerPointa i zapisz skoroszyt jako pptx przy użyciu czytelnego, działającego
  kodu C#.
og_image_alt: Code editor showing removal of autofilter from table in a C# Aspose.Cells
  project
og_title: Usuń autofilter z tabeli oraz eksportów głównego skoroszytu w C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to remove autofilter from table, copy range to workbook,
    export charts to Powerpoint, and save workbook as pptx with full code examples.
  headline: How to remove autofilter from table and handle advanced workbook tasks
    in C#
  type: TechArticle
tags:
- Aspose.Cells
- C#
- Excel automation
title: Jak usunąć autofilter z tabeli i obsłużyć zaawansowane zadania w skoroszycie
  w C#
url: /pl/net/advanced-features/how-to-remove-autofilter-from-table-and-handle-advanced-work/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak usunąć autofilter z tabeli i obsłużyć zaawansowane zadania w skoroszycie w C#

Jeśli potrzebujesz **usunąć autofilter z tabeli** w pliku Excel, ten przewodnik pokazuje dokładne kroki przy użyciu Aspose.Cells for .NET. Zobaczysz także, jak **skopiować zakres do skoroszytu**, **wyeksportować wykresy do PowerPoint**, oraz **zapisać skoroszyt jako pptx**, zachowując edytowalne kształty. Pełny, działający kod jest dołączony, więc możesz go wstawić do swojego projektu i od razu zobaczyć wyniki.

Praca z Excelem programowo często obejmuje wiele powiązanych działań — tabele przestawne, wykresy i przetwarzanie SmartMarker. Ten tutorial opisuje cztery typowe scenariusze, wyjaśnia, dlaczego każdy krok jest ważny, oraz podkreśla przypadki brzegowe, które możesz napotkać w rzeczywistych przepływach automatyzacji.

## Wymagania wstępne

- .NET 6.0 lub nowszy (kod działa również z .NET Framework 4.7+)
- Aspose.Cells for .NET (wersja 25.11 lub nowsza, aby używać `ExportEditableTextBoxes`)
- Podstawowa znajomość C# oraz Visual Studio lub wybranego IDE
- Przykładowe skoroszyty umieszczone w folderze, którym zarządzasz (zastąp `YOUR_DIRECTORY` rzeczywistą ścieżką)

---

## Jak usunąć autofilter z tabeli

Pierwszym zadaniem jest wyczyszczenie AutoFilter, który użytkownik mógł zastosować do tabeli Excel. Usunięcie go zapewnia, że procesy następcze (np. eksport danych lub SmartMarker) działają na pełnym zestawie danych.

```csharp
using Aspose.Cells;

// Load the workbook that contains the table
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Access the first worksheet and its first table
Worksheet ws = wb.Worksheets[0];
Table table = ws.Tables[0];

// Clear the AutoFilter by setting the property to null
table.AutoFilter = null;

// Save the workbook (optional, to verify the change)
wb.Save("YOUR_DIRECTORY/NoAutoFilter.xlsx");
```

**Dlaczego to działa:**  
`Table.AutoFilter` przechowuje definicję filtru. Ustawienie go na `null` usuwa filtr całkowicie, nie tylko widoczne wiersze. Struktura tabeli pozostaje nienaruszona, więc wszystkie formuły i odwołania nadal działają.

**Typowy błąd:**  
Jeśli wywołasz `table.AutoFilter.Clear()` zamiast ustawić właściwość na `null`, interfejs filtru znika, ale podstawowy obiekt filtru pozostaje, co może nadal wpływać na późniejsze operacje. Zawsze przypisuj `null`, aby całkowicie go usunąć.

---

## Jak skopiować zakres do skoroszytu zachowując tabelę przestawną

Kopiowanie zakresu zawierającego tabelę przestawną może być trudne, ponieważ pamięć podręczna tabeli przestawnej musi pozostać połączona ze źródłowymi danymi. Aspose.Cells radzi sobie z tym jednym wywołaniem `CopyRange`, które zachowuje integralność tabeli przestawnej.

```csharp
using Aspose.Cells;

// Load the source workbook that holds the pivot table
Workbook srcWb = new Workbook("YOUR_DIRECTORY/Source.xlsx");

// Define the range that includes the pivot table (e.g., A1:G20)
Worksheet srcSheet = srcWb.Worksheets[0];
Range srcRange = srcSheet.Cells.CreateRange("A1:G20");

// Create a fresh workbook for the destination
Workbook dstWb = new Workbook();
Worksheet dstSheet = dstWb.Worksheets[0];

// Copy the range; the last parameter 'true' copies all objects, including the pivot
dstSheet.Cells.CopyRange(srcRange, 0, 0, true);

// Save the destination workbook
dstWb.Save("YOUR_DIRECTORY/CopyWithPivot.xlsx");
```

**Dlaczego flaga `true` ma znaczenie:**  
Gdy `CopyRange` otrzymuje `true` dla `copyStyle`, kopiuje również osadzone obiekty, takie jak tabele przestawne, wykresy i obrazy. Pominięcie tej flagi spowodowałoby utworzenie statycznej kopii bez funkcjonalności tabeli przestawnej.

**Przypadek brzegowy:**  
Jeśli źródłowy skoroszyt używa zewnętrznych połączeń danych dla tabeli przestawnej, upewnij się, że docelowy ma dostęp do tego samego źródła danych; w przeciwnym razie tabela przestawna wyświetli błędy `#REF!`.

---

## Jak wyeksportować wykresy do PowerPoint i zachować edytowalne kształty

Eksportowanie arkusza zawierającego wykresy, pola tekstowe lub inne kształty do PowerPoint może być wykonane jednym wywołaniem. Ustawienie `ExportEditableTextBoxes` sprawia, że wynikowy plik PPTX jest edytowalny, co jest niezbędne przy późniejszych poprawkach projektu.

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// Load the workbook with charts and shapes
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Configure export options to keep text boxes editable (available from v25.11)
PresentationExportOptions pptOptions = new PresentationExportOptions
{
    ExportEditableTextBoxes = true
};

// Export the first worksheet as an editable PowerPoint file
wb.Save("YOUR_DIRECTORY/EditableShapes.pptx", SaveFormat.Pptx, pptOptions);
```

**Dlaczego potrzebujesz `ExportEditableTextBoxes`:**  
Domyślnie Aspose.Cells konwertuje pola tekstowe na obrazy, co blokuje ich zawartość. Włączenie flagi zachowuje oryginalne obiekty rysunkowe Office, umożliwiając końcowym użytkownikom edytowanie tekstu bezpośrednio w PowerPoint.

**Wskazówka:**  
Jeśli masz wiele arkuszy do eksportu, iteruj po `wb.Worksheets` i wywołuj `Save` z unikalną nazwą pliku dla każdego arkusza.

---

## Jak zapisać skoroszyt jako pptx z pełną wiernością

Zapisanie całego skoroszytu jako pliku PPTX jest przydatne do szybkich prezentacji. Ten sam obiekt `PresentationExportOptions` używany do edytowalnych kształtów kontroluje również ogólną wierność konwersji.

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// Load the source workbook
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Use the same options to keep shapes editable
PresentationExportOptions options = new PresentationExportOptions
{
    ExportEditableTextBoxes = true
};

// Save the workbook as PPTX (each worksheet becomes a slide)
wb.Save("YOUR_DIRECTORY/WorkbookAsPresentation.pptx", SaveFormat.Pptx, options);
```

**Rezultat:**  
Każdy arkusz pojawia się jako osobny slajd. Wykresy, tabele i kształty zachowują oryginalne formatowanie, a wszystkie pola tekstowe pozostają edytowalne dzięki `ExportEditableTextBoxes`.

**Kiedy używać:**  
- Automatyczne tworzenie zestawów slajdów z modeli finansowych  
- Generowanie prezentacji raportowych bez ręcznego kopiowania‑wklejania  

---

## Bonus: Smart Marker – eksport tablicy JSON jako pojedyncza wartość komórki

Czasami trzeba osadzić ładunek JSON bezpośrednio w komórce do dalszego przetwarzania. Nowa flaga `ArrayAsSingle` traktuje całą tablicę JSON jako jedną wartość komórki zamiast rozwijania jej na wiele wierszy.

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarker;

// Prepare JSON data (array of objects)
string json = "[{'Name':'John','Age':30},{'Name':'Anna','Age':28}]";

// Create a new workbook that will host the result
Workbook smartWb = new Workbook();
Worksheet smartSheet = smartWb.Worksheets[0];

// Initialise the SmartMarker processor
SmartMarkerProcessor smProcessor = new SmartMarkerProcessor(smartWb)
{
    Options = { ArrayAsSingle = true }   // Treat the whole array as one cell
};

// Process a template workbook (you can create a template with a Smart Marker placeholder)
smProcessor.Process("YOUR_DIRECTORY/Template.xlsx", json);

// Save the processed workbook
smartWb.Save("YOUR_DIRECTORY/SmartMarkerResult.xlsx");
```

**Dlaczego `ArrayAsSingle` jest przydatne:**  
Bez tej flagi Aspose.Cells rozwinąłby tablicę JSON na wiele wierszy, co może nie być pożądane, gdy potrzebujesz jedynie surowego ciągu JSON do wywołań API lub logowania.

**Weryfikacja:**  
Otwórz `SmartMarkerResult.xlsx` i zobaczysz ciąg JSON wyświetlony w komórce, w której znajdował się placeholder Smart Marker.

---

## Oczekiwany wynik i weryfikacja

| Krok | Oczekiwany plik | Co zweryfikować |
|------|----------------|-----------------|
| Usunięcie autofilter | `NoAutoFilter.xlsx` | Brak rozwijanych filtrów w tabeli; wszystkie wiersze widoczne |
| Kopiowanie zakresu | `CopyWithPivot.xlsx` | Tabela przestawna działa i odzwierciedla te same dane źródłowe |
| Eksport wykresów | `EditableShapes.pptx` | Otwórz w PowerPoint → pola tekstowe są wybieralne i edytowalne |
| Zapis jako PPTX | `WorkbookAsPresentation.pptx` | Każdy arkusz pojawia się jako slajd; wykresy zachowują formatowanie |
| Smart Marker | `SmartMarkerResult.xlsx` | Komórka zawiera pełny ciąg tablicy JSON |

---

## Podsumowanie

Teraz wiesz, jak **usunąć autofilter z tabeli**, **skopiować zakres do skoroszytu**, **wyeksportować wykresy do PowerPoint** i **zapisać skoroszyt jako pptx** przy użyciu Aspose.Cells for .NET. Te fragmenty kodu obejmują najczęstsze przypadki brzegowe — zachowanie tabel przestawnych, utrzymanie edytowalnych pól tekstowych oraz obsługę tablic JSON jako pojedynczych wartości komórek — dzięki czemu możesz z pewnością włączać je do większych przepływów automatyzacji.

**Kolejne kroki**

- Zbadaj dodatkowe opcje `PresentationExportOptions`, takie jak `ExportChartAsImage`, jeśli potrzebujesz wykresów rastrowych.  
- Połącz logikę `copy range` z `SmartMarker`, aby generować raporty szablonowe zawierające tabele przestawne.  
- Eksperymentuj z przeciążeniami `Workbook.Save`, aby eksportować bezpośrednio do PDF lub HTML w raportowaniu wieloformatowym.

Śmiało dostosuj ścieżki, indeksy arkuszy i ładunki JSON do swojego środowiska. Powodzenia w kodowaniu!

## Co powinieneś nauczyć się dalej?

Poniższe samouczki obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Jak usunąć autofilter z tabeli w Excelu przy użyciu Java](/cells/english/java/spreadsheet-automation/how-to-remove-autofilter-from-table-in-excel-using-java/)
- [Jak skopiować zakres z Excela i wyeksportować go do PowerPoint przy użyciu Java](/cells/english/java/integration-interoperability/how-to-copy-range-from-excel-and-export-it-to-powerpoint-usi/)
- [Jak zapisać PPTX z Excela – Kompletny przewodnik po eksporcie arkusza Excel do PowerPoint](/cells/english/java/integration-interoperability/how-to-save-pptx-from-excel-complete-guide-to-export-excel-s/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}