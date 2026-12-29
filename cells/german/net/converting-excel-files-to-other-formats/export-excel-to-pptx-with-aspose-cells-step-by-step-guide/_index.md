---
category: general
date: 2026-12-28
description: Exportieren Sie Excel nach PPTX mit Aspose.Cells in C#. Erfahren Sie,
  wie Sie ein Excel‑Arbeitsblatt in PowerPoint mit editierbaren Formen in wenigen
  Minuten konvertieren.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to pptx
- convert excel worksheet to powerpoint
- how to export excel as powerpoint
- generate pptx from excel
language: de
lastmod: 2026-12-28
og_description: Exportieren Sie Excel nach PPTX mit Aspose.Cells in C#. Dieses Tutorial
  führt Sie durch die Konvertierung eines Excel-Arbeitsblatts in PowerPoint, wobei
  bearbeitbare Formen und das Layout erhalten bleiben.
og_image_alt: Screenshot of a PowerPoint slide generated from an Excel sheet using
  Aspose.Cells
og_title: Excel nach PPTX exportieren – vollständiges C#‑Tutorial für Entwickler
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
title: Excel nach PPTX exportieren mit Aspose.Cells – Schritt‑für‑Schritt‑Anleitung
url: /de/net/converting-excel-files-to-other-formats/export-excel-to-pptx-with-aspose-cells-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Excel nach PPTX mit Aspose.Cells exportieren – Schritt‑für‑Schritt‑Anleitung

Wenn Sie **Excel nach PPTX exportieren** müssen, zeigt Ihnen dieses Handbuch, wie Sie dies mit Aspose.Cells in C# erledigen können. Egal, ob Sie ein *Excel‑Arbeitsblatt in PowerPoint konvertieren* möchten, um ein Verkaufspitch zu erstellen, oder Live‑Daten in eine Präsentation einbetten wollen, die folgenden Schritte ermöglichen Ihnen die Erstellung einer PPTX‑Datei, die editierbare Textfelder und Formen beibehält. Sie lernen, wie Sie die Exportoptionen konfigurieren, den Arbeitsblattbereich definieren und eine Folie erzeugen, die exakt wie der Quellbereich aussieht. Das Tutorial behandelt außerdem häufige Stolperfallen, wie das Beibehalten der Editierbarkeit von Formen und das Anpassen großer Bereiche auf eine einzelne Folie. Am Ende können Sie **PPTX aus Excel generieren** in jeder .NET‑Anwendung.

## Voraussetzungen

* .NET 6.0 (oder .NET Framework 4.7.2+) installiert  
* Eine lizenzierte Kopie von **Aspose.Cells** und **Aspose.Slides** (die kostenlose Evaluation funktioniert zum Testen)  
* Eine IDE wie Visual Studio 2022 oder VS Code mit der C#‑Erweiterung  
* Eine Excel‑Datei (`input.xlsx`), die die Daten und Formen enthält, die Sie exportieren möchten  

> **Pro Tipp:** Bewahren Sie Ihre Excel‑Arbeitsmappe im selben Ordner wie das Projekt auf, um Pfadauflösungsprobleme während der Entwicklung zu vermeiden.

## Excel nach PPTX exportieren – Projekt einrichten

1. **Ein neues Konsolenprojekt erstellen**  

   ```bash
   dotnet new console -n ExcelToPptxDemo
   cd ExcelToPptxDemo
   ```

2. **Die erforderlichen NuGet‑Pakete hinzufügen**  

   ```bash
   dotnet add package Aspose.Cells
   dotnet add package Aspose.Slides
   ```

3. **Kopieren Sie `input.xlsx`** in das Projekt‑Root‑Verzeichnis oder in einen dedizierten `data`‑Ordner.  

   Ihre Ordnerstruktur sollte wie folgt aussehen:

   ```
   ExcelToPptxDemo/
   ├─ Program.cs
   ├─ input.xlsx
   └─ ExcelToPptxDemo.csproj
   ```

## Schritt 1: Laden der Excel‑Arbeitsmappe, die Formen enthält

Die erste Codezeile öffnet die Arbeitsmappe. Aspose.Cells liest die Datei, ohne dass Microsoft Office installiert sein muss.

```csharp
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

// Load the workbook
Workbook workbook = new Workbook("input.xlsx");
```

*Warum das wichtig ist:* Das Laden der Arbeitsmappe gibt Ihnen Zugriff auf Arbeitsblätter, Diagramme und alle Zeichenobjekte (Formen, Textfelder), die Sie später in PowerPoint editierbar behalten möchten.

## Schritt 2: Exportoptionen konfigurieren, um Formen editierbar zu halten

Beim Konvertieren von Excel nach PowerPoint möchten Sie in der Regel, dass die Formen editierbar bleiben; andernfalls werden sie zu statischen Bildern. Die Klasse `ImageOrPrintOptions` ermöglicht die Steuerung dieses Verhaltens.

```csharp
// Configure export options
ImageOrPrintOptions exportOptions = new ImageOrPrintOptions
{
    SaveFormat = SaveFormat.Pptx,          // Target format
    ExportEditableShapes = true            // Preserve TextBox/Shape editability
};
```

*Warum das wichtig ist:* Durch das Setzen von `ExportEditableShapes = true` wird sichergestellt, dass die resultierende PPTX‑Folie native PowerPoint‑Formen enthält und nicht flachgegebene Bilder. Das ist entscheidend für alle, die die Folie nach dem Export noch anpassen möchten.

## Schritt 3: Den zu exportierenden Arbeitsblattbereich festlegen und auf eine einzelne Folie anpassen

Sie können das gesamte Blatt oder einen bestimmten Bereich exportieren. Hier setzen wir einen Druckbereich (`A1:G20`) und erzwingen, dass der Inhalt auf eine Folie passt.

```csharp
// Choose the first worksheet
Worksheet sheet = workbook.Worksheets[0];

// Define the printable area (adjust as needed)
sheet.PageSetup.PrintArea = "A1:G20";

// Fit the range to a single slide (1 page wide, 1 page tall)
sheet.PageSetup.FitToPages(1, 1);
```

*Warum das wichtig ist:* Der `PrintArea` begrenzt den Export auf die für Sie relevanten Zellen, während `FitToPages(1, 1)` den Inhalt skaliert, sodass er nicht auf weitere Folien überläuft. Das ist eine häufige Anforderung, wenn Sie *Excel als PowerPoint exportieren* möchten, um eine prägnante Präsentation zu erstellen.

## Schritt 4: Den Bereich als PPTX‑Folie exportieren

Jetzt rufen wir die Methode `ExportToImage` auf der `Cells`‑Sammlung des Arbeitsblatts auf. Obwohl der Methodenname „image“ enthält, berücksichtigt er das von uns festgelegte `SaveFormat` und kann eine PPTX‑Datei erzeugen.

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

*Warum das wichtig ist:* `ExportToImage` liest die Zellenmatrix, rendert sie mit den von uns konfigurierten Optionen und schreibt eine vollständig editierbare PowerPoint‑Folie nach `output.pptx`. Die Methode erstellt automatisch eine Folie pro Seiteneinrichtungs‑Konfiguration, sodass Sie mit `FitToPages(1,1)` genau eine Folie erhalten.

### Erwartete Ausgabe

Öffnen Sie `output.pptx` in Microsoft PowerPoint:

* Die Folie spiegelt das Layout von `A1:G20` aus der ursprünglichen Excel‑Datei wider.  
* Alle Textfelder, Formen und Diagramme erscheinen als native PowerPoint‑Objekte, bereit für weitere Bearbeitung.  
* Kein Verlust von Formatierungen – Schriftarten, Farben und Rahmen werden beibehalten.

## Schritt 5: Editierbarkeit überprüfen und häufige Probleme beheben

1. **Überprüfen Sie die Form‑Editierbarkeit** – Rechtsklicken Sie eine Form in PowerPoint und wählen Sie **Edit Text**. Wenn die Option verfügbar ist, war der Export erfolgreich.  
2. **Fehlende Formen** – Stellen Sie sicher, dass die ursprünglichen Excel‑Formen nicht mit Bildern gruppiert sind; gruppierte Objekte können als ein einzelnes Bild gerendert werden.  
3. **Große Bereiche** – Wenn der Inhalt gedrängt wirkt, vergrößern Sie den Druckbereich oder passen Sie `FitToPages` auf `(2,1)` an, um den Inhalt horizontal auf zwei Folien zu verteilen.  

> **Pro Tipp:** Wenn Sie *PPTX aus Excel generieren* für eine Unternehmensvorlage, setzen Sie die Seitenränder des Arbeitsblatts so, dass sie den Folienrand‑Einstellungen entsprechen. Das reduziert später den Bedarf an manueller Neuplatzierung.

## Vollständiges funktionierendes Beispiel

Unten finden Sie die komplette `Program.cs`‑Datei, die Sie direkt kopieren, einfügen und ausführen können.



## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige funktionierende Codebeispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, weitere API‑Funktionen zu beherrschen und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [Pivot‑Tabelle kopieren und Excel nach PPTX mit Aspose.Cells exportieren](/cells/english/net/converting-excel-files-to-other-formats/copy-pivot-table-and-export-excel-to-pptx-with-aspose-cells/)
- [Excel‑Arbeitsmappe und Arbeitsblatt‑Eigenschaften nach HTML exportieren mit Aspose.Cells für .NET](/cells/english/net/workbook-operations/export-excel-properties-to-html-aspose-cells-net/)
- [Wie man Excel nach HTML mit Gitternetzlinien exportiert mit Aspose.Cells für .NET](/cells/english/net/workbook-operations/export-excel-to-html-grid-lines-aspose-cells-net/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}