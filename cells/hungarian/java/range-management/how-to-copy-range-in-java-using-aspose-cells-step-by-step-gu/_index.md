---
category: general
date: 2026-12-28
description: Hogyan másoljunk tartományt Java-ban az Aspose.Cells segítségével. Tanulja
  meg, hogyan exportáljon kiválasztott cellákat, másolja az Excel cellákat, és duplikálja
  a munkalap adatokat a munkafüzetek között.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy range
- export selected cells
- copy excel cells
- copy range between workbooks
- duplicate worksheet data
language: hu
lastmod: 2026-12-28
og_description: Hogyan másolhatunk tartományt Java-ban az Aspose.Cells segítségével.
  Ez az útmutató megmutatja, hogyan exportálhatja a kiválasztott cellákat, másolhatja
  az Excel cellákat, és duplikálhatja a munkalap adatokat a munkafüzetek között.
og_image_alt: Screenshot of Java code that copies a range of cells between Excel workbooks
og_title: Hogyan másoljunk tartományt Java-ban – teljes Aspose.Cells útmutató
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  headline: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  name: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  steps:
  - name: Load the source workbook
    text: '```java import com.aspose.cells.*;'
  - name: Define the range you want to export selected cells
    text: '```java private static Range getSourceRange(Workbook source, String address)
      { // Access the first worksheet (index 0) – adjust if you need a different sheet.
      Worksheet sheet = source.getWorksheets().get(0); // Create a Range object that
      covers the address you specify. return sheet.getCells().create'
  - name: Copy the range to a new workbook
    text: '```java private static Workbook copyRangeToNewWorkbook(Range sourceRange)
      throws Exception { // Create an empty workbook that will receive the copied
      data. Workbook dest = new Workbook(); // Add a new worksheet named "Copy". The
      default sheet can be removed if you prefer. Worksheet destSheet = dest.'
  - name: Save the destination workbook
    text: '```java private static void saveDestination(Workbook dest, String outPath)
      throws Exception { // Saves the workbook in XLSX format. You can change the
      format by using a different extension. dest.save(outPath); } ```'
  - name: Full working example
    text: 'Putting the pieces together yields a concise program that demonstrates
      **copy range between workbooks**:'
  - name: Copying merged cells
    text: Merged cells are part of the range metadata. The `copyRange` call automatically
      reproduces the merge information. If you later need to unmerge them, call `destSheet.getCells().unmerge()`
      on the relevant area.
  - name: Preserving conditional formatting
    text: Conditional formatting rules attached to the source range travel with the
      copy operation. No extra code is required, but be aware that rules referencing
      external ranges may need adjustment after the copy.
  - name: Working with large files
    text: 'When copying ranges from workbooks larger than 100 MB, consider enabling
      **memory‑optimized loading**:'
  - name: Copying between different file formats
    text: Aspose.Cells supports XLS, XLSX, CSV, and ODS. The same code works; just
      change the file extensions in the `save` call. For CSV output, use `dest.save("out.csv",
      SaveFormat.CSV);`.
  type: HowTo
- questions:
  - answer: '`copyRange` works on a single worksheet at a time. To copy across sheets,
      repeat the process for each sheet and adjust the destination address accordingly.'
    question: Can I copy a range that spans multiple worksheets?
  - answer: The `copyRange` method overwrites any existing cells in the target area.
      If you need to preserve existing data, choose a destination address that does
      not intersect with populated cells.
    question: What if the destination workbook already contains data?
  - answer: 'Charts are not copied by `copyRange`. To duplicate charts, you must copy
      the entire worksheet (`sourceWorksheet.copy(destinationWorksheet)`) or recreate
      the chart programmatically. ## Recap You now know **how to copy range** in Java
      with Aspose.Cells, how to **export selected cells**, how to **copy '
    question: Does this approach keep chart objects linked to the copied cells?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
title: Hogyan másoljunk tartományt Java-ban az Aspose.Cells használatával – lépésről‑lépésre
  útmutató
url: /hu/java/range-management/how-to-copy-range-in-java-using-aspose-cells-step-by-step-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan másolhatunk tartományt Java-ban az Aspose.Cells használatával – lépésről‑lépésre útmutató

Ha **hogyan másolhatunk tartományt** egy Java‑alkalmazásban, ez a bemutató egy azonnal futtatható megoldást nyújt. Megmutatjuk, hogyan exportálhatja a kiválasztott cellákat egy munkafüzetből, hogyan másolhatja az Excel‑cellákat egy másik fájlba, miközben a képletek és a formázás változatlan marad.

A példa az Aspose.Cells for Java 23.12‑vel működik, a legújabb stabil kiadással. Nem szükséges további harmadik‑fél könyvtár, a kód bármely Java 11+ környezetben futtatható.

## Előfeltételek

Mielőtt elkezdené, ellenőrizze, hogy rendelkezik‑e a következőkkel:

* Java 11 vagy újabb telepítve.
* Maven 3.6+ (vagy más build‑eszköz) a függőségek kezeléséhez.
* Egy IDE, például IntelliJ IDEA vagy Eclipse – bármely szerkesztő, amely képes Java‑kódot fordítani, megfelelő.

Adja hozzá az Aspose.Cells függőséget a `pom.xml` fájlhoz:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.12</version>
    <classifier>jdk17</classifier> <!-- use jdk11 if you run on Java 11 -->
</dependency>
```

> **Pro tipp:** Ha Gradlet részesít előnyben, az ekvivalens bejegyzés: `implementation "com.aspose:aspose-cells:23.12"`.

## Hogyan másolhatunk tartományt Java-ban (alaplépések)

A folyamat három logikai fázisból áll:

1. Töltse be a forrás munkafüzetet.
2. Határozza meg és másolja a kívánt tartományt.
3. Mentse a cél munkafüzetet.

Minden fázist saját metódusba csomagoltunk, így nagyobb projektekben újra felhasználható a logika.

### 1. lépés: A forrás munkafüzet betöltése

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    private static Workbook loadSource(String path) throws Exception {
        // Loads the source Excel file from the given file system location.
        return new Workbook(path);
    }
}
```

*Miért fontos*: A munkafüzet betöltése egy memóriában létező reprezentációt hoz létre az összes munkalapról, stílusról és képletről. Az Aspose.Cells egyszer elemzi a fájlt, így a későbbi műveletek gyorsak.

### 2. lépés: Határozza meg a tartományt, amelyet ki szeretne exportálni a kiválasztott cellákból

```java
private static Range getSourceRange(Workbook source, String address) {
    // Access the first worksheet (index 0) – adjust if you need a different sheet.
    Worksheet sheet = source.getWorksheets().get(0);
    // Create a Range object that covers the address you specify.
    return sheet.getCells().createRange(address);
}
```

Bármilyen A1‑stílusú címet megadhat, például `"A1:G20"` vagy `"B2:D5"`. A metódus **copy excel cells** esetén is működik, amelyek képleteket, egyesített területeket vagy pivot‑táblákat tartalmaznak, megőrizve a mögöttes adatstruktúrákat.

### 3. lépés: Másolja a tartományt egy új munkafüzetbe

```java
private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
    // Create an empty workbook that will receive the copied data.
    Workbook dest = new Workbook();
    // Add a new worksheet named "Copy". The default sheet can be removed if you prefer.
    Worksheet destSheet = dest.getWorksheets().add("Copy");
    // Perform the actual copy. The destination address "A1" marks the top‑left corner.
    destSheet.getCells().copyRange(sourceRange, "A1");
    return dest;
}
```

A `copyRange` metódus **duplicate worksheet data** másol, beleértve a cellaértékeket, képleteket, formázást és megjegyzéseket. Ha a forrás tartomány pivot‑táblát tartalmaz, a pivot‑gyorsítótár is átkerül, így a cél munkafüzet helyesen újraszámolhat.

### 4. lépés: Mentse a cél munkafüzetet

```java
private static void saveDestination(Workbook dest, String outPath) throws Exception {
    // Saves the workbook in XLSX format. You can change the format by using a different extension.
    dest.save(outPath);
}
```

### Teljes működő példa

Az egyes részek összerakásával egy tömör program jön létre, amely bemutatja a **copy range between workbooks** műveletet:

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    public static void main(String[] args) throws Exception {
        // Adjust these paths to match your environment.
        String sourcePath = "YOUR_DIRECTORY/source.xlsx";
        String destinationPath = "YOUR_DIRECTORY/copied.xlsx";

        // 1. Load the source workbook.
        Workbook sourceWorkbook = loadSource(sourcePath);

        // 2. Define the range you want to copy (including any pivot tables).
        Range sourceRange = getSourceRange(sourceWorkbook, "A1:G20");

        // 3. Copy the range into a new workbook.
        Workbook destinationWorkbook = copyRangeToNewWorkbook(sourceRange);

        // 4. Save the result.
        saveDestination(destinationWorkbook, destinationPath);

        System.out.println("Range copied successfully to " + destinationPath);
    }

    private static Workbook loadSource(String path) throws Exception {
        return new Workbook(path);
    }

    private static Range getSourceRange(Workbook source, String address) {
        Worksheet sheet = source.getWorksheets().get(0);
        return sheet.getCells().createRange(address);
    }

    private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
        Workbook dest = new Workbook();
        Worksheet destSheet = dest.getWorksheets().add("Copy");
        destSheet.getCells().copyRange(sourceRange, "A1");
        return dest;
    }

    private static void saveDestination(Workbook dest, String outPath) throws Exception {
        dest.save(outPath);
    }
}
```

**Várható kimenet**

A program futtatása a következőt írja ki:

```
Range copied successfully to YOUR_DIRECTORY/copied.xlsx
```

A `copied.xlsx` fájl most egy **Copy** nevű munkalapot tartalmaz, amely pontosan ugyanazt az adatot, formázást és képleteket hordozza, mint az eredeti `"A1:G20"` blokk a `source.xlsx`‑ben.

## Gyakori változatok és szélhelyzetek kezelése

### Egyesített cellák másolása

Az egyesített cellák a tartomány metaadatai részei. A `copyRange` hívás automatikusan reprodukálja az egyesítési információkat. Ha később szét kell választani őket, hívja a `destSheet.getCells().unmerge()` metódust a megfelelő területen.

### Feltételes formázás megőrzése

A forrás tartományhoz csatolt feltételes formázási szabályok a másolás művelettel együtt kerülnek át. Nem szükséges extra kód, de vegye figyelembe, hogy a külső tartományokra hivatkozó szabályok esetleg módosítást igényelnek a másolás után.

### Nagy fájlok kezelése

Ha 100 MB‑nál nagyobb munkafüzetekből másol tartományokat, fontolja meg a **memóriaoptimalizált betöltés** engedélyezését:

```java
LoadOptions opts = new LoadOptions(LoadOptions.XLSX);
opts.setMemorySetting(LoadOptions.MemorySetting.MEMORY_PREFERENCE);
Workbook largeWorkbook = new Workbook("bigfile.xlsx", opts);
```

### Másolás különböző fájlformátumok között

Az Aspose.Cells támogatja az XLS, XLSX, CSV és ODS formátumokat. Ugyanez a kód működik; csak módosítsa a fájlkiterjesztéseket a `save` hívásban. CSV kimenethez használja a `dest.save("out.csv", SaveFormat.CSV);` kifejezést.

## Gyakran ismételt kérdések

**K: Másolhatok‑e egy olyan tartományt, amely több munkalapot is érint?**  
V: A `copyRange` egyszerre csak egy munkalapon működik. Több lapra való másoláshoz ismételje meg a folyamatot minden egyes munkalapra, és a cél címet ennek megfelelően állítsa be.

**K: Mi van, ha a cél munkafüzet már tartalmaz adatokat?**  
V: A `copyRange` metódus felülírja a célterületen lévő meglévő cellákat. Ha meg szeretné őrizni a meglévő adatokat, válasszon olyan célcímet, amely nem metszi a már feltöltött cellákat.

**K: A diagramobjektumok is megmaradnak‑e a másolt cellákhoz kapcsolódva?**  
V: A diagramok nem másolódnak a `copyRange` segítségével. Diagramok duplikálásához a teljes munkalapot kell másolni (`sourceWorksheet.copy(destinationWorksheet)`) vagy programozottan újra kell hozni a diagramot.

## Összefoglalás

Most már tudja, **hogyan másolhatunk tartományt** Java‑ban az Aspose.Cells‑szel, hogyan **exportálhatja a kiválasztott cellákat**, hogyan **copy excel cells** megőrizve a képleteket és a formázást, valamint hogyan **duplicate worksheet data** más munkafüzetek között. A teljes, futtatható példát bármely Java projektbe be lehet illeszteni.

## Következő lépések

* Fedezze fel a **copy range between workbooks** lehetőséget teljes lapok másolásához a `sourceWorksheet.copy(destinationWorksheet)` metódussal.
* Próbálja ki a másolt tartomány CSV vagy PDF formátumba exportálását a `SaveFormat.CSV` vagy `SaveFormat.PDF` használatával.
* Integrálja ezt a logikát egy webszolgáltatásba, amely fogad egy feltöltött Excel‑fájlt, és visszaad egy szűrt munkafüzetet.

Kísérletezzen bátran különböző tartománycímekkel, munkafüzetformátumokkal és hibakezelési stratégiákkal. Ha olyan helyzettel találkozik, amely itt nincs lefedve, az Aspose.Cells API‑referencia részletes útmutatást nyújt a fejlett másolási lehetőségekhez. Boldog kódolást!

## Mit érdemes legközelebb megtanulni?

Az alábbi oktatóanyagok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás teljes, működő kódrészleteket tartalmaz lépésről‑lépésre magyarázatokkal, hogy segítsen elsajátítani további API‑funkciókat és alternatív megvalósítási megközelítéseket saját projektjeiben.

- [How to copy cells between Excel workbooks in Java](/cells/english/java/workbook-operations/how-to-copy-cells-between-excel-workbooks-in-java/)
- [Create new worksheet and copy Excel range with Aspose.Cells](/cells/english/java/range-management/create-new-worksheet-and-copy-excel-range-with-aspose-cells/)
- [How to export Excel range as image in Java with Aspose.Cells](/cells/english/java/images-shapes/how-to-export-excel-range-as-image-in-java-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}