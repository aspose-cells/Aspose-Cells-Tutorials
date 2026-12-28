---
date: 2026-12-28
description: Aspose.Cells for Java kullanarak Excel grafiklerine tooltips, data labels
  eklemeyi ve chart type değiştirmeyi öğrenin – adım adım rehber ve etkileşimli örnekler.
images:
- /java/advanced-excel-charts/chart-interactivity/og-image.png
keywords:
- how to add tooltips
- how to change chart
- add data labels excel
- how to add labels
- export chart to html
lastmod: 2026-12-28
linktitle: Excel Chart Type'ı Değiştir
og_description: Aspose.Cells for Java kullanarak Excel grafiklerine tooltips, data
  labels eklemeyi ve chart type değiştirmeyi öğrenin – etkileşimli, export‑ready grafikler
  oluşturmayı ve web dashboards için hazırlamayı gösteren ayrıntılı, adım adım rehber.
og_image_alt: 'Developer guide: Adding tooltips and data labels to Excel charts with
  Aspose.Cells for Java'
og_title: Java'da Excel grafiklerine tooltips ve data labels ekleme
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Learn how to add tooltips, data labels, and change chart type in Excel
    charts using Aspose.Cells for Java – step‑by‑step guide with interactive examples.
  headline: How to add tooltips and data labels to Excel charts in Java
  type: TechArticle
- questions:
  - answer: You need to create a new chart with the desired `ChartType`. Aspose.Cells
      does not provide an in‑place type conversion, so remove the old chart and add
      a new one.
    question: How can I change the chart type after it’s created?
  - answer: Yes. Use the `DataLabel` properties such as `setFontSize`, `setFontColor`,
      and `setBackgroundColor` to style the tooltip text.
    question: Can I customize the appearance of tooltips?
  - answer: Export the workbook to an HTML or XLSX file and use JavaScript on the
      client side to capture click events on chart elements.
    question: How do I handle user interactions in a web application?
  - answer: Visit the [Aspose.Cells Java API Reference](https://reference.aspose.com/cells/java/)
      for a full list of chart‑related classes and methods.
    question: Where can I find more examples and documentation?
  type: FAQPage
second_title: Aspose.Cells Java Excel Processing API
tags:
- Aspose.Cells
- Java chart
- Excel interactivity
- tooltips
- data labels
title: Java'da Excel grafiklerine tooltips ve data labels ekleme
url: /tr/java/advanced-excel-charts/chart-interactivity/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Excel grafiğine veri etiketleri ekleyin ve grafik türünü değiştirin – Aspose.Cells Java

Etkileşimli grafikler Excel raporlarınıza yeni bir içgörü seviyesi kazandırır ve **how to add tooltips** bilgiyi anında okunabilir kılar. Bu öğreticide **add data labels to Excel chart**, **change the chart type** nasıl yapılacağını ve Aspose.Cells ile etkileşimli Java çözümleri oluşturmayı öğreneceksiniz. Ayrıca araç ipuçları eklemeyi ve izleyicilerinizin veriyi derinlemesine keşfetmesi için basit bir drill‑down bağlantısı eklemeyi de göstereceğiz.

## Hızlı cevaplar
- **What library is used?** Aspose.Cells for Java  
- **Can I change the chart type?** Yes – just modify the `ChartType` enum when you create the chart.  
- **How do I add tooltips to a chart?** Use the data‑label API (`setHasDataLabels(true)`) and enable value display.  
- **Is drill‑down supported?** You can attach hyperlinks to data points for basic drill‑down behavior.  
- **Prerequisites?** Java IDE, Aspose.Cells JAR, and an Excel file with sample data.

## Araç ipuçları ekleme nedir?
**How to add tooltips**, bir Excel grafiğinde veri noktasının değerini veya özel bilgiyi gösteren fareyle üzerine gelindiğinde metin etkinleştirme sürecidir. Aspose.Cells'te bu, grafiğin veri‑etiket ayarlarıyla sağlanır. Araç ipuçları, kullanıcıların grafiği karıştırmadan veriyi hızlıca anlamalarına yardımcı olur ve yazı tipi, renk ve biçim için özelleştirilebilir.

## Aspose.Cells ile etkileşimli grafikler neden kullanılmalı?
Aspose.Cells **50+ giriş ve çıkış formatını**—XLSX, CSV, PDF ve HTML dahil—destekler ve tüm dosyayı belleğe yüklemeden **1 000'den fazla sayfa** içeren çalışma kitaplarını işleyebilir, kurumsal raporlama için hızlı, sunucu‑tarafı grafik üretimi sağlar. Etkileşimli grafikler ayrıca hiperlink eklemeye, dinamik veri güncellemelerine ve web‑uyumlu formatlara dışa aktarmaya izin verir, bu da onları panolar ve raporlama portalları için ideal kılar.

## Önkoşullar
Başlamadan önce aşağıdakilere sahip olduğunuzdan emin olun:

- Java Geliştirme Ortamı (JDK 8+ önerilir)  
- Aspose.Cells for Java kütüphanesi (download from the [Aspose.Cells for Java download page](https://releases.aspose.com/cells/java/))  
- Görselleştirmek istediğiniz verileri içeren örnek bir çalışma kitabı (`data.xlsx`)

## Adım 1: Java projenizi kurma
1. Favori IDE'nizde (IntelliJ IDEA, Eclipse vb.) yeni bir Java projesi oluşturun.  
2. Aspose.Cells JAR dosyasını projenizin derleme yoluna veya Maven/Gradle bağımlılıklarına ekleyin.

## Adım 2: Verileri yükleme
Grafiklerle çalışmak için önce bir çalışma kitabının belleğe yüklenmesi gerekir.

`Workbook` sınıfı bir Excel dosyasını temsil eder ve `Worksheet` bu dosya içindeki tek bir sayfayı temsil eder.

```java
// Load the Excel file
Workbook workbook = new Workbook("data.xlsx");
Worksheet worksheet = workbook.getWorksheets().get(0);
```

## Aspose.Cells'te grafik türünü nasıl değiştirirsiniz?
İstenen `ChartType` enum'ı ile yeni bir grafik oluşturun; Aspose.Cells mevcut bir grafiğin türünü yerinde değiştirmez, bu yüzden doğru türde yeni bir grafik eklemeli ve isteğe bağlı olarak eskiyi kaldırmalısınız. Bu yaklaşım, tüm seriler ve eksenlerin yeni görsel temsile uygun şekilde yeniden oluşturulmasını garanti eder.

## Adım 3: Grafik oluşturma (ve türünü değiştirme)
Analizinize uygun herhangi bir grafik türünü seçebilirsiniz. Aşağıda bir **column chart** oluşturuyoruz, ancak `ChartType` enum'ını değiştirerek kolayca çizgi, pasta veya çubuk grafikine geçebilirsiniz.

`Chart` nesnesi, çalışma sayfasındaki verinin görsel temsili için yapılandırma yöntemleri sağlar.

```java
// Create a column chart
int chartIndex = worksheet.getCharts().add(ChartType.COLUMN, 5, 0, 15, 5);
Chart chart = worksheet.getCharts().get(chartIndex);
```

> **Pro tip:** **Excel grafik türünü değiştirmek** için `ChartType.COLUMN` yerine `ChartType.LINE`, `ChartType.PIE` vb. kullanın.

## Excel grafiğine araç ipuçları nasıl eklenir?
Grafiğinizi yükleyin, veri etiketlerini etkinleştirin ve `showValue` bayrağını ayarlayın. Böylece bir kullanıcı işlenmiş Excel dosyasında veya HTML görünümünde bir veri noktasının üzerine geldiğinde araç ipucu temel hücre değerini gösterir. Ayrıca araç ipucunun yazı tipi, renk ve arka planını rapor stilinize göre özelleştirebilirsiniz.

`DataLabel` sınıfı, aynı zamanda araç ipuçları olarak da işlev gören veri etiketlerinin görünüm ve içeriğini kontrol eder.

```java
// Enable tooltips for data points
chart.getNSeries().get(0).getPoints().setHasDataLabels(true);
chart.getNSeries().get(0).getPoints().getDataLabels().setShowValue(true);
```

## Adım 4: Etkileşim ekleme

### 4.1. Araç ipuçları ekleme (add tooltips to chart)
Araç ipuçları, kullanıcı bir veri noktasının üzerine geldiğinde görünür. Aşağıdaki kod veri etiketlerini etkinleştirir ve değeri araç ipucu olarak gösterir.

```java
// Enable data labels for data points
chart.getNSeries().get(0).getPoints().setHasDataLabels(true);
chart.getNSeries().get(0).getPoints().getDataLabels().setShowLabelAsDataCallout(true);
```

### 4.2. Veri etiketleri ekleme – **add data labels to excel chart**
Veri etiketleri, grafiğin kendisinde kalıcı bir görsel ipucu sağlar. Daha iyi okunabilirlik için bunları açıklama balonları olarak gösterebilirsiniz.

`DataLabel` sınıfı, her seri üzerindeki etiketlerin görünümünü kontrol eder. `setHasDataLabels(true)` çağırarak ve `setShowValue(true)` gibi özellikleri yapılandırarak sayısal değeri doğrudan grafiğe yerleştirirsiniz; bu, herhangi bir etkileşim olmadan anında görünür hâle getirir. Ek seçenekler, seri adlarını, yüzde değerlerini veya özel metinleri göstererek daha zengin bir bağlam sağlar.

> **Neden veri etiketleri eklenir?** Veri etiketlerini doğrudan grafiğe dahil etmek, kullanıcıların üzerine gelmesi veya değerleri tahmin etmesi ihtiyacını ortadan kaldırır, rapor netliğini artırır.

### 4.3. Drill‑down uygulama (veri noktasına hiperlink)
Drill‑down yeteneği eklemenin basit bir yolu, belirli bir noktaya bir hiperlink eklemektir. Noktaya tıklamak, ayrıntılı bilgiler içeren bir web sayfasını açar.

`Hyperlink` sınıfı, bir grafik öğesine tıklanabilir bir bağlantı ekler ve drill‑down gezinmesini etkinleştirir.

```java
// Add a hyperlink to a data point
String url = "https://example.com/data-details";
chart.getNSeries().get(0).getPoints().get(0).getHyperlinks().add(url);
```

## Excel grafiğine veri etiketleri nasıl eklenir?
`DataLabel` sınıfı, her seri üzerindeki etiketlerin görünümünü kontrol eder. `setHasDataLabels(true)` çağırarak ve `setShowValue(true)` gibi özellikleri ayarlayarak sayısal değeri doğrudan grafiğe yerleştirirsiniz; bu, herhangi bir etkileşim olmadan anında görünür hâle getirir. Ek seçenekler, seri adlarını, yüzde değerlerini veya özel metinleri göstererek daha zengin bir bağlam sağlar.

## Adım 5: Çalışma kitabını kaydetme
Grafiği yapılandırdıktan sonra, etkileşimli özelliklerin çıktı dosyasında saklanması için çalışma kitabını kalıcı hale getirin.

`workbook.save` çağrısı, değiştirilmiş çalışma kitabını seçilen formatta bir dosyaya yazar.

```java
// Save the workbook
workbook.save("interactive_chart_output.xlsx");
```

## Yaygın sorunlar ve çözümler

| Sorun | Çözüm |
|-------|----------|
| **Araç ipuçları görünmüyor** | `setHasDataLabels(true)`'in `setShowValue(true)` yapılandırılmadan önce çağrıldığından emin olun. |
| **Hiperlink tıklanabilir değil** | Çıktı formatının hiperlinkleri desteklediğini doğrulayın (ör. XLSX, CSV değil). |
| **Grafik türü değişmiyor** | Grafik eklerken doğru `ChartType` enum'ını değiştirdiğinizi iki kez kontrol edin. |

## Sıkça sorulan sorular

**S: Bir grafik oluşturulduktan sonra grafik türünü nasıl değiştirebilirim?**  
**C:** İstenen `ChartType` ile yeni bir grafik oluşturmanız gerekir. Aspose.Cells yerinde tip dönüşümü sağlamaz, bu yüzden eski grafiği kaldırıp yenisini ekleyin.

**S: Araç ipuçlarının görünümünü özelleştirebilir miyim?**  
**C:** Evet. `DataLabel` özelliklerini, örneğin `setFontSize`, `setFontColor` ve `setBackgroundColor` kullanarak araç ipucu metnini biçimlendirebilirsiniz.

**S: Bir web uygulamasında kullanıcı etkileşimlerini nasıl yönetirim?**  
**C:** Çalışma kitabını HTML veya XLSX dosyasına dışa aktarın ve istemci tarafında JavaScript kullanarak grafik öğelerindeki tıklama olaylarını yakalayın.

**S: Daha fazla örnek ve belgeyi nerede bulabilirim?**  
**C:** Grafik‑ile ilgili sınıflar ve yöntemlerin tam listesi için [Aspose.Cells Java API Reference](https://reference.aspose.com/cells/java/) adresini ziyaret edin.

## Sonuç

Artık **add data labels to Excel chart**, **change Excel chart type**, **create interactive chart Java** çözümlerini nasıl yapacağınızı ve Aspose.Cells for Java kullanarak bunları araç ipuçları, veri etiketleri ve drill‑down hiperlinkleriyle nasıl zenginleştireceğinizi biliyorsunuz. Bu iyileştirmeler, Excel raporlarınızı son kullanıcılar için çok daha çekici ve içgörülü hâle getirir.

---

**Son Güncelleme:** 2026-12-28  
**Test Edilen Versiyon:** Aspose.Cells for Java 24.12  
**Yazar:** Aspose

## İlgili öğreticiler

- [Aspose.Cells for Java kullanarak Excel Grafiklerini ve Veri Etiketlerini Değiştirme](/cells/java/charts-graphs/aspose-cells-java-modify-excel-charts-data-labels/)
- [Aspose.Cells Java ile Excel Grafik Eksen Etiketlerini Çıkarma: Kapsamlı Rehber](/cells/java/charts-graphs/aspose-cells-java-excel-chart-axis-labels/)
- [Aspose.Cells for Java ile Excel'de Balon Grafikler Oluşturma: Adım Adım Kılavuz](/cells/java/charts-graphs/aspose-cells-java-create-bubble-charts/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}