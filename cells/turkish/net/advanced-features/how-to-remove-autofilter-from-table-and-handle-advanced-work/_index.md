---
category: general
date: 2026-11-28
description: Tablodan otomatik filtreyi kaldırmayı, aralığı çalışma kitabına kopyalamayı,
  grafikleri PowerPoint'e dışa aktarmayı ve tam kod örnekleriyle çalışma kitabını
  pptx olarak kaydetmeyi öğrenin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from table
- copy range to workbook
- export charts to powerpoint
- save workbook as pptx
language: tr
lastmod: 2026-11-28
og_description: Tablodan otomatik filtreyi kaldır, aralığı çalışma kitabına kopyala,
  grafikleri PowerPoint'e aktar ve çalışma kitabını pptx olarak kaydet, net ve çalıştırılabilir
  C# kodu ile.
og_image_alt: Code editor showing removal of autofilter from table in a C# Aspose.Cells
  project
og_title: C#'ta tablo ve ana çalışma kitabı dışa aktarımlarından otomatik filtreyi
  kaldır
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to remove autofilter from table, copy range to workbook,
    export charts to Powerpoint, and save workbook as pptx with full code examples.
  headline: How to remove autofilter from table and handle advanced workbook tasks
    in C#
  type: TechArticle
tags:
- Aspose.Cells
- C#
- Excel automation
title: Tablodan otomatik filtreyi kaldırma ve C#'ta gelişmiş çalışma kitabı görevlerini
  yönetme
url: /tr/net/advanced-features/how-to-remove-autofilter-from-table-and-handle-advanced-work/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Tablo'dan Otomatik Filtreyi Kaldırma ve C#'ta Gelişmiş Çalışma Kitabı Görevlerini Yönetme

Bir Excel dosyasında **remove autofilter from table** ihtiyacınız varsa, bu kılavuz Aspose.Cells for .NET kullanarak tam adımları gösterir. Ayrıca **copy range to workbook**, **export charts to Powerpoint**, ve **save workbook as pptx** işlemlerinin şekilleri düzenlenebilir tutarak nasıl yapılacağını göreceksiniz. Tam, çalıştırılabilir kod dahil edilmiştir, böylece projenize ekleyebilir ve sonuçları hemen görebilirsiniz.

Excel'i programlı olarak kullanmak genellikle birden fazla ilgili eylemi içerir—pivot tablolar, grafikler ve SmartMarker işleme. Bu öğreticide dört yaygın senaryo ele alınır, her adımın neden önemli olduğu açıklanır ve gerçek dünyadaki otomasyon hatlarında karşılaşabileceğiniz uç durumlar vurgulanır.

## Önkoşullar

- .NET 6.0 veya daha yeni (kod .NET Framework 4.7+ ile de çalışır)
- Aspose.Cells for .NET (`ExportEditableTextBoxes` kullanmak için sürüm 25.11 veya daha yeni)
- C# ve Visual Studio ya da tercih ettiğiniz IDE hakkında temel bilgi
- Kontrol ettiğiniz bir klasöre yerleştirilmiş örnek çalışma kitapları (`YOUR_DIRECTORY` ifadesini gerçek yolunuzla değiştirin)

---

## Tablo'dan Otomatik Filtreyi Kaldırma

İlk görev, bir kullanıcının bir Excel tablosuna uygulamış olabileceği AutoFilter'ı temizlemektir. Bunu kaldırmak, sonraki işlemlerin (ör. veri dışa aktarımı veya SmartMarker) tam veri kümesi üzerinde çalışmasını sağlar.

```csharp
using Aspose.Cells;

// Load the workbook that contains the table
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Access the first worksheet and its first table
Worksheet ws = wb.Worksheets[0];
Table table = ws.Tables[0];

// Clear the AutoFilter by setting the property to null
table.AutoFilter = null;

// Save the workbook (optional, to verify the change)
wb.Save("YOUR_DIRECTORY/NoAutoFilter.xlsx");
```

**Neden bu çalışır:**  
`Table.AutoFilter` filtre tanımını tutar. `null` olarak ayarlamak, filtreyi tamamen kaldırır, sadece görünür satırları değil. Tablo yapısı bozulmaz, böylece tüm formüller veya referanslar çalışmaya devam eder.

**Yaygın tuzak:**  
`table.AutoFilter.Clear()` metodunu, özelliği `null` olarak ayarlamak yerine kullanırsanız, filtre UI'sı kaybolur ancak temel filtre nesnesi kalır ve sonraki işlemleri hâlâ etkileyebilir. Her zaman tamamen temizlemek için `null` atayın.

---

## Pivot Tablosunu Koruyarak Aralığı Çalışma Kitabına Kopyalama

Pivot tablo içeren bir aralığı kopyalamak zor olabilir çünkü pivot önbelleği kaynak veriye bağlı kalmalıdır. Aspose.Cells, pivot tablosunun bütünlüğünü koruyan tek bir `CopyRange` çağrısı ile bunu yönetir.

```csharp
using Aspose.Cells;

// Load the source workbook that holds the pivot table
Workbook srcWb = new Workbook("YOUR_DIRECTORY/Source.xlsx");

// Define the range that includes the pivot table (e.g., A1:G20)
Worksheet srcSheet = srcWb.Worksheets[0];
Range srcRange = srcSheet.Cells.CreateRange("A1:G20");

// Create a fresh workbook for the destination
Workbook dstWb = new Workbook();
Worksheet dstSheet = dstWb.Worksheets[0];

// Copy the range; the last parameter 'true' copies all objects, including the pivot
dstSheet.Cells.CopyRange(srcRange, 0, 0, true);

// Save the destination workbook
dstWb.Save("YOUR_DIRECTORY/CopyWithPivot.xlsx");
```

**`true` bayrağının önemi:**  
`CopyRange` `copyStyle` için `true` aldığında, pivot tablolar, grafikler ve görüntüler gibi gömülü nesneleri de kopyalar. Bunu atlamak, pivot işlevselliği olmayan statik bir kopya oluşturur.

**Uç durum:**  
Kaynak çalışma kitabı pivot için dış veri bağlantıları kullanıyorsa, hedefin aynı veri kaynağına erişimi olduğundan emin olun; aksi takdirde pivot `#REF!` hataları gösterir.

---

## Grafiklerin PowerPoint'e Dışa Aktarılması ve Şekillerin Düzenlenebilir Kalması

Grafikler, metin kutuları veya diğer şekiller içeren bir çalışma sayfasını PowerPoint'e dışa aktarmak tek bir çağrı ile yapılabilir. `ExportEditableTextBoxes` ayarını etkinleştirmek, ortaya çıkan PPTX dosyasını düzenlenebilir kılar; bu, sonraki tasarım ayarlamaları için gereklidir.

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// Load the workbook with charts and shapes
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Configure export options to keep text boxes editable (available from v25.11)
PresentationExportOptions pptOptions = new PresentationExportOptions
{
    ExportEditableTextBoxes = true
};

// Export the first worksheet as an editable PowerPoint file
wb.Save("YOUR_DIRECTORY/EditableShapes.pptx", SaveFormat.Pptx, pptOptions);
```

**Neden `ExportEditableTextBoxes` gerekir:**  
Varsayılan olarak, Aspose.Cells metin kutularını görüntülere dönüştürür, bu da içeriği kilitler. Bayrağı etkinleştirmek, orijinal Office çizim nesnelerini korur ve son kullanıcıların metni doğrudan PowerPoint'te düzenlemesine izin verir.

**İpucu:**  
Dışa aktarılacak birden fazla çalışma sayfanız varsa, `wb.Worksheets` üzerinde döngü yapın ve her sayfa için benzersiz bir dosya adıyla `Save` metodunu çağırın.

---

## Çalışma Kitabını Tam Bütünlükte PPTX Olarak Kaydetme

Tüm bir çalışma kitabını PPTX dosyası olarak kaydetmek hızlı sunumlar için faydalıdır. Düzenlenebilir şekiller için kullanılan aynı `PresentationExportOptions` nesnesi, dönüşümün genel bütünlüğünü de kontrol eder.

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// Load the source workbook
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Use the same options to keep shapes editable
PresentationExportOptions options = new PresentationExportOptions
{
    ExportEditableTextBoxes = true
};

// Save the workbook as PPTX (each worksheet becomes a slide)
wb.Save("YOUR_DIRECTORY/WorkbookAsPresentation.pptx", SaveFormat.Pptx, options);
```

**Sonuç:**  
Her çalışma sayfası ayrı bir slayt olarak görünür. Grafikler, tablolar ve şekiller orijinal biçimlendirmelerini korur ve `ExportEditableTextBoxes` sayesinde tüm metin kutuları düzenlenebilir kalır.

**Ne zaman kullanılır:**  
- Finansal modellerden otomatik olarak slayt desteleri oluşturma  
- Manuel kopyala‑yapıştır yapmadan raporlama sunumları üretme  

---

## Bonus: Smart Marker – JSON Dizisini Tek Hücre Değeri Olarak Dışa Aktarma

Bazen, sonraki işlemler için bir JSON yükünü doğrudan bir hücreye gömmeniz gerekir. Yeni `ArrayAsSingle` bayrağı, bir JSON dizisini birden çok satıra genişletmek yerine tek bir hücre değeri olarak ele alır.

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarker;

// Prepare JSON data (array of objects)
string json = "[{'Name':'John','Age':30},{'Name':'Anna','Age':28}]";

// Create a new workbook that will host the result
Workbook smartWb = new Workbook();
Worksheet smartSheet = smartWb.Worksheets[0];

// Initialise the SmartMarker processor
SmartMarkerProcessor smProcessor = new SmartMarkerProcessor(smartWb)
{
    Options = { ArrayAsSingle = true }   // Treat the whole array as one cell
};

// Process a template workbook (you can create a template with a Smart Marker placeholder)
smProcessor.Process("YOUR_DIRECTORY/Template.xlsx", json);

// Save the processed workbook
smartWb.Save("YOUR_DIRECTORY/SmartMarkerResult.xlsx");
```

**`ArrayAsSingle` neden faydalıdır:**  
Bu bayrak olmadan, Aspose.Cells JSON dizisini birden çok satıra genişletir; bu, yalnızca API çağrıları veya günlükleme için ham JSON dizesine ihtiyacınız olduğunda istenmeyebilir.

**Doğrulama:**  
`SmartMarkerResult.xlsx` dosyasını açın ve Smart Marker yer tutucusunun yer aldığı hücrede JSON dizesinin görüntülendiğini göreceksiniz.

---

## Beklenen çıktı ve doğrulama

| Adım | Beklenen dosya | Doğrulanacak şey |
|------|----------------|-------------------|
| Otomatik filtreyi kaldırma | `NoAutoFilter.xlsx` | Tablo'da filtre açılır menüsü yok; tüm satırlar görünür |
| Aralığı kopyala | `CopyWithPivot.xlsx` | Pivot tablo çalışır ve aynı kaynak veriyi yansıtır |
| Grafikleri dışa aktar | `EditableShapes.pptx` | PowerPoint'te aç → metin kutuları seçilebilir ve düzenlenebilir |
| PPTX olarak kaydet | `WorkbookAsPresentation.pptx` | Her çalışma sayfası bir slayt olarak görünür; grafikler biçimlendirmeyi korur |
| Smart Marker | `SmartMarkerResult.xlsx` | Hücre tam JSON dizi dizesini içerir |

---

## Sonuç

Artık Aspose.Cells for .NET kullanarak **remove autofilter from table**, **copy range to workbook**, **export charts to Powerpoint** ve **save workbook as pptx** işlemlerinin nasıl yapılacağını biliyorsunuz. Bu kod parçacıkları en yaygın uç durumları kapsar—pivot tabloları koruma, metin kutularını düzenlenebilir tutma ve JSON dizilerini tek hücre değeri olarak işleme—böylece bunları daha büyük otomasyon iş akışlarına güvenle entegre edebilirsiniz.

**Sonraki adımlar**

- Rasterleştirilmiş grafiklere ihtiyacınız varsa `ExportChartAsImage` gibi ek `PresentationExportOptions` seçeneklerini keşfedin.  
- `copy range` mantığını `SmartMarker` ile birleştirerek pivot tabloları içeren şablonlu raporlar oluşturun.  
- Çoklu format raporlaması için doğrudan PDF veya HTML'ye dışa aktarmak amacıyla `Workbook.Save` aşırı yüklemelerini deneyin.

Ortamınıza uygun olacak şekilde yolları, çalışma sayfası indekslerini ve JSON yüklerini değiştirmekten çekinmeyin. Kodlamanın tadını çıkarın!

## Sonra Ne Öğrenmelisiniz?

Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanan ve yakından ilgili konuları kapsar. Her kaynak, adım adım açıklamalarla birlikte tam çalışan kod örnekleri içerir; böylece ek API özelliklerini öğrenebilir ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfedebilirsiniz.

- [How to remove autofilter from table in Excel using Java](/cells/english/java/spreadsheet-automation/how-to-remove-autofilter-from-table-in-excel-using-java/)
- [How to copy range from Excel and export it to PowerPoint using Java](/cells/english/java/integration-interoperability/how-to-copy-range-from-excel-and-export-it-to-powerpoint-usi/)
- [How to Save PPTX from Excel – Complete Guide to Export Excel Sheet PowerPoint](/cells/english/java/integration-interoperability/how-to-save-pptx-from-excel-complete-guide-to-export-excel-s/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}