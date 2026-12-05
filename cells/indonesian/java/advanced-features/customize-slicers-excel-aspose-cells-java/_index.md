---
date: '2026-12-05'
description: Pelajari cara menambahkan slicer ke Excel dan menyegarkannya menggunakan
  Aspose.Cells for Java, mencakup pengaturan Maven, kustomisasi slicer, dan dynamic
  refresh.
keywords:
- how to add slicer
- customize excel slicer
- maven aspose cells
- refresh excel slicer
- dynamic excel slicer
lastmod: '2026-12-05'
og_description: Pelajari cara menambahkan slicer ke Excel dan menyegarkannya menggunakan
  Aspose.Cells for Java. Panduan ini mencakup pengaturan dependensi Maven, kustomisasi
  slicer, dan langkah-langkah dynamic refresh.
og_image_alt: Step‑by‑step guide for adding and refreshing Excel slicers with Aspose.Cells
  Java SDK
og_title: Cara menambahkan slicer ke Excel dengan Aspose.Cells for Java
schemas:
- author: Aspose
  dateModified: '2026-12-05'
  description: Learn how to add slicer to Excel and refresh it using Aspose.Cells
    for Java, covering Maven setup, slicer customization, and dynamic refresh.
  headline: How to add slicer to Excel with Aspose.Cells for Java
  type: TechArticle
- description: Learn how to add slicer to Excel and refresh it using Aspose.Cells
    for Java, covering Maven setup, slicer customization, and dynamic refresh.
  name: How to add slicer to Excel with Aspose.Cells for Java
  steps:
  - name: '**Java Development Kit** – JDK 8 or newer installed.'
    text: '**Java Development Kit** – JDK 8 or newer installed.'
  - name: '**Maven** – for dependency management (or Gradle if you prefer).'
    text: '**Maven** – for dependency management (or Gradle if you prefer).'
  - name: '**Aspose.Cells for Java** – either a free trial or a licensed version.'
    text: '**Aspose.Cells for Java** – either a free trial or a licensed version.'
  - name: '**Basic Java knowledge** – you should be comfortable creating Maven projects
      and running Java applications.'
    text: '**Basic Java knowledge** – you should be comfortable creating Maven projects
      and running Java applications.'
  - name: Retrieve the `Worksheet` that contains the table.
    text: Retrieve the `Worksheet` that contains the table.
  - name: Call `worksheet.getSlicers().add()` with the table name and column you want
      to filter.
    text: Call `worksheet.getSlicers().add()` with the table name and column you want
      to filter.
  - name: Adjust properties such as `setTop`, `setLeft`, `setHeight`, `setWidth`,
      and `setTitle`.
    text: Adjust properties such as `setTop`, `setLeft`, `setHeight`, `setWidth`,
      and `setTitle`.
  - name: '**Data analysis portals** – Provide analysts with one‑click filters that
      mirror the underlying data model.'
    text: '**Data analysis portals** – Provide analysts with one‑click filters that
      mirror the underlying data model.'
  - name: '**Automated reporting pipelines** – Generate daily dashboards where slicers
      are pre‑positioned and titled for executive consumption.'
    text: '**Automated reporting pipelines** – Generate daily dashboards where slicers
      are pre‑positioned and titled for executive consumption.'
  - name: '**Embedded Excel dashboards** – When Excel files are embedded in SharePoint
      or Teams, slicers let users explore data without leaving the host application.'
    text: '**Embedded Excel dashboards** – When Excel files are embedded in SharePoint
      or Teams, slicers let users explore data without leaving the host application.'
  type: HowTo
- questions:
  - answer: Add a slicer to Excel and refresh its view programmatically.
    question: What is the main goal?
  - answer: Aspose.Cells for Java (available via Maven).
    question: Which library provides the API?
  - answer: Yes—a commercial license is required; a free trial works for evaluation.
    question: Do I need a license for production?
  - answer: JDK 8 or higher.
    question: Which Java versions are supported?
  - answer: Absolutely—just add the Aspose.Cells dependency shown below.
    question: Can I use this in a Maven project?
  type: FAQPage
tags:
- add slicer to excel
- aspose.cells
- java excel automation
title: Cara menambahkan slicer ke Excel dengan Aspose.Cells for Java
url: /id/java/advanced-features/customize-slicers-excel-aspose-cells-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Menguasai Kustomisasi Slicer Excel dengan Aspose.Cells untuk Java

## Pendahuluan

Ketika Anda perlu memberikan pengguna akhir cara yang intuitif untuk memfilter tabel data besar, **menambahkan slicer ke Excel** adalah solusi paling visual. Dalam banyak laporan perusahaan, slicer harus dibuat, diposisikan, dan diperbarui secara otomatis sehingga workbook selalu mencerminkan data terbaru. Tutorial ini menunjukkan **cara menambahkan slicer ke Excel** dan menjaga sinkronisasinya menggunakan Aspose.Cells untuk Java. Anda akan melihat semuanya mulai dari instalasi dependensi Maven hingga penyimpanan workbook, dengan tip praktis untuk skenario pelaporan dunia nyata.

**Apa yang akan Anda pelajari**

- Instal dan konfigurasikan paket Maven Aspose.Cells
- Buat slicer, atur ukuran, judul, dan penempatannya
- Segarkan slicer secara programatik setelah perubahan data
- Optimalkan kinerja untuk workbook besar

Siap membuat dasbor Excel Anda menjadi interaktif? Mari kita mulai.

## Jawaban Cepat
- **Apa tujuan utama?** Menambahkan slicer ke Excel dan menyegarkan tampilan secara programatik.  
- **Perpustakaan mana yang menyediakan API?** Aspose.Cells untuk Java (tersedia melalui Maven).  
- **Apakah saya memerlukan lisensi untuk produksi?** Ya—lisensi komersial diperlukan; percobaan gratis dapat digunakan untuk evaluasi.  
- **Versi Java mana yang didukung?** JDK 8 atau lebih tinggi.  
- **Bisakah saya menggunakan ini dalam proyek Maven?** Tentu—cukup tambahkan dependensi Aspose.Cells seperti yang ditunjukkan di bawah.

## Apa itu “menambahkan slicer ke excel”?

Slicer adalah kontrol bergaya tombol interaktif yang memungkinkan pengguna memfilter data tabel dengan satu klik. Menambahkan slicer ke Excel memberi pengguna akhir cara visual untuk memotong dan mengelompokkan data tanpa membuka dialog filter. **Aspose.Cells memungkinkan Anda membuat dan menata slicer sepenuhnya dari kode Java**, yang sempurna untuk pembuatan laporan otomatis dan pemrosesan batch.

## Mengapa menyesuaikan slicer dengan Aspose.Cells?

Anda harus menyesuaikan slicer ketika Anda memerlukan **kontrol programatik penuh**, branding yang konsisten, dan **pembaruan dinamis**. Aspose.Cells mendukung **lebih dari 50 format file** dan dapat memproses workbook dengan **lebih dari 1 juta baris** tanpa memuat seluruh file ke memori, menjadikannya ideal untuk pipeline pelaporan berskala besar. Slicer yang disesuaikan juga memungkinkan Anda:

- Menyelaraskan warna dan font dengan panduan gaya perusahaan  
- Menempatkan slicer secara tepat pada lembar kerja untuk tata letak yang rapi  
- Menyegarkan slicer secara otomatis setelah pembaruan data, menjaga akurasi dasbor  

## Prasyarat

1. **Java Development Kit** – JDK 8 atau lebih baru terpasang.  
2. **Maven** – untuk manajemen dependensi (atau Gradle jika Anda lebih suka).  
3. **Aspose.Cells untuk Java** – baik versi percobaan gratis atau versi berlisensi.  
4. **Pengetahuan dasar Java** – Anda harus nyaman membuat proyek Maven dan menjalankan aplikasi Java.

## Menyiapkan Aspose.Cells untuk Java

### Dependensi Maven Aspose.Cells

Tambahkan potongan kode berikut ke `pom.xml` Anda di dalam elemen `<dependencies>`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>25.3</version>
    <classifier>jdk17</classifier>
</dependency>
```

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>25.3</version>
</dependency>
```

### Konfigurasi Gradle

Jika Anda menggunakan Gradle, letakkan baris ini di file `build.gradle` Anda:

```groovy
implementation 'com.aspose:aspose-cells:25.3:jdk17'
```

```gradle
compile(group: 'com.aspose', name: 'aspose-cells', version: '25.3')
```

### Akuisisi Lisensi

Mulailah dengan **percobaan gratis** Aspose.Cells untuk menjelajahi fiturnya:

- [Free Trial](https://releases.aspose.com/cells/java/)  

Untuk penggunaan produksi, beli lisensi atau minta lisensi sementara:

- [Purchase](https://purchase.aspose.com/buy)  
- [Temporary License](https://purchase.aspose.com/temporary-license/)

### Inisialisasi Dasar

Setelah menambahkan dependensi, Anda dapat mulai bekerja dengan workbook. Langkah pertama adalah membuat objek `License` (jika Anda memiliki file lisensi) dan kemudian memuat workbook:

```java
import com.aspose.cells.*;

public class SlicerDemo {
    public static void main(String[] args) throws Exception {
        // Apply license if you have one
        License license = new License();
        license.setLicense("Aspose.Cells.lic");

        // Load an existing workbook
        Workbook workbook = new Workbook("input.xlsx");
        // Your code will continue here...
    }
}
```

```java
import com.aspose.cells.Workbook;
```

## Cara menambahkan slicer ke Excel dengan Aspose.Cells untuk Java

Muatan workbook, temukan tabel yang ingin Anda filter, lalu panggil API pembuatan slicer. Jawaban langsung ini menjelaskan langkah inti dalam dua baris kode: menginstansiasi objek `Slicer` dengan nama kolom target dan menambahkannya ke lembar kerja. Setelah itu Anda dapat menyesuaikan properti visualnya.

### Memuat dan mengakses workbook Anda

`Workbook` adalah objek tingkat atas Aspose.Cells yang mewakili satu file Excel dalam memori. Setelah Anda memiliki instance `Workbook`, Anda dapat bekerja dengan lembar kerja, tabel, dan slicer-nya.

```java
// Load sample Excel file containing a table.
Workbook workbook = new Workbook("sampleCreateSlicerToExcelTable.xlsx");

// Access first worksheet.
Worksheet worksheet = workbook.getWorksheets().get(0);
```

### Menambahkan dan menyesuaikan slicer

Kelas `Slicer` menyediakan metode untuk membuat slicer, mengatur posisinya, ukuran, judul, dan visibilitas. Berikut adalah alur kerja tipikal:

1. Ambil `Worksheet` yang berisi tabel.  
2. Panggil `worksheet.getSlicers().add()` dengan nama tabel dan kolom yang ingin Anda filter.  
3. Sesuaikan properti seperti `setTop`, `setLeft`, `setHeight`, `setWidth`, dan `setTitle`.  

```java
// Access the first table in the worksheet.
ListObject table = worksheet.getListObjects().get(0);

// Add a slicer for the first column.
int idx = worksheet.getSlicers().add(table, 0, "H5");
Slicer slicer = worksheet.getSlicers().get(idx);
```

#### Penempatan

Anda dapat mengontrol di mana slicer muncul dengan mengatur koordinat kiri‑atasnya (dalam poin). Misalnya, `slicer.setTop(50); slicer.setLeft(300);` menempatkan slicer 50 poin dari tepi atas dan 300 poin dari tepi kiri lembar kerja.

```java
slicer.setPlacement(PlacementType.FREE_FLOATING); // Free-floating placement
```

#### Ukuran dan judul

Jejak visual slicer ditentukan oleh tinggi dan lebar. Gunakan `slicer.setHeight(150); slicer.setWidth(200);` untuk membuatnya cukup besar untuk klik yang mudah. Judul, yang ditampilkan di atas tombol, dapat diatur dengan `slicer.setTitle("Region");` untuk memberi pengguna indikasi jelas tentang apa yang dikendalikan oleh slicer.

```java
slicer.setRowHeightPixel(50);
slicer.setWidthPixel(500);
slicer.setTitle("Aspose");
slicer.setAlternativeText("Alternate Text");
```

#### Visibilitas dan penguncian

Jika Anda perlu menyembunyikan slicer sementara atau mencegah pengguna memindahkannya, panggil `slicer.setVisible(false);` atau `slicer.setLocked(true);` masing‑masing. Properti ini berguna saat menghasilkan laporan yang kemudian didistribusikan sebagai file hanya‑baca.

```java
slicer.setPrintable(false); // Do not include slicer in prints
slicer.setLocked(false);    // Allow edits to the slicer
```

## Cara menyegarkan slicer Excel

Setelah Anda memodifikasi data atau mengubah properti slicer, Anda harus **menyegarkan slicer Excel** sehingga visual mencerminkan keadaan terbaru. Panggil `slicer.refresh();` pada setiap slicer yang Anda ubah. Metode tunggal ini menghitung ulang tombol filter dan memperbarui tabel yang terhubung tanpa memerlukan pengguna membuka Excel.

```java
slicer.refresh();
```

## Menyimpan workbook Anda

Setelah semua kustomisasi selesai, simpan workbook dalam format yang diinginkan. Aspose.Cells dapat menulis ke XLSX, XLS, CSV, PDF, dan lainnya. Gunakan `workbook.save("output.xlsx", SaveFormat.XLSX);` untuk menghasilkan file Excel standar yang mempertahankan fungsi slicer.

```java
workbook.save("outputChangeSlicerProperties.xlsx", SaveFormat.XLSX);
```

## Aplikasi praktis

Menyesuaikan slicer bersinar dalam beberapa skenario dunia nyata:

1. **Portal analisis data** – Menyediakan analis dengan filter satu‑klik yang mencerminkan model data yang mendasarinya.  
2. **Pipeline pelaporan otomatis** – Menghasilkan dasbor harian di mana slicer diposisikan sebelumnya dan diberi judul untuk konsumsi eksekutif.  
3. **Dasbor Excel tersemat** – Ketika file Excel disematkan di SharePoint atau Teams, slicer memungkinkan pengguna menjelajahi data tanpa meninggalkan aplikasi host.  

## Pertimbangan kinerja

Saat menangani workbook besar atau banyak slicer, ingat praktik terbaik berikut:

- **Manajemen memori** – Lepaskan objek workbook (`workbook.dispose();`) segera setelah selesai untuk membebaskan memori native.  
- **Pembaruan properti batch** – Ubah semua properti slicer terlebih dahulu, lalu panggil `refresh()` sekali untuk menghindari perhitungan ulang berulang.  
- **Penyegaran selektif** – Segarkan hanya slicer yang data dasarnya berubah; ini mengurangi penggunaan CPU hingga 40 % dalam skenario beban berat.  

## Pertanyaan yang sering diajukan

**Q:** Bagaimana jika saya menemukan kesalahan saat menambahkan slicer?  
**A:** Pastikan lembar kerja berisi tabel Excel yang valid (ListObject). API slicer hanya bekerja dengan tabel, bukan rentang mentah.

**Q:** Bisakah saya mengubah slicer secara dinamis berdasarkan input pengguna?  
**A:** Ya—buka UI sederhana (misalnya, dialog Java Swing) yang mengumpulkan nilai filter, lalu panggil `slicer.setSelectedItems(...)` diikuti dengan `slicer.refresh();`.

**Q:** Apa jebakan umum saat menyesuaikan slicer?  
**A:** Lupa memanggil `slicer.refresh()` setelah perubahan properti menghasilkan visual yang usang. Juga, menggunakan nama kolom dengan karakter khusus mungkin memerlukan escaping.

**Q:** Bagaimana cara menangani file Excel besar dengan banyak slicer?  
**A:** Gunakan streaming API Aspose.Cells (`WorkbookFactory.create(InputStream, LoadOptions)`) untuk memuat hanya bagian yang diperlukan, dan segarkan slicer secara selektif.

**Q:** Apakah dukungan tersedia jika saya membutuhkan bantuan?  
**A:** Tentu—kunjungi [Aspose Support Forums](https://forum.aspose.com/c/cells/9) untuk bantuan dari tim produk dan komunitas.

## Sumber Daya
- **Dokumentasi:** [Aspose.Cells Java Documentation](https://reference.aspose.com/cells/java/)  
- **Unduhan:** [Aspose.Cells Java Releases](https://releases.aspose.com/cells/java/)  
- **Pembelian dan lisensi:** [Buy Aspose Cells](https://purchase.aspose.com/buy)  
- **Percobaan & lisensi:** [Free Trial](https://releases.aspose.com/cells/java/) | [Temporary License](https://purchase.aspose.com/temporary-license/)

Mulailah perjalanan Anda untuk menguasai kustomisasi slicer Excel dengan Aspose.Cells untuk Java, dan bawa presentasi data Anda ke level berikutnya!

---

**Terakhir Diperbarui:** 2026-12-05  
**Diuji Dengan:** Aspose.Cells 25.3 for Java  
**Penulis:** Aspose

## Tutorial Terkait

- [Simpan File Excel Java & Perbarui Slicer Menggunakan Aspose.Cells untuk Java](/cells/java/advanced-features/update-slicers-java-excel-aspose-cells/)
- [Cara Menyegarkan Workbook Excel di Java Menggunakan Aspose Cells](/cells/java/calculation-engine/how-to-refresh-excel-workbooks-in-java-using-aspose-cells/)
- [Cara Menggunakan Aspose.Cells untuk Java – Menambahkan Tombol ke Excel](/cells/java/automation-batch-processing/create-excel-workbook-button-aspose-cells-java/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}