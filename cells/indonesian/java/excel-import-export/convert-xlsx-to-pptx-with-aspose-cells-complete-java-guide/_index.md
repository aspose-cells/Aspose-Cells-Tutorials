---
category: general
date: 2026-11-28
description: Konversi xlsx ke pptx menggunakan Aspose.Cells di Java. Pelajari cara
  menyimpan Excel sebagai PowerPoint, mengekspor diagram ke PowerPoint, dan menjaga
  diagram tetap dapat diedit.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert xlsx to pptx
- save excel as powerpoint
- export chart to powerpoint
- how to export excel to pptx
- save workbook as pptx
language: id
lastmod: 2026-11-28
og_description: Konversi xlsx ke pptx menggunakan Aspose.Cells. Panduan ini menunjukkan
  cara menyimpan Excel sebagai PowerPoint, mengekspor diagram ke PowerPoint, dan menjaga
  diagram tetap dapat diedit.
og_image_alt: Diagram illustrating the convert xlsx to pptx workflow in a Java IDE
og_title: Konversi xlsx ke pptx dengan Aspose.Cells – tutorial Java langkah demi langkah
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Convert xlsx to pptx using Aspose.Cells in Java. Learn how to save
    Excel as PowerPoint, export chart to PowerPoint, and keep charts editable.
  headline: Convert xlsx to pptx with Aspose.Cells – complete Java guide
  type: TechArticle
- description: Convert xlsx to pptx using Aspose.Cells in Java. Learn how to save
    Excel as PowerPoint, export chart to PowerPoint, and keep charts editable.
  name: Convert xlsx to pptx with Aspose.Cells – complete Java guide
  steps:
  - name: Maven
    text: '```xml <dependency> <groupId>com.aspose</groupId> <artifactId>aspose-cells</artifactId>
      <version>24.9</version> <!-- Use the latest stable version --> </dependency>
      ```'
  - name: Gradle
    text: '```groovy implementation ''com.aspose:aspose-cells:24.9'' ```'
  - name: Can I convert a workbook with multiple worksheets?
    text: Yes. Each worksheet becomes a separate slide. If a sheet has no chart, Aspose.Cells
      adds a blank slide, which you can later delete manually or programmatically.
  - name: What about password‑protected workbooks?
    text: 'Load the workbook with a password:'
  - name: Do I need a license for large files?
    text: The evaluation version works for files up to 5 MB. For production workloads,
      obtain a commercial license to remove size limits and watermarks.
  - name: How to keep original column widths in PowerPoint?
    text: Use `PptxSaveOptions.setPreserveColumnWidths(true)`. This ensures that any
      data tables embedded in the slide keep the same visual layout as in Excel.
  type: HowTo
tags:
- Aspose.Cells
- Java
- Excel‑to‑PowerPoint
- chart export
title: Konversi xlsx ke pptx dengan Aspose.Cells – panduan lengkap Java
url: /id/java/excel-import-export/convert-xlsx-to-pptx-with-aspose-cells-complete-java-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Mengonversi xlsx ke pptx dengan Aspose.Cells – panduan lengkap Java

Jika Anda perlu **convert xlsx to pptx** sambil mempertahankan diagram yang dapat diedit, tutorial ini menunjukkan cara tepatnya. Menggunakan Aspose.Cells untuk Java Anda dapat **save Excel as PowerPoint** dalam satu baris kode, membuat diagram dan objek OLE yang disematkan dapat diedit sepenuhnya di PowerPoint.

Kami akan membahas seluruh proses—dari menambahkan pustaka ke proyek Anda, memuat workbook, hingga mengekspornya sebagai file PPTX. Pada akhir tutorial Anda akan dapat **export chart to PowerPoint** dan mempertahankan interaktivitas asli.

## Apa yang Anda butuhkan

- Java 17 atau lebih baru (kode juga berfungsi dengan Java 8+)
- Maven atau Gradle untuk manajemen dependensi (opsional tetapi disarankan)
- File Excel (`.xlsx`) yang berisi setidaknya satu diagram atau objek OLE
- Lisensi Aspose.Cells untuk Java (evaluasi gratis dapat digunakan untuk pengujian)

> **Pro tip:** Jika Anda berencana menjalankan ini di server CI, simpan file lisensi di lokasi yang aman dan muat secara programatis untuk menghindari watermark evaluasi.

## Langkah 1: Tambahkan Aspose.Cells ke proyek Anda

### Maven

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest stable version -->
</dependency>
```

### Gradle

```groovy
implementation 'com.aspose:aspose-cells:24.9'
```

Menambahkan dependensi membuat kelas `Workbook` dan `SaveFormat` tersedia, yang penting untuk operasi **convert xlsx to pptx**.

## Langkah 2: Muat workbook Excel yang berisi diagram

```java
import com.aspose.cells.*;

public class EditableChartToPptx {
    public static void main(String[] args) throws Exception {
        // Load the .xlsx file that holds the chart and any embedded OLE objects
        Workbook workbook = new Workbook("YOUR_DIRECTORY/ChartWithOle.xlsx");
```

*Mengapa ini penting:*  
Objek `Workbook` mewakili seluruh file Excel dalam memori. Ketika file tersebut menyertakan diagram, Aspose.Cells memperlakukan diagram sebagai objek gambar native, yang kemudian dapat dipetakan ke bentuk slide PowerPoint.

## Langkah 3: (Opsional) Konfigurasikan opsi penyimpanan

Untuk kebanyakan skenario Anda tidak memerlukan opsi khusus—Aspose.Cells secara otomatis menjaga diagram tetap dapat diedit. Jika Anda ingin mengontrol kualitas gambar atau ukuran slide, Anda dapat menggunakan `PptxSaveOptions`:

```java
        // Optional: fine‑tune the PPTX output
        PptxSaveOptions options = new PptxSaveOptions();
        options.setSlideSize(PptxSaveOptions.SlideSize.A4); // example: set slide size to A4
        // No need to set anything else for editability
```

Meninggalkan opsi tersebut bekerja dengan sempurna untuk konversi **save workbook as pptx** yang sederhana.

## Langkah 4: Simpan workbook sebagai file PPTX

```java
        // Save the workbook as PowerPoint; charts and OLE objects stay editable
        workbook.save("YOUR_DIRECTORY/ChartEditable.pptx", SaveFormat.PPTX);
    }
}
```

*Penjelasan:*  
`SaveFormat.PPTX` memberi tahu Aspose.Cells untuk menghasilkan presentasi PowerPoint. Secara internal pustaka mengonversi setiap lembar kerja Excel menjadi slide dan memetakan diagram ke objek diagram PowerPoint, mempertahankan kemampuan mengeditnya. Ini adalah inti dari **how to export excel to pptx**.

## Langkah 5: Verifikasi hasil

1. Buka `ChartEditable.pptx` di Microsoft PowerPoint.  
2. Klik diagram – Anda akan melihat UI pengeditan diagram PowerPoint native (seri data, sumbu, dll.).  
3. Jika workbook berisi objek OLE yang disematkan (mis., file Excel lain), klik dua kali; PowerPoint akan meluncurkan editor yang disematkan.

Jika diagram muncul sebagai gambar statis, periksa kembali bahwa Anda menggunakan versi Aspose.Cells terbaru dan bahwa file Excel sumber benar‑benar berisi objek diagram, bukan gambar.

## Pertanyaan umum dan kasus tepi

### Bisakah saya mengonversi workbook dengan beberapa lembar kerja?

Ya. Setiap lembar kerja menjadi slide terpisah. Jika sebuah lembar tidak memiliki diagram, Aspose.Cells menambahkan slide kosong, yang kemudian dapat Anda hapus secara manual atau programatis.

### Bagaimana dengan workbook yang dilindungi password?

Muat workbook dengan password:

```java
LoadOptions loadOptions = new LoadOptions(LoadFormat.XLSX);
loadOptions.setPassword("mySecret");
Workbook protectedWb = new Workbook("Protected.xlsx", loadOptions);
```

Selanjutnya simpan sebagai PPTX seperti yang ditunjukkan sebelumnya. Password **tidak** memengaruhi kemampuan mengedit diagram dalam file PowerPoint yang dihasilkan.

### Apakah saya memerlukan lisensi untuk file besar?

Versi evaluasi berfungsi untuk file hingga 5 MB. Untuk beban kerja produksi, dapatkan lisensi komersial untuk menghapus batas ukuran dan watermark.

### Bagaimana cara mempertahankan lebar kolom asli di PowerPoint?

Gunakan `PptxSaveOptions.setPreserveColumnWidths(true)`. Ini memastikan bahwa tabel data apa pun yang disematkan dalam slide mempertahankan tata letak visual yang sama seperti di Excel.

## Contoh lengkap yang berfungsi

```java
import com.aspose.cells.*;

public class EditableChartToPptx {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook that contains the chart and any OLE objects
        Workbook workbook = new Workbook("YOUR_DIRECTORY/ChartWithOle.xlsx");

        // 2️⃣ (Optional) Set PPTX-specific options – not required for editability
        PptxSaveOptions options = new PptxSaveOptions();
        options.setPreserveColumnWidths(true); // keep table layout if needed

        // 3️⃣ Save the workbook as a PowerPoint presentation
        workbook.save("YOUR_DIRECTORY/ChartEditable.pptx", SaveFormat.PPTX);
        // The resulting PPTX keeps the chart fully editable
    }
}
```

**Output yang diharapkan:** Sebuah file bernama `ChartEditable.pptx` muncul di `YOUR_DIRECTORY`. Membukanya di PowerPoint menampilkan setiap lembar kerja sebagai slide, dengan setiap diagram ditampilkan sebagai objek diagram PowerPoint yang dapat diedit.

## Kesimpulan

Anda sekarang tahu cara **convert xlsx to pptx** menggunakan Aspose.Cells untuk Java, menjaga diagram dan objek OLE dapat diedit sepenuhnya. Pendekatan ini adalah cara paling dapat diandalkan untuk **save Excel as PowerPoint**, dan juga menjawab pertanyaan umum **how to export excel to pptx**.

Selanjutnya, jelajahi topik terkait seperti **export chart to PowerPoint** dengan tema khusus, atau otomatisasi konversi massal banyak workbook menggunakan pola yang sama. Bereksperimenlah dengan `PptxSaveOptions` untuk menyetel ukuran slide, kualitas gambar, dan tata letak, dan Anda akan memiliki pipeline siap produksi untuk transformasi Excel‑ke‑PowerPoint.

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Cara Menyimpan PPTX dari Excel – Panduan Lengkap untuk Mengekspor Lembar Excel ke PowerPoint](/cells/english/java/integration-interoperability/how-to-save-pptx-from-excel-complete-guide-to-export-excel-s/)
- [Cara mengonversi Excel ke PowerPoint dengan Aspose.Cells untuk Java](/cells/english/java/integration-interoperability/how-to-convert-excel-to-powerpoint-with-aspose-cells-for-jav/)
- [Cara mengekspor lembar Excel ke PowerPoint dengan Aspose.Cells di Java](/cells/english/java/excel-import-export/how-to-export-excel-sheet-to-powerpoint-with-aspose-cells-in/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}