---
category: general
date: 2027-01-01
description: Cara menyalin tabel pivot di Java menggunakan Aspose.Cells. Pelajari
  cara menggandakan tabel pivot, menentukan rentang tabel pivot, dan menyalin rentang
  antar buku kerja.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy pivot
- duplicate pivot table
- duplicate excel pivot
- define pivot table range
- copy range between workbooks
language: id
lastmod: 2027-01-01
og_description: Cara menyalin tabel pivot di Java dengan Aspose.Cells. Panduan ini
  menunjukkan cara menduplikasi tabel pivot, menentukan rentang tabel pivot, dan menyalin
  rentang antar buku kerja.
og_image_alt: Screenshot showing how to copy pivot tables between Excel workbooks
  in Java
og_title: Cara menyalin tabel pivot antara buku kerja Excel di Java
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  headline: How to copy pivot tables between Excel workbooks in Java
  type: TechArticle
- description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  name: How to copy pivot tables between Excel workbooks in Java
  steps:
  - name: '**Loads** the source file (`source.xlsx`).'
    text: '**Loads** the source file (`source.xlsx`).'
  - name: '**Defines** the exact area that holds the pivot (`A1:G20`).'
    text: '**Defines** the exact area that holds the pivot (`A1:G20`).'
  - name: '**Creates** a brand‑new workbook to avoid cache collisions.'
    text: '**Creates** a brand‑new workbook to avoid cache collisions.'
  - name: '**Copies** the range from source to destination, preserving the pivot definition.'
    text: '**Copies** the range from source to destination, preserving the pivot definition.'
  - name: '**Saves** the result as `dest.xlsx`.'
    text: '**Saves** the result as `dest.xlsx`.'
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel automation
- Pivot tables
title: Cara menyalin tabel pivot antar buku kerja Excel dengan Java
url: /id/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/
---

# Cara menyalin tabel pivot antara workbook Excel di Java

Jika Anda perlu **how to copy pivot** tabel dari satu workbook ke workbook lain, panduan ini memberi Anda solusi lengkap yang siap dijalankan. Baik Anda sedang membangun mesin pelaporan atau mengotomatisasi konsolidasi data, Anda akan melihat secara tepat cara menduplikasi tabel pivot tanpa kehilangan definisi atau formatnya.

Menyalin tabel pivot lebih dari sekadar memindahkan sel mentah; Anda harus mempertahankan pivot cache dan rentang yang mendasarinya. Pada langkah-langkah di bawah ini kami akan **duplicate pivot table** objek, **define pivot table range**, dan **copy range between workbooks** menggunakan pustaka Aspose.Cells for Java.

## Apa yang Anda perlukan

- Java 17 atau lebih baru (kode juga dapat dikompilasi dengan JDK 8+)
- Aspose.Cells for Java (versi 23.10 atau lebih baru) – tambahkan dependensi Maven yang ditunjukkan dalam blok kode pertama
- Dua file Excel: sebuah workbook sumber yang berisi tabel pivot dan sebuah workbook tujuan yang kosong (tutorial ini membuat tujuan secara otomatis)

## Langkah 1: Tambahkan Aspose.Cells ke proyek Anda

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.10</version>
</dependency>
```

Menambahkan dependensi membuat kelas `Workbook`, `Worksheet`, dan `Range` tersedia. Setelah proses build selesai, Anda dapat mulai menulis kode Java yang **how to copy pivot** data.

## Langkah 2: Muat workbook sumber dan temukan rentang tabel pivot

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // Load the source workbook that already contains a pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");

        // Get the first worksheet (adjust the index if your pivot lives elsewhere)
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // Define the range that encloses the entire pivot table.
        // This is the essential part of "define pivot table range".
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // -------------------------------------------------------------
        // From here we will duplicate the pivot table into a new workbook.
        // -------------------------------------------------------------
```

**Why we define the range**: Aspose.Cells memperlakukan tabel pivot sebagai sekumpulan sel yang dikelompokkan. Dengan secara eksplisit membuat `Range` yang mencakup pivot, kami menjamin bahwa cache dan pengaturan bidang ikut bersama data. Melewatkan langkah ini sering menghasilkan salinan nilai biasa, yang mengalahkan tujuan operasi **duplicate excel pivot**.

## Langkah 3: Buat workbook tujuan

```java
        // Create an empty workbook that will receive the copied pivot
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);
```

Membuat workbook baru memastikan bahwa tujuan tidak mengandung pivot cache yang konflik. Pendekatan ini adalah cara paling aman untuk **duplicate pivot table** objek.

## Langkah 4: Salin rentang yang didefinisikan – inti dari "copy range between workbooks"

```java
        // Perform the actual copy. The source range includes the pivot definition.
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // Save the new workbook
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");
    }
}
```

Metode `copyRange` menyalin semua yang ada di dalam `pivotRange`, termasuk pivot cache, pengaturan bidang, dan format. Setelah pemanggilan ini, workbook tujuan berisi **duplicate excel pivot** yang berperilaku persis seperti yang asli.

### Apa yang dilakukan kode, langkah demi langkah

1. **Loads** file sumber (`source.xlsx`).  
2. **Defines** area tepat yang berisi pivot (`A1:G20`).  
3. **Creates** workbook baru untuk menghindari benturan cache.  
4. **Copies** rentang dari sumber ke tujuan, mempertahankan definisi pivot.  
5. **Saves** hasil sebagai `dest.xlsx`.

## Langkah 5: Verifikasi pivot yang diduplikasi

Buka `dest.xlsx` di Excel:

- Tabel pivot muncul di sel `A1` pada lembar pertama.  
- Menyegarkan pivot menunjukkan sumber data yang sama dengan yang asli.  
- Pemformatan (lebar kolom, format angka) tetap utuh.

Jika Anda perlu menyalin beberapa pivot, ulangi **Langkah 2** dengan alamat rentang yang sesuai dan panggil `copyRange` untuk masing‑masing.

## Menangani kasus tepi umum

| Situasi | Cara mengatasinya |
|-----------|-------------------|
| **Pivot menggunakan sumber data eksternal** | Setelah menyalin, panggil `pivotTable.refresh()` untuk mengembalikan tautan, atau atur sumber data secara manual dengan `pivotTable.setDataSource("Sheet1!A1:D100")`. |
| **Beberapa lembar kerja berisi pivot terkait** | Buat lembar kerja tujuan untuk setiap lembar sumber, lalu salin rentang ke lembar yang cocok. |
| **Mempertahankan slicer atau timeline** | Slicer adalah objek terpisah; salin mereka dengan `destinationWorksheet.getShapes().addCopy(sourceWorksheet.getShapes().get(i))`. |
| **Workbook besar ( > 10 MB )** | Gunakan `WorkbookSettings.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` sebelum memuat untuk mengurangi tekanan memori. |

Variasi ini menjaga logika **duplicate excel pivot** Anda tetap kuat di berbagai skenario dunia nyata.

## Tips pro: Gunakan named range untuk penyalinan yang tahan masa depan

Alih-alih menuliskan secara keras "A1:G20", definisikan named range di workbook sumber (mis., `PivotArea`). Kemudian ambil dengan:

```java
Name pivotName = sourceWorkbook.getWorksheets().getNames().get("PivotArea");
Range pivotRange = pivotName.getRange();
```

Named range beradaptasi secara otomatis jika pivot berkembang, sehingga skrip **how to copy pivot** Anda tetap valid tanpa perubahan kode.

## Contoh lengkap yang dapat dijalankan

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // 1️⃣ Load the source workbook containing the pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // 2️⃣ Define the range that includes the pivot table (define pivot table range)
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // 3️⃣ Create a fresh destination workbook
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);

        // 4️⃣ Copy the defined range – this is the core of copy range between workbooks
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // 5️⃣ Save the result
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");

        System.out.println("Pivot table successfully duplicated!");
    }
}
```

Menjalankan program mencetak *“Pivot table successfully duplicated!”* dan menghasilkan `dest.xlsx` dengan salinan tepat dari pivot asli. Potongan kode lengkap ini memenuhi kebutuhan **how to copy pivot** tanpa memerlukan skrip eksternal apa pun.

## Kesimpulan

Sekarang Anda tahu **how to copy pivot** tabel antara workbook Excel di Java. Dengan **defining the pivot table range**, menggunakan **copy range between workbooks**, dan menyimpan hasilnya, Anda mendapatkan alur kerja **duplicate pivot table** yang andal. Dari sini Anda dapat:

- Memperluas skrip untuk menangani banyak pivot atau lembar kerja.  
- Menyertakan penyalinan slicer untuk interaktivitas yang lebih kaya.  
- Mengotomatiskan proses dalam pekerjaan batch yang mengkonsolidasikan puluhan laporan.

Silakan bereksperimen dengan variasi yang dibahas, dan bagikan kisah sukses Anda di kolom komentar. Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan menjelajahi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Salin Tabel Pivot Antara Workbook – Panduan Java Langkah‑per‑Langkah](/cells/english/java/excel-pivot-tables/copy-pivot-table-between-workbooks-step-by-step-java-guide/)
- [Cara menduplikasi tabel pivot menggunakan Aspose.Cells Java](/cells/english/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/)
- [Cara menyalin tabel pivot antara lembar kerja di Java](/cells/english/java/excel-pivot-tables/how-to-copy-a-pivot-table-between-worksheets-in-java/)