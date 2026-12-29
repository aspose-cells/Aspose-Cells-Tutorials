---
category: general
date: 2026-12-28
description: Exportálja az Excelt PPTX formátumba az Aspose.Cells segítségével C#-ban.
  Tanulja meg, hogyan konvertálhat egy Excel munkalapot PowerPointba szerkeszthető
  alakzatokkal percek alatt.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to pptx
- convert excel worksheet to powerpoint
- how to export excel as powerpoint
- generate pptx from excel
language: hu
lastmod: 2026-12-28
og_description: Exportálja az Excelt PPTX-be az Aspose.Cells segítségével C#-ban.
  Ez az útmutató végigvezet a Excel munkalap PowerPointba konvertálásának folyamatán,
  megőrizve a szerkeszthető alakzatokat és az elrendezést.
og_image_alt: Screenshot of a PowerPoint slide generated from an Excel sheet using
  Aspose.Cells
og_title: Excel exportálása PPTX-be – teljes C# tutorial fejlesztőknek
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
title: Excel exportálása PPTX‑be az Aspose.Cells segítségével – lépésről‑lépésre útmutató
url: /hu/net/converting-excel-files-to-other-formats/export-excel-to-pptx-with-aspose-cells-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Excel exportálása PPTX-be az Aspose.Cells segítségével – lépésről‑lépésre útmutató

Ha **Excel-t PPTX-be kell exportálnod**, ez az útmutató megmutatja, hogyan teheted ezt meg az Aspose.Cells segítségével C#-ban. Akár *Excel munkalapot szeretnél PowerPoint-ba konvertálni* egy értékesítési bemutatóhoz, akár élő adatokat szeretnél beágyazni egy prezentációba, a következő lépések lehetővé teszik, hogy olyan PPTX fájlt generálj, amely megőrzi a szerkeszthető szövegdobozokat és alakzatokat.

Megtanulod, hogyan konfiguráld az exportálási beállításokat, határozd meg a munkalap területét, és készíts egy diát, amely pontosan úgy néz ki, mint a forrás tartomány. Az útmutató emellett kitér a gyakori buktatókra, például az alakzatok szerkeszthetőségének megőrzésére és a nagy tartományok egyetlen diára való illesztésére. A végére képes leszel **PPTX generálására Excel-ből** bármely .NET alkalmazásban.

## Előkövetelmények

* .NET 6.0 (vagy .NET Framework 4.7.2+) telepítve  
* Licencelt példány a **Aspose.Cells** és **Aspose.Slides**-ből (az ingyenes értékelő verzió teszteléshez használható)  
* IDE, például Visual Studio 2022 vagy VS Code a C# kiegészítővel  
* Egy Excel fájl (`input.xlsx`), amely tartalmazza a exportálni kívánt adatokat és alakzatokat  

> **Pro tip:** Tartsd az Excel munkafüzetet ugyanabban a mappában, mint a projekt, hogy elkerüld az elérési út feloldási problémákat fejlesztés közben.

## Excel exportálása PPTX-be – a projekt beállítása

1. **Új konzolos projekt létrehozása**  

   ```bash
   dotnet new console -n ExcelToPptxDemo
   cd ExcelToPptxDemo
   ```

2. **A szükséges NuGet csomagok hozzáadása**  

   ```bash
   dotnet add package Aspose.Cells
   dotnet add package Aspose.Slides
   ```

3. **`input.xlsx` másolása** a projekt gyökerébe vagy egy dedikált `data` mappába.  

   A fájlstruktúra a következőképpen nézzen ki:

   ```
   ExcelToPptxDemo/
   ├─ Program.cs
   ├─ input.xlsx
   └─ ExcelToPptxDemo.csproj
   ```

## 1. lépés: Az alakzatokat tartalmazó Excel munkafüzet betöltése

Az első kódsor megnyitja a munkafüzetet. Az Aspose.Cells a fájlt úgy olvassa, hogy a Microsoft Office telepítése nem szükséges.

```csharp
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

// Load the workbook
Workbook workbook = new Workbook("input.xlsx");
```

*Miért fontos:* A munkafüzet betöltése hozzáférést biztosít a munkalapokhoz, diagramokhoz és bármely rajzobjektumhoz (alakzatok, szövegdobozok), amelyeket később szerkeszthetőként szeretnél megtartani PowerPoint-ban.

## 2. lépés: Exportálási beállítások konfigurálása az alakzatok szerkeszthetőségének megőrzéséhez

Excel PowerPoint-ba konvertálásakor általában azt szeretnéd, hogy az alakzatok szerkeszthetőek maradjanak; különben statikus képekké válnak. Az `ImageOrPrintOptions` osztály lehetővé teszi ennek a viselkedésnek a szabályozását.

```csharp
// Configure export options
ImageOrPrintOptions exportOptions = new ImageOrPrintOptions
{
    SaveFormat = SaveFormat.Pptx,          // Target format
    ExportEditableShapes = true            // Preserve TextBox/Shape editability
};
```

*Miért fontos:* Az `ExportEditableShapes = true` beállítása biztosítja, hogy a létrejövő PPTX dia natív PowerPoint alakzatokat tartalmazzon, nem lapított képeket. Ez elengedhetetlen azok számára, akik a export után szeretnék módosítani a diát.

## 3. lépés: A exportálandó munkalap területének meghatározása és egyetlen diára illesztése

Exportálhatod az egész munkalapot vagy egy meghatározott tartományt. Itt egy nyomtatási területet (`A1:G20`) állítunk be, és kényszerítjük a tartalmat, hogy egy diára illeszkedjen.

```csharp
// Choose the first worksheet
Worksheet sheet = workbook.Worksheets[0];

// Define the printable area (adjust as needed)
sheet.PageSetup.PrintArea = "A1:G20";

// Fit the range to a single slide (1 page wide, 1 page tall)
sheet.PageSetup.FitToPages(1, 1);
```

*Miért fontos:* A `PrintArea` korlátozza az exportot azokra a cellákra, amelyek érdekelnek, míg a `FitToPages(1, 1)` méretezés biztosítja, hogy a tartalom ne terjedjen ki több diára. Ez gyakori követelmény, amikor *hogyan exportáljunk Excel-t PowerPoint-ba* egy tömör prezentációhoz.

## 4. lépés: A tartomány exportálása PPTX diaként

Most meghívjuk az `ExportToImage` metódust a munkalap `Cells` gyűjteményén. Bár a metódus neve „image”-re utal, figyelembe veszi a beállított `SaveFormat`-ot, és képes PPTX fájlt előállítani.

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

*Miért fontos:* Az `ExportToImage` beolvassa a cellamátrixot, a konfigurált beállításokkal rendereli, és egy teljesen szerkeszthető PowerPoint diát ír a `output.pptx`-be. A metódus automatikusan egy diát hoz létre oldalbeállításonként, így a `FitToPages(1,1)` esetén pontosan egy diát kapsz.

### Várható kimenet

Nyisd meg a `output.pptx`-et a Microsoft PowerPointban:

* A dia tükrözi az eredeti Excel fájl `A1:G20` tartományának elrendezését.  
* Minden szövegdoboz, alakzat és diagram natív PowerPoint objektumként jelenik meg, készen állva a további szerkesztésre.  
* Formázásvesztés nincs — a betűtípusok, színek és szegélyek megmaradnak.

## 5. lépés: A szerkeszthetőség ellenőrzése és gyakori problémák hibaelhárítása

1. **Ellenőrizd az alakzat szerkeszthetőségét** – Kattints jobb gombbal egy alakzatra a PowerPointban, és válaszd a **Edit Text** (Szöveg szerkesztése) lehetőséget. Ha ez elérhető, az export sikeres volt.  
2. **Hiányzó alakzatok** – Győződj meg róla, hogy az eredeti Excel alakzatok nincsenek képekkel csoportosítva; a csoportosított objektumok egyetlen képként jelenhetnek meg.  
3. **Nagy tartományok** – Ha a tartalom zsúfoltnak tűnik, növeld a nyomtatási területet vagy állítsd be a `FitToPages`-t `(2,1)`-re, hogy vízszintesen két diára terjedjen.

> **Pro tip:** Amikor *PPTX-et generálsz Excel-ből* egy vállalati sablonhoz, állítsd be a munkalap oldal margóit úgy, hogy azok megegyezzenek a dia margóbeállításaival. Ez csökkenti a későbbi manuális áthelyezés szükségességét.

## Teljes működő példa

Az alábbiakban a teljes `Program.cs` fájl található, amelyet egyszerűen másolhatsz, beilleszthetsz és közvetlenül futtathatsz.



## Mit érdemes még megtanulni?

A következő oktatóanyagok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás tartalmaz teljes működő kódrészleteket lépésről‑lépésre magyarázatokkal, hogy segítsenek elsajátítani további API funkciókat és alternatív megvalósítási megközelítéseket a saját projektjeidben.

- [Pivot tábla másolása és Excel exportálása PPTX-be az Aspose.Cells segítségével](/cells/english/net/converting-excel-files-to-other-formats/copy-pivot-table-and-export-excel-to-pptx-with-aspose-cells/)
- [Excel munkafüzet és munkalap tulajdonságainak exportálása HTML-be az Aspose.Cells for .NET használatával](/cells/english/net/workbook-operations/export-excel-properties-to-html-aspose-cells-net/)
- [Hogyan exportáljunk Excel-t HTML-be rácsvonalakkal az Aspose.Cells for .NET használatával](/cells/english/net/workbook-operations/export-excel-to-html-grid-lines-aspose-cells-net/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}