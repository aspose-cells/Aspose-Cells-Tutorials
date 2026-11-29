---
category: general
date: 2026-11-28
description: Hoe txt te exporteren vanuit Excel met Aspose.Cells. Leer hoe je significante
  cijfers instelt, significante cijfers behoudt en de werkmap als txt opslaat in een
  paar stappen.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export txt
- set significant digits
- keep significant digits
- export excel to txt
- save workbook as txt
language: nl
lastmod: 2026-11-28
og_description: Hoe txt te exporteren vanuit Excel met Aspose.Cells. Deze gids laat
  zien hoe u significante cijfers instelt, significante cijfers behoudt en de werkmap
  efficiënt als txt opslaat.
og_image_alt: Screenshot of Java code that demonstrates how to export txt from Excel
  while preserving significant digits
og_title: Hoe txt exporteren vanuit Excel met Java – volledige stapsgewijze handleiding
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  headline: How to export txt from Excel using Java and Aspose.Cells
  type: TechArticle
- description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  name: How to export txt from Excel using Java and Aspose.Cells
  steps:
  - name: Expected output
    text: 'After execution, open `output/SigDigits.txt`. You should see:'
  - name: Exporting an entire range
    text: If you need to **export excel to txt** for a specific range rather than
      the whole sheet, set the `setRange` property on `TxtSaveOptions`.
  - name: Using a custom delimiter
    text: 'By default Aspose.Cells separates columns with a tab character. To change
      the delimiter (e.g., to a comma), use:'
  - name: Handling empty cells
    text: 'Empty cells are written as empty strings. If you prefer a placeholder such
      as `NULL`, configure:'
  - name: Large workbooks
    text: 'When dealing with worksheets that contain millions of rows, enable streaming
      to reduce memory consumption:'
  type: HowTo
tags:
- Aspose.Cells
- Java
- TXT export
- Excel automation
title: Hoe txt exporteren vanuit Excel met Java en Aspose.Cells
url: /nl/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe txt te exporteren vanuit Excel met Java en Aspose.Cells

Als je **hoe txt te exporteren** vanuit een Excel‑werkmap nodig hebt, biedt deze gids een volledige oplossing. Je ziet hoe je significante cijfers instelt, significante cijfers behoudt en uiteindelijk de werkmap opslaat als txt met slechts een paar regels Java‑code.

Gegevens exporteren naar platte‑tekstbestanden is een veelvoorkomende eis voor datapijplijnen, legacy‑systemen of eenvoudige rapportage. Het onderstaande voorbeeld maakt gebruik van de Aspose.Cells for Java‑bibliotheek, die fijnmazige controle biedt over het TXT‑conversieproces. Aan het einde van deze tutorial heb je een uitvoerbaar programma dat een Excel‑bestand maakt, numerieke waarden formatteert met een specifiek aantal significante cijfers, en het resultaat naar een TXT‑bestand schrijft.

## Vereisten

Voordat je begint, zorg dat je het volgende hebt:

* Java Development Kit 17 (of hoger) geïnstalleerd.
* Maven of Gradle om afhankelijkheden te beheren.
* Een actieve Aspose.Cells for Java‑licentie (een gratis proefversie werkt voor evaluatie).
* Basiskennis van Java‑syntaxis en Maven‑projectstructuur.

## Stap 1: Het Maven‑project opzetten

Maak een nieuw Maven‑project aan of voeg de Aspose.Cells‑dependency toe aan een bestaand project.

```xml
<!-- pom.xml snippet -->
<dependencies>
    <dependency>
        <groupId>com.aspose</groupId>
        <artifactId>aspose-cells</artifactId>
        <version>24.10</version> <!-- Use the latest stable version -->
    </dependency>
</dependencies>
```

Het toevoegen van de dependency downloadt de bibliotheek en de transitieve JAR‑bestanden, zodat je de API kunt gebruiken zonder handmatig JAR‑bestanden te beheren.

## Stap 2: Een werkmap maken en een kleine numerieke waarde schrijven

Het eerste code‑blok maakt een nieuw `Workbook`‑object, benadert het standaardwerkblad en zet een klein getal in cel **A1**. Deze waarde laat zien hoe de **set significant digits**‑optie de uitvoer beïnvloedt.

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);
```

De `putValue`‑methode slaat het ruwe double‑precisie getal op. Op dit moment bevindt de werkmap zich alleen in het geheugen.

## Stap 3: TXT‑opslaan‑opties configureren om significante cijfers te behouden

Aspose.Cells biedt de `TxtSaveOptions`‑klasse, waarmee je kunt bepalen hoe getallen naar een platte‑tekstbestand worden geschreven. De `setSignificantDigitsCount`‑methode vertelt de exporter om **significante cijfers te behouden** in plaats van een vast decimaal formaat te gebruiken.

```java
        // Configure TXT save options
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        // Retain 5 significant digits when exporting
        txtOptions.setSignificantDigitsCount(5); // keep significant digits
```

Het instellen van de teller op `5` betekent dat de uitvoer de eerste vijf niet‑nul cijfers van de oorspronkelijke waarde bevat, ongeacht de magnitude. Dit is de kern van de **export excel to txt**‑vereiste wanneer precisie belangrijk is.

## Stap 4: De werkmap opslaan als txt met de geconfigureerde opties

Nu roep je de `save`‑methode aan, waarbij je het gewenste bestandspad en de `TxtSaveOptions`‑instantie doorgeeft. Deze stap voltooit de **save workbook as txt**‑operatie.

```java
        // Save the workbook as a TXT file
        String outputPath = "output/SigDigits.txt";
        workbook.save(outputPath, txtOptions);
    }
}
```

Het uitvoeren van het programma produceert een bestand met de naam `SigDigits.txt` in de map `output`. Het bestand bevat één regel:

```
0.00012346
```

Merk op dat het getal is afgerond op vijf significante cijfers (`12346`), wat overeenkomt met de configuratie uit **stap 3**. Als je `setSignificantDigitsCount` wijzigt naar `3`, zou het bestand `0.000123` bevatten.

## Volledig werkend voorbeeld

Hieronder staat het volledige Java‑bronbestand, klaar om te compileren en uit te voeren. Er is geen extra code nodig.

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new workbook and access the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Step 2: Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);

        // Step 3: Configure TXT save options to keep a specific number of significant digits
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        txtOptions.setSignificantDigitsCount(5); // retain 5 significant digits

        // Step 4: Save the workbook as a TXT file using the configured options
        workbook.save("output/SigDigits.txt", txtOptions);
    }
}
```

### Verwachte uitvoer

Na uitvoering, open `output/SigDigits.txt`. Je zou moeten zien:

```
0.00012346
```

Het bestand bevat de numerieke waarde geformatteerd met exact vijf significante cijfers, wat aantoont dat de **set significant digits**‑functionaliteit werkt zoals bedoeld.

## Waarom significante cijfers gebruiken in plaats van vaste decimalen?

* **Gegevensintegriteit** – Sommige wetenschappelijke of financiële datasets vereisen dezelfde relatieve precisie over vele grootordes. Vaste decimalen kunnen belangrijke informatie wegsnijden of onnodige nullen toevoegen.
* **Compatibiliteit** – Legacy‑systemen die platte tekst consumeren verwachten vaak getallen in wetenschappelijke notatie of met een specifieke precisie. Het regelen van significante cijfers stelt je in staat aan die verwachtingen te voldoen zonder nabewerking.
* **Leesbaarheid** – Bij het presenteren van gegevens aan eindgebruikers verbeteren minder, maar betekenisvolle cijfers de duidelijkheid.

## Veelvoorkomende variaties en randgevallen

### Een heel bereik exporteren

Als je **export excel to txt** voor een specifiek bereik in plaats van het hele blad nodig hebt, stel je de `setRange`‑eigenschap in op `TxtSaveOptions`.

```java
txtOptions.setRange("A1:B10"); // only export cells A1 through B10
```

### Een aangepast scheidingsteken gebruiken

Standaard scheidt Aspose.Cells kolommen met een tab‑teken. Om het scheidingsteken te wijzigen (bijv. naar een komma), gebruik je:

```java
txtOptions.setSeparator(',');
```

### Lege cellen afhandelen

Lege cellen worden weggeschreven als lege strings. Als je liever een placeholder zoals `NULL` wilt, configureer je:

```java
txtOptions.setEmptyCellString("NULL");
```

### Grote werkmappen

Bij werkbladen met miljoenen rijen, schakel streaming in om het geheugenverbruik te verminderen:

```java
txtOptions.setEnableMemoryOptimization(true);
```

## Pro‑tips

* **Hergebruik hetzelfde `TxtSaveOptions`‑object** voor meerdere opslagen als de opmaakregels constant blijven. Dit voorkomt herhaaldelijk object‑aanmaken.
* **Valideer de uitvoer** door het gegenereerde TXT‑bestand terug te lezen met een `BufferedReader` en het aantal cijfers te controleren. Geautomatiseerde tests helpen garanderen dat de **keep significant digits**‑instelling nooit regressie vertoont.
* **Licentie‑plaatsing** – Plaats je Aspose.Cells‑licentiebestand (`Aspose.Total.lic`) in de root van de classpath. Roep `License license = new License(); license.setLicense("Aspose.Total.lic");` aan vóór het maken van de werkmap om evaluatiewatermerken te vermijden.

## Conclusie

Je weet nu **hoe txt te exporteren** vanuit een Excel‑werkmap met Java en Aspose.Cells, hoe je **significante cijfers instelt**, hoe je **significante cijfers behoudt** in het geëxporteerde bestand, en hoe je **werkmap opslaat als txt** met volledige controle over het uitvoerformaat. Deze aanpak werkt zowel voor voorbeelden met één cel als voor grote datasets, en biedt de flexibiliteit om het exportproces aan te passen aan diverse downstream‑systemen.

Verken vervolgens gerelateerde onderwerpen zoals **export excel to csv**, **convert Excel to JSON with Aspose.Cells**, of **apply custom number formats before export**. Elk van deze bouwt voort op dezelfde API‑surface en kan je data‑uitwisselingsworkflows verder stroomlijnen.

Voel je vrij om te experimenteren met verschillende cijferaantallen, scheidingstekens en bereikselecties om precies aan de eisen van je project te voldoen. Veel programmeerplezier!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden gedemonstreerd. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Save Excel as txt – Complete C# Guide to Export Numbers with Significant Digits](/cells/english/net/converting-excel-files-to-other-formats/save-excel-as-txt-complete-c-guide-to-export-numbers-with-si/)
- [How to export Excel to TXT with limited significant digits using Java](/cells/english/java/excel-import-export/how-to-export-excel-to-txt-with-limited-significant-digits-u/)
- [Set Custom Cell Separator – Export Excel Table to TXT](/cells/english/java/excel-import-export/set-custom-cell-separator-export-excel-table-to-txt/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}