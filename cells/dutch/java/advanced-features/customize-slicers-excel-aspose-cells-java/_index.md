---
date: '2026-12-05'
description: Leer hoe u een slicer aan Excel kunt toevoegen en deze kunt vernieuwen
  met Aspose.Cells voor Java, met uitleg over Maven-configuratie, slicer-aanpassing
  en dynamisch vernieuwen.
keywords:
- how to add slicer
- customize excel slicer
- maven aspose cells
- refresh excel slicer
- dynamic excel slicer
lastmod: '2026-12-05'
og_description: Leer hoe u een slicer aan Excel kunt toevoegen en deze kunt vernieuwen
  met Aspose.Cells voor Java. De gids bevat Maven-dependencyconfiguratie, slicer-aanpassing
  en stappen voor dynamisch vernieuwen.
og_image_alt: Step‑by‑step guide for adding and refreshing Excel slicers with Aspose.Cells
  Java SDK
og_title: Hoe een slicer toe te voegen aan Excel met Aspose.Cells voor Java
schemas:
- author: Aspose
  dateModified: '2026-12-05'
  description: Learn how to add slicer to Excel and refresh it using Aspose.Cells
    for Java, covering Maven setup, slicer customization, and dynamic refresh.
  headline: How to add slicer to Excel with Aspose.Cells for Java
  type: TechArticle
- description: Learn how to add slicer to Excel and refresh it using Aspose.Cells
    for Java, covering Maven setup, slicer customization, and dynamic refresh.
  name: How to add slicer to Excel with Aspose.Cells for Java
  steps:
  - name: '**Java Development Kit** – JDK 8 or newer installed.'
    text: '**Java Development Kit** – JDK 8 or newer installed.'
  - name: '**Maven** – for dependency management (or Gradle if you prefer).'
    text: '**Maven** – for dependency management (or Gradle if you prefer).'
  - name: '**Aspose.Cells for Java** – either a free trial or a licensed version.'
    text: '**Aspose.Cells for Java** – either a free trial or a licensed version.'
  - name: '**Basic Java knowledge** – you should be comfortable creating Maven projects
      and running Java applications.'
    text: '**Basic Java knowledge** – you should be comfortable creating Maven projects
      and running Java applications.'
  - name: Retrieve the `Worksheet` that contains the table.
    text: Retrieve the `Worksheet` that contains the table.
  - name: Call `worksheet.getSlicers().add()` with the table name and column you want
      to filter.
    text: Call `worksheet.getSlicers().add()` with the table name and column you want
      to filter.
  - name: Adjust properties such as `setTop`, `setLeft`, `setHeight`, `setWidth`,
      and `setTitle`.
    text: Adjust properties such as `setTop`, `setLeft`, `setHeight`, `setWidth`,
      and `setTitle`.
  - name: '**Data analysis portals** – Provide analysts with one‑click filters that
      mirror the underlying data model.'
    text: '**Data analysis portals** – Provide analysts with one‑click filters that
      mirror the underlying data model.'
  - name: '**Automated reporting pipelines** – Generate daily dashboards where slicers
      are pre‑positioned and titled for executive consumption.'
    text: '**Automated reporting pipelines** – Generate daily dashboards where slicers
      are pre‑positioned and titled for executive consumption.'
  - name: '**Embedded Excel dashboards** – When Excel files are embedded in SharePoint
      or Teams, slicers let users explore data without leaving the host application.'
    text: '**Embedded Excel dashboards** – When Excel files are embedded in SharePoint
      or Teams, slicers let users explore data without leaving the host application.'
  type: HowTo
- questions:
  - answer: Add a slicer to Excel and refresh its view programmatically.
    question: What is the main goal?
  - answer: Aspose.Cells for Java (available via Maven).
    question: Which library provides the API?
  - answer: Yes—a commercial license is required; a free trial works for evaluation.
    question: Do I need a license for production?
  - answer: JDK 8 or higher.
    question: Which Java versions are supported?
  - answer: Absolutely—just add the Aspose.Cells dependency shown below.
    question: Can I use this in a Maven project?
  type: FAQPage
tags:
- add slicer to excel
- aspose.cells
- java excel automation
title: Hoe een slicer toe te voegen aan Excel met Aspose.Cells voor Java
url: /nl/java/advanced-features/customize-slicers-excel-aspose-cells-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Beheersen van Excel-sliceraanpassing met Aspose.Cells voor Java

## Introductie

Wanneer je eindgebruikers een intuïtieve manier wilt geven om grote gegevens‑tabellen te filteren, is **het toevoegen van een slicer aan Excel** de meest visuele oplossing. In veel bedrijfsrapporten moet de slicer automatisch worden aangemaakt, gepositioneerd en vernieuwd zodat de werkmap altijd de nieuwste gegevens weergeeft. Deze tutorial laat je **hoe je een slicer aan Excel toevoegt** en deze gesynchroniseerd houdt met behulp van Aspose.Cells voor Java. Je ziet alles, van het installeren van de Maven‑afhankelijkheid tot het opslaan van de werkmap, met praktische tips voor real‑world‑rapportagescenario's.

**Wat je zult leren**

- Installeer en configureer het Aspose.Cells Maven‑pakket
- Maak een slicer, stel de grootte, titel en plaatsing in
- Vernieuw de slicer programmatisch na gegevenswijzigingen
- Optimaliseer de prestaties voor grote werkmappen

Klaar om je Excel‑dashboards interactief te maken? Laten we beginnen.

## Snelle antwoorden
- **Wat is het hoofddoel?** Voeg een slicer toe aan Excel en vernieuw de weergave programmatisch.  
- **Welke bibliotheek levert de API?** Aspose.Cells voor Java (beschikbaar via Maven).  
- **Heb ik een licentie nodig voor productie?** Ja—een commerciële licentie is vereist; een gratis proefversie werkt voor evaluatie.  
- **Welke Java‑versies worden ondersteund?** JDK 8 of hoger.  
- **Kan ik dit gebruiken in een Maven‑project?** Absoluut—voeg gewoon de Aspose.Cells‑afhankelijkheid toe zoals hieronder weergegeven.

## Wat is “add slicer to excel”?

Een slicer is een interactieve knop‑achtige besturingselement waarmee gebruikers tabelgegevens met één klik kunnen filteren. Het toevoegen van een slicer aan Excel geeft eindgebruikers een visuele manier om gegevens te snijden en te verdelen zonder het filterdialoogvenster te openen. **Aspose.Cells stelt je in staat slicers volledig vanuit Java‑code te maken en te stijlen**, wat perfect is voor geautomatiseerde rapportgeneratie en batchverwerking.

## Waarom slicers aanpassen met Aspose.Cells?

Je moet slicers aanpassen wanneer je **volledige programmatische controle**, consistente branding en **dynamische updates** nodig hebt. Aspose.Cells ondersteunt **meer dan 50 bestandsformaten** en kan werkmappen met **meer dan 1 miljoen rijen** verwerken zonder het volledige bestand in het geheugen te laden, waardoor het ideaal is voor grootschalige rapportage‑pijplijnen. Aangepaste slicers laten je ook:

- Kleuren en lettertypen afstemmen op de corporate style guides
- Slicers nauwkeurig positioneren op het werkblad voor een gepolijste lay-out
- Slicers automatisch vernieuwen na gegevensverversingen, waardoor dashboards accuraat blijven  

## Vereisten

1. **Java Development Kit** – JDK 8 of nieuwer geïnstalleerd.  
2. **Maven** – voor afhankelijkheidsbeheer (of Gradle als je dat verkiest).  
3. **Aspose.Cells voor Java** – ofwel een gratis proefversie of een gelicentieerde versie.  
4. **Basis Java‑kennis** – je moet vertrouwd zijn met het maken van Maven‑projecten en het uitvoeren van Java‑applicaties.

## Aspose.Cells voor Java instellen

### Maven Aspose.Cells‑afhankelijkheid

Voeg de volgende codefragment toe aan je `pom.xml` binnen het `<dependencies>`‑element:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>25.3</version>
    <classifier>jdk17</classifier>
</dependency>
```

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>25.3</version>
</dependency>
```

### Gradle‑configuratie

Als je Gradle gebruikt, plaats deze regel in je `build.gradle`‑bestand:

```groovy
implementation 'com.aspose:aspose-cells:25.3:jdk17'
```

```gradle
compile(group: 'com.aspose', name: 'aspose-cells', version: '25.3')
```

### Licentie‑acquisitie

Begin met een **gratis proefversie** van Aspose.Cells om de functies te verkennen:

- [Free Trial](https://releases.aspose.com/cells/java/)  

Voor productiegebruik, koop een licentie of vraag een tijdelijke aan:

- [Purchase](https://purchase.aspose.com/buy)  
- [Temporary License](https://purchase.aspose.com/temporary-license/)

### Basisinitialisatie

Na het toevoegen van de afhankelijkheid kun je beginnen met het werken met werkmappen. De eerste stap is het maken van een `License`‑object (als je een licentiebestand hebt) en vervolgens een werkmap laden:

```java
import com.aspose.cells.*;

public class SlicerDemo {
    public static void main(String[] args) throws Exception {
        // Apply license if you have one
        License license = new License();
        license.setLicense("Aspose.Cells.lic");

        // Load an existing workbook
        Workbook workbook = new Workbook("input.xlsx");
        // Your code will continue here...
    }
}
```

```java
import com.aspose.cells.Workbook;
```

## Hoe een slicer toe te voegen aan Excel met Aspose.Cells voor Java

Laad de werkmap, zoek de tabel die je wilt filteren, en roep vervolgens de slicer‑creatie‑API aan. Dit directe antwoord legt de kernstappen uit in twee regels code: maak een `Slicer`‑object aan met de naam van de doelkolom en voeg het toe aan het werkblad. Daarna kun je de visuele eigenschappen aanpassen.

### Werkmap laden en benaderen

`Workbook` is het top‑level object van Aspose.Cells dat een enkel Excel‑bestand in het geheugen vertegenwoordigt. Zodra je een `Workbook`‑instance hebt, kun je werken met de werkbladen, tabellen en slicers.

```java
// Load sample Excel file containing a table.
Workbook workbook = new Workbook("sampleCreateSlicerToExcelTable.xlsx");

// Access first worksheet.
Worksheet worksheet = workbook.getWorksheets().get(0);
```

### Slicers toevoegen en aanpassen

De `Slicer`‑klasse biedt methoden om een slicer te maken, de positie, grootte, titel en zichtbaarheid in te stellen. Hieronder staat de typische workflow:

1. Haal het `Worksheet` op dat de tabel bevat.  
2. Roep `worksheet.getSlicers().add()` aan met de tabelnaam en de kolom die je wilt filteren.  
3. Pas eigenschappen aan zoals `setTop`, `setLeft`, `setHeight`, `setWidth` en `setTitle`.  

```java
// Access the first table in the worksheet.
ListObject table = worksheet.getListObjects().get(0);

// Add a slicer for the first column.
int idx = worksheet.getSlicers().add(table, 0, "H5");
Slicer slicer = worksheet.getSlicers().get(idx);
```

#### Plaatsing

Je kunt bepalen waar de slicer verschijnt door de boven‑links coördinaten (in punten) in te stellen. Bijvoorbeeld, `slicer.setTop(50); slicer.setLeft(300);` plaatst de slicer 50 punten vanaf de bovenkant en 300 punten vanaf de linkerkant van het werkblad.

```java
slicer.setPlacement(PlacementType.FREE_FLOATING); // Free-floating placement
```

#### Grootte en titel

De visuele afdruk van de slicer wordt bepaald door hoogte en breedte. Gebruik `slicer.setHeight(150); slicer.setWidth(200);` om deze groot genoeg te maken voor gemakkelijk klikken. De titel, weergegeven boven de knoppen, kan worden ingesteld met `slicer.setTitle("Region");` om gebruikers een duidelijke indicatie te geven van wat de slicer regelt.

```java
slicer.setRowHeightPixel(50);
slicer.setWidthPixel(500);
slicer.setTitle("Aspose");
slicer.setAlternativeText("Alternate Text");
```

#### Zichtbaarheid en vergrendeling

Als je de slicer tijdelijk wilt verbergen of voorkomen dat gebruikers deze verplaatsen, roep je respectievelijk `slicer.setVisible(false);` of `slicer.setLocked(true);` aan. Deze eigenschappen zijn nuttig bij het genereren van rapporten die later als alleen‑lezen bestanden worden verspreid.

```java
slicer.setPrintable(false); // Do not include slicer in prints
slicer.setLocked(false);    // Allow edits to the slicer
```

## Hoe Excel-slicer te vernieuwen

Nadat je gegevens hebt aangepast of slicer‑eigenschappen hebt gewijzigd, moet je **de Excel-slicer vernieuwen** zodat de visualisatie de laatste staat weergeeft. Roep `slicer.refresh();` aan op elke slicer die je hebt aangepast. Deze enkele methode herberekent de filterknoppen en werkt de gekoppelde tabel bij zonder dat de gebruiker Excel hoeft te openen.

```java
slicer.refresh();
```

## Werkmap opslaan

Wanneer alle aanpassingen voltooid zijn, sla je de werkmap op in het gewenste formaat. Aspose.Cells kan schrijven naar XLSX, XLS, CSV, PDF en meer. Gebruik `workbook.save("output.xlsx", SaveFormat.XLSX);` om een standaard Excel‑bestand te genereren dat de slicer‑functionaliteit behoudt.

```java
workbook.save("outputChangeSlicerProperties.xlsx", SaveFormat.XLSX);
```

## Praktische toepassingen

Het aanpassen van slicers blinkt uit in verschillende real‑world‑scenario's:

- **Data‑analyseportalen** – Bied analisten één‑klikfilters die het onderliggende datamodel weerspiegelen.  
- **Geautomatiseerde rapportage‑pijplijnen** – Genereer dagelijkse dashboards waarbij slicers vooraf gepositioneerd en getiteld zijn voor gebruik door het management.  
- **Ingesloten Excel‑dashboards** – Wanneer Excel‑bestanden zijn ingebed in SharePoint of Teams, laten slicers gebruikers gegevens verkennen zonder de host‑applicatie te verlaten.  

## Prestatie‑overwegingen

Bij het verwerken van grote werkmappen of veel slicers, houd je deze best practices in gedachten:

- **Geheugenbeheer** – Maak workbook‑objecten (`workbook.dispose();`) vrij zodra je klaar bent om native geheugen vrij te maken.  
- **Batch‑eigenschap‑updates** – Wijzig eerst alle slicer‑eigenschappen, roep daarna één keer `refresh()` aan om herhaalde herberekeningen te voorkomen.  
- **Selectieve vernieuwing** – Vernieuw alleen de slicers waarvan de onderliggende gegevens zijn gewijzigd; dit vermindert het CPU‑gebruik met tot 40 % in scenario's met zware belasting.  

## Veelgestelde vragen

**Q:** Wat als ik fouten tegenkom bij het toevoegen van een slicer?  
**A:** Controleer of het werkblad een geldige Excel‑tabel (ListObject) bevat. De slicer‑API werkt alleen met tabellen, niet met ruwe bereiken.

**Q:** Kan ik slicers dynamisch wijzigen op basis van gebruikersinvoer?  
**A:** Ja—stel een eenvoudige UI beschikbaar (bijv. een Java Swing‑dialoog) die filterwaarden verzamelt, roep vervolgens `slicer.setSelectedItems(...)` aan gevolgd door `slicer.refresh();`.

**Q:** Wat zijn veelvoorkomende valkuilen bij het aanpassen van slicers?  
**A:** Het vergeten aanroepen van `slicer.refresh()` na eigenschapswijzigingen leidt tot een verouderde visualisatie. Ook kan het nodig zijn om kolomnamen met speciale tekens te escapen.

**Q:** Hoe ga ik om met grote Excel‑bestanden met meerdere slicers?  
**A:** Gebruik de streaming‑API van Aspose.Cells (`WorkbookFactory.create(InputStream, LoadOptions)`) om alleen de benodigde delen te laden, en vernieuw slicers selectief.

**Q:** Is er ondersteuning beschikbaar als ik hulp nodig heb?  
**A:** Absoluut—bezoek de [Aspose Support Forums](https://forum.aspose.com/c/cells/9) voor hulp van het productteam en de community.

## Bronnen
- **Documentatie:** [Aspose.Cells Java Documentation](https://reference.aspose.com/cells/java/)  
- **Download:** [Aspose.Cells Java Releases](https://releases.aspose.com/cells/java/)  
- **Aankoop en licenties:** [Buy Aspose Cells](https://purchase.aspose.com/buy)  
- **Proefversie & licentie:** [Free Trial](https://releases.aspose.com/cells/java/) | [Temporary License](https://purchase.aspose.com/temporary-license/)

Begin aan je reis om Excel-sliceraanpassing te beheersen met Aspose.Cells voor Java, en til je datapresentaties naar een hoger niveau!

---

**Last Updated:** 2026-12-05  
**Tested With:** Aspose.Cells 25.3 for Java  
**Author:** Aspose

## Gerelateerde tutorials

- [Excel-bestand opslaan Java & slicers bijwerken met Aspose.Cells voor Java](/cells/java/advanced-features/update-slicers-java-excel-aspose-cells/)
- [Hoe Excel-werkboeken te vernieuwen in Java met Aspose Cells](/cells/java/calculation-engine/how-to-refresh-excel-workbooks-in-java-using-aspose-cells/)
- [Hoe Aspose.Cells voor Java te gebruiken – Een knop toevoegen aan Excel](/cells/java/automation-batch-processing/create-excel-workbook-button-aspose-cells-java/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}