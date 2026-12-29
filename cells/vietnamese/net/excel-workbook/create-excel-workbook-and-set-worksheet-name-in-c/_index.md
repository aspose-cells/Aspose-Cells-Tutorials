---
category: general
date: 2026-12-28
description: Tạo sổ làm việc Excel bằng C# và đặt tên cho worksheet Excel khi ghi
  siêu dữ liệu tùy chỉnh. Thực hiện theo hướng dẫn từng bước này để tạo tệp XLSB.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook
- set worksheet name
- name excel worksheet
- create worksheet with name
- write custom metadata
language: vi
lastmod: 2026-12-28
og_description: Tạo sổ làm việc Excel trong C# và đặt tên cho worksheet Excel trong
  khi ghi siêu dữ liệu tùy chỉnh. Hướng dẫn này trình bày một giải pháp hoàn chỉnh,
  có thể chạy được.
og_image_alt: Create excel workbook illustration showing a saved XLSB file with custom
  metadata
og_title: Tạo workbook Excel và đặt tên worksheet trong C# – hướng dẫn đầy đủ
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Create excel workbook in C# and name excel worksheet while writing
    custom metadata. Follow this step‑by‑step guide to generate an XLSB file.
  headline: Create excel workbook and set worksheet name in C#
  type: TechArticle
- description: Create excel workbook in C# and name excel worksheet while writing
    custom metadata. Follow this step‑by‑step guide to generate an XLSB file.
  name: Create excel workbook and set worksheet name in C#
  steps:
  - name: Expected result
    text: '* A file named `output.xlsb` appears in the specified directory. * Opening
      the file in Excel shows a single sheet titled **DataSheet**. * In **File → Info
      → Properties → Advanced Properties → Custom**, you’ll find the two custom properties
      (`ReportId` = 12345, `GeneratedBy` = MyApp).'
  - name: Adding multiple worksheets with specific names
    text: 'If your report needs several sheets, repeat the `Add` method:'
  - name: Handling existing files
    text: Attempting to overwrite a file that is open in Excel throws an `IOException`.
      Wrap the `Save` call in a `try/catch` block and either close the file or choose
      a new name.
  - name: Setting worksheet‑level data
    text: 'To populate cells, use the `Cells` collection of a worksheet:'
  - name: Setting workbook‑level custom properties
    text: If you need metadata that applies to the whole workbook (as shown in Step
      3), keep using `workbook.CustomDocumentProperties`. There is no separate worksheet‑level
      custom‑property collection in Aspose.Cells.
  type: HowTo
tags:
- C#
- Aspose.Cells
- Excel automation
title: Tạo workbook Excel và đặt tên worksheet trong C#
url: /vi/net/excel-workbook/create-excel-workbook-and-set-worksheet-name-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Tạo workbook Excel và đặt tên worksheet trong C#

Nếu bạn cần **tạo workbook Excel** một cách lập trình, hướng dẫn này sẽ chỉ cho bạn cách thực hiện. Bạn sẽ học cách đặt tên worksheet, thêm siêu dữ liệu tùy chỉnh và lưu tệp dưới dạng workbook nhị phân XLSB — tất cả trong vài bước ngắn gọn.

Làm việc với tệp Excel là một yêu cầu phổ biến cho báo cáo, xuất dữ liệu hoặc tạo tài liệu tự động. Bài hướng dẫn này bao phủ mọi thứ bạn cần, từ thiết lập dự án đến tệp đã lưu cuối cùng, và sử dụng thư viện Aspose.Cells vì nó hỗ trợ định dạng XLSB mà không cần Microsoft Office trên máy chủ.

## Yêu cầu trước

Trước khi bắt đầu, hãy chắc chắn rằng bạn có:

* .NET 6.0 SDK hoặc phiên bản sau (mã cũng hoạt động với .NET Framework 4.6+).  
* Môi trường phát triển như Visual Studio 2022 hoặc VS Code.  
* Gói NuGet **Aspose.Cells for .NET** (`Install-Package Aspose.Cells`).  
* Quyền ghi vào thư mục đầu ra mà bạn sẽ chỉ định.

Không cần cấu hình bổ sung; thư viện đã đi kèm với tất cả codec cần thiết cho XLSB.

## Bước 1: Tạo workbook Excel với Aspose.Cells

Hoạt động đầu tiên là khởi tạo một đối tượng **Workbook**. Đối tượng này đại diện cho toàn bộ tệp Excel và cung cấp cho bạn quyền truy cập vào bộ sưu tập các worksheet.

```csharp
using System;
using Aspose.Cells;

namespace ExcelDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Create a new workbook instance
            Workbook workbook = new Workbook();

            // The workbook automatically contains one default worksheet at index 0
            Worksheet sheet = workbook.Worksheets[0];
```

Tạo workbook theo cách này đảm bảo tệp **ở trong bộ nhớ** và sẵn sàng cho các sửa đổi tiếp theo trước khi bạn ghi nó ra đĩa.

## Bước 2: Đặt tên worksheet (set worksheet name)

Bây giờ bạn đã có tham chiếu tới một worksheet, bạn có thể **đặt tên worksheet**. Đặt tên có ý nghĩa giúp cải thiện khả năng đọc khi người dùng mở tệp sau này.

```csharp
            // Step 2: Rename the default worksheet
            sheet.Name = "DataSheet";

            // Alternative: create a new worksheet with a specific name
            // Worksheet newSheet = workbook.Worksheets.Add("Summary");
```

Thuộc tính `Name` là cách trực tiếp nhất để **đặt tên worksheet Excel**. Nếu bạn cần **tạo worksheet với tên** sau này, hãy sử dụng overload `Add(string)` như được mô tả trong chú thích.

## Bước 3: Ghi siêu dữ liệu tùy chỉnh (write custom metadata)

Workbook Excel có thể lưu trữ các cặp khóa‑giá trị tùy ý gọi là *custom document properties* (thuộc tính tài liệu tùy chỉnh). Chúng hữu ích cho việc theo dõi ID báo cáo, thông tin tác giả, hoặc bất kỳ ngữ cảnh kinh doanh nào khác.

```csharp
            // Step 3: Add custom document properties to the workbook
            workbook.CustomDocumentProperties.Add("ReportId", 12345);
            workbook.CustomDocumentProperties.Add("GeneratedBy", "MyApp");
```

Bộ sưu tập `CustomDocumentProperties` hoạt động như một từ điển. Mỗi mục được lưu trong tệp XLSX/XLSB và có thể được đọc lại bởi các công cụ khác hoặc các lần chạy sau của ứng dụng của bạn.

## Bước 4: Lưu workbook ở định dạng nhị phân XLSB

Cuối cùng, lưu workbook vào đĩa bằng phương thức `Save`. Enum `SaveFormat.Xlsb` chỉ cho Aspose.Cells ghi một tệp XLSB nhị phân, có kích thước gọn hơn so với XLSX tiêu chuẩn.

```csharp
            // Step 4: Save the workbook as an XLSB file
            string outputPath = @"YOUR_DIRECTORY\output.xlsb";
            workbook.Save(outputPath, SaveFormat.Xlsb);

            Console.WriteLine($"Workbook saved successfully to {outputPath}");
        }
    }
}
```

Khi bạn chạy chương trình, bạn sẽ thấy một thông báo trên console xác nhận vị trí của tệp mới tạo.

### Kết quả mong đợi

* Một tệp có tên `output.xlsb` xuất hiện trong thư mục đã chỉ định.  
* Mở tệp trong Excel sẽ hiển thị một sheet duy nhất có tiêu đề **DataSheet**.  
* Trong **File → Info → Properties → Advanced Properties → Custom**, bạn sẽ thấy hai thuộc tính tùy chỉnh (`ReportId` = 12345, `GeneratedBy` = MyApp).

![Tạo workbook Excel minh họa](image.png){.align-center alt="Minh họa tạo workbook Excel hiển thị tệp XLSB đã lưu với siêu dữ liệu tùy chỉnh"}

## Các biến thể phổ biến và trường hợp đặc biệt

### Thêm nhiều worksheet với tên cụ thể

Nếu báo cáo của bạn cần nhiều sheet, lặp lại phương thức `Add`:

```csharp
Worksheet summary = workbook.Worksheets.Add("Summary");
Worksheet details = workbook.Worksheets.Add("Details");
```

### Xử lý các tệp đã tồn tại

Cố gắng ghi đè lên một tệp đang mở trong Excel sẽ gây ra `IOException`. Bao quanh lời gọi `Save` bằng khối `try/catch` và hoặc đóng tệp hoặc chọn một tên mới.

```csharp
try
{
    workbook.Save(outputPath, SaveFormat.Xlsb);
}
catch (IOException ex)
{
    Console.WriteLine("File is in use. Choose a different name or close the file.");
}
```

### Đặt dữ liệu ở mức worksheet

Để điền dữ liệu vào các ô, sử dụng bộ sưu tập `Cells` của một worksheet:

```csharp
sheet.Cells["A1"].PutValue("Hello, world!");
sheet.Cells["B2"].PutValue(2024);
```

### Đặt thuộc tính tùy chỉnh ở mức workbook

Nếu bạn cần siêu dữ liệu áp dụng cho toàn bộ workbook (như đã trình bày ở Bước 3), hãy tiếp tục sử dụng `workbook.CustomDocumentProperties`. Không có bộ sưu tập thuộc tính tùy chỉnh riêng ở mức worksheet trong Aspose.Cells.

## Mẹo chuyên nghiệp

* **Mẹo hiệu năng:** Khi tạo workbook lớn, tắt tính toán tự động (`workbook.Settings.CalculateFormula = false`) cho đến khi bạn đã điền hết dữ liệu.  
* **Mẹo bộ nhớ:** Đối với các tệp XLSB rất lớn, cân nhắc sử dụng API streaming (`Workbook.CreateStream`) để tránh tải toàn bộ tệp vào bộ nhớ.  
* **Mẹo tương thích:** XLSB được hỗ trợ bởi Excel 2007 trở lên. Nếu bạn cần hỗ trợ các phiên bản cũ hơn, chuyển sang `SaveFormat.Xlsx`.

## Kết luận

Bây giờ bạn đã biết cách **tạo workbook Excel**, **đặt tên worksheet**, và **ghi siêu dữ liệu tùy chỉnh** bằng Aspose.Cells trong C#. Giải pháp hoàn chỉnh thể hiện một mẫu sạch, có thể tái sử dụng mà bạn có thể mở rộng cho báo cáo đa sheet, siêu dữ liệu phong phú hơn, hoặc các định dạng đầu ra thay thế như XLSX hoặc CSV.

Tiếp theo, bạn có thể khám phá:

* **điền dữ liệu vào các ô** (`sheet.Cells["A1"].PutValue("Hello")`);
* **áp dụng kiểu dáng** (`Style style = workbook.CreateStyle(); style.Font.Color = System.Drawing.Color.Blue;`);
* **xuất ra PDF** (`workbook.Save("report.pdf", SaveFormat.Pdf)`).

Những chủ đề này dựa trực tiếp trên các khái niệm đã đề cập ở trên và sẽ giúp bạn tạo ra các giải pháp Excel tự động, mạnh mẽ cho bất kỳ ứng dụng .NET nào. Chúc lập trình vui vẻ!

## Bạn Nên Học Gì Tiếp Theo?

Các hướng dẫn sau đây bao gồm các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên đều có các ví dụ mã hoàn chỉnh kèm giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Tạo Workbook Excel – Thêm Thuộc tính Tùy chỉnh và Lưu dưới dạng XLSB](/cells/english/net/document-properties/create-excel-workbook-add-custom-properties-and-save-as-xlsb/)
- [Tạo Workbook Excel và Ghi Dữ liệu trong C# – Hướng dẫn Chi tiết Từng Bước](/cells/english/net/excel-workbook/create-excel-workbook-and-write-data-in-c-full-step-by-step/)
- [Tạo workbook Excel và thêm ngày vào worksheet trong C#](/cells/english/net/excel-workbook/create-excel-workbook-and-add-date-to-worksheet-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}