---
category: general
date: 2026-12-28
description: Vytvořte excelový sešit v C# a pojmenujte list Excel při zápisu vlastních
  metadat. Postupujte podle tohoto krok‑za‑krokem průvodce a vytvořte soubor XLSB.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook
- set worksheet name
- name excel worksheet
- create worksheet with name
- write custom metadata
language: cs
lastmod: 2026-12-28
og_description: Vytvořte excelový sešit v C# a pojmenujte list Excel při zapisování
  vlastních metadat. Tento návod ukazuje kompletní, spustitelné řešení.
og_image_alt: Create excel workbook illustration showing a saved XLSB file with custom
  metadata
og_title: Vytvořte Excel sešit a nastavte název listu v C# – kompletní průvodce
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
title: Vytvořte sešit Excel a nastavte název listu v C#
url: /cs/net/excel-workbook/create-excel-workbook-and-set-worksheet-name-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Vytvořte excel sešit a nastavte název listu v C#

Pokud potřebujete **vytvořit excel sešit** programově, tento průvodce vám ukáže přesně jak. Naučíte se nastavit název listu, přidat vlastní metadata a uložit soubor jako binární XLSB sešit – vše během několika stručných kroků.

Práce se soubory Excel je běžnou potřebou pro reportování, export dat nebo automatizovanou generaci dokumentů. Tento tutoriál pokrývá vše, co potřebujete, od nastavení projektu až po finální uložený soubor, a používá knihovnu Aspose.Cells, protože dokáže pracovat s formátem XLSB bez nutnosti Microsoft Office na hostitelském stroji.

## Předpoklady

* .NET 6.0 SDK nebo novější (kód také funguje s .NET Framework 4.6+).  
* Vývojové prostředí jako Visual Studio 2022 nebo VS Code.  
* NuGet balíček **Aspose.Cells for .NET** (`Install-Package Aspose.Cells`).  
* Oprávnění k zápisu do výstupního adresáře, který zadáte.

Žádná další konfigurace není vyžadována; knihovna obsahuje všechny kodeky potřebné pro XLSB.

## Krok 1: Vytvořte excel sešit pomocí Aspose.Cells

Prvním krokem je vytvořit instanci objektu **Workbook**. Tento objekt představuje celý soubor Excel a poskytuje přístup k jeho kolekci listů.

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

Vytvoření sešitu tímto způsobem zajišťuje, že soubor je **v paměti** a připravený k dalším úpravám před zápisem na disk.

## Krok 2: Nastavte název listu (set worksheet name)

Jakmile máte referenci na list, můžete **nastavit název listu**. Dát smysluplný název zlepšuje čitelnost, když uživatelé soubor později otevřou.

```csharp
            // Step 2: Rename the default worksheet
            sheet.Name = "DataSheet";

            // Alternative: create a new worksheet with a specific name
            // Worksheet newSheet = workbook.Worksheets.Add("Summary");
```

Vlastnost `Name` je nejpřímější způsob, jak **přejmenovat excel list**. Pokud později potřebujete **vytvořit list s názvem**, použijte přetížení `Add(string)`, jak je ukázáno v komentáři.

## Krok 3: Zapište vlastní metadata (write custom metadata)

Excel sešity mohou ukládat libovolné páry klíč‑hodnota nazývané *vlastní vlastnosti dokumentu*. Ty jsou užitečné pro sledování ID reportu, informací o autorovi nebo jakéhokoli jiného obchodního kontextu.

```csharp
            // Step 3: Add custom document properties to the workbook
            workbook.CustomDocumentProperties.Add("ReportId", 12345);
            workbook.CustomDocumentProperties.Add("GeneratedBy", "MyApp");
```

Kolekce `CustomDocumentProperties` se chová jako slovník. Každý záznam je uložen uvnitř souboru XLSX/XLSB a může být načten jinými nástroji nebo při pozdějším spuštění vaší aplikace.

## Krok 4: Uložte sešit v binárním formátu XLSB

Nakonec uložte sešit na disk pomocí metody `Save`. Výčtový typ `SaveFormat.Xlsb` říká Aspose.Cells, aby zapsal binární soubor XLSB, který je kompaktnější než standardní XLSX.

```csharp
            // Step 4: Save the workbook as an XLSB file
            string outputPath = @"YOUR_DIRECTORY\output.xlsb";
            workbook.Save(outputPath, SaveFormat.Xlsb);

            Console.WriteLine($"Workbook saved successfully to {outputPath}");
        }
    }
}
```

Když spustíte program, zobrazí se zpráva v konzoli potvrzující umístění nově vytvořeného souboru.

### Očekávaný výsledek

* Soubor pojmenovaný `output.xlsb` se objeví ve zvoleném adresáři.  
* Otevření souboru v Excelu zobrazí jediný list s názvem **DataSheet**.  
* V **File → Info → Properties → Advanced Properties → Custom** najdete dvě vlastní vlastnosti (`ReportId` = 12345, `GeneratedBy` = MyApp).

![Create excel workbook illustration](image.png){.align-center alt="Ilustrace vytvoření excel sešitu zobrazující uložený soubor XLSB s vlastními metadaty"}

## Běžné varianty a okrajové případy

### Přidání více listů s konkrétními názvy

Pokud váš report vyžaduje několik listů, opakujte metodu `Add`:

```csharp
Worksheet summary = workbook.Worksheets.Add("Summary");
Worksheet details = workbook.Worksheets.Add("Details");
```

### Zpracování existujících souborů

Pokus o přepsání souboru, který je otevřený v Excelu, vyvolá `IOException`. Zabalte volání `Save` do bloku `try/catch` a buď soubor zavřete, nebo zvolte nový název.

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

### Nastavení dat na úrovni listu

Pro naplnění buněk použijte kolekci `Cells` listu:

```csharp
sheet.Cells["A1"].PutValue("Hello, world!");
sheet.Cells["B2"].PutValue(2024);
```

### Nastavení vlastních vlastností na úrovni sešitu

Pokud potřebujete metadata, která platí pro celý sešit (jak je ukázáno v kroku 3), pokračujte v používání `workbook.CustomDocumentProperties`. V Aspose.Cells neexistuje samostatná kolekce vlastních vlastností na úrovni listu.

## Profesionální tipy

* **Tip na výkon:** Při vytváření velkých sešitů vypněte automatické výpočty (`workbook.Settings.CalculateFormula = false`) až po naplnění všech dat.  
* **Tip na paměť:** Pro velmi velké soubory XLSB zvažte streamingové API (`Workbook.CreateStream`), abyste se vyhnuli načítání celého souboru do paměti.  
* **Tip na kompatibilitu:** XLSB je podporováno v Excel 2007 a novějších. Pokud potřebujete podporovat starší verze, přepněte na `SaveFormat.Xlsx`.

## Závěr

Nyní víte, jak **vytvořit excel sešit**, **nastavit název listu** a **zapsat vlastní metadata** pomocí Aspose.Cells v C#. Kompletní řešení ukazuje čistý, znovupoužitelný vzor, který můžete rozšířit pro vícelistové reporty, bohatší metadata nebo alternativní výstupní formáty jako XLSX nebo CSV.

Dále můžete zkoumat:

* **naplnit buňky daty** (`sheet.Cells["A1"].PutValue("Hello")`);
* **aplikovat stylování** (`Style style = workbook.CreateStyle(); style.Font.Color = System.Drawing.Color.Blue;`);
* **exportovat do PDF** (`workbook.Save("report.pdf", SaveFormat.Pdf)`).

Tyto témata navazují přímo na zde probírané koncepty a pomohou vám vytvořit robustní, automatizovaná Excel řešení pro jakoukoli .NET aplikaci. Šťastné programování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Vytvořit Excel sešit – Přidat vlastní vlastnosti a uložit jako XLSB](/cells/english/net/document-properties/create-excel-workbook-add-custom-properties-and-save-as-xlsb/)
- [Vytvořit Excel sešit a zapisovat data v C# – Kompletní krok‑za‑krokem průvodce](/cells/english/net/excel-workbook/create-excel-workbook-and-write-data-in-c-full-step-by-step/)
- [Vytvořit excel sešit a přidat datum do listu v C#](/cells/english/net/excel-workbook/create-excel-workbook-and-add-date-to-worksheet-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}