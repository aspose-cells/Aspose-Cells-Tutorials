---
category: general
date: 2026-11-28
description: Pelajari cara menyimpan workbook sebagai CSV, menambahkan apostrof di
  depan nilai sel, dan mengatur CultureInfo ja‑JP menggunakan Aspose.Cells.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save workbook as csv
- prepend apostrophe to cell
- set cultureinfo ja-jp
language: id
lastmod: 2026-11-28
og_description: Simpan buku kerja sebagai CSV, tambahkan apostrof di depan nilai sel,
  dan atur CultureInfo ja-JP dengan Aspose.Cells. Ikuti tutorial langkah demi langkah
  ini.
og_image_alt: Screenshot showing Aspose.Cells code that saves a workbook as CSV
og_title: Simpan buku kerja sebagai CSV, tambahkan apostrof di depan sel, dan atur
  budaya ja-JP – Panduan Aspose.Cells
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to save workbook as CSV, prepend apostrophe to cell values,
    and set CultureInfo ja-JP using Aspose.Cells.
  headline: How to save workbook as CSV and format cells
  type: TechArticle
- description: Learn how to save workbook as CSV, prepend apostrophe to cell values,
    and set CultureInfo ja-JP using Aspose.Cells.
  name: How to save workbook as CSV and format cells
  steps:
  - name: Export a workbook to CSV with a fixed number of significant digits.
    text: Export a workbook to CSV with a fixed number of significant digits.
  - name: Export a table as a string and prepend an apostrophe to each cell so Excel
      treats the content as text.
    text: Export a table as a string and prepend an apostrophe to each cell so Excel
      treats the content as text.
  - name: Parse a date string using the Japanese Emperor (Reiwa) calendar.
    text: Parse a date string using the Japanese Emperor (Reiwa) calendar.
  - name: Force dynamic‑array formulas to recalculate on demand.
    text: Force dynamic‑array formulas to recalculate on demand.
  - name: '`NumbersSigDigits.csv` – numeric values limited to five significant digits.'
    text: '`NumbersSigDigits.csv` – numeric values limited to five significant digits.'
  - name: '`TableAsString.xlsx` – every cell value begins with an apostrophe, forcing
      text format.'
    text: '`TableAsString.xlsx` – every cell value begins with an apostrophe, forcing
      text format.'
  - name: '`JapaneseDate.xlsx` – cell A1 contains the date *2024‑04‑03* (Reiwa 3)
      as a true `DateTime`.'
    text: '`JapaneseDate.xlsx` – cell A1 contains the date *2024‑04‑03* (Reiwa 3)
      as a true `DateTime`.'
  - name: The original workbook (`Numbers.xlsx`) now has up‑to‑date dynamic‑array
      formula results.
    text: The original workbook (`Numbers.xlsx`) now has up‑to‑date dynamic‑array
      formula results.
  type: HowTo
tags:
- Aspose.Cells
- CSV export
- Excel automation
title: Cara menyimpan buku kerja sebagai CSV dan memformat sel
url: /id/net/csv-file-handling/how-to-save-workbook-as-csv-and-format-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara menyimpan workbook sebagai CSV dan memformat sel

Jika Anda perlu **save workbook as CSV** sambil mempertahankan presisi numerik, panduan ini menunjukkan secara tepat cara melakukannya. Kami juga akan mendemonstrasikan cara **prepend apostrophe to cell** nilai dan **set CultureInfo ja-JP** untuk tanggal era Jepang, semuanya dengan Aspose.Cells .NET.

Anda akan melalui empat langkah praktis:

1. Ekspor workbook ke CSV dengan jumlah digit signifikan yang tetap.  
2. Ekspor tabel sebagai string dan prepend apostrophe ke setiap sel sehingga Excel memperlakukan kontennya sebagai teks.  
3. Parse string tanggal menggunakan kalender Kaisar Jepang (Reiwa).  
4. Paksa formula dynamic‑array untuk dihitung ulang sesuai permintaan.

Tutorial ini mengasumsikan Anda memiliki versi terbaru **Aspose.Cells for .NET** (v25.10 atau lebih baru) dan lingkungan pengembangan .NET seperti Visual Studio.

## Prasyarat

- .NET 6.0 SDK atau lebih baru.  
- Paket NuGet Aspose.Cells for .NET (`Install-Package Aspose.Cells`).  
- File contoh Excel `Numbers.xlsx` ditempatkan di direktori yang dapat ditulis.  
- Pengetahuan dasar C#.

---

## Langkah 1: Save workbook as CSV dengan digit signifikan terbatas

Saat mengekspor data numerik ke CSV, Anda sering ingin mengontrol jumlah digit signifikan untuk menghindari representasi floating‑point yang panjang.

```csharp
using Aspose.Cells;
using Aspose.Cells.Export;

// Load the source workbook
Workbook wb = new Workbook("YOUR_DIRECTORY/Numbers.xlsx");

// Configure CSV options
CsvSaveOptions csvOpts = new CsvSaveOptions
{
    SignificantDigits = 5   // keep only 5 significant digits
};

// Save as CSV
wb.Save("YOUR_DIRECTORY/NumbersSigDigits.csv", csvOpts);
```

**Mengapa ini berhasil:** `CsvSaveOptions.SignificantDigits` memberi tahu Aspose.Cells untuk membulatkan setiap sel numerik ke presisi yang ditentukan sebelum menulis file CSV. Ini mencegah alat downstream menginterpretasikan notasi ilmiah atau tempat desimal yang berlebihan.

**Tip:** Jika Anda memerlukan delimiter yang berbeda (mis., titik koma untuk locale Eropa), atur `csvOpts.Separator` sesuai.

---

## Langkah 2: Prepend apostrophe ke nilai sel saat mengekspor tabel sebagai string

Excel memperlakukan apostrof di awal (`'`) sebagai indikator bahwa konten sel adalah *teks*, bukan angka atau tanggal. Ini berguna ketika Anda ingin mempertahankan nol di depan atau mencegah auto‑formatting.

```csharp
using Aspose.Cells;
using Aspose.Cells.Export;

// Re‑use the workbook loaded earlier (or load a new one)
ExportTableOptions tblOpts = new ExportTableOptions
{
    ExportAsString = true   // export each cell as a string
};

// Hook into the cell export event
tblOpts.CellExported += (sender, e) =>
{
    // Prepend an apostrophe to force text format
    e.Value = $"'{e.Value}";
};

// Export the entire worksheet as an XLSX file where each cell is a string
wb.Save("YOUR_DIRECTORY/TableAsString.xlsx", SaveFormat.Xlsx, tblOpts);
```

**Mengapa ini berhasil:** Event `CellExported` dipicu untuk setiap sel selama proses ekspor. Dengan memodifikasi `e.Value` kami menyisipkan apostrof sebelum nilai asli, memastikan Excel membaca sel sebagai teks saat file dibuka.

**Kasus khusus:** Jika sebuah sel sudah dimulai dengan apostrof, kode akan menambahkan satu lagi, menghasilkan apostrof ganda di depan. Untuk menghindarinya, Anda dapat memeriksa `if (!e.Value.StartsWith("'"))` sebelum menambahkan.

---

## Langkah 3: Set CultureInfo ja-JP untuk memparse tanggal era Jepang

Tanggal Jepang dapat diekspresikan menggunakan nama era (mis., *Reiwa*). Aspose.Cells dapat menginterpretasikan string ini ketika Anda menyediakan `CultureInfo` yang sesuai.

```csharp
using System.Globalization;
using Aspose.Cells;

// Create a new workbook and get the first worksheet
Workbook wbJp = new Workbook();
Worksheet wsJp = wbJp.Worksheets[0];

// Target cell A1
Cell cell = wsJp.Cells[0, 0];

// Put a Reiwa era date string using Japanese culture
cell.PutValue("R3/4/2024", new CultureInfo("ja-JP"));
```

**Mengapa ini berhasil:** Overload `PutValue` yang menerima `CultureInfo` memparse string sesuai aturan budaya *ja-JP*, mengenali awalan "R" sebagai era Reiwa. Sel yang dihasilkan menyimpan nilai `DateTime` yang tepat.

**Tip:** Jika Anda perlu memformat sel kembali ke representasi era, atur format nomor gaya sel menjadi `"ggge年m月d日"` (atau pola yang sesuai) setelah nilai disimpan.

---

## Langkah 4: Paksa formula dynamic‑array untuk dihitung ulang sesuai permintaan

Mulai Aspose.Cells v25.10, formula dynamic‑array (mis., `FILTER`, `SORT`) dihitung ulang secara otomatis. Namun, Anda dapat secara eksplisit mengaktifkan perilaku ini pada versi lama atau memperkuatnya setelah perubahan programatik.

```csharp
using Aspose.Cells;

// Assume 'wb' is the workbook from Step 1
wb.Settings.CalculateOptions = new CalculationOptions
{
    // Ensure dynamic‑array formulas are recalculated when Calculate() is called
    RecalculateDynamicArrayFormulas = true
};

// Trigger calculation for the entire workbook
wb.Calculate();
```

**Mengapa ini berhasil:** Menetapkan `RecalculateDynamicArrayFormulas` ke `true` memberi tahu mesin kalkulasi untuk memperlakukan formula dynamic‑array seperti formula lainnya selama pemanggilan manual `Calculate()`. Ini penting ketika Anda memodifikasi data sumber secara programatik dan memerlukan hasil array yang bergantung untuk diperbarui secara instan.

---

## Contoh kerja lengkap

Berikut adalah program tunggal yang berdiri sendiri yang menggabungkan keempat langkah. Jalankan sebagai aplikasi konsol setelah menginstal paket NuGet Aspose.Cells.

```csharp
using System;
using System.Globalization;
using Aspose.Cells;
using Aspose.Cells.Export;

class Program
{
    static void Main()
    {
        // ---------- Step 1: CSV export ----------
        Workbook wb = new Workbook("YOUR_DIRECTORY/Numbers.xlsx");
        CsvSaveOptions csvOpts = new CsvSaveOptions { SignificantDigits = 5 };
        wb.Save("YOUR_DIRECTORY/NumbersSigDigits.csv", csvOpts);

        // ---------- Step 2: Export table as string with apostrophe ----------
        ExportTableOptions tblOpts = new ExportTableOptions { ExportAsString = true };
        tblOpts.CellExported += (sender, e) =>
        {
            if (!e.Value.StartsWith("'"))
                e.Value = $"'{e.Value}";
        };
        wb.Save("YOUR_DIRECTORY/TableAsString.xlsx", SaveFormat.Xlsx, tblOpts);

        // ---------- Step 3: Japanese era date parsing ----------
        Workbook wbJp = new Workbook();
        Worksheet wsJp = wbJp.Worksheets[0];
        Cell cell = wsJp.Cells[0, 0];
        cell.PutValue("R3/4/2024", new CultureInfo("ja-JP"));
        wbJp.Save("YOUR_DIRECTORY/JapaneseDate.xlsx");

        // ---------- Step 4: Force dynamic‑array recalculation ----------
        wb.Settings.CalculateOptions = new CalculationOptions
        {
            RecalculateDynamicArrayFormulas = true
        };
        wb.Calculate();

        Console.WriteLine("All operations completed successfully.");
    }
}
```

**Output yang diharapkan:** Program membuat empat file di `YOUR_DIRECTORY`:

1. `NumbersSigDigits.csv` – nilai numerik dibatasi hingga lima digit signifikan.  
2. `TableAsString.xlsx` – setiap nilai sel diawali dengan apostrof, memaksa format teks.  
3. `JapaneseDate.xlsx` – sel A1 berisi tanggal *2024‑04‑03* (Reiwa 3) sebagai `DateTime` yang sebenarnya.  
4. Workbook asli (`Numbers.xlsx`) kini memiliki hasil formula dynamic‑array yang terbaru.

---

## Kesimpulan

Anda sekarang tahu cara **save workbook as CSV** dengan presisi terkontrol, **prepend apostrophe to cell** nilai saat mengekspor tabel, dan **set CultureInfo ja-JP** untuk memparse tanggal era Jepang menggunakan Aspose.Cells. Selain itu, Anda dapat memastikan bahwa formula dynamic‑array dihitung ulang ketika Anda memanggil `Calculate()`.

### Apa selanjutnya?

- **Sesuaikan delimiter CSV** (titik koma, tab) melalui `CsvSaveOptions.Separator`.  
- **Terapkan conditional formatting** untuk menyoroti sel yang memerlukan apostrof.  
- **Ekspor ke locale lain** dengan mengganti `new CultureInfo("ja-JP")` dengan `new CultureInfo("fr-FR")`, dll.  
- **Jelajahi opsi evaluasi formula** seperti perhitungan multi‑threaded untuk workbook besar.

Silakan bereksperimen dengan teknik ini dalam proyek Anda sendiri, dan bagikan temuan Anda di komentar. Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode kerja lengkap dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Cara menyimpan workbook sebagai CSV dengan format presisi menggunakan Aspose.Cells](/cells/english/net/csv-file-handling/how-to-save-workbook-as-csv-with-precise-formatting-using-as/)
- [Cara mengekspor workbook Excel ke CSV dengan Aspose.Cells di C#](/cells/english/net/csv-file-handling/how-to-export-excel-workbook-to-csv-with-aspose-cells-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}