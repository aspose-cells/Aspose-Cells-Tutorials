---
category: general
date: 2026-11-28
description: Aspose.Cells'i Java'da kullanarak xlsx'i pptx'e dönüştürün. Excel'i PowerPoint
  olarak kaydetmeyi, grafiği PowerPoint'e aktarmayı ve grafikleri düzenlenebilir tutmayı
  öğrenin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert xlsx to pptx
- save excel as powerpoint
- export chart to powerpoint
- how to export excel to pptx
- save workbook as pptx
language: tr
lastmod: 2026-11-28
og_description: Aspose.Cells kullanarak xlsx'i pptx'e dönüştürün. Bu kılavuz, Excel'i
  PowerPoint olarak kaydetmeyi, grafiği PowerPoint'e aktarmayı ve grafiği düzenlenebilir
  tutmayı gösterir.
og_image_alt: Diagram illustrating the convert xlsx to pptx workflow in a Java IDE
og_title: Aspose.Cells ile xlsx'i pptx'e dönüştürün – adım adım Java öğreticisi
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
title: Aspose.Cells ile xlsx'i pptx'e dönüştürün – tam Java rehberi
url: /tr/java/excel-import-export/convert-xlsx-to-pptx-with-aspose-cells-complete-java-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# xlsx'yi pptx'ye Aspose.Cells ile Dönüştür – tam Java rehberi

Düzenlenebilir grafikler korunarak **xlsx'yi pptx'ye dönüştür**meniz gerekiyorsa, bu öğretici tam olarak nasıl yapılacağını gösterir. Aspose.Cells for Java kullanarak **Excel'i PowerPoint olarak kaydet**ebilirsiniz tek bir kod satırıyla, böylece grafik ve gömülü OLE nesneleri PowerPoint'te tamamen düzenlenebilir olur.

Kütüphaneyi projenize eklemekten, çalışma kitabını yüklemeye ve sonunda PPTX dosyası olarak dışa aktarmaya kadar tüm süreci adım adım göstereceğiz. Sonunda **grafiği PowerPoint'e dışa aktar**abilecek ve orijinal etkileşimi koruyabileceksiniz.

## Gereksinimler

- Java 17 veya daha yeni (kod Java 8+ ile de çalışır)  
- Bağımlılık yönetimi için Maven veya Gradle (isteğe bağlı ancak önerilir)  
- En az bir grafik veya OLE nesnesi içeren bir Excel dosyası (`.xlsx`)  
- Aspose.Cells for Java lisansı (ücretsiz değerlendirme sürümü test için çalışır)

> **Pro ipucu:** Bu işlemi bir CI sunucusunda çalıştırmayı planlıyorsanız, lisans dosyasını güvenli bir konumda saklayın ve değerlendirme filigranlarından kaçınmak için programlı olarak yükleyin.

## Adım 1: Aspose.Cells'i projenize ekleyin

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

Bağımlılığı eklemek, **xlsx'yi pptx'ye dönüştür** işlemi için gerekli olan `Workbook` ve `SaveFormat` sınıflarını kullanılabilir hâle getirir.

## Adım 2: Grafiği içeren Excel çalışma kitabını yükleyin

```java
import com.aspose.cells.*;

public class EditableChartToPptx {
    public static void main(String[] args) throws Exception {
        // Load the .xlsx file that holds the chart and any embedded OLE objects
        Workbook workbook = new Workbook("YOUR_DIRECTORY/ChartWithOle.xlsx");
```

*Neden önemli:*  
`Workbook` nesnesi, tüm Excel dosyasını bellekte temsil eder. Dosya bir grafik içerdiğinde, Aspose.Cells grafiği yerel bir çizim nesnesi olarak ele alır ve bu nesne daha sonra PowerPoint'in slayt şekline eşlenebilir.

## Adım 3: (İsteğe Bağlı) Kaydetme seçeneklerini yapılandırın

Çoğu senaryoda özel seçeneklere ihtiyacınız yoktur—Aspose.Cells grafiği otomatik olarak düzenlenebilir tutar. Görüntü kalitesini veya slayt boyutunu kontrol etmek isterseniz, `PptxSaveOptions` kullanabilirsiniz:

```java
        // Optional: fine‑tune the PPTX output
        PptxSaveOptions options = new PptxSaveOptions();
        options.setSlideSize(PptxSaveOptions.SlideSize.A4); // example: set slide size to A4
        // No need to set anything else for editability
```

Seçenekleri eklememek, basit bir **çalışma kitabını pptx olarak kaydet** dönüşümü için mükemmel şekilde çalışır.

## Adım 4: Çalışma kitabını PPTX dosyası olarak kaydedin

```java
        // Save the workbook as PowerPoint; charts and OLE objects stay editable
        workbook.save("YOUR_DIRECTORY/ChartEditable.pptx", SaveFormat.PPTX);
    }
}
```

*Açıklama:*  
`SaveFormat.PPTX`, Aspose.Cells'e bir PowerPoint sunumu oluşturmasını söyler. Kütüphane dahili olarak her Excel çalışma sayfasını bir slayta dönüştürür ve grafikleri PowerPoint grafik nesnelerine eşler, böylece düzenlenebilirlikleri korunur. Bu, **excel'i pptx'e nasıl dışa aktarılır** sorusunun özüdür.

## Adım 5: Sonucu doğrulayın

1. `ChartEditable.pptx` dosyasını Microsoft PowerPoint'te açın.  
2. Grafik üzerine tıklayın – yerel PowerPoint grafik düzenleme arayüzünü (veri serileri, eksenler vb.) görmelisiniz.  
3. Çalışma kitabı gömülü bir OLE nesnesi (ör. başka bir Excel dosyası) içeriyorsa, üzerine çift tıklayın; PowerPoint gömülü editörü başlatacaktır.

Eğer grafik statik bir görüntü olarak görünüyorsa, en son Aspose.Cells sürümünü kullandığınızdan ve kaynak Excel dosyasının gerçekten bir grafik nesnesi içerdiğinden (resim değil) emin olmak için iki kez kontrol edin.

## Yaygın sorular ve uç durumlar

### Birden fazla çalışma sayfası içeren bir çalışma kitabını dönüştürebilir miyim?

Evet. Her çalışma sayfası ayrı bir slayt haline gelir. Bir sayfada grafik yoksa, Aspose.Cells boş bir slayt ekler; bu slaytı daha sonra manuel ya da programlı olarak silebilirsiniz.

### Şifre korumalı çalışma kitapları nasıl ele alınır?

```java
LoadOptions loadOptions = new LoadOptions(LoadFormat.XLSX);
loadOptions.setPassword("mySecret");
Workbook protectedWb = new Workbook("Protected.xlsx", loadOptions);
```

Daha önce gösterildiği gibi PPTX olarak kaydedin. Şifre, oluşturulan PowerPoint dosyasındaki grafiklerin düzenlenebilirliğini **etkilemez**.

### Büyük dosyalar için lisansa ihtiyacım var mı?

Değerlendirme sürümü 5 MB'a kadar dosyalar için çalışır. Üretim ortamları için, boyut sınırlamalarını ve filigranları kaldırmak amacıyla ticari bir lisans edinin.

### Orijinal sütun genişliklerini PowerPoint'te nasıl korursunuz?

`PptxSaveOptions.setPreserveColumnWidths(true)` kullanın. Bu, slayta gömülü veri tablolarının Excel'deki görsel düzeniyle aynı kalmasını sağlar.

## Tam çalışan örnek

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

**Beklenen çıktı:** `ChartEditable.pptx` adlı bir dosya `YOUR_DIRECTORY` içinde oluşur. PowerPoint'te açtığınızda her çalışma sayfası bir slayt olarak gösterilir ve herhangi bir grafik, düzenlenebilir bir PowerPoint grafik nesnesi olarak render edilir.

## Sonuç

Artık Aspose.Cells for Java kullanarak **xlsx'yi pptx'ye dönüştür**meyi, grafik ve OLE nesnelerini tamamen düzenlenebilir tutarak biliyorsunuz. Bu yaklaşım, **Excel'i PowerPoint olarak kaydet**menin en güvenilir yoludur ve aynı zamanda yaygın **excel'i pptx'e nasıl dışa aktarılır** sorusuna da yanıt verir.  

Sonra, **grafiği PowerPoint'e dışa aktar** gibi özelleştirilmiş temalarla ilgili konuları keşfedin veya aynı deseni kullanarak birden fazla çalışma kitabının toplu dönüşümünü otomatikleştirin. `PptxSaveOptions` ile slayt boyutunu, görüntü kalitesini ve düzeni ince ayar yaparak deneyler yapın; böylece Excel'den PowerPoint'e dönüşüm için üretime hazır bir pipeline elde edeceksiniz.

## Sonra Ne Öğrenmelisiniz?

Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanan ve yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini öğrenmenize ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olmak için adım adım açıklamalar içeren tam çalışan kod örnekleri sunar.

- [Excel'den PPTX Kaydetme – Excel Sayfasını PowerPoint'e Dışa Aktarma Tam Kılavuzu](/cells/english/java/integration-interoperability/how-to-save-pptx-from-excel-complete-guide-to-export-excel-s/)
- [Aspose.Cells for Java ile Excel'i PowerPoint'e Dönüştürme](/cells/english/java/integration-interoperability/how-to-convert-excel-to-powerpoint-with-aspose-cells-for-jav/)
- [Aspose.Cells ile Java'da Excel Sayfasını PowerPoint'e Dışa Aktarma](/cells/english/java/excel-import-export/how-to-export-excel-sheet-to-powerpoint-with-aspose-cells-in/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}