---
category: general
date: 2026-12-20
description: Buat beberapa lembar kerja di Excel menggunakan C# dengan lembar master,
  nama yang ramah duplikasi, dan simpan buku kerja XLSX secara programatik.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create multiple sheets in Excel using C#
- create master sheet
- save workbook xlsx
- allow duplicate sheet names
- generate excel sheets programmatically
language: id
lastmod: 2026-12-20
og_description: Buat beberapa lembar kerja di Excel menggunakan C#. Pelajari cara
  membuat lembar master, izinkan nama lembar duplikat, dan simpan buku kerja XLSX
  secara programatis.
og_image_alt: Diagram illustrating how to create multiple sheets in an Excel workbook
  with a master sheet
og_title: Buat beberapa lembar kerja di Excel dengan C# – panduan langkah demi langkah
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
title: Cara membuat banyak lembar kerja di Excel menggunakan C# dan Smart Markers
url: /id/net/excel-worksheet-csharp-tutorials/how-to-create-multiple-sheets-in-excel-using-c-and-smart-mar/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara membuat beberapa lembar di Excel menggunakan C# dan Smart Markers

Jika Anda perlu **membuat beberapa lembar di Excel menggunakan C#**, panduan ini menunjukkan cara melakukannya dengan lembar master, nama lembar yang ramah duplikasi, dan langkah akhir **save workbook XLSX**. Anda akan melihat contoh lengkap yang dapat dijalankan yang menggunakan Aspose.Cells .NET API, menjelaskan mengapa setiap konfigurasi penting, dan mencakup kasus tepi umum.

Pada akhir tutorial ini Anda akan dapat menghasilkan lembar Excel secara programatis, mengontrol penamaan lembar, dan menghasilkan file XLSX bersih yang siap untuk pemrosesan lanjutan.

## Apa yang akan Anda pelajari

* Bagaimana cara **membuat lembar master** yang mengendalikan pembuatan lembar detail.  
* Bagaimana cara mengonfigurasi **SmartMarkerOptions** sehingga nama lembar duplikat diizinkan.  
* Bagaimana cara **menyimpan file workbook XLSX** ke disk dengan satu pemanggilan metode.  
* Tips untuk menangani set data besar dan menghindari benturan penamaan ketika Anda **mengizinkan nama lembar duplikat**.  

### Prasyarat

* .NET 6.0 atau lebih baru terpasang.  
* Lisensi Aspose.Cells untuk .NET yang valid (versi percobaan gratis dapat digunakan untuk pengembangan).  
* Pemahaman dasar tentang C# dan konsep Excel.  

> **Catatan:** Semua potongan kode dapat dikompilasi apa adanya; tidak diperlukan paket NuGet tambahan selain `Aspose.Cells`.

![Diagram yang menunjukkan alur kerja membuat beberapa lembar](/images/create-multiple-sheets-workflow.png){.align-center alt="Diagram yang menggambarkan cara membuat beberapa lembar dalam buku kerja Excel dengan lembar master"}

## Membuat beberapa lembar di Excel menggunakan C#

Bagian-bagian berikut menjelaskan setiap langkah yang diperlukan untuk membangun buku kerja.

### Langkah 1: Siapkan proyek dan tambahkan Aspose.Cells

1. Buat proyek konsol baru:

   ```bash
   dotnet new console -n ExcelSmartMarkerDemo
   cd ExcelSmartMarkerDemo
   ```

2. Tambahkan paket Aspose.Cells:

   ```bash
   dotnet add package Aspose.Cells
   ```

3. Buka `Program.cs`. Semua kode selanjutnya berada dalam file ini.

### Langkah 2: Buat lembar master yang berisi Smart Marker

Lembar master menyimpan ekspresi Smart Marker yang merujuk ke sumber data. Ketika mesin memproses buku kerja, ia membuat lembar detail baru untuk setiap record dalam koleksi sumber.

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

**Mengapa ini berhasil:**  
`Workbook` membuat file Excel dalam memori. Mengganti nama worksheet pertama menjadi **Master** membuat maksudnya jelas. String Smart Marker `&=SmartMarker:Orders` memberi tahu Aspose.Cells untuk mengiterasi koleksi bernama `Orders` dan menghasilkan lembar terpisah untuk setiap elemen.

### Langkah 3: Siapkan sumber data

Smart Markers membaca dari objek apa pun yang mengimplementasikan `IEnumerable`. Di sini kami menggunakan daftar sederhana objek anonim.

```csharp
        // 3: Build a sample data source
        var orders = new List<object>
        {
            new { OrderID = 1001, CustomerName = "Alice",   Total = 250.75 },
            new { OrderID = 1002, CustomerName = "Bob",     Total = 120.00 },
            new { OrderID = 1003, CustomerName = "Charlie", Total = 560.40 }
        };
```

**Mengapa ini berhasil:**  
Aspose.Cells memeriksa properti publik setiap objek. Nama properti (`OrderID`, `CustomerName`, `Total`) cocok dengan placeholder yang didefinisikan di lembar master, sehingga mesin dapat menggantinya secara otomatis.

### Langkah 4: Izinkan nama lembar duplikat dengan SmartMarkerOptions

Secara default mesin membuat nama lembar unik (`OrderDetail1`, `OrderDetail2`, …). Untuk menggunakan kembali nama yang sama untuk setiap lembar yang dihasilkan, Anda harus mengaktifkan flag `IsSameNameAllowed` dan secara opsional mengatur nama dasar dengan `DetailSheetNewName`.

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

**Mengapa ini berhasil:**  
`IsSameNameAllowed = true` memberi tahu mesin untuk tidak secara otomatis mengganti nama lembar duplikat. `DetailSheetNewName` menentukan nama tepat yang akan digunakan kembali.

### Langkah 5: Proses Smart Marker dan hasilkan lembar

Alih-alih metode `CalculateFormula` yang tidak ada, pendekatan yang benar menggunakan `WorkbookDesigner`.

```csharp
        // 5: Process the Smart Marker using the configured options and data source
        WorkbookDesigner designer = new WorkbookDesigner(workbook);
        designer.SetDataSource(new { Orders = orders });
        designer.Process(options);
```

**Mengapa ini berhasil:**  
`WorkbookDesigner` adalah titik masuk untuk pemrosesan Smart Marker. `SetDataSource` menyediakan konteks data (`Orders`). `Process(options)` mengevaluasi semua marker, menghormati `options` yang kami definisikan, dan membuat lembar **OrderDetail** dengan nama duplikat.

### Langkah 6: Simpan file workbook XLSX

```csharp
        // 6: Save the workbook as an XLSX file
        string outputPath = "./DuplicatedSheets.xlsx";
        workbook.Save(outputPath, SaveFormat.Xlsx);
        System.Console.WriteLine($"Workbook saved to {outputPath}");
    }
}
```

**Mengapa ini berhasil:**  
Overload `Save` yang menerima jalur file dan `SaveFormat.Xlsx` menulis paket XLSX yang sesuai standar. File tersebut dapat dibuka di Excel, Google Sheets, atau perpustakaan apa pun yang mendukung format OpenXML.

#### Hasil yang diharapkan

Menjalankan `dotnet run` membuat `DuplicatedSheets.xlsx` yang berisi:

* Sebuah lembar bernama **Master** dengan templat Smart Marker asli.  
* Tiga lembar semua bernama **OrderDetail**, masing-masing diisi dengan data satu pesanan.

Buka file di Excel untuk memverifikasi bahwa setiap lembar **OrderDetail** menampilkan `Order ID`, `Customer`, dan `Total` yang benar.

## Kesulitan umum dan praktik terbaik

| Masalah | Mengapa terjadi | Cara menghindarinya |
|-------|----------------|-----------------|
| Nama lembar duplikat menimpa satu sama lain | Excel sendiri tidak mengizinkan dua lembar dengan nama yang sama dalam satu buku kerja. | Gunakan `IsSameNameAllowed = true` hanya ketika Anda berniat mengganti lembar sebelumnya (misalnya, Anda menghasilkan buku kerja, memprosesnya di tempat lain, lalu membuang versi lama). Jika Anda memerlukan semua lembar tetap ada, biarkan Aspose menghasilkan nama unik atau tambahkan indeks secara manual. |
| Set data besar menyebabkan tekanan memori | Mesin Smart Marker memuat seluruh buku kerja ke memori sebelum diproses. | Proses data dalam batch, atau tingkatkan batas memori proses. Pertimbangkan menggunakan `WorkbookDesigner` dengan opsi streaming untuk file yang sangat besar. |
| Placeholder Smart Marker salah eja | Mesin tidak dapat mencocokkan placeholder dengan properti, sehingga sel menjadi kosong. | Pastikan nama placeholder persis cocok dengan properti |

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber daya menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Manipulasi Lembar Excel Master: Salin & Pindahkan Lembar Menggunakan Aspose.Cells .NET](/cells/english/net/worksheet-management/excel-manipulation-aspose-cells-dotnet/)
- [Buat lembar detail duplikat di Excel menggunakan C#](/cells/english/net/excel-copy-worksheet/create-duplicated-detail-sheets-in-excel-using-c/)
- [Buat buku kerja Excel secara programatis menggunakan Smart Markers](/cells/english/net/smart-markers-dynamic-data/create-excel-workbook-programmatically-using-smart-markers/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}