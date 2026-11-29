---
category: general
date: 2026-11-28
description: Tìm hiểu cách xóa bộ lọc tự động khỏi bảng, sao chép phạm vi vào sổ làm
  việc, xuất biểu đồ sang PowerPoint và lưu sổ làm việc dưới dạng pptx kèm đầy đủ
  ví dụ mã.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from table
- copy range to workbook
- export charts to powerpoint
- save workbook as pptx
language: vi
lastmod: 2026-11-28
og_description: Xóa bộ lọc tự động khỏi bảng, sao chép phạm vi vào sổ làm việc, xuất
  biểu đồ sang Powerpoint và lưu sổ làm việc dưới dạng pptx với mã C# rõ ràng, có
  thể chạy được.
og_image_alt: Code editor showing removal of autofilter from table in a C# Aspose.Cells
  project
og_title: Xóa autofilter khỏi bảng và xuất sổ làm việc chính trong C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to remove autofilter from table, copy range to workbook,
    export charts to Powerpoint, and save workbook as pptx with full code examples.
  headline: How to remove autofilter from table and handle advanced workbook tasks
    in C#
  type: TechArticle
tags:
- Aspose.Cells
- C#
- Excel automation
title: Cách loại bỏ autofilter khỏi bảng và xử lý các tác vụ workbook nâng cao trong
  C#
url: /vi/net/advanced-features/how-to-remove-autofilter-from-table-and-handle-advanced-work/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách xóa autofilter khỏi bảng và thực hiện các tác vụ workbook nâng cao trong C#

Nếu bạn cần **xóa autofilter khỏi bảng** trong một tệp Excel, hướng dẫn này sẽ chỉ cho bạn các bước chính xác bằng cách sử dụng Aspose.Cells cho .NET. Bạn cũng sẽ thấy cách **sao chép vùng dữ liệu sang workbook**, **xuất biểu đồ ra PowerPoint**, và **lưu workbook dưới dạng pptx** trong khi giữ cho các hình dạng có thể chỉnh sửa. Mã hoàn chỉnh, có thể chạy ngay được bao gồm để bạn có thể chèn vào dự án và xem kết quả ngay lập tức.

Làm việc với Excel một cách lập trình thường bao gồm nhiều hành động liên quan—pivot table, biểu đồ, và xử lý SmartMarker. Bài hướng dẫn này bao phủ bốn kịch bản phổ biến, giải thích lý do mỗi bước quan trọng, và nêu bật các trường hợp góc cạnh bạn có thể gặp trong các pipeline tự động thực tế.

## Yêu cầu trước

- .NET 6.0 hoặc mới hơn (mã cũng hoạt động với .NET Framework 4.7+)
- Aspose.Cells cho .NET (phiên bản 25.11 trở lên để sử dụng `ExportEditableTextBoxes`)
- Kiến thức cơ bản về C# và Visual Studio hoặc IDE ưa thích của bạn
- Các workbook mẫu được đặt trong một thư mục bạn kiểm soát (thay `YOUR_DIRECTORY` bằng đường dẫn thực tế của bạn)

---

## Cách xóa autofilter khỏi bảng

Nhiệm vụ đầu tiên là xóa AutoFilter mà người dùng có thể đã áp dụng cho một bảng Excel. Việc xóa nó đảm bảo các quy trình hạ nguồn (ví dụ: xuất dữ liệu hoặc SmartMarker) làm việc trên toàn bộ bộ dữ liệu.

```csharp
using Aspose.Cells;

// Load the workbook that contains the table
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Access the first worksheet and its first table
Worksheet ws = wb.Worksheets[0];
Table table = ws.Tables[0];

// Clear the AutoFilter by setting the property to null
table.AutoFilter = null;

// Save the workbook (optional, to verify the change)
wb.Save("YOUR_DIRECTORY/NoAutoFilter.xlsx");
```

**Tại sao cách này hoạt động:**  
`Table.AutoFilter` chứa định nghĩa bộ lọc. Gán giá trị `null` sẽ xóa hoàn toàn bộ lọc, không chỉ các hàng hiển thị. Cấu trúc bảng vẫn giữ nguyên, vì vậy bất kỳ công thức hay tham chiếu nào vẫn hoạt động.

**Cạm bẫy thường gặp:**  
Nếu bạn gọi `table.AutoFilter.Clear()` thay vì gán thuộc tính thành `null`, giao diện người dùng của bộ lọc sẽ biến mất nhưng đối tượng bộ lọc bên dưới vẫn tồn tại, có thể ảnh hưởng đến các thao tác sau. Luôn gán `null` để xóa hoàn toàn.

---

## Cách sao chép vùng dữ liệu sang workbook trong khi giữ nguyên pivot table

Sao chép một vùng chứa pivot table có thể khó khăn vì cache của pivot phải được liên kết với dữ liệu nguồn. Aspose.Cells xử lý việc này bằng một lời gọi `CopyRange` duy nhất, duy trì tính toàn vẹn của pivot table.

```csharp
using Aspose.Cells;

// Load the source workbook that holds the pivot table
Workbook srcWb = new Workbook("YOUR_DIRECTORY/Source.xlsx");

// Define the range that includes the pivot table (e.g., A1:G20)
Worksheet srcSheet = srcWb.Worksheets[0];
Range srcRange = srcSheet.Cells.CreateRange("A1:G20");

// Create a fresh workbook for the destination
Workbook dstWb = new Workbook();
Worksheet dstSheet = dstWb.Worksheets[0];

// Copy the range; the last parameter 'true' copies all objects, including the pivot
dstSheet.Cells.CopyRange(srcRange, 0, 0, true);

// Save the destination workbook
dstWb.Save("YOUR_DIRECTORY/CopyWithPivot.xlsx");
```

**Tại sao cờ `true` quan trọng:**  
Khi `CopyRange` nhận `true` cho tham số `copyStyle`, nó cũng sao chép các đối tượng nhúng như pivot table, biểu đồ và hình ảnh. Bỏ qua cờ này sẽ tạo ra một bản sao tĩnh không có chức năng pivot.

**Trường hợp góc cạnh:**  
Nếu workbook nguồn sử dụng kết nối dữ liệu ngoại vi cho pivot, hãy đảm bảo đích có quyền truy cập vào cùng nguồn dữ liệu; nếu không pivot sẽ hiển thị lỗi `#REF!`.

---

## Cách xuất biểu đồ ra PowerPoint và giữ cho các hình dạng có thể chỉnh sửa

Xuất một worksheet chứa biểu đồ, textbox hoặc các hình dạng khác sang PowerPoint có thể thực hiện trong một lời gọi duy nhất. Đặt `ExportEditableTextBoxes` sẽ làm cho file PPTX kết quả có thể chỉnh sửa, điều này rất cần thiết cho các chỉnh sửa thiết kế sau này.

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// Load the workbook with charts and shapes
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Configure export options to keep text boxes editable (available from v25.11)
PresentationExportOptions pptOptions = new PresentationExportOptions
{
    ExportEditableTextBoxes = true
};

// Export the first worksheet as an editable PowerPoint file
wb.Save("YOUR_DIRECTORY/EditableShapes.pptx", SaveFormat.Pptx, pptOptions);
```

**Tại sao bạn cần `ExportEditableTextBoxes`:**  
Mặc định, Aspose.Cells chuyển đổi textbox thành hình ảnh, làm khóa nội dung. Bật cờ này sẽ giữ lại các đối tượng vẽ Office gốc, cho phép người dùng cuối chỉnh sửa văn bản trực tiếp trong PowerPoint.

**Mẹo:**  
Nếu bạn có nhiều worksheet cần xuất, hãy lặp qua `wb.Worksheets` và gọi `Save` với một tên tệp duy nhất cho mỗi sheet.

---

## Cách lưu workbook dưới dạng pptx với độ trung thực đầy đủ

Lưu toàn bộ workbook dưới dạng file PPTX hữu ích cho các bài thuyết trình nhanh. Đối tượng `PresentationExportOptions` giống như khi xuất các hình dạng có thể chỉnh sửa cũng kiểm soát độ trung thực chung của quá trình chuyển đổi.

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// Load the source workbook
Workbook wb = new Workbook("YOUR_DIRECTORY/ChartAndShapes.xlsx");

// Use the same options to keep shapes editable
PresentationExportOptions options = new PresentationExportOptions
{
    ExportEditableTextBoxes = true
};

// Save the workbook as PPTX (each worksheet becomes a slide)
wb.Save("YOUR_DIRECTORY/WorkbookAsPresentation.pptx", SaveFormat.Pptx, options);
```

**Kết quả:**  
Mỗi worksheet xuất hiện dưới dạng một slide riêng. Biểu đồ, bảng và hình dạng giữ nguyên định dạng gốc, và bất kỳ textbox nào vẫn có thể chỉnh sửa nhờ `ExportEditableTextBoxes`.

**Khi nào nên dùng:**  
- Tự động tạo slide deck từ các mô hình tài chính  
- Tạo báo cáo thuyết trình mà không cần sao chép‑dán thủ công  

---

## Bonus: Smart Marker – xuất một mảng JSON dưới dạng giá trị ô duy nhất

Đôi khi bạn cần nhúng payload JSON trực tiếp vào một ô để các quy trình hạ nguồn xử lý. Cờ mới `ArrayAsSingle` sẽ xem toàn bộ mảng JSON như một giá trị ô duy nhất thay vì mở rộng thành nhiều hàng.

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarker;

// Prepare JSON data (array of objects)
string json = "[{'Name':'John','Age':30},{'Name':'Anna','Age':28}]";

// Create a new workbook that will host the result
Workbook smartWb = new Workbook();
Worksheet smartSheet = smartWb.Worksheets[0];

// Initialise the SmartMarker processor
SmartMarkerProcessor smProcessor = new SmartMarkerProcessor(smartWb)
{
    Options = { ArrayAsSingle = true }   // Treat the whole array as one cell
};

// Process a template workbook (you can create a template with a Smart Marker placeholder)
smProcessor.Process("YOUR_DIRECTORY/Template.xlsx", json);

// Save the processed workbook
smartWb.Save("YOUR_DIRECTORY/SmartMarkerResult.xlsx");
```

**Tại sao `ArrayAsSingle` hữu ích:**  
Nếu không có cờ này, Aspose.Cells sẽ mở rộng mảng JSON thành nhiều hàng, điều không mong muốn khi bạn chỉ cần chuỗi JSON thô cho các cuộc gọi API hoặc ghi log.

**Xác minh:**  
Mở `SmartMarkerResult.xlsx` và bạn sẽ thấy chuỗi JSON hiển thị trong ô nơi placeholder Smart Marker đã được đặt.

---

## Đầu ra mong đợi và cách xác minh

| Bước | Tệp mong đợi | Cần kiểm tra |
|------|----------------|----------------|
| Xóa autofilter | `NoAutoFilter.xlsx` | Không có dropdown bộ lọc trên bảng; tất cả các hàng đều hiển thị |
| Sao chép vùng | `CopyWithPivot.xlsx` | Pivot table hoạt động và phản ánh cùng dữ liệu nguồn |
| Xuất biểu đồ | `EditableShapes.pptx` | Mở trong PowerPoint → các textbox có thể chọn và chỉnh sửa |
| Lưu dưới dạng PPTX | `WorkbookAsPresentation.pptx` | Mỗi worksheet xuất hiện dưới dạng một slide; biểu đồ giữ định dạng |
| Smart Marker | `SmartMarkerResult.xlsx` | Ô chứa toàn bộ chuỗi mảng JSON |

---

## Kết luận

Bây giờ bạn đã biết cách **xóa autofilter khỏi bảng**, **sao chép vùng dữ liệu sang workbook**, **xuất biểu đồ ra PowerPoint**, và **lưu workbook dưới dạng pptx** bằng Aspose.Cells cho .NET. Các đoạn mã này bao phủ các trường hợp góc cạnh phổ biến—giữ pivot table, giữ textbox có thể chỉnh sửa, và xử lý mảng JSON dưới dạng giá trị ô duy nhất—để bạn có thể tích hợp chúng vào các workflow tự động lớn hơn một cách tự tin.

**Bước tiếp theo**

- Khám phá thêm các tùy chọn trong `PresentationExportOptions` như `ExportChartAsImage` nếu bạn cần biểu đồ rasterized.  
- Kết hợp logic `copy range` với `SmartMarker` để tạo báo cáo mẫu có bao gồm pivot table.  
- Thử nghiệm các overload của `Workbook.Save` để xuất trực tiếp sang PDF hoặc HTML cho báo cáo đa định dạng.

Hãy tự do điều chỉnh các đường dẫn, chỉ mục worksheet và payload JSON sao cho phù hợp với môi trường của bạn. Chúc lập trình vui vẻ!

## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây liên quan chặt chẽ và mở rộng các kỹ thuật đã trình bày trong bài này. Mỗi tài nguyên đều bao gồm mã mẫu đầy đủ và giải thích chi tiết từng bước để giúp bạn làm chủ các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [How to remove autofilter from table in Excel using Java](/cells/english/java/spreadsheet-automation/how-to-remove-autofilter-from-table-in-excel-using-java/)
- [How to copy range from Excel and export it to PowerPoint using Java](/cells/english/java/integration-interoperability/how-to-copy-range-from-excel-and-export-it-to-powerpoint-usi/)
- [How to Save PPTX from Excel – Complete Guide to Export Excel Sheet PowerPoint](/cells/english/java/integration-interoperability/how-to-save-pptx-from-excel-complete-guide-to-export-excel-s/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}