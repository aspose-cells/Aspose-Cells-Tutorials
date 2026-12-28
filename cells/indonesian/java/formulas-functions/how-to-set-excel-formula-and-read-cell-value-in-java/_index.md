---
category: general
date: 2026-12-28
description: Atur rumus Excel di Java dengan Aspose.Cells, baca nilai sel, dan cetak
  output sel Excel. Pelajari cara menulis rumus array dan memperluas contoh Excel
  array.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- set excel formula
- read cell value
- print excel cell
- write array formula
- expand array excel
language: id
lastmod: 2026-12-28
og_description: Mengatur formula Excel di Java, membaca nilai sel, dan mencetak hasil
  sel Excel. Tutorial ini menunjukkan cara menulis formula array dan memperluas array
  Excel dengan Aspose.Cells.
og_image_alt: Screenshot showing set Excel formula result in Java console
og_title: Mengatur rumus Excel di Java – panduan lengkap untuk membaca dan mencetak
  sel
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Set Excel formula in Java with Aspose.Cells, read cell value, and print
    Excel cell output. Learn to write array formula and expand array Excel examples.
  headline: How to set Excel formula and read cell value in Java
  type: TechArticle
- description: Set Excel formula in Java with Aspose.Cells, read cell value, and print
    Excel cell output. Learn to write array formula and expand array Excel examples.
  name: How to set Excel formula and read cell value in Java
  steps:
  - name: Create a workbook.
    text: Create a workbook.
  - name: '**Set Excel formula** (`EXPAND`) in a target cell.'
    text: '**Set Excel formula** (`EXPAND`) in a target cell.'
  - name: Recalculate the worksheet.
    text: Recalculate the worksheet.
  - name: '**Read cell value** and display it.'
    text: '**Read cell value** and display it.'
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel automation
title: Cara mengatur rumus Excel dan membaca nilai sel di Java
url: /id/java/formulas-functions/how-to-set-excel-formula-and-read-cell-value-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara mengatur formula Excel dan membaca nilai sel di Java

Jika Anda perlu **set Excel formula** dari kode Java, panduan ini menunjukkan secara tepat cara melakukannya menggunakan Aspose.Cells. Anda juga akan belajar **read cell value**, **print Excel cell** konten, dan **write array formula** dengan fungsi `EXPAND` – cara umum untuk **expand array Excel** perhitungan.

Pada bagian berikut kami membahas setiap langkah, mulai dari membuat workbook hingga menampilkan hasil akhir, sehingga Anda dapat menyalin‑tempel program lengkap yang dapat dijalankan ke dalam proyek Anda.

## Prasyarat

* Java 17 atau lebih baru (kode ini dapat dikompilasi dengan JDK terbaru apa pun)
* Aspose.Cells untuk Java 23.9 atau lebih baru – unduh dari [Aspose website](https://purchase.aspose.com/).
* Lingkungan pengembangan seperti IntelliJ IDEA, Eclipse, atau VS Code.

Tidak diperlukan pengaturan Maven atau Gradle tambahan untuk tutorial ini; kami akan menggunakan eksekusi `classpath` sederhana.

## Langkah 1: Buat workbook dan akses lembar kerja pertama

Hal pertama yang harus Anda lakukan adalah **set Excel formula** pada workbook baru. Membuat workbook memberi Anda kanvas bersih di mana Anda dapat bereksperimen dengan formula secara aman tanpa memengaruhi file yang ada.

```java
import com.aspose.cells.*;

public class SetExcelFormulaExample {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Create a new workbook (in‑memory) and get the first worksheet
        Workbook workbook = new Workbook();                 // empty workbook
        Worksheet worksheet = workbook.getWorksheets().get(0);
        Cells cells = worksheet.getCells();
```

*Mengapa ini penting*: `Workbook` adalah titik masuk untuk semua operasi Excel. Dengan bekerja pada workbook di memori, Anda menghindari overhead I/O saat menguji formula.

## Langkah 2: Tulis array formula menggunakan fungsi EXPAND

Sekarang kami **write array formula** yang memperluas array statis `{1,2,3}` menjadi rentang 5‑baris, 1‑kolom. Fungsi `EXPAND` merupakan bagian dari mesin dynamic‑array Excel dan sangat cocok untuk menghasilkan data secara programatik.

```java
        // 2️⃣ Set the formula that expands an array and place it in cell A1
        cells.get("A1").setFormula("=EXPAND({1,2,3},5,1)"); // write array formula
```

*Penjelasan*:  
* `EXPAND(array, rows, columns)` memberi tahu Excel untuk mengambil array yang diberikan dan mengisi grid dengan ukuran yang diminta.  
* `{1,2,3}` adalah array literal; `5` baris dan `1` kolom menghasilkan daftar vertikal: 1, 2, 3, 0, 0 (sel kosong ditampilkan sebagai 0 ketika dibaca sebagai string).

## Langkah 3: Hitung ulang worksheet sehingga formula dievaluasi

Aspose.Cells tidak secara otomatis mengevaluasi formula setelah Anda mengaturnya. Anda harus memicu proses perhitungan.

```java
        // 3️⃣ Force calculation so the EXPAND formula is evaluated
        cells.calculate();   // recalculate the worksheet
```

*Mengapa*: Tanpa pemanggilan ini, sel masih akan berisi teks formula, dan operasi **read cell value** selanjutnya akan mengembalikan ekspresi yang belum dievaluasi.

## Langkah 4: Baca nilai sel dan cetak sel Excel

Akhirnya kami **read cell value** dari `A1` dan **print Excel cell** output ke konsol. Ini menunjukkan bahwa formula berhasil dievaluasi.

```java
        // 4️⃣ Retrieve the calculated value from A1 and print it
        String result = cells.get("A1").getStringValue(); // read cell value
        System.out.println("Result in A1: " + result);    // print excel cell
    }
}
```

Saat Anda menjalankan program, Anda akan melihat:

```
Result in A1: 1
```

Hanya elemen pertama dari array yang diperluas muncul di `A1`; baris sisanya (`A2`‑`A5`) menyimpan nilai lainnya. Anda dapat memverifikasinya dengan mengambil `A2`‑`A5` dengan cara serupa.

## Kode sumber lengkap (siap disalin)

```java
import com.aspose.cells.*;

public class SetExcelFormulaExample {
    public static void main(String[] args) throws Exception {
        // Step 1 – create workbook and worksheet
        Workbook workbook = new Workbook();
        Worksheet worksheet = workbook.getWorksheets().get(0);
        Cells cells = worksheet.getCells();

        // Step 2 – write array formula that expands {1,2,3} to 5 rows, 1 column
        cells.get("A1").setFormula("=EXPAND({1,2,3},5,1)");

        // Step 3 – calculate the worksheet so the formula takes effect
        cells.calculate();

        // Step 4 – read the evaluated value and print it
        String result = cells.get("A1").getStringValue(); // read cell value
        System.out.println("Result in A1: " + result);    // print excel cell
    }
}
```

### Output yang diharapkan

```
Result in A1: 1
```

Jika Anda menanyakan `A2` hingga `A5`, Anda akan menerima `2`, `3`, `0`, dan `0` masing‑masing.

## Kesalahan umum dan tips praktik terbaik

| Issue | Why it happens | Fix |
|-------|----------------|-----|
| **Formula tidak dievaluasi** | Lupa memanggil `cells.calculate()` membuat sel berisi string formula mentah. | Selalu panggil `calculate()` setelah mengatur formula. |
| **Dimensi array tidak tepat** | Memberikan jumlah baris yang lebih kecil daripada array sumber memotong data. | Pastikan argumen `rows` ≥ jumlah elemen dalam array sumber. |
| **Membaca tipe data yang salah** | Menggunakan `getDoubleValue()` pada sel yang hanya berisi teks menyebabkan pengecualian. | Gunakan `getStringValue()` untuk pembacaan umum, atau `getDoubleValue()` hanya bila Anda tahu sel berisi hasil numerik. |
| **JAR Aspose.Cells tidak ditemukan** | Program tidak akan terkompilasi jika pustaka tidak ada di classpath. | Tambahkan `aspose-cells-23.9.jar` ke path build proyek Anda atau dependensi Maven/Gradle. |

## Memperluas contoh

Anda dapat dengan mudah menyesuaikan pola ini untuk skenario lain:

* **Write a multi‑cell array formula** – atur formula pada sel kiri‑atas dari sebuah rentang dan biarkan `EXPAND` mengisi sisanya.
* **Read the entire expanded range** – lakukan loop pada `cells.getRows().get(i).get("A"+i)` untuk mengumpulkan semua nilai.
* **Export to an actual .xlsx file** – setelah perhitungan, panggil `workbook.save("output.xlsx");` untuk menyimpan hasil.

Ekstensi ini memungkinkan Anda membangun pipeline otomatisasi Excel yang lengkap sambil mempertahankan langkah‑langkah inti—**set Excel formula**, **read cell value**, **print Excel cell**—tetap sama.

## Kesimpulan

Anda kini memiliki solusi lengkap end‑to‑end untuk cara **set Excel formula** dari Java, **write array formula** dengan `EXPAND`, **read cell value**, dan **print Excel cell** output menggunakan Aspose.Cells. Contoh ini menunjukkan alur kerja penting:

1. Buat workbook.  
2. **Set Excel formula** (`EXPAND`) di sel target.  
3. Hitung ulang worksheet.  
4. **Read cell value** dan tampilkan.

Dari sini Anda dapat menjelajahi fungsi yang lebih maju, set data yang lebih besar, atau mengintegrasikan logika ke dalam layanan web, pekerjaan batch, atau alat desktop. Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang terkait erat yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Baca File Excel Java – Kuasai Manipulasi Sel Workbook dengan Aspose.Cells](/cells/english/java/cell-operations/aspose-cells-java-workbook-cell-manipulation/)
- [Urutkan Nilai Unik Excel – Panduan Java Lengkap untuk Mengatur Array Formulas](/cells/english/java/formulas-functions/sort-unique-values-excel-complete-java-guide-to-set-array-fo/)
- [Menguasai Aspose.Cells Java: Cara menghentikan perhitungan formula di Excel](/cells/english/java/calculation-engine/master-aspose-cells-java-interrupt-formula-calculation-workbook/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}