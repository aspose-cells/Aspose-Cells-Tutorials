---
category: general
date: 2026-12-20
description: Gunakan fungsi expand di Excel dengan Java untuk membuat rumus array
  dinamis—panduan langkah demi langkah untuk otomatisasi Excel.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- use expand function in excel
- Aspose.Cells Java
- Excel dynamic array
- Java Excel automation
- EXPAND formula example
- calculate formulas programmatically
language: id
lastmod: 2026-12-20
og_description: Use expand function in Excel with Java to create dynamic arrays. Learn
  the full workflow, from workbook creation to formula evaluation.
og_image_alt: Screenshot of Java code creating an Excel workbook that uses the EXPAND
  function
og_title: Gunakan fungsi expand di Excel dengan Java – panduan pemrograman lengkap
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Use expand function in Excel with Java to build dynamic array formulas—step‑by‑step
    guide for Excel automation.
  headline: How to use expand function in Excel with Java and Aspose.Cells
  type: TechArticle
tags:
- Excel
- Java
- Aspose.Cells
title: How to use expand function in Excel with Java and Aspose.Cells
url: /id/java/formulas-functions/how-to-use-expand-function-in-excel-with-java-and-aspose-cel/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara menggunakan fungsi expand di Excel dengan Java dan Aspose.Cells

Jika Anda perlu **menggunakan fungsi expand di Excel** saat menghasilkan spreadsheet dari Java, panduan ini menunjukkan langkah‑langkah tepatnya. Anda akan melihat cara membuat workbook, menyisipkan rumus array‑dinamis `EXPAND`, memaksa perhitungan, dan membaca hasilnya—semua dengan Aspose.Cells untuk Java.

Tutorial ini mencakup semua yang diperlukan untuk mengotomatiskan rumus Excel, sehingga Anda dapat menyematkan array dinamis dalam laporan, dasbor, atau pipeline pemrosesan data tanpa intervensi manual.

## Prasyarat

Sebelum memulai, pastikan Anda memiliki:

* Java 17 atau yang lebih baru terpasang.
* Maven atau Gradle untuk mengelola dependensi.
* Lisensi Aspose.Cells untuk Java yang valid (atau versi evaluasi untuk pengujian).
* Familiaritas dasar dengan sintaks Java dan rumus Excel.

Bagian‑bagian berikut mengasumsikan proyek Maven standar.

## Langkah 1: Tambahkan Aspose.Cells ke proyek Anda

Tambahkan dependensi Aspose.Cells ke `pom.xml` Anda (atau entri Gradle yang setara). Perpustakaan ini menyediakan kelas `Workbook` dan `Worksheet` yang akan digunakan nanti.

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest stable version -->
</dependency>
```

> **Pro tip:** Jaga agar perpustakaan selalu terbaru; versi yang lebih baru menambahkan dukungan untuk fungsi Excel terbaru, termasuk `EXPAND`.

## Langkah 2: Buat workbook baru dan pilih lembar kerja pertama

Baris kode pertama membuat workbook kosong. Aspose.Cells secara otomatis menambahkan lembar kerja default, yang dapat Anda ambil dengan indeks 0.

```java
import com.aspose.cells.*;

public class ExpandFunctionDemo {
    public static void main(String[] args) throws Exception {
        // Step 2: Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();               // creates an empty .xlsx file in memory
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

Membuat workbook di memori berarti Anda tidak menyentuh sistem file sampai Anda secara eksplisit menyimpan, yang mempercepat unit test dan pemrosesan sisi server.

## Langkah 3: Isi sel sumber (B1) yang akan dirujuk oleh fungsi EXPAND

`EXPAND` memerlukan nilai sumber. Pada contoh ini, kami menempatkan angka **42** di sel **B1**. Anda dapat mengganti nilai tersebut dengan referensi ke rentang lain, sebuah rumus, atau named range.

```java
        // Populate source cell B1 with a sample value
        worksheet.getCells().get("B1").putValue(42);
```

> **Mengapa ini penting:** Fungsi `EXPAND` memperluas *nilai* B1 menjadi array yang lebih besar; jika B1 berisi rumus yang mengembalikan rentang, `EXPAND` akan menyebarkan rentang tersebut.

## Langkah 4: Tetapkan rumus EXPAND di A1

Sekarang sisipkan rumus array‑dinamis `EXPAND`. Sintaks `=EXPAND(B1,5,3)` memberi tahu Excel untuk membuat array **5 baris × 3 kolom** yang mengulang nilai dari B1.

```java
        // Step 4: Set a formula that expands the range of B1 to a 5‑row by 3‑column array
        worksheet.getCells().get("A1").setFormula("=EXPAND(B1,5,3)");
```

Fungsi `EXPAND` merupakan bagian dari keluarga array‑dinamis Excel yang diperkenalkan di Office 365. Versi Aspose.Cells 24.9+ mem‑parsing dan mengevaluasinya tanpa memerlukan instance Excel yang aktif.

## Langkah 5: Paksa perhitungan semua rumus

Aspose.Cells **tidak** menghitung rumus secara otomatis saat Anda menetapkannya. Anda harus memanggil mesin perhitungan secara eksplisit.

```java
        // Step 5: Force calculation of all formulas in the workbook
        workbook.calculateFormula();
```

Pemanggilan `calculateFormula()` memastikan hasil `EXPAND` terwujud di sel‑sel lembar kerja, sehingga dapat diakses melalui API.

## Langkah 6: Ambil nilai array yang telah diperluas

Setelah perhitungan, setiap sel di area yang diperluas berisi nilai sumber yang diulang. Anda dapat membaca sel mana saja; contoh ini membaca sel paling kiri atas **A1**.

```java
        // Step 6: Retrieve and display the result of the formula in A1
        String result = worksheet.getCells().get("A1").getStringValue();
        System.out.println("A1 = " + result); // Expected output: A1 = 42

        // Optionally, iterate over the whole 5x3 block to verify the expansion
        for (int row = 0; row < 5; row++) {
            for (int col = 0; col < 3; col++) {
                String cellRef = new CellArea(row, col).format(new Style()));
                // Simpler: use cell name conversion
                String address = CellsHelper.cellIndexToName(row, col);
                String value = worksheet.getCells().get(address).getStringValue();
                System.out.print(value + "\t");
            }
            System.out.println();
        }
    }
}
```

**Output konsol yang diharapkan**

```
A1 = 42
42	42	42	
42	42	42	
42	42	42	
42	42	42	
42	42	42	
```

Loop mencetak seluruh matriks 5 × 3, mengonfirmasi bahwa fungsi `EXPAND` menggandakan nilai sumber ke dimensi yang diminta.

## Langkah 7: Simpan workbook (opsional)

Jika Anda ingin memeriksa file di Excel, simpan ke disk. File yang disimpan akan menampilkan array yang sama ketika dibuka di versi Excel terbaru.

```java
        // Save the workbook for manual inspection
        workbook.save("ExpandFunctionDemo.xlsx");
    }
}
```

Menyimpan bersifat opsional untuk pipeline otomatis; workbook dalam memori sudah cukup untuk pemrosesan lebih lanjut (misalnya, streaming ke klien web).

## Variasi umum dan kasus tepi

| Skenario | Cara menyesuaikan kode |
|----------|-----------------------|
| **Sel sumber berisi rentang** | Atur `B1` menjadi rumus seperti `=A10:C12` dan pertahankan pemanggilan `EXPAND` yang sama; array yang dihasilkan akan menyesuaikan ukuran rentang sumber sebelum diperluas. |
| **Jumlah baris atau kolom dinamis** | Ganti angka yang ditulis keras dengan referensi sel, misalnya `=EXPAND(B1, D1, E1)`, di mana `D1` dan `E1` berisi dimensi yang diinginkan. |
| **Menggunakan named ranges** | Definisikan named range di workbook (`workbook.getNames().add("Source", "Sheet1!B1")`) dan referensikan dalam rumus: `=EXPAND(Source,5,3)`. |
| **Array besar** | Untuk array lebih dari 10 000 sel, tingkatkan anggaran memori mesin perhitungan: `workbook.getSettings().setMemorySetting(MemorySetting.MEMORY_PREFERENCE);`. |
| **Kesalahan rumus** | Setelah `calculateFormula()`, periksa `worksheet.getCells().get("A1").getErrorValue()` untuk mendeteksi kesalahan `#VALUE!` atau `#SPILL!` yang dapat muncul karena ruang yang tidak cukup. |

## Tips untuk otomatisasi Excel dengan Java yang andal

* **Validasi versi Excel** – `EXPAND` hanya berfungsi di Excel 365/2021 atau yang lebih baru. Jika pengguna target mungkin memakai versi lama, pertimbangkan fallback ke konstruksi array manual.
* **Lisensi lebih awal** – Terapkan lisensi Aspose.Cells Anda sebelum membuat workbook (`License lic = new License(); lic.setLicense("Aspose.Total.Java.lic");`) untuk menghindari watermark evaluasi.
* **Keamanan thread** – Setiap instance `Workbook` terbatas pada satu thread. Gunakan kembali instance hanya dalam thread tersebut untuk menghindari kondisi balapan.
* **Kinerja** – Saat memproses banyak workbook, gunakan kembali satu `CalculationEngine` (`workbook.getSettings().setCalculateFormulaEngine(CalculationEngineType.JAVA);`) untuk mengurangi overhead.

## Kesimpulan

Anda kini tahu cara **menggunakan fungsi expand di Excel** dari Java menggunakan Aspose.Cells. Tutorial ini memandu Anda melalui pembuatan workbook, penyisipan rumus array‑dinamis `EXPAND`, pemaksaan perhitungan, dan pembacaan nilai yang diperluas. Dengan mengikuti langkah‑langkah ini, Anda dapat menyematkan rumus Excel yang kuat ke dalam alur kerja pelaporan atau pemrosesan data berbasis Java mana pun.

Selanjutnya, jelajahi topik terkait seperti teknik **Excel dynamic array** (`SEQUENCE`, `FILTER`, `SORT`) dan pola **otomatisasi Excel dengan Java** yang lebih mendalam seperti streaming dataset besar atau integrasi dengan Apache POI untuk format legacy. Bereksperimenlah dengan rentang sumber yang berbeda, dimensi variabel, dan penanganan kesalahan untuk menguasai otomatisasi rumus Excel di Java.

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait dan membangun di atas teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah‑demi‑langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Expand Array in Excel with Java – Step‑by‑Step Guide](/cells/english/java/spreadsheet-automation/expand-array-in-excel-with-java-step-by-step-guide/)
- [Dynamic Array Formulas in Java: Create Excel Workbook and Calculate All Formulas](/cells/english/java/calculation-engine/dynamic-array-formulas-in-java-create-excel-workbook-and-cal/)
- [How to Use SEQUENCE in Java Excel Workbook – Step‑by‑Step Guide](/cells/english/java/formulas-functions/how-to-use-sequence-in-java-excel-workbook-step-by-step-guid/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}