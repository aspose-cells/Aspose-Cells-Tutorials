---
category: general
date: 2026-12-02
description: Aspose.Cells Java ile Excel’de özet tabloları nasıl çoğaltılır. Satırları
  nasıl kopyalayacağınızı, özet tabloları koruyacağınızı ve çalışma kitabını verimli
  bir şekilde nasıl kaydedeceğinizi öğrenin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to duplicate pivot
- how to copy rows
- copy rows excel workbook
- copy rows with pivot
- aspose.cells copy rows
language: tr
lastmod: 2026-12-02
og_description: Aspose.Cells Java kullanarak pivot tabloları nasıl çoğaltılır. Satırları
  kopyalamak, pivotu bozulmadan tutmak ve çalışma kitabını kaydetmek için bu adım
  adım rehberi izleyin.
og_image_alt: Screenshot showing how to duplicate pivot tables by copying rows in
  an Excel workbook
og_title: Aspose.Cells Java ile Excel'de pivot tablolarını çoğaltma
schemas:
- author: Aspose
  dateModified: '2026-12-02'
  description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  headline: How to duplicate pivot tables using Aspose.Cells Java
  type: TechArticle
- description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  name: How to duplicate pivot tables using Aspose.Cells Java
  steps:
  - name: Common variations
    text: '| Variation | Code snippet | When to use | |-----------|--------------|-------------|
      | Copy a different range | `worksheet.getCells().copyRows(5, 10, 50);` | When
      the pivot starts at a later row. | | Preserve original formatting only | `CopyOptions
      options = new CopyOptions(); options.setPasteType('
  - name: 1. Multiple pivot tables on the same sheet
    text: 'If the source range includes more than one pivot, `copyRows` duplicates
      **all** pivots in that range. To copy a single pivot, isolate its range first:'
  - name: 2. Large workbooks
    text: Copying thousands of rows can consume memory. Use `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)`
      to let Aspose.Cells work in a low‑memory mode.
  - name: 3. Preserving formulas that reference the original pivot
    text: 'Formulas that point to the original pivot remain unchanged. If you need
      them to reference the new pivot, adjust the formulas after copying:'
  - name: 4. When the pivot uses an external data source
    text: The duplicated pivot continues to use the same external connection. Ensure
      the connection is still valid, or recreate it using `PivotTable.setDataSource()`.
  - name: 5. Copying rows without a pivot
    text: If the source range does **not** contain a pivot, `copyRows` behaves like
      a normal row copy. This is useful when you want to **copy rows excel workbook**
      for other purposes, such as moving header rows.
  type: HowTo
- questions:
  - answer: Yes. By default Aspose.Cells copies values, formulas, formats, and merged
      cells. Use `CopyOptions` to change this behavior.
    question: Does `copyRows` also copy cell styles?
  - answer: Not directly with `copyRows`. Instead, copy the range to a `Range` object
      and then use `range.copy(anotherWorksheet.getCells())`.
    question: Can I copy rows to a different worksheet?
  - answer: 'The method overwrites existing rows starting at the destination index.
      Clear the target rows first if you need to preserve them. ## Conclusion You
      now know **how to duplicate pivot** tables in an Excel workbook by using Aspose.Cells
      Java’s `copyRows` method {{< /blocks/products/pf/tutorial-page-sect'
    question: What if the destination row already contains data?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
- Pivot tables
title: Aspose.Cells Java kullanarak pivot tabloları nasıl çoğaltılır
url: /tr/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Cells Java kullanarak pivot tabloları nasıl çoğaltılır

Bir Excel çalışma kitabında **pivot tabloları nasıl çoğaltılır** ihtiyacınız varsa, bu kılavuz size tamamen çalışır bir çözüm sunar. Orijinal pivotu içeren satırları kopyalayarak, Aspose.Cells yeni konumda tüm veri bağlantılarını ve biçimlendirmeyi koruyan bir kopya pivot oluşturur.

Excel’de satır kopyalamak, bir pivot tablo söz konusu olduğunda zorlayıcı olabilir, ancak Aspose.Cells arka plandaki aralık mantığını sizin için halleder. Aşağıdaki bölümlerde **satırları nasıl kopyalarsınız**, pivotun bütünlüğünü nasıl korursunuz ve değiştirilmiş dosyayı nasıl kaydedersiniz—hepsi sade Java kodu ile—göreceksiniz.

## Önkoşullar

Başlamadan önce şunların yüklü olduğundan emin olun:

- IDE'nizde yüklü ve yapılandırılmış Java 17 (veya daha yeni bir sürüm).
- Aspose.Cells for Java 23.9 veya daha yenisi. Bunu [Aspose web sitesinden](https://purchase.aspose.com/) edinebilirsiniz.
- İlk çalışma sayfasında en az bir pivot tablo içeren bir Excel çalışma kitabı (`input.xlsx`).
- Java proje yapısı ve Maven/Gradle bağımlılık yönetimi hakkında temel bilgi.

## Adım 1: Pivot tablosunu içeren çalışma kitabını yükleyin

İlk işlem, kaynak çalışma kitabını açmaktır. Aspose.Cells dosyayı bir `Workbook` nesnesine okur ve böylece her çalışma sayfasına, hücreye ve pivot tabloya erişim sağlar.

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");
```

**Neden önemli:** Dosyanın bellekte bir temsili oluşturulur, böylece **pivotlu satırları kopyala** gibi sonraki işlemler, diskteki orijinal dosyayı etkilemeden gerçekleştirilir.

## Adım 2: Pivotun bulunduğu çalışma sayfasına erişin

Çoğu çalışma kitabı pivotu ilk sayfada tutar, ancak indeks ya da ad ile istediğiniz sayfayı seçebilirsiniz. Burada ilk çalışma sayfasını (`0`‑tabanlı indeks) alıyoruz.

```java
        // Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

**İpucu:** Birden fazla pivotunuz varsa, satırları kopyalamadan önce belirli bir pivota yönelmek için `worksheet.getPivotTables().get(index)` kullanın.

## Adım 3: 0‑20. satırları 30. satırda başlatacak şekilde kopyalayın (pivotu çoğaltın)

`copyRows` yöntemi, gömülü pivot tablolar dahil olmak üzere tüm satır bloğunu kopyalar. Aşağıdaki çağrı, 0‑20. satırları kopyalar ve kopyayı 30. satırda başlatır.

```java
        // Copy rows 0‑20 to start at row 30.
        // This range copy also duplicates the pivot table within the new area.
        worksheet.getCells().copyRows(0, 20, 30);
```

**Nasıl çalışır:**  
- `firstRow` = 0 – kopyalanacak ilk satırın indeksi (sıfır‑tabanlı).  
- `totalRows` = 20 – kopyalanacak satır sayısı.  
- `newRowIndex` = 30 – hedef başlangıç satırı.  

Kaynak aralık bir pivot içerdiği için, Aspose.Cells hedef aralıkta otomatik olarak yeni bir pivot tanımı oluşturur. Bu, **pivotu nasıl çoğaltılır** sorusunun, pivot önbelleğini manuel olarak yeniden oluşturmanıza gerek kalmadan çözümüdür.

### Yaygın varyasyonlar

| Değişiklik | Kod parçacığı | Ne zaman kullanılır |
|-----------|--------------|---------------------|
| Farklı bir aralığı kopyala | `worksheet.getCells().copyRows(5, 10, 50);` | Pivot daha sonraki bir satırda başladığında. |
| Yalnızca orijinal biçimlendirmeyi koru | `CopyOptions options = new CopyOptions(); options.setPasteType(PasteType.ALL); worksheet.getCells().copyRows(0, 20, 30, options);` | Kopyalanacak öğeler üzerinde ince ayar yapmanız gerektiğinde. |
| Birden fazla pivotu çoğalt | `worksheet.getPivotTables()` üzerinde döngü kurup her pivotun aralığı için `copyRows` çağırın. | Aynı sayfada birden fazla pivot tablosu bulunan çalışma kitapları. |

## Adım 4: Değiştirilen çalışma kitabını kaydedin

Kopyalama işlemi tamamlandıktan sonra, çalışma kitabını diske geri yazın. Orijinali üzerine yazabilir ya da yeni bir dosya oluşturabilirsiniz.

```java
        // Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Sonuç doğrulama:** `output.xlsx` dosyasını Excel’de açın. Orijinal pivot tablosunun değişmediğini, ayrıca 31. satırda (satırlar sıfır‑tabanlı olduğu için 30. satır 31. satırdır) ikinci bir pivotun başladığını göreceksiniz. Tüm veri alanları, filtreler ve hesaplanmış öğeler korunur.

## Tam, çalıştırılabilir örnek

Parçaları bir araya getirerek, doğrudan bir Java sınıfına yapıştırıp hemen çalıştırabileceğiniz tam program aşağıdadır:

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");

        // 2️⃣ Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);

        // 3️⃣ Copy rows 0‑20 to start at row 30.
        //    This duplicates the pivot table together with its data.
        worksheet.getCells().copyRows(0, 20, 30);

        // 4️⃣ Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Beklenen çıktı:**  
- `output.xlsx` dosyası, orijinal pivotu aynı konumda tutar.  
- İkinci bir pivot, 31. satırda başlar ve orijinal düzeni ve veri kaynağını yansıtır.  

Artık çoğaltılmış pivotu karşılaştırmalı analiz, farklı zaman dilimlerinin raporlanması ya da sadece yedek kopya olarak kullanabilirsiniz.

## Kenar durumları ve en iyi uygulama ipuçları

### 1. Aynı sayfada birden fazla pivot tablosu
Kaynak aralık birden fazla pivot içeriyorsa, `copyRows` **tüm** pivotları bu aralıkta çoğaltır. Tek bir pivotu kopyalamak için önce onun aralığını izole edin:

```java
int pivotStart = worksheet.getPivotTables().get(0).getRow();
int pivotRows = worksheet.getPivotTables().get(0).getRowCount();
worksheet.getCells().copyRows(pivotStart, pivotRows, newRow);
```

### 2. Büyük çalışma kitapları
Binlerce satırı kopyalamak bellek tüketebilir. `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` kullanarak Aspose.Cells’in düşük bellek modunda çalışmasını sağlayın.

### 3. Orijinal pivotu referans alan formüllerin korunması
Orijinal pivotu işaret eden formüller değişmeden kalır. Yeni pivotu referans almasını istiyorsanız, kopyalama sonrası formülleri güncelleyin:

```java
worksheet.getCells().replace("\\$A\\$1", "$A$31", new ReplaceOptions(ReplaceOptions.REGEX));
```

### 4. Pivot dış veri kaynağı kullandığında
Çoğaltılan pivot aynı dış bağlantıyı kullanmaya devam eder. Bağlantının hâlâ geçerli olduğundan emin olun veya `PivotTable.setDataSource()` ile yeniden oluşturun.

### 5. Pivot içermeyen satırları kopyalama
Kaynak aralık **pivot içermiyorsa**, `copyRows` normal bir satır kopyalama gibi davranır. Bu, **satırları Excel çalışma kitabına kopyala** gibi diğer amaçlar için faydalıdır; örneğin başlık satırlarını taşımak.

## Sıkça sorulan sorular

**S: `copyRows` hücre stillerini de kopyalar mı?**  
C: Evet. Varsayılan olarak Aspose.Cells değerleri, formülleri, biçimleri ve birleştirilmiş hücreleri kopyalar. Davranışı değiştirmek için `CopyOptions` kullanın.

**S: Satırları farklı bir çalışma sayfasına kopyalayabilir miyim?**  
C: `copyRows` ile doğrudan mümkün değildir. Bunun yerine aralığı bir `Range` nesnesine kopyalayıp `range.copy(anotherWorksheet.getCells())` yöntemini kullanın.

**S: Hedef satır zaten veri içeriyorsa ne olur?**  
C: Metod, hedef indekste başlayan mevcut satırları üzerine yazar. Satırları korumak istiyorsanız önce hedef satırları temizleyin.

## Sonuç

Aspose.Cells Java’nın `copyRows` yöntemiyle bir Excel çalışma kitabında **pivot tabloları nasıl çoğaltılır** sorusunun yanıtını artık biliyorsunuz.

## Sonraki Öğrenmeniz Gerekenler

Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanan ve ilgili konuları derinlemesine ele alan kaynaklardır. Her biri, ek API özelliklerini ustalaşmanız ve projelerinizde alternatif uygulama yaklaşımlarını keşfetmeniz için adım‑adım kod örnekleri içerir.

- [Java’da Aspose.Cells ile pivot tabloyu nasıl kopyalarsınız – adım‑adım kılavuz](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-table-in-java-with-aspose-cells-step-by-st/)
- [Java’da Excel çalışma kitapları arasında pivot tabloları nasıl kopyalarsınız](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/)
- [Aspose.Cells for Java ile Excel’de Pivot Tabloları Nasıl Oluşturulur: Kapsamlı Bir Rehber](/cells/english/java/data-analysis/create-pivot-tables-excel-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}