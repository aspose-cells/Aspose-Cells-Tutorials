---
category: general
date: 2026-12-20
description: C# kullanarak bir ana sayfa, yinelenebilir isimler ile Excel'de birden
  fazla sayfa oluşturun ve çalışma kitabını programlı olarak XLSX olarak kaydedin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create multiple sheets in Excel using C#
- create master sheet
- save workbook xlsx
- allow duplicate sheet names
- generate excel sheets programmatically
language: tr
lastmod: 2026-12-20
og_description: Create multiple sheets in Excel using C#. Learn to build a master
  sheet, allow duplicate sheet names, and save the workbook XLSX programmatically.
og_image_alt: Diagram illustrating how to create multiple sheets in an Excel workbook
  with a master sheet
og_title: C# ile Excel'de birden fazla sayfa oluşturma – adım adım rehber
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create multiple sheets in Excel using C# with a master sheet, duplicate‑friendly
    names, and save the workbook XLSX programmatically.
  headline: How to create multiple sheets in Excel using C# and Smart Markers
  type: TechArticle
- description: Create multiple sheets in Excel using C# with a master sheet, duplicate‑friendly
    names, and save the workbook XLSX programmatically.
  name: How to create multiple sheets in Excel using C# and Smart Markers
  steps:
  - name: Prerequisites
    text: '* .NET 6.0 or later installed. * A valid Aspose.Cells for .NET license
      (the free trial works for development). * Basic familiarity with C# and Excel
      concepts.'
  - name: Set up the project and add Aspose.Cells
    text: '1. Create a new console project:'
  - name: Create a master sheet that contains the Smart Marker
    text: The master sheet holds a Smart Marker expression that references the data
      source. When the engine processes the workbook, it creates a new detail sheet
      for each record in the source collection.
  - name: Prepare the data source
    text: Smart Markers read from any object that implements `IEnumerable`. Here we
      use a simple list of anonymous objects.
  - name: Allow duplicate sheet names with SmartMarkerOptions
    text: By default the engine creates unique sheet names (`OrderDetail1`, `OrderDetail2`,
      …). To reuse the same name for every generated sheet you must enable the `IsSameNameAllowed`
      flag and optionally set a base name with `DetailSheetNewName`.
  - name: Process the Smart Marker and generate the sheets
    text: Instead of the non‑existent `CalculateFormula` method, the correct approach
      uses `WorkbookDesigner`.
  - name: Save the workbook XLSX file
    text: '```csharp // 6: Save the workbook as an XLSX file string outputPath = "./DuplicatedSheets.xlsx";
      workbook.Save(outputPath, SaveFormat.Xlsx); System.Console.WriteLine($"Workbook
      saved to {outputPath}"); } } ```'
  type: HowTo
tags:
- C#
- Aspose.Cells
- Excel automation
title: C# ve Akıllı İşaretçiler ile Excel'de birden fazla sayfa nasıl oluşturulur
url: /tr/net/excel-worksheet-csharp-tutorials/how-to-create-multiple-sheets-in-excel-using-c-and-smart-mar/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C# ve Smart Markers kullanarak Excel'de birden fazla sayfa oluşturma

Eğer **C# kullanarak Excel'de birden fazla sayfa oluşturmanız** gerekiyorsa, bu rehber bir ana sayfa, yinelenebilir sayfa adları ve son **workbook XLSX kaydet** adımıyla nasıl yapılacağını gösterir. Aspose.Cells .NET API'sini kullanan eksiksiz, çalıştırılabilir bir örnek görecek, her yapılandırmanın neden önemli olduğunu öğrenecek ve yaygın kenar durumlarını kapsayacak.

Bu öğreticinin sonunda, Excel sayfalarını programlı olarak oluşturabilecek, sayfa adlandırmasını kontrol edebilecek ve sonraki işlemler için hazır temiz bir XLSX dosyası üretebileceksiniz.

## Öğrenecekleriniz

* Detay sayfalarının oluşturulmasını yönlendiren bir **ana sayfa oluşturmayı**.  
* **SmartMarkerOptions**'ı, yinelenen sayfa adlarına izin verecek şekilde yapılandırmayı.  
* Tek bir metod çağrısıyla **workbook XLSX** dosyasını diske **kaydetmeyi**.  
* Büyük veri setlerini yönetmek ve **yinelenen sayfa adlarına izin verirken** ad çakışmalarını önlemek için ipuçları.

### Önkoşullar

* .NET 6.0 veya daha yeni bir sürümün yüklü olması.  
* Geçerli bir Aspose.Cells for .NET lisansı (ücretsiz deneme geliştirme için çalışır).  
* C# ve Excel kavramlarına temel aşinalık.

> **Not:** Tüm kod parçacıkları olduğu gibi derlenir; `Aspose.Cells` dışındaki ek NuGet paketlerine gerek yok.

![Birden fazla sayfa oluşturma iş akışını gösteren diyagram](/images/create-multiple-sheets-workflow.png){.align-center alt="Bir Excel çalışma kitabında bir ana sayfa ile birden fazla sayfa oluşturmayı gösteren diyagram"}

## C# kullanarak Excel'de birden fazla sayfa oluşturma

Aşağıdaki bölümler, çalışma kitabını oluşturmak için gereken her adımı anlatır.

### Adım 1: Projeyi kurun ve Aspose.Cells'i ekleyin

1. Yeni bir konsol projesi oluşturun:

   ```bash
   dotnet new console -n ExcelSmartMarkerDemo
   cd ExcelSmartMarkerDemo
   ```

2. Aspose.Cells paketini ekleyin:

   ```bash
   dotnet add package Aspose.Cells
   ```

3. `Program.cs` dosyasını açın. Sonraki tüm kod bu dosyada yer alır.

### Adım 2: Smart Marker içeren bir ana sayfa oluşturun

Ana sayfa, veri kaynağına referans veren bir Smart Marker ifadesi tutar. Motor çalışma kitabını işlediğinde, kaynak koleksiyonundaki her kayıt için yeni bir detay sayfa oluşturur.

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        // 2.1: Create a new workbook and get the first worksheet (master sheet)
        Workbook workbook = new Workbook();
        Worksheet masterSheet = workbook.Worksheets[0];
        masterSheet.Name = "Master";

        // 2.2: Insert a Smart Marker that will generate detail sheets for each order
        // The marker uses the syntax &=SmartMarker:Orders to repeat the block for each item.
        masterSheet.Cells["A1"].PutValue("&=SmartMarker:Orders");
        masterSheet.Cells["A2"].PutValue("Order ID:");
        masterSheet.Cells["B2"].PutValue("&=Orders.OrderID");
        masterSheet.Cells["A3"].PutValue("Customer:");
        masterSheet.Cells["B3"].PutValue("&=Orders.CustomerName");
        masterSheet.Cells["A4"].PutValue("Total:");
        masterSheet.Cells["B4"].PutValue("&=Orders.Total");
```

**Neden bu çalışır:**  
`Workbook` bellekte bir Excel dosyası oluşturur. İlk çalışma sayfasının adını **Master** olarak değiştirmek amacı açıkça belirtir. `&=SmartMarker:Orders` Smart Marker dizesi, Aspose.Cells'e `Orders` adlı bir koleksiyon üzerinde yineleme yapmasını ve her öğe için ayrı bir sayfa oluşturmasını söyler.

### Adım 3: Veri kaynağını hazırlayın

Smart Marker'lar, `IEnumerable` uygulayan herhangi bir nesneden okur. Burada anonim nesnelerden oluşan basit bir liste kullanıyoruz.

```csharp
        // 3: Build a sample data source
        var orders = new List<object>
        {
            new { OrderID = 1001, CustomerName = "Alice",   Total = 250.75 },
            new { OrderID = 1002, CustomerName = "Bob",     Total = 120.00 },
            new { OrderID = 1003, CustomerName = "Charlie", Total = 560.40 }
        };
```

**Neden bu çalışır:**  
Aspose.Cells her nesnenin public özelliklerini inceler. Özellik adları (`OrderID`, `CustomerName`, `Total`) ana sayfada tanımlanan yer tutucularla eşleşir, böylece motor otomatik olarak bunları değiştirebilir.

### Adım 4: SmartMarkerOptions ile yinelenen sayfa adlarına izin verin

Varsayılan olarak motor benzersiz sayfa adları (`OrderDetail1`, `OrderDetail2`, …) oluşturur. Oluşturulan her sayfa için aynı adı yeniden kullanmak istiyorsanız, `IsSameNameAllowed` bayrağını etkinleştirmeniz ve isteğe bağlı olarak `DetailSheetNewName` ile bir temel ad ayarlamanız gerekir.

```csharp
        // 4: Configure SmartMarkerOptions to allow duplicate detail sheet names
        SmartMarkerOptions options = new SmartMarkerOptions
        {
            // Allow the same name for every generated sheet
            IsSameNameAllowed = true,
            // Base name for each detail sheet (all will be "OrderDetail")
            DetailSheetNewName = "OrderDetail"
        };
```

**Neden bu çalışır:**  
`IsSameNameAllowed = true` motorun yinelenen sayfaları otomatik yeniden adlandırmamasını söyler. `DetailSheetNewName` yeniden kullanılacak kesin adı tanımlar.

### Adım 5: Smart Marker'ı işleyin ve sayfaları oluşturun

Mevcut olmayan `CalculateFormula` metodunu kullanmak yerine, doğru yaklaşım `WorkbookDesigner`'ı kullanır.

```csharp
        // 5: Process the Smart Marker using the configured options and data source
        WorkbookDesigner designer = new WorkbookDesigner(workbook);
        designer.SetDataSource(new { Orders = orders });
        designer.Process(options);
```

**Neden bu çalışır:**  
`WorkbookDesigner`, Smart Marker işleme için giriş noktasıdır. `SetDataSource` veri bağlamını (`Orders`) sağlar. `Process(options)` tüm yer tutucuları değerlendirir, tanımladığımız `options`'ı dikkate alır ve yinelenen adı **OrderDetail** olan sayfaları oluşturur.

### Adım 6: Workbook XLSX dosyasını kaydedin

```csharp
        // 6: Save the workbook as an XLSX file
        string outputPath = "./DuplicatedSheets.xlsx";
        workbook.Save(outputPath, SaveFormat.Xlsx);
        System.Console.WriteLine($"Workbook saved to {outputPath}");
    }
}
```

**Neden bu çalışır:**  
Dosya yolu ve `SaveFormat.Xlsx` alan `Save` aşırı yüklemesi, standartlara uygun bir XLSX paketi yazar. Dosya Excel, Google Sheets veya OpenXML formatını destekleyen herhangi bir kütüphane ile açılabilir.

#### Beklenen sonuç

`dotnet run` komutunu çalıştırmak, içinde şunları barındıran `DuplicatedSheets.xlsx` dosyasını oluşturur:

* Orijinal Smart Marker şablonuna sahip **Master** adlı bir sayfa.  
* Hepsi **OrderDetail** adlı üç sayfa, her biri bir siparişin verileriyle doldurulmuş.

Dosyayı Excel'de açın ve her **OrderDetail** sayfasının doğru `Order ID`, `Customer` ve `Total` değerlerini gösterdiğini doğrulayın.

## Yaygın tuzaklar ve en iyi uygulamalar

| Sorun | Neden olur | Nasıl önlenir |
|-------|------------|---------------|
| Yinelenen sayfa adları birbirinin üzerine yazar | Excel, aynı çalışma kitabında aynı ada sahip iki sayfaya izin vermez. | Yalnızca önceki sayfayı değiştirmeyi amaçladığınızda `IsSameNameAllowed = true` kullanın (örneğin, çalışma kitabını oluşturur, başka bir yerde işlersiniz ve eski sürümü atarsınız). Tüm sayfaların kalmasını istiyorsanız, Aspose'un benzersiz adlar üretmesine izin verin veya manuel olarak bir indeks ekleyin. |
| Büyük veri setleri bellek baskısına neden olur | Smart Marker motoru, işleme başlamadan önce tüm çalışma kitabını belleğe yükler. | Verileri partiler halinde işleyin veya işlemin bellek limitini artırın. Çok büyük dosyalar için `WorkbookDesigner`'ı akış seçenekleriyle kullanmayı düşünün. |
| Smart Marker yer tutucuları yanlış yazılmış | Motor, bir yer tutucuyu bir özelliğe eşleştiremez ve hücre boş kalır. | Yer tutucu adlarının özelliğe tam olarak eşleştiğini doğrulayın. |

## Sonra Ne Öğrenmelisiniz?

Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanan yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini öğrenmenize ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olmak için adım adım açıklamalar içeren tam çalışan kod örnekleri sunar.

- [Ana Excel Sayfası Manipülasyonu: Aspose.Cells .NET ile Sayfaları Kopyalama ve Taşıma](/cells/english/net/worksheet-management/excel-manipulation-aspose-cells-dotnet/)
- [C# kullanarak Excel'de yinelenen detay sayfaları oluşturma](/cells/english/net/excel-copy-worksheet/create-duplicated-detail-sheets-in-excel-using-c/)
- [Smart Markers kullanarak programlı olarak Excel çalışma kitabı oluşturma](/cells/english/net/smart-markers-dynamic-data/create-excel-workbook-programmatically-using-smart-markers/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}