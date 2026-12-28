---
category: general
date: 2026-12-28
description: Hapus autofilter dari Excel menggunakan C# dan Aspose.Cells. Pelajari
  cara menghapus autofilter, mematikan autofilter, dan menghapus filter tabel Excel
  dalam beberapa langkah sederhana.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from excel
- how to delete autofilter
- turn off autofilter
- delete excel table filter
language: id
lastmod: 2026-12-28
og_description: Hapus autofilter dari Excel secara instan. Ikuti panduan ini untuk
  menghapus autofilter, mematikan autofilter, dan membersihkan tabel Excel menggunakan
  Aspose.Cells.
og_image_alt: Screenshot showing Excel worksheet after remove autofilter from excel
og_title: Hapus autofilter dari Excel dengan Aspose.Cells – panduan cepat C#
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: remove autofilter from excel using C# and Aspose.Cells. Learn how to
    delete autofilter, turn off autofilter, and delete excel table filter in a few
    simple steps.
  headline: How to remove autofilter from Excel with Aspose.Cells
  type: TechArticle
tags:
- Aspose.Cells
- C#
- Excel automation
title: Cara menghapus autofilter dari Excel dengan Aspose.Cells
url: /id/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-with-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara menghapus autofilter dari Excel dengan Aspose.Cells

Jika Anda perlu **menghapus autofilter dari Excel**, panduan ini menunjukkan solusi lengkap yang siap dijalankan. Baik Anda sedang membersihkan laporan, menyiapkan data untuk impor, atau hanya menginginkan workbook yang rapi, Anda akan belajar cara menghapus autofilter, mematikan autofilter, dan menghapus filter tabel excel menggunakan API Aspose.Cells.

Tutorial ini mencakup semua yang Anda butuhkan: paket NuGet yang diperlukan, penjelasan kode langkah demi langkah, dan tip untuk menangani kasus tepi seperti beberapa tabel pada lembar yang sama. Pada akhir tutorial, Anda akan memiliki metode C# yang dapat digunakan kembali yang menghapus UI AutoFilter sambil mempertahankan data tabel yang mendasarinya.

## Menghapus autofilter dari Excel – ikhtisar

## Prasyarat

* .NET 6.0 atau lebih baru (kode ini juga berfungsi dengan .NET Core 3.1 dan .NET Framework 4.7+)
* Visual Studio 2022 atau IDE C# apa pun yang Anda sukai
* Lisensi Aspose.Cells (evaluasi gratis dapat digunakan untuk pengujian)
* Workbook yang sudah berisi AutoFilter (file contoh `TableWithAutoFilter.xlsx` digunakan dalam contoh)

## Instal Aspose.Cells

Add the Aspose.Cells package to your project:

```bash
dotnet add package Aspose.Cells
```

Atau gunakan UI NuGet Package Manager di Visual Studio. Paket ini menyediakan kelas `Workbook`, `Worksheet`, dan `Table` yang diperlukan untuk memanipulasi file Excel.

## Langkah 1: Muat workbook yang berisi tabel dengan AutoFilter

```csharp
using Aspose.Cells;

// Provide the full path to the source workbook
string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";

Workbook workbook = new Workbook(sourcePath);
```

*Mengapa langkah ini penting*: Memuat workbook membuat representasi dalam memori dari file Excel, memungkinkan Anda memeriksa dan memodifikasi isinya tanpa membuka Excel secara langsung.

## Langkah 2: Akses worksheet yang menyimpan tabel

```csharp
// Index 0 refers to the first worksheet; adjust if your table is elsewhere
Worksheet worksheet = workbook.Worksheets[0];
```

Jika Anda memiliki beberapa worksheet, Anda dapat menemukan yang tepat dengan nama:

```csharp
Worksheet worksheet = workbook.Worksheets["DataSheet"];
```

## Langkah 3: Ambil tabel (ListObject) yang ingin Anda bersihkan

```csharp
// The first ListObject on the sheet is accessed with index 0
Table table = worksheet.ListObjects[0];
```

*Tip*: Ketika sebuah sheet berisi beberapa tabel, iterasi melalui `worksheet.ListObjects` dan pilih yang `DisplayName`‑nya cocok dengan target Anda.

## Langkah 4: Hapus AutoFilter sambil mempertahankan tabel tetap utuh

```csharp
// Clear any filter criteria applied to the table
if (table.AutoFilter != null)
{
    // Remove all filter columns – this effectively turns off the AutoFilter UI
    table.AutoFilter.FilterColumns.Clear();
}
```

Kode di atas **mematikan autofilter** untuk tabel yang dipilih tanpa menghapus tabel itu sendiri. Semua baris tetap terlihat, dan rumus yang merujuk ke tabel tetap berfungsi.

### Cara menghapus autofilter dari beberapa tabel

```csharp
foreach (Table tbl in worksheet.ListObjects)
{
    if (tbl.AutoFilter != null)
    {
        tbl.AutoFilter.FilterColumns.Clear(); // delete autofilter for each table
    }
}
```

Loop ini memastikan bahwa **cara menghapus autofilter** dari setiap tabel pada sheet ditangani dalam satu kali iterasi.

## Langkah 5: Simpan workbook tanpa UI AutoFilter

```csharp
// Choose a new file name to avoid overwriting the original
string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";
workbook.Save(outputPath);
```

Setelah disimpan, membuka `Output_NoAutoFilter.xlsx` di Excel menampilkan tabel tanpa dropdown filter—tepat seperti yang Anda harapkan ketika Anda **menghapus autofilter dari excel**.

## Contoh lengkap yang dapat dijalankan

Berikut adalah program lengkap yang menggabungkan semua langkah. Salin ke aplikasi console dan jalankan.

```csharp
using System;
using Aspose.Cells;

namespace RemoveAutoFilterDemo
{
    class Program
    {
        static void Main()
        {
            // Paths – adjust to your environment
            string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";
            string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";

            // 1. Load workbook
            Workbook workbook = new Workbook(sourcePath);

            // 2. Get the first worksheet
            Worksheet worksheet = workbook.Worksheets[0];

            // 3. Ensure the worksheet contains at least one table
            if (worksheet.ListObjects.Count == 0)
            {
                Console.WriteLine("No tables found on the worksheet.");
                return;
            }

            // 4. Access the first table (ListObject)
            Table table = worksheet.ListObjects[0];

            // 5. Remove the AutoFilter – this **turns off autofilter** for the table
            if (table.AutoFilter != null)
            {
                table.AutoFilter.FilterColumns.Clear();
            }

            // Optional: remove autofilter from all tables on the sheet
            // foreach (Table tbl in worksheet.ListObjects)
            // {
            //     if (tbl.AutoFilter != null) tbl.AutoFilter.FilterColumns.Clear();
            // }

            // 6. Save the modified workbook
            workbook.Save(outputPath);

            Console.WriteLine($"AutoFilter removed. Saved file: {outputPath}");
        }
    }
}
```

**Expected output**  
When you run the program, the console prints:

```
AutoFilter removed. Saved file: C:\Data\Output_NoAutoFilter.xlsx
```

Membuka file Excel yang dihasilkan menampilkan tabel tanpa panah filter apa pun, mengonfirmasi bahwa operasi **menghapus filter tabel excel** berhasil.

## Pertanyaan umum dan

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang terkait erat dan membangun pada teknik yang ditunjukkan dalam panduan ini. Setiap sumber daya menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Cara menghapus autofilter dari tabel Excel menggunakan C#](/cells/english/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-tables-using-c/)
- [Hapus AutoFilter dari Excel – Panduan Lengkap C#](/cells/english/net/excel-autofilter-validation/remove-autofilter-from-excel-complete-c-guide/)
- [Bersihkan UI filter di Excel dengan C# – Hapus Tombol AutoFilter](/cells/english/net/excel-autofilter-validation/clear-filter-ui-in-excel-with-c-remove-autofilter-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}