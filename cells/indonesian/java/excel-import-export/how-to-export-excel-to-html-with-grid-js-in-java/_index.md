---
category: general
date: 2026-12-20
description: Ekspor Excel ke HTML menggunakan Java dan Grid.js untuk halaman web interaktif.
  Ikuti panduan langkah demi langkah ini dengan kode lengkap dan penjelasan.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to html
- Grid.js rendering
- collaborative mode
- Aspose.Cells
- interactive HTML table
language: id
lastmod: 2026-12-20
og_description: Export Excel to HTML using Java and Grid.js. Learn how to create an
  interactive HTML table with collaborative mode in just a few steps.
og_image_alt: Screenshot of an Excel file rendered as an interactive Grid.js HTML
  table
og_title: Export Excel to HTML with Grid.js in Java – complete guide
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Export Excel to HTML using Java and Grid.js for an interactive web
    page. Follow this step‑by‑step guide with complete code and explanations.
  headline: How to export Excel to HTML with Grid.js in Java
  type: TechArticle
- description: Export Excel to HTML using Java and Grid.js for an interactive web
    page. Follow this step‑by‑step guide with complete code and explanations.
  name: How to export Excel to HTML with Grid.js in Java
  steps:
  - name: Open a terminal and navigate to the project root.
    text: Open a terminal and navigate to the project root.
  - name: Execute `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"`.
    text: Execute `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"`.
  - name: After the console prints “Export complete…”, open `gridjs.html` in a browser.
    text: After the console prints “Export complete…”, open `gridjs.html` in a browser.
  - name: '**Memory consumption** – Aspose.Cells streams data, but enabling `setPageSize`
      reduces the amount of HTML generated at once.'
    text: '**Memory consumption** – Aspose.Cells streams data, but enabling `setPageSize`
      reduces the amount of HTML generated at once.'
  - name: '**Formula evaluation** – By default, formulas are calculated before export.
      If you want the raw formula text, call `workbook.calculateFormula()` **after**
      loading, then set `renderOptions.setShowFormulas(true)`.'
    text: '**Formula evaluation** – By default, formulas are calculated before export.
      If you want the raw formula text, call `workbook.calculateFormula()` **after**
      loading, then set `renderOptions.setShowFormulas(true)`.'
  - name: '**Images and charts** – Grid.js does not render embedded images or charts.
      If you need them, export the workbook to a static HTML page (`HtmlSaveOptions`)
      as a fallback.'
    text: '**Images and charts** – Grid.js does not render embedded images or charts.
      If you need them, export the workbook to a static HTML page (`HtmlSaveOptions`)
      as a fallback.'
  type: HowTo
tags:
- excel
- html
- java
- gridjs
- file conversion
title: Cara mengekspor Excel ke HTML dengan Grid.js di Java
url: /id/java/excel-import-export/how-to-export-excel-to-html-with-grid-js-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara mengekspor Excel ke HTML dengan Grid.js di Java

Jika Anda perlu **mengekspor Excel ke HTML** untuk tampilan web‑ready yang interaktif, panduan ini menunjukkan secara tepat cara melakukannya dengan Java. Dengan menggunakan pustaka Aspose.Cells bersama opsi rendering Grid.js, Anda dapat mengubah workbook `.xlsx` standar menjadi halaman HTML yang sepenuhnya fungsional yang mendukung penyortiran, paging, dan pengeditan kolaboratif.

Mengekspor Excel ke HTML adalah kebutuhan umum ketika Anda ingin berbagi laporan, dasbor, atau tabel data tanpa memaksa pengguna menginstal Microsoft Excel. Solusi di bawah ini bekerja langsung, hanya memerlukan satu dependensi Maven, dan menghasilkan file HTML yang dapat ditempatkan di server web mana pun.

Dalam tutorial ini Anda akan belajar:

* Cara memuat workbook Excel dari disk.
* Cara mengonfigurasi **rendering Grid.js** dan mengaktifkan **mode kolaboratif**.
* Cara menyimpan workbook sebagai **tabel HTML interaktif**.
* Tips untuk menyesuaikan output dan menangani workbook besar.

## Prasyarat

Sebelum memulai, pastikan Anda memiliki:

* JDK 17 atau yang lebih baru terpasang.
* Maven 3.6+ untuk manajemen dependensi.
* Pemahaman dasar tentang pemrograman Java.
* File Excel (`Data.xlsx`) yang ingin Anda konversi.

> **Pro tip:** Pustaka Aspose.Cells untuk Java bersifat komersial, tetapi menyediakan mode evaluasi gratis yang menambahkan watermark pada HTML yang dihasilkan. Untuk penggunaan produksi, dapatkan lisensi untuk menghapus watermark.

## Langkah 1: Tambahkan dependensi Aspose.Cells

Tambahkan entri berikut ke `pom.xml` Anda. Ini akan membawa **API Aspose.Cells**, yang mencakup kelas `GridJsRenderOptions` yang digunakan untuk **rendering Grid.js**.

```xml
<dependencies>
    <!-- Aspose.Cells for Java -->
    <dependency>
        <groupId>com.aspose</groupId>
        <artifactId>aspose-cells</artifactId>
        <version>24.10</version>
        <classifier>jdk17</classifier>
    </dependency>
</dependencies>
```

> **Mengapa langkah ini penting:** Tanpa pustaka tersebut Anda tidak dapat mengakses kelas `Workbook` atau opsi rendering yang memungkinkan output **tabel HTML interaktif**.

## Langkah 2: Buat kelas Java untuk melakukan konversi

Berikut adalah program Java lengkap yang dapat dijalankan bernama `ExcelToHtmlExporter`. Program ini mendemonstrasikan proses tiga langkah untuk **mengekspor Excel ke HTML** menggunakan Grid.js.

```java
package com.example.excelhtml;

import com.aspose.cells.*;

import java.io.IOException;

/**
 * Demonstrates how to export Excel to HTML with Grid.js rendering and collaborative mode.
 */
public class ExcelToHtmlExporter {

    /**
     * Main entry point.
     *
     * @param args command‑line arguments (not used)
     * @throws IOException if the output file cannot be written
     */
    public static void main(String[] args) throws IOException {
        // --------------------------------------------------------------------
        // Step 1: Load the workbook from a file
        // --------------------------------------------------------------------
        // Replace YOUR_DIRECTORY with the absolute or relative path where Data.xlsx resides.
        String inputPath = "YOUR_DIRECTORY/Data.xlsx";
        Workbook workbook = new Workbook(inputPath);
        System.out.println("Workbook loaded successfully.");

        // --------------------------------------------------------------------
        // Step 2: Configure Grid.js rendering options
        // --------------------------------------------------------------------
        GridJsRenderOptions renderOptions = new GridJsRenderOptions();

        // Enable collaborative mode so multiple users can edit the table simultaneously.
        renderOptions.setCollaborativeMode(true);

        // Optional: customize the theme (default is "light")
        // renderOptions.setTheme(GridJsRenderOptions.Theme.DARK);

        // Optional: limit the number of rows per page for better performance on large files.
        // renderOptions.setPageSize(500);

        System.out.println("Render options configured (collaborative mode enabled).");

        // --------------------------------------------------------------------
        // Step 3: Save the workbook as an interactive Grid.js HTML page
        // --------------------------------------------------------------------
        // The output HTML will include all necessary CSS/JS to render the table in a browser.
        String outputPath = "YOUR_DIRECTORY/gridjs.html";
        workbook.save(outputPath, renderOptions);
        System.out.println("Export complete. HTML saved to: " + outputPath);
    }
}
```

### Penjelasan kode

| Bagian | Apa yang dilakukan | Mengapa penting |
|--------|-------------------|-----------------|
| **Muat workbook** | `new Workbook(inputPath)` membaca file `.xlsx` ke memori. | Ini adalah langkah pertama dalam setiap konversi **Excel ke HTML**; pustaka mem-parsing formula, gaya, dan data. |
| **Konfigurasi rendering Grid.js** | `GridJsRenderOptions` memberi tahu Aspose.Cells untuk menghasilkan markup yang kompatibel dengan **Grid.js**. Mengaktifkan `setCollaborativeMode(true)` menambahkan skrip kolaborasi waktu‑nyata. | Tanpa opsi ini Anda hanya akan mendapatkan tabel HTML statis. Mode kolaboratif mengubah halaman menjadi permukaan pengeditan langsung, yang berguna untuk dasbor yang dibagikan antar tim. |
| **Simpan sebagai HTML** | `workbook.save(outputPath, renderOptions)` menulis halaman interaktif. | Panggilan tunggal ini menggantikan puluhan baris pembuatan HTML manual dan menjamin output mencerminkan tata letak Excel asli. |

## Langkah 3: Jalankan program dan verifikasi hasilnya

1. Buka terminal dan arahkan ke root proyek.
2. Jalankan `mvn compile exec:java -Dexec.mainClass="com.example.excelhtml.ExcelToHtmlExporter"`.
3. Setelah konsol menampilkan “Export complete…”, buka `gridjs.html` di peramban.

Anda seharusnya melihat tabel interaktif yang:

* Mengizinkan penyortiran kolom dengan mengklik header.
* Mendukung pagination jika Anda mengaktifkan `setPageSize`.
* Memungkinkan banyak pengguna mengedit sel secara bersamaan ketika halaman disajikan dari server web (mode kolaboratif).

**Screenshot output yang diharapkan** (hanya ilustrasi):

![Interactive Grid.js table generated from Excel](/images/gridjs-screenshot.png){alt="Interactive Grid.js table generated from Excel"}

*Jika screenshot tidak muncul, cukup buka file HTML yang dihasilkan untuk melihat tabel secara langsung.*

## Menyesuaikan output HTML

Meskipun pengaturan default sudah menghasilkan tabel yang bersih dan responsif, Anda mungkin ingin menyesuaikan tampilan atau perilaku:

| Penyesuaian | Potongan kode | Efek |
|-------------|---------------|------|
| Ubah tema ke gelap | `renderOptions.setTheme(GridJsRenderOptions.Theme.DARK);` | Menerapkan skema warna gelap yang cocok untuk situs mode malam. |
| Tambahkan CSS khusus | `renderOptions.setCustomCss(".gridjs-table {font-size:14px;}");` | Memungkinkan Anda menyempurnakan font, border, atau spasi. |
| Batasi kolom | `renderOptions.setColumns(new int[]{0, 2, 4});` | Mengekspor hanya kolom pertama, ketiga, dan kelima, berguna untuk privasi. |
| Aktifkan pagination sisi server | `renderOptions.setServerSidePaging(true);` | Menyerahkan paging ke backend untuk dataset yang sangat besar. |

> **Mengapa opsi ini berguna:** Proyek dunia nyata sering perlu menyelaraskan tampilan tabel dengan kerangka UI yang ada (misalnya Bootstrap) atau membatasi eksposur data demi keamanan. **API rendering Grid.js** memberi Anda kontrol tersebut tanpa JavaScript tambahan.

## Menangani workbook besar dan kasus tepi

Saat mengonversi workbook dengan ribuan baris, pertimbangkan hal berikut:

1. **Konsumsi memori** – Aspose.Cells melakukan streaming data, tetapi mengaktifkan `setPageSize` mengurangi jumlah HTML yang dihasilkan sekaligus.
2. **Evaluasi formula** – Secara default, formula dihitung sebelum diekspor. Jika Anda menginginkan teks formula mentah, panggil `workbook.calculateFormula()` **setelah** memuat, lalu set `renderOptions.setShowFormulas(true)`.
3. **Gambar dan diagram** – Grid.js tidak merender gambar atau diagram yang disematkan. Jika Anda memerlukannya, ekspor workbook ke halaman HTML statis (`HtmlSaveOptions`) sebagai alternatif.

## Rekap kode sumber lengkap

Untuk salin‑tempel cepat, berikut seluruh program lagi tanpa komentar:

```java
package com.example.excelhtml;

import com.aspose.cells.*;

import java.io.IOException;

public class ExcelToHtmlExporter {
    public static void main(String[] args) throws IOException {
        String inputPath = "YOUR_DIRECTORY/Data.xlsx";
        Workbook workbook = new Workbook(inputPath);

        GridJsRenderOptions renderOptions = new GridJsRenderOptions();
        renderOptions.setCollaborativeMode(true);

        String outputPath = "YOUR_DIRECTORY/gridjs.html";
        workbook.save(outputPath, renderOptions);
    }
}
```

Simpan sebagai `ExcelToHtmlExporter.java`, sesuaikan placeholder `YOUR_DIRECTORY`, dan jalankan perintah Maven yang ditunjukkan sebelumnya.

## Kesimpulan

Anda kini tahu cara **mengekspor Excel ke HTML** menggunakan Java, Aspose.Cells, dan **rendering Grid.js** dengan **mode kolaboratif** diaktifkan. Prosesnya cukup memuat workbook, mengonfigurasi opsi rendering, dan menyimpan hasilnya sebagai halaman HTML interaktif. Dari sini Anda dapat menjelajahi penyesuaian lebih lanjut—seperti tema gelap, pagination sisi server, atau ekspor kolom selektif—untuk memenuhi kebutuhan proyek secara tepat.

**Langkah selanjutnya** yang dapat Anda coba:

* Integrasikan HTML yang dihasilkan ke dalam aplikasi Spring Boot.
* Gunakan kelas `HtmlSaveOptions` untuk ekspor statis yang mencakup gambar dan diagram.
* Gabungkan **tabel HTML interaktif** dengan backend WebSocket untuk menyimpan perubahan kembali ke file Excel asli.

Selamat coding, dan nikmati mengubah spreadsheet menjadi pengalaman web‑ready yang kolaboratif!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap dengan penjelasan langkah‑demi‑langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Export Excel to HTML Preserving Border Styles Using Aspose.Cells for Java](/cells/english/java/workbook-operations/aspose-cells-java-export-excel-html-border-styles/)
- [Export Excel to HTML using IStreamProvider & Aspose.Cells for Java: A Comprehensive Guide](/cells/english/java/workbook-operations/export-excel-html-streamprovider-aspose-cells-java/)
- [How to Export Excel Data to HTML5 Using Aspose.Cells Java](/cells/english/java/import-export/aspose-cells-java-export-excel-html5/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}