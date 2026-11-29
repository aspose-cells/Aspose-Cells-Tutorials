---
category: general
date: 2026-11-28
description: Naučte se, jak odstranit automatický filtr z tabulky, zkopírovat oblast
  do sešitu, exportovat grafy do PowerPointu a uložit sešit jako pptx s kompletními
  ukázkami kódu.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from table
- copy range to workbook
- export charts to powerpoint
- save workbook as pptx
language: cs
lastmod: 2026-11-28
og_description: Odstraňte automatický filtr z tabulky, zkopírujte oblast do sešitu,
  exportujte grafy do PowerPointu a uložte sešit jako pptx s jasným, spustitelným
  C# kódem.
og_image_alt: Code editor showing removal of autofilter from table in a C# Aspose.Cells
  project
og_title: Odstranit automatický filtr z tabulky a exportů hlavního sešitu v C#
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
title: Jak odstranit automatický filtr z tabulky a řešit pokročilé úkoly s pracovním
  sešitem v C#
url: /cs/net/advanced-features/how-to-remove-autofilter-from-table-and-handle-advanced-work/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak odstranit automatický filtr z tabulky a řešit pokročilé úkoly se sešitem v C#

Pokud potřebujete **odstranit automatický filtr z tabulky** v souboru Excel, tento návod ukazuje přesné kroky pomocí Aspose.Cells pro .NET. Také uvidíte, jak **kopírovat oblast do sešitu**, **exportovat grafy do PowerPointu** a **uložit sešit jako pptx**, přičemž zachováte editovatelnost tvarů. Kompletní spustitelný kód je zahrnut, takže jej můžete vložit do svého projektu a okamžitě vidět výsledky.

Práce s Excelem programově často zahrnuje více souvisejících akcí—kontingenční tabulky, grafy a zpracování SmartMarker. Tento tutoriál pokrývá čtyři běžné scénáře, vysvětluje, proč je každý krok důležitý, a upozorňuje na okrajové případy, se kterými můžete v reálných automatizačních pipeline setkat.

## Požadavky

- .NET 6.0 nebo novější (kód také funguje s .NET Framework 4.7+)
- Aspose.Cells pro .NET (verze 25.11 nebo novější pro použití `ExportEditableTextBoxes`)
- Základní znalost C# a Visual Studio nebo vašeho preferovaného IDE
- Vzorkové sešity umístěné ve složce, kterou ovládáte (nahraďte `YOUR_DIRECTORY` skutečnou cestou)

---

## Jak odstranit automatický filtr z tabulky

Prvním úkolem je vymazat AutoFilter, který uživatel mohl aplikovat na tabulku Excel. Jeho odstranění zajišťuje, že následné procesy (např. export dat nebo SmartMarker) pracují s kompletním datovým souborem.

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

**Proč to funguje:**  
`Table.AutoFilter` obsahuje definici filtru. Nastavením na `null` se filtr zcela odstraní, ne jen viditelné řádky. Struktura tabulky zůstane nedotčena, takže všechny vzorce nebo odkazy nadále fungují.

**Běžná chyba:**  
Pokud zavoláte `table.AutoFilter.Clear()` místo nastavení vlastnosti na `null`, UI filtru zmizí, ale podkladový objekt filtru přetrvává, což může i nadále ovlivňovat pozdější operace. Vždy přiřaďte `null` pro úplné vymazání.

---

## Jak kopírovat oblast do sešitu při zachování kontingenční tabulky

Kopírování oblasti, která obsahuje kontingenční tabulku, může být obtížné, protože pivot cache musí zůstat propojena se zdrojovými daty. Aspose.Cells to řeší jedním voláním `CopyRange`, které zachovává integritu kontingenční tabulky.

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

**Proč je důležitý příznak `true`:**  
Když `CopyRange` obdrží `true` pro `copyStyle`, také kopíruje vložené objekty jako kontingenční tabulky, grafy a obrázky. Vynechání by vytvořilo statickou kopii bez funkčnosti kontingenční tabulky.

**Okrajový případ:**  
Pokud zdrojový sešit používá externí datová připojení pro kontingenční tabulku, zajistěte, aby cíl měl přístup ke stejnému datovému zdroji; jinak se v kontingenční tabulce zobrazí chyby `#REF!`.

---

## Jak exportovat grafy do PowerPointu a zachovat editovatelnost tvarů

Export listu, který obsahuje grafy, textová pole nebo jiné tvary, do PowerPointu lze provést jedním voláním. Nastavení `ExportEditableTextBoxes` způsobí, že výsledný PPTX bude editovatelný, což je nezbytné pro pozdější úpravy designu.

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

**Proč potřebujete `ExportEditableTextBoxes`:**  
Ve výchozím nastavení Aspose.Cells převádí textová pole na obrázky, což obsah uzamkne. Povolením příznaku se zachovají původní objekty kreslení Office, což umožní koncovým uživatelům upravovat text přímo v PowerPointu.

**Tip:**  
Pokud máte k exportu více listů, projděte `wb.Worksheets` a zavolejte `Save` s jedinečným názvem souboru pro každý list.

---

## Jak uložit sešit jako pptx s plnou věrností

Uložení celého sešitu jako souboru PPTX je užitečné pro rychlé prezentace. Stejný objekt `PresentationExportOptions` použité pro editovatelné tvary také řídí celkovou věrnost konverze.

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

**Výsledek:**  
Každý list se zobrazí jako samostatný snímek. Grafy, tabulky a tvary si zachovají původní formátování a všechna textová pole zůstávají editovatelná díky `ExportEditableTextBoxes`.

**Kdy to použít:**  
- Automatické vytváření prezentací ze finančních modelů  
- Generování prezentačních zpráv bez ručního kopírování‑vkládání  

---

## Bonus: Smart Marker – exportovat pole JSON jako hodnotu jedné buňky

Někdy potřebujete vložit JSON payload přímo do buňky pro následné zpracování. Nový příznak `ArrayAsSingle` zachází s celým polem JSON jako s jednou hodnotou buňky místo rozšíření do více řádků.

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

**Proč je `ArrayAsSingle` užitečný:**  
Bez tohoto příznaku by Aspose.Cells rozšířil pole JSON do více řádků, což nemusí být žádoucí, když potřebujete jen surový řetězec JSON pro volání API nebo logování.

**Ověření:**  
Otevřete `SmartMarkerResult.xlsx` a uvidíte řetězec JSON zobrazený v buňce, kde byl umístěn placeholder Smart Marker.

---

## Očekávaný výstup a ověření

| Krok | Očekávaný soubor | Co ověřit |
|------|-------------------|-----------|
| Odstranit automatický filtr | `NoAutoFilter.xlsx` | Žádné rozbalovací nabídky filtru v tabulce; všechny řádky jsou viditelné |
| Kopírovat oblast | `CopyWithPivot.xlsx` | Kontingenční tabulka funguje a odráží stejná zdrojová data |
| Exportovat grafy | `EditableShapes.pptx` | Otevřete v PowerPointu → textová pole jsou vybratelná a editovatelná |
| Uložit jako PPTX | `WorkbookAsPresentation.pptx` | Každý list se zobrazí jako snímek; grafy zachovávají formátování |
| Smart Marker | `SmartMarkerResult.xlsx` | Buňka obsahuje celý řetězec pole JSON |

---

## Závěr

Nyní víte, jak **odstranit automatický filtr z tabulky**, **kopírovat oblast do sešitu**, **exportovat grafy do PowerPointu** a **uložit sešit jako pptx** pomocí Aspose.Cells pro .NET. Tyto úryvky pokrývají nejčastější okrajové případy—zachování kontingenčních tabulek, udržení editovatelnosti textových polí a zpracování polí JSON jako hodnot jedné buňky—takže je můžete s jistotou integrovat do větších automatizačních workflow.

**Další kroky**

- Prozkoumejte další `PresentationExportOptions`, například `ExportChartAsImage`, pokud potřebujete rastrové grafy.  
- Kombinujte logiku `copy range` s `SmartMarker` pro generování šablonových zpráv, které zahrnují kontingenční tabulky.  
- Experimentujte s přetíženými metodami `Workbook.Save` pro přímý export do PDF nebo HTML pro víceroformátové reportování.

Neváhejte upravit cesty, indexy listů a JSON payloady tak, aby odpovídaly vašemu prostředí. Šťastné programování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční příklady kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Jak odstranit automatický filtr z tabulky v Excelu pomocí Javy](/cells/english/java/spreadsheet-automation/how-to-remove-autofilter-from-table-in-excel-using-java/)
- [Jak kopírovat oblast z Excelu a exportovat ji do PowerPointu pomocí Javy](/cells/english/java/integration-interoperability/how-to-copy-range-from-excel-and-export-it-to-powerpoint-usi/)
- [Jak uložit PPTX z Excelu – Kompletní průvodce exportem listu Excel do PowerPointu](/cells/english/java/integration-interoperability/how-to-save-pptx-from-excel-complete-guide-to-export-excel-s/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}