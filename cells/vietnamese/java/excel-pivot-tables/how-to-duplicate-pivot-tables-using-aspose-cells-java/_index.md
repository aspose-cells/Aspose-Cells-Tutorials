---
category: general
date: 2026-12-02
description: Cách sao chép bảng tổng hợp trong Excel bằng Aspose.Cells Java. Tìm hiểu
  cách sao chép các hàng, giữ nguyên bảng tổng hợp và lưu workbook một cách hiệu quả.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to duplicate pivot
- how to copy rows
- copy rows excel workbook
- copy rows with pivot
- aspose.cells copy rows
language: vi
lastmod: 2026-12-02
og_description: Cách sao chép bảng tổng hợp bằng Aspose.Cells Java. Hãy làm theo hướng
  dẫn từng bước này để sao chép các hàng, giữ nguyên bảng tổng hợp và lưu workbook.
og_image_alt: Screenshot showing how to duplicate pivot tables by copying rows in
  an Excel workbook
og_title: Sao chép bảng tổng hợp trong Excel bằng Aspose.Cells Java
schemas:
- author: Aspose
  dateModified: '2026-12-02'
  description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  headline: How to duplicate pivot tables using Aspose.Cells Java
  type: TechArticle
- description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  name: How to duplicate pivot tables using Aspose.Cells Java
  steps:
  - name: Common variations
    text: '| Variation | Code snippet | When to use | |-----------|--------------|-------------|
      | Copy a different range | `worksheet.getCells().copyRows(5, 10, 50);` | When
      the pivot starts at a later row. | | Preserve original formatting only | `CopyOptions
      options = new CopyOptions(); options.setPasteType('
  - name: 1. Multiple pivot tables on the same sheet
    text: 'If the source range includes more than one pivot, `copyRows` duplicates
      **all** pivots in that range. To copy a single pivot, isolate its range first:'
  - name: 2. Large workbooks
    text: Copying thousands of rows can consume memory. Use `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)`
      to let Aspose.Cells work in a low‑memory mode.
  - name: 3. Preserving formulas that reference the original pivot
    text: 'Formulas that point to the original pivot remain unchanged. If you need
      them to reference the new pivot, adjust the formulas after copying:'
  - name: 4. When the pivot uses an external data source
    text: The duplicated pivot continues to use the same external connection. Ensure
      the connection is still valid, or recreate it using `PivotTable.setDataSource()`.
  - name: 5. Copying rows without a pivot
    text: If the source range does **not** contain a pivot, `copyRows` behaves like
      a normal row copy. This is useful when you want to **copy rows excel workbook**
      for other purposes, such as moving header rows.
  type: HowTo
- questions:
  - answer: Yes. By default Aspose.Cells copies values, formulas, formats, and merged
      cells. Use `CopyOptions` to change this behavior.
    question: Does `copyRows` also copy cell styles?
  - answer: Not directly with `copyRows`. Instead, copy the range to a `Range` object
      and then use `range.copy(anotherWorksheet.getCells())`.
    question: Can I copy rows to a different worksheet?
  - answer: 'The method overwrites existing rows starting at the destination index.
      Clear the target rows first if you need to preserve them. ## Conclusion You
      now know **how to duplicate pivot** tables in an Excel workbook by using Aspose.Cells
      Java’s `copyRows` method {{< /blocks/products/pf/tutorial-page-sect'
    question: What if the destination row already contains data?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
- Pivot tables
title: Cách sao chép bảng tổng hợp bằng Aspose.Cells Java
url: /vi/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách sao chép bảng tổng hợp (pivot) bằng Aspose.Cells Java

Nếu bạn cần **cách sao chép bảng tổng hợp** trong một workbook Excel, hướng dẫn này sẽ cho bạn một giải pháp hoàn chỉnh, sẵn sàng chạy. Bằng cách sao chép các hàng chứa bảng tổng hợp gốc, Aspose.Cells tự động tạo một bản sao bảng tổng hợp ở vị trí mới, giữ nguyên mọi kết nối dữ liệu và định dạng.

Sao chép các hàng trong Excel có thể khó khăn khi có bảng tổng hợp, nhưng Aspose.Cells xử lý logic phạm vi bên dưới cho bạn. Trong các phần sau, bạn sẽ thấy cách **cách sao chép các hàng**, giữ nguyên bảng tổng hợp, và lưu file đã chỉnh sửa — tất cả bằng mã Java thuần.

## Yêu cầu trước

- Java 17 (hoặc mới hơn) đã được cài đặt và cấu hình trong IDE của bạn.  
- Aspose.Cells for Java 23.9 hoặc mới hơn. Bạn có thể tải nó từ [Aspose website](https://purchase.aspose.com/).  
- Một workbook Excel (`input.xlsx`) chứa ít nhất một bảng tổng hợp trên worksheet đầu tiên.  
- Kiến thức cơ bản về cấu trúc dự án Java và quản lý phụ thuộc Maven/Gradle.  

## Bước 1: Tải workbook chứa bảng tổng hợp

Hoạt động đầu tiên là mở workbook nguồn. Aspose.Cells đọc file vào một đối tượng `Workbook`, cho phép bạn truy cập mọi worksheet, ô và bảng tổng hợp.

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");
```

**Tại sao điều này quan trọng:** Việc tải file tạo ra một đại diện trong bộ nhớ, vì vậy các thao tác tiếp theo như **sao chép các hàng có bảng tổng hợp** được thực hiện mà không làm thay đổi file gốc trên đĩa.

## Bước 2: Truy cập worksheet chứa bảng tổng hợp

Hầu hết các workbook đặt bảng tổng hợp trên sheet đầu tiên, nhưng bạn có thể chọn bất kỳ sheet nào bằng chỉ số hoặc tên. Ở đây chúng ta lấy worksheet đầu tiên (`0`‑based index).

```java
        // Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

**Mẹo:** Nếu bạn có nhiều bảng tổng hợp, hãy dùng `worksheet.getPivotTables().get(index)` để chọn một bảng cụ thể trước khi sao chép các hàng.

## Bước 3: Sao chép các hàng 0‑20 để bắt đầu tại hàng 30 (sao chép bảng tổng hợp)

Phương thức `copyRows` sao chép một khối hàng hoàn chỉnh, bao gồm bất kỳ bảng tổng hợp nào được nhúng. Lệnh dưới đây sao chép các hàng 0‑20 và chèn bản sao bắt đầu tại hàng 30.

```java
        // Copy rows 0‑20 to start at row 30.
        // This range copy also duplicates the pivot table within the new area.
        worksheet.getCells().copyRows(0, 20, 30);
```

**Cách hoạt động:**  
- `firstRow` = 0 – chỉ số của hàng đầu tiên cần sao chép (đánh số từ 0).  
- `totalRows` = 20 – số lượng hàng cần sao chép.  
- `newRowIndex` = 30 – hàng bắt đầu của đích.  

Vì phạm vi nguồn chứa một bảng tổng hợp, Aspose.Cells tự động tạo một định nghĩa bảng tổng hợp mới trong phạm vi đích. Đây là phần cốt lõi của **cách sao chép bảng tổng hợp** mà không cần tạo lại cache bảng tổng hợp một cách thủ công.

### Các biến thể phổ biến

| Biến thể | Code snippet | Khi nào sử dụng |
|-----------|--------------|-----------------|
| Sao chép một phạm vi khác | `worksheet.getCells().copyRows(5, 10, 50);` | Khi bảng tổng hợp bắt đầu ở hàng sau. |
| Chỉ giữ nguyên định dạng gốc | `CopyOptions options = new CopyOptions(); options.setPasteType(PasteType.ALL); worksheet.getCells().copyRows(0, 20, 30, options);` | Nếu bạn cần kiểm soát chi tiết những gì được sao chép. |
| Sao chép nhiều bảng tổng hợp | Loop over `worksheet.getPivotTables()` and call `copyRows` for each pivot’s range. | Workbook có nhiều bảng tổng hợp trên cùng một sheet. |

## Bước 4: Lưu workbook đã chỉnh sửa

Sau khi sao chép, ghi workbook trở lại đĩa. Bạn có thể ghi đè lên file gốc hoặc tạo một file mới.

```java
        // Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Xác minh kết quả:** Mở `output.xlsx` trong Excel. Bạn sẽ thấy bảng tổng hợp gốc không thay đổi, cộng thêm một bảng tổng hợp thứ hai bắt đầu tại hàng 31 (vì các hàng được đánh số từ 0, hàng 30 là hàng thứ 31). Tất cả các trường dữ liệu, bộ lọc và mục tính toán đều được giữ nguyên.

## Ví dụ đầy đủ, có thể chạy được

Kết hợp các phần lại, đây là chương trình hoàn chỉnh bạn có thể dán vào một lớp Java và chạy ngay lập tức:

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");

        // 2️⃣ Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);

        // 3️⃣ Copy rows 0‑20 to start at row 30.
        //    This duplicates the pivot table together with its data.
        worksheet.getCells().copyRows(0, 20, 30);

        // 4️⃣ Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Kết quả mong đợi:**  
- `output.xlsx` chứa bảng tổng hợp gốc ở vị trí ban đầu.  
- Một bảng tổng hợp thứ hai xuất hiện bắt đầu tại hàng 31, sao chép bố cục và nguồn dữ liệu gốc.  

Bây giờ bạn có thể sử dụng bảng tổng hợp đã sao chép để phân tích so sánh, báo cáo các khoảng thời gian khác nhau, hoặc đơn giản là một bản sao lưu.

## Các trường hợp đặc biệt và mẹo thực hành tốt nhất

### 1. Nhiều bảng tổng hợp trên cùng một sheet

Nếu phạm vi nguồn bao gồm hơn một bảng tổng hợp, `copyRows` sẽ sao chép **tất cả** các bảng trong phạm vi đó. Để sao chép một bảng duy nhất, trước tiên hãy tách phạm vi của nó:

```java
int pivotStart = worksheet.getPivotTables().get(0).getRow();
int pivotRows = worksheet.getPivotTables().get(0).getRowCount();
worksheet.getCells().copyRows(pivotStart, pivotRows, newRow);
```

### 2. Workbook lớn

Sao chép hàng nghìn có thể tiêu tốn bộ nhớ. Sử dụng `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` để cho phép Aspose.Cells hoạt động ở chế độ bộ nhớ thấp.

### 3. Giữ công thức tham chiếu tới bảng tổng hợp gốc

Các công thức tham chiếu tới bảng tổng hợp gốc sẽ không thay đổi. Nếu bạn muốn chúng tham chiếu tới bảng tổng hợp mới, hãy điều chỉnh công thức sau khi sao chép:

```java
worksheet.getCells().replace("\\$A\\$1", "$A$31", new ReplaceOptions(ReplaceOptions.REGEX));
```

### 4. Khi bảng tổng hợp sử dụng nguồn dữ liệu bên ngoài

Bảng tổng hợp đã sao chép vẫn tiếp tục sử dụng cùng một kết nối bên ngoài. Đảm bảo kết nối vẫn hợp lệ, hoặc tạo lại bằng `PivotTable.setDataSource()`.

### 5. Sao chép các hàng mà không có bảng tổng hợp

Nếu phạm vi nguồn **không** chứa bảng tổng hợp, `copyRows` hoạt động như sao chép hàng thông thường. Điều này hữu ích khi bạn muốn **sao chép các hàng trong workbook Excel** cho các mục đích khác, chẳng hạn di chuyển các hàng tiêu đề.

## Câu hỏi thường gặp

**H: `copyRows` có sao chép cả kiểu ô không?**  
Đ: Có. Mặc định Aspose.Cells sao chép giá trị, công thức, định dạng và các ô đã hợp nhất. Sử dụng `CopyOptions` để thay đổi hành vi này.

**H: Tôi có thể sao chép các hàng sang một worksheet khác không?**  
Đ: Không trực tiếp bằng `copyRows`. Thay vào đó, sao chép phạm vi vào một đối tượng `Range` rồi dùng `range.copy(anotherWorksheet.getCells())`.

**H: Nếu hàng đích đã có dữ liệu thì sao?**  
Đ: Phương thức sẽ ghi đè lên các hàng hiện có bắt đầu từ chỉ số đích. Hãy xóa các hàng mục tiêu trước nếu bạn muốn giữ chúng.

## Kết luận

Bây giờ bạn đã biết **cách sao chép bảng tổng hợp** trong một workbook Excel bằng phương thức `copyRows` của Aspose.Cells Java

## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây bao gồm các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật đã trình bày trong hướng dẫn này. Mỗi tài nguyên đều có các ví dụ mã hoàn chỉnh kèm giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [How to copy pivot table in Java with Aspose.Cells – step‑by‑step guide](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-table-in-java-with-aspose-cells-step-by-st/)
- [How to copy pivot tables between Excel workbooks in Java](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/)
- [How to Create Pivot Tables in Excel Using Aspose.Cells for Java&#58; A Comprehensive Guide](/cells/english/java/data-analysis/create-pivot-tables-excel-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}