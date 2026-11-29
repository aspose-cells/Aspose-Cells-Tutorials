---
category: general
date: 2026-11-28
description: Osadź czcionki w SVG przy użyciu Aspose.Cells dla .NET i dowiedz się,
  jak eksportować Excel do PowerPoint, zapisywać skoroszyt jako SVG oraz wypełniać
  Excel z JSON w C#.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- embed fonts in svg
- export excel to powerpoint
- save workbook as svg
- populate excel from json
language: pl
lastmod: 2026-11-28
og_description: Osadź czcionki w SVG przy użyciu Aspose.Cells dla .NET, następnie
  wyeksportuj Excel do PowerPoint, zapisz skoroszyt jako SVG i wypełnij Excel z JSON
  przy użyciu C#.
og_image_alt: Screenshot showing an SVG file with embedded fonts generated from a
  C# workbook
og_title: Osadzanie czcionek w SVG i eksportowanie Excela do PowerPoint – przewodnik
  C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  headline: Embed fonts in SVG and export Excel to PowerPoint with C#
  type: TechArticle
- description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  name: Embed fonts in SVG and export Excel to PowerPoint with C#
  steps:
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Rendering;'
  - name: Code example
    text: '```csharp using Aspose.Cells;'
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Export;'
  - name: Full walkthrough
    text: '```csharp using Aspose.Cells; using Aspose.Cells.SmartMarkers;'
  type: HowTo
tags:
- Aspose.Cells
- C#
- Excel automation
title: Osadź czcionki w SVG i eksportuj Excel do PowerPointa przy użyciu C#
url: /pl/net/converting-excel-files-to-other-formats/embed-fonts-in-svg-and-export-excel-to-powerpoint-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Osadzanie czcionek w SVG i eksportowanie Excela do PowerPoint przy użyciu C#

Jeśli potrzebujesz **osadzić czcionki w SVG** podczas pracy z plikami Excel w C#, ten przewodnik pokazuje kompletną, kompleksową rozwiązanie. Dowiesz się także, jak **eksportować Excel do PowerPoint**, **zapisać skoroszyt jako SVG** oraz **wypełnić Excel z JSON** przy użyciu Aspose.Cells dla .NET.

Scenariusze te są powszechne przy tworzeniu pulpitów raportowych, generowaniu grafik do druku lub automatyzacji prezentacji opartych na danych. Po zakończeniu samouczka będziesz mieć cztery działające przykłady kodu, które możesz wstawić do dowolnego projektu .NET.

## Wymagania wstępne

- .NET 6.0 lub nowszy (kod działa również z .NET Framework 4.7+)
- Pakiet NuGet Aspose.Cells for .NET (`Install-Package Aspose.Cells`)
- Podstawowa znajomość C# i składni JSON
- IDE, takie jak Visual Studio 2022 (dowolny edytor obsługujący pliki .cs będzie działał)

---

![Przykład osadzania czcionek w SVG](/images/embed-fonts-svg.png){: .align-center }

*Powyższy obrazek ilustruje plik SVG zawierający osadzone dane czcionek, zapewniając prawidłowe renderowanie tekstu na każdym urządzeniu.*

## 1. Osadzanie czcionek w SVG przy użyciu Aspose.Cells

Osadzanie czcionek zapewnia, że generowany SVG wygląda identycznie w każdej przeglądarce, nawet gdy docelowa maszyna nie posiada oryginalnej czcionki. Aspose.Cells udostępnia dwie właściwości w `SvgSaveOptions`, aby to osiągnąć:

- `EmbedFonts` – dołącza pliki czcionek do SVG.
- `FontVariationSelectors` – dodaje obsługę selektorów wariacji Unicode (przydatne dla skomplikowanych skryptów).

### Implementacja krok po kroku

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// 1️⃣ Create a workbook (or load an existing one)
Workbook workbook = new Workbook();               // starts with a blank workbook
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells["A1"].PutValue("Hello, world!");

// 2️⃣ Configure SVG save options to embed fonts
SvgSaveOptions svgOptions = new SvgSaveOptions
{
    EmbedFonts = true,                     // embed the font data
    FontVariationSelectors = true         // enable variation selector support (v25.9)
};

// 3️⃣ Save the workbook as an SVG file
string svgPath = @"C:\Temp\EmbeddedFont.svg";
workbook.Save(svgPath, svgOptions);
```

**Dlaczego to działa:**  
`EmbedFonts` kopiuje pliki czcionek odwoływane przez skoroszyt do sekcji `<defs>` w SVG. Gdy przeglądarka ładuje plik, odczytuje osadzone definicje `<font-face>` i renderuje tekst dokładnie tak, jak w Excelu. `FontVariationSelectors` zapewnia zachowanie znaków wymagających selektorów wariacji Unicode (np. emoji lub niektóre azjatyckie skrypty).

**Typowe pułapki**

- Źródłowy skoroszyt musi używać czcionki zainstalowanej na maszynie uruchamiającej kod; w przeciwnym razie Aspose nie będzie w stanie jej osadzić.
- Duże pliki czcionek zwiększają rozmiar SVG. Używaj tylko czcionek, które naprawdę są potrzebne.

---

## 2. Zapisz skoroszyt jako SVG (bez osadzania czcionek)

Czasami potrzebny jest jedynie lekki SVG i można polegać na czcionkach zainstalowanych u odbiorcy. Ta sama klasa `SvgSaveOptions` pozwala wyłączyć osadzanie.

### Przykład kodu

```csharp
using Aspose.Cells;

Workbook wb = new Workbook(@"C:\Data\Sample.xlsx");

// Disable font embedding for a smaller file
SvgSaveOptions opts = new SvgSaveOptions
{
    EmbedFonts = false,
    FontVariationSelectors = false
};

wb.Save(@"C:\Output\Sample.svg", opts);
```

**Wynik:**  
Wygenerowany `Sample.svg` zawiera zwykłe elementy tekstowe odwołujące się do oryginalnych nazw rodzin czcionek. Jeśli odbiorca nie ma tych czcionek, tekst zostanie zastąpiony domyślną czcionką systemową.

---

## 3. Eksportuj Excel do PowerPoint zachowując edytowalne obiekty OLE

Prezentacje PowerPoint często wymagają osadzenia wykresów, tabel lub innych obiektów OLE, które pozostają edytowalne po eksporcie. `PresentationExportOptions` z Aspose.Cells udostępnia pojedynczy przełącznik do zachowania zawartości OLE.

### Implementacja krok po kroku

```csharp
using Aspose.Cells;
using Aspose.Cells.Export;

// Load a workbook that contains an OLE object (e.g., an embedded Word document)
Workbook wb = new Workbook(@"C:\Data\OleObject.xlsx");

// Configure export options to retain OLE objects
PresentationExportOptions pptOptions = new PresentationExportOptions
{
    ExportOleObjects = true   // keep OLE objects editable in the PPTX
};

// Save as PowerPoint presentation
wb.Save(@"C:\Output\ExcelToPpt.pptx", SaveFormat.Pptx, pptOptions);
```

**Wyjaśnienie:**  
Gdy `ExportOleObjects` jest ustawione na `true`, każdy obiekt OLE z arkusza jest konwertowany na natywny kształt PowerPoint, który zachowuje oryginalny osadzony plik. Użytkownicy mogą dwukrotnie kliknąć kształt w PowerPoint, aby otworzyć zawartość OLE w jej aplikacji źródłowej (Word, Excel itp.) i edytować ją bezpośrednio.

**Wskazówki**

- Upewnij się, że docelowy podgląd PowerPoint obsługuje edycję OLE (desktopowa wersja PowerPoint tak; niektóre przeglądarki online mogą nie).
- Duże obiekty OLE zwiększają rozmiar pliku PPTX; rozważ kompresję obrazów przed osadzeniem.

---

## 4. Wypełnianie Excela z JSON przy użyciu Smart Marker (master‑detail)

Smart Marker pozwala łączyć dane JSON, XML lub DataTable z szablonem Excela bez pisania kodu iteracyjnego. Opcja `RepeatWorksheet` tworzy nowy arkusz dla każdego rekordu głównego, co jest idealne dla raportów master‑detail, takich jak zamówienia z pozycjami.

### Pełny przewodnik

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;

// 1️⃣ Sample JSON representing master records with detail lines
string json = @"
[
  {
    ""OrderId"": 1,
    ""Customer"": ""Acme Corp"",
    ""Lines"": [
      { ""Item"": ""Widget A"", ""Qty"": 2, ""Price"": 9.99 },
      { ""Item"": ""Widget B"", ""Qty"": 1, ""Price"": 19.99 }
    ]
  },
  {
    ""OrderId"": 2,
    ""Customer"": ""Beta Ltd"",
    ""Lines"": [
      { ""Item"": ""Gadget C"", ""Qty"": 5, ""Price"": 4.99 }
    ]
  }
]";

// 2️⃣ Load the Excel template that contains Smart Marker tags
// Example tags in TemplateSheet.xlsx:
//   ${OrderId}   ${Customer}
//   ${Lines.Item}   ${Lines.Qty}   ${Lines.Price}
SmartMarkerProcessor sm = new SmartMarkerProcessor(new Workbook(@"C:\Templates\TemplateSheet.xlsx"));

// Enable worksheet repetition for each master record
sm.Options.RepeatWorksheet = true;

// 3️⃣ Process the JSON and generate the result workbook
sm.Process(json);

// 4️⃣ Save the populated workbook
sm.Workbook.Save(@"C:\Output\MasterDetailResult.xlsx");
```

**Jak to działa:**  
Smart Marker przeszukuje szablon w poszukiwaniu znaczników otoczonych `${}`. Gdy `RepeatWorksheet` jest ustawione na `true`, procesor klonuje arkusz szablonu dla każdego obiektu JSON najwyższego poziomu (każde zamówienie). W każdym sklonowanym arkuszu tablica `Lines` jest rozwijana do tabeli, tworząc klasyczny układ master‑detail.

**Przypadki brzegowe do rozważenia**

- Jeśli struktura JSON zawiera wartości null, Smart Marker zapisuje puste komórki; możesz dostosować to zachowanie za pomocą `sm.Options.NullValue`.
- Duże ładunki JSON mogą powodować wysokie zużycie pamięci; rozważ strumieniowanie danych lub przetwarzanie w partiach.

---

## 5. Łączenie wszystkiego – kompletny przykładowy projekt

Poniżej znajduje się minimalna aplikacja konsolowa, która demonstruje wszystkie cztery scenariusze w jednym pliku wykonywalnym. Możesz ją uruchomić po dostosowaniu ścieżek plików.



## Co powinieneś nauczyć się dalej?

Poniższe samouczki obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każde źródło zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Jak osadzić czcionki w SVG przy konwertowaniu plików Excel do SVG i PowerPoint](/cells/english/net/converting-excel-files-to-other-formats/how-to-embed-fonts-in-svg-when-converting-excel-files-to-svg/)
- [Zapisz skoroszyt Excel jako PDF z własnymi czcionkami przy użyciu Aspose.Cells dla .NET](/cells/english/net/workbook-operations/save-excel-workbook-pdf-custom-fonts-aspose-cells-net/)
- [Osadzanie czcionek w HTML – Eksportowanie skoroszytu Excel do HTML przy użyciu Aspose.Cells](/cells/english/net/exporting-excel-to-html-with-advanced-options/embed-fonts-in-html-export-excel-workbook-to-html-with-aspos/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}