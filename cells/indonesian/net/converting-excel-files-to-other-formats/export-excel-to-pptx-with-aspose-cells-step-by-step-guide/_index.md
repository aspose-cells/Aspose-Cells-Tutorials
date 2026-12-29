---
category: general
date: 2026-12-28
description: Ekspor Excel ke PPTX menggunakan Aspose.Cells dalam C#. Pelajari cara
  mengonversi lembar kerja Excel ke PowerPoint dengan bentuk yang dapat diedit dalam
  hitungan menit.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to pptx
- convert excel worksheet to powerpoint
- how to export excel as powerpoint
- generate pptx from excel
language: id
lastmod: 2026-12-28
og_description: Ekspor Excel ke PPTX dengan Aspose.Cells di C#. Tutorial ini memandu
  Anda melalui proses mengonversi lembar kerja Excel ke PowerPoint, sambil mempertahankan
  bentuk yang dapat diedit dan tata letaknya.
og_image_alt: Screenshot of a PowerPoint slide generated from an Excel sheet using
  Aspose.Cells
og_title: Ekspor Excel ke PPTX – tutorial lengkap C# untuk pengembang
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
title: Ekspor Excel ke PPTX dengan Aspose.Cells – panduan langkah demi langkah
url: /id/net/converting-excel-files-to-other-formats/export-excel-to-pptx-with-aspose-cells-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Ekspor Excel ke PPTX dengan Aspose.Cells – panduan langkah‑demi‑langkah

Jika Anda perlu **mengekspor Excel ke PPTX**, panduan ini menunjukkan cara melakukannya dengan Aspose.Cells di C#. Baik Anda ingin *mengonversi lembar kerja Excel ke PowerPoint* untuk presentasi penjualan atau menyematkan data langsung dalam sebuah presentasi, langkah‑langkah berikut memungkinkan Anda menghasilkan file PPTX yang mempertahankan kotak teks dan bentuk yang dapat diedit.

Anda akan belajar cara mengonfigurasi opsi ekspor, menentukan area lembar kerja, dan menghasilkan slide yang tampak persis seperti rentang sumber. Tutorial ini juga mencakup jebakan umum, seperti mempertahankan kemampuan mengedit bentuk dan menyesuaikan rentang besar ke dalam satu slide. Pada akhir tutorial, Anda akan dapat **menghasilkan PPTX dari Excel** dalam aplikasi .NET apa pun.

## Prasyarat

* .NET 6.0 (atau .NET Framework 4.7.2+) terpasang  
* Salinan berlisensi **Aspose.Cells** dan **Aspose.Slides** (evaluasi gratis dapat digunakan untuk pengujian)  
* IDE seperti Visual Studio 2022 atau VS Code dengan ekstensi C#  
* File Excel (`input.xlsx`) yang berisi data dan bentuk yang ingin Anda ekspor  

> **Pro tip:** Simpan workbook Excel Anda di folder yang sama dengan proyek untuk menghindari masalah resolusi jalur selama pengembangan.

## Ekspor Excel ke PPTX – menyiapkan proyek

1. **Buat proyek konsol baru**  

   ```bash
   dotnet new console -n ExcelToPptxDemo
   cd ExcelToPptxDemo
   ```

2. **Tambahkan paket NuGet yang diperlukan**  

   ```bash
   dotnet add package Aspose.Cells
   dotnet add package Aspose.Slides
   ```

3. **Salin `input.xlsx`** ke root proyek atau folder `data` khusus.  

   Struktur file Anda harus terlihat seperti:

   ```
   ExcelToPptxDemo/
   ├─ Program.cs
   ├─ input.xlsx
   └─ ExcelToPptxDemo.csproj
   ```

## Langkah 1: Muat workbook Excel yang berisi bentuk

Baris kode pertama membuka workbook. Aspose.Cells membaca file tanpa memerlukan Microsoft Office terpasang.

```csharp
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

// Load the workbook
Workbook workbook = new Workbook("input.xlsx");
```

*Mengapa ini penting:* Memuat workbook memberi Anda akses ke lembar kerja, diagram, dan objek gambar apa pun (bentuk, kotak teks) yang nantinya ingin Anda pertahankan dapat diedit di PowerPoint.

## Langkah 2: Konfigurasikan opsi ekspor agar bentuk tetap dapat diedit

Saat mengonversi Excel ke PowerPoint, biasanya Anda menginginkan bentuk tetap dapat diedit; jika tidak, mereka menjadi gambar statis. Kelas `ImageOrPrintOptions` memungkinkan Anda mengontrol perilaku ini.

```csharp
// Configure export options
ImageOrPrintOptions exportOptions = new ImageOrPrintOptions
{
    SaveFormat = SaveFormat.Pptx,          // Target format
    ExportEditableShapes = true            // Preserve TextBox/Shape editability
};
```

*Mengapa ini penting:* Menetapkan `ExportEditableShapes = true` memastikan slide PPTX yang dihasilkan berisi bentuk PowerPoint asli, bukan gambar yang dipipihkan. Ini penting bagi siapa pun yang berencana menyesuaikan slide setelah ekspor.

## Langkah 3: Tentukan area lembar kerja yang akan diekspor dan sesuaikan ke satu slide

Anda dapat mengekspor seluruh lembar atau rentang tertentu. Di sini kami menetapkan area cetak (`A1:G20`) dan memaksa konten agar muat dalam satu slide.

```csharp
// Choose the first worksheet
Worksheet sheet = workbook.Worksheets[0];

// Define the printable area (adjust as needed)
sheet.PageSetup.PrintArea = "A1:G20";

// Fit the range to a single slide (1 page wide, 1 page tall)
sheet.PageSetup.FitToPages(1, 1);
```

*Mengapa ini penting:* `PrintArea` membatasi ekspor ke sel yang Anda inginkan, sementara `FitToPages(1, 1)` menskalakan konten sehingga tidak meluas ke slide tambahan. Ini merupakan kebutuhan umum ketika Anda *bagaimana mengekspor Excel sebagai PowerPoint* untuk presentasi singkat.

## Langkah 4: Ekspor rentang sebagai slide PPTX

Sekarang kami memanggil metode `ExportToImage` pada koleksi `Cells` lembar kerja. Meskipun nama metode menyebut “image”, ia menghormati `SaveFormat` yang kami tetapkan dan dapat menghasilkan file PPTX.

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

*Mengapa ini penting:* `ExportToImage` membaca matriks sel, merendernya menggunakan opsi yang kami konfigurasikan, dan menulis slide PowerPoint yang sepenuhnya dapat diedit ke `output.pptx`. Metode ini secara otomatis membuat slide per konfigurasi pengaturan halaman, sehingga dengan `FitToPages(1,1)` Anda mendapatkan tepat satu slide.

### Output yang Diharapkan

Buka `output.pptx` di Microsoft PowerPoint:

* Slide mencerminkan tata letak `A1:G20` dari file Excel asli.  
* Semua kotak teks, bentuk, dan diagram muncul sebagai objek PowerPoint asli, siap untuk penyuntingan lebih lanjut.  
* Tidak ada kehilangan format—font, warna, dan batas tetap terjaga.

## Langkah 5: Verifikasi kemampuan mengedit dan selesaikan masalah umum

1. **Periksa kemampuan mengedit bentuk** – Klik kanan pada sebuah bentuk di PowerPoint dan pilih **Edit Text**. Jika opsi tersedia, ekspor berhasil.  
2. **Bentuk yang hilang** – Pastikan bentuk Excel asli tidak dikelompokkan dengan gambar; objek yang dikelompokkan dapat dirender sebagai satu gambar.  
3. **Rentang besar** – Jika konten terlihat sempit, perbesar area cetak atau sesuaikan `FitToPages` menjadi `(2,1)` untuk menyebar ke dua slide secara horizontal.  

> **Pro tip:** Saat Anda *menghasilkan PPTX dari Excel* untuk templat korporat, atur margin halaman lembar kerja agar sesuai dengan pengaturan margin slide. Ini mengurangi kebutuhan penataan ulang manual nanti.

## Contoh lengkap yang berfungsi

Berikut adalah file `Program.cs` lengkap yang dapat Anda salin, tempel, dan jalankan langsung.

```csharp
using System;
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

namespace ExcelTo


## Apa yang Harus Anda Pelajari Selanjutnya?


Tutorial berikut mencakup topik yang sangat terkait yang membangun pada teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah‑demi‑langkah untuk membantu Anda menguasai fitur API tambahan dan menjelajahi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Salin tabel pivot dan ekspor Excel ke PPTX dengan Aspose.Cells](/cells/english/net/converting-excel-files-to-other-formats/copy-pivot-table-and-export-excel-to-pptx-with-aspose-cells/)
- [Ekspor Properti Workbook dan Worksheet Excel ke HTML Menggunakan Aspose.Cells untuk .NET](/cells/english/net/workbook-operations/export-excel-properties-to-html-aspose-cells-net/)
- [Cara Mengekspor Excel ke HTML dengan Garis Kisi Menggunakan Aspose.Cells untuk .NET](/cells/english/net/workbook-operations/export-excel-to-html-grid-lines-aspose-cells-net/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}