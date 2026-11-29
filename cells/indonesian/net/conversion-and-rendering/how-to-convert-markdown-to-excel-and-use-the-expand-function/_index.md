---
category: general
date: 2026-11-28
description: Konversi markdown ke Excel dengan Aspose.Cells dan pelajari cara menggunakan
  fungsi EXPAND di Excel untuk array dinamis.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert markdown to Excel
- use expand function excel
- Aspose.Cells markdown import
- Excel dynamic arrays
- Smart Marker IF condition
- Preserve frozen rows HTML
language: id
lastmod: 2026-11-28
og_description: Konversi markdown ke Excel dengan panduan langkah demi langkah. Pelajari
  cara menggunakan fungsi expand di Excel dan pertahankan format saat mengekspor.
og_image_alt: Diagram showing convert markdown to Excel process
og_title: Ubah markdown menjadi Excel dan kuasai fungsi expand
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: convert markdown to Excel with Aspose.Cells and learn how to use the
    expand function in Excel for dynamic arrays.
  headline: How to convert markdown to Excel and use the expand function
  type: TechArticle
tags:
- Aspose.Cells
- C#
- Excel automation
title: Cara mengonversi markdown ke Excel dan menggunakan fungsi expand
url: /id/net/conversion-and-rendering/how-to-convert-markdown-to-excel-and-use-the-expand-function/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara mengonversi markdown ke Excel dan menggunakan fungsi expand

Jika Anda perlu **mengonversi markdown ke Excel**, panduan ini menunjukkan solusi lengkap yang dapat dijalankan menggunakan Aspose.Cells untuk .NET. Pada saat yang sama Anda akan melihat cara **menggunakan fungsi expand di Excel** untuk menghasilkan array dinamis tanpa VBA. Kedua tugas ini umum ketika membangun pipeline pelaporan yang dimulai dari dokumentasi markdown ringan dan berakhir dengan workbook Excel yang kaya.

Anda akan melewati empat langkah praktis: memuat file markdown (termasuk gambar yang dienkode Base64), mengekspor workbook sambil mempertahankan baris beku, menerapkan Smart Marker bersyarat, dan akhirnya memanfaatkan fungsi `EXPAND` untuk rentang dinamis. Tidak diperlukan alat eksternal—hanya pustaka Aspose.Cells dan runtime .NET terbaru.

## Prasyarat

Sebelum memulai, pastikan Anda memiliki:

* .NET 6.0 SDK atau yang lebih baru terpasang  
* Visual Studio 2022 (atau IDE kompatibel C# apa pun)  
* Paket NuGet **Aspose.Cells** (versi 23.10 atau lebih baru)  

Potongan kode di bawah ini dapat dikompilasi sebagai aplikasi konsol, tetapi Anda dapat menyesuaikannya ke jenis proyek C# apa pun.

## Langkah 1: Memuat file markdown yang berisi gambar yang dienkode Base64

File markdown mudah dibuat, tetapi Excel tidak dapat membacanya secara langsung. Aspose.Cells menyediakan `MarkdownLoadOptions` untuk mengurai markdown dan secara otomatis mengonversi gambar data‑uri menjadi gambar workbook.

```csharp
using Aspose.Cells;
using Aspose.Cells.Loading;

// Enable loading of Base64 images from markdown
MarkdownLoadOptions mdOpts = new MarkdownLoadOptions
{
    LoadBase64Images = true // imports data‑uri images as Excel pictures
};

// Load the markdown document located in YOUR_DIRECTORY
Workbook mdWorkbook = new Workbook("YOUR_DIRECTORY/DocWithImage.md", mdOpts);

// Save as an Excel file to verify the import
mdWorkbook.Save("YOUR_DIRECTORY/FromMarkdown.xlsx");
```

**Mengapa ini berhasil:** `MarkdownLoadOptions.LoadBase64Images` memberi tahu parser untuk mendekode setiap string `![alt](data:image/png;base64,…)` dan menyematkan bitmap yang dihasilkan ke dalam workbook. File `.xlsx` yang dihasilkan berisi teks markdown asli di sel dan gambar sebagai bentuk mengambang, mempertahankan tata letak visual.

**Output yang diharapkan:** Buka `FromMarkdown.xlsx`. Anda akan melihat judul markdown di kolom A dan gambar yang telah didekode ditempatkan di sebelah sel yang bersangkutan.

## Langkah 2: Mempertahankan baris beku saat mengekspor workbook ke HTML

Saat Anda membagikan workbook sebagai HTML, panel beku sering hilang, merusak tampilan yang diinginkan. Menetapkan `HtmlSaveOptions.PreserveFrozenRows` mempertahankan status beku dalam halaman HTML yang dihasilkan.

```csharp
using Aspose.Cells;
using Aspose.Cells.Saving;

// Load an existing workbook that already has frozen rows
Workbook wbFrozen = new Workbook("YOUR_DIRECTORY/FrozenRows.xlsx");

// Configure HTML export options
HtmlSaveOptions htmlOpts = new HtmlSaveOptions
{
    PreserveFrozenRows = true // retains frozen rows in the HTML output
};

// Export to HTML
wbFrozen.Save("YOUR_DIRECTORY/FrozenRows.html", htmlOpts);
```

**Mengapa ini penting:** Pengguna yang membuka file HTML di peramban akan melihat baris atas terkunci, meniru pengalaman Excel. Hal ini krusial untuk dasbor di mana baris header harus tetap terlihat saat menggulir.

**Verifikasi:** Buka `FrozenRows.html` di peramban dan gulir ke bawah; baris pertama harus tetap tetap.

## Langkah 3: Menerapkan Smart Marker dengan kondisi IF

Smart Marker memungkinkan Anda mengisi templat dengan objek data. Mengaktifkan prosesor `IF` menambahkan logika bersyarat langsung di dalam string templat.

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;

// Define a Smart Marker template that evaluates a boolean property
string template = "${if:Condition='${IsVip}' then='VIP Customer' else='Regular'}";

// Create a new workbook to receive the processed marker
Workbook smWorkbook = new Workbook();
SmartMarkerProcessor processor = new SmartMarkerProcessor(smWorkbook);

// Turn on IF processing
processor.Options.EnableIf = true;

// Process the template with a sample data object
processor.Process(template, new { IsVip = true });

// Save the result
smWorkbook.Save("YOUR_DIRECTORY/IfSmartMarker.xlsx");
```

**Penjelasan:** Sintaks `${if:Condition='${IsVip}' …}` memeriksa properti `IsVip`. Jika `true`, sel menerima “VIP Customer”; jika tidak, sel menerima “Regular”. Ini menghilangkan kode pasca‑pemrosesan dan menjaga templat tetap deklaratif.

**Hasil:** Membuka `IfSmartMarker.xlsx` menunjukkan sel terisi dengan “VIP Customer”.

## Langkah 4: Menggunakan fungsi expand di Excel untuk array dinamis

Array dinamis menyederhanakan rumus yang perlu menumpahkan hasil ke sel‑sel berdekatan. Fungsi `EXPAND` dapat mengubah referensi sel tunggal menjadi rentang persegi panjang dengan ukuran tertentu.

```csharp
using Aspose.Cells;

// Create a fresh workbook and access the first worksheet
Workbook wb = new Workbook();
Worksheet ws = wb.Worksheets[0];

// Populate source data in A1:A3
ws.Cells["A1"].PutValue(10);
ws.Cells["A2"].PutValue(20);
ws.Cells["A3"].PutValue(30);

// Apply the EXPAND function: expand A1:A3 to 5 rows, 1 column
ws.Cells["B1"].Formula = "=EXPAND(A1:A3,5,1)"; // results spill into B1:B5

// Demonstrate a second formula: cotangent of 45°
ws.Cells["C1"].Formula = "=COT(PI()/4)";

// Calculate all formulas
wb.Calculate();

// Save the workbook
wb.Save("YOUR_DIRECTORY/ExpandFunctionDemo.xlsx");
```

**Cara kerjanya:** `EXPAND(source, rows, columns)` mengambil rentang `source` (`A1:A3`) dan memperluasnya menjadi matriks 5 × 1. Excel secara otomatis mengisi baris tambahan dengan `#N/A` kecuali Anda menyediakan data tambahan, tetapi fungsi ini berguna untuk padding atau menyelaraskan rentang bagi perhitungan selanjutnya.

**Verifikasi hasil:** Setelah membuka `ExpandFunctionDemo.xlsx`, sel **B1:B5** menampilkan tiga nilai asli diikuti placeholder `#N/A`, mengonfirmasi bahwa fungsi `EXPAND` telah dijalankan dengan benar. Sel **C1** menampilkan `1`, cotangen 45°.

## Contoh lengkap yang berfungsi

Berikut adalah program lengkap yang menggabungkan keempat langkah. Anda dapat menyalin‑tempelnya ke `Program.cs` dan menjalankannya sebagai aplikasi konsol.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Loading;
using Aspose.Cells.Saving;
using Aspose.Cells.SmartMarkers;

namespace AsposeCellsDemo
{
    class Program
    {
        static void Main()
        {
            // ---------- Step 1: Markdown → Excel ----------
            var mdOpts = new MarkdownLoadOptions { LoadBase64Images = true };
            var mdWorkbook = new Workbook("YOUR_DIRECTORY/DocWithImage.md", mdOpts);
            mdWorkbook.Save("YOUR_DIRECTORY/FromMarkdown.xlsx");

            // ---------- Step 2: Preserve frozen rows ----------
            var wbFrozen = new Workbook("YOUR_DIRECTORY/FrozenRows.xlsx");
            var htmlOpts = new HtmlSaveOptions { PreserveFrozenRows = true };
            wbFrozen.Save("YOUR_DIRECTORY/FrozenRows.html", htmlOpts);

            // ---------- Step 3: Smart Marker IF ----------
            string template = "${if:Condition='${IsVip}' then='VIP Customer' else='Regular'}";
            var smWorkbook = new Workbook();
            var processor = new SmartMarkerProcessor(smWorkbook);
            processor.Options.EnableIf = true;
            processor.Process(template, new { IsVip = true });
            smWorkbook.Save("YOUR_DIRECTORY/IfSmartMarker.xlsx");

            // ---------- Step 4: Use EXPAND function ----------
            var wb = new Workbook();
            var ws = wb.Worksheets[0];
            ws.Cells["A1"].PutValue(10);
            ws.Cells["A2"].PutValue(20);
            ws.Cells["A3"].PutValue(30);
            ws.Cells["B1"].Formula = "=EXPAND(A1:A3,5,1)";
            ws.Cells["C1"].Formula = "=COT(PI()/4)";
            wb.Calculate();
            wb.Save("YOUR_DIRECTORY/ExpandFunctionDemo.xlsx");

            Console.WriteLine("All operations completed successfully.");
        }
    }
}
```

Jalankan program, lalu periksa file yang dihasilkan di `YOUR_DIRECTORY`. Setiap file memperlihatkan kemampuan yang berbeda yang bersama‑sama membentuk alur kerja yang kuat untuk **mengonversi markdown ke Excel** sekaligus menguasai **penggunaan fungsi expand di Excel**.

## Pertanyaan yang sering diajukan

* **Apakah fungsi `EXPAND` bekerja di versi Excel yang lebih lama?**  
  `EXPAND` tersedia mulai Excel 365 (mesin array dinamis). Untuk versi lama Anda harus menyalin rentang sumber secara manual atau menggunakan VBA.

* **Bisakah saya memuat markdown dari stream alih‑alih jalur file?**  
  Ya. Gunakan konstruktor `Workbook(Stream, LoadOptions)` dan berikan `MemoryStream` yang berisi teks markdown.

* **Format gambar apa yang didukung ketika `LoadBase64Images` bernilai true?**  
  Semua format yang dapat didekode oleh .NET `System.Drawing.Image` (PNG, JPEG, GIF, BMP, dll.) didukung.

* **Apakah baris beku akan dipertahankan saat mengekspor ke PDF?**  
  Kelas `PdfSaveOptions` tidak memiliki flag `PreserveFrozenRows` karena rendering PDF sudah menghormati tampilan pada saat ekspor.

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah‑demi‑langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Cara menggunakan Aspose.Cells ImportFromMarkdown untuk membuat Excel dari Markdown di C# – panduan langkah‑demi‑langkah](/cells/english/net/conversion-and-rendering/how-to-create-excel-from-markdown-in-c-step-by-step-guide/)
- [Mengonversi Markdown ke Excel – Panduan Lengkap Menggunakan Aspose.Cells](/cells/english/java/excel-import-export/convert-markdown-to-excel-complete-guide-using-aspose-cells/)
- [Cara Memuat Markdown dan Mengonversinya ke Excel – Panduan Langkah‑demi‑Langkah](/cells/english/net/conversion-and-rendering/how-to-load-markdown-and-convert-it-to-excel-step-by-step-gu/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}