---
category: general
date: 2026-12-28
description: Skapa en Excel-arbetsbok i C# och namnge Excel-arket samtidigt som du
  skriver anpassad metadata. Följ den här steg‑för‑steg‑guiden för att generera en
  XLSB‑fil.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook
- set worksheet name
- name excel worksheet
- create worksheet with name
- write custom metadata
language: sv
lastmod: 2026-12-28
og_description: Skapa en Excel-arbetsbok i C# och namnge Excel-arket medan du skriver
  anpassad metadata. Denna handledning visar en komplett, körbar lösning.
og_image_alt: Create excel workbook illustration showing a saved XLSB file with custom
  metadata
og_title: Skapa Excel-arbetsbok och ange bladnamn i C# – fullständig guide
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
title: Skapa Excel-arbetsbok och ange kalkylbladets namn i C#
url: /sv/net/excel-workbook/create-excel-workbook-and-set-worksheet-name-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Skapa excel workbook och ange worksheet name i C#

Om du behöver **create excel workbook** programatiskt, visar den här guiden exakt hur. Du kommer att lära dig att **set worksheet name**, lägga till anpassad metadata och spara filen som en binär XLSB‑arbetsbok — allt i några koncisa steg.

Att arbeta med Excel‑filer är ett vanligt krav för rapportering, dataexport eller automatiserad dokumentgenerering. Denna handledning täcker allt du behöver, från projektuppsättning till den slutliga sparade filen, och den använder Aspose.Cells‑biblioteket eftersom det hanterar XLSB‑format utan att kräva Microsoft Office på värdmaskinen.

## Förutsättningar

* .NET 6.0 SDK eller senare (koden fungerar också med .NET Framework 4.6+).  
* En utvecklingsmiljö såsom Visual Studio 2022 eller VS Code.  
* **Aspose.Cells for .NET** NuGet‑paketet (`Install-Package Aspose.Cells`).  
* Skrivrättighet till den utdata‑katalog du anger.

Ingen ytterligare konfiguration krävs; biblioteket levereras med alla codecs som behövs för XLSB.

## Steg 1: Skapa excel workbook med Aspose.Cells

Den första operationen är att skapa en **Workbook**‑instans. Detta objekt representerar hela Excel‑filen och ger dig åtkomst till dess worksheets‑samling.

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

Att skapa arbetsboken på detta sätt säkerställer att filen är **i minnet** och klar för vidare modifieringar innan du skriver den till disk.

## Steg 2: Ange worksheet name (set worksheet name)

Nu när du har en worksheet‑referens kan du **set worksheet name**. Att ge ett meningsfullt namn förbättrar läsbarheten när användare öppnar filen senare.

```csharp
            // Step 2: Rename the default worksheet
            sheet.Name = "DataSheet";

            // Alternative: create a new worksheet with a specific name
            // Worksheet newSheet = workbook.Worksheets.Add("Summary");
```

`Name`‑egenskapen är det mest direkta sättet att **name excel worksheet**. Om du senare behöver **create worksheet with name**, använd `Add(string)`‑overloaden som visas i kommentaren.

## Steg 3: Skriv custom metadata (write custom metadata)

Excel‑arbetsböcker kan lagra godtyckliga nyckel‑värde‑par som kallas *custom document properties*. Dessa är användbara för att spåra rapport‑ID:n, författarinformation eller annan affärskontext.

```csharp
            // Step 3: Add custom document properties to the workbook
            workbook.CustomDocumentProperties.Add("ReportId", 12345);
            workbook.CustomDocumentProperties.Add("GeneratedBy", "MyApp");
```

`CustomDocumentProperties`‑samlingen beter sig som en dictionary. Varje post sparas i XLSX/XLSB‑filen och kan läsas tillbaka av andra verktyg eller senare körningar av din applikation.

## Steg 4: Spara arbetsboken i binärt XLSB‑format

Till sist, spara arbetsboken till disk med `Save`‑metoden. `SaveFormat.Xlsb`‑enumet instruerar Aspose.Cells att skriva en binär XLSB‑fil, vilket är mer kompakt än standard‑XLSX.

```csharp
            // Step 4: Save the workbook as an XLSB file
            string outputPath = @"YOUR_DIRECTORY\output.xlsb";
            workbook.Save(outputPath, SaveFormat.Xlsb);

            Console.WriteLine($"Workbook saved successfully to {outputPath}");
        }
    }
}
```

När du kör programmet kommer du att se ett konsolmeddelande som bekräftar platsen för den nyss skapade filen.

### Förväntat resultat

* En fil med namnet `output.xlsb` visas i den angivna katalogen.  
* När filen öppnas i Excel visas ett enda blad med titeln **DataSheet**.  
* I **File → Info → Properties → Advanced Properties → Custom** hittar du de två custom‑egenskaperna (`ReportId` = 12345, `GeneratedBy` = MyApp).

![Create excel workbook illustration](image.png){.align-center alt="Illustration som visar skapandet av excel workbook med en sparad XLSB-fil med anpassad metadata"}

## Vanliga variationer och kantfall

### Lägg till flera worksheets med specifika namn

Om din rapport behöver flera blad, upprepa `Add`‑metoden:

```csharp
Worksheet summary = workbook.Worksheets.Add("Summary");
Worksheet details = workbook.Worksheets.Add("Details");
```

### Hantera befintliga filer

Att försöka skriva över en fil som är öppen i Excel kastar ett `IOException`. Omge `Save`‑anropet med ett `try/catch`‑block och antingen stäng filen eller välj ett nytt namn.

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

### Ställa in worksheet‑nivå data

För att fylla celler, använd `Cells`‑samlingen i ett worksheet:

```csharp
sheet.Cells["A1"].PutValue("Hello, world!");
sheet.Cells["B2"].PutValue(2024);
```

### Ställa in workbook‑nivå custom properties

Om du behöver metadata som gäller för hela arbetsboken (som visas i Steg 3), fortsätt använda `workbook.CustomDocumentProperties`. Det finns ingen separat worksheet‑nivå custom‑property‑samling i Aspose.Cells.

## Pro‑tips

* **Performance‑tips:** När du skapar stora arbetsböcker, inaktivera automatisk beräkning (`workbook.Settings.CalculateFormula = false`) tills du har fyllt i all data.  
* **Memory‑tips:** För mycket stora XLSB‑filer, överväg streaming‑API:er (`Workbook.CreateStream`) för att undvika att ladda hela filen i minnet.  
* **Compatibility‑tips:** XLSB stöds av Excel 2007 och senare. Om du behöver stödja äldre versioner, byt till `SaveFormat.Xlsx`.

## Slutsats

Du vet nu hur du **create excel workbook**, **set worksheet name** och **write custom metadata** med Aspose.Cells i C#. Den kompletta lösningen visar ett rent, återanvändbart mönster som du kan utöka för flervaliga rapporter, rikare metadata eller alternativa utdataformat som XLSX eller CSV.

Nästa steg kan du utforska:

* **fyll celler med data** (`sheet.Cells["A1"].PutValue("Hello")`);
* **tillämpa styling** (`Style style = workbook.CreateStyle(); style.Font.Color = System.Drawing.Color.Blue;`);
* **exportera till PDF** (`workbook.Save("report.pdf", SaveFormat.Pdf)`).

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Skapa Excel Workbook – Lägg till anpassade egenskaper och spara som XLSB](/cells/english/net/document-properties/create-excel-workbook-add-custom-properties-and-save-as-xlsb/)
- [Skapa Excel Workbook och skriv data i C# – Fullständig steg‑för‑steg‑guide](/cells/english/net/excel-workbook/create-excel-workbook-and-write-data-in-c-full-step-by-step/)
- [Skapa excel workbook och lägg till datum i worksheet i C#](/cells/english/net/excel-workbook/create-excel-workbook-and-add-date-to-worksheet-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}