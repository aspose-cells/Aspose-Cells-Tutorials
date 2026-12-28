---
category: general
date: 2026-12-28
description: Maak een Excel-werkmap in C# en geef het Excel-werkblad een naam terwijl
  je aangepaste metadata schrijft. Volg deze stapsgewijze handleiding om een XLSB‑bestand
  te genereren.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook
- set worksheet name
- name excel worksheet
- create worksheet with name
- write custom metadata
language: nl
lastmod: 2026-12-28
og_description: Maak een Excel-werkmap in C# en geef het Excel-werkblad een naam terwijl
  je aangepaste metadata schrijft. Deze tutorial toont een volledige, uitvoerbare
  oplossing.
og_image_alt: Create excel workbook illustration showing a saved XLSB file with custom
  metadata
og_title: Excel-werkmap maken en werkbladnaam instellen in C# – volledige gids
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
title: Maak een Excel-werkmap en stel de werkbladnaam in C#
url: /nl/net/excel-workbook/create-excel-workbook-and-set-worksheet-name-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Maak Excel-werkmap en stel werkbladnaam in C#

Als je programmatically **excel-werkmap maken** moet, laat deze gids je precies zien hoe. Je leert de werkbladnaam in te stellen, aangepaste metadata toe te voegen en het bestand op te slaan als een binair XLSB-werkboek — alles in een paar beknopte stappen.

Werken met Excel‑bestanden is een veelvoorkomende eis voor rapportage, data‑export of geautomatiseerde documentgeneratie. Deze tutorial behandelt alles wat je nodig hebt, van projectopzet tot het uiteindelijk opgeslagen bestand, en maakt gebruik van de Aspose.Cells‑bibliotheek omdat deze het XLSB‑formaat ondersteunt zonder dat Microsoft Office op de hostmachine vereist is.

## Vereisten

* .NET 6.0 SDK of later (de code werkt ook met .NET Framework 4.6+).  
* Een ontwikkelomgeving zoals Visual Studio 2022 of VS Code.  
* Het **Aspose.Cells for .NET** NuGet‑pakket (`Install-Package Aspose.Cells`).  
* Schrijfrechten voor de uitvoermap die je opgeeft.

Er is geen extra configuratie vereist; de bibliotheek wordt geleverd met alle codecs die nodig zijn voor XLSB.

## Stap 1: Excel-werkmap maken met Aspose.Cells

De eerste bewerking is het instantieren van een **Workbook**‑object. Dit object vertegenwoordigt het volledige Excel‑bestand en geeft je toegang tot de collectie werkbladen.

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

Het op deze manier maken van de werkmap zorgt ervoor dat het bestand **in het geheugen** staat en klaar is voor verdere aanpassingen voordat je het naar schijf schrijft.

## Stap 2: Werkbladnaam instellen (set worksheet name)

Nu je een werkbladreferentie hebt, kun je de **werkbladnaam instellen**. Het geven van een betekenisvolle naam verbetert de leesbaarheid wanneer gebruikers het bestand later openen.

```csharp
            // Step 2: Rename the default worksheet
            sheet.Name = "DataSheet";

            // Alternative: create a new worksheet with a specific name
            // Worksheet newSheet = workbook.Worksheets.Add("Summary");
```

De `Name`‑eigenschap is de meest directe manier om een **excel‑werkblad te benoemen**. Als je later een **werkblad met naam wilt maken**, gebruik dan de `Add(string)`‑overload zoals in de commentaar getoond.

## Stap 3: Aangepaste metadata schrijven (write custom metadata)

Excel‑werkboeken kunnen willekeurige sleutel‑waardeparen opslaan die *aangepaste documenteigenschappen* worden genoemd. Deze zijn nuttig voor het bijhouden van rapport‑ID's, auteurinformatie of andere zakelijke context.

```csharp
            // Step 3: Add custom document properties to the workbook
            workbook.CustomDocumentProperties.Add("ReportId", 12345);
            workbook.CustomDocumentProperties.Add("GeneratedBy", "MyApp");
```

De `CustomDocumentProperties`‑collectie gedraagt zich als een woordenboek. Elke invoer wordt bewaard in het XLSX/XLSB‑bestand en kan later door andere tools of bij volgende uitvoeringen van je applicatie worden gelezen.

## Stap 4: Werkmap opslaan in binair XLSB‑formaat

Sla tenslotte de werkmap op schijf op met de `Save`‑methode. De `SaveFormat.Xlsb`‑enum instrueert Aspose.Cells om een binair XLSB‑bestand te schrijven, wat compacter is dan het standaard XLSX.

```csharp
            // Step 4: Save the workbook as an XLSB file
            string outputPath = @"YOUR_DIRECTORY\output.xlsb";
            workbook.Save(outputPath, SaveFormat.Xlsb);

            Console.WriteLine($"Workbook saved successfully to {outputPath}");
        }
    }
}
```

Wanneer je het programma uitvoert, zie je een console‑bericht dat de locatie van het nieuw aangemaakte bestand bevestigt.

### Verwacht resultaat

* Een bestand met de naam `output.xlsb` verschijnt in de opgegeven map.  
* Het openen van het bestand in Excel toont één blad met de titel **DataSheet**.  
* In **File → Info → Properties → Advanced Properties → Custom** vind je de twee aangepaste eigenschappen (`ReportId` = 12345, `GeneratedBy` = MyApp).

![Create excel workbook illustration](image.png){.align-center alt="Create excel workbook illustration showing a saved XLSB file with custom metadata"}

## Veelvoorkomende variaties en randgevallen

### Meerdere werkbladen toevoegen met specifieke namen

Als je rapport meerdere bladen nodig heeft, herhaal dan de `Add`‑methode:

```csharp
Worksheet summary = workbook.Worksheets.Add("Summary");
Worksheet details = workbook.Worksheets.Add("Details");
```

### Bestaande bestanden afhandelen

Pogingen om een bestand te overschrijven dat in Excel geopend is, veroorzaken een `IOException`. Plaats de `Save`‑aanroep in een `try/catch`‑blok en sluit het bestand of kies een nieuwe naam.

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

### Werkblad‑niveau data instellen

Om cellen te vullen, gebruik je de `Cells`‑collectie van een werkblad:

```csharp
sheet.Cells["A1"].PutValue("Hello, world!");
sheet.Cells["B2"].PutValue(2024);
```

### Werkmap‑niveau aangepaste eigenschappen instellen

Als je metadata nodig hebt die van toepassing is op de hele werkmap (zoals getoond in Stap 3), blijf dan `workbook.CustomDocumentProperties` gebruiken. Er is geen aparte werkblad‑niveau collectie voor aangepaste eigenschappen in Aspose.Cells.

## Pro‑tips

* **Performance tip:** Bij het maken van grote werkboeken, schakel automatische berekening uit (`workbook.Settings.CalculateFormula = false`) totdat je alle data hebt ingevuld.  
* **Memory tip:** Voor zeer grote XLSB‑bestanden, overweeg streaming‑API's (`Workbook.CreateStream`) om te voorkomen dat het volledige bestand in het geheugen wordt geladen.  
* **Compatibility tip:** XLSB wordt ondersteund door Excel 2007 en later. Als je oudere versies moet ondersteunen, schakel dan over naar `SaveFormat.Xlsx`.

## Conclusie

Je weet nu hoe je een **excel-werkmap kunt maken**, een **werkbladnaam kunt instellen**, en **aangepaste metadata kunt schrijven** met Aspose.Cells in C#. De volledige oplossing toont een schoon, herbruikbaar patroon dat je kunt uitbreiden voor rapporten met meerdere bladen, uitgebreidere metadata, of alternatieve uitvoerformaten zoals XLSX of CSV.

Vervolgens kun je het volgende onderzoeken:

* **cellen vullen met data** (`sheet.Cells["A1"].PutValue("Hello")`);
* **opmaak toepassen** (`Style style = workbook.CreateStyle(); style.Font.Color = System.Drawing.Color.Blue;`);
* **exporteren naar PDF** (`workbook.Save("report.pdf", SaveFormat.Pdf)`).

Deze onderwerpen bouwen direct voort op de hier behandelde concepten en helpen je robuuste, geautomatiseerde Excel‑oplossingen te maken voor elke .NET‑applicatie. Veel programmeerplezier!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden gedemonstreerd. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap‑uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Excel-werkmap maken – Aangepaste eigenschappen toevoegen en opslaan als XLSB](/cells/english/net/document-properties/create-excel-workbook-add-custom-properties-and-save-as-xlsb/)
- [Excel-werkmap maken en gegevens schrijven in C# – Volledige stap‑voor‑stap‑gids](/cells/english/net/excel-workbook/create-excel-workbook-and-write-data-in-c-full-step-by-step/)
- [Excel-werkmap maken en datum toevoegen aan werkblad in C#](/cells/english/net/excel-workbook/create-excel-workbook-and-add-date-to-worksheet-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}