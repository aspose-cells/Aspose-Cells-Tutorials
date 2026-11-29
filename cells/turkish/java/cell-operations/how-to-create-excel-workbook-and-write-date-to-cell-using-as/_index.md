---
category: general
date: 2026-11-28
description: Aspose.Cells ile Excel çalışma kitabı oluşturmayı ve hücreye tarih yazmayı
  öğrenin. Bu adım adım kılavuz, Aspose'u Japon era tarihlerini ayrıştırmak için nasıl
  kullanacağınızı gösterir.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook
- write date to cell
- how to use aspose
language: tr
lastmod: 2026-11-28
og_description: Aspose.Cells kullanarak bir Excel çalışma kitabı oluşturun ve hücreye
  tarih yazın. Japon era tarihlerini ayrıştırmak ve dosyayı kaydetmek için bu eksiksiz
  Java örneğini izleyin.
og_image_alt: Screenshot of Java code that creates an Excel workbook and writes a
  Japanese era date into a cell using Aspose.Cells
og_title: Aspose.Cells ile Excel çalışma kitabı oluşturun ve hücreye tarih yazın –
  Java rehberi
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to create excel workbook and write date to cell with Aspose.Cells.
    This step‑by‑step guide shows how to use Aspose to parse Japanese era dates.
  headline: How to create excel workbook and write date to cell using Aspose.Cells
    in Java
  type: TechArticle
tags:
- Aspose.Cells
- Java Excel
- Date parsing
title: Aspose.Cells kullanarak Java'da Excel çalışma kitabı oluşturma ve hücreye tarih
  yazma
url: /tr/java/cell-operations/how-to-create-excel-workbook-and-write-date-to-cell-using-as/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java'da Aspose.Cells kullanarak Excel çalışma kitabı oluşturma ve hücreye tarih yazma

Programlı olarak **create excel workbook** oluşturmanız gerekiyorsa, bu öğretici tam olarak nasıl yapılacağını gösterir. Japon dönemi tarihini ayrıştıran ve ortaya çıkan `DateTime` değerini bir çalışma sayfası hücresine yazan eksiksiz bir Java örneği göreceksiniz. Kılavuzun sonunda, Aspose.Cells kullanan herhangi bir Java projesinde çözümü çoğaltabilecek durumda olacaksınız.

Kılavuz, ihtiyacınız olan her şeyi kapsar: gerekli bağımlılıklar, kültüre özgü ayrıştırma, hücreye yazma ve dosyayı kaydetme. Harici referanslara gerek yok—sadece kodu kopyalayın, dosya yolunu ayarlayın ve çalıştırın.

## Önkoşullar

Başlamadan önce şunların yüklü olduğundan emin olun:

* Java Development Kit (JDK) 8 veya daha yeni bir sürüm.
* Aspose.Cells for Java 23.9 (veya en son sürüm) sınıf yolunuzda.
* Java sözdizimi ve Maven/Gradle (veya manuel jar yönetimi) hakkında temel bilgi.

Bu öğeler, kodun ek bir yapılandırma olmadan derlenip çalışmasını sağlar.

## Adım 1: Aspose.Cells kütüphanesini kurun

Aspose.Cells bağımlılığını yapı dosyanıza ekleyin. Maven için şunu ekleyin:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.9</version>
</dependency>
```

Gradle tercih ediyorsanız, şunu ekleyin:

```gradle
implementation 'com.aspose:aspose-cells:23.9'
```

Kütüphaneyi eklemek, daha sonra kullanılacak `Workbook`, `Cells`, `DateTime` ve `CultureInfo` sınıflarına erişim sağlar.

## Adım 2: Excel çalışma kitabını oluşturun

İlk uygulanabilir adım, bellekte **create excel workbook** oluşturmaktır. Bu nesne, tüm elektronik tablo dosyasını temsil eder.

```java
import com.aspose.cells.*;

public class JapaneseEraParse {
    public static void main(String[] args) throws Exception {
        // Create a new workbook instance
        Workbook workbook = new Workbook();

        // Access the cells collection of the first worksheet
        Cells cells = workbook.getWorksheets().get(0).getCells();
```

`Workbook()` varsayılan bir çalışma sayfası ile boş bir Excel dosyası oluşturur. `cells`e erişerek değerleri doğrudan okuyabilir veya yazabilirsiniz.

## Adım 3: Japon dönemi tarihini tanımlayın ve ayrıştırın

Aspose.Cells, `ja-JP` kültür kodunu kullanarak Japon dönemi formatlarını yorumlayabilir. `"jjjj/MM/dd"` deseni, dönem sembolünü (ör. Reiwa için `R`) Gregoryen tarihe eşler.

```java
        // Japanese era date string – Reiwa year 3, April 1
        String eraDate = "R3/04/01";

        // Parse the string using the Japanese culture format
        DateTime parsedDate = DateTime.parse(
                eraDate,
                "jjjj/MM/dd",
                CultureInfo.getCultureInfo("ja-JP")
        );
```

`DateTime.parse` Aspose `DateTime` nesnesi döndürür; bu nesne elektronik tablo motoru tarafından anlaşılır. Doğru kültürü kullanmak, manuel dönüşüm mantığını ortadan kaldırır ve bir‑bir‑bir hataları önler.

## Adım 4: Tarihi hücreye yazın

Şimdi **write date to cell** A1 hücresine yazacaksınız. Aspose, bir `DateTime` örneği gönderdiğinizde hücreyi otomatik olarak tarih olarak biçimlendirir.

```java
        // Write the parsed DateTime value into cell A1
        cells.get("A1").putValue(parsedDate);
```

`putValue` veri tipini algılar ve uygun Excel sayı biçimini uygular. Özel bir görüntüleme biçimi istiyorsanız, bu adımdan sonra hücrenin stilini değiştirebilirsiniz.

## Adım 5: Çalışma kitabını diske kaydedin

Son olarak, çalışma kitabını fiziksel bir dosyaya kalıcı hale getirin. `YOUR_DIRECTORY` ifadesini makinenizdeki gerçek bir yol ile değiştirin.

```java
        // Save the workbook as an .xlsx file
        workbook.save("YOUR_DIRECTORY/JapaneseEra.xlsx");
    }
}
```

Program tamamlandığında, `JapaneseEra.xlsx` dosyası A1 hücresinde ayrıştırılmış tarihi içerir. Excel’de dosyayı açtığınızda Japon dönemi tarihinin Gregoryen karşılığı gösterilir.

## Tam, çalıştırılabilir örnek

Tüm parçaları bir araya getirdiğinizde, bağımsız bir program elde edersiniz:

```java
import com.aspose.cells.*;

public class JapaneseEraParse {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new workbook and access the first worksheet's cells
        Workbook workbook = new Workbook();
        Cells cells = workbook.getWorksheets().get(0).getCells();

        // Step 2: Define a Japanese era date string (e.g., "R3/04/01")
        String eraDate = "R3/04/01";

        // Step 3: Parse the era date using the Japanese culture format "jjjj/MM/dd"
        DateTime parsedDate = DateTime.parse(
                eraDate,
                "jjjj/MM/dd",
                CultureInfo.getCultureInfo("ja-JP")
        );

        // Step 4: Write the parsed DateTime value into cell A1
        cells.get("A1").putValue(parsedDate);

        // Step 5: Save the workbook to a file
        workbook.save("YOUR_DIRECTORY/JapaneseEra.xlsx");
    }
}
```

### Beklenen çıktı

* Çalıştırmanın ardından, `JapaneseEra.xlsx` belirtilen dizinde bulunur.
* Dosyayı açtığınızda **A1** hücresi **2021‑04‑01** tarihini gösterir (Reiwa 3, 1 Nisan’ın Gregoryen karşılığı).

## Bu yaklaşım neden çalışır

* **create excel workbook** – `new Workbook()` kullanmak, kalıntı meta verisi olmayan temiz bir dosya sağlar.
* **write date to cell** – `DateTime` nesnesi geçirmek, Aspose’un Excel’in dahili seri numarası dönüşümünü yönetmesini sağlar ve daha sonraki tarih hesaplamalarının doğru olmasını garantiler.
* **how to use aspose** – Kütüphanenin statik `CultureInfo.getCultureInfo` metodu, yerel‑özel ayrıştırmayı soyutlar; böylece dönem‑yıla manuel hesaplamalardan kaçınırsınız.

## Kenar durumlarını ele alma

| Situation | Recommended adjustment |
|-----------|------------------------|
| Input string uses a different era symbol (e.g., `H` for Heisei) | The same `"jjjj/MM/dd"` pattern works; Aspose recognises `H`, `R`, `S`, etc., automatically. |
| The date string is malformed | Wrap `DateTime.parse` in a try‑catch block and log `ParseException` to avoid runtime crashes. |
| You need a different display format (e.g., `dd‑MM‑yyyy`) | After `putValue`, obtain the cell’s style and set `style.setCustom("dd-MM-yyyy")`. |

## Profesyonel ipuçları

* **Reuse a single workbook instance** when generating multiple sheets; creating a workbook per sheet adds unnecessary overhead.
* **Set workbook calculation options** (`workbook.getSettings().setCalculateFormula(true)`) if you later add formulas that reference the date cell.
* **Avoid hard‑coded file paths** in production code; use `java.nio.file.Paths` to build platform‑independent paths.

## Sonraki adımlar

Artık Aspose.Cells ile **create excel workbook** ve **write date to cell** nasıl yapılacağını bildiğinize göre şunları keşfedebilirsiniz:

* Döngü içinde birden fazla dönem tarih satırı eklemek.
* Tarih aralıklarına dayalı koşullu biçimlendirme uygulamak.
* `workbook.save("output.pdf", SaveFormat.PDF)` kullanarak çalışma kitabını PDF’ye dışa aktarmak.

Bu eklemeler, **how to use aspose** konusunda daha geniş belge otomasyonu görevlerinde uzmanlığınızı derinleştirir.

---

*Programlı olarak bir Excel dosyası oluşturmayı, kültüre özgü bir tarihi ayrıştırmayı ve bunu bir çalışma sayfası hücresine kaydetmeyi tek, öz bir Java sınıfı ile öğrendiniz.*

## Sonra Ne Öğrenmelisiniz?

Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanarak yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini ustalaşmanız ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmeniz için adım‑adım açıklamalı tam çalışan kod örnekleri içerir.

- [Create an Excel Workbook using Aspose.Cells in Java: A Step‑By‑Step Guide](/cells/english/java/getting-started/create-excel-workbook-aspose-cells-java/)
- [How to create Excel workbook with Japanese era dates in Java](/cells/english/java/formatting/how-to-create-excel-workbook-with-japanese-era-dates-in-java/)
- [How to Create & Format Excel Cells Using Aspose.Cells for Java: A Step‑By‑Step Guide](/cells/english/java/formatting/aspose-cells-java-excel-automation-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}