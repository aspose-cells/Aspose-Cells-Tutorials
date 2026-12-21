---
category: general
date: 2026-12-20
description: Java ile Excel'de expand işlevini kullanarak dinamik dizi formülleri
  oluşturun—Excel otomasyonu için adım adım rehber.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- use expand function in excel
- Aspose.Cells Java
- Excel dynamic array
- Java Excel automation
- EXPAND formula example
- calculate formulas programmatically
language: tr
lastmod: 2026-12-20
og_description: Use expand function in Excel with Java to create dynamic arrays. Learn
  the full workflow, from workbook creation to formula evaluation.
og_image_alt: Screenshot of Java code creating an Excel workbook that uses the EXPAND
  function
og_title: Java ile Excel'de expand fonksiyonunu kullanın – tam programlama rehberi
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Use expand function in Excel with Java to build dynamic array formulas—step‑by‑step
    guide for Excel automation.
  headline: How to use expand function in Excel with Java and Aspose.Cells
  type: TechArticle
tags:
- Excel
- Java
- Aspose.Cells
title: How to use expand function in Excel with Java and Aspose.Cells
url: /tr/java/formulas-functions/how-to-use-expand-function-in-excel-with-java-and-aspose-cel/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Excel'de expand işlevini Java ve Aspose.Cells ile nasıl kullanılır

Java'dan elektronik tablolar oluştururken **Excel'de expand işlevini kullanmanız** gerekiyorsa, bu kılavuz size tam adımları gösterir. Bir çalışma kitabı oluşturmayı, bir `EXPAND` dinamik‑dizi formülü eklemeyi, hesaplamayı zorlamayı ve sonucu okumayı—hepsi Aspose.Cells for Java ile—göreceksiniz.

Bu öğretici, Excel formüllerini otomatikleştirmek için gereken her şeyi kapsar, böylece dinamik dizileri raporlar, gösterge panelleri veya veri‑işleme hatlarına manuel müdahale olmadan yerleştirebilirsiniz.

## Önkoşullar

* Java 17 veya daha yeni bir sürüm yüklü.
* Bağımlılıkları yönetmek için Maven veya Gradle.
* Geçerli bir Aspose.Cells for Java lisansı (veya test için değerlendirme sürümü).
* Java sözdizimi ve Excel formüllerine temel aşinalık.

Aşağıdaki bölümler standart bir Maven projesi varsayar.

## Adım 1: Aspose.Cells'i projenize ekleyin

`pom.xml` dosyanıza (veya eşdeğer Gradle girdisine) Aspose.Cells bağımlılığını ekleyin. Bu kütüphane, daha sonra kullanılan `Workbook` ve `Worksheet` sınıflarını sağlar.

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest stable version -->
</dependency>
```

> **Pro ipucu:** Kütüphaneyi güncel tutun; yeni sürümler, `EXPAND` dahil en son Excel işlevlerini destekler.

## Adım 2: Yeni bir çalışma kitabı oluşturun ve ilk çalışma sayfasını seçin

Kodun ilk satırı boş bir çalışma kitabı oluşturur. Aspose.Cells otomatik olarak varsayılan bir çalışma sayfası ekler; bunu indeks 0 ile alırsınız.

```java
import com.aspose.cells.*;

public class ExpandFunctionDemo {
    public static void main(String[] args) throws Exception {
        // Step 2: Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();               // creates an empty .xlsx file in memory
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

Çalışma kitabını bellekte oluşturmak, dosya sistemine yalnızca açıkça kaydettiğinizde dokunacağınız anlamına gelir; bu, birim testlerini ve sunucu‑tarafı işleme hızını artırır.

## Adım 3: EXPAND işlevinin başvuracağı kaynak hücreyi (B1) doldurun

`EXPAND` bir kaynak değere ihtiyaç duyar. Bu örnekte, **42** sayısını **B1** hücresine yerleştiriyoruz. Değeri başka bir aralığa, bir formüle veya adlandırılmış bir aralığa referansla değiştirebilirsiniz.

```java
        // Populate source cell B1 with a sample value
        worksheet.getCells().get("B1").putValue(42);
```

> **Neden önemli:** `EXPAND` işlevi B1'in *değerini* daha büyük bir diziye genişletir; B1 bir aralık döndüren bir formül içeriyorsa, `EXPAND` o aralığı yayar.

## Adım 4: A1 hücresine EXPAND formülünü ayarlayın

Şimdi `EXPAND` dinamik‑dizi formülünü ekleyin. `=EXPAND(B1,5,3)` sözdizimi, Excel'e B1'den gelen değeri tekrarlayan **5 satır 3 sütun**luk bir dizi oluşturmasını söyler.

```java
        // Step 4: Set a formula that expands the range of B1 to a 5‑row by 3‑column array
        worksheet.getCells().get("A1").setFormula("=EXPAND(B1,5,3)");
```

`EXPAND` işlevi, Office 365'te tanıtılan Excel'in dinamik‑dizi ailesinin bir parçasıdır. Aspose.Cells sürüm 24.9+ bunu canlı bir Excel örneği gerektirmeden ayrıştırır ve değerlendirir.

## Adım 5: Tüm formüllerin hesaplamasını zorlayın

Aspose.Cells, formülleri ayarladığınızda **otomatik** olarak hesaplamaz. Hesaplama motorunu açıkça çağırmanız gerekir.

```java
        // Step 5: Force calculation of all formulas in the workbook
        workbook.calculateFormula();
```

`calculateFormula()` çağrısı, `EXPAND` sonucunun çalışma sayfası hücrelerinde somutlaşmasını sağlar ve API üzerinden erişilebilir kılar.

## Adım 6: Genişletilmiş dizi değerlerini alın

Hesaplamadan sonra, genişletilmiş alandaki her hücre tekrarlanan kaynak değerini içerir. Herhangi bir hücreyi okuyabilirsiniz; örnek, sol‑üst hücre **A1**'i okur.

```java
        // Step 6: Retrieve and display the result of the formula in A1
        String result = worksheet.getCells().get("A1").getStringValue();
        System.out.println("A1 = " + result); // Expected output: A1 = 42

        // Optionally, iterate over the whole 5x3 block to verify the expansion
        for (int row = 0; row < 5; row++) {
            for (int col = 0; col < 3; col++) {
                String cellRef = new CellArea(row, col).format(new Style()));
                // Simpler: use cell name conversion
                String address = CellsHelper.cellIndexToName(row, col);
                String value = worksheet.getCells().get(address).getStringValue();
                System.out.print(value + "\t");
            }
            System.out.println();
        }
    }
}
```

**Beklenen konsol çıktısı**

```
A1 = 42
42	42	42	
42	42	42	
42	42	42	
42	42	42	
42	42	42	
```

Döngü, tüm 5 × 3 matrisi yazdırır ve `EXPAND` işlevinin kaynak değerini istenen boyutlarda çoğalttığını doğrular.

## Adım 7: Çalışma kitabını kaydedin (isteğe bağlı)

Dosyayı Excel'de incelemek istiyorsanız, diske kaydedin. Kaydedilen dosya, Excel'in yeni bir sürümünde açıldığında aynı genişletilmiş diziyi gösterir.

```java
        // Save the workbook for manual inspection
        workbook.save("ExpandFunctionDemo.xlsx");
    }
}
```

Kaydetme, otomatik hatlar için isteğe bağlıdır; bellek içi çalışma kitabı, sonraki işlemler için (ör. bir web istemcisine akış) yeterlidir.

## Yaygın varyasyonlar ve uç durumlar

| Senaryo | Kodu nasıl uyarlarsınız |
|----------|-----------------------|
| **Kaynak hücre bir aralık içeriyor** | `B1` hücresini `=A10:C12` gibi bir formül ile ayarlayın ve aynı `EXPAND` çağrısını tutun; ortaya çıkan dizi, genişletmeden önce kaynak aralığın boyutuna eşit olur. |
| **Dinamik satır veya sütun sayısı** | Sabit sayıları hücre referanslarıyla değiştirin, ör. `=EXPAND(B1, D1, E1)`, burada `D1` ve `E1` istenen boyutları tutar. |
| **Adlandırılmış aralıkları kullanma** | Çalışma kitabında bir adlandırılmış aralık tanımlayın (`workbook.getNames().add("Source", "Sheet1!B1")`) ve formülde ona referans verin: `=EXPAND(Source,5,3)`. |
| **Büyük diziler** | 10 000'den fazla hücre içeren diziler için, hesaplama motorunun bellek bütçesini artırın: `workbook.getSettings().setMemorySetting(MemorySetting.MEMORY_PREFERENCE);`. |
| **Formül hataları** | `calculateFormula()` sonrası, yetersiz alan nedeniyle ortaya çıkabilecek `#VALUE!` veya `#SPILL!` hatalarını tespit etmek için `worksheet.getCells().get("A1").getErrorValue()` kontrol edin. |

## Güvenilir Java Excel otomasyonu için ipuçları

* **Excel sürümünü doğrulayın** – `EXPAND` yalnızca Excel 365/2021 veya daha yeni sürümlerde çalışır. Hedef kitleniz daha eski sürümler kullanıyorsa, manuel dizi oluşturma yöntemine geri dönmeyi düşünün.
* **Lisansı erken uygulayın** – Çalışma kitabını oluşturmadan önce Aspose.Cells lisansınızı uygulayın (`License lic = new License(); lic.setLicense("Aspose.Total.Java.lic");`) böylece değerlendirme filigranlarından kaçınırsınız.
* **İş parçacığı güvenliği** – Her `Workbook` örneği tek bir iş parçacığına sınırlıdır. Yarış koşullarını önlemek için örneği yalnızca o iş parçacığında yeniden kullanın.
* **Performans** – Çok sayıda çalışma kitabı işlenirken, bir `CalculationEngine` örneğini yeniden kullanın (`workbook.getSettings().setCalculateFormulaEngine(CalculationEngineType.JAVA);`) böylece ek yük azalır.

## Sonuç

Artık Aspose.Cells kullanarak Java'dan **Excel'de expand işlevini nasıl kullanacağınızı** biliyorsunuz. Öğretici, bir çalışma kitabı oluşturmayı, bir `EXPAND` dinamik‑dizi formülü eklemeyi, hesaplamayı zorlamayı ve genişletilmiş değerleri okumayı adım adım gösterdi. Bu adımları izleyerek güçlü Excel formüllerini herhangi bir Java‑tabanlı raporlama veya veri‑işleme iş akışına yerleştirebilirsiniz.

Sonra, **Excel dinamik dizi** teknikleri (`SEQUENCE`, `FILTER`, `SORT`) ve daha derin **Java Excel otomasyonu** desenleri gibi büyük veri setlerini akışa alma veya eski formatlar için Apache POI ile entegrasyon gibi konuları keşfedin. Farklı kaynak aralıkları, değişken boyutlar ve hata yönetimiyle deney yaparak Java'da Excel formül otomasyonunda uzmanlaşın.

## Sonra Ne Öğrenmelisiniz?

Aşağıdaki öğreticiler, bu kılavuzda gösterilen tekniklere dayanan yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini öğrenmenize ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olmak için adım adım açıklamalı tam çalışan kod örnekleri içerir.

- [Java ile Excel'de Dizi Genişletme – Adım Adım Kılavuz](/cells/english/java/spreadsheet-automation/expand-array-in-excel-with-java-step-by-step-guide/)
- [Java'da Dinamik Dizi Formülleri: Excel Çalışma Kitabı Oluşturma ve Tüm Formülleri Hesaplama](/cells/english/java/calculation-engine/dynamic-array-formulas-in-java-create-excel-workbook-and-cal/)
- [Java Excel Çalışma Kitabında SEQUENCE Kullanımı – Adım Adım Kılavuz](/cells/english/java/formulas-functions/how-to-use-sequence-in-java-excel-workbook-step-by-step-guid/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}