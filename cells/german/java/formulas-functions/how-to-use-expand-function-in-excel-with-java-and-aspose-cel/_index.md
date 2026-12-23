---
category: general
date: 2026-12-20
description: Verwenden Sie die Expand‑Funktion in Excel mit Java, um dynamische Array‑Formeln
  zu erstellen – Schritt‑für‑Schritt‑Anleitung zur Excel‑Automatisierung.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- use expand function in excel
- Aspose.Cells Java
- Excel dynamic array
- Java Excel automation
- EXPAND formula example
- calculate formulas programmatically
language: de
lastmod: 2026-12-20
og_description: Verwenden Sie die Expand‑Funktion in Excel mit Java, um dynamische
  Arrays zu erstellen. Lernen Sie den gesamten Arbeitsablauf kennen, von der Erstellung
  der Arbeitsmappe bis zur Formelauswertung.
og_image_alt: Screenshot of Java code creating an Excel workbook that uses the EXPAND
  function
og_title: Verwenden Sie die EXPAND‑Funktion in Excel mit Java – vollständiger Programmierleitfaden
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Use expand function in Excel with Java to build dynamic array formulas—step‑by‑step
    guide for Excel automation.
  headline: How to use expand function in Excel with Java and Aspose.Cells
  type: TechArticle
tags:
- Excel
- Java
- Aspose.Cells
title: Wie man die Expand‑Funktion in Excel mit Java und Aspose.Cells verwendet
url: /de/java/formulas-functions/how-to-use-expand-function-in-excel-with-java-and-aspose-cel/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wie man die EXPAND‑Funktion in Excel mit Java und Aspose.Cells verwendet

Wenn Sie die **EXPAND‑Funktion in Excel** beim Erzeugen von Tabellenkalkulationen aus Java benötigen, zeigt Ihnen diese Anleitung die genauen Schritte. Sie sehen, wie man ein Workbook erstellt, eine `EXPAND`‑Dynamik‑Array‑Formel einfügt, die Berechnung erzwingt und das Ergebnis ausliest – alles mit Aspose.Cells für Java.

Das Tutorial deckt alles ab, was zur Automatisierung von Excel‑Formeln nötig ist, sodass Sie dynamische Arrays in Berichten, Dashboards oder Datenverarbeitungspipelines einbetten können, ohne manuelles Eingreifen.

## Voraussetzungen

Bevor Sie beginnen, stellen Sie sicher, dass Sie Folgendes haben:

* Java 17 oder neuer installiert.
* Maven oder Gradle zur Verwaltung von Abhängigkeiten.
* Eine gültige Aspose.Cells‑für‑Java‑Lizenz (oder die Evaluierungs‑Version zum Testen).
* Grundlegende Kenntnisse der Java‑Syntax und Excel‑Formeln.

Die folgenden Abschnitte gehen von einem Standard‑Maven‑Projekt aus.

## Schritt 1: Aspose.Cells zu Ihrem Projekt hinzufügen

Fügen Sie die Aspose.Cells‑Abhängigkeit zu Ihrer `pom.xml` (oder dem entsprechenden Gradle‑Eintrag) hinzu. Diese Bibliothek stellt die Klassen `Workbook` und `Worksheet` bereit, die später verwendet werden.

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest stable version -->
</dependency>
```

> **Pro‑Tipp:** Halten Sie die Bibliothek auf dem neuesten Stand; neuere Versionen fügen Unterstützung für die neuesten Excel‑Funktionen hinzu, einschließlich `EXPAND`.

## Schritt 2: Ein neues Workbook erstellen und das erste Arbeitsblatt auswählen

Die erste Codezeile erstellt ein leeres Workbook. Aspose.Cells fügt automatisch ein Standard‑Arbeitsblatt hinzu, das Sie über den Index 0 abrufen.

```java
import com.aspose.cells.*;

public class ExpandFunctionDemo {
    public static void main(String[] args) throws Exception {
        // Step 2: Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();               // creates an empty .xlsx file in memory
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

Das Erstellen des Workbooks im Speicher bedeutet, dass Sie das Dateisystem erst berühren, wenn Sie explizit speichern, was Unit‑Tests und serverseitige Verarbeitung beschleunigt.

## Schritt 3: Die Quellzelle (B1) befüllen, auf die sich die EXPAND‑Funktion bezieht

`EXPAND` benötigt einen Quellwert. In diesem Beispiel setzen wir die Zahl **42** in die Zelle **B1**. Sie können den Wert durch einen Verweis auf einen anderen Bereich, eine Formel oder einen benannten Bereich ersetzen.

```java
        // Populate source cell B1 with a sample value
        worksheet.getCells().get("B1").putValue(42);
```

> **Warum das wichtig ist:** Die `EXPAND`‑Funktion erweitert den *Wert* von B1 zu einem größeren Array; enthält B1 eine Formel, die einen Bereich zurückgibt, propagiert `EXPAND` diesen Bereich stattdessen.

## Schritt 4: Die EXPAND‑Formel in A1 setzen

Jetzt fügen wir die `EXPAND`‑Dynamik‑Array‑Formel ein. Die Syntax `=EXPAND(B1,5,3)` weist Excel an, ein **5‑Zeilen‑mal‑3‑Spalten**‑Array zu erzeugen, das den Wert aus B1 wiederholt.

```java
        // Step 4: Set a formula that expands the range of B1 to a 5‑row by 3‑column array
        worksheet.getCells().get("A1").setFormula("=EXPAND(B1,5,3)");
```

Die `EXPAND`‑Funktion ist Teil der dynamischen Array‑Familie, die in Office 365 eingeführt wurde. Aspose.Cells Version 24.9+ parst und wertet sie aus, ohne dass eine laufende Excel‑Instanz nötig ist.

## Schritt 5: Berechnung aller Formeln erzwingen

Aspose.Cells **berechnet** Formeln nicht automatisch, wenn Sie sie setzen. Sie müssen die Berechnungs‑Engine explizit aufrufen.

```java
        // Step 5: Force calculation of all formulas in the workbook
        workbook.calculateFormula();
```

Der Aufruf von `calculateFormula()` stellt sicher, dass das Ergebnis von `EXPAND` in den Arbeitsblattzellen materialisiert wird und über die API zugänglich ist.

## Schritt 6: Die expandierten Array‑Werte abrufen

Nach der Berechnung enthält jede Zelle im expandierten Bereich den wiederholten Quellwert. Sie können jede Zelle lesen; das Beispiel liest die obere linke Zelle **A1**.

```java
        // Step 6: Retrieve and display the result of the formula in A1
        String result = worksheet.getCells().get("A1").getStringValue();
        System.out.println("A1 = " + result); // Expected output: A1 = 42

        // Optionally, iterate over the whole 5x3 block to verify the expansion
        for (int row = 0; row < 5; row++) {
            for (int col = 0; col < 3; col++) {
                String cellRef = new CellArea(row, col).format(new Style()));
                // Simpler: use cell name conversion
                String address = CellsHelper.cellIndexToName(row, col);
                String value = worksheet.getCells().get(address).getStringValue();
                System.out.print(value + "\t");
            }
            System.out.println();
        }
    }
}
```

**Erwartete Konsolenausgabe**

```
A1 = 42
42	42	42	
42	42	42	
42	42	42	
42	42	42	
42	42	42	
```

Die Schleife gibt die gesamte 5 × 3‑Matrix aus und bestätigt, dass die `EXPAND`‑Funktion den Quellwert über die gewünschten Dimensionen dupliziert hat.

## Schritt 7: Das Workbook speichern (optional)

Wenn Sie die Datei in Excel inspizieren möchten, speichern Sie sie auf die Festplatte. Die gespeicherte Datei zeigt beim Öffnen in einer aktuellen Excel‑Version dasselbe expandierte Array.

```java
        // Save the workbook for manual inspection
        workbook.save("ExpandFunctionDemo.xlsx");
    }
}
```

Das Speichern ist für automatisierte Pipelines optional; das In‑Memory‑Workbook reicht für weitere Verarbeitung (z. B. Streaming zu einem Web‑Client).

## Häufige Variationen und Sonderfälle

| Szenario | Wie der Code anzupassen ist |
|----------|-----------------------------|
| **Quellzelle enthält einen Bereich** | Setzen Sie `B1` auf eine Formel wie `=A10:C12` und behalten Sie den gleichen `EXPAND`‑Aufruf bei; das resultierende Array entspricht vor der Expansion der Größe des Quellbereichs. |
| **Dynamische Zeilen‑ oder Spaltenanzahl** | Ersetzen Sie die fest codierten Zahlen durch Zellverweise, z. B. `=EXPAND(B1, D1, E1)`, wobei `D1` und `E1` die gewünschten Dimensionen enthalten. |
| **Verwendung benannter Bereiche** | Definieren Sie einen benannten Bereich im Workbook (`workbook.getNames().add("Source", "Sheet1!B1")`) und referenzieren Sie ihn in der Formel: `=EXPAND(Source,5,3)`. |
| **Große Arrays** | Für Arrays mit mehr als 10 000 Zellen erhöhen Sie das Speicherbudget der Berechnungs‑Engine: `workbook.getSettings().setMemorySetting(MemorySetting.MEMORY_PREFERENCE);`. |
| **Formelfehler** | Nach `calculateFormula()` prüfen Sie `worksheet.getCells().get("A1").getErrorValue()`, um `#VALUE!`‑ oder `#SPILL!`‑Fehler zu erkennen, die durch unzureichenden Platz entstehen können. |

## Tipps für zuverlässige Java‑Excel‑Automatisierung

* **Excel‑Version validieren** – `EXPAND` funktioniert nur in Excel 365/2021 oder neuer. Wenn die Zielgruppe ältere Versionen verwenden könnte, sollten Sie auf manuelle Array‑Konstruktion zurückgreifen.
* **Lizenz frühzeitig setzen** – Wenden Sie Ihre Aspose.Cells‑Lizenz an, bevor Sie das Workbook erstellen (`License lic = new License(); lic.setLicense("Aspose.Total.Java.lic");`), um Evaluierungs‑Wasserzeichen zu vermeiden.
* **Thread‑Sicherheit** – Jede `Workbook`‑Instanz ist einem einzelnen Thread zugeordnet. Verwenden Sie die Instanz nur innerhalb dieses Threads, um Rennbedingungen zu vermeiden.
* **Performance** – Beim Verarbeiten vieler Workbooks wiederverwenden Sie eine einzelne `CalculationEngine` (`workbook.getSettings().setCalculateFormulaEngine(CalculationEngineType.JAVA);`), um Overhead zu reduzieren.

## Fazit

Sie wissen jetzt, wie Sie die **EXPAND‑Funktion in Excel** aus Java mithilfe von Aspose.Cells verwenden. Das Tutorial führte Sie durch das Erstellen eines Workbooks, das Einfügen einer `EXPAND`‑Dynamik‑Array‑Formel, das Erzwingen der Berechnung und das Auslesen der expandierten Werte. Durch Befolgen dieser Schritte können Sie leistungsstarke Excel‑Formeln in jede Java‑basierte Reporting‑ oder Datenverarbeitungspipeline einbetten.

Als Nächstes erkunden Sie verwandte Themen wie **Excel‑Dynamik‑Array**‑Techniken (`SEQUENCE`, `FILTER`, `SORT`) und tiefere **Java‑Excel‑Automatisierungs**‑Muster, etwa das Streaming großer Datensätze oder die Integration mit Apache POI für Legacy‑Formate. Experimentieren Sie mit verschiedenen Quellbereichen, variablen Dimensionen und Fehlermanagement, um die Excel‑Formel‑Automatisierung in Java zu meistern.

## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, weitere API‑Funktionen zu beherrschen und alternative Implementierungsansätze in Ihren Projekten zu erkunden.

- [Array in Excel mit Java erweitern – Schritt‑für‑Schritt‑Anleitung](/cells/english/java/spreadsheet-automation/expand-array-in-excel-with-java-step-by-step-guide/)
- [Dynamische Array‑Formeln in Java: Excel‑Workbook erstellen und alle Formeln berechnen](/cells/english/java/calculation-engine/dynamic-array-formulas-in-java-create-excel-workbook-and-cal/)
- [Wie man SEQUENCE in Java‑Excel‑Workbook verwendet – Schritt‑für‑Schritt‑Anleitung](/cells/english/java/formulas-functions/how-to-use-sequence-in-java-excel-workbook-step-by-step-guid/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}