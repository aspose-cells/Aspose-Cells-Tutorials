---
category: general
date: 2026-11-28
description: Konvertálja az xlsx-et pptx-re az Aspose.Cells használatával Java-ban.
  Tanulja meg, hogyan mentse el az Excelt PowerPointként, exportálja a diagramot PowerPointba,
  és tartsa a diagramokat szerkeszthetően.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert xlsx to pptx
- save excel as powerpoint
- export chart to powerpoint
- how to export excel to pptx
- save workbook as pptx
language: hu
lastmod: 2026-11-28
og_description: Konvertálja az xlsx fájlt pptx formátumba az Aspose.Cells használatával.
  Ez az útmutató bemutatja, hogyan menthet Excel-t PowerPointként, hogyan exportálhat
  diagramot PowerPointba, és hogyan tarthatja a diagramot szerkeszthető állapotban.
og_image_alt: Diagram illustrating the convert xlsx to pptx workflow in a Java IDE
og_title: Az xlsx átalakítása pptx formátumba az Aspose.Cells segítségével – lépésről‑lépésre
  Java útmutató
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
title: xlsx konvertálása pptx-re az Aspose.Cells segítségével – teljes Java útmutató
url: /hu/java/excel-import-export/convert-xlsx-to-pptx-with-aspose-cells-complete-java-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# xlsx konvertálása pptx formátumba Aspose.Cells használatával – teljes Java útmutató

Ha **xlsx‑t pptx‑re** kell konvertálni, miközben a szerkeszthető diagramok megmaradnak, ez az útmutató pontosan megmutatja, hogyan. Az Aspose.Cells for Java segítségével **Excel‑t PowerPoint‑ként menthet** egyetlen kódsorral, így a diagram és minden beágyazott OLE‑objektum teljesen szerkeszthető lesz PowerPointban.

Végigvezetünk a teljes folyamaton – a könyvtár projektbe való hozzáadásától, a munkafüzet betöltéséig, egészen a PPTX fájlba való exportálásig. A végére képes lesz **diagram exportálására PowerPointba**, miközben az eredeti interaktivitás megmarad.

## Amire szüksége lesz

- Java 17 vagy újabb (a kód Java 8‑tól felfelé is működik)  
- Maven vagy Gradle a függőségkezeléshez (opcionális, de ajánlott)  
- Egy Excel fájl (`.xlsx`), amely legalább egy diagramot vagy OLE‑objektumot tartalmaz  
- Aspose.Cells for Java licenc (az ingyenes értékelő verzió teszteléshez megfelelő)  

> **Pro tipp:** Ha CI szerveren szeretné futtatni, tárolja a licencfájlt biztonságos helyen, és töltse be programozottan, hogy elkerülje az értékelő vízjelek megjelenését.

## 1. lépés: Aspose.Cells hozzáadása a projekthez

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

A függőség hozzáadása elérhetővé teszi a `Workbook` és `SaveFormat` osztályokat, amelyek elengedhetetlenek a **xlsx‑t pptx‑re konvertálás** művelethez.

## 2. lépés: A diagramot tartalmazó Excel munkafüzet betöltése

```java
import com.aspose.cells.*;

public class EditableChartToPptx {
    public static void main(String[] args) throws Exception {
        // Load the .xlsx file that holds the chart and any embedded OLE objects
        Workbook workbook = new Workbook("YOUR_DIRECTORY/ChartWithOle.xlsx");
```

*Miért fontos:*  
A `Workbook` objektum a teljes Excel fájlt reprezentálja a memóriában. Ha a fájl diagramot tartalmaz, az Aspose.Cells a diagramot natív rajzobjektumként kezeli, amely később a PowerPoint diák alakzatához rendelhető.

## 3. lépés: (Opcionális) Mentési beállítások konfigurálása

A legtöbb esetben nincs szükség külön beállításokra – az Aspose.Cells automatikusan szerkeszthetővé teszi a diagramot. Ha a képek minőségét vagy a dia méretét szeretné szabályozni, használhatja a `PptxSaveOptions`‑t:

```java
        // Optional: fine‑tune the PPTX output
        PptxSaveOptions options = new PptxSaveOptions();
        options.setSlideSize(PptxSaveOptions.SlideSize.A4); // example: set slide size to A4
        // No need to set anything else for editability
```

Az opciók kihagyása tökéletesen működik egy egyszerű **munkafüzet mentése pptx‑ként** konverzióhoz.

## 4. lépés: A munkafüzet mentése PPTX fájlként

```java
        // Save the workbook as PowerPoint; charts and OLE objects stay editable
        workbook.save("YOUR_DIRECTORY/ChartEditable.pptx", SaveFormat.PPTX);
    }
}
```

*Magyarázat:*  
`SaveFormat.PPTX` azt mondja az Aspose.Cells‑nek, hogy PowerPoint prezentációt generáljon. A könyvtár belsőleg minden Excel munkalapot diává konvertál, és a diagramokat PowerPoint diagramobjektumokká térképezi, megőrizve azok szerkeszthetőségét. Ez a **hogyan exportáljunk Excel‑t PPTX‑be** lényege.

## 5. lépés: Az eredmény ellenőrzése

1. Nyissa meg a `ChartEditable.pptx` fájlt a Microsoft PowerPointban.  
2. Kattintson a diagramra – a natív PowerPoint diagram szerkesztő felületet (adat sorozatok, tengelyek stb.) kell látnia.  
3. Ha a munkafüzet beágyazott OLE‑objektumot tartalmazott (pl. egy másik Excel fájlt), kattintson rá duplán; a PowerPoint elindítja a beágyazott szerkesztőt.

Ha a diagram statikus képként jelenik meg, ellenőrizze, hogy a legújabb Aspose.Cells verziót használta-e, és hogy a forrás Excel fájl valóban diagramobjektumot, nem képet tartalmaz.

## Gyakori kérdések és speciális esetek

### Konvertálhatok-e egy munkafüzetet több munkalappal?

Igen. Minden munkalap külön diává válik. Ha egy munkalapon nincs diagram, az Aspose.Cells egy üres diát ad hozzá, amelyet később manuálisan vagy programozottan törölhet.

### Mi van a jelszóval védett munkafüzetekkel?

Töltse be a munkafüzetet jelszóval:

```java
LoadOptions loadOptions = new LoadOptions(LoadFormat.XLSX);
loadOptions.setPassword("mySecret");
Workbook protectedWb = new Workbook("Protected.xlsx", loadOptions);
```

Ezután mentse PPTX‑ként, ahogy korábban mutattuk. A jelszó **nem** befolyásolja a diagramok szerkeszthetőségét a létrejött PowerPoint fájlban.

### Szükségem van licencre nagy fájlokhoz?

Az értékelő verzió legfeljebb 5 MB‑os fájloknál működik. Production környezetben szerezzen be egy kereskedelmi licencet a méretkorlátok és a vízjelek eltávolításához.

### Hogyan őrizhetem meg az eredeti oszlopszélességeket PowerPointban?

Használja a `PptxSaveOptions.setPreserveColumnWidths(true)` metódust. Ez biztosítja, hogy a diára beágyazott adat táblázatok ugyanazt a vizuális elrendezést tartsák meg, mint az Excelben.

## Teljes működő példa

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

**Várt kimenet:** Egy `ChartEditable.pptx` nevű fájl jelenik meg a `YOUR_DIRECTORY` könyvtárban. A PowerPointban való megnyitáskor minden munkalap egy diaként látható, és minden diagram szerkeszthető PowerPoint diagramobjektumként jelenik meg.

## Következtetés

Most már tudja, hogyan **konvertálhat xlsx‑t pptx‑re** az Aspose.Cells for Java segítségével, miközben a diagramok és OLE‑objektumok teljesen szerkeszthetőek maradnak. Ez a megközelítés a legmegbízhatóbb módja annak, hogy **Excel‑t PowerPointként mentse**, és választ ad a gyakori kérdésre is, **hogyan exportáljunk Excel‑t PPTX‑be**.

Ezután fedezze fel a kapcsolódó témákat, például a **diagram exportálását PowerPointba** egyedi témákkal, vagy automatizálja több munkafüzet tömeges konvertálását ugyanazzal a mintával. Kísérletezzen a `PptxSaveOptions`‑szal a dia méretének, a képminőségnek és az elrendezésnek a finomhangolásához, és egy production‑kész csővezeték áll majd rendelkezésére az Excel‑ről PowerPoint‑ra történő átalakításhoz.

## Mit érdemes még megtanulni?

Az alábbi útmutatók szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás teljes működő kódrészleteket tartalmaz lépésről‑lépésre magyarázatokkal, hogy segítsen elsajátítani további API‑funkciókat és alternatív megvalósítási megközelítéseket saját projektjeiben.

- [Hogyan mentsünk PPTX‑t Excelből – Teljes útmutató az Excel munkalap PowerPointba exportálásához](/cells/english/java/integration-interoperability/how-to-save-pptx-from-excel-complete-guide-to-export-excel-s/)
- [Hogyan konvertáljunk Excel‑t PowerPointba az Aspose.Cells for Java segítségével](/cells/english/java/integration-interoperability/how-to-convert-excel-to-powerpoint-with-aspose-cells-for-jav/)
- [Hogyan exportáljunk Excel munkalapot PowerPointba Aspose.Cells használatával Java-ban](/cells/english/java/excel-import-export/how-to-export-excel-sheet-to-powerpoint-with-aspose-cells-in/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}