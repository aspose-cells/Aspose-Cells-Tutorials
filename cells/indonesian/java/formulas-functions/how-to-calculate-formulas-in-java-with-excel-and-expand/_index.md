---
category: general
date: 2027-01-01
description: Pelajari cara menghitung rumus di Java dengan membuat buku kerja Excel,
  menetapkan rumus di Excel, dan menggunakan fungsi EXPAND untuk array dinamis.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to calculate formulas
- set formula in excel
- add formula to cell
- how to use expand
- create excel workbook java
language: id
lastmod: 2027-01-01
og_description: Bagaimana menghitung rumus di Java? Panduan ini menunjukkan cara membuat
  buku kerja Excel, mengatur rumus di Excel, dan menggunakan fungsi EXPAND untuk array
  dinamis.
og_image_alt: Screenshot showing how to calculate formulas in Java with EXPAND
og_title: Cara menghitung rumus di Java dengan Excel dan EXPAND
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: Learn how to calculate formulas in Java by creating an Excel workbook,
    setting a formula in Excel, and using the EXPAND function for dynamic arrays.
  headline: How to calculate formulas in Java with Excel and EXPAND
  type: TechArticle
- description: Learn how to calculate formulas in Java by creating an Excel workbook,
    setting a formula in Excel, and using the EXPAND function for dynamic arrays.
  name: How to calculate formulas in Java with Excel and EXPAND
  steps:
  - name: Expected output
    text: '``` Expanded values from A1:C5: 42 42 42 42 42 42 42 42 42 42 42 42 42
      42 42 ```'
  - name: Does `EXPAND` work on older Excel versions?
    text: '`EXPAND` is part of the dynamic‑array functions introduced in Office 365.
      If you open the generated file in Excel 2016 or earlier, the cell will display
      `#NAME?`. The calculation in Java still succeeds because Aspose.Cells implements
      the function internally.'
  - name: What if I need a different size?
    text: Change the second and third arguments of `EXPAND`. For example, `=EXPAND(B1,2,4)`
      creates a 2‑row by 4‑column block. The same Java code works; only the formula
      string changes.
  - name: Can I expand a range instead of a single cell?
    text: Yes. Use
  type: HowTo
tags:
- Java
- Excel
- Aspose.Cells
- Formulas
title: Cara menghitung rumus di Java dengan Excel dan EXPAND
url: /id/java/formulas-functions/how-to-calculate-formulas-in-java-with-excel-and-expand/
---

# Cara menghitung rumus di Java dengan Excel dan EXPAND

Jika Anda perlu **cara menghitung rumus** di Java, panduan ini memberi Anda solusi lengkap yang dapat dijalankan. Anda akan membuat sebuah workbook Excel, **menetapkan rumus di Excel**, dan melihat hasil fungsi `EXPAND`—semua tanpa meninggalkan kode Java Anda.

Bekerja dengan Excel dari Java adalah kebutuhan umum untuk pelaporan, validasi data, atau pembuatan spreadsheet otomatis. Pada akhir tutorial ini Anda akan dapat **menambahkan rumus ke sel** A1, membiarkan mesin mengevaluasinya, dan membaca kembali array yang diperluas.

## Prasyarat

- Java 17 atau lebih baru (kode dapat dikompilasi dengan versi sebelumnya, tetapi Java 17 adalah LTS saat ini)
- Maven atau Gradle untuk manajemen dependensi
- Salinan pustaka Aspose.Cells untuk Java (versi percobaan gratis atau berlisensi)
- Familiaritas dasar dengan sintaks Java dan rumus Excel

> **Tips profesional:** Aspose.Cells mendukung mesin perhitungan Excel lengkap, termasuk fungsi dinamis‑array `EXPAND` yang diperkenalkan di Excel 365. Jika Anda menargetkan versi Excel yang lebih lama, pertimbangkan untuk menggunakan fungsi legacy sebagai gantinya.

## Langkah 1: Membuat workbook Excel di Java  

Hal pertama yang harus Anda lakukan untuk **membuat workbook excel java** adalah menginstansiasi kelas `Workbook`. Objek ini mewakili seluruh file .xlsx dalam memori.

```java
import com.aspose.cells.*;

public class ExpandFormulaDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new workbook
        Workbook workbook = new Workbook();

        // The workbook now contains a default worksheet (index 0)
        // Continue with the next steps...
```

Membuat workbook memberi Anda kanvas bersih di mana Anda dapat **menetapkan rumus di excel** pada sel secara programatis.

## Langkah 2: Mengakses lembar kerja pertama  

Sebagian besar contoh bekerja dengan lembar pertama, tetapi Anda dapat mengambil lembar apa pun berdasarkan nama atau indeks.

```java
        // Step 2: Access the first worksheet (index 0)
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

Objek `Worksheet` menyediakan koleksi `Cells`, yang merupakan tempat Anda **menambahkan rumus ke sel**.

## Langkah 3: Mengisi data sumber (opsional)  

`EXPAND` membutuhkan nilai sumber untuk diperluas. Mari letakkan angka sederhana di **B1**.

```java
        // Optional: put a source value in B1
        worksheet.getCells().get("B1").putValue(42);
```

Anda juga dapat mengisi rentang dengan beberapa nilai; `EXPAND` akan menyalin sumber ke seluruh dimensi yang diminta.

## Langkah 4: Menetapkan rumus EXPAND pada sebuah sel  

Sekarang kita **menetapkan rumus di excel** pada sel A1. Rumus tersebut memperluas nilai dari B1 menjadi array berukuran 5 baris x 3 kolom.

```java
        // Step 4: Set a formula that uses the EXPAND function
        // The formula expands the array from cell B1 to a 5‑row by 3‑column range
        worksheet.getCells().get("A1").setFormula("=EXPAND(B1,5,3)");
```

String `=EXPAND(B1,5,3)` mengikuti sintaks Excel secara tepat, sehingga **cara menggunakan expand** hanyalah soal memberikan argumen yang benar.

## Langkah 5: Menghitung ulang workbook  

Excel tidak mengevaluasi rumus secara otomatis ketika Anda bekerja dengan file dalam memori. Anda harus secara eksplisit memicu mesin perhitungan.

```java
        // Step 5: Recalculate the workbook so the formula is evaluated
        workbook.calculateFormula();
```

Setelah pemanggilan ini, nilai-nilai dari rentang yang diperluas disimpan di sel lembar kerja, siap untuk dibaca kembali.

## Langkah 6: Membaca hasil yang diperluas  

Untuk memverifikasi bahwa rumus telah dievaluasi dengan benar, iterasi melalui rentang target dan cetak setiap nilai.

```java
        // Step 6: Read and display the expanded array (A1:C5)
        System.out.println("Expanded values from A1:C5:");
        for (int row = 0; row < 5; row++) {          // 5 rows
            for (int col = 0; col < 3; col++) {      // 3 columns
                Cell cell = worksheet.getCells().get(row, col);
                System.out.print(cell.getStringValue() + "\t");
            }
            System.out.println();
        }

        // Optional: save the workbook to verify in Excel
        workbook.save("ExpandDemo.xlsx");
    }
}
```

### Output yang diharapkan

```
Expanded values from A1:C5:
42	42	42	
42	42	42	
42	42	42	
42	42	42	
42	42	42	
```

Semua 15 sel dalam blok `A1:C5` berisi nilai sumber **42**, mengonfirmasi bahwa fungsi `EXPAND` bekerja sebagaimana dimaksud.

## Mengapa setiap langkah penting

| Langkah | Alasan |
|------|--------|
| **Create workbook** | Menyediakan representasi dalam memori dari file .xlsx; tanpa itu Anda tidak dapat **menambahkan rumus ke sel**. |
| **Access worksheet** | Memungkinkan Anda menargetkan lembar tertentu; lembar default cukup untuk sebagian besar demo. |
| **Populate source data** | `EXPAND` membutuhkan sumber; menggunakan satu sel menjaga contoh tetap fokus pada rumus itu sendiri. |
| **Set formula** | Ini adalah inti dari **cara menghitung rumus** yang melibatkan array dinamis. |
| **Recalculate** | Aspose.Cells tidak menghitung otomatis; memanggil `calculateFormula()` memastikan mesin mengevaluasi setiap rumus, termasuk `EXPAND`. |
| **Read results** | Memverifikasi perhitungan dan mendemonstrasikan cara **menetapkan rumus di excel** dan kemudian mengambil nilai yang dihitung. |

## Pertanyaan umum dan kasus tepi

### Apakah `EXPAND` bekerja pada versi Excel yang lebih lama?

`EXPAND` merupakan bagian dari fungsi dinamis‑array yang diperkenalkan di Office 365. Jika Anda membuka file yang dihasilkan di Excel 2016 atau sebelumnya, sel akan menampilkan `#NAME?`. Perhitungan di Java tetap berhasil karena Aspose.Cells mengimplementasikan fungsi tersebut secara internal.

### Bagaimana jika saya membutuhkan ukuran berbeda?

Ubah argumen kedua dan ketiga dari `EXPAND`. Misalnya, `=EXPAND(B1,2,4)` membuat blok berukuran 2 baris x 4 kolom. Kode Java yang sama tetap berfungsi; hanya string rumus yang berubah.

### Bisakah saya memperluas rentang alih-alih satu sel?

Ya. Gunakan

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Rumus Array Dinamis di Java: Membuat Workbook Excel dan Menghitung Semua Rumus](/cells/english/java/calculation-engine/dynamic-array-formulas-in-java-create-excel-workbook-and-cal/)
- [Cara menggunakan fungsi expand di Excel dengan Java dan Aspose.Cells](/cells/english/java/formulas-functions/how-to-use-expand-function-in-excel-with-java-and-aspose-cel/)
- [Cara Menggunakan WRAPCOLS di Java – Panduan Lengkap Rumus Array Excel](/cells/english/java/integration-interoperability/how-to-use-wrapcols-in-java-complete-guide-to-excel-array-fo/)