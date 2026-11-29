---
category: general
date: 2026-11-28
description: Leer hoe u een Excel‑werkmap maakt en een datum in een cel schrijft met
  Aspose.Cells. Deze stapsgewijze gids laat zien hoe u Aspose kunt gebruiken om Japanse
  jaartijdperkdatums te parseren.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook
- write date to cell
- how to use aspose
language: nl
lastmod: 2026-11-28
og_description: Maak een Excel-werkmap en schrijf een datum naar een cel met Aspose.Cells.
  Volg dit volledige Java‑voorbeeld om Japanse jaartellingdatums te parseren en het
  bestand op te slaan.
og_image_alt: Screenshot of Java code that creates an Excel workbook and writes a
  Japanese era date into a cell using Aspose.Cells
og_title: Maak een Excel-werkmap en schrijf een datum naar een cel met Aspose.Cells
  – Java-gids
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to create excel workbook and write date to cell with Aspose.Cells.
    This step‑by‑step guide shows how to use Aspose to parse Japanese era dates.
  headline: How to create excel workbook and write date to cell using Aspose.Cells
    in Java
  type: TechArticle
tags:
- Aspose.Cells
- Java Excel
- Date parsing
title: Hoe een Excel‑werkmap te maken en een datum in een cel te schrijven met Aspose.Cells
  in Java
url: /nl/java/cell-operations/how-to-create-excel-workbook-and-write-date-to-cell-using-as/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe een Excel-werkmap te maken en een datum naar een cel te schrijven met Aspose.Cells in Java

Als je **create excel workbook** programmatisch moet maken, laat deze tutorial je precies zien hoe. Je ziet een volledig Java‑voorbeeld dat een Japanse era‑datum parseert en de resulterende `DateTime`‑waarde in een werkbladcel schrijft. Aan het einde van de gids kun je de oplossing dupliceren in elk Java‑project dat Aspose.Cells gebruikt.

De gids behandelt alles wat je nodig hebt: vereiste afhankelijkheden, cultuurspecifieke parsing, cel‑schrijven en het opslaan van het bestand. Er zijn geen externe referenties nodig—kopieer gewoon de code, pas het bestandspad aan en voer het uit.

## Vereisten

* Java Development Kit (JDK) 8 of nieuwer.
* Aspose.Cells for Java 23.9 (of de nieuwste versie) op je class‑path.
* Basiskennis van Java‑syntaxis en Maven/Gradle (of handmatige jar‑afhandeling).

Deze items zorgen ervoor dat de code compileert en draait zonder extra configuratie.

## Stap 1: De Aspose.Cells‑bibliotheek instellen

Voeg de Aspose.Cells‑afhankelijkheid toe aan je build‑bestand. Voor Maven, voeg toe:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.9</version>
</dependency>
```

Als je Gradle verkiest, voeg toe:

```gradle
implementation 'com.aspose:aspose-cells:23.9'
```

Het opnemen van de bibliotheek geeft je toegang tot de klassen `Workbook`, `Cells`, `DateTime` en `CultureInfo` die later worden gebruikt.

## Stap 2: De excel‑werkmap maken

De eerste uitvoerbare stap is om **create excel workbook** in het geheugen te maken. Dit object vertegenwoordigt het volledige spreadsheet‑bestand.

```java
import com.aspose.cells.*;

public class JapaneseEraParse {
    public static void main(String[] args) throws Exception {
        // Create a new workbook instance
        Workbook workbook = new Workbook();

        // Access the cells collection of the first worksheet
        Cells cells = workbook.getWorksheets().get(0).getCells();
```

`Workbook()` maakt een leeg Excel‑bestand met een standaard werkblad. Toegang tot `cells` stelt je in staat om waarden direct te lezen of te schrijven.

## Stap 3: Een Japanse era‑datum definiëren en parseren

Aspose.Cells kan Japanse era‑formaten interpreteren met de cultuurcode `ja-JP`. Het patroon `"jjjj/MM/dd"` koppelt het era‑symbool (bijv. `R` voor Reiwa) aan een Gregoriaanse datum.

```java
        // Japanese era date string – Reiwa year 3, April 1
        String eraDate = "R3/04/01";

        // Parse the string using the Japanese culture format
        DateTime parsedDate = DateTime.parse(
                eraDate,
                "jjjj/MM/dd",
                CultureInfo.getCultureInfo("ja-JP")
        );
```

`DateTime.parse` retourneert een Aspose `DateTime`‑object dat de spreadsheet‑engine begrijpt. Het gebruik van de juiste cultuur elimineert handmatige conversielogica en voorkomt off‑by‑one‑fouten.

## Stap 4: Datum naar cel schrijven

Nu **write date to cell** A1. Aspose formatteert de cel automatisch als een datum wanneer je een `DateTime`‑instantie doorgeeft.

```java
        // Write the parsed DateTime value into cell A1
        cells.get("A1").putValue(parsedDate);
```

`putValue` detecteert het gegevenstype en past het juiste Excel‑getalformaat toe. Als je een aangepast weergaveformaat nodig hebt, kun je de stijl van de cel na deze stap aanpassen.

## Stap 5: De werkmap opslaan op schijf

Sla tenslotte de werkmap op in een fysiek bestand. Vervang `YOUR_DIRECTORY` door een daadwerkelijk pad op je machine.

```java
        // Save the workbook as an .xlsx file
        workbook.save("YOUR_DIRECTORY/JapaneseEra.xlsx");
    }
}
```

Wanneer het programma eindigt, bevat `JapaneseEra.xlsx` de geparseerde datum in cel A1. Het openen van het bestand in Excel toont het Gregoriaanse equivalent van de Japanse era‑datum.

## Volledig, uitvoerbaar voorbeeld

Alle onderdelen samenvoegen levert een zelfstandige programma op:

```java
import com.aspose.cells.*;

public class JapaneseEraParse {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new workbook and access the first worksheet's cells
        Workbook workbook = new Workbook();
        Cells cells = workbook.getWorksheets().get(0).getCells();

        // Step 2: Define a Japanese era date string (e.g., "R3/04/01")
        String eraDate = "R3/04/01";

        // Step 3: Parse the era date using the Japanese culture format "jjjj/MM/dd"
        DateTime parsedDate = DateTime.parse(
                eraDate,
                "jjjj/MM/dd",
                CultureInfo.getCultureInfo("ja-JP")
        );

        // Step 4: Write the parsed DateTime value into cell A1
        cells.get("A1").putValue(parsedDate);

        // Step 5: Save the workbook to a file
        workbook.save("YOUR_DIRECTORY/JapaneseEra.xlsx");
    }
}
```

### Verwachte output

* Na uitvoering bestaat `JapaneseEra.xlsx` in de opgegeven map.
* Het openen van het bestand toont cel **A1** met de datum **2021‑04‑01** (het Gregoriaanse equivalent van Reiwa 3, 1 april).

## Waarom deze aanpak werkt

* **create excel workbook** – Het gebruik van `new Workbook()` zorgt voor een schoon bestand zonder achtergebleven metadata.
* **write date to cell** – Het doorgeven van een `DateTime`‑object laat Aspose de interne seriële getalconversie van Excel afhandelen, waardoor later correcte datumrekenkunde gegarandeerd is.
* **how to use aspose** – De statische methode `CultureInfo.getCultureInfo` van de bibliotheek abstraheert locale‑specifieke parsing, zodat je handmatige era‑naar‑jaar berekeningen vermijdt.

## Randgevallen afhandelen

| Situatie | Aanbevolen aanpassing |
|-----------|------------------------|
| Invoertekenreeks gebruikt een ander era‑symbool (bijv. `H` voor Heisei) | Hetzelfde `"jjjj/MM/dd"`‑patroon werkt; Aspose herkent `H`, `R`, `S`, etc. automatisch. |
| De datumreeks is ongeldig | Plaats `DateTime.parse` in een try‑catch‑blok en log `ParseException` om runtime‑crashes te voorkomen. |
| Je hebt een ander weergaveformaat nodig (bijv. `dd‑MM‑yyyy`) | Na `putValue` haal je de celstijl op en stel je `style.setCustom("dd-MM-yyyy")` in. |

## Pro‑tips

* **Reuse a single workbook instance** bij het genereren van meerdere bladen; een werkmap per blad maken voegt onnodige overhead toe.
* **Set workbook calculation options** (`workbook.getSettings().setCalculateFormula(true)`) als je later formules toevoegt die naar de datumcel verwijzen.
* **Avoid hard‑coded file paths** in productiecodel; gebruik `java.nio.file.Paths` om platformonafhankelijke paden te bouwen.

## Volgende stappen

Nu je weet hoe je **create excel workbook** en **write date to cell** met Aspose.Cells kunt doen, kun je verkennen:

* Meerdere rijen met era‑datums toevoegen in een lus.
* Conditionele opmaak toepassen op basis van datumreeksen.
* De werkmap exporteren naar PDF met `workbook.save("output.pdf", SaveFormat.PDF)`.

Deze uitbreidingen verdiepen je beheersing van **how to use aspose** voor bredere documentautomatiseringstaken.

---

*Je hebt geleerd hoe je programmatisch een Excel‑bestand genereert, een cultuurspecifieke datum parseert en deze opslaat in een werkbladcel—alles met één enkele, beknopte Java‑klasse.*

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Create an Excel Workbook using Aspose.Cells in Java: A Step‑By‑Step Guide](/cells/english/java/getting-started/create-excel-workbook-aspose-cells-java/)
- [How to create Excel workbook with Japanese era dates in Java](/cells/english/java/formatting/how-to-create-excel-workbook-with-japanese-era-dates-in-java/)
- [How to Create & Format Excel Cells Using Aspose.Cells for Java: A Step‑By‑Step Guide](/cells/english/java/formatting/aspose-cells-java-excel-automation-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}