---
category: general
date: 2026-11-28
description: Cara mengekspor txt dari Excel dengan Aspose.Cells. Pelajari cara mengatur
  digit signifikan, mempertahankan digit signifikan, dan menyimpan workbook sebagai
  txt dalam beberapa langkah.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export txt
- set significant digits
- keep significant digits
- export excel to txt
- save workbook as txt
language: id
lastmod: 2026-11-28
og_description: Cara mengekspor txt dari Excel menggunakan Aspose.Cells. Panduan ini
  menunjukkan cara mengatur digit signifikan, mempertahankan digit signifikan, dan
  menyimpan buku kerja sebagai txt secara efisien.
og_image_alt: Screenshot of Java code that demonstrates how to export txt from Excel
  while preserving significant digits
og_title: Cara mengekspor txt dari Excel dengan Java – panduan langkah demi langkah
  lengkap
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  headline: How to export txt from Excel using Java and Aspose.Cells
  type: TechArticle
- description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  name: How to export txt from Excel using Java and Aspose.Cells
  steps:
  - name: Expected output
    text: 'After execution, open `output/SigDigits.txt`. You should see:'
  - name: Exporting an entire range
    text: If you need to **export excel to txt** for a specific range rather than
      the whole sheet, set the `setRange` property on `TxtSaveOptions`.
  - name: Using a custom delimiter
    text: 'By default Aspose.Cells separates columns with a tab character. To change
      the delimiter (e.g., to a comma), use:'
  - name: Handling empty cells
    text: 'Empty cells are written as empty strings. If you prefer a placeholder such
      as `NULL`, configure:'
  - name: Large workbooks
    text: 'When dealing with worksheets that contain millions of rows, enable streaming
      to reduce memory consumption:'
  type: HowTo
tags:
- Aspose.Cells
- Java
- TXT export
- Excel automation
title: Cara mengekspor txt dari Excel menggunakan Java dan Aspose.Cells
url: /id/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara mengekspor txt dari Excel menggunakan Java dan Aspose.Cells

Jika Anda perlu **how to export txt** dari sebuah workbook Excel, panduan ini menyediakan solusi lengkap. Anda akan melihat cara mengatur digit signifikan, mempertahankan digit signifikan, dan akhirnya menyimpan workbook sebagai txt dengan hanya beberapa baris kode Java.

Mengekspor data ke file teks biasa adalah kebutuhan umum untuk pipeline data, sistem warisan, atau pelaporan sederhana. Contoh di bawah ini menggunakan pustaka Aspose.Cells for Java, yang menawarkan kontrol halus atas proses konversi TXT. Pada akhir tutorial ini Anda akan memiliki program yang dapat dijalankan yang membuat file Excel, memformat nilai numerik dengan jumlah digit signifikan tertentu, dan menulis hasilnya ke file TXT.

## Prasyarat

Sebelum Anda memulai, pastikan Anda memiliki:

* Java Development Kit 17 (atau lebih baru) terpasang.
* Maven atau Gradle untuk mengelola dependensi.
* Lisensi Aspose.Cells for Java yang aktif (versi percobaan gratis dapat digunakan untuk evaluasi).
* Familiaritas dasar dengan sintaks Java dan struktur proyek Maven.

## Langkah 1: Menyiapkan proyek Maven

Buat proyek Maven baru atau tambahkan dependensi Aspose.Cells ke proyek yang sudah ada.

```xml
<!-- pom.xml snippet -->
<dependencies>
    <dependency>
        <groupId>com.aspose</groupId>
        <artifactId>aspose-cells</artifactId>
        <version>24.10</version> <!-- Use the latest stable version -->
    </dependency>
</dependencies>
```

Menambahkan dependensi akan mengunduh pustaka dan jar transitive-nya, sehingga Anda dapat menggunakan API tanpa penanganan JAR manual.

## Langkah 2: Membuat workbook dan menulis nilai numerik kecil

Blok kode pertama membuat objek `Workbook` baru, mengakses lembar kerja default, dan menempatkan angka kecil ke sel **A1**. Nilai ini akan menunjukkan bagaimana opsi **set significant digits** memengaruhi output.

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);
```

Metode `putValue` menyimpan angka double‑precision mentah. Pada titik ini workbook masih hanya berada di memori.

## Langkah 3: Mengonfigurasi opsi penyimpanan TXT untuk mempertahankan digit signifikan

Aspose.Cells menyediakan kelas `TxtSaveOptions`, yang memungkinkan Anda mengontrol bagaimana angka ditulis ke file teks biasa. Metode `setSignificantDigitsCount` memberi tahu exporter untuk **keep significant digits** alih-alih menggunakan format desimal tetap.

```java
        // Configure TXT save options
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        // Retain 5 significant digits when exporting
        txtOptions.setSignificantDigitsCount(5); // keep significant digits
```

Mengatur hitungan menjadi `5` berarti output akan berisi lima digit bukan nol pertama dari nilai asli, terlepas dari besarnya. Ini adalah inti dari kebutuhan **export excel to txt** ketika presisi penting.

## Langkah 4: Menyimpan workbook sebagai txt menggunakan opsi yang dikonfigurasi

Sekarang Anda memanggil metode `save`, dengan memberikan jalur file yang diinginkan dan instance `TxtSaveOptions`. Langkah ini menyelesaikan operasi **save workbook as txt**.

```java
        // Save the workbook as a TXT file
        String outputPath = "output/SigDigits.txt";
        workbook.save(outputPath, txtOptions);
    }
}
```

Menjalankan program menghasilkan file bernama `SigDigits.txt` di folder `output`. File tersebut berisi satu baris:

```
0.00012346
```

Perhatikan bahwa angka tersebut dibulatkan menjadi lima digit signifikan (`12346`), yang sesuai dengan konfigurasi dari **step 3**. Jika Anda mengubah `setSignificantDigitsCount` menjadi `3`, file akan berisi `0.000123`.

## Contoh lengkap yang berfungsi

Berikut adalah file sumber Java lengkap, siap untuk dikompilasi dan dijalankan. Tidak ada kode tambahan yang diperlukan.

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new workbook and access the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Step 2: Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);

        // Step 3: Configure TXT save options to keep a specific number of significant digits
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        txtOptions.setSignificantDigitsCount(5); // retain 5 significant digits

        // Step 4: Save the workbook as a TXT file using the configured options
        workbook.save("output/SigDigits.txt", txtOptions);
    }
}
```

### Output yang diharapkan

Setelah eksekusi, buka `output/SigDigits.txt`. Anda akan melihat:

```
0.00012346
```

File tersebut berisi nilai numerik yang diformat dengan tepat lima digit signifikan, menunjukkan bahwa fitur **set significant digits** berfungsi sebagaimana mestinya.

## Mengapa menggunakan digit signifikan alih-alih desimal tetap?

* **Integritas data** – Beberapa dataset ilmiah atau keuangan memerlukan presisi relatif yang sama di banyak orde besaran. Desimal tetap dapat memotong informasi penting atau menambahkan nol berlebih di akhir.
* **Kompatibilitas** – Sistem warisan yang mengonsumsi teks biasa sering mengharapkan angka dalam notasi ilmiah atau dengan presisi tertentu. Mengontrol digit signifikan memungkinkan Anda memenuhi harapan tersebut tanpa pemrosesan lanjutan.
* **Keterbacaan** – Saat menyajikan data kepada pengguna akhir, digit yang lebih sedikit namun bermakna meningkatkan kejelasan.

## Variasi umum dan kasus tepi

### Mengekspor seluruh rentang

Jika Anda perlu **export excel to txt** untuk rentang tertentu alih-alih seluruh lembar, atur properti `setRange` pada `TxtSaveOptions`.

```java
txtOptions.setRange("A1:B10"); // only export cells A1 through B10
```

### Menggunakan delimiter khusus

Secara default Aspose.Cells memisahkan kolom dengan karakter tab. Untuk mengubah delimiter (mis., menjadi koma), gunakan:

```java
txtOptions.setSeparator(',');
```

### Menangani sel kosong

Sel kosong ditulis sebagai string kosong. Jika Anda lebih suka placeholder seperti `NULL`, konfigurasikan:

```java
txtOptions.setEmptyCellString("NULL");
```

### Workbook besar

Saat menangani lembar kerja yang berisi jutaan baris, aktifkan streaming untuk mengurangi konsumsi memori:

```java
txtOptions.setEnableMemoryOptimization(true);
```

## Tips profesional

* **Gunakan kembali objek `TxtSaveOptions` yang sama** untuk beberapa penyimpanan jika aturan format tetap konstan. Ini menghindari pembuatan objek berulang.
* **Validasi output** dengan membaca file TXT yang dihasilkan kembali ke dalam `BufferedReader` dan memeriksa jumlah digit. Tes otomatis membantu memastikan bahwa pengaturan **keep significant digits** tidak pernah mundur.
* **Penempatan lisensi** – Letakkan file lisensi Aspose.Cells Anda (`Aspose.Total.lic`) di root classpath. Panggil `License license = new License(); license.setLicense("Aspose.Total.lic");` sebelum membuat workbook untuk menghindari watermark evaluasi.

## Kesimpulan

Anda kini tahu **how to export txt** dari workbook Excel menggunakan Java dan Aspose.Cells, cara **set significant digits**, cara **keep significant digits** dalam file yang diekspor, dan cara **save workbook as txt** dengan kontrol penuh atas format output. Pendekatan ini bekerja untuk contoh sel tunggal maupun kumpulan data besar, dan memberi Anda fleksibilitas untuk menyesuaikan proses ekspor ke berbagai sistem hilir.

Selanjutnya, jelajahi topik terkait seperti **export excel to csv**, **convert Excel to JSON with Aspose.Cells**, atau **apply custom number formats before export**. Masing‑masing topik ini dibangun di atas API yang sama dan dapat lebih menyederhanakan alur kerja pertukaran data Anda.

Silakan bereksperimen dengan jumlah digit, delimiter, dan pilihan rentang yang berbeda untuk menyesuaikan dengan kebutuhan tepat proyek Anda. Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang dibangun di atas teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Simpan Excel sebagai txt – Panduan Lengkap C# untuk Mengekspor Angka dengan Digit Signifikan](/cells/english/net/converting-excel-files-to-other-formats/save-excel-as-txt-complete-c-guide-to-export-numbers-with-si/)
- [Cara mengekspor Excel ke TXT dengan digit signifikan terbatas menggunakan Java](/cells/english/java/excel-import-export/how-to-export-excel-to-txt-with-limited-significant-digits-u/)
- [Atur Pemisah Sel Kustom – Ekspor Tabel Excel ke TXT](/cells/english/java/excel-import-export/set-custom-cell-separator-export-excel-table-to-txt/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}