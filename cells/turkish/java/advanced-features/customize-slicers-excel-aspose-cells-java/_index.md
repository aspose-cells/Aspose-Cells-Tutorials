---
date: '2026-12-05'
description: Aspose.Cells for Java kullanarak Excel'e dilimleyici eklemeyi ve yenilemeyi
  öğrenin; Maven kurulumu, dilimleyici özelleştirmesi ve dinamik yenileme konularını
  kapsar.
keywords:
- how to add slicer
- customize excel slicer
- maven aspose cells
- refresh excel slicer
- dynamic excel slicer
lastmod: '2026-12-05'
og_description: Aspose.Cells for Java kullanarak Excel'e dilimleyici eklemeyi ve yenilemeyi
  öğrenin; Maven kurulumu, dilimleyici özelleştirmesi ve dinamik yenileme adımlarını
  içerir.
og_image_alt: Step‑by‑step guide for adding and refreshing Excel slicers with Aspose.Cells
  Java SDK
og_title: Aspose.Cells for Java ile Excel'e dilimleyici ekleme
schemas:
- author: Aspose
  dateModified: '2026-12-05'
  description: Learn how to add slicer to Excel and refresh it using Aspose.Cells
    for Java, covering Maven setup, slicer customization, and dynamic refresh.
  headline: How to add slicer to Excel with Aspose.Cells for Java
  type: TechArticle
- description: Learn how to add slicer to Excel and refresh it using Aspose.Cells
    for Java, covering Maven setup, slicer customization, and dynamic refresh.
  name: How to add slicer to Excel with Aspose.Cells for Java
  steps:
  - name: '**Java Development Kit** – JDK 8 or newer installed.'
    text: '**Java Development Kit** – JDK 8 or newer installed.'
  - name: '**Maven** – for dependency management (or Gradle if you prefer).'
    text: '**Maven** – for dependency management (or Gradle if you prefer).'
  - name: '**Aspose.Cells for Java** – either a free trial or a licensed version.'
    text: '**Aspose.Cells for Java** – either a free trial or a licensed version.'
  - name: '**Basic Java knowledge** – you should be comfortable creating Maven projects
      and running Java applications.'
    text: '**Basic Java knowledge** – you should be comfortable creating Maven projects
      and running Java applications.'
  - name: Retrieve the `Worksheet` that contains the table.
    text: Retrieve the `Worksheet` that contains the table.
  - name: Call `worksheet.getSlicers().add()` with the table name and column you want
      to filter.
    text: Call `worksheet.getSlicers().add()` with the table name and column you want
      to filter.
  - name: Adjust properties such as `setTop`, `setLeft`, `setHeight`, `setWidth`,
      and `setTitle`.
    text: Adjust properties such as `setTop`, `setLeft`, `setHeight`, `setWidth`,
      and `setTitle`.
  - name: '**Data analysis portals** – Provide analysts with one‑click filters that
      mirror the underlying data model.'
    text: '**Data analysis portals** – Provide analysts with one‑click filters that
      mirror the underlying data model.'
  - name: '**Automated reporting pipelines** – Generate daily dashboards where slicers
      are pre‑positioned and titled for executive consumption.'
    text: '**Automated reporting pipelines** – Generate daily dashboards where slicers
      are pre‑positioned and titled for executive consumption.'
  - name: '**Embedded Excel dashboards** – When Excel files are embedded in SharePoint
      or Teams, slicers let users explore data without leaving the host application.'
    text: '**Embedded Excel dashboards** – When Excel files are embedded in SharePoint
      or Teams, slicers let users explore data without leaving the host application.'
  type: HowTo
- questions:
  - answer: Add a slicer to Excel and refresh its view programmatically.
    question: What is the main goal?
  - answer: Aspose.Cells for Java (available via Maven).
    question: Which library provides the API?
  - answer: Yes—a commercial license is required; a free trial works for evaluation.
    question: Do I need a license for production?
  - answer: JDK 8 or higher.
    question: Which Java versions are supported?
  - answer: Absolutely—just add the Aspose.Cells dependency shown below.
    question: Can I use this in a Maven project?
  type: FAQPage
tags:
- add slicer to excel
- aspose.cells
- java excel automation
title: Aspose.Cells for Java ile Excel'e dilimleyici ekleme
url: /tr/java/advanced-features/customize-slicers-excel-aspose-cells-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Cells for Java ile Excel dilimleyici özelleştirmesinde ustalaşma

## Giriş

Kullanıcıların büyük veri tablolarını sezgisel bir şekilde filtrelemelerini sağlamak istediğinizde, **Excel'e dilimleyici eklemek** en görsel çözümdür. Birçok kurumsal raporda dilimleyicinin otomatik olarak oluşturulması, konumlandırılması ve yenilenmesi gerekir, böylece çalışma kitabı her zaman en yeni verileri yansıtır. Bu öğreticide **Excel'e dilimleyici ekleme** ve Aspose.Cells for Java kullanarak senkronize tutma adımlarını göstereceğiz. Maven bağımlılığı kurulumundan çalışma kitabının kaydedilmesine kadar her şeyi, gerçek dünya raporlama senaryoları için pratik ipuçlarıyla göreceksiniz.

**Öğrenecekleriniz**

- Aspose.Cells Maven paketini kurma ve yapılandırma  
- Bir dilimleyici oluşturma, boyutunu, başlığını ve konumunu ayarlama  
- Veri değişikliklerinden sonra dilimleyiciyi programlı olarak yenileme  
- Büyük çalışma kitapları için performansı optimize etme  

Excel panolarınızı etkileşimli hâle getirmeye hazır mısınız? Hadi başlayalım.

## Hızlı yanıtlar
- **Ana hedef nedir?** Excel'e bir dilimleyici eklemek ve görünümünü programlı olarak yenilemek.  
- **API hangi kütüphane tarafından sağlanıyor?** Aspose.Cells for Java (Maven üzerinden temin edilebilir).  
- **Üretim ortamında lisans gerekli mi?** Evet—ticari bir lisans gereklidir; değerlendirme için ücretsiz deneme sürümü kullanılabilir.  
- **Hangi Java sürümleri destekleniyor?** JDK 8 veya üzeri.  
- **Bunu bir Maven projesinde kullanabilir miyim?** Kesinlikle—aşağıda gösterilen Aspose.Cells bağımlılığını eklemeniz yeterli.

## “add slicer to excel” nedir?

Dilimleyici, kullanıcıların tek bir tıklama ile tablo verilerini filtrelemesini sağlayan etkileşimli bir düğme‑stili denetimdir. Excel'e dilimleyici eklemek, son kullanıcıya filtre iletişim kutusunu açmadan verileri dilimleme ve dilimleme imkanı sunar. **Aspose.Cells, Java kodundan tamamen dilimleyiciler oluşturmanıza ve stil vermenize olanak tanır**, bu da otomatik rapor oluşturma ve toplu işleme için mükemmeldir.

## Aspose.Cells ile dilimleyicileri neden özelleştirmelisiniz?

Tam programatik kontrol, tutarlı marka kimliği ve **dinamik güncellemeler** gerektiğinde dilimleyicileri özelleştirmelisiniz. Aspose.Cells **50+ dosya formatını** destekler ve **1 milyondan fazla satır** içeren çalışma kitaplarını tüm dosyayı belleğe yüklemeden işleyebilir; bu da büyük ölçekli raporlama hatları için idealdir. Özelleştirilmiş dilimleyiciler ayrıca şunları sağlar:

- Renk ve yazı tiplerini kurumsal stil kılavuzlarıyla hizalama  
- Çalışma sayfasında dilimleyicileri tam konumlandırarak şık düzenler oluşturma  
- Veri yenilemelerinden sonra dilimleyicileri otomatik yenileyerek panoların doğruluğunu koruma  

## Önkoşullar

Başlamadan önce şunların yüklü olduğundan emin olun:

1. **Java Development Kit** – JDK 8 veya daha yeni bir sürüm.  
2. **Maven** – bağımlılık yönetimi için (isteğe bağlı olarak Gradle da kullanılabilir).  
3. **Aspose.Cells for Java** – ücretsiz deneme sürümü ya da lisanslı sürüm.  
4. **Temel Java bilgisi** – Maven projeleri oluşturma ve Java uygulamaları çalıştırma konusunda rahat olmalısınız.

## Aspose.Cells for Java'ı kurma

### Maven Aspose.Cells bağımlılığı

`pom.xml` dosyanızdaki `<dependencies>` öğesi içine aşağıdaki kodu ekleyin:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>25.3</version>
    <classifier>jdk17</classifier>
</dependency>
```

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>25.3</version>
</dependency>
```

### Gradle yapılandırması

Gradle kullanıyorsanız, `build.gradle` dosyanıza şu satırı ekleyin:

```groovy
implementation 'com.aspose:aspose-cells:25.3:jdk17'
```

```gradle
compile(group: 'com.aspose', name: 'aspose-cells', version: '25.3')
```

### Lisans edinimi

Aspose.Cells'in özelliklerini keşfetmek için **ücretsiz deneme** sürümüyle başlayın:

- [Free Trial](https://releases.aspose.com/cells/java/)  

Üretim ortamı için bir lisans satın alın ya da geçici bir lisans talep edin:

- [Purchase](https://purchase.aspose.com/buy)  
- [Temporary License](https://purchase.aspose.com/temporary-license/)

### Temel başlatma

Bağımlılığı ekledikten sonra çalışma kitaplarıyla çalışmaya başlayabilirsiniz. İlk adım, bir `License` nesnesi oluşturmak (eğer lisans dosyanız varsa) ve ardından bir çalışma kitabı yüklemektir:

```java
import com.aspose.cells.*;

public class SlicerDemo {
    public static void main(String[] args) throws Exception {
        // Apply license if you have one
        License license = new License();
        license.setLicense("Aspose.Cells.lic");

        // Load an existing workbook
        Workbook workbook = new Workbook("input.xlsx");
        // Your code will continue here...
    }
}
```

```java
import com.aspose.cells.Workbook;
```

## Aspose.Cells for Java ile Excel'e dilimleyici ekleme

Çalışma kitabını yükleyin, filtrelemek istediğiniz tabloyu bulun ve ardından dilimleyici‑oluşturma API'sini çağırın. Bu doğrudan cevap, iki satır kodla temel adımları açıklar: hedef sütun adıyla `Slicer` nesnesini örnekleyin ve çalışma sayfasına ekleyin. Ardından görsel özelliklerini ayarlayabilirsiniz.

### Çalışma kitabınızı yükleme ve erişme

`Workbook`, Aspose.Cells'in bellekteki tek bir Excel dosyasını temsil eden üst‑seviye nesnesidir. Bir `Workbook` örneğine sahip olduğunuzda, çalışma sayfaları, tablolar ve dilimleyiciler üzerinde çalışabilirsiniz.

```java
// Load sample Excel file containing a table.
Workbook workbook = new Workbook("sampleCreateSlicerToExcelTable.xlsx");

// Access first worksheet.
Worksheet worksheet = workbook.getWorksheets().get(0);
```

### Dilimleyicileri ekleme ve özelleştirme

`Slicer` sınıfı, bir dilimleyici oluşturma, konum, boyut, başlık ve görünürlük ayarlama yöntemleri sunar. Tipik iş akışı aşağıdaki gibidir:

1. Tabloyu içeren `Worksheet` nesnesini alın.  
2. Filtrelemek istediğiniz tablo adı ve sütun adıyla `worksheet.getSlicers().add()` metodunu çağırın.  
3. `setTop`, `setLeft`, `setHeight`, `setWidth` ve `setTitle` gibi özellikleri ayarlayın.  

```java
// Access the first table in the worksheet.
ListObject table = worksheet.getListObjects().get(0);

// Add a slicer for the first column.
int idx = worksheet.getSlicers().add(table, 0, "H5");
Slicer slicer = worksheet.getSlicers().get(idx);
```

#### Konumlandırma

Dilimleyicinin nerede görüneceğini, üst‑sol koordinatlarını (puan cinsinden) ayarlayarak kontrol edebilirsiniz. Örneğin, `slicer.setTop(50); slicer.setLeft(300);` kodu, dilimleyiciyi çalışma sayfasının üst kenarından 50 puan, sol kenarından 300 puan uzaklıkta konumlandırır.

```java
slicer.setPlacement(PlacementType.FREE_FLOATING); // Free-floating placement
```

#### Boyut ve başlık

Dilimleyicinin görsel alanı yükseklik ve genişlik ile tanımlanır. `slicer.setHeight(150); slicer.setWidth(200);` kodu, tıklamayı kolaylaştıracak kadar büyük bir alan oluşturur. Üstteki başlık, `slicer.setTitle("Region");` ile ayarlanarak kullanıcıya dilimleyicinin neyi kontrol ettiğini açıklar.

```java
slicer.setRowHeightPixel(50);
slicer.setWidthPixel(500);
slicer.setTitle("Aspose");
slicer.setAlternativeText("Alternate Text");
```

#### Görünürlük ve kilitleme

Dilimleyiciyi geçici olarak gizlemek ya da kullanıcıların hareket ettirmesini engellemek isterseniz, sırasıyla `slicer.setVisible(false);` veya `slicer.setLocked(true);` metodlarını çağırın. Bu özellikler, daha sonra salt‑okunur dosyalar olarak dağıtılan raporlar için faydalıdır.

```java
slicer.setPrintable(false); // Do not include slicer in prints
slicer.setLocked(false);    // Allow edits to the slicer
```

## Excel dilimleyicisini yenileme

Verileri değiştirdikten veya dilimleyici özelliklerini güncelledikten sonra **Excel dilimleyicisini yenilemeniz** gerekir; böylece görsel en son durumu yansıtır. Değiştirdiğiniz her dilimleyici için `slicer.refresh();` metodunu çağırın. Bu tek metod, filtre düğmelerini yeniden hesaplar ve bağlı tabloyu kullanıcıların Excel'i açmasına gerek kalmadan günceller.

```java
slicer.refresh();
```

## Çalışma kitabınızı kaydetme

Tüm özelleştirmeler tamamlandığında, çalışma kitabını istediğiniz formatta kaydedin. Aspose.Cells, XLSX, XLS, CSV, PDF ve daha fazlasına yazabilir. `workbook.save("output.xlsx", SaveFormat.XLSX);` kodu, dilimleyici işlevselliğini koruyan standart bir Excel dosyası oluşturur.

```java
workbook.save("outputChangeSlicerProperties.xlsx", SaveFormat.XLSX);
```

## Pratik uygulamalar

Dilimleyici özelleştirme aşağıdaki gerçek‑dünya senaryolarında öne çıkar:

1. **Veri analiz portalları** – Analistlere, temel veri modelini yansıtan tek‑tık filtreler sunar.  
2. **Otomatik raporlama hatları** – Üst yöneticilerin tüketimi için ön‑konumlandırılmış ve başlıklı dilimleyicilerle günlük panolar üretir.  
3. **Gömülü Excel panoları** – Excel dosyaları SharePoint veya Teams içinde gömülü olduğunda, dilimleyiciler kullanıcıların ana uygulamadan çıkmadan verileri keşfetmesini sağlar.  

## Performans değerlendirmeleri

Büyük çalışma kitapları veya çok sayıda dilimleyiciyle çalışırken şu en iyi uygulamaları aklınızda bulundurun:

- **Bellek yönetimi** – İşiniz bittiğinde `workbook.dispose();` ile çalışma kitabı nesnelerini serbest bırakın, böylece yerel bellek boşaltılır.  
- **Toplu özellik güncellemeleri** – Tüm dilimleyici özelliklerini önce değiştirin, ardından tek seferde `refresh()` çağırın; bu, tekrar eden yeniden hesaplamaları önler.  
- **Seçimli yenileme** – Yalnızca alt veri seti değişen dilimleyicileri yenileyin; bu, yoğun yük senaryolarında CPU kullanımını %40’a kadar azaltır.  

## Sıkça sorulan sorular

**S:** Dilimleyici eklerken hatalar alırsam ne yapmalıyım?  
**C:** Çalışma sayfasının geçerli bir Excel tablosu (ListObject) içerdiğini doğrulayın. Dilimleyici API'si yalnızca tablolarla çalışır, ham aralıklarla değil.

**S:** Kullanıcı girdisine göre dilimleyicileri dinamik olarak değiştirebilir miyim?  
**C:** Evet—basit bir UI (ör. Java Swing iletişim kutusu) aracılığıyla filtre değerlerini toplayın, ardından `slicer.setSelectedItems(...)` ve `slicer.refresh();` çağırın.

**S:** Dilimleyici özelleştirirken yaygın tuzaklar nelerdir?  
**C:** Özellik değişikliklerinden sonra `slicer.refresh()` çağırmamayı unutmak, görselin güncel olmamasına yol açar. Ayrıca, özel karakter içeren sütun adları kaçış gerektirebilir.

**S:** Birden çok dilimleyici içeren büyük Excel dosyalarını nasıl yönetirim?  
**C:** Aspose.Cells'in akış API'sini (`WorkbookFactory.create(InputStream, LoadOptions)`) kullanarak yalnızca gerekli bölümleri yükleyin ve dilimleyicileri seçici olarak yenileyin.

**S:** Yardım alabileceğim bir destek var mı?  
**C:** Kesinlikle—[Aspose Destek Forumları](https://forum.aspose.com/c/cells/9) üzerinden ürün ekibi ve topluluktan yardım alabilirsiniz.

## Kaynaklar
- **Dokümantasyon:** [Aspose.Cells Java Documentation](https://reference.aspose.com/cells/java/)  
- **İndirme:** [Aspose.Cells Java Releases](https://releases.aspose.com/cells/java/)  
- **Satın alma ve lisanslama:** [Buy Aspose Cells](https://purchase.aspose.com/buy)  
- **Deneme & lisans:** [Free Trial](https://releases.aspose.com/cells/java/) | [Temporary License](https://purchase.aspose.com/temporary-license/)

Aspose.Cells for Java ile Excel dilimleyici özelleştirmesinde ustalaşma yolculuğunuza başlayın ve veri sunumlarınızı bir üst seviyeye taşıyın!

---

**Son Güncelleme:** 2026-12-05  
**Test Edilen Versiyon:** Aspose.Cells 25.3 for Java  
**Yazar:** Aspose

## İlgili Eğitimler

- [Save Excel File Java & Update Slicers Using Aspose.Cells for Java](/cells/java/advanced-features/update-slicers-java-excel-aspose-cells/)
- [How To Refresh Excel Workbooks In Java Using Aspose Cells](/cells/java/calculation-engine/how-to-refresh-excel-workbooks-in-java-using-aspose-cells/)
- [How to Use Aspose.Cells for Java – Add a Button to Excel](/cells/java/automation-batch-processing/create-excel-workbook-button-aspose-cells-java/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}