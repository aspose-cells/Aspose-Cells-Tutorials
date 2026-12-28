---
category: general
date: 2026-12-28
description: Cách sao chép phạm vi trong Java với Aspose.Cells. Tìm hiểu cách xuất
  các ô đã chọn, sao chép ô Excel và sao chép dữ liệu bảng tính giữa các workbook.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy range
- export selected cells
- copy excel cells
- copy range between workbooks
- duplicate worksheet data
language: vi
lastmod: 2026-12-28
og_description: Cách sao chép phạm vi trong Java với Aspose.Cells. Hướng dẫn này chỉ
  cho bạn cách xuất các ô đã chọn, sao chép ô Excel và sao chép dữ liệu bảng tính
  sang các workbook khác.
og_image_alt: Screenshot of Java code that copies a range of cells between Excel workbooks
og_title: Cách sao chép phạm vi trong Java – hướng dẫn đầy đủ Aspose.Cells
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
title: Cách sao chép phạm vi trong Java bằng Aspose.Cells – hướng dẫn từng bước
url: /vi/java/range-management/how-to-copy-range-in-java-using-aspose-cells-step-by-step-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách sao chép phạm vi trong Java bằng Aspose.Cells – hướng dẫn từng bước

Nếu bạn cần **how to copy range** trong một ứng dụng Java, hướng dẫn này cung cấp giải pháp sẵn sàng chạy. Bạn sẽ thấy cách xuất các ô đã chọn từ một workbook, sao chép excel cells vào một tệp khác, và giữ nguyên công thức và định dạng.

Ví dụ hoạt động với Aspose.Cells for Java 23.12, phiên bản ổn định mới nhất. Không cần thư viện bên thứ ba nào thêm, và mã chạy trên bất kỳ môi trường Java 11+ nào.

## Yêu cầu trước

* Java 11 hoặc mới hơn đã được cài đặt.
* Maven 3.6+ (hoặc công cụ xây dựng khác) để quản lý các phụ thuộc.
* Một IDE như IntelliJ IDEA hoặc Eclipse – bất kỳ trình soạn thảo nào có thể biên dịch mã Java đều hoạt động.

Thêm phụ thuộc Aspose.Cells vào tệp `pom.xml` của bạn:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.12</version>
    <classifier>jdk17</classifier> <!-- use jdk11 if you run on Java 11 -->
</dependency>
```

> **Mẹo:** Nếu bạn thích Gradle, mục tương đương là `implementation "com.aspose:aspose-cells:23.12"`.

## Cách sao chép phạm vi trong Java (các bước chính)

Quá trình bao gồm ba giai đoạn logic:

1. Tải workbook nguồn.
2. Xác định và sao chép phạm vi mong muốn.
3. Lưu workbook đích.

Mỗi giai đoạn được đóng gói trong một phương thức riêng để bạn có thể tái sử dụng logic trong các dự án lớn hơn.

### Bước 1: Tải workbook nguồn

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    private static Workbook loadSource(String path) throws Exception {
        // Loads the source Excel file from the given file system location.
        return new Workbook(path);
    }
}
```

*Tại sao điều này quan trọng*: Việc tải workbook tạo ra một biểu diễn trong bộ nhớ của tất cả các worksheet, style và công thức. Aspose.Cells phân tích tệp một lần, vì vậy các thao tác tiếp theo diễn ra nhanh chóng.

### Bước 2: Xác định phạm vi bạn muốn xuất các ô đã chọn

```java
private static Range getSourceRange(Workbook source, String address) {
    // Access the first worksheet (index 0) – adjust if you need a different sheet.
    Worksheet sheet = source.getWorksheets().get(0);
    // Create a Range object that covers the address you specify.
    return sheet.getCells().createRange(address);
}
```

Bạn có thể truyền bất kỳ địa chỉ theo kiểu A1 nào, ví dụ `"A1:G20"` hoặc `"B2:D5"`. Phương thức này hoạt động cho **copy excel cells** chứa công thức, vùng hợp nhất hoặc pivot table, bảo tồn các cấu trúc dữ liệu bên dưới.

### Bước 3: Sao chép phạm vi vào một workbook mới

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

Phương thức `copyRange` sao chép **duplicate worksheet data** bao gồm giá trị ô, công thức, định dạng và chú thích. Nếu phạm vi nguồn chứa pivot table, bộ nhớ cache pivot cũng được chuyển, cho phép workbook đích tính lại một cách chính xác.

### Bước 4: Lưu workbook đích

```java
private static void saveDestination(Workbook dest, String outPath) throws Exception {
    // Saves the workbook in XLSX format. You can change the format by using a different extension.
    dest.save(outPath);
}
```

### Ví dụ hoàn chỉnh hoạt động

Kết hợp các phần lại với nhau tạo ra một chương trình ngắn gọn minh họa **copy range between workbooks**:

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

**Kết quả mong đợi**

Chạy chương trình sẽ in ra:

```
Range copied successfully to YOUR_DIRECTORY/copied.xlsx
```

Tệp `copied.xlsx` hiện chứa một worksheet có tên **Copy** với dữ liệu, định dạng và công thức chính xác như trong khối `"A1:G20"` gốc của `source.xlsx`.

## Xử lý các biến thể phổ biến và trường hợp đặc biệt

### Sao chép các ô đã hợp nhất

Các ô đã hợp nhất là một phần của siêu dữ liệu phạm vi. Lệnh `copyRange` tự động tái tạo thông tin hợp nhất. Nếu sau này bạn cần hủy hợp nhất, gọi `destSheet.getCells().unmerge()` trên khu vực tương ứng.

### Bảo tồn định dạng có điều kiện

Các quy tắc định dạng có điều kiện gắn vào phạm vi nguồn sẽ đi cùng với thao tác sao chép. Không cần mã bổ sung, nhưng lưu ý rằng các quy tắc tham chiếu tới phạm vi bên ngoài có thể cần điều chỉnh sau khi sao chép.

### Làm việc với tệp lớn

Khi sao chép phạm vi từ các workbook lớn hơn 100 MB, hãy xem xét bật **memory‑optimized loading**:

```java
LoadOptions opts = new LoadOptions(LoadOptions.XLSX);
opts.setMemorySetting(LoadOptions.MemorySetting.MEMORY_PREFERENCE);
Workbook largeWorkbook = new Workbook("bigfile.xlsx", opts);
```

### Sao chép giữa các định dạng tệp khác nhau

Aspose.Cells hỗ trợ XLS, XLSX, CSV và ODS. Mã giống nhau vẫn hoạt động; chỉ cần thay đổi phần mở rộng tệp trong lời gọi `save`. Đối với xuất CSV, sử dụng `dest.save("out.csv", SaveFormat.CSV);`.

## Câu hỏi thường gặp

**Q: Tôi có thể sao chép một phạm vi trải qua nhiều worksheet không?**  
A: `copyRange` hoạt động trên một worksheet tại một thời điểm. Để sao chép qua các sheet, lặp lại quy trình cho mỗi sheet và điều chỉnh địa chỉ đích cho phù hợp.

**Q: Nếu workbook đích đã chứa dữ liệu thì sao?**  
A: Phương thức `copyRange` sẽ ghi đè lên bất kỳ ô nào đã tồn tại trong khu vực mục tiêu. Nếu bạn cần giữ dữ liệu hiện có, hãy chọn một địa chỉ đích không giao nhau với các ô đã được điền.

**Q: Phương pháp này có giữ các đối tượng biểu đồ liên kết với các ô đã sao chép không?**  
A: Biểu đồ không được sao chép bởi `copyRange`. Để sao chép biểu đồ, bạn phải sao chép toàn bộ worksheet (`sourceWorksheet.copy(destinationWorksheet)`) hoặc tạo lại biểu đồ bằng chương trình.

## Tóm tắt

Bây giờ bạn đã biết **how to copy range** trong Java với Aspose.Cells, cách **export selected cells**, cách **copy excel cells** trong khi bảo tồn công thức và định dạng, và cách **duplicate worksheet data** giữa các workbook. Ví dụ đầy đủ, có thể chạy được có thể được đưa vào bất kỳ dự án Java nào.

## Các bước tiếp theo

* Khám phá **copy range between workbooks** cho toàn bộ sheet bằng cách sử dụng `sourceWorksheet.copy(destinationWorksheet)`.
* Thử xuất phạm vi đã sao chép sang CSV hoặc PDF bằng `SaveFormat.CSV` hoặc `SaveFormat.PDF`.
* Tích hợp logic này vào một dịch vụ web nhận tệp Excel tải lên và trả về workbook đã lọc.

Hãy tự do thử nghiệm với các địa chỉ phạm vi khác nhau, định dạng workbook và chiến lược xử lý lỗi. Nếu bạn gặp trường hợp không được đề cập ở đây, tài liệu tham khảo API của Aspose.Cells cung cấp hướng dẫn chi tiết cho các tùy chọn sao chép nâng cao. Chúc lập trình vui vẻ!

## Bạn Nên Học Gì Tiếp Theo?

Các hướng dẫn sau đây bao gồm các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã đầy đủ hoạt động với các giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [How to copy cells between Excel workbooks in Java](/cells/english/java/workbook-operations/how-to-copy-cells-between-excel-workbooks-in-java/)
- [Create new worksheet and copy Excel range with Aspose.Cells](/cells/english/java/range-management/create-new-worksheet-and-copy-excel-range-with-aspose-cells/)
- [How to export Excel range as image in Java with Aspose.Cells](/cells/english/java/images-shapes/how-to-export-excel-range-as-image-in-java-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}