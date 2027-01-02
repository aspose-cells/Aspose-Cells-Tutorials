---
category: general
date: 2027-01-01
description: Tạo PowerPoint từ Excel bằng Java. Chuyển đổi Excel sang PPTX, xuất Excel
  sang PPTX và lưu Excel dưới dạng PowerPoint trong vài bước rõ ràng.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create powerpoint from excel
- convert excel to pptx
- convert xlsx to pptx
- save excel as powerpoint
- export excel to pptx
language: vi
lastmod: 2027-01-01
og_description: Tạo PowerPoint từ Excel bằng Java. Hướng dẫn này cho thấy cách chuyển
  đổi Excel sang PPTX, xuất Excel sang PPTX và lưu Excel dưới dạng PowerPoint với
  Aspose.Cells.
og_image_alt: Screenshot of Java code that creates a PowerPoint file from an Excel
  workbook
og_title: Tạo PowerPoint từ Excel bằng Java – hướng dẫn từng bước
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: Create PowerPoint from Excel with Java. Convert Excel to PPTX, export
    Excel to PPTX, and save Excel as PowerPoint in a few clear steps.
  headline: How to create PowerPoint from Excel using Java
  type: TechArticle
- description: Create PowerPoint from Excel with Java. Convert Excel to PPTX, export
    Excel to PPTX, and save Excel as PowerPoint in a few clear steps.
  name: How to create PowerPoint from Excel using Java
  steps:
  - name: Expected output
    text: 'When you run the program, you should see:'
  - name: Converting a large workbook
    text: 'If the source Excel file contains many sheets or high‑resolution images,
      you may run into memory pressure. Consider enabling streaming mode:'
  - name: Preserving sheet order
    text: 'Aspose.Cells follows the original sheet order when creating slides. If
      you need a custom order, rearrange the sheets before saving:'
  - name: Converting only selected sheets
    text: 'You can limit the conversion to specific worksheets:'
  - name: Exporting to PDF instead of PPTX
    text: 'If you later decide to **convert xlsx to pptx** and then to PDF, you can
      reuse the same `PdfSaveOptions` but change the format:'
  - name: Next steps
    text: '* Explore **convert xlsx to pptx** with custom slide layouts by using `Worksheet.getPageSetup()`
      to control slide dimensions. * Combine this conversion with **Apache POI** if
      you need to manipulate Excel files before exporting. * Automate batch processing:
      loop over a directory of `.xlsx` files and '
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel
- PowerPoint
- File conversion
title: Cách tạo PowerPoint từ Excel bằng Java
url: /vi/java/integration-interoperability/how-to-create-powerpoint-from-excel-using-java/
---

# Cách tạo PowerPoint từ Excel bằng Java

Nếu bạn cần **tạo PowerPoint từ Excel** trong một ứng dụng Java, hướng dẫn này cung cấp cho bạn một giải pháp hoàn chỉnh, sẵn sàng chạy. Bạn sẽ thấy cách **chuyển đổi Excel sang PPTX**, xuất biểu đồ và bảng của workbook, và lưu kết quả dưới dạng bản trình bày PowerPoint — tất cả đều sử dụng thư viện Aspose.Cells for Java.

Hướng dẫn bao gồm mọi thứ bạn cần: các phụ thuộc bắt buộc, danh sách mã đầy đủ, giải thích lý do mỗi dòng quan trọng, và các mẹo xử lý các trường hợp đặc biệt thường gặp như workbook lớn hoặc bố cục sheet tùy chỉnh. Khi hoàn thành, bạn sẽ có thể tích hợp việc chuyển đổi vào bất kỳ dự án Java nào.

## Yêu cầu trước

Trước khi bắt đầu, hãy chắc chắn rằng bạn có:

* Java Development Kit 17 hoặc mới hơn.  
* Maven 3.6+ (hoặc Gradle, nếu bạn thích).  
* Giấy phép Aspose.Cells for Java hợp lệ (bản đánh giá miễn phí vẫn hoạt động cho việc thử nghiệm).  
* Một tệp Excel (`.xlsx`) chứa dữ liệu hoặc biểu đồ bạn muốn hiển thị trong tệp PowerPoint.

> **Mẹo chuyên nghiệp:** Giữ tệp Excel trong cùng thư mục với thư mục `resources` của dự án để tránh lỗi liên quan đến đường dẫn.

## Thêm Aspose.Cells vào dự án của bạn

Nếu bạn dùng Maven, thêm phụ thuộc sau vào `pom.xml` của bạn:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest version -->
</dependency>
```

Đối với Gradle, đặt dòng này vào `build.gradle`:

```gradle
implementation 'com.aspose:aspose-cells:24.9'
```

Các tọa độ này sẽ kéo thư viện **Aspose.Cells**, cung cấp các lớp `Workbook`, `PdfSaveOptions` và `SaveFormat` được sử dụng trong mã chuyển đổi.

## Bước 1: Tải workbook chứa biểu đồ

Hoạt động đầu tiên là mở workbook Excel. `Workbook` đọc toàn bộ tệp vào bộ nhớ, cho phép bạn truy cập các sheet, biểu đồ và định dạng.

```java
import com.aspose.cells.Workbook;
import com.aspose.cells.SaveFormat;

public class ExcelToPowerPoint {
    public static void main(String[] args) throws Exception {
        // Load the workbook containing the charts and data
        Workbook workbook = new Workbook("src/main/resources/charts.xlsx");
```

*Lý do quan trọng:* Việc tải workbook xác thực định dạng tệp và chuẩn bị tất cả các đối tượng nội bộ. Nếu tệp bị thiếu hoặc hỏng, Aspose.Cells sẽ ném ra `FileNotFoundException` hoặc `CellsException` rõ ràng, bạn có thể bắt chúng để hiển thị thông báo lỗi thân thiện với người dùng.

## Bước 2: Cấu hình tùy chọn lưu cho xuất PowerPoint

Aspose.Cells sử dụng `PdfSaveOptions` để điều khiển cách nội dung Excel được chuyển đổi khi định dạng đích là PowerPoint (`.pptx`). Bật **editable text boxes** đảm bảo các hình dạng văn bản trong PPTX kết quả có thể được chỉnh sửa trực tiếp trong PowerPoint.

```java
        // Create save options specific to PPTX conversion
        com.aspose.cells.PdfSaveOptions saveOptions = new com.aspose.cells.PdfSaveOptions();
        // Export shapes as editable text boxes so users can modify them later
        saveOptions.setExportEditableTextBoxes(true);
```

*Lý do quan trọng:* Mặc định, các hình dạng được render dưới dạng hình ảnh tĩnh, khiến người dùng không thể chỉnh sửa tiêu đề hay nhãn. Thiết lập `setExportEditableTextBoxes(true)` giữ nguyên văn bản gốc dưới dạng khung văn bản PowerPoint, làm cho việc **save excel as powerpoint** thực sự hữu ích cho việc chỉnh sửa sau này.

## Bước 3: Lưu workbook dưới dạng tệp PowerPoint

Bây giờ bạn yêu cầu Aspose.Cells ghi workbook ra tệp `.pptx`. Phương thức `save` nhận đường dẫn đầu ra và hằng số `SaveFormat.PPTX`.

```java
        // Save the workbook as a PowerPoint presentation
        workbook.save("output/presentation.pptx", SaveFormat.PPTX, saveOptions);
        System.out.println("PowerPoint file created successfully.");
    }
}
```

*Lý do quan trọng:* Lệnh `save` thực hiện công việc nặng: mỗi worksheet được chuyển thành một slide, biểu đồ trở thành đối tượng biểu đồ PowerPoint, và bảng trở thành bảng PowerPoint có thể chỉnh sửa. Phương thức này tôn trọng các tùy chọn bạn đã thiết lập ở bước trước, vì vậy tệp kết quả hoàn toàn có thể chỉnh sửa.

## Ví dụ đầy đủ, có thể chạy ngay

Kết hợp ba bước trên sẽ cho bạn một lớp Java tự chứa, có thể biên dịch và chạy ngay:

```java
import com.aspose.cells.Workbook;
import com.aspose.cells.SaveFormat;
import com.aspose.cells.PdfSaveOptions;

public class ExcelToPowerPoint {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook containing the charts
        Workbook workbook = new Workbook("src/main/resources/charts.xlsx");

        // 2️⃣ Configure export options to keep text editable
        PdfSaveOptions saveOptions = new PdfSaveOptions();
        saveOptions.setExportEditableTextBoxes(true);   // makes shapes editable in PPTX

        // 3️⃣ Convert Excel to PPTX and write the file
        workbook.save("output/presentation.pptx", SaveFormat.PPTX, saveOptions);

        System.out.println("PowerPoint file created successfully at output/presentation.pptx");
    }
}
```

### Kết quả mong đợi

Khi chạy chương trình, bạn sẽ thấy:

```
PowerPoint file created successfully at output/presentation.pptx
```

Mở `output/presentation.pptx` trong Microsoft PowerPoint. Mỗi worksheet sẽ xuất hiện dưới dạng một slide riêng, biểu đồ hoạt động đầy đủ, và bất kỳ hộp văn bản nào cũng có thể chỉnh sửa trực tiếp.

## Xử lý các biến thể và trường hợp đặc biệt thường gặp

### Chuyển đổi workbook lớn

Nếu tệp Excel nguồn có nhiều sheet hoặc hình ảnh độ phân giải cao, bạn có thể gặp áp lực về bộ nhớ. Hãy cân nhắc bật chế độ streaming:

```java
PdfSaveOptions saveOptions = new PdfSaveOptions();
saveOptions.setExportEditableTextBoxes(true);
saveOptions.setUseMemoryCache(true); // reduces heap usage
```

### Bảo toàn thứ tự sheet

Aspose.Cells tuân theo thứ tự sheet gốc khi tạo slide. Nếu bạn cần một thứ tự tùy chỉnh, hãy sắp xếp lại các sheet trước khi lưu:

```java
workbook.getWorksheets().moveTo(2, 0); // move sheet at index 2 to the first position
```

### Chỉ chuyển đổi các sheet được chọn

Bạn có thể giới hạn việc chuyển đổi chỉ với những worksheet cụ thể:

```java
saveOptions.setSheetIndex(0); // export only the first sheet as a slide
```

### Xuất ra PDF thay vì PPTX

Nếu sau này bạn muốn **convert xlsx to pptx** rồi chuyển sang PDF, bạn có thể tái sử dụng cùng `PdfSaveOptions` nhưng thay đổi định dạng:

```java
workbook.save("output/presentation.pdf", SaveFormat.PDF, saveOptions);
```

## Thực hành tốt và khắc phục sự cố

| Tình huống                              | Hành động đề xuất |
|----------------------------------------|--------------------|
| `java.lang.OutOfMemoryError`           | Bật `setUseMemoryCache(true)` và tăng tham số JVM `-Xmx`. |
| Hộp văn bản xuất hiện dưới dạng hình ảnh | Kiểm tra `setExportEditableTextBoxes(true)` đã được đặt trước khi gọi `save`. |
| Slide thiếu biểu đồ                    | Đảm bảo các biểu đồ không bị ẩn trong tệp Excel; Aspose.Cells sẽ bỏ qua các đối tượng ẩn. |
| Ngoại lệ giấy phép                     | Áp dụng giấy phép Aspose.Cells hợp lệ với `License license = new License(); license.setLicense("Aspose.Cells.lic");` trước khi tải workbook. |

## Kết luận

Bây giờ bạn đã biết cách **tạo PowerPoint từ Excel** bằng Java và Aspose.Cells. Hướng dẫn đã chỉ cho bạn cách **convert Excel to PPTX**, **export Excel to PPTX**, và **save Excel as PowerPoint** đồng thời giữ được văn bản có thể chỉnh sửa. Bằng cách điều chỉnh `PdfSaveOptions` và xử lý các vấn đề về bộ nhớ, bạn có thể áp dụng giải pháp này cho nhiều kịch bản thực tế.

### Các bước tiếp theo

* Khám phá **convert xlsx to pptx** với bố cục slide tùy chỉnh bằng cách sử dụng `Worksheet.getPageSetup()` để kiểm soát kích thước slide.  
* Kết hợp chuyển đổi này với **Apache POI** nếu bạn cần thao tác với tệp Excel trước khi xuất.  
* Tự động hoá xử lý hàng loạt: lặp qua một thư mục các tệp `.xlsx` và tạo PowerPoint cho mỗi tệp.

Hãy tự do thử nghiệm với các loại biểu đồ, kiểu bảng và chuyển động slide khác nhau. Mẫu này cũng hoạt động cho các định dạng tài liệu khác, vì vậy bạn có thể mở rộng để tạo PDF, hình ảnh, hoặc thậm chí báo cáo HTML từ dữ liệu Excel. Chúc bạn lập trình vui vẻ!

## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm mã mẫu đầy đủ với các giải thích từng bước để giúp bạn làm chủ các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Tạo PowerPoint từ Excel – Hướng dẫn Java đầy đủ](/cells/english/java/integration-interoperability/create-powerpoint-from-excel-full-java-guide/)
- [Cách xuất sheet Excel sang PowerPoint với Aspose.Cells trong Java](/cells/english/java/excel-import-export/how-to-export-excel-sheet-to-powerpoint-with-aspose-cells-in/)
- [Cách xuất shape từ Excel sang PowerPoint bằng Java](/cells/english/java/integration-interoperability/how-to-export-shape-from-excel-to-powerpoint-using-java/)