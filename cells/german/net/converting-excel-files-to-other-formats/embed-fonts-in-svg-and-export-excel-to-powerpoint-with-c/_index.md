---
category: general
date: 2026-11-28
description: Schriften in SVG mit Aspose.Cells für .NET einbetten und lernen, wie
  man Excel nach PowerPoint exportiert, die Arbeitsmappe als SVG speichert und Excel
  aus JSON in C# befüllt.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- embed fonts in svg
- export excel to powerpoint
- save workbook as svg
- populate excel from json
language: de
lastmod: 2026-11-28
og_description: Schriften in SVG mit Aspose.Cells für .NET einbetten, dann Excel nach
  PowerPoint exportieren, Arbeitsmappe als SVG speichern und Excel aus JSON mit C#
  füllen.
og_image_alt: Screenshot showing an SVG file with embedded fonts generated from a
  C# workbook
og_title: Schriftarten in SVG einbetten und Excel nach PowerPoint exportieren – C#‑Leitfaden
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
title: Schriftarten in SVG einbetten und Excel mit C# nach PowerPoint exportieren
url: /de/net/converting-excel-files-to-other-formats/embed-fonts-in-svg-and-export-excel-to-powerpoint-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Schriftarten in SVG einbetten und Excel nach PowerPoint exportieren mit C#

Wenn Sie **Schriftarten in SVG einbetten** müssen, während Sie mit Excel‑Dateien in C# arbeiten, zeigt Ihnen dieser Leitfaden eine vollständige End‑zu‑End‑Lösung. Sie lernen außerdem, wie Sie **Excel nach PowerPoint exportieren**, **Arbeitsmappe als SVG speichern** und **Excel aus JSON befüllen** mit Aspose.Cells für .NET.

Diese Szenarien sind häufig beim Erstellen von Reporting‑Dashboards, beim Generieren druckbarer Grafiken oder bei der Automatisierung datengetriebener Präsentationen. Am Ende des Tutorials verfügen Sie über vier ausführbare Code‑Beispiele, die Sie in jedes .NET‑Projekt einbinden können.

## Voraussetzungen

- .NET 6.0 oder höher (der Code funktioniert auch mit .NET Framework 4.7+)
- Aspose.Cells für .NET NuGet‑Paket (`Install-Package Aspose.Cells`)
- Grundlegende Kenntnisse in C# und JSON‑Syntax
- Eine IDE wie Visual Studio 2022 (jeder Editor, der .cs‑Dateien unterstützt, funktioniert)

---

![Beispiel für eingebettete Schriftarten in SVG](/images/embed-fonts-svg.png){: .align-center }

*Das obige Bild zeigt eine SVG‑Datei, die eingebettete Schriftartdaten enthält und sicherstellt, dass der Text auf jedem Gerät korrekt dargestellt wird.*

## 1. Schriftarten in SVG mit Aspose.Cells einbetten

Das Einbetten von Schriftarten stellt sicher, dass das von Ihnen erzeugte SVG in jedem Browser identisch aussieht, selbst wenn die Zielmaschine die ursprüngliche Schriftart nicht installiert hat. Aspose.Cells stellt dafür zwei Eigenschaften in `SvgSaveOptions` bereit:

- `EmbedFonts` – fügt die Schriftdateien in das SVG ein.
- `FontVariationSelectors` – fügt Unterstützung für Unicode‑Variationsselektoren hinzu (nützlich für komplexe Schriftsysteme).

### Schritt‑für‑Schritt‑Implementierung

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

**Warum es funktioniert:**  
`EmbedFonts` kopiert die von der Arbeitsmappe referenzierten Schriftdateien in den `<defs>`‑Abschnitt des SVG. Wenn ein Browser die Datei lädt, liest er die eingebetteten `<font-face>`‑Definitionen und rendert den Text exakt so, wie er in Excel erscheint. `FontVariationSelectors` stellt sicher, dass Zeichen, die Unicode‑Variationsselektoren benötigen (z. B. Emoji oder bestimmte asiatische Schriftsysteme), erhalten bleiben.

**Häufige Stolperfallen**

- Die Quellarbeitsmappe muss eine Schriftart verwenden, die auf dem ausführenden Rechner installiert ist; andernfalls kann Aspose sie nicht einbetten.
- Große Schriftdateien vergrößern die SVG‑Datei. Verwenden Sie nur die tatsächlich benötigten Schriftarten.

---

## 2. Arbeitsmappe als SVG speichern (ohne Schriftarten‑Einbettung)

Manchmal benötigen Sie nur ein leichtgewichtiges SVG und sind bereit, sich auf die auf dem Betrachter installierten Schriftarten zu verlassen. Die gleiche `SvgSaveOptions`‑Klasse ermöglicht es, das Einbetten zu deaktivieren.

### Code‑Beispiel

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

**Ergebnis:**  
Das erzeugte `Sample.svg` enthält reine Textelemente, die auf die ursprünglichen Schriftfamiliennamen verweisen. Fehlen dem Betrachter diese Schriftarten, fällt der Text auf die systemweite Standardschrift zurück.

---

## 3. Excel nach PowerPoint exportieren und OLE‑Objekte editierbar behalten

PowerPoint‑Präsentationen müssen häufig Diagramme, Tabellen oder andere OLE‑Objekte einbetten, die nach dem Export editierbar bleiben. Aspose.Cells’ `PresentationExportOptions` bietet einen einzigen Schalter, um OLE‑Inhalte zu erhalten.

### Schritt‑für‑Schritt‑Implementierung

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

**Erklärung:**  
Wenn `ExportOleObjects` auf `true` gesetzt ist, wird jedes OLE‑Objekt aus dem Arbeitsblatt in eine native PowerPoint‑Form konvertiert, die die ursprünglich eingebettete Datei bewahrt. Benutzer können die Form in PowerPoint doppelklicken, um den OLE‑Inhalt in der Quellanwendung (Word, Excel usw.) zu öffnen und direkt zu bearbeiten.

**Tipps**

- Stellen Sie sicher, dass der Ziel‑PowerPoint‑Betrachter OLE‑Bearbeitung unterstützt (Desktop‑PowerPoint tut es; einige Online‑Betrachter möglicherweise nicht).
- Große OLE‑Objekte vergrößern die PPTX‑Datei; erwägen Sie, Bilder vor dem Einbetten zu komprimieren.

---

## 4. Excel aus JSON mit Smart Marker befüllen (Master‑Detail)

Smart Marker ermöglicht das Zusammenführen von JSON-, XML‑ oder DataTable‑Daten in eine Excel‑Vorlage, ohne Schleifen‑Code schreiben zu müssen. Die Option `RepeatWorksheet` erzeugt für jeden Master‑Datensatz ein neues Arbeitsblatt, was sich ideal für Master‑Detail‑Berichte wie Bestellungen mit Positionszeilen eignet.

### Vollständige Anleitung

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

**Wie es funktioniert:**  
Smart Marker durchsucht die Vorlage nach Platzhaltern, die von `${}` umgeben sind. Wenn `RepeatWorksheet` auf `true` gesetzt ist, klont der Prozessor das Vorlagen‑Arbeitsblatt für jedes JSON‑Objekt der obersten Ebene (jede Bestellung). In jedem geklonten Blatt wird das `Lines`‑Array zu einer Tabelle erweitert, wodurch ein klassisches Master‑Detail‑Layout entsteht.

**Grenzfälle, die zu beachten sind**

- Enthält die JSON‑Struktur Null‑Werte, schreibt Smart Marker leere Zellen; dieses Verhalten können Sie mit `sm.Options.NullValue` anpassen.
- Große JSON‑Payloads können zu hohem Speicherverbrauch führen; erwägen Sie, die Daten zu streamen oder in Batches zu verarbeiten.

---

## 5. Alles zusammenführen – ein komplettes Beispielprojekt

Unten finden Sie eine minimale Konsolenanwendung, die alle vier Szenarien in einer ausführbaren Datei demonstriert. Sie können sie ausführen, nachdem Sie die Dateipfade angepasst haben.



## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, weitere API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [Wie man Schriftarten in SVG einbettet, wenn Excel‑Dateien in SVG und PowerPoint konvertiert werden](/cells/english/net/converting-excel-files-to-other-formats/how-to-embed-fonts-in-svg-when-converting-excel-files-to-svg/)
- [Excel‑Arbeitsmappe als PDF mit benutzerdefinierten Schriftarten speichern mit Aspose.Cells für .NET](/cells/english/net/workbook-operations/save-excel-workbook-pdf-custom-fonts-aspose-cells-net/)
- [Schriftarten in HTML einbetten – Excel‑Arbeitsmappe nach HTML exportieren mit Aspose.Cells](/cells/english/net/exporting-excel-to-html-with-advanced-options/embed-fonts-in-html-export-excel-workbook-to-html-with-aspos/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}