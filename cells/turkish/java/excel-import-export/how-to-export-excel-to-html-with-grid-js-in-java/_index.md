---
category: general
date: 2026-12-20
description: Export Excel to HTML using Java and Grid.js for an interactive web page.
  Follow this step‑by‑step guide with complete code and explanations.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to html
- Grid.js rendering
- collaborative mode
- Aspose.Cells
- interactive HTML table
language: tr
lastmod: 2026-12-20
og_description: Java ve Grid.js kullanarak Excel'i HTML'ye aktarın. Sadece birkaç
  adımda işbirlikçi modda etkileşimli bir HTML tablosu oluşturmayı öğrenin.
og_image_alt: Screenshot of an Excel file rendered as an interactive Grid.js HTML
  table
og_title: Java'da Grid.js ile Excel'i HTML'ye Dışa Aktarma – tam rehber
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Export Excel to HTML using Java and Grid.js for an interactive web
    page. Follow this step‑by‑step guide with complete code and explanations.
  headline: How to export Excel to HTML with Grid.js in Java
  type: TechArticle
- description: Export Excel to HTML using Java and Grid.js for an interactive web
    page. Follow this step‑by‑step guide with complete code and explanations.
  name: How to export Excel to HTML with Grid.js in Java
  steps:
  - name: Open a terminal and navigate to the project root.
    text: Open a terminal and navigate to the project root.
  - name: Execute `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"`.
    text: Execute `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"`.
  - name: After the console prints “Export complete…”, open `gridjs.html` in a browser.
    text: After the console prints “Export complete…”, open `gridjs.html` in a browser.
  - name: '**Memory consumption** – Aspose.Cells streams data, but enabling `setPageSize`
      reduces the amount of HTML generated at once.'
    text: '**Memory consumption** – Aspose.Cells streams data, but enabling `setPageSize`
      reduces the amount of HTML generated at once.'
  - name: '**Formula evaluation** – By default, formulas are calculated before export.
      If you want the raw formula text, call `workbook.calculateFormula()` **after**
      loading, then set `renderOptions.setShowFormulas(true)`.'
    text: '**Formula evaluation** – By default, formulas are calculated before export.
      If you want the raw formula text, call `workbook.calculateFormula()` **after**
      loading, then set `renderOptions.setShowFormulas(true)`.'
  - name: '**Images and charts** – Grid.js does not render embedded images or charts.
      If you need them, export the workbook to a static HTML page (`HtmlSaveOptions`)
      as a fallback.'
    text: '**Images and charts** – Grid.js does not render embedded images or charts.
      If you need them, export the workbook to a static HTML page (`HtmlSaveOptions`)
      as a fallback.'
  type: HowTo
tags:
- excel
- html
- java
- gridjs
- file conversion
title: Java'da Grid.js ile Excel'i HTML'ye nasıl dışa aktarılır
url: /tr/java/excel-import-export/how-to-export-excel-to-html-with-grid-js-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Excel'i Grid.js ile Java'da HTML'ye Nasıl Dışa Aktarılır

Web‑hazır, etkileşimli bir görünüm için **Excel'i HTML'ye dışa aktar**manız gerekiyorsa, bu kılavuz Java ile bunu tam olarak nasıl yapacağınızı gösterir. Aspose.Cells kütüphanesini Grid.js render seçenekleriyle birlikte kullanarak, standart bir `.xlsx` çalışma kitabını sıralama, sayfalama ve ortak düzenleme destekleyen tam işlevsel bir HTML sayfasına dönüştürebilirsiniz.

Excel'i HTML'ye dışa aktarmak, raporları, gösterge tablolarını veya veri tablolarını Microsoft Excel kurmak zorunda kalmadan paylaşmak istediğinizde yaygın bir gereksinimdir. Aşağıdaki çözüm kutudan çıktığı gibi çalışır, yalnızca tek bir Maven bağımlılığı gerektirir ve herhangi bir web sunucusuna yerleştirilebilecek bir HTML dosyası üretir.

Bu öğreticide şunları öğreneceksiniz:

* Diskten bir Excel çalışma kitabı nasıl yüklenir.
* **Grid.js rendering** nasıl yapılandırılır ve **collaborative mode** nasıl etkinleştirilir.
* Çalışma kitabı **etkileşimli bir HTML tablosu** olarak nasıl kaydedilir.
* Çıktıyı özelleştirme ve büyük çalışma kitaplarıyla başa çıkma ipuçları.

## Gereksinimler

Başlamadan önce şunların yüklü olduğundan emin olun:

* JDK 17 veya daha yeni bir sürüm.
* Bağımlılık yönetimi için Maven 3.6+.
* Java programlamaya temel bir anlayış.
* Dönüştürmek istediğiniz bir Excel dosyası (`Data.xlsx`).

> **Pro ipucu:** Aspose.Cells for Java kütüphanesi ticari bir üründür, ancak oluşturulan HTML'ye bir filigran ekleyen ücretsiz bir değerlendirme modu sunar. Üretim ortamında filigranı kaldırmak için bir lisans edinin.

## Adım 1: Aspose.Cells bağımlılığını ekleyin

`pom.xml` dosyanıza aşağıdaki girdiyi ekleyin. Bu, **Aspose.Cells** API'sini getirir; bu API, **Grid.js rendering** için kullanılan `GridJsRenderOptions` sınıfını içerir.

```xml
<dependencies>
    <!-- Aspose.Cells for Java -->
    <dependency>
        <groupId>com.aspose</groupId>
        <artifactId>aspose-cells</artifactId>
        <version>24.10</version>
        <classifier>jdk17</classifier>
    </dependency>
</dependencies>
```

> **Bu adımın önemi:** Kütüphane olmadan `Workbook` sınıfına ya da **etkileşimli HTML tablo** çıktısını etkinleştiren render seçeneklerine erişemezsiniz.

## Adım 2: Dönüşümü gerçekleştirecek bir Java sınıfı oluşturun

Aşağıda `ExcelToHtmlExporter` adlı tam, çalıştırılabilir bir Java programı yer alıyor. Bu program, Grid.js kullanarak **Excel'i HTML'ye dışa aktarma** sürecini üç adımda gösterir.

```java
package com.example.excelhtml;

import com.aspose.cells.*;

import java.io.IOException;

/**
 * Demonstrates how to export Excel to HTML with Grid.js rendering and collaborative mode.
 */
public class ExcelToHtmlExporter {

    /**
     * Main entry point.
     *
     * @param args command‑line arguments (not used)
     * @throws IOException if the output file cannot be written
     */
    public static void main(String[] args) throws IOException {
        // --------------------------------------------------------------------
        // Step 1: Load the workbook from a file
        // --------------------------------------------------------------------
        // Replace YOUR_DIRECTORY with the absolute or relative path where Data.xlsx resides.
        String inputPath = "YOUR_DIRECTORY/Data.xlsx";
        Workbook workbook = new Workbook(inputPath);
        System.out.println("Workbook loaded successfully.");

        // --------------------------------------------------------------------
        // Step 2: Configure Grid.js rendering options
        // --------------------------------------------------------------------
        GridJsRenderOptions renderOptions = new GridJsRenderOptions();

        // Enable collaborative mode so multiple users can edit the table simultaneously.
        renderOptions.setCollaborativeMode(true);

        // Optional: customize the theme (default is "light")
        // renderOptions.setTheme(GridJsRenderOptions.Theme.DARK);

        // Optional: limit the number of rows per page for better performance on large files.
        // renderOptions.setPageSize(500);

        System.out.println("Render options configured (collaborative mode enabled).");

        // --------------------------------------------------------------------
        // Step 3: Save the workbook as an interactive Grid.js HTML page
        // --------------------------------------------------------------------
        // The output HTML will include all necessary CSS/JS to render the table in a browser.
        String outputPath = "YOUR_DIRECTORY/gridjs.html";
        workbook.save(outputPath, renderOptions);
        System.out.println("Export complete. HTML saved to: " + outputPath);
    }
}
```

### Kodun açıklaması

| Bölüm | Ne yapar | Neden önemlidir |
|-------|----------|-----------------|
| **Çalışma kitabını yükle** | `new Workbook(inputPath)` `.xlsx` dosyasını belleğe okur. | Her **Excel to HTML** dönüşümünün ilk adımıdır; kütüphane formülleri, stilleri ve verileri ayrıştırır. |
| **Grid.js rendering'i yapılandır** | `GridJsRenderOptions`, Aspose.Cells'in **Grid.js** uyumlu işaretlemesi üretmesini sağlar. `setCollaborativeMode(true)` çağrısı gerçek zamanlı işbirliği betiklerini ekler. | Bu seçenekler olmadan statik bir HTML tablo elde edersiniz. Ortak düzenleme modu, sayfayı ekipler arasında paylaşılan canlı bir düzenleme yüzeyine dönüştürür. |
| **HTML olarak kaydet** | `workbook.save(outputPath, renderOptions)` etkileşimli sayfayı yazar. | Bu tek çağrı, manuel HTML üretiminin onlarca satırını ortadan kaldırır ve çıktının orijinal Excel düzenine tam olarak eşleşmesini garanti eder. |

## Adım 3: Programı çalıştırın ve sonucu doğrulayın

1. Bir terminal açın ve proje kök dizinine gidin.  
2. `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"` komutunu çalıştırın.  
3. Konsol “Export complete…” mesajını verdikten sonra `gridjs.html` dosyasını bir tarayıcıda açın.

Aşağıdaki özelliklere sahip etkileşimli bir tablo görmelisiniz:

* Başlığa tıklayarak sütun sıralaması yapılabilir.  
* `setPageSize` etkinleştirildiyse sayfalama desteklenir.  
* Sayfa bir web sunucusundan hizmet verildiğinde (ortak düzenleme modu) birden çok kullanıcı aynı anda hücreleri düzenleyebilir.

**Beklenen çıktı ekran görüntüsü** (sadece örnek):

![Excel'ten oluşturulan Etkileşimli Grid.js tablosu](/images/gridjs-screenshot.png){alt="Excel'ten oluşturulan Etkileşimli Grid.js tablosu"}

*Eğer ekran görüntüsü yüklenmezse, oluşturulan HTML dosyasını açarak canlı tabloyu görüntüleyebilirsiniz.*

## HTML çıktısını özelleştirme

Varsayılan ayarlar zaten temiz ve duyarlı bir tablo üretse de, görünümü veya davranışı özelleştirmek isteyebilirsiniz:

| Özelleştirme | Kod parçacığı | Etki |
|-------------|---------------|------|
| Tema koyuya değiştir | `renderOptions.setTheme(GridJsRenderOptions.Theme.DARK);` | Gece‑modu siteleriyle uyumlu koyu bir renk şeması uygular. |
| Özel CSS ekle | `renderOptions.setCustomCss(".gridjs-table {font-size:14px;}");` | Yazı tiplerini, kenarlıkları veya boşlukları ince ayarlamanızı sağlar. |
| Sütunları kısıtla | `renderOptions.setColumns(new int[]{0, 2, 4});` | Sadece birinci, üçüncü ve beşinci sütunları dışa aktarır; gizlilik için faydalıdır. |
| Sunucu‑tarafı sayfalama etkinleştir | `renderOptions.setServerSidePaging(true);` | Büyük veri setleri için sayfalamayı arka uçta gerçekleştirir. |

> **Bu seçenekler neden faydalıdır:** Gerçek dünya projelerinde tablo görünümünü mevcut bir UI çerçevesi (ör. Bootstrap) ile eşleştirmek veya güvenlik nedeniyle veri ifşasını sınırlamak gerekir. **Grid.js rendering** API'si, ekstra JavaScript yazmadan bu kontrolü sağlar.

## Büyük çalışma kitapları ve kenar durumlarıyla başa çıkma

Binlerce satır içeren çalışma kitaplarını dönüştürürken aşağıdakileri göz önünde bulundurun:

1. **Bellek tüketimi** – Aspose.Cells verileri akış olarak işler, ancak `setPageSize` etkinleştirmek aynı anda üretilen HTML miktarını azaltır.  
2. **Formül değerlendirme** – Varsayılan olarak, dışa aktarmadan önce formüller hesaplanır. Ham formül metnini istiyorsanız, yüklemeden **sonra** `workbook.calculateFormula()` çağırın ve ardından `renderOptions.setShowFormulas(true)` ayarlayın.  
3. **Resimler ve grafikler** – Grid.js gömülü resim veya grafikleri render etmez. Eğer bunlara ihtiyacınız varsa, bir yedek olarak çalışma kitabını statik bir HTML sayfasına (`HtmlSaveOptions`) dışa aktarın.

## Tam kaynak kodu özeti

Hızlı kopyala‑yapıştır için, yorumlar olmadan tüm program aşağıdadır:

```java
package com.example.excelhtml;

import com.aspose.cells.*;

import java.io.IOException;

public class ExcelToHtmlExporter {
    public static void main(String[] args) throws IOException {
        String inputPath = "YOUR_DIRECTORY/Data.xlsx";
        Workbook workbook = new Workbook(inputPath);

        GridJsRenderOptions renderOptions = new GridJsRenderOptions();
        renderOptions.setCollaborativeMode(true);

        String outputPath = "YOUR_DIRECTORY/gridjs.html";
        workbook.save(outputPath, renderOptions);
    }
}
```

Bunu `ExcelToHtmlExporter.java` olarak kaydedin, `YOUR_DIRECTORY` yer tutucularını ayarlayın ve önceki adımda gösterilen Maven komutunu çalıştırın.

## Sonuç

Artık Java, Aspose.Cells ve **Grid.js rendering** ile **ortak düzenleme modu** etkinleştirilmiş **Excel'i HTML'ye dışa aktarma** yöntemini biliyorsunuz. Süreç, çalışma kitabını yüklemek, render seçeneklerini yapılandırmak ve sonucu etkileşimli bir HTML sayfası olarak kaydetmekten ibarettir. Bundan sonra, karanlık temalar, sunucu‑tarafı sayfalama veya seçmeli sütun dışa aktarımı gibi özelleştirmelerle projenizin tam ihtiyaçlarına uyarlayabilirsiniz.

**Denemek isteyebileceğiniz sonraki adımlar:**

* Oluşturulan HTML'i bir Spring Boot web uygulamasına entegre edin.  
* Resim ve grafikleri içeren statik bir dışa aktarım için `HtmlSaveOptions` sınıfını kullanın.  
* **Etkileşimli HTML tablosunu** bir WebSocket arka ucu ile birleştirerek düzenlemeleri orijinal Excel dosyasına geri kaydedin.

İyi kodlamalar ve elektronik tabloları web‑hazır, ortak deneyimlere dönüştürmenin tadını çıkarın!

## Bir Sonraki Öğrenmeniz Gerekenler

Aşağıdaki öğreticiler, bu kılavuzda gösterilen tekniklere dayanarak ilgili konuları kapsar. Her kaynak, ek API özelliklerini ustalaşmanız ve projelerinizde alternatif uygulama yaklaşımlarını keşfetmeniz için adım‑adım açıklamalı tam çalışan kod örnekleri içerir.

- [Aspose.Cells for Java kullanarak Kenar Çizgileri Stillerini Korumak Şeklinde Excel'i HTML'ye Dışa Aktarma](/cells/english/java/workbook-operations/aspose-cells-java-export-excel-html-border-styles/)
- [IStreamProvider & Aspose.Cells for Java kullanarak Excel'i HTML'ye Dışa Aktarma: Kapsamlı Bir Kılavuz](/cells/english/java/workbook-operations/export-excel-html-streamprovider-aspose-cells-java/)
- [Aspose.Cells Java kullanarak Excel Verilerini HTML5'e Dışa Aktarma](/cells/english/java/import-export/aspose-cells-java-export-excel-html5/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}