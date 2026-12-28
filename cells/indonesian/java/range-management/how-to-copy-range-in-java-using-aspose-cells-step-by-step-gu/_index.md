---
category: general
date: 2026-12-28
description: Cara menyalin rentang di Java dengan Aspose.Cells. Pelajari cara mengekspor
  sel yang dipilih, menyalin sel Excel, dan menduplikasi data lembar kerja antar buku
  kerja.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy range
- export selected cells
- copy excel cells
- copy range between workbooks
- duplicate worksheet data
language: id
lastmod: 2026-12-28
og_description: Cara menyalin rentang di Java dengan Aspose.Cells. Panduan ini menunjukkan
  cara mengekspor sel yang dipilih, menyalin sel Excel, dan menduplikasi data lembar
  kerja antar buku kerja.
og_image_alt: Screenshot of Java code that copies a range of cells between Excel workbooks
og_title: Cara menyalin rentang di Java – tutorial lengkap Aspose.Cells
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  headline: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  name: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  steps:
  - name: Load the source workbook
    text: '```java import com.aspose.cells.*;'
  - name: Define the range you want to export selected cells
    text: '```java private static Range getSourceRange(Workbook source, String address)
      { // Access the first worksheet (index 0) – adjust if you need a different sheet.
      Worksheet sheet = source.getWorksheets().get(0); // Create a Range object that
      covers the address you specify. return sheet.getCells().create'
  - name: Copy the range to a new workbook
    text: '```java private static Workbook copyRangeToNewWorkbook(Range sourceRange)
      throws Exception { // Create an empty workbook that will receive the copied
      data. Workbook dest = new Workbook(); // Add a new worksheet named "Copy". The
      default sheet can be removed if you prefer. Worksheet destSheet = dest.'
  - name: Save the destination workbook
    text: '```java private static void saveDestination(Workbook dest, String outPath)
      throws Exception { // Saves the workbook in XLSX format. You can change the
      format by using a different extension. dest.save(outPath); } ```'
  - name: Full working example
    text: 'Putting the pieces together yields a concise program that demonstrates
      **copy range between workbooks**:'
  - name: Copying merged cells
    text: Merged cells are part of the range metadata. The `copyRange` call automatically
      reproduces the merge information. If you later need to unmerge them, call `destSheet.getCells().unmerge()`
      on the relevant area.
  - name: Preserving conditional formatting
    text: Conditional formatting rules attached to the source range travel with the
      copy operation. No extra code is required, but be aware that rules referencing
      external ranges may need adjustment after the copy.
  - name: Working with large files
    text: 'When copying ranges from workbooks larger than 100 MB, consider enabling
      **memory‑optimized loading**:'
  - name: Copying between different file formats
    text: Aspose.Cells supports XLS, XLSX, CSV, and ODS. The same code works; just
      change the file extensions in the `save` call. For CSV output, use `dest.save("out.csv",
      SaveFormat.CSV);`.
  type: HowTo
- questions:
  - answer: '`copyRange` works on a single worksheet at a time. To copy across sheets,
      repeat the process for each sheet and adjust the destination address accordingly.'
    question: Can I copy a range that spans multiple worksheets?
  - answer: The `copyRange` method overwrites any existing cells in the target area.
      If you need to preserve existing data, choose a destination address that does
      not intersect with populated cells.
    question: What if the destination workbook already contains data?
  - answer: 'Charts are not copied by `copyRange`. To duplicate charts, you must copy
      the entire worksheet (`sourceWorksheet.copy(destinationWorksheet)`) or recreate
      the chart programmatically. ## Recap You now know **how to copy range** in Java
      with Aspose.Cells, how to **export selected cells**, how to **copy '
    question: Does this approach keep chart objects linked to the copied cells?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
title: Cara menyalin rentang di Java menggunakan Aspose.Cells – panduan langkah demi
  langkah
url: /id/java/range-management/how-to-copy-range-in-java-using-aspose-cells-step-by-step-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara menyalin rentang di Java menggunakan Aspose.Cells – panduan langkah demi langkah

Jika Anda perlu **menyalin rentang** dalam aplikasi Java, tutorial ini menyediakan solusi siap‑jalankan. Anda akan melihat cara mengekspor sel yang dipilih dari satu workbook, menyalin sel Excel ke file lain, dan menjaga formula serta format tetap utuh.

Contoh ini bekerja dengan Aspose.Cells untuk Java 23.12, rilis stabil terbaru. Tidak diperlukan pustaka pihak ketiga tambahan, dan kode dapat dijalankan pada runtime Java 11+ apa pun.

## Prasyarat

Sebelum Anda memulai, pastikan Anda memiliki:

* Java 11 atau yang lebih baru terpasang.
* Maven 3.6+ (atau alat build lain) untuk mengelola dependensi.
* IDE seperti IntelliJ IDEA atau Eclipse – editor apa pun yang dapat mengompilasi kode Java dapat digunakan.

Tambahkan dependensi Aspose.Cells ke `pom.xml` Anda:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.12</version>
    <classifier>jdk17</classifier> <!-- use jdk11 if you run on Java 11 -->
</dependency>
```

> **Tips pro:** Jika Anda lebih suka Gradle, entri yang setara adalah `implementation "com.aspose:aspose-cells:23.12"`.

## Cara menyalin rentang di Java (langkah inti)

Proses ini terdiri dari tiga fase logis:

1. Muat workbook sumber.
2. Tentukan dan salin rentang yang diinginkan.
3. Simpan workbook tujuan.

Setiap fase dibungkus dalam metode masing‑masing sehingga Anda dapat menggunakan kembali logika tersebut dalam proyek yang lebih besar.

### Langkah 1: Muat workbook sumber

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    private static Workbook loadSource(String path) throws Exception {
        // Loads the source Excel file from the given file system location.
        return new Workbook(path);
    }
}
```

*Mengapa ini penting*: Memuat workbook membuat representasi dalam memori dari semua lembar kerja, gaya, dan formula. Aspose.Cells mengurai file sekali saja, sehingga operasi selanjutnya menjadi cepat.

### Langkah 2: Tentukan rentang yang ingin Anda ekspor sel yang dipilih

```java
private static Range getSourceRange(Workbook source, String address) {
    // Access the first worksheet (index 0) – adjust if you need a different sheet.
    Worksheet sheet = source.getWorksheets().get(0);
    // Create a Range object that covers the address you specify.
    return sheet.getCells().createRange(address);
}
```

Anda dapat memberikan alamat gaya A1 apa pun, misalnya `"A1:G20"` atau `"B2:D5"`. Metode ini bekerja untuk **menyalin sel Excel** yang berisi formula, wilayah yang digabung, atau tabel pivot, sambil mempertahankan struktur data yang mendasarinya.

### Langkah 3: Salin rentang ke workbook baru

```java
private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
    // Create an empty workbook that will receive the copied data.
    Workbook dest = new Workbook();
    // Add a new worksheet named "Copy". The default sheet can be removed if you prefer.
    Worksheet destSheet = dest.getWorksheets().add("Copy");
    // Perform the actual copy. The destination address "A1" marks the top‑left corner.
    destSheet.getCells().copyRange(sourceRange, "A1");
    return dest;
}
```

Metode `copyRange` menyalin **data lembar kerja duplikat** termasuk nilai sel, formula, format, dan komentar. Jika rentang sumber berisi tabel pivot, cache pivot juga dipindahkan, memungkinkan workbook tujuan menghitung ulang dengan benar.

### Langkah 4: Simpan workbook tujuan

```java
private static void saveDestination(Workbook dest, String outPath) throws Exception {
    // Saves the workbook in XLSX format. You can change the format by using a different extension.
    dest.save(outPath);
}
```

### Contoh lengkap yang berfungsi

Menggabungkan semua bagian menghasilkan program singkat yang menunjukkan **menyalin rentang antar workbook**:

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    public static void main(String[] args) throws Exception {
        // Adjust these paths to match your environment.
        String sourcePath = "YOUR_DIRECTORY/source.xlsx";
        String destinationPath = "YOUR_DIRECTORY/copied.xlsx";

        // 1. Load the source workbook.
        Workbook sourceWorkbook = loadSource(sourcePath);

        // 2. Define the range you want to copy (including any pivot tables).
        Range sourceRange = getSourceRange(sourceWorkbook, "A1:G20");

        // 3. Copy the range into a new workbook.
        Workbook destinationWorkbook = copyRangeToNewWorkbook(sourceRange);

        // 4. Save the result.
        saveDestination(destinationWorkbook, destinationPath);

        System.out.println("Range copied successfully to " + destinationPath);
    }

    private static Workbook loadSource(String path) throws Exception {
        return new Workbook(path);
    }

    private static Range getSourceRange(Workbook source, String address) {
        Worksheet sheet = source.getWorksheets().get(0);
        return sheet.getCells().createRange(address);
    }

    private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
        Workbook dest = new Workbook();
        Worksheet destSheet = dest.getWorksheets().add("Copy");
        destSheet.getCells().copyRange(sourceRange, "A1");
        return dest;
    }

    private static void saveDestination(Workbook dest, String outPath) throws Exception {
        dest.save(outPath);
    }
}
```

**Output yang diharapkan**

Menjalankan program akan mencetak:

```
Range copied successfully to YOUR_DIRECTORY/copied.xlsx
```

File `copied.xlsx` kini berisi lembar kerja bernama **Copy** dengan data, format, dan formula yang persis sama dengan blok `"A1:G20"` asli dari `source.xlsx`.

## Menangani variasi umum dan kasus tepi

### Menyalin sel yang digabung

Sel yang digabung merupakan bagian dari metadata rentang. Pemanggilan `copyRange` secara otomatis mereproduksi informasi penggabungan. Jika Anda kemudian perlu memisahkannya, panggil `destSheet.getCells().unmerge()` pada area yang relevan.

### Mempertahankan pemformatan bersyarat

Aturan pemformatan bersyarat yang terlampir pada rentang sumber ikut terbawa dalam operasi penyalinan. Tidak diperlukan kode tambahan, namun perlu diingat bahwa aturan yang merujuk ke rentang eksternal mungkin memerlukan penyesuaian setelah penyalinan.

### Bekerja dengan file besar

Saat menyalin rentang dari workbook yang lebih besar dari 100 MB, pertimbangkan mengaktifkan **pemuat yang dioptimalkan memori**:

```java
LoadOptions opts = new LoadOptions(LoadOptions.XLSX);
opts.setMemorySetting(LoadOptions.MemorySetting.MEMORY_PREFERENCE);
Workbook largeWorkbook = new Workbook("bigfile.xlsx", opts);
```

### Menyalin antar format file yang berbeda

Aspose.Cells mendukung XLS, XLSX, CSV, dan ODS. Kode yang sama berfungsi; cukup ubah ekstensi file dalam pemanggilan `save`. Untuk output CSV, gunakan `dest.save("out.csv", SaveFormat.CSV);`.

## Pertanyaan yang sering diajukan

**Q: Bisakah saya menyalin rentang yang melintasi beberapa lembar kerja?**  
A: `copyRange` bekerja pada satu lembar kerja pada satu waktu. Untuk menyalin antar lembar, ulangi proses untuk setiap lembar dan sesuaikan alamat tujuan sesuai kebutuhan.

**Q: Bagaimana jika workbook tujuan sudah berisi data?**  
A: Metode `copyRange` menimpa sel apa pun yang ada di area target. Jika Anda perlu mempertahankan data yang ada, pilih alamat tujuan yang tidak berpotongan dengan sel yang terisi.

**Q: Apakah pendekatan ini mempertahankan objek diagram yang terhubung ke sel yang disalin?**  
A: Diagram tidak disalin oleh `copyRange`. Untuk menduplikasi diagram, Anda harus menyalin seluruh lembar kerja (`sourceWorksheet.copy(destinationWorksheet)`) atau membuat ulang diagram secara programatik.

## Ringkasan

Anda kini tahu **cara menyalin rentang** di Java dengan Aspose.Cells, cara **mengekspor sel yang dipilih**, cara **menyalin sel Excel** sambil mempertahankan formula dan format, serta cara **menduplikasi data lembar kerja** antar workbook. Contoh lengkap yang dapat dijalankan dapat langsung dimasukkan ke proyek Java mana pun.

## Langkah selanjutnya

* Jelajahi **menyalin rentang antar workbook** untuk seluruh lembar menggunakan `sourceWorksheet.copy(destinationWorksheet)`.
* Coba mengekspor rentang yang disalin ke CSV atau PDF dengan `SaveFormat.CSV` atau `SaveFormat.PDF`.
* Integrasikan logika ini ke dalam layanan web yang menerima file Excel yang diunggah dan mengembalikan workbook yang telah difilter.

Silakan bereksperimen dengan alamat rentang yang berbeda, format workbook, dan strategi penanganan error. Jika Anda menemukan skenario yang tidak dibahas di sini, referensi API Aspose.Cells menyediakan panduan terperinci untuk opsi penyalinan lanjutan. Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan menjelajahi pendekatan implementasi alternatif dalam proyek Anda.

- [Cara menyalin sel antar workbook Excel di Java](/cells/english/java/workbook-operations/how-to-copy-cells-between-excel-workbooks-in-java/)
- [Buat lembar kerja baru dan salin rentang Excel dengan Aspose.Cells](/cells/english/java/range-management/create-new-worksheet-and-copy-excel-range-with-aspose-cells/)
- [Cara mengekspor rentang Excel sebagai gambar di Java dengan Aspose.Cells](/cells/english/java/images-shapes/how-to-export-excel-range-as-image-in-java-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}