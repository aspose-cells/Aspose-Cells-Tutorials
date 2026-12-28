---
category: general
date: 2026-12-28
description: C#'ta Excel çalışma kitabı oluşturun ve özel meta verileri yazarken Excel
  çalışma sayfasına ad verin. XLSB dosyası oluşturmak için bu adım adım kılavuzu izleyin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook
- set worksheet name
- name excel worksheet
- create worksheet with name
- write custom metadata
language: tr
lastmod: 2026-12-28
og_description: C#'ta Excel çalışma kitabı oluşturun ve özel meta verileri yazarken
  Excel çalışma sayfasına ad verin. Bu öğretici, eksiksiz ve çalıştırılabilir bir
  çözüm gösterir.
og_image_alt: Create excel workbook illustration showing a saved XLSB file with custom
  metadata
og_title: C#'ta Excel çalışma kitabı oluşturma ve sayfa adını ayarlama – tam rehber
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Create excel workbook in C# and name excel worksheet while writing
    custom metadata. Follow this step‑by‑step guide to generate an XLSB file.
  headline: Create excel workbook and set worksheet name in C#
  type: TechArticle
- description: Create excel workbook in C# and name excel worksheet while writing
    custom metadata. Follow this step‑by‑step guide to generate an XLSB file.
  name: Create excel workbook and set worksheet name in C#
  steps:
  - name: Expected result
    text: '* A file named `output.xlsb` appears in the specified directory. * Opening
      the file in Excel shows a single sheet titled **DataSheet**. * In **File → Info
      → Properties → Advanced Properties → Custom**, you’ll find the two custom properties
      (`ReportId` = 12345, `GeneratedBy` = MyApp).'
  - name: Adding multiple worksheets with specific names
    text: 'If your report needs several sheets, repeat the `Add` method:'
  - name: Handling existing files
    text: Attempting to overwrite a file that is open in Excel throws an `IOException`.
      Wrap the `Save` call in a `try/catch` block and either close the file or choose
      a new name.
  - name: Setting worksheet‑level data
    text: 'To populate cells, use the `Cells` collection of a worksheet:'
  - name: Setting workbook‑level custom properties
    text: If you need metadata that applies to the whole workbook (as shown in Step
      3), keep using `workbook.CustomDocumentProperties`. There is no separate worksheet‑level
      custom‑property collection in Aspose.Cells.
  type: HowTo
tags:
- C#
- Aspose.Cells
- Excel automation
title: C#'ta Excel çalışma kitabı oluştur ve çalışma sayfası adını ayarla
url: /tr/net/excel-workbook/create-excel-workbook-and-set-worksheet-name-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Excel çalışma kitabı oluşturma ve C#'ta çalışma sayfası adını ayarlama

Programlı olarak **excel workbook** oluşturmanız gerekiyorsa, bu kılavuz tam olarak nasıl yapılacağını gösterir. Çalışma sayfası adını ayarlamayı, özel meta verileri eklemeyi ve dosyayı ikili bir XLSB çalışma kitabı olarak kaydetmeyi birkaç kısa adımda öğreneceksiniz.

Excel dosyalarıyla çalışmak, raporlama, veri dışa aktarımı veya otomatik belge oluşturma için yaygın bir gereksinimdir. Bu öğreticide, proje kurulumundan son kaydedilen dosyaya kadar ihtiyacınız olan her şey ele alınır ve Aspose.Cells kütüphanesi kullanılır çünkü bu kütüphane, ana bilgisayarda Microsoft Office gerektirmeden XLSB formatını işler.

## Önkoşullar

* .NET 6.0 SDK veya daha yeni (kod .NET Framework 4.6+ ile de çalışır).  
* Visual Studio 2022 veya VS Code gibi bir geliştirme ortamı.  
* **Aspose.Cells for .NET** NuGet paketi (`Install-Package Aspose.Cells`).  
* Belirleyeceğiniz çıktı dizinine yazma izni.

Ek bir yapılandırma gerekmez; kütüphane, XLSB için gereken tüm codec'leri içerir.

## Adım 1: Aspose.Cells ile excel workbook oluşturma

İlk işlem, bir **Workbook** nesnesi örneklemektir. Bu nesne, tüm Excel dosyasını temsil eder ve çalışma sayfaları koleksiyonuna erişim sağlar.

```csharp
using System;
using Aspose.Cells;

namespace ExcelDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Create a new workbook instance
            Workbook workbook = new Workbook();

            // The workbook automatically contains one default worksheet at index 0
            Worksheet sheet = workbook.Worksheets[0];
```

Bu şekilde workbook oluşturmak, dosyanın **bellekte** olmasını ve diske yazmadan önce ek değişiklikler için hazır olmasını sağlar.

## Adım 2: Çalışma sayfası adını ayarlama (set worksheet name)

Artık bir çalışma sayfası referansına sahip olduğunuz için **set worksheet name** yapabilirsiniz. Anlamlı bir ad vermek, kullanıcılar dosyayı daha sonra açtıklarında okunabilirliği artırır.

```csharp
            // Step 2: Rename the default worksheet
            sheet.Name = "DataSheet";

            // Alternative: create a new worksheet with a specific name
            // Worksheet newSheet = workbook.Worksheets.Add("Summary");
```

`Name` özelliği, **name excel worksheet** için en doğrudan yoldur. Daha sonra **create worksheet with name** yapmanız gerekirse, yorumda gösterildiği gibi `Add(string)` aşırı yüklemesini kullanın.

## Adım 3: Özel meta verileri yazma (write custom metadata)

Excel çalışma kitapları, *custom document properties* olarak adlandırılan key‑value çiftlerini depolayabilir. Bunlar, rapor kimliklerini, yazar bilgilerini veya diğer iş bağlamlarını izlemek için yararlıdır.

```csharp
            // Step 3: Add custom document properties to the workbook
            workbook.CustomDocumentProperties.Add("ReportId", 12345);
            workbook.CustomDocumentProperties.Add("GeneratedBy", "MyApp");
```

`CustomDocumentProperties` koleksiyonu bir sözlük gibi davranır. Her giriş, XLSX/XLSB dosyasının içinde kalıcı olarak saklanır ve diğer araçlar veya uygulamanızın sonraki çalıştırmalarında okunabilir.

## Adım 4: Workbook'u ikili XLSB formatında kaydetme

Son olarak, `Save` yöntemiyle workbook'u diske kalıcı olarak kaydedin. `SaveFormat.Xlsb` enum'u, Aspose.Cells'e standart XLSX'ten daha sıkışık bir ikili XLSB dosyası yazmasını söyler.

```csharp
            // Step 4: Save the workbook as an XLSB file
            string outputPath = @"YOUR_DIRECTORY\output.xlsb";
            workbook.Save(outputPath, SaveFormat.Xlsb);

            Console.WriteLine($"Workbook saved successfully to {outputPath}");
        }
    }
}
```

Programı çalıştırdığınızda, yeni oluşturulan dosyanın konumunu onaylayan bir konsol mesajı göreceksiniz.

### Beklenen sonuç

* Belirtilen dizinde `output.xlsb` adlı bir dosya oluşur.  
* Excel'de dosyayı açtığınızda **DataSheet** başlıklı tek bir sayfa gösterilir.  
* **File → Info → Properties → Advanced Properties → Custom** bölümünde iki özel özellik (`ReportId` = 12345, `GeneratedBy` = MyApp) bulunur.

![Excel çalışma kitabı oluşturma illüstrasyonu](image.png){.align-center alt="Özel meta verilerle kaydedilmiş bir XLSB dosyasını gösteren Excel çalışma kitabı oluşturma illüstrasyonu"}

## Yaygın varyasyonlar ve uç durumlar

### Belirli adlarla birden fazla çalışma sayfası ekleme

Raporunuzun birden fazla sayfaya ihtiyacı varsa, `Add` metodunu tekrarlayın:

```csharp
Worksheet summary = workbook.Worksheets.Add("Summary");
Worksheet details = workbook.Worksheets.Add("Details");
```

### Mevcut dosyaları işleme

Excel'de açık olan bir dosyanın üzerine yazmaya çalışmak bir `IOException` fırlatır. `Save` çağrısını bir `try/catch` bloğuna sarın ve ya dosyayı kapatın ya da yeni bir ad seçin.

```csharp
try
{
    workbook.Save(outputPath, SaveFormat.Xlsb);
}
catch (IOException ex)
{
    Console.WriteLine("File is in use. Choose a different name or close the file.");
}
```

### Çalışma sayfası seviyesinde veri ayarlama

Hücreleri doldurmak için bir çalışma sayfasının `Cells` koleksiyonunu kullanın:

```csharp
sheet.Cells["A1"].PutValue("Hello, world!");
sheet.Cells["B2"].PutValue(2024);
```

### Workbook seviyesinde özel özellikler ayarlama

Eğer tüm workbook'a uygulanacak meta verilere ihtiyacınız varsa (Adım 3'te gösterildiği gibi), `workbook.CustomDocumentProperties` kullanmaya devam edin. Aspose.Cells'te ayrı bir çalışma sayfası seviyesinde özel‑özellik koleksiyonu yoktur.

## Profesyonel ipuçları

* **Performance tip:** Büyük workbook'lar oluştururken, tüm verileri doldurduktan sonra otomatik hesaplamayı (`workbook.Settings.CalculateFormula = false`) devre dışı bırakın.  
* **Memory tip:** Çok büyük XLSB dosyaları için, tüm dosyayı belleğe yüklemekten kaçınmak amacıyla akış API'lerini (`Workbook.CreateStream`) düşünün.  
* **Compatibility tip:** XLSB, Excel 2007 ve sonrasında desteklenir. Daha eski sürümleri desteklemeniz gerekiyorsa, `SaveFormat.Xlsx`'e geçin.

## Sonuç

Artık Aspose.Cells kullanarak C#'ta **create excel workbook**, **set worksheet name** ve **write custom metadata** nasıl yapılacağını biliyorsunuz. Tam çözüm, çoklu‑sayfa raporları, daha zengin meta veriler veya XLSX ya da CSV gibi alternatif çıktı formatları için genişletebileceğiniz temiz, yeniden kullanılabilir bir desen gösterir.

Next, you might explore:

* **populate cells with data** (`sheet.Cells["A1"].PutValue("Hello")`);
* **apply styling** (`Style style = workbook.CreateStyle(); style.Font.Color = System.Drawing.Color.Blue;`);
* **export to PDF** (`workbook.Save("report.pdf", SaveFormat.Pdf)`).

Bu konular, burada ele alınan kavramların üzerine doğrudan inşa edilir ve herhangi bir .NET uygulaması için sağlam, otomatik Excel çözümleri oluşturmanıza yardımcı olur. İyi kodlamalar!

## Sonra Ne Öğrenmelisiniz?

Aşağıdaki öğreticiler, bu kılavuzda gösterilen tekniklere dayanan yakından ilgili konuları kapsar. Her kaynak, adım adım açıklamalarla birlikte tam çalışan kod örnekleri içerir ve ek API özelliklerini öğrenmenize ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olur.

- [Excel Çalışma Kitabı Oluştur – Özel Özellikler Ekle ve XLSB Olarak Kaydet](/cells/english/net/document-properties/create-excel-workbook-add-custom-properties-and-save-as-xlsb/)
- [Excel Çalışma Kitabı Oluştur ve C#'ta Veri Yaz – Tam Adım‑Adım Kılavuz](/cells/english/net/excel-workbook/create-excel-workbook-and-write-data-in-c-full-step-by-step/)
- [Excel çalışma kitabı oluştur ve C#'ta çalışma sayfasına tarih ekle](/cells/english/net/excel-workbook/create-excel-workbook-and-add-date-to-worksheet-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}