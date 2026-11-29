---
category: general
date: 2026-11-28
description: Betűtípusok beágyazása SVG-be az Aspose.Cells for .NET használatával,
  valamint megtanulhatja, hogyan exportálja az Excelt PowerPointba, hogyan mentse
  a munkafüzetet SVG formátumban, és hogyan töltsön fel adatokat Excelbe JSON-ból
  C#-ban.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- embed fonts in svg
- export excel to powerpoint
- save workbook as svg
- populate excel from json
language: hu
lastmod: 2026-11-28
og_description: Betűk beágyazása SVG-be az Aspose.Cells for .NET segítségével, majd
  az Excel exportálása PowerPointba, a munkafüzet mentése SVG-ként, és az Excel feltöltése
  JSON-ból C#-val.
og_image_alt: Screenshot showing an SVG file with embedded fonts generated from a
  C# workbook
og_title: Betűtípusok beágyazása SVG-be és Excel exportálása PowerPointba – C# útmutató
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
title: Betűtípusok beágyazása SVG-be és Excel exportálása PowerPointba C#‑val
url: /hu/net/converting-excel-files-to-other-formats/embed-fonts-in-svg-and-export-excel-to-powerpoint-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Betűtípusok beágyazása SVG-be és Excel exportálása PowerPointba C#‑val

Ha **betűtípusokat szeretne beágyazni SVG‑be** Excel‑fájlok C#‑ban történő kezelése közben, ez az útmutató egy teljes, vég‑től‑végig megoldást mutat. Emellett megtanulja, hogyan **exportálja az Excelt PowerPointba**, **mentse a munkafüzetet SVG‑ként**, és **töltse fel az Excelt JSON‑ból** az Aspose.Cells for .NET segítségével.

Ezek a forgatókönyvek gyakoriak jelentés‑dashboardok építésekor, nyomtatható grafikák generálásakor vagy adat‑vezérelt prezentációk automatizálásakor. A tutorial végére négy futtatható kódmintát kap, amelyeket bármely .NET projektbe beilleszthet.

## Előfeltételek

- .NET 6.0 vagy újabb (a kód .NET Framework 4.7+‑vel is működik)
- Aspose.Cells for .NET NuGet csomag (`Install-Package Aspose.Cells`)
- Alapvető ismeretek C#‑ból és JSON szintaxisból
- Fejlesztői környezet, például Visual Studio 2022 (bármely .cs fájlokat támogató szerkesztő megfelelő)

---

![Betűtípusok beágyazása SVG‑példa](/images/embed-fonts-svg.png){: .align-center }

*A fenti kép egy SVG‑fájlt mutat, amely beágyazott betűtípus‑adatokat tartalmaz, biztosítva, hogy a szöveg minden eszközön helyesen jelenjen meg.*

## 1. Betűtípusok beágyazása SVG‑be az Aspose.Cells‑szel

A betűtípusok beágyazása garantálja, hogy a generált SVG minden böngészőben azonosuljon, még akkor is, ha a célgép nem rendelkezik az eredeti betűtípussal. Az Aspose.Cells két tulajdonságot biztosít a `SvgSaveOptions` osztályban ennek eléréséhez:

- `EmbedFonts` – a betűtípus‑fájlokat beágyazza az SVG‑be.
- `FontVariationSelectors` – Unicode variációs választókat ad hozzá (hasznos összetett írásrendszerekhez).

### Lépés‑ről‑lépésre megvalósítás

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

**Miért működik:**  
`EmbedFonts` a munkafüzetben hivatkozott betűtípus‑fájlokat a SVG `<defs>` szekciójába másolja. Amikor egy böngésző betölti a fájlt, beolvassa a beágyazott `<font-face>` definíciókat, és pontosan úgy rendereli a szöveget, ahogy az Excelben látható. A `FontVariationSelectors` biztosítja, hogy a Unicode variációs választókat igénylő karakterek (például emoji vagy bizonyos ázsiai írásrendszerek) megmaradjanak.

**Gyakori buktatók**

- A forrás‑munkafüzetnek olyan betűtípust kell használni, amely telepítve van a kódot futtató gépen; ellenkező esetben az Aspose nem tudja beágyazni.
- A nagy betűtípus‑fájlok növelik az SVG méretét. Csak a ténylegesen szükséges betűtípusokat használja.

---

## 2. Munkafüzet mentése SVG‑ként (betűtípus‑beágyazás nélkül)

Előfordulhat, hogy csak egy könnyű SVG‑re van szükség, és elfogadja, hogy a megjelenítő a saját telepített betűtípusait használja. Ugyanaz a `SvgSaveOptions` osztály lehetővé teszi a beágyazás kikapcsolását.

### Kódpélda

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

**Eredmény:** A generált `Sample.svg` egyszerű szövegelemeket tartalmaz, amelyek az eredeti betűcsalád‑nevekre hivatkoznak. Ha a megjelenítő nem rendelkezik ezekkel a betűtípusokkal, a szöveg a rendszer alapértelmezett betűtípusára vált.

---

## 3. Excel exportálása PowerPointba OLE‑objektumok szerkeszthető megtartásával

PowerPoint‑prezentációk gyakran igénylik diagramok, táblázatok vagy egyéb OLE‑objektumok beágyazását, amelyek az exportálás után is szerkeszthetőek maradnak. Az Aspose.Cells `PresentationExportOptions` egyetlen kapcsolóval biztosítja az OLE‑tartalom megőrzését.

### Lépés‑ről‑lépésre megvalósítás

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

**Magyarázat:**  
Amikor az `ExportOleObjects` értéke `true`, a munkalap minden OLE‑objektuma natív PowerPoint‑alakzattá konvertálódik, amely megőrzi az eredeti beágyazott fájlt. A felhasználók duplán kattintva a PowerPoint‑alakzaton megnyithatják az OLE‑tartalmat a forrásalkalmazásban (Word, Excel stb.) és közvetlenül szerkeszthetik.

**Tippek**

- Ellenőrizze, hogy a cél‑PowerPoint‑megjelenítő támogatja‑e az OLE‑szerkesztést (az asztali PowerPoint igen; egyes online megjelenítők nem).
- A nagy OLE‑objektumok növelik a PPTX méretét; fontolja meg a képek tömörítését a beágyazás előtt.

---

## 4. Excel feltöltése JSON‑ból Smart Marker‑rel (master‑detail)

A Smart Marker lehetővé teszi, hogy JSON, XML vagy DataTable adatokat egy Excel‑sablonba illesszen anélkül, hogy ciklus‑kódot kellene írnia. A `RepeatWorksheet` opció minden fő rekordhoz új munkalapot hoz létre, ami tökéletes master‑detail jelentésekhez, például megrendelésekhez és tételsorokhoz.

### Teljes bemutató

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

**Működési elv:**  
A Smart Marker a sablonban a `${}`‑vel körülvett helyőrzőket keresi. Ha a `RepeatWorksheet` `true`, a feldolgozó minden felső‑szintű JSON‑objektum (azaz minden megrendelés) számára lemásolja a sablon‑munkalapot. Az egyes másolt lapokon a `Lines` tömb egy táblázatba bővül, így klasszikus master‑detail elrendezés jön létre.

**Figyelembe veendő szélhelyzetek**

- Ha a JSON struktúra null értékeket tartalmaz, a Smart Marker üres cellákat ír; ezt a viselkedést testre szabhatja a `sm.Options.NullValue` beállítással.
- A nagy JSON‑payloadok magas memóriahasználathoz vezethetnek; fontolja meg az adat streaming‑jét vagy a kötegelt feldolgozást.

---

## 5. Mindent egyben – egy komplett mintaprojekt

Az alábbiakban egy minimális konzolalkalmazás látható, amely egyetlen futtatható állományban demonstrálja mind a négy szcenáriót. A fájlutakat a saját környezetéhez igazítva futtathatja.



## Mit érdemes még megtanulni?

A következő tutorialok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás tartalmaz teljes, működő kódpéldákat lépés‑ről‑lépésre magyarázatokkal, hogy segítsen elsajátítani további API‑funkciókat és alternatív megvalósítási megközelítéseket saját projektjeiben.

- [Hogyan ágyazzunk be betűtípusokat SVG‑be Excel‑fájlok SVG‑re és PowerPoint‑ra konvertálásakor](/cells/english/net/converting-excel-files-to-other-formats/how-to-embed-fonts-in-svg-when-converting-excel-files-to-svg/)
- [Excel munkafüzet mentése PDF‑ként egyedi betűtípusokkal az Aspose.Cells for .NET‑el](/cells/english/net/workbook-operations/save-excel-workbook-pdf-custom-fonts-aspose-cells-net/)
- [Betűtípusok beágyazása HTML‑be – Excel munkafüzet exportálása HTML‑re az Aspose.Cells‑szel](/cells/english/net/exporting-excel-to-html-with-advanced-options/embed-fonts-in-html-export-excel-workbook-to-html-with-aspos/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}