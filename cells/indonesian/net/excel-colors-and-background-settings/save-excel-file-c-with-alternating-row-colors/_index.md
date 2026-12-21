---
category: general
date: 2026-12-20
description: Simpan file Excel dengan C# dan terapkan warna baris bergantian dengan
  mengimpor DataTable serta menata baris hanya dalam beberapa langkah.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save excel file c#
- apply alternating row colors
- import datatable to excel
- generate excel with alternating colors
- how to set row background color
language: id
lastmod: 2026-12-20
og_description: Simpan file Excel dengan C# dan langsung tambahkan warna baris bergantian.
  Pelajari cara mengimpor DataTable, memberi gaya pada baris, dan menghasilkan workbook
  yang bergaya.
og_image_alt: C# console app saving an Excel workbook with alternating row colors
og_title: Menyimpan file Excel C# – panduan cepat untuk memberi warna bergantian pada
  baris
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Save excel file c# and apply alternating row colors by importing a
    DataTable and styling rows in just a few steps.
  headline: Save excel file c# with alternating row colors
  type: TechArticle
tags:
- C#
- Excel automation
- Aspose.Cells
title: Simpan file Excel C# dengan warna baris bergantian
url: /id/net/excel-colors-and-background-settings/save-excel-file-c-with-alternating-row-colors/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Simpan file excel c# dengan warna baris bergantian

Jika Anda perlu **save excel file c#** dan membuat baris lebih mudah dibaca, panduan ini menunjukkan cara mengimpor `DataTable`, menerapkan warna latar belakang bergantian, dan menulis workbook ke disk. Anda akan melihat contoh lengkap yang dapat dijalankan yang hanya menggunakan Aspose.Cells dan API inti .NET.

Exporting tabular data to Excel adalah tugas yang sering dilakukan untuk pelaporan, analitik, dan fitur unduhan pengguna. Pada akhir tutorial ini Anda akan dapat **import datatable to excel**, **apply alternating row colors**, dan **save excel file c#** dengan satu pemanggilan metode.

## Prasyarat

Pastikan Anda memiliki:

* .NET 6.0 atau yang lebih baru terpasang.  
* Lisensi Aspose.Cells untuk .NET (versi percobaan gratis dapat digunakan untuk pengembangan).  
* Pengetahuan dasar tentang `DataTable`.  
* Visual Studio 2022 atau IDE kompatibel C# lainnya.

## Langkah 1: Siapkan proyek dan tambahkan Aspose.Cells

Buat proyek konsol dan tambahkan paket NuGet Aspose.Cells:

```bash
dotnet new console -n ExcelStyler
cd ExcelStyler
dotnet add package Aspose.Cells
```

Paket ini menyediakan `Workbook`, `Style`, dan tipe terkait yang diperlukan untuk **save excel file c#** dengan format khusus.

## Langkah 2: Siapkan contoh DataTable

Untuk demonstrasi kami membuat `DataTable` kecil. Ganti ini dengan sumber data Anda sendiri bila diperlukan.

```csharp
using System;
using System.Data;

DataTable GetSampleData()
{
    var table = new DataTable("Report");
    table.Columns.Add("Id", typeof(int));
    table.Columns.Add("Name", typeof(string));
    table.Columns.Add("Score", typeof(double));

    table.Rows.Add(1, "Alice", 85.5);
    table.Rows.Add(2, "Bob", 92.0);
    table.Rows.Add(3, "Charlie", 78.3);
    table.Rows.Add(4, "Diana", 88.8);
    table.Rows.Add(5, "Ethan", 91.2);

    return table;
}
```

## Langkah 3: Buat workbook dan definisikan gaya baris

Inti dari **how to set row background color** adalah membangun `Style[]` yang bergantian antara dua nuansa. Aspose.Cells memungkinkan Anda membuat objek `Style` baru untuk setiap baris dan menyesuaikan isinya.

```csharp
using Aspose.Cells;
using System.Drawing;

// Create a new workbook
var workbook = new Workbook();

// Retrieve the source data
DataTable dataTable = GetSampleData();

// Build a style array – one style per data row
Style[] rowStyles = new Style[dataTable.Rows.Count];
for (int i = 0; i < rowStyles.Length; i++)
{
    // Create a new style instance
    rowStyles[i] = workbook.CreateStyle();

    // Alternate between LightYellow and LightCyan
    rowStyles[i].ForegroundColor = (i % 2 == 0) ? Color.LightYellow : Color.LightCyan;
    rowStyles[i].Pattern = BackgroundType.Solid;
}
```

**Mengapa ini berhasil**

* `CreateStyle()` mengembalikan gaya terisolasi yang tidak akan memengaruhi sel lain.  
* Menetapkan `ForegroundColor` bersama dengan `Pattern = BackgroundType.Solid` mengisi latar belakang sel.  
* Operasi modulo (`i % 2`) menghasilkan efek bergantian yang diperlukan untuk **apply alternating row colors**.

## Langkah 4: Impor DataTable dengan array gaya

Sekarang impor data ke lembar kerja pertama sambil melampirkan array gaya yang telah dibangun sebelumnya. Overload `ImportDataTable` yang menerima `Style[]` menerapkan setiap gaya ke baris yang bersesuaian.

```csharp
// Import the DataTable into the first worksheet, applying the style array
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells.ImportDataTable(dataTable, true, "A1", rowStyles);
```

Poin penting:

* `true` memberi tahu Aspose.Cells untuk menulis header kolom.  
* `"A1"` menandai sel kiri‑atas tempat data dimulai.  
* Menyediakan `rowStyles` menjamin setiap baris yang diimpor menerima warna latar belakang yang tepat.

## Langkah 5: Simpan workbook yang telah diberi gaya ke disk

Akhirnya simpan workbook. Langkah ini memenuhi tujuan **save excel file c#**.

```csharp
using System.IO;

// Define the output path – adjust as needed
string outputPath = Path.Combine(
    Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
    "StyledReport.xlsx");

// Save the workbook
workbook.Save(outputPath);

Console.WriteLine($"Workbook saved to: {outputPath}");
```

Saat Anda membuka `StyledReport.xlsx` Anda akan melihat baris header dengan gaya default dan setiap baris data berwarna bergantian antara LightYellow dan LightCyan.

## Contoh lengkap yang dapat dijalankan

Copy, paste, dan jalankan program mandiri berikut:

```csharp
using System;
using System.Data;
using System.Drawing;
using System.IO;
using Aspose.Cells;

class Program
{
    static void Main()
    {
        // Step 1: Create sample data
        DataTable dataTable = GetSampleData();

        // Step 2: Initialize workbook
        var workbook = new Workbook();

        // Step 3: Build alternating row styles
        Style[] rowStyles = new Style[dataTable.Rows.Count];
        for (int i = 0; i < rowStyles.Length; i++)


## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber daya menyertakan contoh kode lengkap yang dapat dijalankan dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Menerapkan Warna Baris Bergantian di Excel dengan C# – Panduan Lengkap](/cells/english/net/excel-colors-and-background-settings/apply-alternating-row-colors-in-excel-with-c-complete-guide/)
- [Menambahkan warna latar belakang excel – Gaya Baris Bergantian dalam C#](/cells/english/net/excel-colors-and-background-settings/add-background-color-excel-alternating-row-styles-in-c/)
- [Cara menambahkan warna kolom bergantian di Excel menggunakan C#](/cells/english/net/excel-colors-and-background-settings/how-to-add-alternating-column-colors-in-excel-using-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}