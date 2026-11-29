---
category: general
date: 2026-11-28
description: Konvertera xlsx till pptx med Aspose.Cells i Java. Lär dig hur du sparar
  Excel som PowerPoint, exporterar diagram till PowerPoint och behåller diagrammen
  redigerbara.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert xlsx to pptx
- save excel as powerpoint
- export chart to powerpoint
- how to export excel to pptx
- save workbook as pptx
language: sv
lastmod: 2026-11-28
og_description: Konvertera xlsx till pptx med Aspose.Cells. Den här guiden visar hur
  du sparar Excel som PowerPoint, exporterar diagram till PowerPoint och behåller
  diagrammet redigerbart.
og_image_alt: Diagram illustrating the convert xlsx to pptx workflow in a Java IDE
og_title: Konvertera xlsx till pptx med Aspose.Cells – steg‑för‑steg Java‑handledning
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Convert xlsx to pptx using Aspose.Cells in Java. Learn how to save
    Excel as PowerPoint, export chart to PowerPoint, and keep charts editable.
  headline: Convert xlsx to pptx with Aspose.Cells – complete Java guide
  type: TechArticle
- description: Convert xlsx to pptx using Aspose.Cells in Java. Learn how to save
    Excel as PowerPoint, export chart to PowerPoint, and keep charts editable.
  name: Convert xlsx to pptx with Aspose.Cells – complete Java guide
  steps:
  - name: Maven
    text: '```xml <dependency> <groupId>com.aspose</groupId> <artifactId>aspose-cells</artifactId>
      <version>24.9</version> <!-- Use the latest stable version --> </dependency>
      ```'
  - name: Gradle
    text: '```groovy implementation ''com.aspose:aspose-cells:24.9'' ```'
  - name: Can I convert a workbook with multiple worksheets?
    text: Yes. Each worksheet becomes a separate slide. If a sheet has no chart, Aspose.Cells
      adds a blank slide, which you can later delete manually or programmatically.
  - name: What about password‑protected workbooks?
    text: 'Load the workbook with a password:'
  - name: Do I need a license for large files?
    text: The evaluation version works for files up to 5 MB. For production workloads,
      obtain a commercial license to remove size limits and watermarks.
  - name: How to keep original column widths in PowerPoint?
    text: Use `PptxSaveOptions.setPreserveColumnWidths(true)`. This ensures that any
      data tables embedded in the slide keep the same visual layout as in Excel.
  type: HowTo
tags:
- Aspose.Cells
- Java
- Excel‑to‑PowerPoint
- chart export
title: Konvertera xlsx till pptx med Aspose.Cells – komplett Java‑guide
url: /sv/java/excel-import-export/convert-xlsx-to-pptx-with-aspose-cells-complete-java-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Konvertera xlsx till pptx med Aspose.Cells – komplett Java‑guide

Om du behöver **convert xlsx to pptx** samtidigt som du bevarar redigerbara diagram, visar den här handledningen exakt hur du gör. Med Aspose.Cells för Java kan du **save Excel as PowerPoint** i en enda kodrad, vilket gör diagrammet och eventuella inbäddade OLE‑objekt fullt redigerbara i PowerPoint.

Vi går igenom hela processen—från att lägga till biblioteket i ditt projekt, ladda arbetsboken och slutligen exportera den som en PPTX‑fil. I slutet kommer du att kunna **export chart to PowerPoint** och behålla den ursprungliga interaktiviteten intakt.

## Vad du behöver

- Java 17 eller senare (koden fungerar även med Java 8+)  
- Maven eller Gradle för beroendehantering (valfritt men rekommenderas)  
- En Excel‑fil (`.xlsx`) som innehåller minst ett diagram eller OLE‑objekt  
- En Aspose.Cells för Java‑licens (den kostnadsfria utvärderingen fungerar för testning)  

> **Pro tip:** Om du planerar att köra detta på en CI‑server, lagra licensfilen på en säker plats och läs in den programatiskt för att undvika utvärderingsvattenmärken.

## Steg 1: Lägg till Aspose.Cells i ditt projekt

### Maven

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest stable version -->
</dependency>
```

### Gradle

```groovy
implementation 'com.aspose:aspose-cells:24.9'
```

Att lägga till beroendet gör klasserna `Workbook` och `SaveFormat` tillgängliga, vilka är nödvändiga för **convert xlsx to pptx**‑operationen.

## Steg 2: Ladda Excel‑arbetsboken som innehåller diagrammet

```java
import com.aspose.cells.*;

public class EditableChartToPptx {
    public static void main(String[] args) throws Exception {
        // Load the .xlsx file that holds the chart and any embedded OLE objects
        Workbook workbook = new Workbook("YOUR_DIRECTORY/ChartWithOle.xlsx");
```

*Varför detta är viktigt:*  
`Workbook`‑objektet representerar hela Excel‑filen i minnet. När filen innehåller ett diagram behandlar Aspose.Cells diagrammet som ett inbyggt ritobjekt, som senare kan mappas till PowerPoints bildform.

## Steg 3: (Valfritt) Konfigurera sparalternativ

För de flesta scenarier behövs inga speciella alternativ—Aspose.Cells behåller automatiskt diagrammet redigerbart. Om du vill kontrollera bildkvalitet eller bildstorlek kan du använda `PptxSaveOptions`:

```java
        // Optional: fine‑tune the PPTX output
        PptxSaveOptions options = new PptxSaveOptions();
        options.setSlideSize(PptxSaveOptions.SlideSize.A4); // example: set slide size to A4
        // No need to set anything else for editability
```

Att utelämna alternativen fungerar utmärkt för en enkel **save workbook as pptx**‑konvertering.

## Steg 4: Spara arbetsboken som en PPTX‑fil

```java
        // Save the workbook as PowerPoint; charts and OLE objects stay editable
        workbook.save("YOUR_DIRECTORY/ChartEditable.pptx", SaveFormat.PPTX);
    }
}
```

*Förklaring:*  
`SaveFormat.PPTX` instruerar Aspose.Cells att generera en PowerPoint‑presentation. Internt konverterar biblioteket varje Excel‑arbetsblad till en bild och mappar diagram till PowerPoint‑diagramobjekt, vilket bevarar deras redigerbarhet. Detta är kärnan i **how to export excel to pptx**.

## Steg 5: Verifiera resultatet

1. Öppna `ChartEditable.pptx` i Microsoft PowerPoint.  
2. Klicka på diagrammet – du bör se den inbyggda PowerPoint‑diagramredigerings‑UI:n (dataserier, axlar osv.).  
3. Om arbetsboken innehöll ett inbäddat OLE‑objekt (t.ex. en annan Excel‑fil), dubbelklicka på det; PowerPoint startar den inbäddade editorn.

Om diagrammet visas som en statisk bild, dubbelkolla att du använde den senaste Aspose.Cells‑versionen och att käll‑Excel‑filen faktiskt innehåller ett diagramobjekt, inte en bild.

## Vanliga frågor och edge‑cases

### Kan jag konvertera en arbetsbok med flera arbetsblad?
Ja. Varje arbetsblad blir en separat bild. Om ett blad saknar diagram lägger Aspose.Cells till en tom bild, som du senare kan ta bort manuellt eller programatiskt.

### Vad händer med lösenordsskyddade arbetsböcker?
Läs in arbetsboken med ett lösenord:

```java
LoadOptions loadOptions = new LoadOptions(LoadFormat.XLSX);
loadOptions.setPassword("mySecret");
Workbook protectedWb = new Workbook("Protected.xlsx", loadOptions);
```

Spara sedan som PPTX som visat tidigare. Lösenordet påverkar **inte** redigerbarheten för diagram i den resulterande PowerPoint‑filen.

### Behöver jag en licens för stora filer?
Utvärderingsversionen fungerar för filer upp till 5 MB. För produktionsmiljöer, skaffa en kommersiell licens för att ta bort storleksgränser och vattenmärken.

### Hur behåller jag ursprungliga kolumnbredder i PowerPoint?
Använd `PptxSaveOptions.setPreserveColumnWidths(true)`. Detta säkerställer att eventuella datatabeller inbäddade i bilden behåller samma visuella layout som i Excel.

## Fullt fungerande exempel

```java
import com.aspose.cells.*;

public class EditableChartToPptx {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook that contains the chart and any OLE objects
        Workbook workbook = new Workbook("YOUR_DIRECTORY/ChartWithOle.xlsx");

        // 2️⃣ (Optional) Set PPTX-specific options – not required for editability
        PptxSaveOptions options = new PptxSaveOptions();
        options.setPreserveColumnWidths(true); // keep table layout if needed

        // 3️⃣ Save the workbook as a PowerPoint presentation
        workbook.save("YOUR_DIRECTORY/ChartEditable.pptx", SaveFormat.PPTX);
        // The resulting PPTX keeps the chart fully editable
    }
}
```

**Förväntat resultat:** En fil med namnet `ChartEditable.pptx` visas i `YOUR_DIRECTORY`. När du öppnar den i PowerPoint visas varje arbetsblad som en bild, med eventuella diagram renderade som ett redigerbart PowerPoint‑diagramobjekt.

## Slutsats

Du vet nu hur du **convert xlsx to pptx** med Aspose.Cells för Java, och behåller diagram och OLE‑objekt fullt redigerbara. Detta tillvägagångssätt är det mest pålitliga sättet att **save Excel as PowerPoint**, och det svarar också på den vanliga frågan **how to export excel to pptx**.  

Nästa steg är att utforska relaterade ämnen såsom **export chart to PowerPoint** med anpassade teman, eller automatisera masskonverteringar av flera arbetsböcker med samma mönster. Experimentera med `PptxSaveOptions` för att finjustera bildstorlek, bildkvalitet och layout, så får du en produktionsklar pipeline för Excel‑till‑PowerPoint‑transformeringar.

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig behärska ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur man sparar PPTX från Excel – Komplett guide för att exportera Excel‑blad till PowerPoint](/cells/english/java/integration-interoperability/how-to-save-pptx-from-excel-complete-guide-to-export-excel-s/)
- [Hur man konverterar Excel till PowerPoint med Aspose.Cells för Java](/cells/english/java/integration-interoperability/how-to-convert-excel-to-powerpoint-with-aspose-cells-for-jav/)
- [Hur man exporterar Excel‑blad till PowerPoint med Aspose.Cells i Java](/cells/english/java/excel-import-export/how-to-export-excel-sheet-to-powerpoint-with-aspose-cells-in/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}