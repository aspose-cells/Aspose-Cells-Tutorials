---
category: general
date: 2026-12-20
description: Excel-Datei in C# speichern und abwechselnde Zeilenfarben anwenden, indem
  man eine DataTable importiert und die Zeilen in nur wenigen Schritten formatiert.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save excel file c#
- apply alternating row colors
- import datatable to excel
- generate excel with alternating colors
- how to set row background color
language: de
lastmod: 2026-12-20
og_description: Excel-Datei in C# speichern und sofort abwechselnde Zeilenfarben hinzufügen.
  Erfahren Sie, wie man eine DataTable importiert, Zeilen formatiert und ein formatiertes
  Arbeitsbuch erstellt.
og_image_alt: C# console app saving an Excel workbook with alternating row colors
og_title: Excel-Datei in C# speichern – Schnellleitfaden für abwechselnde Zeilenfarben
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Save excel file c# and apply alternating row colors by importing a
    DataTable and styling rows in just a few steps.
  headline: Save excel file c# with alternating row colors
  type: TechArticle
tags:
- C#
- Excel automation
- Aspose.Cells
title: Save excel file c# with alternating row colors
url: /de/net/excel-colors-and-background-settings/save-excel-file-c-with-alternating-row-colors/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Excel-Datei in C# mit wechselnden Zeilenfarben speichern

Wenn Sie **excel-Datei in C# speichern** und die Zeilen leichter lesbar machen müssen, zeigt Ihnen diese Anleitung, wie Sie ein `DataTable` importieren, wechselnde Hintergrundfarben anwenden und die Arbeitsmappe auf die Festplatte schreiben. Sie sehen ein vollständiges, ausführbares Beispiel, das nur Aspose.Cells und Kern‑.NET‑APIs verwendet.

Das Exportieren tabellarischer Daten nach Excel ist eine häufige Aufgabe für Berichte, Analysen und Benutzer‑Download‑Funktionen. Am Ende dieses Tutorials können Sie **DataTable nach Excel importieren**, **wechselnde Zeilenfarben anwenden** und **excel-Datei in C# speichern** mit einem einzigen Methodenaufruf.

## Voraussetzungen

* .NET 6.0 oder höher installiert.
* Eine Aspose.Cells for .NET Lizenz (die kostenlose Testversion funktioniert für die Entwicklung).
* Grundkenntnisse von `DataTable`.
* Visual Studio 2022 oder eine beliebige C#‑kompatible IDE.

## Schritt 1: Projekt einrichten und Aspose.Cells hinzufügen

Erstellen Sie ein Konsolenprojekt und fügen Sie das NuGet‑Paket Aspose.Cells hinzu:

```bash
dotnet new console -n ExcelStyler
cd ExcelStyler
dotnet add package Aspose.Cells
```

Das Paket liefert `Workbook`, `Style` und verwandte Typen, die zum **excel-Datei in C# speichern** mit benutzerdefiniertem Formatieren benötigt werden.

## Schritt 2: Beispiel‑DataTable vorbereiten

Zur Demonstration erstellen wir ein kleines `DataTable`. Ersetzen Sie dies bei Bedarf durch Ihre eigene Datenquelle.

```csharp
using System;
using System.Data;

DataTable GetSampleData()
{
    var table = new DataTable("Report");
    table.Columns.Add("Id", typeof(int));
    table.Columns.Add("Name", typeof(string));
    table.Columns.Add("Score", typeof(double));

    table.Rows.Add(1, "Alice", 85.5);
    table.Rows.Add(2, "Bob", 92.0);
    table.Rows.Add(3, "Charlie", 78.3);
    table.Rows.Add(4, "Diana", 88.8);
    table.Rows.Add(5, "Ethan", 91.2);

    return table;
}
```

## Schritt 3: Arbeitsmappe erstellen und Zeilenstile definieren

Der Kern von **wie man Zeilenhintergrundfarbe festlegt** besteht darin, ein `Style[]` zu erstellen, das zwischen zwei Farbtönen wechselt. Aspose.Cells ermöglicht das Erstellen eines neuen `Style`‑Objekts für jede Zeile und das Anpassen ihrer Füllung.

```csharp
using Aspose.Cells;
using System.Drawing;

// Create a new workbook
var workbook = new Workbook();

// Retrieve the source data
DataTable dataTable = GetSampleData();

// Build a style array – one style per data row
Style[] rowStyles = new Style[dataTable.Rows.Count];
for (int i = 0; i < rowStyles.Length; i++)
{
    // Create a new style instance
    rowStyles[i] = workbook.CreateStyle();

    // Alternate between LightYellow and LightCyan
    rowStyles[i].ForegroundColor = (i % 2 == 0) ? Color.LightYellow : Color.LightCyan;
    rowStyles[i].Pattern = BackgroundType.Solid;
}
```

**Warum das funktioniert**

* `CreateStyle()` gibt einen isolierten Stil zurück, der andere Zellen nicht beeinflusst.  
* Das Setzen von `ForegroundColor` zusammen mit `Pattern = BackgroundType.Solid` füllt den Zellenhintergrund.  
* Die Modulo‑Operation (`i % 2`) erzeugt den für **wechselnde Zeilenfarben anwenden** erforderlichen Wechsel‑Effekt.

## Schritt 4: DataTable mit dem Stil‑Array importieren

Importieren Sie nun die Daten in das erste Arbeitsblatt und hängen dabei das vorgefertigte Stil‑Array an. Die `ImportDataTable`‑Überladung, die `Style[]` akzeptiert, wendet jeden Stil auf die entsprechende Zeile an.

```csharp
// Import the DataTable into the first worksheet, applying the style array
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells.ImportDataTable(dataTable, true, "A1", rowStyles);
```

Wichtige Punkte:

* `true` weist Aspose.Cells an, Spaltenüberschriften zu schreiben.  
* `"A1"` markiert die obere linke Zelle, in der die Daten beginnen.  
* Das Bereitstellen von `rowStyles` stellt sicher, dass jede importierte Zeile die korrekte Hintergrundfarbe erhält.

## Schritt 5: Gestaltete Arbeitsmappe auf die Festplatte speichern

Speichern Sie schließlich die Arbeitsmappe. Dieser Schritt erfüllt das Ziel **excel-Datei in C# speichern**.

```csharp
using System.IO;

// Define the output path – adjust as needed
string outputPath = Path.Combine(
    Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
    "StyledReport.xlsx");

// Save the workbook
workbook.Save(outputPath);

Console.WriteLine($"Workbook saved to: {outputPath}");
```

Wenn Sie `StyledReport.xlsx` öffnen, sehen Sie die Kopfzeile mit Standardformatierung und jede Datenzeile abwechselnd in LightYellow und LightCyan gefärbt.

## Vollständiges funktionierendes Beispiel

Kopieren, fügen Sie ein und führen Sie das folgende eigenständige Programm aus:



## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Codebeispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, weitere API‑Funktionen zu beherrschen und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [Wechselnde Zeilenfarben in Excel mit C# anwenden – Komplettanleitung](/cells/english/net/excel-colors-and-background-settings/apply-alternating-row-colors-in-excel-with-c-complete-guide/)
- [Hintergrundfarbe zu Excel hinzufügen – Wechselnde Zeilenstile in C#](/cells/english/net/excel-colors-and-background-settings/add-background-color-excel-alternating-row-styles-in-c/)
- [Wie man wechselnde Spaltenfarben in Excel mit C# hinzufügt](/cells/english/net/excel-colors-and-background-settings/how-to-add-alternating-column-colors-in-excel-using-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}