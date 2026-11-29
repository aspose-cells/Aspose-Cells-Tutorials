---
category: general
date: 2026-11-28
description: Vložte písma do SVG pomocí Aspose.Cells pro .NET a naučte se, jak exportovat
  Excel do PowerPointu, uložit sešit jako SVG a naplnit Excel z JSON v C#.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- embed fonts in svg
- export excel to powerpoint
- save workbook as svg
- populate excel from json
language: cs
lastmod: 2026-11-28
og_description: Vložte písma do SVG pomocí Aspose.Cells pro .NET, poté exportujte
  Excel do PowerPointu, uložte sešit jako SVG a naplňte Excel z JSON pomocí C#.
og_image_alt: Screenshot showing an SVG file with embedded fonts generated from a
  C# workbook
og_title: Vložení fontů do SVG a export Excelu do PowerPointu – průvodce C#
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
title: Vložit písma do SVG a exportovat Excel do PowerPointu pomocí C#
url: /cs/net/converting-excel-files-to-other-formats/embed-fonts-in-svg-and-export-excel-to-powerpoint-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Vkládání fontů do SVG a export Excelu do PowerPointu pomocí C#

Pokud potřebujete **vložit fonty do SVG** při práci se soubory Excel v C#, tento návod vám ukáže kompletní řešení od začátku až do konce. Také se naučíte, jak **exportovat Excel do PowerPointu**, **uložit sešit jako SVG** a **naplnit Excel z JSON** pomocí Aspose.Cells pro .NET.

Tyto scénáře jsou běžné při tvorbě reportingových dashboardů, generování tisknutelných grafiky nebo automatizaci prezentací řízených daty. Na konci tutoriálu budete mít čtyři spustitelné ukázky kódu, které můžete vložit do libovolného .NET projektu.

## Požadavky

- .NET 6.0 nebo novější (kód také funguje s .NET Framework 4.7+)
- NuGet balíček Aspose.Cells for .NET (`Install-Package Aspose.Cells`)
- Základní znalost C# a syntaxe JSON
- IDE, například Visual Studio 2022 (funguje jakýkoli editor podporující soubory .cs)

---

![Embed fonts in SVG example](/images/embed-fonts-svg.png){: .align-center }

*Obrázek výše ilustruje soubor SVG, který obsahuje vložená data fontu, což zajišťuje správné vykreslení textu na jakémkoli zařízení.*

## 1. Vkládání fontů do SVG pomocí Aspose.Cells

Vkládání fontů zaručuje, že SVG, které vygenerujete, vypadá identicky ve všech prohlížečích, i když cílový počítač nemá původní typ písma. Aspose.Cells poskytuje dvě vlastnosti v `SvgSaveOptions`, které to umožňují:

- `EmbedFonts` – zahrnuje soubory fontů uvnitř SVG.
- `FontVariationSelectors` – přidává podporu Unicode variation selector (užitečné pro složité skripty).

### Krok‑za‑krokem implementace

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

**Proč to funguje:**  
`EmbedFonts` kopíruje soubory fontů odkazované sešitem do sekce `<defs>` SVG. Když prohlížeč načte soubor, přečte vložené definice `<font-face>` a vykreslí text přesně tak, jak se zobrazuje v Excelu. `FontVariationSelectors` zajišťuje, že znaky vyžadující Unicode variation selectors (např. emoji nebo některé asijské skripty) jsou zachovány.

**Časté úskalí**

- Zdrojový sešit musí používat font, který je nainstalován na počítači, kde se kód spouští; jinak Aspose nemůže font vložit.
- Velké soubory fontů zvětšují velikost SVG. Používejte pouze fonty, které skutečně potřebujete.

---

## 2. Uložení sešitu jako SVG (bez vkládání fontů)

Někdy potřebujete jen lehké SVG a můžete spoléhat na fonty nainstalované v prohlížeči. Třída `SvgSaveOptions` vám umožní vypnout vkládání.

### Příklad kódu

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

**Výsledek:** Vygenerovaný `Sample.svg` obsahuje jednoduché textové elementy, které odkazují na původní názvy fontových rodin. Pokud prohlížeč tyto fonty nemá, text se přepne na výchozí systémový font.

---

## 3. Export Excelu do PowerPointu při zachování editovatelnosti OLE objektů

Prezentace v PowerPointu často potřebují vložit grafy, tabulky nebo jiné OLE objekty, které zůstávají po exportu editovatelné. `PresentationExportOptions` od Aspose.Cells poskytuje jediný přepínač pro zachování OLE obsahu.

### Krok‑za‑krokem implementace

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

**Vysvětlení:**  
Když je `ExportOleObjects` nastaven na `true`, každý OLE objekt z listu se převede na nativní tvar PowerPointu, který zachovává původní vložený soubor. Uživatelé mohou dvojklikem na tvar v PowerPointu otevřít OLE obsah v jeho zdrojové aplikaci (Word, Excel, atd.) a upravit jej přímo.

**Tipy**

- Ověřte, že cílový prohlížeč PowerPointu podporuje úpravy OLE (desktopová verze PowerPointu ano; některé online prohlížeče nemusí).
- Velké OLE objekty zvětšují velikost PPTX; zvažte kompresi obrázků před vložením.

---

## 4. Naplnění Excelu z JSON pomocí Smart Marker (master‑detail)

Smart Marker vám umožní sloučit data z JSON, XML nebo DataTable do šablony Excelu bez psaní smyčkového kódu. Volba `RepeatWorksheet` vytvoří nový list pro každý hlavní záznam, což je ideální pro master‑detail reporty, jako jsou objednávky s položkami.

### Kompletní průchod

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

**Jak to funguje:**  
Smart Marker prohledá šablonu na zástupné znaky obklopené `${}`. Když je `RepeatWorksheet` nastaven na `true`, procesor klonuje šablonový list pro každý objekt JSON nejvyšší úrovně (každou objednávku). V každém klonovaném listu se pole `Lines` rozšíří do tabulky, čímž vznikne klasické rozvržení master‑detail.

**Okrajové případy k úvaze**

- Pokud struktura JSON obsahuje null hodnoty, Smart Marker zapíše prázdné buňky; toto chování můžete přizpůsobit pomocí `sm.Options.NullValue`.
- Velké JSON payloady mohou způsobit vysokou spotřebu paměti; zvažte streamování dat nebo zpracování po dávkách.

---

## 5. Spojení všeho dohromady – kompletní ukázkový projekt

Níže je minimální konzolová aplikace, která demonstruje všechny čtyři scénáře v jednom spustitelném souboru. Můžete ji spustit po úpravě cest k souborům.



## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s krok‑za‑krokem vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Jak vložit fonty do SVG při konverzi souborů Excel do SVG a PowerPointu](/cells/english/net/converting-excel-files-to-other-formats/how-to-embed-fonts-in-svg-when-converting-excel-files-to-svg/)
- [Uložení sešitu Excel jako PDF s vlastními fonty pomocí Aspose.Cells pro .NET](/cells/english/net/workbook-operations/save-excel-workbook-pdf-custom-fonts-aspose-cells-net/)
- [Vložení fontů do HTML – Export sešitu Excel do HTML s Aspose.Cells](/cells/english/net/exporting-excel-to-html-with-advanced-options/embed-fonts-in-html-export-excel-workbook-to-html-with-aspos/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}