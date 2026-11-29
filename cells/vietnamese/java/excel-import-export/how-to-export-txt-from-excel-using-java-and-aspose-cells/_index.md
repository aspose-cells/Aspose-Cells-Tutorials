---
category: general
date: 2026-11-28
description: Cách xuất tệp txt từ Excel bằng Aspose.Cells. Tìm hiểu cách đặt chữ số
  có nghĩa, giữ lại chữ số có nghĩa và lưu workbook dưới dạng txt trong vài bước.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export txt
- set significant digits
- keep significant digits
- export excel to txt
- save workbook as txt
language: vi
lastmod: 2026-11-28
og_description: Cách xuất tệp txt từ Excel bằng Aspose.Cells. Hướng dẫn này chỉ cho
  bạn cách đặt chữ số có ý nghĩa, giữ lại chữ số có ý nghĩa và lưu workbook dưới dạng
  txt một cách hiệu quả.
og_image_alt: Screenshot of Java code that demonstrates how to export txt from Excel
  while preserving significant digits
og_title: Cách xuất tệp txt từ Excel bằng Java – hướng dẫn chi tiết từng bước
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
title: Cách xuất tệp txt từ Excel bằng Java và Aspose.Cells
url: /vi/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách xuất txt từ Excel bằng Java và Aspose.Cells

Nếu bạn cần **how to export txt** từ một workbook Excel, hướng dẫn này cung cấp giải pháp hoàn chỉnh. Bạn sẽ thấy cách đặt số chữ số có nghĩa, giữ số chữ số có nghĩa, và cuối cùng lưu workbook dưới dạng txt chỉ với vài dòng mã Java.

Xuất dữ liệu ra các tệp plain‑text là một yêu cầu phổ biến cho các pipeline dữ liệu, hệ thống legacy, hoặc báo cáo đơn giản. Ví dụ dưới đây sử dụng thư viện Aspose.Cells for Java, cung cấp khả năng kiểm soát chi tiết quá trình chuyển đổi sang TXT. Khi kết thúc tutorial này, bạn sẽ có một chương trình có thể chạy được, tạo một tệp Excel, định dạng các giá trị số với một số chữ số có nghĩa cụ thể, và ghi kết quả vào tệp TXT.

## Yêu cầu trước

* Java Development Kit 17 (hoặc phiên bản mới hơn) đã được cài đặt.
* Maven hoặc Gradle để quản lý các phụ thuộc.
* Giấy phép Aspose.Cells for Java đang hoạt động (bản dùng thử miễn phí đủ cho việc đánh giá).
* Kiến thức cơ bản về cú pháp Java và cấu trúc dự án Maven.

## Bước 1: Thiết lập dự án Maven

Tạo một dự án Maven mới hoặc thêm phụ thuộc Aspose.Cells vào dự án hiện có.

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

Thêm phụ thuộc sẽ tải thư viện và các jar phụ thuộc, vì vậy bạn có thể sử dụng API mà không cần xử lý JAR thủ công.

## Bước 2: Tạo workbook và ghi một giá trị số nhỏ

Khối mã đầu tiên tạo một đối tượng `Workbook` mới, truy cập worksheet mặc định, và đặt một số rất nhỏ vào ô **A1**. Giá trị này sẽ minh họa cách tùy chọn **set significant digits** ảnh hưởng đến đầu ra.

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

Phương thức `putValue` lưu trữ số double‑precision thô. Tại thời điểm này, workbook vẫn chỉ tồn tại trong bộ nhớ.

## Bước 3: Cấu hình tùy chọn lưu TXT để giữ chữ số có nghĩa

Aspose.Cells cung cấp lớp `TxtSaveOptions`, cho phép bạn kiểm soát cách các số được ghi vào tệp plain‑text. Phương thức `setSignificantDigitsCount` chỉ cho trình xuất **keep significant digits** thay vì sử dụng định dạng thập phân cố định.

```java
        // Configure TXT save options
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        // Retain 5 significant digits when exporting
        txtOptions.setSignificantDigitsCount(5); // keep significant digits
```

Đặt số lượng thành `5` có nghĩa là đầu ra sẽ chứa năm chữ số khác 0 đầu tiên của giá trị gốc, bất kể độ lớn của nó. Đây là cốt lõi của yêu cầu **export excel to txt** khi độ chính xác quan trọng.

## Bước 4: Lưu workbook dưới dạng txt bằng các tùy chọn đã cấu hình

Bây giờ bạn gọi phương thức `save`, truyền đường dẫn tệp mong muốn và thể hiện `TxtSaveOptions`. Bước này hoàn thành thao tác **save workbook as txt**.

```java
        // Save the workbook as a TXT file
        String outputPath = "output/SigDigits.txt";
        workbook.save(outputPath, txtOptions);
    }
}
```

Chạy chương trình sẽ tạo một tệp có tên `SigDigits.txt` trong thư mục `output`. Tệp này chứa một dòng duy nhất:

```
0.00012346
```

Lưu ý rằng số được làm tròn tới năm chữ số có nghĩa (`12346`), phù hợp với cấu hình từ **step 3**. Nếu bạn thay đổi `setSignificantDigitsCount` thành `3`, tệp sẽ chứa `0.000123`.

## Ví dụ hoạt động đầy đủ

Dưới đây là tệp nguồn Java hoàn chỉnh, sẵn sàng để biên dịch và chạy. Không cần mã bổ sung nào.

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

### Kết quả mong đợi

Sau khi thực thi, mở `output/SigDigits.txt`. Bạn sẽ thấy:

```
0.00012346
```

Tệp chứa giá trị số được định dạng với đúng năm chữ số có nghĩa, chứng minh tính năng **set significant digits** hoạt động như mong đợi.

## Tại sao sử dụng chữ số có nghĩa thay vì thập phân cố định?

* **Data integrity** – Một số bộ dữ liệu khoa học hoặc tài chính yêu cầu độ chính xác tương đối đồng nhất trên nhiều bậc độ lớn. Thập phân cố định có thể cắt bỏ thông tin quan trọng hoặc thêm các số 0 không cần thiết.
* **Compatibility** – Các hệ thống legacy tiêu thụ plain‑text thường mong đợi số ở dạng ký hiệu khoa học hoặc với độ chính xác cụ thể. Kiểm soát chữ số có nghĩa giúp bạn đáp ứng các yêu cầu này mà không cần xử lý sau.
* **Readability** – Khi trình bày dữ liệu cho người dùng cuối, ít chữ số hơn nhưng có ý nghĩa sẽ cải thiện độ rõ ràng.

## Các biến thể phổ biến và trường hợp đặc biệt

### Xuất toàn bộ phạm vi

Nếu bạn cần **export excel to txt** cho một phạm vi cụ thể thay vì toàn bộ sheet, hãy đặt thuộc tính `setRange` trên `TxtSaveOptions`.

```java
txtOptions.setRange("A1:B10"); // only export cells A1 through B10
```

### Sử dụng dấu phân cách tùy chỉnh

Mặc định Aspose.Cells tách các cột bằng ký tự tab. Để thay đổi dấu phân cách (ví dụ, thành dấu phẩy), sử dụng:

```java
txtOptions.setSeparator(',');
```

### Xử lý các ô trống

Các ô trống được ghi dưới dạng chuỗi rỗng. Nếu bạn muốn một placeholder như `NULL`, cấu hình:

```java
txtOptions.setEmptyCellString("NULL");
```

### Workbook lớn

Khi làm việc với các worksheet chứa hàng triệu dòng, bật streaming để giảm tiêu thụ bộ nhớ:

```java
txtOptions.setEnableMemoryOptimization(true);
```

## Mẹo chuyên nghiệp

* **Reuse the same `TxtSaveOptions`** object for multiple saves nếu các quy tắc định dạng vẫn không thay đổi. Điều này tránh việc tạo đối tượng lặp lại.
* **Validate the output** bằng cách đọc lại tệp TXT đã tạo vào một `BufferedReader` và kiểm tra số chữ số. Các bài kiểm tra tự động giúp đảm bảo rằng cài đặt **keep significant digits** không bị suy giảm.
* **License placement** – Đặt tệp giấy phép Aspose.Cells (`Aspose.Total.lic`) của bạn vào thư mục gốc của classpath. Gọi `License license = new License(); license.setLicense("Aspose.Total.lic");` trước khi tạo workbook để tránh dấu nước đánh giá.

## Kết luận

Bây giờ bạn đã biết **how to export txt** từ một workbook Excel bằng Java và Aspose.Cells, cách **set significant digits**, cách **keep significant digits** trong tệp đã xuất, và cách **save workbook as txt** với kiểm soát đầy đủ định dạng đầu ra. Cách tiếp cận này hoạt động cho các ví dụ ô đơn lẻ cũng như các bộ dữ liệu lớn, và cung cấp cho bạn sự linh hoạt để điều chỉnh quy trình xuất cho nhiều hệ thống downstream.

Tiếp theo, khám phá các chủ đề liên quan như **export excel to csv**, **convert Excel to JSON with Aspose.Cells**, hoặc **apply custom number formats before export**. Mỗi chủ đề đều dựa trên cùng một API và có thể giúp tối ưu hoá quy trình trao đổi dữ liệu của bạn.

Bạn có thể thoải mái thử nghiệm với các số chữ số khác nhau, dấu phân cách và lựa chọn phạm vi để phù hợp với yêu cầu chính xác của dự án. Chúc lập trình vui vẻ!

## Bạn nên học gì tiếp theo?

Các tutorial sau đây bao gồm các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoạt động đầy đủ với giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Save Excel as txt – Complete C# Guide to Export Numbers with Significant Digits](/cells/english/net/converting-excel-files-to-other-formats/save-excel-as-txt-complete-c-guide-to-export-numbers-with-si/)
- [How to export Excel to TXT with limited significant digits using Java](/cells/english/java/excel-import-export/how-to-export-excel-to-txt-with-limited-significant-digits-u/)
- [Set Custom Cell Separator – Export Excel Table to TXT](/cells/english/java/excel-import-export/set-custom-cell-separator-export-excel-table-to-txt/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}