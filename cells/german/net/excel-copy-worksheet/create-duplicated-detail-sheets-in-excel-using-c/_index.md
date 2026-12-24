---
category: general
date: 2026-10-07
description: Erstelle duplizierte Detailblätter in Excel mit C#. Erfahre, wie du mehrere
  Arbeitsblätter generierst und in einem Durchlauf einen Bericht aus Tabellen erstellst.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create duplicated detail sheets
- how to generate multiple worksheets
- generate excel report from tables
language: de
lastmod: 2026-10-07
og_description: Erstelle duplizierte Detailblätter in Excel mit C#. Dieses Tutorial
  zeigt, wie man mehrere Arbeitsblätter erzeugt und einen vollständigen Excel‑Bericht
  aus Tabellen erstellt.
og_image_alt: Screenshot of an Excel file that has create duplicated detail sheets
  output
og_title: Erstelle duplizierte Detailblätter in Excel – Schritt‑für‑Schritt C#‑Leitfaden
schemas:
- author: Aspose
  dateModified: '2026-10-07'
  description: Create duplicated detail sheets in Excel using C#. Learn how to generate
    multiple worksheets and build a report from tables in a single run.
  headline: Create duplicated detail sheets in Excel using C#
  type: TechArticle
- description: Create duplicated detail sheets in Excel using C#. Learn how to generate
    multiple worksheets and build a report from tables in a single run.
  name: Create duplicated detail sheets in Excel using C#
  steps:
  - name: '**Obtain the data source** that contains a master table and two detail
      tables.'
    text: '**Obtain the data source** that contains a master table and two detail
      tables.'
  - name: '**Configure the Smart‑marker processor** so each duplicated detail sheet
      receives a unique name.'
    text: '**Configure the Smart‑marker processor** so each duplicated detail sheet
      receives a unique name.'
  - name: '**Create a new workbook** and place a smart‑marker that references the
      master table.'
    text: '**Create a new workbook** and place a smart‑marker that references the
      master table.'
  - name: '**Run the processor** to generate the master sheet and all detail sheets.'
    text: '**Run the processor** to generate the master sheet and all detail sheets.'
  - name: '**Save the workbook** – each detail sheet now has a distinct name.'
    text: '**Save the workbook** – each detail sheet now has a distinct name.'
  type: HowTo
tags:
- C#
- Excel automation
- Aspose.Cells
title: Erstelle duplizierte Detailblätter in Excel mit C#
url: /de/net/excel-copy-worksheet/create-duplicated-detail-sheets-in-excel-using-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Erstellen von duplizierten Detailblättern in Excel mit C#

Wenn Sie **duplizierte Detailblätter** in einer Excel-Arbeitsmappe erstellen müssen, führt Sie diese Anleitung durch den gesamten Prozess. Sie sehen, wie Sie **mehrere Arbeitsblätter** aus einem Master‑Detail‑Datensatz generieren und einen professionellen Excel‑Report direkt aus Tabellen erzeugen.

Das Erzeugen eines Excel‑Reports aus Tabellen ist eine häufige Anforderung für Abrechnungssysteme, Bestands‑Dashboards oder jede Situation, in der ein Stammdatensatz mehrere zugehörige Detailzeilen hat. Am Ende dieses Tutorials besitzen Sie ein ausführbares C#‑Programm, das eine Arbeitsmappe mit einem Master‑Blatt und einem eindeutig benannten Blatt für jede Detailgruppe erstellt.

## Voraussetzungen

Bevor Sie beginnen, stellen Sie sicher, dass Sie Folgendes installiert haben:

* .NET 6.0 (oder neuer)  
* Visual Studio 2022 oder eine beliebige C#‑kompatible IDE  
* Das **Aspose.Cells for .NET** NuGet‑Paket (stellt `SmartMarkerProcessor` bereit)  

Sie können das Paket mit folgendem Befehl hinzufügen:

```bash
dotnet add package Aspose.Cells
```

## Überblick über die Lösung

Die Lösung folgt diesen fünf Schritten:

1. **Datenquelle beschaffen**, die eine Master‑Tabelle und zwei Detail‑Tabellen enthält.  
2. **Smart‑Marker‑Prozessor konfigurieren**, sodass jedes duplizierte Detailblatt einen eindeutigen Namen erhält.  
3. **Neue Arbeitsmappe erstellen** und einen Smart‑Marker platzieren, der auf die Master‑Tabelle verweist.  
4. **Prozessor ausführen**, um das Master‑Blatt und alle Detailblätter zu erzeugen.  
5. **Arbeitsmappe speichern** – jedes Detailblatt besitzt nun einen eigenen Namen.

Jeder Schritt wird im Folgenden ausführlich erklärt, inklusive vollständigem Code und Erläuterungen.

## Schritt 1: Datenquelle beschaffen, die eine Master‑Tabelle und zwei Detail‑Tabellen enthält

Die erste Aufgabe besteht darin, ein `DataSet` zu erstellen, das die Daten simuliert, die Sie normalerweise aus einer Datenbank abrufen würden. Das `DataSet` muss eine Tabelle namens **Master** und eine oder mehrere Tabellen namens **Detail** enthalten. Die Smart‑Marker‑Engine verwendet diese Tabellennamen, um die Arbeitsmappe zu füllen.

```csharp
using System.Data;

/// <summary>
/// Returns a DataSet with a master table and two detail tables.
/// In a real application you would fill these tables from a database.
/// </summary>
static DataSet GetReportDataSet()
{
    var ds = new DataSet();

    // Master table – one row per invoice
    var master = new DataTable("Master");
    master.Columns.Add("InvoiceId", typeof(int));
    master.Columns.Add("CustomerName", typeof(string));
    master.Columns.Add("InvoiceDate", typeof(DateTime));
    master.Rows.Add(101, "Acme Corp", new DateTime(2024, 12, 01));
    master.Rows.Add(102, "Beta Ltd.", new DateTime(2024, 12, 03));
    ds.Tables.Add(master);

    // Detail table – multiple rows per invoice
    var detail = new DataTable("Detail");
    detail.Columns.Add("InvoiceId", typeof(int));
    detail.Columns.Add("Product", typeof(string));
    detail.Columns.Add("Quantity", typeof(int));
    detail.Columns.Add("Price", typeof(decimal));

    // Detail rows for Invoice 101
    detail.Rows.Add(101, "Widget A", 5, 9.99m);
    detail.Rows.Add(101, "Widget B", 2, 19.95m);

    // Detail rows for Invoice 102
    detail.Rows.Add(102, "Gadget X", 1, 99.00m);
    detail.Rows.Add(102, "Gadget Y", 3, 49.50m);
    ds.Tables.Add(detail);

    return ds;
}
```

**Warum das wichtig ist:**  
*Smart‑Marker* arbeitet mit `DataSet`‑Objekten; jeder Tabellenname wird zu einem Marker, den die Engine ersetzen kann. Durch diese Struktur ermöglichen Sie dem Prozessor, das Detailblatt für jede eindeutige `InvoiceId` automatisch zu duplizieren.

## Schritt 2: Smart‑Marker‑Prozessor konfigurieren, um jedem duplizierten Detailblatt einen eindeutigen Namen zu geben

Wenn der Prozessor auf einen Detail‑Marker trifft, erstellt er für jede Zeilengruppe ein neues Arbeitsblatt. Standardmäßig erhalten die neuen Blätter denselben Namen, was zu einem Namenskonflikt führt. Das Setzen von `DetailSheetNewName` teilt der Engine mit, wie jede Kopie umbenannt werden soll.

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;

/// <summary>
/// Configures the SmartMarkerProcessor to rename duplicated detail sheets.
/// The placeholder {0} is replaced with a sequential number (1, 2, …).
/// </summary>
static SmartMarkerProcessor ConfigureProcessor()
{
    var processor = new SmartMarkerProcessor();

    // The pattern "Detail_{0}" becomes Detail_1, Detail_2, …
    processor.Options.DetailSheetNewName = "Detail_{0}";

    // Optional: keep the original sheet as a template (if you have one)
    processor.Options.KeepTemplateSheet = false;

    return processor;
}
```

**Warum das wichtig ist:**  
Ohne ein eindeutiges Namensmuster würde die Arbeitsmappe eine Ausnahme auslösen, wenn der Prozessor versucht, ein zweites Detailblatt hinzuzufügen. Der Platzhalter `{0}` sorgt dafür, dass jedes Blatt einen eindeutigen, vorhersehbaren Namen erhält.

## Schritt 3: Neue Arbeitsmappe erstellen und einen Smart‑Marker platzieren, der auf die Master‑Tabelle verweist

Jetzt erstellen Sie ein frisches `Workbook`, fügen einen Marker hinzu, der auf die **Master**‑Tabelle zeigt, und formatieren optional die Kopfzeile.

```csharp
/// <summary>
/// Creates a workbook with a single cell that contains the master smart‑marker.
/// </summary>
static Workbook CreateTemplateWorkbook()
{
    var workbook = new Workbook();
    var sheet = workbook.Worksheets[0];

    // Put the master smart‑marker in cell A1.
    // The double braces {{ }} tell SmartMarker to replace the content with the Master table.
    sheet.Cells["A1"].PutValue("{{Master}}");

    // Optional: add a header row for visual clarity.
    sheet.Cells["A2"].PutValue("Invoice ID");
    sheet.Cells["B2"].PutValue("Customer");
    sheet.Cells["C2"].PutValue("Date");
    sheet.Cells["A2:C2"].Style.Font.IsBold = true;

    return workbook;
}
```

**Warum das wichtig ist:**  
Der Marker `{{Master}}` weist den Prozessor an, die Master‑Tabelle ab `A1` zu expandieren. Die nachfolgenden Zeilen werden zu den Datenzeilen für jeden Master‑Datensatz. Dies ist der Einstiegspunkt für **generate excel report from tables**.

## Schritt 4: Smart‑Marker‑Prozessor ausführen, um das Master‑Blatt und die Detailblätter zu erzeugen

Mit Datenquelle, Prozessor und Vorlage bereit, rufen Sie `Process` auf. Die Engine expandiert den Master‑Marker und erstellt anschließend für jede eindeutige `InvoiceId` ein separates Detailblatt.

```csharp
static void GenerateReport()
{
    // 1️⃣ Obtain data
    DataSet reportData = GetReportDataSet();

    // 2️⃣ Configure processor
    SmartMarkerProcessor processor = ConfigureProcessor();

    // 3️⃣ Create template workbook
    Workbook workbook = CreateTemplateWorkbook();

    // 4️⃣ Process the smart‑markers – this creates the master sheet and duplicated detail sheets
    processor.Process(workbook, reportData);

    // 5️⃣ Save the file
    string outputPath = Path.Combine(
        Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
        "DuplicatedDetailSheets.xlsx");
    workbook.Save(outputPath);

    Console.WriteLine($"Report generated successfully: {outputPath}");
}
```

**Warum das wichtig ist:**  
`processor.Process` übernimmt die eigentliche Arbeit: Es liest die Master‑Zeilen, erstellt für jeden eindeutigen Schlüssel ein Detailblatt und benennt diese gemäß dem zuvor definierten Muster um. Das Ergebnis ist eine Arbeitsmappe, die die Anforderung **how to generate multiple worksheets** erfüllt.

## Schritt 5: Ergebnis‑Arbeitsmappe speichern – jedes Detailblatt hat jetzt einen eindeutigen Namen

Der Aufruf von `Save` schreibt die Datei auf die Festplatte. Wenn Sie die Arbeitsmappe öffnen, sehen Sie:

* **Sheet1** – das Master‑Blatt mit Rechnungs‑Headern.  
* **Detail_1**, **Detail_2**, … – jedes Blatt enthält die Zeilen aus der **Detail**‑Tabelle, die zu einer bestimmten Rechnung gehören.

Unten finden Sie eine schematische Darstellung des erwarteten Arbeitsblatt‑Layouts (das Bild ist illustrativ; Sie können es durch einen echten Screenshot ersetzen, falls gewünscht).

![Screenshot einer Excel‑Datei, die duplizierte Detailblätter ausgibt](https://example.com/images/duplicated-detail-sheets.png)

### Erwartete Ausgabe

| Blattname | Inhaltsbeschreibung |
|------------|----------------------|
| **Sheet1** | Master‑Zeilen: InvoiceId, CustomerName, InvoiceDate |
| **Detail_1** | Detail‑Zeilen, bei denen `InvoiceId = 101` |
| **Detail_2** | Detail‑Zeilen, bei denen `InvoiceId = 102` |

Das Öffnen von `DuplicatedDetailSheets.xlsx` sollte genau diese Struktur zeigen.

## Vollständiger Quellcode (zum Kopieren bereit)

```csharp
using System;
using System.Data;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;

namespace ExcelDetailSheetsDemo
{
    class Program
    {
        static void Main()
        {
            GenerateReport();
        }

        // ------------------------------------------------------------
        // Step 1 – data source
        // ------------------------------------------------------------
        static DataSet GetReportDataSet()
        {
            var ds = new DataSet();

            var master = new DataTable("Master");
            master.Columns.Add("InvoiceId", typeof(int));
            master.Columns.Add("CustomerName", typeof(string));
            master.Columns.Add("InvoiceDate", typeof(DateTime));
            master.Rows.Add(101, "Acme Corp", new DateTime(2024, 12, 01));
            master.Rows.Add(102, "Beta Ltd.", new DateTime(2024, 12, 03));
            ds.Tables.Add(master);

            var detail = new DataTable("Detail");
            detail.Columns.Add("InvoiceId", typeof(int));
            detail.Columns.Add("Product", typeof(string));
            detail.Columns.Add("Quantity", typeof(int));
            detail.Columns.Add("Price", typeof(decimal));
            detail.Rows.Add(101, "Widget A", 5, 9.99m);
            detail.Rows.Add(101, "Widget B", 2, 19.95m);
            detail.Rows.Add(102, "Gadget X", 1, 99.00m);
            detail.Rows.Add(102, "Gadget Y", 3, 49.50m);
            ds.Tables.Add(detail);

            return ds;
        }

        // ------------------------------------------------------------
        // Step 2 – processor configuration
        // ------------------------------------------------------------
        static SmartMarkerProcessor ConfigureProcessor()
        {
            var processor = new SmartMarkerProcessor();
            processor.Options.DetailSheetNewName = "Detail_{0}";
            processor.Options.KeepTemplate
```


## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Codebeispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, weitere API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [How to Name Sheets Automatically – Generate Multiple Sheets in C#](/cells/english/net/smart-markers-dynamic-data/how-to-name-sheets-automatically-generate-multiple-sheets-in/)
- [How to Create Worksheets – Step‑by‑Step Guide for Dynamic Excel Generation](/cells/english/net/worksheet-operations/how-to-create-worksheets-step-by-step-guide-for-dynamic-exce/)
- [How to Generate Excel Report in C# – Full Guide Using SmartMarker](/cells/english/net/smart-markers-dynamic-data/how-to-generate-excel-report-in-c-full-guide-using-smartmark/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}