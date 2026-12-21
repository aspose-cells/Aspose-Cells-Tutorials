---
category: general
date: 2026-12-20
description: Sử dụng hàm EXPAND trong Excel với Java để xây dựng công thức mảng động
  — hướng dẫn từng bước cho tự động hóa Excel.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- use expand function in excel
- Aspose.Cells Java
- Excel dynamic array
- Java Excel automation
- EXPAND formula example
- calculate formulas programmatically
language: vi
lastmod: 2026-12-20
og_description: Sử dụng hàm expand trong Excel với Java để tạo mảng động. Tìm hiểu
  quy trình đầy đủ, từ việc tạo workbook đến đánh giá công thức.
og_image_alt: Screenshot of Java code creating an Excel workbook that uses the EXPAND
  function
og_title: Sử dụng hàm EXPAND trong Excel với Java – hướng dẫn lập trình đầy đủ
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Use expand function in Excel with Java to build dynamic array formulas—step‑by‑step
    guide for Excel automation.
  headline: How to use expand function in Excel with Java and Aspose.Cells
  type: TechArticle
tags:
- Excel
- Java
- Aspose.Cells
title: How to use expand function in Excel with Java and Aspose.Cells
url: /vi/java/formulas-functions/how-to-use-expand-function-in-excel-with-java-and-aspose-cel/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách sử dụng hàm expand trong Excel với Java và Aspose.Cells

Nếu bạn cần **sử dụng hàm expand trong Excel** khi tạo bảng tính từ Java, hướng dẫn này sẽ cho bạn các bước chính xác. Bạn sẽ thấy cách tạo một workbook, chèn công thức mảng động `EXPAND`, buộc tính toán và đọc kết quả — tất cả đều với Aspose.Cells cho Java.

Bài hướng dẫn bao gồm mọi thứ cần thiết để tự động hoá các công thức Excel, vì vậy bạn có thể nhúng các mảng động vào báo cáo, bảng điều khiển, hoặc quy trình xử lý dữ liệu mà không cần can thiệp thủ công.

## Yêu cầu trước

* Cài đặt Java 17 hoặc phiên bản mới hơn.
* Maven hoặc Gradle để quản lý phụ thuộc.
* Giấy phép Aspose.Cells cho Java hợp lệ (hoặc phiên bản dùng thử để thử nghiệm).
* Kiến thức cơ bản về cú pháp Java và công thức Excel.

Các phần sau giả định một dự án Maven tiêu chuẩn.

## Bước 1: Thêm Aspose.Cells vào dự án của bạn

Thêm phụ thuộc Aspose.Cells vào tệp `pom.xml` của bạn (hoặc mục tương đương trong Gradle). Thư viện này cung cấp các lớp `Workbook` và `Worksheet` sẽ được sử dụng sau.

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest stable version -->
</dependency>
```

> **Mẹo chuyên nghiệp:** Giữ thư viện luôn cập nhật; các phiên bản mới hơn bổ sung hỗ trợ cho các hàm Excel mới nhất, bao gồm `EXPAND`.

## Bước 2: Tạo một workbook mới và chọn worksheet đầu tiên

Dòng mã đầu tiên tạo một workbook trống. Aspose.Cells tự động thêm một worksheet mặc định, bạn có thể lấy nó bằng chỉ số 0.

```java
import com.aspose.cells.*;

public class ExpandFunctionDemo {
    public static void main(String[] args) throws Exception {
        // Step 2: Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();               // creates an empty .xlsx file in memory
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

Tạo workbook trong bộ nhớ có nghĩa là bạn không chạm tới hệ thống tệp cho đến khi lưu một cách rõ ràng, giúp tăng tốc các bài kiểm tra đơn vị và xử lý phía máy chủ.

## Bước 3: Điền giá trị vào ô nguồn (B1) mà hàm EXPAND sẽ tham chiếu

`EXPAND` cần một giá trị nguồn. Trong ví dụ này, chúng ta đặt số **42** vào ô **B1**. Bạn có thể thay thế giá trị này bằng tham chiếu tới một phạm vi khác, một công thức, hoặc một phạm vi có tên.

```java
        // Populate source cell B1 with a sample value
        worksheet.getCells().get("B1").putValue(42);
```

> **Tại sao điều này quan trọng:** Hàm `EXPAND` mở rộng *giá trị* của B1 thành một mảng lớn hơn; nếu B1 chứa công thức trả về một phạm vi, `EXPAND` sẽ lan truyền phạm vi đó thay vì chỉ giá trị.

## Bước 4: Đặt công thức EXPAND vào A1

Bây giờ chèn công thức mảng động `EXPAND`. Cú pháp `=EXPAND(B1,5,3)` yêu cầu Excel tạo một mảng **5 hàng x 3 cột** lặp lại giá trị từ B1.

```java
        // Step 4: Set a formula that expands the range of B1 to a 5‑row by 3‑column array
        worksheet.getCells().get("A1").setFormula("=EXPAND(B1,5,3)");
```

Hàm `EXPAND` là một phần của họ mảng động của Excel được giới thiệu trong Office 365. Aspose.Cells phiên bản 24.9+ phân tích và đánh giá nó mà không cần một phiên bản Excel đang chạy.

## Bước 5: Buộc tính toán tất cả các công thức

Aspose.Cells **không** tự động tính toán các công thức khi bạn đặt chúng. Bạn phải gọi engine tính toán một cách rõ ràng.

```java
        // Step 5: Force calculation of all formulas in the workbook
        workbook.calculateFormula();
```

Gọi `calculateFormula()` đảm bảo kết quả `EXPAND` được hiện thực trong các ô worksheet, cho phép truy cập qua API.

## Bước 6: Lấy các giá trị mảng đã mở rộng

Sau khi tính toán, mỗi ô trong vùng mở rộng chứa giá trị nguồn được lặp lại. Bạn có thể đọc bất kỳ ô nào; ví dụ này đọc ô trên‑trái **A1**.

```java
        // Step 6: Retrieve and display the result of the formula in A1
        String result = worksheet.getCells().get("A1").getStringValue();
        System.out.println("A1 = " + result); // Expected output: A1 = 42

        // Optionally, iterate over the whole 5x3 block to verify the expansion
        for (int row = 0; row < 5; row++) {
            for (int col = 0; col < 3; col++) {
                String cellRef = new CellArea(row, col).format(new Style()));
                // Simpler: use cell name conversion
                String address = CellsHelper.cellIndexToName(row, col);
                String value = worksheet.getCells().get(address).getStringValue();
                System.out.print(value + "\t");
            }
            System.out.println();
        }
    }
}
```

**Kết quả đầu ra dự kiến trên console**

```
A1 = 42
42	42	42	
42	42	42	
42	42	42	
42	42	42	
42	42	42	
```

Vòng lặp in ra toàn bộ ma trận 5 × 3, xác nhận rằng hàm `EXPAND` đã sao chép giá trị nguồn qua các kích thước đã yêu cầu.

## Bước 7: Lưu workbook (tùy chọn)

Nếu bạn muốn kiểm tra tệp trong Excel, lưu nó ra đĩa. Tệp đã lưu sẽ hiển thị cùng một mảng đã mở rộng khi mở trong phiên bản Excel mới.

```java
        // Save the workbook for manual inspection
        workbook.save("ExpandFunctionDemo.xlsx");
    }
}
```

Lưu là tùy chọn cho các pipeline tự động; workbook trong bộ nhớ đủ cho các xử lý tiếp theo (ví dụ: stream tới client web).

## Các biến thể phổ biến và trường hợp góc cạnh

| Scenario | How to adapt the code |
|----------|-----------------------|
| **Ô nguồn chứa một phạm vi** | Đặt `B1` thành công thức như `=A10:C12` và giữ nguyên lời gọi `EXPAND`; mảng kết quả sẽ khớp với kích thước của phạm vi nguồn trước khi mở rộng. |
| **Số hàng hoặc cột động** | Thay thế các số cố định bằng tham chiếu ô, ví dụ `=EXPAND(B1, D1, E1)`, trong đó `D1` và `E1` chứa các kích thước mong muốn. |
| **Sử dụng phạm vi có tên** | Định nghĩa một phạm vi có tên trong workbook (`workbook.getNames().add("Source", "Sheet1!B1")`) và tham chiếu nó trong công thức: `=EXPAND(Source,5,3)`. |
| **Mảng lớn** | Đối với các mảng lớn hơn 10 000 ô, tăng ngân sách bộ nhớ của engine tính toán: `workbook.getSettings().setMemorySetting(MemorySetting.MEMORY_PREFERENCE);`. |
| **Lỗi công thức** | Sau `calculateFormula()`, kiểm tra `worksheet.getCells().get("A1").getErrorValue()` để phát hiện lỗi `#VALUE!` hoặc `#SPILL!` có thể phát sinh do không đủ không gian. |

## Mẹo để tự động hoá Excel bằng Java một cách đáng tin cậy

* **Xác thực phiên bản Excel** – `EXPAND` chỉ hoạt động trong Excel 365/2021 hoặc mới hơn. Nếu người dùng mục tiêu có thể dùng các phiên bản cũ, hãy cân nhắc quay lại việc xây dựng mảng thủ công.
* **Cấp giấy phép sớm** – Áp dụng giấy phép Aspose.Cells của bạn trước khi tạo workbook (`License lic = new License(); lic.setLicense("Aspose.Total.Java.lic");`) để tránh dấu nước đánh giá.
* **An toàn đa luồng** – Mỗi thể hiện `Workbook` chỉ được sử dụng trong một luồng. Tái sử dụng thể hiện chỉ trong cùng luồng đó để tránh các điều kiện tranh chấp.
* **Hiệu năng** – Khi xử lý nhiều workbook, tái sử dụng một `CalculationEngine` duy nhất (`workbook.getSettings().setCalculateFormulaEngine(CalculationEngineType.JAVA);`) để giảm chi phí.

## Kết luận

Bây giờ bạn đã biết cách **sử dụng hàm expand trong Excel** từ Java bằng Aspose.Cells. Bài hướng dẫn đã dẫn bạn qua việc tạo workbook, chèn công thức mảng động `EXPAND`, buộc tính toán và đọc các giá trị đã mở rộng. Bằng cách thực hiện các bước này, bạn có thể nhúng các công thức Excel mạnh mẽ vào bất kỳ quy trình báo cáo hoặc xử lý dữ liệu nào dựa trên Java.

Tiếp theo, khám phá các chủ đề liên quan như kỹ thuật **mảng động Excel** (`SEQUENCE`, `FILTER`, `SORT`) và các mẫu **tự động hoá Excel bằng Java** sâu hơn như stream dữ liệu lớn hoặc tích hợp với Apache POI cho các định dạng cũ. Thử nghiệm với các phạm vi nguồn khác nhau, kích thước biến đổi và xử lý lỗi để thành thạo việc tự động hoá công thức Excel trong Java.

## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây bao gồm các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoàn chỉnh với giải thích từng bước để giúp bạn làm chủ các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Mở rộng mảng trong Excel với Java – Hướng dẫn từng bước](/cells/english/java/spreadsheet-automation/expand-array-in-excel-with-java-step-by-step-guide/)
- [Công thức mảng động trong Java: Tạo Excel Workbook và tính toán tất cả công thức](/cells/english/java/calculation-engine/dynamic-array-formulas-in-java-create-excel-workbook-and-cal/)
- [Cách sử dụng SEQUENCE trong Excel Workbook Java – Hướng dẫn từng bước](/cells/english/java/formulas-functions/how-to-use-sequence-in-java-excel-workbook-step-by-step-guid/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}