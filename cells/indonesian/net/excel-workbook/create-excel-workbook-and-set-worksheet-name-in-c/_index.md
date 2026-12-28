---
category: general
date: 2026-12-28
description: Buat buku kerja Excel dalam C# dan beri nama lembar kerja Excel sambil
  menulis metadata khusus. Ikuti panduan langkah demi langkah ini untuk menghasilkan
  file XLSB.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook
- set worksheet name
- name excel worksheet
- create worksheet with name
- write custom metadata
language: id
lastmod: 2026-12-28
og_description: Buat buku kerja Excel di C# dan beri nama lembar kerja Excel sambil
  menulis metadata khusus. Tutorial ini menunjukkan solusi lengkap yang dapat dijalankan.
og_image_alt: Create excel workbook illustration showing a saved XLSB file with custom
  metadata
og_title: Buat buku kerja Excel dan atur nama lembar kerja di C# – panduan lengkap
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
title: Buat buku kerja Excel dan atur nama lembar kerja di C#
url: /id/net/excel-workbook/create-excel-workbook-and-set-worksheet-name-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Buat workbook excel dan atur nama worksheet di C#

Jika Anda perlu **membuat workbook excel** secara programatis, panduan ini menunjukkan secara tepat cara melakukannya. Anda akan belajar cara mengatur nama worksheet, menambahkan metadata khusus, dan menyimpan file sebagai workbook XLSB biner—semua dalam beberapa langkah singkat.

Bekerja dengan file Excel merupakan kebutuhan umum untuk pelaporan, ekspor data, atau pembuatan dokumen otomatis. Tutorial ini mencakup semua yang Anda perlukan, mulai dari penyiapan proyek hingga file yang disimpan akhir, dan menggunakan pustaka Aspose.Cells karena dapat menangani format XLSB tanpa memerlukan Microsoft Office di mesin host.

## Prasyarat

* .NET 6.0 SDK atau yang lebih baru (kode juga berfungsi dengan .NET Framework 4.6+).  
* Lingkungan pengembangan seperti Visual Studio 2022 atau VS Code.  
* Paket NuGet **Aspose.Cells for .NET** (`Install-Package Aspose.Cells`).  
* Izin menulis ke direktori output yang akan Anda tentukan.

Tidak ada konfigurasi tambahan yang diperlukan; pustaka ini menyertakan semua codec yang dibutuhkan untuk XLSB.

## Langkah 1: Buat workbook excel dengan Aspose.Cells

Operasi pertama adalah membuat instance objek **Workbook**. Objek ini mewakili seluruh file Excel dan memberi Anda akses ke koleksi worksheet-nya.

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

Membuat workbook dengan cara ini memastikan file berada **di memori** dan siap untuk modifikasi lebih lanjut sebelum Anda menuliskannya ke disk.

## Langkah 2: Atur nama worksheet (set worksheet name)

Setelah Anda memiliki referensi worksheet, Anda dapat **mengatur nama worksheet**. Memberikan nama yang bermakna meningkatkan keterbacaan ketika pengguna membuka file nanti.

```csharp
            // Step 2: Rename the default worksheet
            sheet.Name = "DataSheet";

            // Alternative: create a new worksheet with a specific name
            // Worksheet newSheet = workbook.Worksheets.Add("Summary");
```

Properti `Name` adalah cara paling langsung untuk **menamai worksheet excel**. Jika Anda perlu **membuat worksheet dengan nama** nanti, gunakan overload `Add(string)` seperti yang ditunjukkan dalam komentar.

## Langkah 3: Tulis metadata khusus (write custom metadata)

Workbook Excel dapat menyimpan pasangan kunci‑nilai sewenang-wenang yang disebut *custom document properties*. Ini berguna untuk melacak ID laporan, informasi penulis, atau konteks bisnis lainnya.

```csharp
            // Step 3: Add custom document properties to the workbook
            workbook.CustomDocumentProperties.Add("ReportId", 12345);
            workbook.CustomDocumentProperties.Add("GeneratedBy", "MyApp");
```

Koleksi `CustomDocumentProperties` berperilaku seperti kamus. Setiap entri disimpan di dalam file XLSX/XLSB dan dapat dibaca kembali oleh alat lain atau eksekusi aplikasi Anda di kemudian hari.

## Langkah 4: Simpan workbook dalam format XLSB biner

Akhirnya, simpan workbook ke disk menggunakan metode `Save`. Enum `SaveFormat.Xlsb` memberi tahu Aspose.Cells untuk menulis file XLSB biner, yang lebih kompak dibandingkan XLSX standar.

```csharp
            // Step 4: Save the workbook as an XLSB file
            string outputPath = @"YOUR_DIRECTORY\output.xlsb";
            workbook.Save(outputPath, SaveFormat.Xlsb);

            Console.WriteLine($"Workbook saved successfully to {outputPath}");
        }
    }
}
```

Saat Anda menjalankan program, Anda akan melihat pesan konsol yang mengonfirmasi lokasi file yang baru dibuat.

### Hasil yang diharapkan

* File bernama `output.xlsb` muncul di direktori yang ditentukan.  
* Membuka file di Excel menampilkan satu sheet dengan judul **DataSheet**.  
* Di **File → Info → Properties → Advanced Properties → Custom**, Anda akan menemukan dua properti khusus (`ReportId` = 12345, `GeneratedBy` = MyApp).

![Ilustrasi membuat workbook excel](image.png){.align-center alt="Ilustrasi membuat workbook excel yang menunjukkan file XLSB yang disimpan dengan metadata khusus"}

## Variasi umum dan kasus tepi

### Menambahkan beberapa worksheet dengan nama spesifik

Jika laporan Anda membutuhkan beberapa sheet, ulangi metode `Add`:

```csharp
Worksheet summary = workbook.Worksheets.Add("Summary");
Worksheet details = workbook.Worksheets.Add("Details");
```

### Menangani file yang sudah ada

Mencoba menimpa file yang terbuka di Excel akan menghasilkan `IOException`. Bungkus pemanggilan `Save` dalam blok `try/catch` dan tutup file tersebut atau pilih nama baru.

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

### Menetapkan data tingkat worksheet

Untuk mengisi sel, gunakan koleksi `Cells` dari sebuah worksheet:

```csharp
sheet.Cells["A1"].PutValue("Hello, world!");
sheet.Cells["B2"].PutValue(2024);
```

### Menetapkan properti khusus tingkat workbook

Jika Anda memerlukan metadata yang berlaku untuk seluruh workbook (seperti yang ditunjukkan pada Langkah 3), terus gunakan `workbook.CustomDocumentProperties`. Tidak ada koleksi properti khusus tingkat worksheet terpisah di Aspose.Cells.

## Tips profesional

* **Tips Kinerja:** Saat membuat workbook besar, nonaktifkan perhitungan otomatis (`workbook.Settings.CalculateFormula = false`) sampai setelah Anda mengisi semua data.  
* **Tips Memori:** Untuk file XLSB yang sangat besar, pertimbangkan API streaming (`Workbook.CreateStream`) untuk menghindari memuat seluruh file ke memori.  
* **Tips Kompatibilitas:** XLSB didukung oleh Excel 2007 dan yang lebih baru. Jika Anda perlu mendukung versi lama, beralih ke `SaveFormat.Xlsx`.

## Kesimpulan

Anda sekarang tahu cara **membuat workbook excel**, **mengatur nama worksheet**, dan **menulis metadata khusus** menggunakan Aspose.Cells di C#. Solusi lengkap ini menunjukkan pola yang bersih dan dapat digunakan kembali yang dapat Anda perluas untuk laporan multi‑sheet, metadata yang lebih kaya, atau format output alternatif seperti XLSX atau CSV.

Selanjutnya, Anda mungkin ingin menjelajahi:

* **populate cells with data** (`sheet.Cells["A1"].PutValue("Hello")`);
* **apply styling** (`Style style = workbook.CreateStyle(); style.Font.Color = System.Drawing.Color.Blue;`);
* **export to PDF** (`workbook.Save("report.pdf", SaveFormat.Pdf)`).

Topik-topik ini dibangun langsung di atas konsep yang dibahas di sini dan akan membantu Anda membuat solusi Excel yang kuat dan otomatis untuk aplikasi .NET apa pun. Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber daya menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan menjelajahi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Buat Workbook Excel – Tambahkan Properti Kustom dan Simpan sebagai XLSB](/cells/english/net/document-properties/create-excel-workbook-add-custom-properties-and-save-as-xlsb/)
- [Buat Workbook Excel dan Tulis Data di C# – Panduan Langkah‑per‑Langkah Lengkap](/cells/english/net/excel-workbook/create-excel-workbook-and-write-data-in-c-full-step-by-step/)
- [Buat workbook excel dan tambahkan tanggal ke worksheet di C#](/cells/english/net/excel-workbook/create-excel-workbook-and-add-date-to-worksheet-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}