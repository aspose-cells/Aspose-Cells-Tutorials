---
category: general
date: 2026-12-28
description: Ta bort autofilter från Excel med C# och Aspose.Cells. Lär dig hur du
  tar bort autofilter, stänger av autofilter och tar bort filter i en Excel‑tabell
  i några enkla steg.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from excel
- how to delete autofilter
- turn off autofilter
- delete excel table filter
language: sv
lastmod: 2026-12-28
og_description: Ta bort autofilter i Excel omedelbart. Följ den här guiden för att
  ta bort autofilter, stänga av autofilter och rensa Excel‑tabeller med Aspose.Cells.
og_image_alt: Screenshot showing Excel worksheet after remove autofilter from excel
og_title: Ta bort autofilter i Excel med Aspose.Cells – snabb C#‑guide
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
title: Hur man tar bort autofilter från Excel med Aspose.Cells
url: /sv/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-with-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Så tar du bort autofilter från Excel med Aspose.Cells

Om du behöver **ta bort autofilter från Excel**, visar den här guiden en komplett, färdig‑att‑köra lösning. Oavsett om du rensar upp en rapport, förbereder data för import, eller bara vill ha en prydlig arbetsbok, kommer du att lära dig hur du tar bort autofilter, stänger av autofilter och tar bort excel‑tabellfilter med hjälp av Aspose.Cells‑API:n.

Tutorialen täcker allt du behöver: nödvändiga NuGet‑paket, en steg‑för‑steg‑genomgång av koden och tips för att hantera kantfall som flera tabeller på samma blad. I slutet har du en återanvändbar C#‑metod som tar bort AutoFilter‑gränssnittet samtidigt som den underliggande tabellens data bevaras.

## Ta bort autofilter från Excel – översikt

Detta avsnitt återger kort problemet och den övergripande lösningen. Du kommer att ladda arbetsboken, lokalisera mål‑tabellen, rensa dess AutoFilter och spara filen tillbaka till disk. Samma mönster kan tillämpas på vilken arbetsbok som helst som innehåller ett filter på tabellnivå.

## Förutsättningar

Innan du börjar, se till att du har:

* .NET 6.0 eller senare (koden fungerar också med .NET Core 3.1 och .NET Framework 4.7+)
* Visual Studio 2022 eller någon C#‑IDE du föredrar
* En Aspose.Cells‑licens (den kostnadsfria utvärderingen fungerar för testning)
* En arbetsbok som redan innehåller ett AutoFilter (exempelfilen `TableWithAutoFilter.xlsx` används i exemplet)

## Install Aspose.Cells

Lägg till Aspose.Cells‑paketet i ditt projekt:

```bash
dotnet add package Aspose.Cells
```

Eller använd NuGet Package Manager‑gränssnittet i Visual Studio. Paketet tillhandahåller klasserna `Workbook`, `Worksheet` och `Table` som behövs för att manipulera Excel‑filer.

## Steg 1: Ladda arbetsboken som innehåller tabellen med ett AutoFilter

```csharp
using Aspose.Cells;

// Provide the full path to the source workbook
string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";

Workbook workbook = new Workbook(sourcePath);
```

*Varför detta steg är viktigt*: Att ladda arbetsboken skapar en minnesrepresentation av Excel‑filen, vilket gör att du kan inspektera och ändra dess innehåll utan att öppna Excel själv.

## Steg 2: Åtkomst till kalkylbladet som innehåller tabellen

```csharp
// Index 0 refers to the first worksheet; adjust if your table is elsewhere
Worksheet worksheet = workbook.Worksheets[0];
```

Om du har flera kalkylblad kan du hitta rätt blad genom namn:

```csharp
Worksheet worksheet = workbook.Worksheets["DataSheet"];
```

## Steg 3: Hämta tabellen (ListObject) du vill rensa

```csharp
// The first ListObject on the sheet is accessed with index 0
Table table = worksheet.ListObjects[0];
```

*Tips*: När ett blad innehåller flera tabeller, iterera genom `worksheet.ListObjects` och välj den vars `DisplayName` matchar ditt mål.

## Steg 4: Ta bort AutoFilter samtidigt som tabellen förblir intakt

```csharp
// Clear any filter criteria applied to the table
if (table.AutoFilter != null)
{
    // Remove all filter columns – this effectively turns off the AutoFilter UI
    table.AutoFilter.FilterColumns.Clear();
}
```

Koden ovan **stänger av autofilter** för den valda tabellen utan att ta bort själva tabellen. Alla rader förblir synliga, och formler som refererar till tabellen fortsätter att fungera.

### Hur du tar bort autofilter från flera tabeller

```csharp
foreach (Table tbl in worksheet.ListObjects)
{
    if (tbl.AutoFilter != null)
    {
        tbl.AutoFilter.FilterColumns.Clear(); // delete autofilter for each table
    }
}
```

Loopen säkerställer att **hur du tar bort autofilter** från varje tabell på bladet hanteras i ett enda pass.

## Steg 5: Spara arbetsboken utan AutoFilter‑gränssnittet

```csharp
// Choose a new file name to avoid overwriting the original
string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";
workbook.Save(outputPath);
```

Efter sparandet visar öppning av `Output_NoAutoFilter.xlsx` i Excel tabellen utan några filter‑rullgardinsmenyer – exakt vad du förväntar dig när du **tar bort autofilter från excel**.

## Fullt, körbart exempel

Nedan är det kompletta programmet som samlar alla steg. Kopiera det till en konsolapplikation och kör det.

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

**Förväntad utskrift**  
När du kör programmet skriver konsolen ut:

```
AutoFilter removed. Saved file: C:\Data\Output_NoAutoFilter.xlsx
```

Att öppna den resulterande Excel‑filen visar tabellen utan några filter‑pilar, vilket bekräftar att **delete excel table filter**‑operationen lyckades.

## Vanliga frågor och

## Vad bör du lära dig härnäst?

De följande handledningarna täcker närliggande ämnen som bygger vidare på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [How to remove autofilter from Excel tables using C#](/cells/english/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-tables-using-c/)
- [Remove AutoFilter from Excel – Complete C# Guide](/cells/english/net/excel-autofilter-validation/remove-autofilter-from-excel-complete-c-guide/)
- [Clear filter UI in Excel with C# – Remove AutoFilter Button](/cells/english/net/excel-autofilter-validation/clear-filter-ui-in-excel-with-c-remove-autofilter-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}