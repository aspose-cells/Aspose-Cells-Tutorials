---
category: general
date: 2027-01-01
description: Aspose.Cells kullanarak Java’da özet tabloları nasıl kopyalanır. Özet
  tabloları çoğaltmayı, özet tablo aralığını tanımlamayı ve çalışma kitapları arasında
  aralığı kopyalamayı öğrenin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy pivot
- duplicate pivot table
- duplicate excel pivot
- define pivot table range
- copy range between workbooks
language: tr
lastmod: 2027-01-01
og_description: Java'da Aspose.Cells ile pivot tabloları nasıl kopyalanır. Bu kılavuz,
  pivot tabloları nasıl çoğaltacağınızı, pivot tablo aralığını nasıl tanımlayacağınızı
  ve çalışma kitapları arasında aralığı nasıl kopyalayacağınızı gösterir.
og_image_alt: Screenshot showing how to copy pivot tables between Excel workbooks
  in Java
og_title: Java'da Excel çalışma kitapları arasında pivot tabloları nasıl kopyalanır
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  headline: How to copy pivot tables between Excel workbooks in Java
  type: TechArticle
- description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  name: How to copy pivot tables between Excel workbooks in Java
  steps:
  - name: '**Loads** the source file (`source.xlsx`).'
    text: '**Loads** the source file (`source.xlsx`).'
  - name: '**Defines** the exact area that holds the pivot (`A1:G20`).'
    text: '**Defines** the exact area that holds the pivot (`A1:G20`).'
  - name: '**Creates** a brand‑new workbook to avoid cache collisions.'
    text: '**Creates** a brand‑new workbook to avoid cache collisions.'
  - name: '**Copies** the range from source to destination, preserving the pivot definition.'
    text: '**Copies** the range from source to destination, preserving the pivot definition.'
  - name: '**Saves** the result as `dest.xlsx`.'
    text: '**Saves** the result as `dest.xlsx`.'
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel automation
- Pivot tables
title: Java'da Excel çalışma kitapları arasında pivot tabloları nasıl kopyalanır
url: /tr/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/
---

# Java'da Excel çalışma kitapları arasında pivot tablolarını kopyalama

Bir çalışma kitabından diğerine **how to copy pivot** tablolarını kopyalamanız gerekiyorsa, bu kılavuz size eksiksiz, doğrudan çalıştırılabilir bir çözüm sunar. Raporlama motoru oluşturuyor ya da veri konsolidasyonunu otomatikleştiriyor olun, pivot tablosunu tanımını veya biçimlendirmesini kaybetmeden nasıl çoğaltacağınızı tam olarak göreceksiniz.

Bir pivot tablosunu kopyalamak sadece ham hücreleri taşımaktan daha fazlasını gerektirir; pivot önbelleğini ve temel aralığı korumanız gerekir. Aşağıdaki adımlarda Aspose.Cells for Java kütüphanesini kullanarak **duplicate pivot table** nesnelerini, **define pivot table range** ve **copy range between workbooks** işlemlerini gerçekleştireceğiz.

## Gereksinimler

- Java 17 veya daha yeni (kod JDK 8+ ile de derlenir)
- Aspose.Cells for Java (versiyon 23.10 veya üzeri) – ilk kod bloğunda gösterilen Maven bağımlılığını ekleyin
- İki Excel dosyası: pivot tablosunu içeren bir kaynak çalışma kitabı ve boş bir hedef çalışma kitabı (öğretici hedefi otomatik olarak oluşturur)

## Adım 1: Aspose.Cells'i projenize ekleyin

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.10</version>
</dependency>
```

Bağımlılığı eklemek, `Workbook`, `Worksheet` ve `Range` sınıflarının kullanılabilir olmasını sağlar. Derleme tamamlandıktan sonra, **how to copy pivot** verilerini işleyen Java kodu yazmaya başlayabilirsiniz.

## Adım 2: Kaynak çalışma kitabını yükleyin ve pivot tablo aralığını bulun

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // Load the source workbook that already contains a pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");

        // Get the first worksheet (adjust the index if your pivot lives elsewhere)
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // Define the range that encloses the entire pivot table.
        // This is the essential part of "define pivot table range".
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // -------------------------------------------------------------
        // From here we will duplicate the pivot table into a new workbook.
        // -------------------------------------------------------------
```

**Why we define the range**: Aspose.Cells bir pivot tablosunu gruplanmış hücreler kümesi olarak ele alır. Pivotu kapsayan bir `Range` oluşturduğumuzda, önbellek ve alan ayarlarının veriyle birlikte taşınmasını garanti ederiz. Bu adımı atlamak genellikle yalnızca değerlerin düz bir kopyasını verir ve **duplicate excel pivot** işlemlerinin amacını bozar.

## Adım 3: Hedef çalışma kitabını oluşturun

```java
        // Create an empty workbook that will receive the copied pivot
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);
```

Yeni bir çalışma kitabı oluşturmak, hedefin zaten çakışan bir pivot önbelleği içermediğini garanti eder. Bu yaklaşım, **duplicate pivot table** nesnelerini çoğaltmanın en güvenli yoludur.

## Adım 4: Tanımlı aralığı kopyalayın – "copy range between workbooks"ın özü

```java
        // Perform the actual copy. The source range includes the pivot definition.
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // Save the new workbook
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");
    }
}
```

`copyRange` yöntemi, `pivotRange` içindeki her şeyi, pivot önbelleği, alan ayarları ve biçimlendirme dahil, kopyalar. Bu çağrıdan sonra, hedef çalışma kitabı orijinaliyle aynı şekilde davranan bir **duplicate excel pivot** içerir.

### Kodun yaptığı işler, adım adım

1. **Loads** kaynak dosyayı (`source.xlsx`).  
2. **Defines** pivotun bulunduğu kesin alanı (`A1:G20`).  
3. **Creates** önbellek çakışmalarını önlemek için yepyeni bir çalışma kitabı.  
4. **Copies** aralığı kaynaktan hedefe kopyalar, pivot tanımını korur.  
5. **Saves** sonucu `dest.xlsx` olarak kaydeder.

## Adım 5: Çoğaltılan pivotu doğrulayın

Excel'de `dest.xlsx` dosyasını açın:

- Pivot tablo, ilk sayfanın `A1` hücresinde görünür.  
- Pivotu yenilediğinizde, orijinaliyle aynı veri kaynağını gösterir.  
- Biçimlendirme (sütun genişlikleri, sayı formatları) korunur.

Birden fazla pivot kopyalamanız gerekiyorsa, uygun aralık adresleriyle **Step 2**'yi tekrarlayın ve her biri için `copyRange` metodunu çağırın.

## Yaygın kenar durumlarını ele alma

| Durum | Nasıl çözülür |
|-----------|-------------------|
| **Pivot harici bir veri kaynağı kullanıyor** | Kopyaladıktan sonra bağlantıyı yeniden kurmak için `pivotTable.refresh()` çağırın veya veri kaynağını `pivotTable.setDataSource("Sheet1!A1:D100")` ile manuel olarak ayarlayın. |
| **Birden fazla çalışma sayfası ilişkili pivotlar içeriyor** | Her kaynak sayfa için bir hedef çalışma sayfası oluşturun, ardından aralığı eşleşen sayfaya kopyalayın. |
| **Slicer veya timeline'ları koruma** | Slicer'lar ayrı nesnelerdir; `destinationWorksheet.getShapes().addCopy(sourceWorksheet.getShapes().get(i))` ile kopyalayın. |
| **Büyük çalışma kitapları ( > 10 MB )** | Bellek yükünü azaltmak için yüklemeden önce `WorkbookSettings.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` kullanın. |

Bu varyasyonlar, **duplicate excel pivot** mantığınızın gerçek dünya senaryolarında sağlam kalmasını sağlar.

## Pro ipucu: Geleceğe yönelik kopyalama için adlandırılmış aralıklar kullanın

"A1:G20" gibi sabit kodlamalar yerine, kaynak çalışma kitabında bir adlandırılmış aralık tanımlayın (ör. `PivotArea`). Ardından şu şekilde alın:

```java
Name pivotName = sourceWorkbook.getWorksheets().getNames().get("PivotArea");
Range pivotRange = pivotName.getRange();
```

Adlandırılmış aralıklar pivot genişlediğinde otomatik olarak uyum sağlar, böylece **how to copy pivot** betiğiniz kod değişikliği olmadan geçerli kalır.

## Tam, çalıştırılabilir örnek

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // 1️⃣ Load the source workbook containing the pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // 2️⃣ Define the range that includes the pivot table (define pivot table range)
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // 3️⃣ Create a fresh destination workbook
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);

        // 4️⃣ Copy the defined range – this is the core of copy range between workbooks
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // 5️⃣ Save the result
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");

        System.out.println("Pivot table successfully duplicated!");
    }
}
```

Programı çalıştırdığınızda *“Pivot table successfully duplicated!”* mesajı yazdırır ve orijinal pivotun tam bir kopyasını içeren `dest.xlsx` dosyasını üretir. Bu tam kod parçacığı, **how to copy pivot** gereksinimini dış scriptlere ihtiyaç duymadan karşılar.

## Sonuç

Artık Java'da Excel çalışma kitapları arasında **how to copy pivot** tablolarını nasıl kopyalayacağınızı biliyorsunuz. **Pivot tablo aralığını tanımlayarak**, **copy range between workbooks** kullanarak ve sonucu kaydederek güvenilir bir **duplicate pivot table** iş akışı elde edersiniz. Bundan sonra şunları yapabilirsiniz:

- Betik'i birden fazla pivot veya çalışma sayfasını işlemek için genişletin.  
- Daha zengin etkileşim için slicer kopyalamayı dahil edin.  
- Yüzlerce raporu birleştiren bir toplu işte süreci otomatikleştirin.

Tartışılan varyasyonlarla denemeler yapmaktan çekinmeyin ve başarı hikayelerinizi yorumlarda paylaşın. Kodlamanın tadını çıkarın!

## Sonra Ne Öğrenmelisiniz?

Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanan ve yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini öğrenmenize ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olmak için adım adım açıklamalar içeren tam çalışan kod örnekleri sunar.

- [Copy Pivot Table Between Workbooks – Step‑by‑Step Java Guide](/cells/english/java/excel-pivot-tables/copy-pivot-table-between-workbooks-step-by-step-java-guide/)
- [How to duplicate pivot tables using Aspose.Cells Java](/cells/english/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/)
- [How to copy a pivot table between worksheets in Java](/cells/english/java/excel-pivot-tables/how-to-copy-a-pivot-table-between-worksheets-in-java/)