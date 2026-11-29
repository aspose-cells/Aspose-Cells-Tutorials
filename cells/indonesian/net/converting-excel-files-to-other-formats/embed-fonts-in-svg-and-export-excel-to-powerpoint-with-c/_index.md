---
category: general
date: 2026-11-28
description: Sematkan font dalam SVG menggunakan Aspose.Cells untuk .NET dan pelajari
  cara mengekspor Excel ke PowerPoint, menyimpan workbook sebagai SVG, serta mengisi
  Excel dari JSON dalam C#.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- embed fonts in svg
- export excel to powerpoint
- save workbook as svg
- populate excel from json
language: id
lastmod: 2026-11-28
og_description: Sematkan font dalam SVG dengan Aspose.Cells untuk .NET, kemudian ekspor
  Excel ke PowerPoint, simpan buku kerja sebagai SVG, dan isi Excel dari JSON menggunakan
  C#.
og_image_alt: Screenshot showing an SVG file with embedded fonts generated from a
  C# workbook
og_title: Menyematkan font dalam SVG dan mengekspor Excel ke PowerPoint – Panduan
  C#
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
title: Sematkan font dalam SVG dan ekspor Excel ke PowerPoint dengan C#
url: /id/net/converting-excel-files-to-other-formats/embed-fonts-in-svg-and-export-excel-to-powerpoint-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Menyematkan font dalam SVG dan mengekspor Excel ke PowerPoint dengan C#

Jika Anda perlu **menyematkan font dalam SVG** saat bekerja dengan file Excel di C#, panduan ini menunjukkan solusi lengkap dari awal hingga akhir. Anda juga akan belajar cara **mengekspor Excel ke PowerPoint**, **menyimpan workbook sebagai SVG**, dan **mengisi Excel dari JSON** menggunakan Aspose.Cells untuk .NET.

Skenario ini umum ketika membangun dasbor pelaporan, menghasilkan grafik yang dapat dicetak, atau mengotomatiskan presentasi berbasis data. Pada akhir tutorial Anda akan memiliki empat contoh kode yang dapat dijalankan dan dapat dimasukkan ke dalam proyek .NET apa pun.

## Prasyarat

- .NET 6.0 atau yang lebih baru (kode juga berfungsi dengan .NET Framework 4.7+)
- Paket NuGet Aspose.Cells untuk .NET (`Install-Package Aspose.Cells`)
- Familiaritas dasar dengan C# dan sintaks JSON
- IDE seperti Visual Studio 2022 (editor apa pun yang mendukung file .cs dapat digunakan)

---

![Contoh menyematkan font dalam SVG](/images/embed-fonts-svg.png){: .align-center }

*Gambar di atas menggambarkan file SVG yang berisi data font yang disematkan, memastikan teks ditampilkan dengan benar pada perangkat apa pun.*

## 1. Menyematkan font dalam SVG dengan Aspose.Cells

Menyematkan font menjamin bahwa SVG yang Anda hasilkan terlihat identik pada setiap peramban, bahkan ketika mesin target tidak memiliki jenis huruf asli. Aspose.Cells menyediakan dua properti pada `SvgSaveOptions` untuk mencapai hal ini:

- `EmbedFonts` – menyertakan file font di dalam SVG.
- `FontVariationSelectors` – menambahkan dukungan selector variasi Unicode (berguna untuk skrip kompleks).

### Implementasi langkah‑demi‑langkah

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

**Mengapa ini berhasil:**  
`EmbedFonts` menyalin file font yang dirujuk oleh workbook ke dalam bagian `<defs>` pada SVG. Ketika peramban memuat file, ia membaca definisi `<font-face>` yang disematkan dan merender teks persis seperti yang terlihat di Excel. `FontVariationSelectors` memastikan bahwa karakter yang memerlukan selector variasi Unicode (misalnya emoji atau beberapa skrip Asia) tetap dipertahankan.

**Kesalahan umum**

- Workbook sumber harus menggunakan font yang terpasang pada mesin yang menjalankan kode; jika tidak, Aspose tidak dapat menyematkannya.
- File font yang besar meningkatkan ukuran SVG. Gunakan hanya font yang benar‑benar diperlukan.

---

## 2. Menyimpan workbook sebagai SVG (tanpa penyematan font)

Terkadang Anda hanya memerlukan SVG yang ringan dan bersedia mengandalkan font yang terpasang pada penampil. Kelas `SvgSaveOptions` yang sama memungkinkan Anda mematikan penyematan.

### Contoh kode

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

**Hasil:** SVG yang dihasilkan `Sample.svg` berisi elemen teks biasa yang merujuk pada nama keluarga font asli. Jika penampil tidak memiliki font tersebut, teks akan beralih ke font default sistem.

---

## 3. Mengekspor Excel ke PowerPoint sambil mempertahankan objek OLE dapat diedit

Presentasi PowerPoint sering perlu menyematkan diagram, tabel, atau objek OLE lain yang tetap dapat diedit setelah diekspor. `PresentationExportOptions` milik Aspose.Cells menyediakan satu saklar untuk mempertahankan konten OLE.

### Implementasi langkah‑demi‑langkah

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

**Penjelasan:**  
Ketika `ExportOleObjects` bernilai `true`, setiap objek OLE dari lembar kerja dikonversi menjadi bentuk PowerPoint native yang mempertahankan file tersemat asli. Pengguna dapat mengklik ganda bentuk tersebut di PowerPoint untuk membuka konten OLE di aplikasi sumbernya (Word, Excel, dll.) dan mengeditnya secara langsung.

**Tips**

- Pastikan penampil PowerPoint target mendukung penyuntingan OLE (PowerPoint desktop melakukannya; beberapa penampil daring mungkin tidak).
- Objek OLE yang besar meningkatkan ukuran PPTX; pertimbangkan untuk mengompres gambar sebelum menyematkan.

---

## 4. Mengisi Excel dari JSON menggunakan Smart Marker (master‑detail)

Smart Marker memungkinkan Anda menggabungkan data JSON, XML, atau DataTable ke dalam templat Excel tanpa menulis kode perulangan. Opsi `RepeatWorksheet` membuat lembar kerja baru untuk setiap catatan master, yang sangat cocok untuk laporan master‑detail seperti pesanan dengan item baris.

### Panduan lengkap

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

**Cara kerjanya:**  
Smart Marker memindai templat untuk placeholder yang dikelilingi oleh `${}`. Ketika `RepeatWorksheet` bernilai `true`, prosesor menggandakan lembar kerja templat untuk setiap objek JSON tingkat atas (setiap pesanan). Di dalam setiap lembar yang digandakan, array `Lines` diperluas menjadi tabel, menciptakan tata letak master‑detail klasik.

**Kasus tepi yang perlu dipertimbangkan**

- Jika struktur JSON berisi nilai null, Smart Marker menulis sel kosong; Anda dapat menyesuaikan perilaku ini dengan `sm.Options.NullValue`.
- Payload JSON yang besar dapat menyebabkan penggunaan memori tinggi; pertimbangkan streaming data atau memprosesnya secara batch.

---

## 5. Menggabungkan semuanya – proyek contoh lengkap

Berikut ini adalah aplikasi konsol minimal yang mendemonstrasikan keempat skenario dalam satu executable. Anda dapat menjalankannya setelah menyesuaikan jalur file.



## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah‑demi‑langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Cara menyematkan font dalam SVG saat mengonversi file Excel ke SVG dan PowerPoint](/cells/english/net/converting-excel-files-to-other-formats/how-to-embed-fonts-in-svg-when-converting-excel-files-to-svg/)
- [Menyimpan Workbook Excel sebagai PDF dengan Font Kustom menggunakan Aspose.Cells untuk .NET](/cells/english/net/workbook-operations/save-excel-workbook-pdf-custom-fonts-aspose-cells-net/)
- [Menyematkan Font dalam HTML – Mengekspor Workbook Excel ke HTML dengan Aspose.Cells](/cells/english/net/exporting-excel-to-html-with-advanced-options/embed-fonts-in-html-export-excel-workbook-to-html-with-aspos/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}