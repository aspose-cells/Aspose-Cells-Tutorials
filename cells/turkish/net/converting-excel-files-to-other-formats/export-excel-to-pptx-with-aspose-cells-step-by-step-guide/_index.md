---
category: general
date: 2026-12-28
description: Aspose.Cells kullanarak C#'ta Excel'i PPTX'e aktarın. Bir Excel çalışma
  sayfasını dakikalar içinde düzenlenebilir şekillerle PowerPoint'e nasıl dönüştüreceğinizi
  öğrenin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to pptx
- convert excel worksheet to powerpoint
- how to export excel as powerpoint
- generate pptx from excel
language: tr
lastmod: 2026-12-28
og_description: Aspose.Cells ile C#'ta Excel'i PPTX'e dışa aktarın. Bu öğretici, bir
  Excel çalışma sayfasını PowerPoint'e dönüştürürken düzenlenebilir şekilleri ve düzeni
  korumanıza yardımcı olur.
og_image_alt: Screenshot of a PowerPoint slide generated from an Excel sheet using
  Aspose.Cells
og_title: Excel'i PPTX'e Aktar – geliştiriciler için eksiksiz C# öğreticisi
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  headline: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  name: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  steps:
  - name: '**Create a new console project**'
    text: '**Create a new console project**'
  - name: '**Add the required NuGet packages**'
    text: '**Add the required NuGet packages**'
  - name: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
    text: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
  - name: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
    text: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
  - name: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
    text: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
  - name: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
    text: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
  type: HowTo
tags:
- Aspose.Cells
- C#
- PowerPoint automation
title: Aspose.Cells ile Excel'i PPTX'e Dışa Aktarma – adım adım rehber
url: /tr/net/converting-excel-files-to-other-formats/export-excel-to-pptx-with-aspose-cells-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Cells ile Excel'i PPTX'e Dışa Aktarma – adım adım kılavuz

Excel'i **PPTX'e dışa aktarmanız** gerekiyorsa, bu kılavuz C# içinde Aspose.Cells ile nasıl yapılacağını gösterir. Satış sunumu için bir *Excel çalışma sayfasını PowerPoint'e dönüştürmek* ya da bir sunumda canlı veri yerleştirmek isteseniz, aşağıdaki adımlar düzenlenebilir metin kutuları ve şekiller içeren bir PPTX dosyası oluşturmanıza olanak tanır.

Dışa aktarma seçeneklerini nasıl yapılandıracağınızı, çalışma sayfası alanını nasıl tanımlayacağınızı ve kaynak aralıkla tamamen aynı görünüme sahip bir slayt nasıl üreteceğinizi öğreneceksiniz. Eğitim, şekil düzenlenebilirliğini koruma ve büyük aralıkları tek bir slayta sığdırma gibi yaygın sorunları da kapsar. Sonunda, herhangi bir .NET uygulamasında **Excel'den PPTX oluşturabileceksiniz**.

## Önkoşullar

* .NET 6.0 (veya .NET Framework 4.7.2+) yüklü  
* **Aspose.Cells** ve **Aspose.Slides**'in lisanslı bir kopyası (ücretsiz deneme sürümü test için çalışır)  
* Visual Studio 2022 veya C# uzantılı VS Code gibi bir IDE  
* Dışa aktarmak istediğiniz veri ve şekilleri içeren bir Excel dosyası (`input.xlsx`)  

> **Pro ipucu:** Geliştirme sırasında yol çözümleme sorunlarından kaçınmak için Excel çalışma kitabınızı projenin aynı klasöründe tutun.

## Excel'i PPTX'e Dışa Aktarma – Projeyi Kurma

1. **Yeni bir konsol projesi oluşturun**  

   ```bash
   dotnet new console -n ExcelToPptxDemo
   cd ExcelToPptxDemo
   ```

2. **Gerekli NuGet paketlerini ekleyin**  

   ```bash
   dotnet add package Aspose.Cells
   dotnet add package Aspose.Slides
   ```

3. **`input.xlsx` dosyasını proje köküne ya da ayrı bir `data` klasörüne kopyalayın.**  

   Dosya yapınız aşağıdaki gibi olmalıdır:

   ```
   ExcelToPptxDemo/
   ├─ Program.cs
   ├─ input.xlsx
   └─ ExcelToPptxDemo.csproj
   ```

## Adım 1: Şekilleri İçeren Excel Çalışma Kitabını Yükleyin

Kodun ilk satırı çalışma kitabını açar. Aspose.Cells, Microsoft Office yüklü olmasa bile dosyayı okur.

```csharp
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

// Load the workbook
Workbook workbook = new Workbook("input.xlsx");
```

*Neden önemli:* Çalışma kitabını yüklemek, çalışma sayfalarına, grafiklere ve daha sonra PowerPoint'te düzenlenebilir tutmak istediğiniz tüm çizim nesnelerine (şekiller, metin kutuları) erişim sağlar.

## Adım 2: Şekillerin Düzenlenebilir Kalması İçin Dışa Aktarma Seçeneklerini Yapılandırın

Excel'i PowerPoint'e dönüştürürken genellikle şekillerin düzenlenebilir kalmasını istersiniz; aksi takdirde statik görüntülere dönüşürler. `ImageOrPrintOptions` sınıfı bu davranışı kontrol etmenizi sağlar.

```csharp
// Configure export options
ImageOrPrintOptions exportOptions = new ImageOrPrintOptions
{
    SaveFormat = SaveFormat.Pptx,          // Target format
    ExportEditableShapes = true            // Preserve TextBox/Shape editability
};
```

*Neden önemli:* `ExportEditableShapes = true` ayarı, ortaya çıkan PPTX slaydının düzleştirilmiş görüntüler yerine yerel PowerPoint şekilleri içermesini sağlar. Bu, dışa aktarımdan sonra slaytı düzenlemeyi planlayan herkes için gereklidir.

## Adım 3: Dışa Aktarılacak Çalışma Sayfası Alanını Tanımlayın ve Tek Bir Slayta Sığdırın

Tüm sayfayı ya da belirli bir aralığı dışa aktarabilirsiniz. Burada bir yazdırma alanı (`A1:G20`) ayarlıyor ve içeriğin tek bir slayta sığmasını sağlıyoruz.

```csharp
// Choose the first worksheet
Worksheet sheet = workbook.Worksheets[0];

// Define the printable area (adjust as needed)
sheet.PageSetup.PrintArea = "A1:G20";

// Fit the range to a single slide (1 page wide, 1 page tall)
sheet.PageSetup.FitToPages(1, 1);
```

*Neden önemli:* `PrintArea`, dışa aktarmayı ilgilendiğiniz hücrelerle sınırlar, `FitToPages(1, 1)` ise içeriği ölçeklendirerek ek slaytlara taşmasını önler. Bu, *Excel'i PowerPoint olarak dışa aktarma* konusunda kısa bir sunum için yaygın bir gereksinimdir.

## Adım 4: Aralığı PPTX Slaytı Olarak Dışa Aktarın

Şimdi çalışma sayfasının `Cells` koleksiyonunda `ExportToImage` metodunu çağırıyoruz. Metod adı “image” (görüntü) olsa da, ayarladığımız `SaveFormat`'a saygı gösterir ve bir PPTX dosyası üretebilir.

```csharp
// Export the defined range to PPTX
sheet.Cells.ExportToImage(
    startRow: 0,
    startColumn: 0,
    totalRows: sheet.Cells.MaxDataRow + 1,
    totalColumns: sheet.Cells.MaxDataColumn + 1,
    exportOptions,
    "output.pptx");
```

*Neden önemli:* `ExportToImage`, hücre matrisini okur, yapılandırdığımız seçenekleri kullanarak render eder ve `output.pptx` dosyasına tamamen düzenlenebilir bir PowerPoint slaytı yazar. Metod, sayfa ayarı yapılandırmasına göre otomatik olarak bir slayt oluşturur; bu yüzden `FitToPages(1,1)` ile tam olarak bir slayt elde edersiniz.

### Beklenen çıktı

`output.pptx` dosyasını Microsoft PowerPoint'te açın:

* Slayt, orijinal Excel dosyasındaki `A1:G20` aralığının düzenini yansıtır.  
* Tüm metin kutuları, şekiller ve grafikler yerel PowerPoint nesneleri olarak görünür ve ek düzenlemeye hazırdır.  
* Biçimlendirme kaybı yok—yazı tipleri, renkler ve kenarlıklar korunur.

## Adım 5: Düzenlenebilirliği Doğrulayın ve Yaygın Sorunları Giderin

1. **Şekil düzenlenebilirliğini kontrol edin** – PowerPoint'te bir şekle sağ tıklayın ve **Edit Text** (Metni Düzenle) seçeneğini seçin. Seçenek mevcutsa dışa aktarma başarılıdır.  
2. **Eksik şekiller** – Orijinal Excel şekillerinin görüntülerle gruplanmadığından emin olun; gruplanmış nesneler tek bir görüntü olarak render edilebilir.  
3. **Büyük aralıklar** – İçerik sıkışık görünüyorsa, yazdırma alanını artırın veya `FitToPages` değerini `(2,1)` olarak ayarlayarak iki slayta yatay olarak yayılmasını sağlayın.  

> **Pro ipucu:** Kurumsal bir şablon için *Excel'den PPTX oluştururken*, çalışma sayfasının sayfa kenar boşluklarını slaytın kenar boşluğu ayarlarıyla eşleştirin. Bu, sonradan manuel yeniden konumlandırma ihtiyacını azaltır.

## Tam Çalışan Örnek

Aşağıda doğrudan kopyalayıp yapıştırıp çalıştırabileceğiniz tam `Program.cs` dosyası bulunmaktadır.



## Sonra Ne Öğrenmelisiniz?

Aşağıdaki eğitimler, bu kılavuzda gösterilen tekniklere dayanan ve yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini öğrenmenize ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olmak için adım adım açıklamalar içeren tam çalışan kod örnekleri sunar.

- [Aspose.Cells ile Pivot Tablosunu Kopyala ve Excel'i PPTX'e Dışa Aktar](/cells/english/net/converting-excel-files-to-other-formats/copy-pivot-table-and-export-excel-to-pptx-with-aspose-cells/)
- [Aspose.Cells for .NET ile Excel Çalışma Kitabı ve Çalışma Sayfası Özelliklerini HTML'e Dışa Aktar](/cells/english/net/workbook-operations/export-excel-properties-to-html-aspose-cells-net/)
- [Aspose.Cells for .NET ile Izgara Çizgileriyle Excel'i HTML'e Dışa Aktarma](/cells/english/net/workbook-operations/export-excel-to-html-grid-lines-aspose-cells-net/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}