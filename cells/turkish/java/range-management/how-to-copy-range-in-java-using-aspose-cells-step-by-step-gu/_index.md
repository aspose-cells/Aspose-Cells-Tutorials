---
category: general
date: 2026-12-28
description: Java'da Aspose.Cells ile aralığı nasıl kopyalarsınız. Seçili hücreleri
  dışa aktarmayı, Excel hücrelerini kopyalamayı ve çalışma kitapları arasında çalışma
  sayfası verilerini çoğaltmayı öğrenin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy range
- export selected cells
- copy excel cells
- copy range between workbooks
- duplicate worksheet data
language: tr
lastmod: 2026-12-28
og_description: Java'da Aspose.Cells ile aralığı nasıl kopyalarsınız. Bu kılavuz,
  seçili hücreleri nasıl dışa aktaracağınızı, Excel hücrelerini nasıl kopyalayacağınızı
  ve çalışma sayfası verilerini çalışma kitapları arasında nasıl çoğaltacağınızı gösterir.
og_image_alt: Screenshot of Java code that copies a range of cells between Excel workbooks
og_title: Java’da aralığı nasıl kopyalarız – tam Aspose.Cells öğreticisi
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
title: Java'da Aspose.Cells kullanarak aralık kopyalama – adım adım rehber
url: /tr/java/range-management/how-to-copy-range-in-java-using-aspose-cells-step-by-step-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java'da Aspose.Cells kullanarak aralık nasıl kopyalanır – adım adım kılavuz

Eğer bir Java uygulamasında **how to copy range** yapmanız gerekiyorsa, bu öğretici hazır‑çalıştır bir çözüm sunar. Bir çalışma kitabından seçili hücreleri dışa aktarmayı, excel hücrelerini başka bir dosyaya kopyalamayı ve formüller ile biçimlendirmeyi bozulmadan korumayı göreceksiniz.

Örnek, en yeni kararlı sürüm olan Aspose.Cells for Java 23.12 ile çalışır. Ek bir üçüncü‑taraf kütüphaneye ihtiyaç yoktur ve kod, herhangi bir Java 11+ çalışma ortamında çalışır.

## Önkoşullar

Başlamadan önce şunların yüklü olduğundan emin olun:

* Java 11 veya daha yeni bir sürüm.
* Maven 3.6+ (veya bağımlılıkları yönetebilen başka bir yapı aracı).
* IntelliJ IDEA veya Eclipse gibi bir IDE – Java kodunu derleyebilen herhangi bir editör yeterlidir.

`pom.xml` dosyanıza Aspose.Cells bağımlılığını ekleyin:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.12</version>
    <classifier>jdk17</classifier> <!-- use jdk11 if you run on Java 11 -->
</dependency>
```

> **Pro tip:** Gradle tercih ediyorsanız eşdeğer satır `implementation "com.aspose:aspose-cells:23.12"` şeklindedir.

## Java'da aralık nasıl kopyalanır (temel adımlar)

İşlem üç mantıksal aşamadan oluşur:

1. Kaynak çalışma kitabını yükleyin.
2. İstenen aralığı tanımlayın ve kopyalayın.
3. Hedef çalışma kitabını kaydedin.

Her aşama kendi metodunda paketlenmiştir, böylece daha büyük projelerde mantığı yeniden kullanabilirsiniz.

### Adım 1: Kaynak çalışma kitabını yükleyin

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    private static Workbook loadSource(String path) throws Exception {
        // Loads the source Excel file from the given file system location.
        return new Workbook(path);
    }
}
```

*Why this matters*: Çalışma kitabını yüklemek, tüm çalışma sayfaları, stiller ve formüllerin bellek içi bir temsilini oluşturur. Aspose.Cells dosyayı bir kez ayrıştırır, bu sayede sonraki işlemler hızlı gerçekleşir.

### Adım 2: Dışa aktarmak istediğiniz aralığı tanımlayın

```java
private static Range getSourceRange(Workbook source, String address) {
    // Access the first worksheet (index 0) – adjust if you need a different sheet.
    Worksheet sheet = source.getWorksheets().get(0);
    // Create a Range object that covers the address you specify.
    return sheet.getCells().createRange(address);
}
```

Herhangi bir A1‑stili adresi verebilirsiniz; örneğin `"A1:G20"` veya `"B2:D5"`. Metod, **copy excel cells** içeren formüller, birleştirilmiş bölgeler veya pivot tabloları koruyarak çalışır ve temel veri yapılarını korur.

### Adım 3: Aralığı yeni bir çalışma kitabına kopyalayın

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

`copyRange` metodu, hücre değerleri, formüller, biçimlendirme ve yorumlar dahil **duplicate worksheet data** öğelerini kopyalar. Kaynak aralık bir pivot tablo içeriyorsa, pivot önbelleği de aktarılır; böylece hedef çalışma kitabı doğru şekilde yeniden hesaplanabilir.

### Adım 4: Hedef çalışma kitabını kaydedin

```java
private static void saveDestination(Workbook dest, String outPath) throws Exception {
    // Saves the workbook in XLSX format. You can change the format by using a different extension.
    dest.save(outPath);
}
```

### Tam çalışan örnek

Parçaları bir araya getirdiğinizde, **copy range between workbooks** işlemini gösteren özlü bir program elde edersiniz:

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

**Beklenen çıktı**

Program çalıştırıldığında şu satırları yazdırır:

```
Range copied successfully to YOUR_DIRECTORY/copied.xlsx
```

`copied.xlsx` dosyası artık **Copy** adlı bir çalışma sayfası içerir ve `source.xlsx` dosyasındaki orijinal `"A1:G20"` bloğunda bulunan veri, biçimlendirme ve formüllerle aynı içeriğe sahiptir.

## Yaygın varyasyonlar ve kenar durumlarıyla başa çıkma

### Birleştirilmiş hücrelerin kopyalanması

Birleştirilmiş hücreler aralık meta verisinin bir parçasıdır. `copyRange` çağrısı otomatik olarak birleştirme bilgilerini yeniden oluşturur. Daha sonra bunları birleştirmeyi kaldırmanız gerekirse, ilgili alanda `destSheet.getCells().unmerge()` metodunu çağırın.

### Koşullu biçimlendirmeyi koruma

Kaynak aralığa eklenmiş koşullu biçimlendirme kuralları kopyalama işlemiyle birlikte taşınır. Ek bir kod yazmanıza gerek yoktur, ancak dış aralıklara başvuran kuralların kopyadan sonra ayarlanması gerekebilir.

### Büyük dosyalarla çalışma

100 MB'den büyük çalışma kitaplarından aralık kopyalarken **memory‑optimized loading** özelliğini etkinleştirmeyi düşünün:

```java
LoadOptions opts = new LoadOptions(LoadOptions.XLSX);
opts.setMemorySetting(LoadOptions.MemorySetting.MEMORY_PREFERENCE);
Workbook largeWorkbook = new Workbook("bigfile.xlsx", opts);
```

### Farklı dosya formatları arasında kopyalama

Aspose.Cells, XLS, XLSX, CSV ve ODS formatlarını destekler. Aynı kod çalışır; sadece `save` çağrısındaki dosya uzantılarını değiştirin. CSV çıktısı için `dest.save("out.csv", SaveFormat.CSV);` kullanın.

## Sıkça sorulan sorular

**S: Birden fazla çalışma sayfasını kapsayan bir aralığı kopyalayabilir miyim?**  
C: `copyRange` aynı anda yalnızca tek bir çalışma sayfasında çalışır. Sayfalar arasında kopyalama yapmak için işlemi her sayfa için tekrarlayın ve hedef adresi ona göre ayarlayın.

**S: Hedef çalışma kitabı zaten veri içeriyorsa ne olur?**  
C: `copyRange` metodu hedef alandaki mevcut hücreleri üzerine yazar. Mevcut verileri korumanız gerekiyorsa, doldurulmuş hücrelerle kesişmeyen bir hedef adres seçin.

**S: Bu yöntem, kopyalanan hücrelere bağlı grafik nesnelerini korur mu?**  
C: Grafikler `copyRange` ile kopyalanmaz. Grafikleri çoğaltmak için tüm çalışma sayfasını (`sourceWorksheet.copy(destinationWorksheet)`) kopyalamanız veya grafiği programatik olarak yeniden oluşturmanız gerekir.

## Özet

Artık **how to copy range** işlemini Java’da Aspose.Cells ile nasıl yapacağınızı, **export selected cells** nasıl dışa aktaracağınızı, formüller ve biçimlendirmeyi koruyarak **copy excel cells** nasıl gerçekleştireceğinizi ve çalışma kitapları arasında **duplicate worksheet data** nasıl çoğaltacağınızı biliyorsunuz. Tam, çalıştırılabilir örnek herhangi bir Java projesine eklenebilir.

## Sonraki adımlar

* `sourceWorksheet.copy(destinationWorksheet)` kullanarak **copy range between workbooks** ile tüm sayfaları kopyalamayı keşfedin.
* `SaveFormat.CSV` veya `SaveFormat.PDF` ile kopyalanan aralığı CSV ya da PDF olarak dışa aktarmayı deneyin.
* Bu mantığı, bir Excel dosyasını yükleyip filtrelenmiş bir çalışma kitabı döndüren bir web servisine entegre edin.

Farklı aralık adresleri, çalışma kitabı formatları ve hata‑işleme stratejileriyle denemeler yapmaktan çekinmeyin. Burada ele alınmayan bir senaryoyla karşılaşırsanız, Aspose.Cells API referansı gelişmiş kopyalama seçenekleri için ayrıntılı rehberlik sunar. İyi kodlamalar!

## Bir sonraki öğrenmeniz gerekenler

Aşağıdaki öğreticiler, bu kılavuzda gösterilen tekniklere dayanarak yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini ustalaşmanız ve projelerinizde alternatif uygulama yaklaşımlarını keşfetmeniz için adım adım açıklamalı tam çalışan kod örnekleri içerir.

- [Java'da Excel çalışma kitapları arasında hücreleri nasıl kopyalanır](/cells/english/java/workbook-operations/how-to-copy-cells-between-excel-workbooks-in-java/)
- [Yeni bir çalışma sayfası oluşturma ve Aspose.Cells ile Excel aralığını kopyalama](/cells/english/java/range-management/create-new-worksheet-and-copy-excel-range-with-aspose-cells/)
- [Java'da Aspose.Cells ile Excel aralığını resim olarak nasıl dışa aktarılır](/cells/english/java/images-shapes/how-to-export-excel-range-as-image-in-java-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}