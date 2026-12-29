---
category: general
date: 2026-12-28
description: Export Excel do PPTX pomocí Aspose.Cells v C#. Naučte se, jak během několika
  minut převést list Excelu do PowerPointu s editovatelnými tvary.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to pptx
- convert excel worksheet to powerpoint
- how to export excel as powerpoint
- generate pptx from excel
language: cs
lastmod: 2026-12-28
og_description: Exportujte Excel do PPTX pomocí Aspose.Cells v C#. Tento tutoriál
  vás provede převodem listu Excel do PowerPointu, přičemž zachová editovatelné tvary
  a rozvržení.
og_image_alt: Screenshot of a PowerPoint slide generated from an Excel sheet using
  Aspose.Cells
og_title: Export Excel do PPTX – kompletní C# tutoriál pro vývojáře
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
title: Export Excel do PPTX pomocí Aspose.Cells – krok za krokem průvodce
url: /cs/net/converting-excel-files-to-other-formats/export-excel-to-pptx-with-aspose-cells-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Export Excel do PPTX pomocí Aspose.Cells – krok za krokem průvodce

Pokud potřebujete **exportovat Excel do PPTX**, tento průvodce vám ukáže, jak to provést pomocí Aspose.Cells v C#. Ať už chcete *převést list Excelu do PowerPointu* pro prodejní prezentaci nebo vložit živá data do prezentace, následující kroky vám umožní vygenerovat soubor PPTX, který zachová editovatelné textové pole a tvary.

Naučíte se, jak nakonfigurovat možnosti exportu, definovat oblast listu a vytvořit snímek, který vypadá přesně jako zdrojový rozsah. Tutoriál také pokrývá běžné úskalí, jako je zachování editovatelnosti tvarů a umístění velkých rozsahů na jediný snímek. Na konci budete schopni **generovat PPTX z Excelu** v jakékoli .NET aplikaci.

## Požadavky

* .NET 6.0 (nebo .NET Framework 4.7.2+) nainstalovaný  
* Licencovaná kopie **Aspose.Cells** a **Aspose.Slides** (bezplatná zkušební verze funguje pro testování)  
* IDE, například Visual Studio 2022 nebo VS Code s rozšířením C#  
* Soubor Excel (`input.xlsx`), který obsahuje data a tvary, které chcete exportovat  

> **Tip:** Uchovávejte svůj sešit Excel ve stejné složce jako projekt, abyste se vyhnuli problémům s řešením cesty během vývoje.

## Export Excel do PPTX – nastavení projektu

1. **Vytvořte nový konzolový projekt**  

   ```bash
   dotnet new console -n ExcelToPptxDemo
   cd ExcelToPptxDemo
   ```

2. **Přidejte požadované NuGet balíčky**  

   ```bash
   dotnet add package Aspose.Cells
   dotnet add package Aspose.Slides
   ```

3. **Zkopírujte `input.xlsx`** do kořenového adresáře projektu nebo do vyhrazené složky `data`.  

   Struktura souborů by měla vypadat takto:

   ```
   ExcelToPptxDemo/
   ├─ Program.cs
   ├─ input.xlsx
   └─ ExcelToPptxDemo.csproj
   ```

## Krok 1: Načtěte sešit Excel, který obsahuje tvary

První řádek kódu otevře sešit. Aspose.Cells načte soubor bez nutnosti mít nainstalovaný Microsoft Office.

```csharp
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

// Load the workbook
Workbook workbook = new Workbook("input.xlsx");
```

*Proč je to důležité:* Načtení sešitu vám poskytuje přístup k listům, grafům a jakýmkoli kresleným objektům (tvary, textová pole), které později chcete zachovat editovatelné v PowerPointu.

## Krok 2: Nakonfigurujte možnosti exportu tak, aby tvary zůstaly editovatelné

Při převodu Excelu do PowerPointu obvykle chcete, aby tvary zůstaly editovatelné; jinak se stanou statickými obrázky. Třída `ImageOrPrintOptions` vám umožňuje tuto funkci řídit.

```csharp
// Configure export options
ImageOrPrintOptions exportOptions = new ImageOrPrintOptions
{
    SaveFormat = SaveFormat.Pptx,          // Target format
    ExportEditableShapes = true            // Preserve TextBox/Shape editability
};
```

*Proč je to důležité:* Nastavením `ExportEditableShapes = true` zajistíte, že výsledný PPTX snímek bude obsahovat nativní PowerPoint tvary, nikoli zploštělé obrázky. To je nezbytné pro každého, kdo plánuje po exportu upravovat snímek.

## Krok 3: Definujte oblast listu k exportu a přizpůsobte ji jedinému snímku

Můžete exportovat celý list nebo konkrétní rozsah. Zde nastavíme tiskovou oblast (`A1:G20`) a vynutíme, aby obsah zapadl na jeden snímek.

```csharp
// Choose the first worksheet
Worksheet sheet = workbook.Worksheets[0];

// Define the printable area (adjust as needed)
sheet.PageSetup.PrintArea = "A1:G20";

// Fit the range to a single slide (1 page wide, 1 page tall)
sheet.PageSetup.FitToPages(1, 1);
```

*Proč je to důležité:* `PrintArea` omezuje export na buňky, které vás zajímají, zatímco `FitToPages(1, 1)` škáluje obsah tak, aby se nepřesouval na další snímky. To je běžná požadavek, když *jak exportovat Excel jako PowerPoint* pro stručnou prezentaci.

## Krok 4: Exportujte rozsah jako PPTX snímek

Nyní zavoláme metodu `ExportToImage` na kolekci `Cells` listu. Ačkoli název metody zmiňuje „image“, respektuje nastavený `SaveFormat` a může vytvořit soubor PPTX.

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

*Proč je to důležité:* `ExportToImage` načte matici buněk, vykreslí ji pomocí nastavených možností a zapíše plně editovatelný PowerPoint snímek do `output.pptx`. Metoda automaticky vytvoří snímek podle konfigurace nastavení stránky, takže s `FitToPages(1,1)` získáte přesně jeden snímek.

### Očekávaný výstup

Otevřete `output.pptx` v Microsoft PowerPoint:

* Snímek zrcadlí rozložení `A1:G20` z původního souboru Excel.  
* Všechna textová pole, tvary a grafy se zobrazují jako nativní PowerPoint objekty, připravené k dalším úpravám.  
* Žádná ztráta formátování – písma, barvy a okraje jsou zachovány.

## Krok 5: Ověřte editovatelnost a řešte běžné problémy

1. **Zkontrolujte editovatelnost tvaru** – Klikněte pravým tlačítkem na tvar v PowerPointu a zvolte **Edit Text**. Pokud je tato možnost k dispozici, export byl úspěšný.  
2. **Chybějící tvary** – Ujistěte se, že původní tvary v Excelu nejsou seskupeny s obrázky; seskupené objekty mohou být vykresleny jako jeden obrázek.  
3. **Velké rozsahy** – Pokud obsah vypadá stísněně, zvětšete tiskovou oblast nebo upravte `FitToPages` na `(2,1)`, aby se rozložil na dva snímky vodorovně.  

> **Tip:** Když *generujete PPTX z Excelu* pro firemní šablonu, nastavte okraje stránky listu tak, aby odpovídaly nastavení okrajů snímku. Tím se sníží potřeba pozdějšího ručního přemístění.

## Kompletní funkční příklad

Níže je kompletní soubor `Program.cs`, který můžete zkopírovat, vložit a spustit přímo.



## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Zkopírovat kontingenční tabulku a exportovat Excel do PPTX pomocí Aspose.Cells](/cells/english/net/converting-excel-files-to-other-formats/copy-pivot-table-and-export-excel-to-pptx-with-aspose-cells/)
- [Exportovat vlastnosti sešitu a listu Excel do HTML pomocí Aspose.Cells pro .NET](/cells/english/net/workbook-operations/export-excel-properties-to-html-aspose-cells-net/)
- [Jak exportovat Excel do HTML s mřížkovými čarami pomocí Aspose.Cells pro .NET](/cells/english/net/workbook-operations/export-excel-to-html-grid-lines-aspose-cells-net/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}