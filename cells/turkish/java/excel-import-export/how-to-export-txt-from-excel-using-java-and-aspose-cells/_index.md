---
category: general
date: 2026-11-28
description: Aspose.Cells ile Excel'den txt dosyası nasıl dışa aktarılır. Önemli basamakları
  ayarlamayı, önemli basamakları korumayı ve birkaç adımda çalışma kitabını txt olarak
  kaydetmeyi öğrenin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export txt
- set significant digits
- keep significant digits
- export excel to txt
- save workbook as txt
language: tr
lastmod: 2026-11-28
og_description: Aspose.Cells kullanarak Excel'den txt dosyası nasıl dışa aktarılır.
  Bu kılavuz, anlamlı basamakları nasıl ayarlayacağınızı, anlamlı basamakları koruyacağınızı
  ve çalışma kitabını verimli bir şekilde txt olarak kaydedeceğinizi gösterir.
og_image_alt: Screenshot of Java code that demonstrates how to export txt from Excel
  while preserving significant digits
og_title: Java ile Excel'den txt nasıl dışa aktarılır – tam adım adım rehber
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
title: Java ve Aspose.Cells kullanarak Excel'den txt dosyası nasıl dışa aktarılır
url: /tr/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Excel'den txt nasıl dışa aktarılır Java ve Aspose.Cells kullanarak

Eğer bir Excel çalışma kitabından **txt nasıl dışa aktarılır** ihtiyacınız varsa, bu kılavuz tam bir çözüm sunar. Önemli basamakları nasıl ayarlayacağınızı, önemli basamakları nasıl koruyacağınızı görecek ve sonunda sadece birkaç satır Java kodu ile çalışma kitabını txt olarak kaydedeceksiniz.

Verileri düz metin dosyalarına aktarmak, veri hatları, eski sistemler veya basit raporlamalar için yaygın bir gereksinimdir. Aşağıdaki örnek, TXT dönüşüm süreci üzerinde ince ayar yapma imkanı sunan Aspose.Cells for Java kütüphanesini kullanır. Bu öğreticinin sonunda, bir Excel dosyası oluşturan, sayısal değerleri belirli bir önemli basamak sayısıyla biçimlendiren ve sonucu bir TXT dosyasına yazan çalıştırılabilir bir programınız olacak.

## Önkoşullar

* Java Development Kit 17 (veya daha yeni) yüklü.
* Bağımlılıkları yönetmek için Maven veya Gradle.
* Aktif bir Aspose.Cells for Java lisansı (değerlendirme için ücretsiz deneme sürümü yeterli).
* Java sözdizimi ve Maven proje yapısı hakkında temel bilgi.

## Adım 1: Maven projesini kurun

Yeni bir Maven projesi oluşturun veya mevcut bir projeye Aspose.Cells bağımlılığını ekleyin.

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

Bağımlılığı eklemek, kütüphaneyi ve onun geçişli jar dosyalarını indirir, böylece API'yi manuel JAR yönetimi olmadan kullanabilirsiniz.

## Adım 2: Bir çalışma kitabı oluşturun ve küçük bir sayısal değer yazın

İlk kod bloğu yeni bir `Workbook` nesnesi oluşturur, varsayılan çalışma sayfasına erişir ve **A1** hücresine çok küçük bir sayı yerleştirir. Bu değer, **set significant digits** seçeneğinin çıktıyı nasıl etkilediğini gösterecek.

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

`putValue` yöntemi ham çift duyarlıklı sayıyı depolar. Bu noktada çalışma kitabı hâlâ yalnızca bellekte bulunur.

## Adım 3: TXT kaydetme seçeneklerini önemli basamakları koruyacak şekilde yapılandırın

Aspose.Cells, sayıları düz metin dosyasına nasıl yazacağınızı kontrol etmenizi sağlayan `TxtSaveOptions` sınıfını sunar. `setSignificantDigitsCount` yöntemi, sabit ondalık biçimi yerine **keep significant digits** (önemli basamakları koruma) talimatı verir.

```java
        // Configure TXT save options
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        // Retain 5 significant digits when exporting
        txtOptions.setSignificantDigitsCount(5); // keep significant digits
```

Sayıyı `5` olarak ayarlamak, çıktının orijinal değerin ilk beş sıfır olmayan rakamını içereceği anlamına gelir; büyüklüğü ne olursa olsun. Bu, hassasiyetin önemli olduğu durumlarda **export excel to txt** gereksiniminin özüdür.

## Adım 4: Yapılandırılmış seçenekleri kullanarak çalışma kitabını txt olarak kaydedin

Şimdi `save` yöntemini çağırarak istenen dosya yolunu ve `TxtSaveOptions` örneğini geçirirsiniz. Bu adım **save workbook as txt** işlemini tamamlar.

```java
        // Save the workbook as a TXT file
        String outputPath = "output/SigDigits.txt";
        workbook.save(outputPath, txtOptions);
    }
}
```

Programı çalıştırdığınızda `output` klasöründe `SigDigits.txt` adlı bir dosya üretilir. Dosya tek bir satır içerir:

```
0.00012346
```

Sayının beş önemli basamağa (`12346`) yuvarlandığını fark edeceksiniz; bu, **step 3**'teki yapılandırmayla eşleşir. `setSignificantDigitsCount` değerini `3` yaparsanız dosya `0.000123` içerir.

## Tam çalışan örnek

Aşağıda, derlenip çalıştırılmaya hazır tam Java kaynak dosyası yer alıyor. Ek bir koda gerek yok.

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

### Beklenen çıktı

Çalıştırdıktan sonra `output/SigDigits.txt` dosyasını açın. Şu satırı görmelisiniz:

```
0.00012346
```

Dosya, tam beş önemli basamakla biçimlendirilmiş sayısal değeri içerir ve **set significant digits** özelliğinin amaçlandığı gibi çalıştığını gösterir.

## Neden sabit ondalık sayılar yerine önemli basamaklar kullanılır?

* **Data integrity** – Bazı bilimsel veya finansal veri setleri, birçok büyüklük mertebesi boyunca aynı göreli hassasiyeti gerektirir. Sabit ondalık sayılar ya önemli bilgiyi kesebilir ya da gereksiz son sıfırlar ekleyebilir.
* **Compatibility** – Düz metin tüketen eski sistemler genellikle sayıları bilimsel gösterimde veya belirli bir hassasiyetle bekler. Önemli basamakları kontrol etmek, bu beklentileri ek işleme ihtiyacı olmadan karşılamanızı sağlar.
* **Readability** – Kullanıcılara veri sunarken, daha az ama anlamlı basamaklar netliği artırır.

## Yaygın varyasyonlar ve uç durumlar

### Tüm bir aralığı dışa aktarma

Belirli bir aralık için **export excel to txt** yapmanız gerekiyorsa, `TxtSaveOptions` üzerindeki `setRange` özelliğini ayarlayın.

```java
txtOptions.setRange("A1:B10"); // only export cells A1 through B10
```

### Özel bir ayırıcı kullanma

Varsayılan olarak Aspose.Cells sütunları bir sekme karakteriyle ayırır. Ayırıcıyı (ör. virgül) değiştirmek için şu şekilde kullanın:

```java
txtOptions.setSeparator(',');
```

### Boş hücreleri işleme

Boş hücreler boş string olarak yazılır. `NULL` gibi bir yer tutucu tercih ediyorsanız şu şekilde yapılandırın:

```java
txtOptions.setEmptyCellString("NULL");
```

### Büyük çalışma kitapları

Milyonlarca satır içeren çalışma sayfalarıyla çalışırken, bellek tüketimini azaltmak için akış (streaming) özelliğini etkinleştirin:

```java
txtOptions.setEnableMemoryOptimization(true);
```

## Profesyonel ipuçları

* **Reuse the same `TxtSaveOptions`** nesnesini, biçimlendirme kuralları sabit kalıyorsa birden fazla kaydetme için yeniden kullanın. Bu, nesne oluşturmayı tekrarlamaktan kaçınır.
* **Validate the output** oluşturulan TXT dosyasını bir `BufferedReader` ile geri okuyup basamak sayısını kontrol ederek doğrulayın. Otomatik testler, **keep significant digits** ayarının asla gerilememesini garanti eder.
* **License placement** – Aspose.Cells lisans dosyanızı (`Aspose.Total.lic`) sınıf yolu (classpath) köküne koyun. Çalışma kitabını oluşturmadan önce `License license = new License(); license.setLicense("Aspose.Total.lic");` kodunu çalıştırarak değerlendirme su işaretlerini önleyin.

## Sonuç

Artık Java ve Aspose.Cells kullanarak bir Excel çalışma kitabından **txt nasıl dışa aktarılır**, **set significant digits** nasıl yapılır, dışa aktarılan dosyada **keep significant digits** nasıl korunur ve **save workbook as txt** işlemini çıktı formatı üzerinde tam kontrolle nasıl gerçekleştirirsiniz biliyorsunuz. Bu yaklaşım tek hücre örnekleri kadar büyük veri setleri için de çalışır ve dışa aktarma sürecini çeşitli downstream sistemlerine uyarlama esnekliği sağlar.

Sonraki adımda, **export excel to csv**, **convert Excel to JSON with Aspose.Cells** veya **apply custom number formats before export** gibi ilgili konuları keşfedin. Her biri aynı API yüzeyine dayanır ve veri‑değişim iş akışlarınızı daha da sadeleştirebilir.

Farklı basamak sayıları, ayırıcılar ve aralık seçimleriyle denemeler yapmaktan çekinmeyin; projenizin tam gereksinimlerine uyacak şekilde özelleştirin. İyi kodlamalar!

## Sonra Ne Öğrenmelisiniz?

Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanan ve yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini ustalaşmanıza ve projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olacak tam çalışan kod örnekleri ve adım‑adım açıklamalar içerir.

- [Save Excel as txt – Complete C# Guide to Export Numbers with Significant Digits](/cells/english/net/converting-excel-files-to-other-formats/save-excel-as-txt-complete-c-guide-to-export-numbers-with-si/)
- [How to export Excel to TXT with limited significant digits using Java](/cells/english/java/excel-import-export/how-to-export-excel-to-txt-with-limited-significant-digits-u/)
- [Set Custom Cell Separator – Export Excel Table to TXT](/cells/english/java/excel-import-export/set-custom-cell-separator-export-excel-table-to-txt/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}