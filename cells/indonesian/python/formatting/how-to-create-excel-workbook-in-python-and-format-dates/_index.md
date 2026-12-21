---
category: general
date: 2026-12-20
description: Pelajari cara membuat workbook Excel dengan Python, menyisipkan tanggal,
  memformat sel dengan mm/dd/yyyy, memberi warna pada sel berdasarkan tanggal, dan
  menyimpan workbook sebagai XLSX.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook python
- color cells based on date
- save workbook as xlsx
- insert dates into excel cells
- format cells with mm/dd/yyyy
language: id
lastmod: 2026-12-20
og_description: Create Excel workbook Python, insert dates, apply mm/dd/yyyy format,
  color cells based on date and save as XLSX – complete step‑by‑step guide.
og_image_alt: Screenshot of an Excel sheet where rows are colored pink for dates that
  fall on yesterday
og_title: Buat workbook Excel di Python – tambahkan tanggal, format, dan beri warna
  sel
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Learn how to create Excel workbook Python, insert dates, format cells
    with mm/dd/yyyy, color cells based on date, and save workbook as XLSX.
  headline: How to create Excel workbook in Python and format dates
  type: TechArticle
- description: Learn how to create Excel workbook Python, insert dates, format cells
    with mm/dd/yyyy, color cells based on date, and save workbook as XLSX.
  name: How to create Excel workbook in Python and format dates
  steps:
  - name: Open `TimePeriodExample.xlsx` in Microsoft Excel or LibreOffice Calc.
    text: Open `TimePeriodExample.xlsx` in Microsoft Excel or LibreOffice Calc.
  - name: Check that cells `I19` and `K20` display dates in the `mm/dd/yyyy` format.
    text: Check that cells `I19` and `K20` display dates in the `mm/dd/yyyy` format.
  - name: If one of the dates equals yesterday’s date, the cell background should
      be pink.
    text: If one of the dates equals yesterday’s date, the cell background should
      be pink.
  - name: The label “Yesterday” appears in cell `I20`.
    text: The label “Yesterday” appears in cell `I20`.
  type: HowTo
tags:
- Python
- Excel automation
- Aspose.Cells
- Date formatting
title: Cara membuat workbook Excel di Python dan memformat tanggal
url: /id/python/formatting/how-to-create-excel-workbook-in-python-and-format-dates/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara Membuat Workbook Excel di Python dan Memformat Tanggal

Jika Anda perlu **membuat Excel workbook Python** dan menerapkan petunjuk visual berdasarkan tanggal, panduan ini menunjukkan langkah‑langkah tepatnya. Anda akan melihat cara menyisipkan tanggal ke dalam sel Excel, memformat sel‑sel tersebut dengan `mm/dd/yyyy`, memberi warna pada sel berdasarkan tanggal, dan akhirnya **menyimpan workbook sebagai XLSX**.

Bekerja dengan tanggal di spreadsheet adalah kebutuhan umum untuk pelaporan, dasbor, dan validasi data. Pada akhir tutorial ini Anda akan memiliki skrip siap‑jalankan yang menghasilkan workbook di mana tanggal kemarin disorot dengan warna merah muda, membuat tren langsung terlihat.

## Prasyarat

Sebelum memulai, pastikan Anda memiliki:

* Python 3.8+ terpasang  
* Paket Python `aspose-cells` (perpustakaan komersial yang digunakan dalam contoh)  
* Familiaritas dasar dengan fungsi Python dan kode berorientasi objek  

Anda dapat menginstal paket Aspose.Cells dengan pip:

```bash
pip install aspose-cells
```

> **Catatan:** Aspose.Cells menawarkan mode evaluasi gratis yang dapat digunakan tanpa lisensi untuk tujuan pengujian.

## Langkah 1: Siapkan struktur proyek

Buat folder baru untuk tutorial, misalnya `excel_date_demo`. Di dalam folder itu, tambahkan file bernama `main.py`. Menjaga skrip terisolasi memudahkan menjalankan dan menggunakan kembali.

```text
excel_date_demo/
├── main.py
└── README.md   # optional documentation
```

## Langkah 2: Buat Excel workbook di Python

Langkah pertama yang dapat ditindaklanjuti adalah **membuat Excel workbook Python** menggunakan Aspose.Cells. Objek `Workbook` mewakili seluruh file, dan lembar kerja pertama siap untuk entri data.

```python
# main.py
from aspose.cells import Workbook, FormatConditionType, BackgroundType, TimePeriodType, SaveFormat
from aspose.pydrawing import Color
from datetime import datetime

# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.worksheets[0]
```

Membuat workbook dengan cara ini memberi Anda kontrol penuh atas lembar, sel, dan pemformatan tanpa harus meluncurkan Excel itu sendiri.

## Langkah 3: Sisipkan tanggal ke dalam sel Excel

Selanjutnya, **sisipkan tanggal ke dalam sel Excel**. Contoh ini menulis dua tanggal contoh—30 Juli 2008 dan 3 Agustus 2008—ke dalam sel `I19` dan `K20`. Anda dapat memperluas kamus dengan tanggal apa pun yang Anda perlukan.

```python
# Insert sample dates and apply a standard date number format (mm/dd/yyyy)
sample_dates = {
    "I19": datetime(2008, 7, 30),
    "K20": datetime(2008, 8, 3)
}

for address, date_value in sample_dates.items():
    cell = worksheet.cells[address]
    cell.put_value(date_value)          # place the datetime object
    style = cell.get_style()
    style.number = 30                    # 30 = "mm/dd/yyyy"
    cell.set_style(style)                # apply the mm/dd/yyyy format
```

Baris `style.number = 30` menerapkan persyaratan **format sel dengan mm/dd/yyyy**, memastikan Excel menampilkan tanggal persis seperti yang diinginkan.

## Langkah 4: Definisikan format bersyarat untuk memberi warna pada sel berdasarkan tanggal

Sekarang kita menangani persyaratan **memberi warna pada sel berdasarkan tanggal**. Aspose.Cells mendukung tipe format bersyarat, termasuk `TIME_PERIOD`. Kita akan menyorot setiap sel yang berisi tanggal yang cocok dengan “Yesterday”.

```python
# Add a Time‑Period conditional format (Yesterday) to the range I19:K20
cond_range = worksheet.conditional_formattings.add_range("I19:K20")
cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
condition = cond_range[cond_index]

# Define the visual style applied when the condition matches
condition.style.background_color = Color.pink
condition.style.pattern = BackgroundType.SOLID
condition.time_period = TimePeriodType.YESTERDAY
```

Baris `condition.time_period = TimePeriodType.YESTERDAY` memberi tahu Excel untuk mengevaluasi setiap sel dalam rentang dan menerapkan latar belakang merah muda ketika tanggal sama dengan tanggal kemarin.

### Label opsional untuk kejelasan

Menambahkan label membantu pembaca memahami mengapa sebuah sel berwarna.

```python
# Optional: add a label indicating the condition
worksheet.cells["I20"].put_value("Yesterday")
```

## Langkah 5: Sesuaikan lebar kolom secara otomatis agar sel yang diformat terlihat penuh

Excel dapat memotong isi sel jika lebar kolom terlalu sempit. Penyesuaian otomatis memastikan tanggal dan latar belakang merah muda terlihat sepenuhnya.

```python
# Auto‑fit column L (index 12) to show the formatted cells
worksheet.auto_fit_column(12)
```

## Langkah 6: Simpan workbook sebagai XLSX

Akhirnya, kita **menyimpan workbook sebagai XLSX**. Pilih direktori yang Anda miliki izin menulis; skrip akan mencetak jalur lengkap setelah disimpan.

```python
# Save the workbook
output_path = "TimePeriodExample.xlsx"   # adjust path as needed
workbook.save(output_path, SaveFormat.XLSX)

print(f"Workbook saved to: {output_path}")
```

Menjalankan `main.py` membuat `TimePeriodExample.xlsx` di folder yang sama. Membuka file tersebut di Excel menampilkan dua tanggal, keduanya diformat sebagai `mm/dd/yyyy`. Jika salah satu tanggal kebetulan adalah kemarin, latar belakang sel akan berwarna merah muda.

## Langkah 7: Verifikasi hasilnya

Untuk memastikan semuanya berjalan dengan baik:

1. Buka `TimePeriodExample.xlsx` di Microsoft Excel atau LibreOffice Calc.  
2. Periksa bahwa sel `I19` dan `K20` menampilkan tanggal dalam format `mm/dd/yyyy`.  
3. Jika salah satu tanggal sama dengan tanggal kemarin, latar belakang sel harus berwarna merah muda.  
4. Label “Yesterday” muncul di sel `I20`.

Jika warna tidak muncul, pastikan rentang format bersyarat (`I19:K20`) mencakup sel target dan bahwa konstanta `TimePeriodType.YESTERDAY` telah disetel dengan benar.

## Variasi umum dan kasus tepi

| Situasi | Penyesuaian |
|-----------|------------|
| **Rentang tanggal yang berbeda** | Ubah string rentang pada `add_range("I19:K20")` agar sesuai dengan data Anda. |
| **Periode waktu lain** | Ganti `TimePeriodType.YESTERDAY` dengan `TODAY`, `LAST_WEEK`, `NEXT_MONTH`, dll. |
| **Beberapa warna** | Tambahkan kondisi tambahan ke `cond_range` yang sama dengan nilai `background_color` yang berbeda. |
| **Dataset besar** | Loop melalui baris secara programatis dan terapkan format bersyarat ke seluruh kolom (mis., `"A2:A1000"`). |
| **Tidak ada lisensi Aspose** | Mode evaluasi berfungsi, tetapi watermark akan muncul di file yang disimpan. Dapatkan lisensi untuk penggunaan produksi. |

## Tips pro: gunakan kembali logika pemformatan

Jika Anda perlu menerapkan aturan **memberi warna pada sel berdasarkan tanggal** yang sama di banyak lembar kerja, enkapsulasi logika tersebut dalam sebuah fungsi:

```python
def apply_yesterday_highlight(worksheet, address_range):
    cond_range = worksheet.conditional_formattings.add_range(address_range)
    cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
    condition = cond_range[cond_index]
    condition.style.background_color = Color.pink
    condition.style.pattern = BackgroundType.SOLID
    condition.time_period = TimePeriodType.YESTERDAY
```

Panggil `apply_yesterday_highlight(worksheet, "I19:K20")` di mana pun Anda memerlukan aturan tersebut.

## Kesimpulan

Anda kini tahu cara **membuat Excel workbook Python**, **menyisipkan tanggal ke dalam sel Excel**, **memformat sel dengan mm/dd/yyyy**, **memberi warna pada sel berdasarkan tanggal**, dan **menyimpan workbook sebagai XLSX** menggunakan Aspose.Cells. Skrip lengkap berjalan tanpa instalasi Excel eksternal dan menghasilkan file berpenampilan profesional yang siap untuk pelaporan atau otomatisasi lanjutan.

Selanjutnya, jelajahi topik terkait seperti:

* Menambahkan diagram yang bereaksi terhadap format bersyarat  
* Mengekspor workbook ke PDF dengan `SaveFormat.PDF`  
* Menggunakan alternatif open‑source seperti `openpyxl` untuk styling dasar  

Bereksperimenlah dengan rentang tanggal, warna, dan aturan bersyarat yang berbeda untuk menyesuaikan dengan kebutuhan spesifik Anda. Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait dan membangun di atas teknik yang ditunjukkan dalam panduan ini. Setiap sumber daya menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah‑demi‑langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Buat Workbook Excel Python dengan Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-with-aspose-cells/)
- [Buat Workbook Excel Python – Panduan Langkah‑per‑Langkah dengan Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-step-by-step-guide-with-aspose/)
- [Buat Workbook Excel Python – Panduan Lengkap dengan Aspose.Cells](/cells/english/python/formatting/create-excel-workbook-python-full-guide-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}