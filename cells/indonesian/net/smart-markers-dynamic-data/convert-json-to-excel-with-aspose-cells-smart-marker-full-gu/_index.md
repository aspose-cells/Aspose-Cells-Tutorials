---
category: document-processing
date: 2026-12-20
description: Convert JSON to Excel using Aspose.Cells Smart Marker and export the
  worksheet to TXT, creating a result text file in minutes.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert JSON to Excel
- aspose cells smart marker
- export worksheet to txt
- generate txt from excel
- export result text file
language: id
lastmod: 2026-12-20
og_description: Konversi JSON ke Excel menggunakan Aspose.Cells Smart Marker. Pelajari
  cara mengekspor lembar kerja ke TXT dan menghasilkan file teks hasil dengan cepat.
og_image_alt: Illustration of JSON data flowing into an Excel sheet and being saved
  as a TXT file
og_title: Konversi JSON ke Excel dengan Aspose.Cells Smart Marker – langkah demi langkah
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Convert JSON to Excel using Aspose.Cells Smart Marker and export the
    worksheet to TXT, creating a result text file in minutes.
  headline: Convert JSON to Excel with Aspose.Cells Smart Marker – full guide
  type: TechArticle
- description: Convert JSON to Excel using Aspose.Cells Smart Marker and export the
    worksheet to TXT, creating a result text file in minutes.
  name: Convert JSON to Excel with Aspose.Cells Smart Marker – full guide
  steps:
  - name: '**Define the JSON source** – a simple array of objects.'
    text: '**Define the JSON source** – a simple array of objects.'
  - name: '**Create a workbook and add a Smart Marker** that expects a single value
      (the whole JSON array).'
    text: '**Create a workbook and add a Smart Marker** that expects a single value
      (the whole JSON array).'
  - name: '**Configure Smart Marker options** so the array is treated as one entity
      (`ArrayAsSingle = true`).'
    text: '**Configure Smart Marker options** so the array is treated as one entity
      (`ArrayAsSingle = true`).'
  - name: '**Process the Smart Marker** and **export the worksheet to TXT** using
      `ExportDataTable` and `File.WriteAllText`.'
    text: '**Process the Smart Marker** and **export the worksheet to TXT** using
      `ExportDataTable` and `File.WriteAllText`.'
  - name: '**Verify** that the generated text file contains the expected output.'
    text: '**Verify** that the generated text file contains the expected output.'
  type: HowTo
tags:
- Aspose.Cells
- JSON
- Excel automation
- Text export
title: Convert JSON to Excel with Aspose.Cells Smart Marker – full guide
url: /id/net/smart-markers-dynamic-data/convert-json-to-excel-with-aspose-cells-smart-marker-full-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Mengonversi JSON ke Excel dengan Aspose.Cells Smart Marker – panduan lengkap

Jika Anda perlu **mengonversi JSON ke Excel**, tutorial ini menunjukkan cara singkat melakukannya dengan Aspose.Cells Smart Marker. Anda juga akan belajar cara **mengekspor worksheet ke TXT** dan **menghasilkan file teks hasil** tanpa meninggalkan proyek .NET Anda.

Bekerja dengan data JSON dalam spreadsheet adalah kebutuhan umum—baik Anda membangun dasbor pelaporan, mengimpor hasil API, atau menyiapkan data untuk analitik lanjutan. Aspose.Cells Smart Marker memungkinkan Anda memetakan struktur JSON langsung ke sel Excel, dan API yang sama dapat menulis lembar akhir ke file teks biasa. Pada akhir panduan ini Anda akan memiliki program yang dapat dijalankan yang:

* Membaca array JSON,
* Menyisipkan Smart Marker yang memperlakukan seluruh array sebagai satu nilai,
* Memproses Smart Marker, dan
* Mengekspor file teks hasil ke lokasi pilihan Anda.

## Prasyarat

| Persyaratan | Alasan |
|-------------|--------|
| .NET 6.0 atau lebih baru | Aspose.Cells untuk .NET mendukung .NET 6+ dan menyediakan kelas `SmartMarkerOptions`. |
| Paket NuGet Aspose.Cells untuk .NET | Perpustakaan berisi `Workbook`, `Worksheet`, dan fungsionalitas Smart Marker. |
| Pengetahuan dasar C# | Kode menggunakan konstruk standar C# (`string`, inisialisasi objek). |
| IDE (Visual Studio, Rider, atau VS Code) | Untuk mengompilasi dan menjalankan contoh. |

Instal paket melalui .NET CLI:

```bash
dotnet add package Aspose.Cells
```

## Gambaran solusi

1. **Tentukan sumber JSON** – sebuah array objek sederhana.  
2. **Buat workbook dan tambahkan Smart Marker** yang mengharapkan satu nilai (seluruh array JSON).  
3. **Konfigurasikan opsi Smart Marker** sehingga array diperlakukan sebagai satu entitas (`ArrayAsSingle = true`).  
4. **Proses Smart Marker** dan **ekspor worksheet ke TXT** menggunakan `ExportDataTable` serta `File.WriteAllText`.  
5. **Verifikasi** bahwa file teks yang dihasilkan berisi output yang diharapkan.

Di bawah setiap langkah Anda akan melihat kode tepatnya dan penjelasan singkat tentang **mengapa** langkah tersebut penting.

## Langkah 1: Tentukan sumber JSON yang akan digunakan oleh Smart Marker

```csharp
// Step 1: Define the JSON source that will be used by the Smart Marker
string jsonString = "[{\"Name\":\"Alice\"},{\"Name\":\"Bob\"}]";
```

*Mengapa ini penting*:  
Smart Marker membaca string JSON pada waktu runtime. Dengan menyimpan JSON dalam variabel `string` Anda dapat menggantinya nanti dengan pembacaan file (`File.ReadAllText`) atau respons HTTP tanpa mengubah bagian kode lainnya.

## Langkah 2: Buat workbook baru dan dapatkan worksheet pertama

```csharp
// Step 2: Create a new workbook and get the first worksheet
Workbook workbook = new Workbook();                     // an empty Excel file in memory
Worksheet worksheet = workbook.Worksheets[0];           // the default first sheet
```

*Mengapa ini penting*:  
`Workbook` mewakili file Excel. Mengakses `Worksheets[0]` memberi Anda pegangan ke lembar pertama tempat Smart Marker akan ditempatkan.

## Langkah 3: Sisipkan Smart Marker yang mengharapkan satu nilai (seluruh array JSON)

```csharp
// Step 3: Insert a Smart Marker that expects a single value (the whole JSON array)
worksheet.Cells["A1"].PutValue("&=SmartMarker:JsonArray");
```

*Mengapa ini penting*:  
Marker `&=SmartMarker:JsonArray` memberi tahu Aspose.Cells untuk mengganti sel dengan nilai variabel `JsonArray` (string JSON dari langkah 1). Karena kami akan mengatur `ArrayAsSingle = true`, seluruh array dimasukkan sebagai nilai sel tunggal alih-alih memperluas menjadi baris.

## Langkah 4: Konfigurasikan opsi Smart Marker agar memperlakukan seluruh array sebagai satu nilai

```csharp
// Step 4: Configure Smart Marker options to treat the entire array as one value
SmartMarkerOptions smartMarkerOptions = new SmartMarkerOptions
{
    ArrayAsSingle = true   // The whole JSON array is processed as a single entity
};
```

*Mengapa ini penting*:  
`ArrayAsSingle` adalah pengaturan kunci untuk **mengonversi JSON ke Excel** ketika Anda menginginkan teks JSON mentah muncul di sel. Tanpa pengaturan ini, Aspose.Cells akan mencoba memetakan setiap elemen array ke baris terpisah, yang bukan yang kita butuhkan untuk ekspor sederhana.

## Langkah 5: Proses Smart Marker dan ekspor worksheet ke file TXT

```csharp
// Step 5: Process the Smart Marker and export the worksheet to a TXT file
workbook.CalculateFormula(smartMarkerOptions); // runs the Smart Marker engine

// Export the used range of the worksheet to a DataTable
DataTable dt = worksheet.ExportDataTable(0, 0, true);

// Write the DataTable content to a plain‑text file (tab‑delimited by default)
string outputPath = Path.Combine(Environment.CurrentDirectory, "Result.txt");
File.WriteAllText(outputPath, ConvertDataTableToText(dt));

Console.WriteLine($"Result text file created at: {outputPath}");
```

```csharp
// Helper method that converts a DataTable to a tab‑delimited string
static string ConvertDataTableToText(DataTable table)
{
    var lines = new List<string>();

    // Optional: include column headers
    lines.Add(string.Join("\t", table.Columns.Cast<DataColumn>()
                                          .Select(col => col.ColumnName)));

    foreach (DataRow row in table.Rows)
    {
        lines.Add(string.Join("\t", row.ItemArray));
    }

    return string.Join(Environment.NewLine, lines);
}
```

*Mengapa ini penting*:  

* `Workbook.CalculateFormula` menjalankan mesin Smart Marker dengan opsi yang telah kami definisikan.  
* `Worksheet.ExportDataTable` mengekstrak rentang yang digunakan ke dalam `DataTable`.  
* `File.WriteAllText` menulis data tersebut ke `Result.txt`, memenuhi kebutuhan **mengekspor file teks hasil**.  
* Metode bantu memformat tabel sebagai file teks ber‑delimiter tab, yang merupakan tata letak default saat mengekspor ke TXT.

### Output yang diharapkan

Setelah menjalankan program, buka `Result.txt`. Anda akan melihat satu baris yang berisi array JSON:

```
[{"Name":"Alice"},{"Name":"Bob"}]
```

Jika Anda juga menyimpan workbook (`workbook.Save("Output.xlsx")`) Anda akan melihat string JSON yang sama di sel **A1**.

## Contoh lengkap yang dapat dijalankan

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.IO;
using Aspose.Cells;

class JsonToExcelDemo
{
    static void Main()
    {
        // 1. JSON source
        string jsonString = "[{\"Name\":\"Alice\"},{\"Name\":\"Bob\"}]";

        // 2. Create workbook and worksheet
        Workbook workbook = new Workbook();
        Worksheet worksheet = workbook.Worksheets[0];

        // 3. Insert Smart Marker that expects the whole JSON array
        worksheet.Cells["A1"].PutValue("&=SmartMarker:JsonArray");

        // 4. Configure Smart Marker to treat the array as a single value
        SmartMarkerOptions options = new SmartMarkerOptions
        {
            ArrayAsSingle = true
        };

        // 5. Process Smart Marker
        workbook.CalculateFormula(options);

        // 6. Export worksheet content to a TXT file
        DataTable dt = worksheet.ExportDataTable(0, 0, true);
        string txtPath = Path.Combine(Environment.CurrentDirectory, "Result.txt");
        File.WriteAllText(txtPath, ConvertDataTableToText(dt));

        Console.WriteLine($"JSON has been converted to Excel and exported to: {txtPath}");
    }

    // Helper: convert DataTable to tab‑delimited text
    static string ConvertDataTableToText(DataTable table)
    {
        var lines = new List<string>();
        lines.Add(string.Join("\t", table.Columns.Cast<DataColumn>()
                                                .Select(col => col.ColumnName)));
        foreach (DataRow row in table.Rows)
        {
            lines.Add(string.Join("\t", row.ItemArray));
        }
        return string.Join(Environment.NewLine, lines);
    }
}
```

Salin kode ke dalam proyek konsol baru, pulihkan paket NuGet Aspose.Cells, dan jalankan. Program akan **mengonversi JSON ke Excel**, menempatkan string JSON di sel **A1**, dan **menghasilkan TXT dari Excel** bernama `Result.txt`.

## Variasi umum dan kasus tepi

| Skenario | Penyesuaian |
|----------|------------|
| **Payload JSON besar** (megabyte) | Tingkatkan `Workbook.Settings.MaxRows` jika Anda perlu memperluas baris, atau tulis JSON langsung ke file teks tanpa melibatkan Excel. |
| **Objek bersarang** (mis. `[{ "User": {"Name":"Alice"}}]`) | Gunakan Smart Marker yang lebih spesifik seperti `&=SmartMarker:User.Name` dan atur `ArrayAsSingle = false` untuk memperluas baris. |
| **Butuh header kolom** | Tulis baris header sebelum marker (`worksheet.Cells["A1"].PutValue("UserData");`) dan mulai marker di `A2`. |
| **Ekspor ke CSV alih‑alih TXT** | Ganti metode bantu dengan `workbook.Save("Result.csv", SaveFormat.CSV);`. |
| **Beberapa array JSON** | Definisikan marker tambahan (`&=SmartMarker:AnotherArray`) dan proses mereka dengan `SmartMarkerOptions` terpisah jika memerlukan penanganan berbeda. |

### Tips pro

Saat Anda **mengekspor worksheet ke TXT**, pemisah default adalah karakter tab. Jika Anda memerlukan file ber‑delimiter koma, ubah metode bantu untuk menggunakan `,` sebagai pemisah:

```csharp
lines.Add(string.Join(",", row.ItemArray));
```

## Kesimpulan

Anda kini memiliki pola lengkap, siap produksi untuk **mengonversi JSON ke Excel** menggunakan Aspose.Cells Smart Marker, dan Anda tahu cara **mengekspor worksheet ke TXT** untuk **menghasilkan file teks hasil**. Pendekatan ini membuat kode Anda singkat, menghindari parsing manual, dan bekerja dengan JSON apa pun yang dapat direpresentasikan sebagai string.

Selanjutnya, pertimbangkan untuk mengeksplor:

* Fitur lanjutan **Aspose.Cells Smart Marker** seperti looping atas koleksi,
* Menulis file Excel ke format lain (`XLSX`, `CSV`) untuk kompatibilitas lebih luas,
* Menggunakan **file teks hasil** sebagai langkah perantara untuk pipeline data yang mengonsumsi input teks biasa.

Silakan bereksperimen dengan struktur JSON yang berbeda, tambahkan styling ke lembar Excel, atau rangkaikan beberapa Smart Marker bersama. Selamat coding!


## Apa yang Harus Anda Pelajari Selanjutnya?


Tutorial berikut mencakup topik terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah‑demi‑langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Create Excel from JSON data using Aspose.Cells Smart Marker in .NET](/cells/english/net/smart-markers-dynamic-data/how-to-create-excel-from-json-data-with-aspose-cells-and-sma/)
- [How to convert JSON to Excel and populate Excel from JSON using Aspose.Cells](/cells/english/java/excel-import-export/how-to-convert-json-to-excel-and-populate-excel-from-json-us/)
- [How to export txt from Excel using Java and Aspose.Cells](/cells/english/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}