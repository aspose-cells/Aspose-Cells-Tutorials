---
category: general
date: 2026-12-28
description: Xuất Excel sang PPTX bằng Aspose.Cells trong C#. Tìm hiểu cách chuyển
  đổi một bảng tính Excel sang PowerPoint với các hình dạng có thể chỉnh sửa trong
  vài phút.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to pptx
- convert excel worksheet to powerpoint
- how to export excel as powerpoint
- generate pptx from excel
language: vi
lastmod: 2026-12-28
og_description: Xuất Excel sang PPTX với Aspose.Cells trong C#. Hướng dẫn này sẽ chỉ
  cho bạn cách chuyển đổi một bảng tính Excel sang PowerPoint, giữ nguyên các hình
  dạng có thể chỉnh sửa và bố cục.
og_image_alt: Screenshot of a PowerPoint slide generated from an Excel sheet using
  Aspose.Cells
og_title: Xuất Excel sang PPTX – hướng dẫn C# hoàn chỉnh cho nhà phát triển
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  headline: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  name: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  steps:
  - name: '**Create a new console project**'
    text: '**Create a new console project**'
  - name: '**Add the required NuGet packages**'
    text: '**Add the required NuGet packages**'
  - name: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
    text: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
  - name: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
    text: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
  - name: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
    text: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
  - name: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
    text: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
  type: HowTo
tags:
- Aspose.Cells
- C#
- PowerPoint automation
title: Xuất Excel sang PPTX bằng Aspose.Cells – hướng dẫn từng bước
url: /vi/net/converting-excel-files-to-other-formats/export-excel-to-pptx-with-aspose-cells-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Xuất Excel sang PPTX với Aspose.Cells – hướng dẫn từng bước

Nếu bạn cần **export Excel to PPTX**, hướng dẫn này sẽ chỉ cho bạn cách thực hiện với Aspose.Cells trong C#. Cho dù bạn muốn *convert an Excel worksheet to PowerPoint* cho một bộ tài liệu bán hàng hoặc nhúng dữ liệu trực tiếp vào bản trình bày, các bước sau sẽ giúp bạn tạo một tệp PPTX giữ lại các hộp văn bản và hình dạng có thể chỉnh sửa.

Bạn sẽ học cách cấu hình các tùy chọn xuất, xác định vùng worksheet, và tạo một slide trông giống hệt phạm vi nguồn. Hướng dẫn cũng đề cập đến các vấn đề thường gặp, như giữ khả năng chỉnh sửa hình dạng và vừa vặn các phạm vi lớn trên một slide duy nhất. Khi kết thúc, bạn sẽ có thể **generate PPTX from Excel** trong bất kỳ ứng dụng .NET nào.

## Yêu cầu trước

* .NET 6.0 (hoặc .NET Framework 4.7.2+) đã được cài đặt  
* Một bản sao có giấy phép của **Aspose.Cells** và **Aspose.Slides** (bản đánh giá miễn phí hoạt động để thử nghiệm)  
* Một IDE như Visual Studio 2022 hoặc VS Code với phần mở rộng C#  
* Một tệp Excel (`input.xlsx`) chứa dữ liệu và các hình dạng bạn muốn xuất  

> **Pro tip:** Giữ workbook Excel của bạn trong cùng thư mục với dự án để tránh các vấn đề giải quyết đường dẫn trong quá trình phát triển.

## Xuất Excel sang PPTX – thiết lập dự án

1. **Tạo một dự án console mới**  

   ```bash
   dotnet new console -n ExcelToPptxDemo
   cd ExcelToPptxDemo
   ```

2. **Thêm các gói NuGet cần thiết**  

   ```bash
   dotnet add package Aspose.Cells
   dotnet add package Aspose.Slides
   ```

3. **Sao chép `input.xlsx`** vào thư mục gốc của dự án hoặc một thư mục `data` riêng.  

   Cấu trúc tệp của bạn nên trông như sau:

   ```
   ExcelToPptxDemo/
   ├─ Program.cs
   ├─ input.xlsx
   └─ ExcelToPptxDemo.csproj
   ```

## Bước 1: Tải workbook Excel chứa các hình dạng

Dòng mã đầu tiên mở workbook. Aspose.Cells đọc tệp mà không cần cài đặt Microsoft Office.

```csharp
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

// Load the workbook
Workbook workbook = new Workbook("input.xlsx");
```

*Tại sao điều này quan trọng:* Việc tải workbook cho phép bạn truy cập vào worksheets, charts và bất kỳ đối tượng vẽ nào (shapes, text boxes) mà bạn muốn giữ khả năng chỉnh sửa trong PowerPoint.

## Bước 2: Cấu hình các tùy chọn xuất để giữ các hình dạng có thể chỉnh sửa

Khi convert Excel to PowerPoint, bạn thường muốn các shapes vẫn có thể chỉnh sửa; nếu không chúng sẽ trở thành hình ảnh tĩnh. Lớp `ImageOrPrintOptions` cho phép bạn kiểm soát hành vi này.

```csharp
// Configure export options
ImageOrPrintOptions exportOptions = new ImageOrPrintOptions
{
    SaveFormat = SaveFormat.Pptx,          // Target format
    ExportEditableShapes = true            // Preserve TextBox/Shape editability
};
```

*Tại sao điều này quan trọng:* Thiết lập `ExportEditableShapes = true` đảm bảo slide PPTX tạo ra chứa các shape gốc của PowerPoint, không phải hình ảnh đã được làm phẳng. Điều này rất quan trọng đối với những người dự định chỉnh sửa slide sau khi xuất.

## Bước 3: Xác định vùng worksheet để xuất và vừa vặn vào một slide duy nhất

Bạn có thể export toàn bộ sheet hoặc một phạm vi cụ thể. Ở đây chúng tôi thiết lập khu vực in (`A1:G20`) và buộc nội dung vừa vặn trên một slide.

```csharp
// Choose the first worksheet
Worksheet sheet = workbook.Worksheets[0];

// Define the printable area (adjust as needed)
sheet.PageSetup.PrintArea = "A1:G20";

// Fit the range to a single slide (1 page wide, 1 page tall)
sheet.PageSetup.FitToPages(1, 1);
```

*Tại sao điều này quan trọng:* `PrintArea` giới hạn việc xuất chỉ trong các ô bạn quan tâm, trong khi `FitToPages(1, 1)` thu phóng nội dung để nó không tràn sang các slide bổ sung. Đây là yêu cầu phổ biến khi bạn *how to export Excel as PowerPoint* cho một bản trình bày ngắn gọn.

## Bước 4: Xuất phạm vi dưới dạng slide PPTX

Bây giờ chúng ta gọi phương thức `ExportToImage` trên bộ sưu tập `Cells` của worksheet. Mặc dù tên phương thức đề cập đến “image”, nó vẫn tuân theo `SaveFormat` mà chúng ta đã thiết lập và có thể tạo ra tệp PPTX.

```csharp
// Export the defined range to PPTX
sheet.Cells.ExportToImage(
    startRow: 0,
    startColumn: 0,
    totalRows: sheet.Cells.MaxDataRow + 1,
    totalColumns: sheet.Cells.MaxDataColumn + 1,
    exportOptions,
    "output.pptx");
```

*Tại sao điều này quan trọng:* `ExportToImage` đọc ma trận ô, render nó bằng các tùy chọn chúng ta đã cấu hình, và ghi một slide PowerPoint hoàn toàn có thể chỉnh sửa vào `output.pptx`. Phương thức tự động tạo một slide cho mỗi cấu hình page‑setup, vì vậy với `FitToPages(1,1)` bạn sẽ nhận được đúng một slide.

### Kết quả mong đợi

Mở `output.pptx` trong Microsoft PowerPoint:

* Slide phản chiếu bố cục của `A1:G20` từ tệp Excel gốc.  
* Tất cả các text boxes, shapes và charts xuất hiện dưới dạng đối tượng PowerPoint gốc, sẵn sàng cho việc chỉnh sửa tiếp theo.  
* Không mất định dạng—phông chữ, màu sắc và viền được giữ nguyên.

## Bước 5: Xác minh khả năng chỉnh sửa và khắc phục các vấn đề thường gặp

1. **Check shape editability** – Nhấp chuột phải vào một shape trong PowerPoint và chọn **Edit Text**. Nếu tùy chọn này có sẵn, việc xuất đã thành công.  
2. **Missing shapes** – Đảm bảo các shape trong Excel gốc không được nhóm với hình ảnh; các đối tượng được nhóm có thể được render thành một hình ảnh duy nhất.  
3. **Large ranges** – Nếu nội dung trông chật chội, tăng khu vực in hoặc điều chỉnh `FitToPages` thành `(2,1)` để trải rộng trên hai slide theo chiều ngang.  

> **Pro tip:** Khi bạn *generate PPTX from Excel* cho một mẫu công ty, hãy đặt lề trang của worksheet sao cho khớp với cài đặt lề của slide. Điều này giảm nhu cầu phải di chuyển thủ công sau này.

## Ví dụ hoàn chỉnh hoạt động

Dưới đây là tệp `Program.cs` đầy đủ mà bạn có thể sao chép, dán và chạy trực tiếp.



## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây bao gồm các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoạt động đầy đủ với các giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Sao chép bảng pivot và xuất Excel sang PPTX với Aspose.Cells](/cells/english/net/converting-excel-files-to-other-formats/copy-pivot-table-and-export-excel-to-pptx-with-aspose-cells/)
- [Xuất Workbook và Thuộc tính Worksheet của Excel sang HTML bằng Aspose.Cells cho .NET](/cells/english/net/workbook-operations/export-excel-properties-to-html-aspose-cells-net/)
- [Cách xuất Excel sang HTML với Đường lưới bằng Aspose.Cells cho .NET](/cells/english/net/workbook-operations/export-excel-to-html-grid-lines-aspose-cells-net/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}