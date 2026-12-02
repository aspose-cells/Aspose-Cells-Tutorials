---
category: general
date: 2026-12-02
description: Cara menduplikasi tabel pivot di Excel dengan Aspose.Cells Java. Pelajari
  cara menyalin baris, mempertahankan pivot, dan menyimpan workbook secara efisien.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to duplicate pivot
- how to copy rows
- copy rows excel workbook
- copy rows with pivot
- aspose.cells copy rows
language: id
lastmod: 2026-12-02
og_description: Cara menduplikasi tabel pivot menggunakan Aspose.Cells Java. Ikuti
  panduan langkah demi langkah ini untuk menyalin baris, menjaga pivot tetap utuh,
  dan menyimpan workbook.
og_image_alt: Screenshot showing how to duplicate pivot tables by copying rows in
  an Excel workbook
og_title: Menduplikasi tabel pivot di Excel dengan Aspose.Cells Java
schemas:
- author: Aspose
  dateModified: '2026-12-02'
  description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  headline: How to duplicate pivot tables using Aspose.Cells Java
  type: TechArticle
- description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  name: How to duplicate pivot tables using Aspose.Cells Java
  steps:
  - name: Common variations
    text: '| Variation | Code snippet | When to use | |-----------|--------------|-------------|
      | Copy a different range | `worksheet.getCells().copyRows(5, 10, 50);` | When
      the pivot starts at a later row. | | Preserve original formatting only | `CopyOptions
      options = new CopyOptions(); options.setPasteType('
  - name: 1. Multiple pivot tables on the same sheet
    text: 'If the source range includes more than one pivot, `copyRows` duplicates
      **all** pivots in that range. To copy a single pivot, isolate its range first:'
  - name: 2. Large workbooks
    text: Copying thousands of rows can consume memory. Use `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)`
      to let Aspose.Cells work in a low‑memory mode.
  - name: 3. Preserving formulas that reference the original pivot
    text: 'Formulas that point to the original pivot remain unchanged. If you need
      them to reference the new pivot, adjust the formulas after copying:'
  - name: 4. When the pivot uses an external data source
    text: The duplicated pivot continues to use the same external connection. Ensure
      the connection is still valid, or recreate it using `PivotTable.setDataSource()`.
  - name: 5. Copying rows without a pivot
    text: If the source range does **not** contain a pivot, `copyRows` behaves like
      a normal row copy. This is useful when you want to **copy rows excel workbook**
      for other purposes, such as moving header rows.
  type: HowTo
- questions:
  - answer: Yes. By default Aspose.Cells copies values, formulas, formats, and merged
      cells. Use `CopyOptions` to change this behavior.
    question: Does `copyRows` also copy cell styles?
  - answer: Not directly with `copyRows`. Instead, copy the range to a `Range` object
      and then use `range.copy(anotherWorksheet.getCells())`.
    question: Can I copy rows to a different worksheet?
  - answer: 'The method overwrites existing rows starting at the destination index.
      Clear the target rows first if you need to preserve them. ## Conclusion You
      now know **how to duplicate pivot** tables in an Excel workbook by using Aspose.Cells
      Java’s `copyRows` method {{< /blocks/products/pf/tutorial-page-sect'
    question: What if the destination row already contains data?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
- Pivot tables
title: Cara menduplikasi tabel pivot menggunakan Aspose.Cells Java
url: /id/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara menduplikasi tabel pivot menggunakan Aspose.Cells Java

Jika Anda perlu **cara menduplikasi pivot** tabel dalam sebuah workbook Excel, panduan ini menunjukkan solusi lengkap yang siap dijalankan. Dengan menyalin baris yang berisi pivot asli, Aspose.Cells secara otomatis membuat pivot duplikat di lokasi baru, mempertahankan semua koneksi data dan pemformatan.

Menyalin baris di Excel dapat menjadi rumit ketika melibatkan tabel pivot, tetapi Aspose.Cells menangani logika rentang di baliknya untuk Anda. Pada bagian berikut Anda akan melihat cara **cara menyalin baris**, menjaga pivot tetap utuh, dan menyimpan file yang dimodifikasi—semua dengan kode Java biasa.

## Prasyarat

Sebelum Anda mulai, pastikan Anda memiliki:

- Java 17 (atau lebih baru) terpasang dan dikonfigurasi di IDE Anda.
- Aspose.Cells for Java 23.9 atau lebih baru. Anda dapat mendapatkannya dari [Aspose website](https://purchase.aspose.com/).
- Workbook Excel (`input.xlsx`) yang berisi setidaknya satu tabel pivot pada lembar kerja pertama.
- Pemahaman dasar tentang struktur proyek Java dan manajemen dependensi Maven/Gradle.

## Langkah 1: Muat workbook yang berisi tabel pivot

Operasi pertama adalah membuka workbook sumber. Aspose.Cells membaca file ke dalam objek `Workbook`, memberi Anda akses ke setiap lembar kerja, sel, dan tabel pivot.

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");
```

**Mengapa ini penting:** Memuat file membuat representasi dalam memori, sehingga operasi selanjutnya seperti **menyalin baris dengan pivot** dilakukan tanpa mengubah file asli di disk.

## Langkah 2: Akses lembar kerja tempat pivot berada

Sebagian besar workbook menempatkan pivot pada lembar pertama, tetapi Anda dapat memilih lembar mana saja dengan indeks atau nama. Di sini kami mengambil lembar kerja pertama (`0`‑based index).

```java
        // Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

**Tip:** Jika Anda memiliki beberapa pivot, gunakan `worksheet.getPivotTables().get(index)` untuk menargetkan satu yang spesifik sebelum menyalin baris.

## Langkah 3: Salin baris 0‑20 untuk memulai pada baris 30 (duplikat pivot)

Metode `copyRows` menyalin seluruh blok baris, termasuk tabel pivot yang tertanam. Panggilan di bawah menyalin baris 0‑20 dan menyisipkan duplikat mulai pada baris 30.

```java
        // Copy rows 0‑20 to start at row 30.
        // This range copy also duplicates the pivot table within the new area.
        worksheet.getCells().copyRows(0, 20, 30);
```

**Cara kerjanya:**  
- `firstRow` = 0 – indeks baris pertama yang akan disalin (berbasis nol).  
- `totalRows` = 20 – jumlah baris yang akan disalin.  
- `newRowIndex` = 30 – baris awal tujuan.  

Karena rentang sumber berisi pivot, Aspose.Cells secara otomatis membuat definisi pivot baru di rentang tujuan. Inilah inti dari **cara menduplikasi pivot** tanpa harus membuat ulang cache pivot secara manual.

### Variasi umum

| Variasi | Potongan kode | Kapan digunakan |
|-----------|--------------|-------------|
| Salin rentang yang berbeda | `worksheet.getCells().copyRows(5, 10, 50);` | Ketika pivot dimulai pada baris yang lebih rendah. |
| Hanya pertahankan format asli | `CopyOptions options = new CopyOptions(); options.setPasteType(PasteType.ALL); worksheet.getCells().copyRows(0, 20, 30, options);` | Jika Anda memerlukan kontrol detail atas apa yang disalin. |
| Duplikat beberapa pivot | Loop melalui `worksheet.getPivotTables()` dan panggil `copyRows` untuk setiap rentang pivot. | Workbook dengan beberapa tabel pivot pada lembar yang sama. |

## Langkah 4: Simpan workbook yang dimodifikasi

Setelah operasi penyalinan, tulis kembali workbook ke disk. Anda dapat menimpa file asli atau membuat yang baru.

```java
        // Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Verifikasi hasil:** Buka `output.xlsx` di Excel. Anda akan melihat tabel pivot asli tidak berubah, serta pivot kedua yang mulai pada baris 31 (karena baris berbasis nol, baris 30 adalah baris ke‑31). Semua bidang data, filter, dan item terhitung dipertahankan.

## Contoh lengkap yang dapat dijalankan

Menempatkan semua bagian bersama, berikut program lengkap yang dapat Anda tempel ke dalam kelas Java dan jalankan segera:

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");

        // 2️⃣ Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);

        // 3️⃣ Copy rows 0‑20 to start at row 30.
        //    This duplicates the pivot table together with its data.
        worksheet.getCells().copyRows(0, 20, 30);

        // 4️⃣ Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Output yang diharapkan:**  
- `output.xlsx` berisi pivot asli pada lokasi aslinya.  
- Pivot kedua muncul mulai pada baris 31, meniru tata letak dan sumber data asli.

Anda sekarang dapat menggunakan pivot yang diduplikasi untuk analisis perbandingan, pelaporan periode waktu yang berbeda, atau sekadar sebagai salinan cadangan.

## Kasus tepi dan tips praktik terbaik

### 1. Beberapa tabel pivot pada lembar yang sama
Jika rentang sumber mencakup lebih dari satu pivot, `copyRows` menduplikasi **semua** pivot dalam rentang tersebut. Untuk menyalin satu pivot, isolasi dulu rentangnya:

```java
int pivotStart = worksheet.getPivotTables().get(0).getRow();
int pivotRows = worksheet.getPivotTables().get(0).getRowCount();
worksheet.getCells().copyRows(pivotStart, pivotRows, newRow);
```

### 2. Workbook besar
Menyalin ribuan baris dapat mengonsumsi memori. Gunakan `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` agar Aspose.Cells bekerja dalam mode memori rendah.

### 3. Mempertahankan formula yang merujuk ke pivot asli
Formula yang mengacu pada pivot asli tetap tidak berubah. Jika Anda memerlukan mereka merujuk ke pivot baru, sesuaikan formula setelah penyalinan:

```java
worksheet.getCells().replace("\\$A\\$1", "$A$31", new ReplaceOptions(ReplaceOptions.REGEX));
```

### 4. Ketika pivot menggunakan sumber data eksternal
Pivot yang diduplikasi terus menggunakan koneksi eksternal yang sama. Pastikan koneksi masih valid, atau buat kembali menggunakan `PivotTable.setDataSource()`.

### 5. Menyalin baris tanpa pivot
Jika rentang sumber **tidak** berisi pivot, `copyRows` berperilaku seperti penyalinan baris biasa. Ini berguna ketika Anda ingin **menyalin baris workbook excel** untuk tujuan lain, seperti memindahkan baris header.

## Pertanyaan yang sering diajukan

**Q: Apakah `copyRows` juga menyalin gaya sel?**  
A: Ya. Secara default Aspose.Cells menyalin nilai, formula, format, dan sel yang digabungkan. Gunakan `CopyOptions` untuk mengubah perilaku ini.

**Q: Bisakah saya menyalin baris ke lembar kerja yang berbeda?**  
A: Tidak secara langsung dengan `copyRows`. Sebagai gantinya, salin rentang ke objek `Range` dan kemudian gunakan `range.copy(anotherWorksheet.getCells())`.

**Q: Bagaimana jika baris tujuan sudah berisi data?**  
A: Metode ini menimpa baris yang ada mulai dari indeks tujuan. Bersihkan baris target terlebih dahulu jika Anda perlu mempertahankannya.

## Kesimpulan

Anda kini tahu **cara menduplikasi pivot** tabel dalam workbook Excel dengan menggunakan metode `copyRows` Aspose.Cells Java

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan menjelajahi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Cara menyalin tabel pivot di Java dengan Aspose.Cells – panduan langkah demi langkah](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-table-in-java-with-aspose-cells-step-by-st/)
- [Cara menyalin tabel pivot antara workbook Excel di Java](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/)
- [Cara Membuat Tabel Pivot di Excel Menggunakan Aspose.Cells untuk Java&#58; Panduan Komprehensif](/cells/english/java/data-analysis/create-pivot-tables-excel-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}