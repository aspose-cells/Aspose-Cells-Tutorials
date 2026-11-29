---
category: general
date: 2026-11-28
description: Nhúng phông chữ vào SVG bằng Aspose.Cells cho .NET và tìm hiểu cách xuất
  Excel sang PowerPoint, lưu sổ làm việc dưới dạng SVG, và điền dữ liệu Excel từ JSON
  trong C#.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- embed fonts in svg
- export excel to powerpoint
- save workbook as svg
- populate excel from json
language: vi
lastmod: 2026-11-28
og_description: Nhúng phông chữ vào SVG với Aspose.Cells cho .NET, sau đó xuất Excel
  sang PowerPoint, lưu workbook dưới dạng SVG và điền dữ liệu Excel từ JSON bằng C#.
og_image_alt: Screenshot showing an SVG file with embedded fonts generated from a
  C# workbook
og_title: Nhúng phông chữ trong SVG và xuất Excel sang PowerPoint – Hướng dẫn C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  headline: Embed fonts in SVG and export Excel to PowerPoint with C#
  type: TechArticle
- description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  name: Embed fonts in SVG and export Excel to PowerPoint with C#
  steps:
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Rendering;'
  - name: Code example
    text: '```csharp using Aspose.Cells;'
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Export;'
  - name: Full walkthrough
    text: '```csharp using Aspose.Cells; using Aspose.Cells.SmartMarkers;'
  type: HowTo
tags:
- Aspose.Cells
- C#
- Excel automation
title: Nhúng phông chữ trong SVG và xuất Excel sang PowerPoint bằng C#
url: /vi/net/converting-excel-files-to-other-formats/embed-fonts-in-svg-and-export-excel-to-powerpoint-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Nhúng phông chữ trong SVG và xuất Excel sang PowerPoint bằng C#

Nếu bạn cần **nhúng phông chữ trong SVG** khi làm việc với các tệp Excel trong C#, hướng dẫn này sẽ cho bạn một giải pháp hoàn chỉnh, từ đầu đến cuối. Bạn cũng sẽ học cách **xuất Excel sang PowerPoint**, **lưu workbook dưới dạng SVG**, và **điền dữ liệu Excel từ JSON** bằng cách sử dụng Aspose.Cells cho .NET.

Những kịch bản này thường gặp khi xây dựng bảng điều khiển báo cáo, tạo đồ họa có thể in được, hoặc tự động hoá các bài thuyết trình dựa trên dữ liệu. Khi kết thúc tutorial, bạn sẽ có bốn mẫu mã có thể chạy được mà bạn có thể đưa vào bất kỳ dự án .NET nào.

## Yêu cầu trước

- .NET 6.0 hoặc phiên bản mới hơn (mã cũng hoạt động với .NET Framework 4.7+)
- Gói NuGet Aspose.Cells cho .NET (`Install-Package Aspose.Cells`)
- Kiến thức cơ bản về C# và cú pháp JSON
- Một IDE như Visual Studio 2022 (bất kỳ trình soạn thảo nào hỗ trợ tệp .cs đều hoạt động)

---

![Ví dụ nhúng phông chữ trong SVG](/images/embed-fonts-svg.png){: .align-center }

*Hình ảnh trên minh họa một tệp SVG chứa dữ liệu phông chữ được nhúng, đảm bảo văn bản hiển thị đúng trên mọi thiết bị.*

## 1. Nhúng phông chữ trong SVG với Aspose.Cells

Việc nhúng phông chữ đảm bảo rằng SVG bạn tạo ra sẽ trông giống hệt trên mọi trình duyệt, ngay cả khi máy đích không có phông chữ gốc. Aspose.Cells cung cấp hai thuộc tính trên `SvgSaveOptions` để thực hiện điều này:

- `EmbedFonts` – bao gồm các tệp phông chữ bên trong SVG.
- `FontVariationSelectors` – thêm hỗ trợ bộ chọn biến thể Unicode (hữu ích cho các script phức tạp).

### Thực hiện từng bước

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// 1️⃣ Create a workbook (or load an existing one)
Workbook workbook = new Workbook();               // starts with a blank workbook
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells["A1"].PutValue("Hello, world!");

// 2️⃣ Configure SVG save options to embed fonts
SvgSaveOptions svgOptions = new SvgSaveOptions
{
    EmbedFonts = true,                     // embed the font data
    FontVariationSelectors = true         // enable variation selector support (v25.9)
};

// 3️⃣ Save the workbook as an SVG file
string svgPath = @"C:\Temp\EmbeddedFont.svg";
workbook.Save(svgPath, svgOptions);
```

**Tại sao nó hoạt động:**  
`EmbedFonts` sao chép các tệp phông chữ được workbook tham chiếu vào phần `<defs>` của SVG. Khi trình duyệt tải tệp, nó đọc các định nghĩa `<font-face>` được nhúng và hiển thị văn bản chính xác như trong Excel. `FontVariationSelectors` đảm bảo các ký tự cần bộ chọn biến thể Unicode (ví dụ: emoji hoặc một số script châu Á) được giữ nguyên.

**Những lỗi thường gặp**

- Workbook nguồn phải sử dụng phông chữ đã được cài đặt trên máy chạy mã; nếu không Aspose sẽ không thể nhúng được.
- Các tệp phông chữ lớn làm tăng kích thước SVG. Chỉ sử dụng những phông chữ thực sự cần thiết.

---

## 2. Lưu workbook dưới dạng SVG (không nhúng phông chữ)

Đôi khi bạn chỉ cần một SVG nhẹ và sẵn sàng dựa vào các phông chữ đã được cài đặt trên trình xem. Lớp `SvgSaveOptions` tương tự cho phép bạn tắt việc nhúng.

### Ví dụ mã

```csharp
using Aspose.Cells;

Workbook wb = new Workbook(@"C:\Data\Sample.xlsx");

// Disable font embedding for a smaller file
SvgSaveOptions opts = new SvgSaveOptions
{
    EmbedFonts = false,
    FontVariationSelectors = false
};

wb.Save(@"C:\Output\Sample.svg", opts);
```

**Kết quả:** `Sample.svg` được tạo chứa các phần tử văn bản thuần mà tham chiếu đến tên họ phông chữ gốc. Nếu trình xem không có những phông chữ đó, văn bản sẽ chuyển sang phông chữ mặc định của hệ thống.

---

## 3. Xuất Excel sang PowerPoint trong khi giữ OLE object có thể chỉnh sửa

Bản trình chiếu PowerPoint thường cần nhúng biểu đồ, bảng hoặc các OLE object khác mà vẫn có thể chỉnh sửa sau khi xuất. `PresentationExportOptions` của Aspose.Cells cung cấp một công tắc duy nhất để giữ lại nội dung OLE.

### Thực hiện từng bước

```csharp
using Aspose.Cells;
using Aspose.Cells.Export;

// Load a workbook that contains an OLE object (e.g., an embedded Word document)
Workbook wb = new Workbook(@"C:\Data\OleObject.xlsx");

// Configure export options to retain OLE objects
PresentationExportOptions pptOptions = new PresentationExportOptions
{
    ExportOleObjects = true   // keep OLE objects editable in the PPTX
};

// Save as PowerPoint presentation
wb.Save(@"C:\Output\ExcelToPpt.pptx", SaveFormat.Pptx, pptOptions);
```

**Giải thích:**  
Khi `ExportOleObjects` là `true`, mỗi OLE object từ worksheet sẽ được chuyển thành một shape PowerPoint gốc giữ lại tệp nhúng gốc. Người dùng có thể nhấp đúp vào shape trong PowerPoint để mở nội dung OLE trong ứng dụng nguồn (Word, Excel, v.v.) và chỉnh sửa trực tiếp.

**Mẹo**

- Kiểm tra xem trình xem PowerPoint mục tiêu có hỗ trợ chỉnh sửa OLE không (PowerPoint desktop có; một số trình xem trực tuyến có thể không).
- Các OLE object lớn làm tăng kích thước PPTX; cân nhắc nén ảnh trước khi nhúng.

---

## 4. Điền dữ liệu Excel từ JSON bằng Smart Marker (master‑detail)

Smart Marker cho phép bạn hợp nhất dữ liệu JSON, XML hoặc DataTable vào mẫu Excel mà không cần viết bất kỳ vòng lặp nào. Tùy chọn `RepeatWorksheet` tạo một worksheet mới cho mỗi bản ghi master, rất phù hợp cho các báo cáo master‑detail như đơn hàng có các mục hàng.

### Hướng dẫn chi tiết

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;

// 1️⃣ Sample JSON representing master records with detail lines
string json = @"
[
  {
    ""OrderId"": 1,
    ""Customer"": ""Acme Corp"",
    ""Lines"": [
      { ""Item"": ""Widget A"", ""Qty"": 2, ""Price"": 9.99 },
      { ""Item"": ""Widget B"", ""Qty"": 1, ""Price"": 19.99 }
    ]
  },
  {
    ""OrderId"": 2,
    ""Customer"": ""Beta Ltd"",
    ""Lines"": [
      { ""Item"": ""Gadget C"", ""Qty"": 5, ""Price"": 4.99 }
    ]
  }
]";

// 2️⃣ Load the Excel template that contains Smart Marker tags
// Example tags in TemplateSheet.xlsx:
//   ${OrderId}   ${Customer}
//   ${Lines.Item}   ${Lines.Qty}   ${Lines.Price}
SmartMarkerProcessor sm = new SmartMarkerProcessor(new Workbook(@"C:\Templates\TemplateSheet.xlsx"));

// Enable worksheet repetition for each master record
sm.Options.RepeatWorksheet = true;

// 3️⃣ Process the JSON and generate the result workbook
sm.Process(json);

// 4️⃣ Save the populated workbook
sm.Workbook.Save(@"C:\Output\MasterDetailResult.xlsx");
```

**Cách hoạt động:**  
Smart Marker quét mẫu để tìm các placeholder được bao quanh bởi `${}`. Khi `RepeatWorksheet` là `true`, bộ xử lý sao chép worksheet mẫu cho mỗi đối tượng JSON cấp cao nhất (mỗi đơn hàng). Trong mỗi sheet được sao chép, mảng `Lines` được mở rộng thành một bảng, tạo ra bố cục master‑detail truyền thống.

**Các trường hợp đặc biệt cần lưu ý**

- Nếu cấu trúc JSON chứa giá trị null, Smart Marker sẽ ghi các ô trống; bạn có thể tùy chỉnh hành vi này bằng `sm.Options.NullValue`.
- Các payload JSON lớn có thể gây tiêu thụ bộ nhớ cao; cân nhắc stream dữ liệu hoặc xử lý theo lô.

---

## 5. Kết hợp tất cả – một dự án mẫu hoàn chỉnh

Dưới đây là một ứng dụng console tối thiểu minh họa bốn kịch bản trong một tệp thực thi. Bạn có thể chạy nó sau khi điều chỉnh các đường dẫn tệp.



## Bạn nên học gì tiếp theo?

Những tutorial sau đây bao quát các chủ đề liên quan chặt chẽ, dựa trên các kỹ thuật đã trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoàn chỉnh với giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Cách nhúng phông chữ trong SVG khi chuyển đổi tệp Excel sang SVG và PowerPoint](/cells/english/net/converting-excel-files-to-other-formats/how-to-embed-fonts-in-svg-when-converting-excel-files-to-svg/)
- [Lưu Excel Workbook dưới dạng PDF với Phông chữ tùy chỉnh bằng Aspose.Cells cho .NET](/cells/english/net/workbook-operations/save-excel-workbook-pdf-custom-fonts-aspose-cells-net/)
- [Nhúng Phông chữ trong HTML – Xuất Excel Workbook sang HTML với Aspose.Cells](/cells/english/net/exporting-excel-to-html-with-advanced-options/embed-fonts-in-html-export-excel-workbook-to-html-with-aspos/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}