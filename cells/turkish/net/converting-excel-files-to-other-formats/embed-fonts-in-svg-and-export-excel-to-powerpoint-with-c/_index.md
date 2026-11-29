---
category: general
date: 2026-11-28
description: Aspose.Cells for .NET kullanarak SVG'ye yazı tiplerini gömün ve Excel'i
  PowerPoint'e nasıl dışa aktaracağınızı, çalışma kitabını SVG olarak nasıl kaydedeceğinizi
  ve C#'ta JSON'dan Excel'i nasıl dolduracağınızı öğrenin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- embed fonts in svg
- export excel to powerpoint
- save workbook as svg
- populate excel from json
language: tr
lastmod: 2026-11-28
og_description: Aspose.Cells for .NET ile SVG'ye yazı tiplerini göm, ardından Excel'i
  PowerPoint'e dışa aktar, çalışma kitabını SVG olarak kaydet ve C# kullanarak JSON'dan
  Excel'i doldur.
og_image_alt: Screenshot showing an SVG file with embedded fonts generated from a
  C# workbook
og_title: SVG'ye Yazı Tipi Gömme ve Excel'i PowerPoint'e Aktarma – C# Rehberi
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  headline: Embed fonts in SVG and export Excel to PowerPoint with C#
  type: TechArticle
- description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  name: Embed fonts in SVG and export Excel to PowerPoint with C#
  steps:
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Rendering;'
  - name: Code example
    text: '```csharp using Aspose.Cells;'
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Export;'
  - name: Full walkthrough
    text: '```csharp using Aspose.Cells; using Aspose.Cells.SmartMarkers;'
  type: HowTo
tags:
- Aspose.Cells
- C#
- Excel automation
title: SVG'ye Yazı Tiplerini Göm ve C# ile Excel'i PowerPoint'e Dışa Aktar
url: /tr/net/converting-excel-files-to-other-formats/embed-fonts-in-svg-and-export-excel-to-powerpoint-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# SVG'ye Yazı Tipi Gömme ve Excel'i PowerPoint'e C# ile Dışa Aktarma

Eğer C# ile Excel dosyalarıyla çalışırken **SVG'ye yazı tipi gömme** ihtiyacınız varsa, bu kılavuz size tam bir uçtan‑uca çözüm sunar. Ayrıca **Excel'i PowerPoint'e dışa aktarma**, **çalışma kitabını SVG olarak kaydetme** ve **JSON'dan Excel doldurma** işlemlerini Aspose.Cells for .NET kullanarak nasıl yapacağınızı öğreneceksiniz.

Bu senaryolar, raporlama panoları oluştururken, yazdırılabilir grafikler üretirken veya veri odaklı sunumları otomatikleştirirken sıkça karşınıza çıkar. Eğitim sonunda, herhangi bir .NET projesine ekleyebileceğiniz dört çalışabilir kod örneğine sahip olacaksınız.

## Gereksinimler

- .NET 6.0 veya üzeri (kod .NET Framework 4.7+ ile de çalışır)
- Aspose.Cells for .NET NuGet paketi (`Install-Package Aspose.Cells`)
- C# ve JSON sözdizimine temel aşinalık
- Visual Studio 2022 gibi bir IDE (herhangi bir .cs dosyasını destekleyen editör yeterlidir)

---

![SVG'de yazı tipi gömme örneği](/images/embed-fonts-svg.png){: .align-center }

*Yukarıdaki görsel, gömülü yazı tipi verisine sahip bir SVG dosyasını gösterir; bu sayede metin herhangi bir cihazda doğru şekilde görüntülenir.*

## 1. Aspose.Cells ile SVG'ye Yazı Tipi Gömme

Yazı tiplerini gömmek, oluşturduğunuz SVG'nin her tarayıcıda aynı görünmesini sağlar; hedef makinede orijinal tipografi yüklü olmasa bile. Aspose.Cells, bu işlemi gerçekleştirmek için `SvgSaveOptions` sınıfında iki özellik sunar:

- `EmbedFonts` – yazı tipi dosyalarını SVG içine ekler.
- `FontVariationSelectors` – Unicode varyasyon seçicilerini ekler (karmaşık betikler için faydalıdır).

### Adım adım uygulama

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// 1️⃣ Create a workbook (or load an existing one)
Workbook workbook = new Workbook();               // starts with a blank workbook
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells["A1"].PutValue("Hello, world!");

// 2️⃣ Configure SVG save options to embed fonts
SvgSaveOptions svgOptions = new SvgSaveOptions
{
    EmbedFonts = true,                     // embed the font data
    FontVariationSelectors = true         // enable variation selector support (v25.9)
};

// 3️⃣ Save the workbook as an SVG file
string svgPath = @"C:\Temp\EmbeddedFont.svg";
workbook.Save(svgPath, svgOptions);
```

**Neden çalışıyor:**  
`EmbedFonts`, çalışma kitabında referans verilen yazı tipi dosyalarını SVG'nin `<defs>` bölümüne kopyalar. Bir tarayıcı dosyayı yüklediğinde, gömülü `<font-face>` tanımlarını okur ve metni Excel'de göründüğü gibi render eder. `FontVariationSelectors` ise Unicode varyasyon seçicisi gerektiren karakterlerin (ör. emoji veya bazı Asya betikleri) korunmasını sağlar.

**Yaygın tuzaklar**

- Kaynak çalışma kitabı, kodu çalıştıran makinede yüklü bir yazı tipi kullanmalıdır; aksi takdirde Aspose göremez.
- Büyük yazı tipi dosyaları SVG boyutunu artırır. Gerçekten ihtiyacınız olan yazı tiplerini kullanın.

---

## 2. Çalışma Kitabını SVG Olarak Kaydet (yazı tipi gömme olmadan)

Bazen sadece hafif bir SVG'ye ihtiyacınız olur ve görüntüleyicinin yüklü yazı tiplerine güvenirsiniz. Aynı `SvgSaveOptions` sınıfı, gömmeyi kapatmanıza izin verir.

### Kod örneği

```csharp
using Aspose.Cells;

Workbook wb = new Workbook(@"C:\Data\Sample.xlsx");

// Disable font embedding for a smaller file
SvgSaveOptions opts = new SvgSaveOptions
{
    EmbedFonts = false,
    FontVariationSelectors = false
};

wb.Save(@"C:\Output\Sample.svg", opts);
```

**Sonuç:** Oluşturulan `Sample.svg`, orijinal yazı tipi aile adlarını referans alan düz metin öğeleri içerir. Görüntüleyicide bu yazı tipleri yoksa, metin sistem varsayılanına düşer.

---

## 3. OLE Nesneleri Düzenlenebilir Kalacak Şekilde Excel'i PowerPoint'e Dışa Aktarma

PowerPoint sunumları genellikle grafik, tablo veya diğer OLE nesnelerinin dışa aktarım sonrası da düzenlenebilir olmasını ister. Aspose.Cells’ın `PresentationExportOptions` sınıfı, OLE içeriğini korumak için tek bir anahtar sunar.

### Adım adım uygulama

```csharp
using Aspose.Cells;
using Aspose.Cells.Export;

// Load a workbook that contains an OLE object (e.g., an embedded Word document)
Workbook wb = new Workbook(@"C:\Data\OleObject.xlsx");

// Configure export options to retain OLE objects
PresentationExportOptions pptOptions = new PresentationExportOptions
{
    ExportOleObjects = true   // keep OLE objects editable in the PPTX
};

// Save as PowerPoint presentation
wb.Save(@"C:\Output\ExcelToPpt.pptx", SaveFormat.Pptx, pptOptions);
```

**Açıklama:**  
`ExportOleObjects` **true** olduğunda, çalışma sayfasındaki her OLE nesnesi, gömülü dosyayı koruyan yerel bir PowerPoint şekline dönüştürülür. Kullanıcılar PowerPoint içinde şekle çift‑tıklayarak OLE içeriğini (Word, Excel vb.) kaynağında doğrudan düzenleyebilir.

**İpuçları**

- Hedef PowerPoint görüntüleyicisinin OLE düzenlemeyi desteklediğinden emin olun (masaüstü PowerPoint destekler; bazı çevrimiçi görüntüleyiciler desteklemeyebilir).
- Büyük OLE nesneleri PPTX boyutunu artırır; gömmeden önce görüntüleri sıkıştırmayı düşünün.

---

## 4. Smart Marker (master‑detail) ile JSON'dan Excel Doldurma

Smart Marker, JSON, XML veya DataTable verilerini döngü kodu yazmadan bir Excel şablonuna birleştirmenizi sağlar. `RepeatWorksheet` seçeneği, her ana kayıt için yeni bir çalışma sayfası oluşturur; bu, sipariş ve satır kalemleri gibi master‑detail raporları için idealdir.

### Tam yürütme

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;

// 1️⃣ Sample JSON representing master records with detail lines
string json = @"
[
  {
    ""OrderId"": 1,
    ""Customer"": ""Acme Corp"",
    ""Lines"": [
      { ""Item"": ""Widget A"", ""Qty"": 2, ""Price"": 9.99 },
      { ""Item"": ""Widget B"", ""Qty"": 1, ""Price"": 19.99 }
    ]
  },
  {
    ""OrderId"": 2,
    ""Customer"": ""Beta Ltd"",
    ""Lines"": [
      { ""Item"": ""Gadget C"", ""Qty"": 5, ""Price"": 4.99 }
    ]
  }
]";

// 2️⃣ Load the Excel template that contains Smart Marker tags
// Example tags in TemplateSheet.xlsx:
//   ${OrderId}   ${Customer}
//   ${Lines.Item}   ${Lines.Qty}   ${Lines.Price}
SmartMarkerProcessor sm = new SmartMarkerProcessor(new Workbook(@"C:\Templates\TemplateSheet.xlsx"));

// Enable worksheet repetition for each master record
sm.Options.RepeatWorksheet = true;

// 3️⃣ Process the JSON and generate the result workbook
sm.Process(json);

// 4️⃣ Save the populated workbook
sm.Workbook.Save(@"C:\Output\MasterDetailResult.xlsx");
```

**Nasıl çalışır:**  
Smart Marker, şablonda `${}` ile çevrelenmiş yer tutucuları tarar. `RepeatWorksheet` **true** olduğunda, işlemci şablon çalışma sayfasını her üst‑seviye JSON nesnesi (her sipariş) için klonlar. Klonlanan her sayfada, `Lines` dizisi bir tabloya genişletilir ve klasik bir master‑detail düzeni ortaya çıkar.

**Dikkate alınması gereken uç durumlar**

- JSON yapısında null değerler bulunursa, Smart Marker boş hücreler yazar; bu davranışı `sm.Options.NullValue` ile özelleştirebilirsiniz.
- Büyük JSON yükleri yüksek bellek tüketimine yol açabilir; veriyi akış olarak işlemek veya partiler halinde işlemek akıllıca olur.

---

## 5. Hepsini bir araya getirme – tam bir örnek proje

Aşağıda, dört senaryoyu tek bir çalıştırılabilir dosyada gösteren minimal bir konsol uygulaması yer alıyor. Dosya yollarını kendi ortamınıza göre ayarladıktan sonra çalıştırabilirsiniz.



## Sonraki Öğrenmeniz Gerekenler

Aşağıdaki eğitimler, bu kılavuzda gösterilen tekniklere dayanan ve ilgili konuları derinlemesine ele alan içeriklerdir. Her kaynak, adım adım açıklamalar ve tam çalışan kod örnekleri sunar; böylece ek API özelliklerini ustalaşabilir ve projelerinizde alternatif uygulama yaklaşımlarını keşfedebilirsiniz.

- [Excel dosyalarını SVG ve PowerPoint'e dönüştürürken SVG'ye yazı tipi gömme](/cells/english/net/converting-excel-files-to-other-formats/how-to-embed-fonts-in-svg-when-converting-excel-files-to-svg/)
- [Aspose.Cells for .NET ile Özel Yazı Tipleri Kullanarak Excel Çalışma Kitabını PDF Olarak Kaydetme](/cells/english/net/workbook-operations/save-excel-workbook-pdf-custom-fonts-aspose-cells-net/)
- [HTML'de Yazı Tipi Gömme – Aspose.Cells ile Excel Çalışma Kitabını HTML'e Aktarma](/cells/english/net/exporting-excel-to-html-with-advanced-options/embed-fonts-in-html-export-excel-workbook-to-html-with-aspos/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}