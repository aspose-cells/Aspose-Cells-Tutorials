---
date: '2026-12-11'
description: Erfahren Sie, wie Sie URL aus Excel mit Aspose.Cells for Java extrahieren,
  Excel-Datei in Java laden und auf data connections zugreifen, um data import zu
  automatisieren.
keywords:
- how to extract url from excel
- load excel file java
- access excel data connections
- extract external link excel
- read excel web query
lastmod: '2026-12-11'
og_description: Erfahren Sie, wie Sie URL aus Excel mit Aspose.Cells for Java extrahieren,
  Excel-Datei in Java laden und auf data connections zugreifen, um data import zu
  automatisieren.
og_image_alt: Guide showing how to extract URL from Excel workbooks with Aspose.Cells
  for Java
og_title: Wie man URL aus Excel mit Aspose.Cells for Java extrahiert
schemas:
- author: Aspose
  dateModified: '2026-12-11'
  description: Learn how to extract URL from Excel using Aspose.Cells for Java, load
    Excel files, and access web query connections to automate Excel data import.
  headline: How to extract URL from Excel using Aspose.Cells for Java
  type: TechArticle
- description: Step-by-step guide to load Excel files, retrieve data connections,
    and extract URLs with Aspose.Cells for Java.
  name: How to extract URL from Excel using Aspose.Cells for Java
  steps:
  - name: '**Install the Library** – use the Maven or Gradle snippet above.'
    text: '**Install the Library** – use the Maven or Gradle snippet above.'
  - name: '**License Acquisition** –'
    text: '**License Acquisition** –'
  - name: '**Initialization and Setup** – Create an instance of `Workbook` by specifying
      your Excel file''s path. `Workbook` is the primary class that represents an
      Excel file in memory.'
    text: '**Initialization and Setup** – Create an instance of `Workbook` by specifying
      your Excel file''s path. `Workbook` is the primary class that represents an
      Excel file in memory.'
  - name: '**Import Classes** – ensure necessary classes are imported.'
    text: '**Import Classes** – ensure necessary classes are imported.'
  - name: '**Specify File Path** – set the path to your Excel file.'
    text: '**Specify File Path** – set the path to your Excel file.'
  - name: '**Load Workbook** – create a new `Workbook` instance with the input file
      path.'
    text: '**Load Workbook** – create a new `Workbook` instance with the input file
      path.'
  - name: '**Import Classes** –'
    text: '**Import Classes** –'
  - name: '**Retrieve Connections** – use the `getDataConnections()` method to access
      all workbook connections.'
    text: '**Retrieve Connections** – use the `getDataConnections()` method to access
      all workbook connections.'
  - name: '**Access a Specific Connection** – get the desired connection by index
      or iterate over them.'
    text: '**Access a Specific Connection** – get the desired connection by index
      or iterate over them.'
  - name: '**Check Connection Type** – determine if the connection is an instance
      of `WebQueryConnection`.'
    text: '**Check Connection Type** – determine if the connection is an instance
      of `WebQueryConnection`.'
  type: HowTo
- questions:
  - answer: It’s a library for managing Excel files programmatically, providing features
      like reading, writing, and manipulating spreadsheet data without Microsoft Excel.
    question: What is Aspose.Cells for Java used for?
  - answer: Visit the [Aspose.Cells for Java free trial download](https://releases.aspose.com/cells/java/)
      page to download a temporary license and start exploring its capabilities.
    question: How do I obtain a free trial of Aspose.Cells?
  - answer: Yes, it integrates smoothly with Maven, Gradle, Spring, and other Java
      build tools.
    question: Can I use Aspose.Cells with other Java frameworks?
  - answer: Data connections let Excel link to external sources (databases, web services,
      etc.) and refresh data automatically.
    question: What are data connections in Excel?
  - answer: Use streaming methods, set appropriate memory options, and always dispose
      of the workbook after processing.
    question: How do I optimize Aspose.Cells performance for large files?
  type: FAQPage
tags:
- Aspose.Cells
- Java Excel automation
- data connections
- URL extraction
title: Wie man URL aus Excel mit Aspose.Cells for Java extrahiert
url: /de/java/advanced-features/aspose-cells-java-excel-data-connections/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wie man URL aus Excel mit Aspose.Cells für Java extrahiert

## Wie man URL aus Excel mit Aspose.Cells für Java extrahiert

Laden Sie die Arbeitsmappe mit `new Workbook("path/to/file.xlsx")`, rufen Sie `getDataConnections()` auf, finden Sie die Instanz `WebQueryConnection` und lesen Sie deren `getUrl()`‑Wert aus. Dieses zweistufige Muster liefert Ihnen den genauen externen Link, den Excel für eine Webabfrage gespeichert hat, sodass Sie die Quelle wiederverwenden oder validieren können, ohne die Datei in Excel zu öffnen.

## Einführung

Wenn Sie **URL aus Excel** Arbeitsmappen programmgesteuert extrahieren müssen, bietet Aspose.Cells für Java eine saubere serverseitige API, die ohne installierten Microsoft Excel funktioniert. In diesem Tutorial führen wir Sie durch das Laden einer Excel-Datei, das Auflisten ihrer Datenverbindungen, das Identifizieren von `WebQueryConnection`‑Objekten und das Herausziehen der eingebetteten URLs, sodass Sie Datenimport‑Pipelines automatisieren können.

**Was Sie lernen werden**
- Wie man **java load excel file** mit Aspose.Cells für Java lädt.  
- Wie man **excel data connections** aus einer Arbeitsmappe abruft.  
- Wie man `WebQueryConnection`‑Typen erkennt und deren URLs für die nachgelagerte Verarbeitung extrahiert.

Bevor Sie beginnen, stellen Sie sicher, dass Ihre Entwicklungsumgebung die unten aufgeführten Voraussetzungen erfüllt.

## Schnelle Antworten
- **Was bedeutet „URL aus Excel extrahieren“?** Es bedeutet, die URL der Web‑Abfrage‑Verbindung, die in einer Excel‑Arbeitsmappe gespeichert ist, auszulesen, sodass Sie die Quelle programmgesteuert wiederverwenden können.  
- **Welche Bibliothek sollte ich verwenden?** Aspose.Cells für Java stellt eine dedizierte API für diese Aufgabe bereit.  
- **Brauche ich eine Lizenz?** Eine kostenlose Testversion funktioniert für die Entwicklung; für den Produktionseinsatz ist eine kommerzielle Lizenz erforderlich.  
- **Kann ich große Arbeitsmappen laden?** Ja – verwenden Sie Streaming‑Optionen und entsorgen Sie die Arbeitsmappe nach der Verarbeitung immer.  
- **Welche Java‑Version wird unterstützt?** JDK 8 oder höher wird vollständig unterstützt.

## Voraussetzungen

Um diesem Tutorial effektiv zu folgen, stellen Sie sicher, dass Sie Folgendes haben:

### Erforderliche Bibliotheken
Sie benötigen Aspose.Cells für Java. Es kann über Maven oder Gradle wie unten gezeigt eingebunden werden:

**Maven**  
```xml
<dependency>
  <groupId>com.aspose</groupId>
  <artifactId>aspose-cells</artifactId>
  <version>25.3</version>
</dependency>
```  

**Gradle**  
```gradle
compile(group: 'com.aspose', name: 'aspose-cells', version: '25.3')
```  

### Umgebung einrichten
Stellen Sie sicher, dass das Java Development Kit (JDK) installiert ist, vorzugsweise JDK 8 oder höher.

### Wissensvoraussetzungen
Ein grundlegendes Verständnis von Java‑Programmierung und dem Umgang mit Abhängigkeiten in Maven oder Gradle ist von Vorteil.

## Einrichtung von Aspose.Cells für Java

Wenn Ihre Umgebung bereit ist, folgen Sie diesen Schritten, um Aspose.Cells einzurichten:

1. **Bibliothek installieren** – verwenden Sie das oben gezeigte Maven‑ oder Gradle‑Snippet.  
2. **Lizenzbeschaffung** –  
   - Laden Sie einen [Aspose.Cells for Java free trial download](https://releases.aspose.com/cells/java/) herunter, um die Funktionen zu erkunden.  
   - Erwägen Sie den Kauf einer Lizenz für den Produktionseinsatz über die [Aspose.Cells for Java Lizenzkaufseite](https://purchase.aspose.com/buy).  
3. **Initialisierung und Einrichtung** – Erstellen Sie eine Instanz von `Workbook`, indem Sie den Pfad zu Ihrer Excel‑Datei angeben. `Workbook` ist die primäre Klasse, die eine Excel‑Datei im Speicher repräsentiert. `Workbook` repräsentiert eine Excel‑Datei im Speicher und stellt die API zur Arbeit mit deren Inhalt bereit.

```java
import com.aspose.cells.Workbook;

String dataDir = "YOUR_DATA_DIRECTORY";
String inputPath = dataDir + "WebQuerySample.xlsx";
Workbook workbook = new Workbook(inputPath);
```  

Dieses Code‑Snippet lädt die angegebene Excel‑Datei in ein `Workbook`‑Objekt und ermöglicht weitere Operationen.

## Was bedeutet „URL aus Excel extrahieren“?

Das Extrahieren der URL aus Excel bedeutet, die URL der Web‑Abfrage‑Verbindung auszulesen, die Excel intern speichert, wenn eine Arbeitsmappe mit einer externen Web‑Quelle verknüpft ist. Durch das Abrufen dieser URL können Sie aktuelle Daten abrufen, die Quelle validieren oder denselben Feed in andere Systeme integrieren, ohne manuell zu kopieren.

## Warum Aspose.Cells für Java verwenden, um Excel‑Datenverbindungen zu laden?

Aspose.Cells für Java ermöglicht das sofortige Laden von Excel‑Datenverbindungen, ohne dass Microsoft Excel auf dem Server benötigt wird. Es unterstützt **über 50 Eingabe‑ und Ausgabeformate**, kann **mehrseitige Arbeitsmappen** mithilfe von Streaming verarbeiten und bietet eine **Einzeilen‑API**, um Verbindungsdetails abzurufen, wodurch Sie Stunden manueller Analyse sparen und gleichzeitig den Speicherverbrauch gering halten.

## Implementierungs‑Leitfaden

Lassen Sie uns die Implementierung in logische Abschnitte basierend auf den Funktionen aufteilen.

### Funktion: Arbeitsmappe lesen

#### Übersicht
Das Laden einer Excel‑Arbeitsmappe ist der erste Schritt. Diese Funktion zeigt, wie man eine Excel‑Datei mit Aspose.Cells für Java initialisiert und lädt.

#### Schritte
1. **Klassen importieren** – stellen Sie sicher, dass die erforderlichen Klassen importiert werden.  
   ```java
   import com.aspose.cells.Workbook;
   ```  
2. **Dateipfad angeben** – setzen Sie den Pfad zu Ihrer Excel‑Datei.  
3. **Arbeitsmappe laden** – erstellen Sie eine neue `Workbook`‑Instanz mit dem Eingabedateipfad.

Die Klasse `Workbook` ist das Top‑Level‑Objekt von Aspose.Cells, das eine einzelne Excel‑Datei im Speicher repräsentiert. Sobald sie instanziiert ist, können Sie ihre Eigenschaften, Arbeitsblätter und Datenverbindungen abfragen.

### Funktion: Datenverbindungen zugreifen

#### Übersicht
Der Zugriff auf Datenverbindungen ist entscheidend, wenn man mit externen Datenquellen arbeitet, die in einer Excel‑Datei verknüpft sind.

#### Schritte
1. **Klassen importieren** –  
   ```java
   import com.aspose.cells.ExternalConnection;
   ```  
2. **Verbindungen abrufen** – verwenden Sie die Methode `getDataConnections()`, um auf alle Arbeitsmappen‑Verbindungen zuzugreifen. `getDataConnections()` gibt eine Sammlung von `DataConnection`‑Objekten zurück, die in der Arbeitsmappe definiert sind. `DataConnection` repräsentiert eine externe Datenquelle, die mit der Arbeitsmappe verknüpft ist.  
3. **Auf eine bestimmte Verbindung zugreifen** – erhalten Sie die gewünschte Verbindung über den Index oder iterieren Sie über alle.

Die `DataConnection`‑Sammlung enthält jede in der Arbeitsmappe definierte externe Verknüpfung, einschließlich ODBC-, OLEDB- und Web‑Abfrage‑Verbindungen.

Beispiel:  
```java
ExternalConnection connection = workbook.getDataConnections().get(0);
```  

### Funktion: Web‑Abfrage‑Verbindung verarbeiten

#### Übersicht
Diese Funktion erklärt, wie man Web‑Abfrage‑Verbindungen identifiziert und damit arbeitet, um Zugriff auf externe Datenquellen wie URLs zu erhalten.

#### Schritte
1. **Verbindungstyp prüfen** – bestimmen Sie, ob die Verbindung eine Instanz von `WebQueryConnection` ist. `WebQueryConnection` ist eine Unterklasse von `DataConnection`, die die URL einer Web‑Abfrage speichert.  
2. **Umwandeln und URL extrahieren** – nach Bestätigung des Typs casten Sie die Verbindung und rufen `getUrl()` auf, um den Link abzurufen. `getUrl()` gibt den URL‑String der Web‑Abfrage‑Verbindung zurück.

Durch das Casten zu `WebQueryConnection` können Sie `getUrl()` aufrufen und **URL aus Excel** für die weitere Verarbeitung extrahieren.

## Praktische Anwendungen

Hier sind einige Anwendungsfälle aus der Praxis für diese Funktionen:

1. **Automatisierung von Finanzberichten** – Laden Sie Finanz‑Tabellen, verbinden Sie sich über Web‑Abfragen mit Live‑Markt‑Feeds und aktualisieren Sie Berichte automatisch.  
2. **Datenintegration** – Integrieren Sie Excel‑Daten nahtlos in Java‑Anwendungen, indem Sie URLs aus Datenverbindungen abrufen.  
3. **Inventarverwaltungssysteme** – Verwenden Sie Web‑Abfrage‑Verbindungen, um Echtzeit‑Bestandsstände aus einer Datenbank oder API abzurufen.

## Leistungsüberlegungen

Beim Arbeiten mit Aspose.Cells in Java:

- **Ressourcennutzung optimieren** – schließen Sie Arbeitsmappen nach der Verarbeitung immer, um Ressourcen freizugeben:  
  ```java
  workbook.dispose();
  ```  
- **Speicher effizient verwalten** – verwenden Sie Streaming‑Techniken für große Dateien, um Speicherüberlastungen zu vermeiden.  
- **Best Practices** – aktualisieren Sie regelmäßig die Bibliotheksversion, um von Leistungsverbesserungen und Fehlerbehebungen zu profitieren.

## Häufige Probleme und Lösungen

| Problem | Ursache | Lösung |
|-------|-------|----------|
| `NullPointerException` beim Aufruf von `getUrl()` | Verbindung ist kein `WebQueryConnection` | Überprüfen Sie den Verbindungstyp mit `instanceof`, bevor Sie casten. |
| Arbeitsmappe lässt sich nicht laden | Falscher Dateipfad oder nicht unterstütztes Format | Stellen Sie sicher, dass der Pfad korrekt ist und die Datei ein unterstütztes Excel‑Format (XLSX, XLSM) hat. |
| Hoher Speicherverbrauch bei großen Dateien | Laden der gesamten Arbeitsmappe in den Speicher | Verwenden Sie `LoadOptions` mit `setMemorySetting` für Streaming und rufen Sie stets `dispose()` auf. |

## Häufig gestellte Fragen

**Q: Wofür wird Aspose.Cells für Java verwendet?**  
A: Es ist eine Bibliothek zur programmgesteuerten Verwaltung von Excel‑Dateien, die Funktionen wie Lesen, Schreiben und Manipulieren von Tabellendaten ohne Microsoft Excel bietet.

**Q: Wie erhalte ich eine kostenlose Testversion von Aspose.Cells?**  
A: Besuchen Sie die Seite [Aspose.Cells for Java free trial download](https://releases.aspose.com/cells/java/) um eine temporäre Lizenz herunterzuladen und die Funktionen zu erkunden.

**Q: Kann ich Aspose.Cells mit anderen Java‑Frameworks verwenden?**  
A: Ja, es lässt sich nahtlos in Maven, Gradle, Spring und andere Java‑Build‑Tools integrieren.

**Q: Was sind Datenverbindungen in Excel?**  
A: Datenverbindungen ermöglichen es Excel, sich mit externen Quellen (Datenbanken, Web‑Diensten usw.) zu verbinden und Daten automatisch zu aktualisieren.

**Q: Wie optimiere ich die Leistung von Aspose.Cells für große Dateien?**  
A: Verwenden Sie Streaming‑Methoden, setzen Sie geeignete Speicheroptionen und entsorgen Sie die Arbeitsmappe nach der Verarbeitung stets.

## Fazit

Sie haben nun gelernt, wie man **URL aus Excel** Arbeitsmappen extrahiert und Datenverbindungen mit Aspose.Cells für Java abruft. Diese Fähigkeit vereinfacht Datenverarbeitungsaufgaben, steigert die Automatisierung und ermöglicht nahtlose Integration mit externen Systemen. Erkunden Sie mehr in der [Aspose.Cells for Java API reference](https://reference.aspose.com/cells/java/) oder experimentieren Sie mit weiteren Aspose.Cells‑Funktionen.

Bereit, Ihre neuen Fähigkeiten anzuwenden? Beginnen Sie noch heute damit, diese Techniken in Ihren Projekten zu implementieren!

## Ressourcen
- **Dokumentation**: [Aspose.Cells Java Documentation](https://reference.aspose.com/cells/java/)
- **Download**: [Aspose.Cells for Java latest release download](https://releases.aspose.com/cells/java/)
- **Kauf**: [Aspose.Cells for Java license purchase](https://purchase.aspose.com/buy)
- **Lizenzkaufseite**: [Aspose.Cells for Java license purchase page](https://purchase.aspose.com/buy)
- **Kostenlose Testversion**: [Aspose.Cells for Java free trial](https://releases.aspose.com/cells/java/)
- **Temporäre Lizenz**: [Aspose.Cells for Java temporary license request](https://purchase.aspose.com/temporary-license/)
- **Support**: [Aspose.Cells Java community forum](https://forum.aspose.com/c/cells/9)

---

**Zuletzt aktualisiert:** 2026-12-11  
**Getestet mit:** Aspose.Cells for Java 25.12  
**Autor:** Aspose

## Verwandte Tutorials
- [Aspose Cells Maven-Abhängigkeit – Excel-Datenverbindungen mit Aspose.Cells in Java verwalten](/cells/java/advanced-features/aspose-cells-java-excel-external-data-connections/)
- [Excel-Automatisierung: Arbeitsmappen laden und Abfragetabellen mit Aspose.Cells Java für effizientes Datenmanagement verwenden](/cells/java/workbook-operations/excel-automation-aspose-cells-java-workbook-query-tables/)
- [Aspose.Cells Java: Beherrschung von Excel‑Arbeitsmappen‑Verbindungen für Datenintegration und Analyse](/cells/java/import-export/aspose-cells-java-excel-connections/)

```java
   import com.aspose.cells.WebQueryConnection;

   if (connection instanceof WebQueryConnection) {
       WebQueryConnection webQuery = (WebQueryConnection) connection;
       // Access the URL with webQuery.getUrl()
   }
   ```

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}