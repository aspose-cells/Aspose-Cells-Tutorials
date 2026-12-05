---
date: '2026-12-05'
description: Tìm hiểu cách thêm slicer vào Excel và làm mới nó bằng Aspose.Cells for
  Java, bao gồm thiết lập Maven, tùy chỉnh slicer và làm mới động.
keywords:
- how to add slicer
- customize excel slicer
- maven aspose cells
- refresh excel slicer
- dynamic excel slicer
lastmod: '2026-12-05'
og_description: Tìm hiểu cách thêm slicer vào Excel và làm mới nó bằng Aspose.Cells
  for Java. Hướng dẫn bao gồm thiết lập phụ thuộc Maven, tùy chỉnh slicer và các bước
  làm mới động.
og_image_alt: Step‑by‑step guide for adding and refreshing Excel slicers with Aspose.Cells
  Java SDK
og_title: Cách thêm slicer vào Excel bằng Aspose.Cells for Java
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
title: Cách thêm slicer vào Excel bằng Aspose.Cells for Java
url: /vi/java/advanced-features/customize-slicers-excel-aspose-cells-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Làm chủ tùy chỉnh slicer trong Excel với Aspose.Cells cho Java

## Giới thiệu

Khi bạn cần cung cấp cho người dùng cuối một cách trực quan để lọc các bảng dữ liệu lớn, **thêm slicer vào Excel** là giải pháp trực quan nhất. Trong nhiều báo cáo doanh nghiệp, slicer phải được tạo, đặt vị trí và làm mới tự động để sổ làm việc luôn phản ánh dữ liệu mới nhất. Hướng dẫn này sẽ cho bạn biết **cách thêm slicer vào Excel** và giữ cho nó đồng bộ bằng Aspose.Cells cho Java. Bạn sẽ thấy mọi thứ từ cài đặt phụ thuộc Maven đến việc lưu sổ làm việc, cùng các mẹo thực tiễn cho các kịch bản báo cáo thực tế.

**Bạn sẽ học**

- Cài đặt và cấu hình gói Aspose.Cells Maven
- Tạo slicer, đặt kích thước, tiêu đề và vị trí
- Làm mới slicer một cách lập trình sau khi dữ liệu thay đổi
- Tối ưu hiệu suất cho sổ làm việc lớn

Sẵn sàng biến các bảng điều khiển Excel của bạn thành tương tác? Hãy bắt đầu.

## Câu trả lời nhanh
- **Mục tiêu chính là gì?** Thêm slicer vào Excel và làm mới giao diện của nó một cách lập trình.  
- **Thư viện nào cung cấp API?** Aspose.Cells cho Java (có sẵn qua Maven).  
- **Tôi có cần giấy phép cho môi trường sản xuất không?** Có — cần giấy phép thương mại; bản dùng thử miễn phí đủ cho việc đánh giá.  
- **Các phiên bản Java nào được hỗ trợ?** JDK 8 hoặc cao hơn.  
- **Tôi có thể sử dụng trong dự án Maven không?** Chắc chắn — chỉ cần thêm phụ thuộc Aspose.Cells như dưới đây.

## “Thêm slicer vào Excel” là gì?

Slicer là một điều khiển dạng nút tương tác cho phép người dùng lọc dữ liệu bảng chỉ bằng một cú nhấp. Thêm slicer vào Excel cung cấp cho người dùng cuối một cách trực quan để cắt và lọc dữ liệu mà không cần mở hộp thoại lọc. **Aspose.Cells cho phép bạn tạo và định dạng slicer hoàn toàn bằng mã Java**, rất phù hợp cho việc tạo báo cáo tự động và xử lý hàng loạt.

## Tại sao tùy chỉnh slicer với Aspose.Cells?

Bạn nên tùy chỉnh slicer khi cần **kiểm soát lập trình đầy đủ**, đồng nhất thương hiệu, và **cập nhật động**. Aspose.Cells hỗ trợ **hơn 50 định dạng tệp** và có thể xử lý sổ làm việc với **hơn 1 triệu hàng** mà không cần tải toàn bộ tệp vào bộ nhớ, làm cho nó lý tưởng cho các quy trình báo cáo quy mô lớn. Slicer được tùy chỉnh còn cho phép bạn:

- Căn chỉnh màu sắc và phông chữ với hướng dẫn phong cách công ty  
- Đặt slicer chính xác trên worksheet để có bố cục tinh tế  
- Tự động làm mới slicer sau khi dữ liệu được làm mới, giữ cho bảng điều khiển luôn chính xác  

## Yêu cầu trước

1. **Java Development Kit** – JDK 8 hoặc mới hơn đã được cài đặt.  
2. **Maven** – để quản lý phụ thuộc (hoặc Gradle nếu bạn thích).  
3. **Aspose.Cells cho Java** – có thể là bản dùng thử miễn phí hoặc phiên bản có giấy phép.  
4. **Kiến thức cơ bản về Java** – bạn nên thoải mái tạo dự án Maven và chạy các ứng dụng Java.

## Cài đặt Aspose.Cells cho Java

### Phụ thuộc Maven Aspose.Cells

Thêm đoạn mã sau vào file `pom.xml` của bạn trong phần tử `<dependencies>`:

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

### Cấu hình Gradle

Nếu bạn sử dụng Gradle, đặt dòng này vào file `build.gradle` của bạn:

```groovy
implementation 'com.aspose:aspose-cells:25.3:jdk17'
```

```gradle
compile(group: 'com.aspose', name: 'aspose-cells', version: '25.3')
```

### Đăng ký giấy phép

Bắt đầu với **bản dùng thử miễn phí** của Aspose.Cells để khám phá các tính năng:

- [Bản dùng thử miễn phí](https://releases.aspose.com/cells/java/)  

Đối với môi trường sản xuất, mua giấy phép hoặc yêu cầu giấy phép tạm thời:

- [Mua giấy phép](https://purchase.aspose.com/buy)  
- [Giấy phép tạm thời](https://purchase.aspose.com/temporary-license/)

### Khởi tạo cơ bản

Sau khi thêm phụ thuộc, bạn có thể bắt đầu làm việc với sổ làm việc. Bước đầu tiên là tạo một đối tượng `License` (nếu bạn có tệp giấy phép) và sau đó tải một workbook:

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

## Cách thêm slicer vào Excel với Aspose.Cells cho Java

Tải workbook, xác định bảng mà bạn muốn lọc, sau đó gọi API tạo slicer. Câu trả lời ngắn gọn này giải thích các bước cốt lõi trong hai dòng mã: khởi tạo đối tượng `Slicer` với tên cột mục tiêu và thêm nó vào worksheet. Sau đó bạn có thể điều chỉnh các thuộc tính hiển thị của nó.

### Tải và truy cập workbook của bạn

`Workbook` là đối tượng cấp cao nhất của Aspose.Cells đại diện cho một tệp Excel duy nhất trong bộ nhớ. Khi bạn có một thể hiện `Workbook`, bạn có thể làm việc với các worksheet, table và slicer của nó.

```java
// Load sample Excel file containing a table.
Workbook workbook = new Workbook("sampleCreateSlicerToExcelTable.xlsx");

// Access first worksheet.
Worksheet worksheet = workbook.getWorksheets().get(0);
```

### Thêm và tùy chỉnh slicer

Lớp `Slicer` cung cấp các phương thức để tạo slicer, đặt vị trí, kích thước, tiêu đề và khả năng hiển thị. Dưới đây là quy trình điển hình:

1. Lấy `Worksheet` chứa bảng.  
2. Gọi `worksheet.getSlicers().add()` với tên bảng và cột bạn muốn lọc.  
3. Điều chỉnh các thuộc tính như `setTop`, `setLeft`, `setHeight`, `setWidth`, và `setTitle`.  

```java
// Access the first table in the worksheet.
ListObject table = worksheet.getListObjects().get(0);

// Add a slicer for the first column.
int idx = worksheet.getSlicers().add(table, 0, "H5");
Slicer slicer = worksheet.getSlicers().get(idx);
```

#### Vị trí

Bạn có thể kiểm soát vị trí xuất hiện của slicer bằng cách đặt tọa độ trên‑trái (đơn vị point). Ví dụ, `slicer.setTop(50); slicer.setLeft(300);` sẽ đặt slicer cách mép trên 50 point và cách mép trái 300 point của worksheet.

```java
slicer.setPlacement(PlacementType.FREE_FLOATING); // Free-floating placement
```

#### Kích thước và tiêu đề

Diện tích hiển thị của slicer được xác định bởi chiều cao và chiều rộng. Sử dụng `slicer.setHeight(150); slicer.setWidth(200);` để làm cho nó đủ lớn cho việc nhấp chuột dễ dàng. Tiêu đề, hiển thị phía trên các nút, có thể được đặt bằng `slicer.setTitle("Region");` để cung cấp cho người dùng chỉ dẫn rõ ràng về những gì slicer điều khiển.

```java
slicer.setRowHeightPixel(50);
slicer.setWidthPixel(500);
slicer.setTitle("Aspose");
slicer.setAlternativeText("Alternate Text");
```

#### Khả năng hiển thị và khóa

Nếu bạn cần ẩn slicer tạm thời hoặc ngăn người dùng di chuyển nó, gọi `slicer.setVisible(false);` hoặc `slicer.setLocked(true);` tương ứng. Các thuộc tính này hữu ích khi tạo báo cáo sau này được phân phối dưới dạng tệp chỉ đọc.

```java
slicer.setPrintable(false); // Do not include slicer in prints
slicer.setLocked(false);    // Allow edits to the slicer
```

## Cách làm mới slicer trong Excel

Sau khi bạn sửa đổi dữ liệu hoặc thay đổi thuộc tính của slicer, bạn phải **làm mới slicer trong Excel** để giao diện phản ánh trạng thái mới nhất. Gọi `slicer.refresh();` trên mỗi slicer bạn đã thay đổi. Phương thức duy nhất này sẽ tính lại các nút lọc và cập nhật bảng liên kết mà không cần người dùng mở Excel.

```java
slicer.refresh();
```

## Lưu workbook của bạn

Khi mọi tùy chỉnh đã hoàn tất, lưu workbook ở định dạng mong muốn. Aspose.Cells có thể ghi ra XLSX, XLS, CSV, PDF và nhiều định dạng khác. Sử dụng `workbook.save("output.xlsx", SaveFormat.XLSX);` để tạo tệp Excel tiêu chuẩn giữ lại chức năng slicer.

```java
workbook.save("outputChangeSlicerProperties.xlsx", SaveFormat.XLSX);
```

## Ứng dụng thực tiễn

Việc tùy chỉnh slicer tỏa sáng trong một số kịch bản thực tế:

1. **Cổng phân tích dữ liệu** – Cung cấp cho nhà phân tích các bộ lọc một cú nhấp phản ánh mô hình dữ liệu nền.  
2. **Quy trình báo cáo tự động** – Tạo các bảng điều khiển hàng ngày, trong đó slicer đã được đặt sẵn vị trí và tiêu đề cho người quản lý.  
3. **Bảng điều khiển Excel nhúng** – Khi tệp Excel được nhúng trong SharePoint hoặc Teams, slicer cho phép người dùng khám phá dữ liệu mà không rời khỏi ứng dụng chủ.

## Các cân nhắc về hiệu suất

Khi xử lý sổ làm việc lớn hoặc nhiều slicer, hãy ghi nhớ các thực hành tốt sau:

- **Quản lý bộ nhớ** – Giải phóng các đối tượng workbook (`workbook.dispose();`) ngay khi bạn hoàn thành để giải phóng bộ nhớ gốc.  
- **Cập nhật thuộc tính hàng loạt** – Thay đổi tất cả thuộc tính slicer trước, sau đó gọi `refresh()` một lần để tránh tính toán lại lặp lại.  
- **Làm mới có chọn lọc** – Chỉ làm mới những slicer có dữ liệu nền thay đổi; điều này giảm mức sử dụng CPU lên tới 40 % trong các kịch bản tải nặng.

## Câu hỏi thường gặp

**Q:** Nếu tôi gặp lỗi khi thêm slicer thì sao?  
**A:** Kiểm tra xem worksheet có chứa một bảng Excel hợp lệ (ListObject) không. API slicer chỉ hoạt động với các bảng, không phải các vùng dữ liệu thô.

**Q:** Tôi có thể thay đổi slicer một cách động dựa trên đầu vào của người dùng không?  
**A:** Có — hiển thị một giao diện đơn giản (ví dụ, hộp thoại Java Swing) để thu thập các giá trị lọc, sau đó gọi `slicer.setSelectedItems(...)` và tiếp theo `slicer.refresh();`.

**Q:** Những sai lầm phổ biến khi tùy chỉnh slicer là gì?  
**A:** Quên gọi `slicer.refresh()` sau khi thay đổi thuộc tính sẽ dẫn đến giao diện lỗi thời. Ngoài ra, sử dụng tên cột có ký tự đặc biệt có thể cần escape.

**Q:** Làm thế nào để xử lý các tệp Excel lớn với nhiều slicer?  
**A:** Sử dụng API streaming của Aspose.Cells (`WorkbookFactory.create(InputStream, LoadOptions)`) để chỉ tải các phần cần thiết, và làm mới slicer một cách có chọn lọc.

**Q:** Có sẵn hỗ trợ nếu tôi cần giúp đỡ không?  
**A:** Chắc chắn — truy cập [Diễn đàn hỗ trợ Aspose](https://forum.aspose.com/c/cells/9) để được trợ giúp từ đội ngũ sản phẩm và cộng đồng.

## Tài nguyên
- **Tài liệu:** [Tài liệu Aspose.Cells Java](https://reference.aspose.com/cells/java/)  
- **Tải xuống:** [Bản phát hành Aspose.Cells Java](https://releases.aspose.com/cells/java/)  
- **Mua và cấp phép:** [Mua Aspose Cells](https://purchase.aspose.com/buy)  
- **Dùng thử & giấy phép:** [Bản dùng thử miễn phí](https://releases.aspose.com/cells/java/) | [Giấy phép tạm thời](https://purchase.aspose.com/temporary-license/)

Khởi đầu hành trình làm chủ việc tùy chỉnh slicer trong Excel với Aspose.Cells cho Java, và nâng tầm các bản trình bày dữ liệu của bạn lên một cấp độ mới!

---

**Last Updated:** 2026-12-05  
**Tested With:** Aspose.Cells 25.3 for Java  
**Author:** Aspose

## Hướng dẫn liên quan

- [Lưu tệp Excel Java & Cập nhật Slicer bằng Aspose.Cells cho Java](/cells/java/advanced-features/update-slicers-java-excel-aspose-cells/)
- [Cách làm mới Workbook Excel trong Java bằng Aspose Cells](/cells/java/calculation-engine/how-to-refresh-excel-workbooks-in-java-using-aspose-cells/)
- [Cách sử dụng Aspose.Cells cho Java – Thêm nút vào Excel](/cells/java/automation-batch-processing/create-excel-workbook-button-aspose-cells-java/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}