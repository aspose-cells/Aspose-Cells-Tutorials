---
category: general
date: 2026-12-20
description: Lưu tệp Excel bằng C# và áp dụng màu nền xen kẽ cho các hàng bằng cách
  nhập DataTable và tạo kiểu cho các hàng chỉ trong vài bước.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save excel file c#
- apply alternating row colors
- import datatable to excel
- generate excel with alternating colors
- how to set row background color
language: vi
lastmod: 2026-12-20
og_description: Save excel file c# and instantly add alternating row colors. Learn
  to import a DataTable, style rows, and generate a styled workbook.
og_image_alt: C# console app saving an Excel workbook with alternating row colors
og_title: Lưu tệp Excel C# – hướng dẫn nhanh về cách tô màu xen kẽ các dòng.
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Save excel file c# and apply alternating row colors by importing a
    DataTable and styling rows in just a few steps.
  headline: Save excel file c# with alternating row colors
  type: TechArticle
tags:
- C#
- Excel automation
- Aspose.Cells
title: Save excel file c# with alternating row colors
url: /vi/net/excel-colors-and-background-settings/save-excel-file-c-with-alternating-row-colors/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Lưu excel file c# với màu nền xen kẽ cho các hàng

Nếu bạn cần **save excel file c#** và muốn các hàng dễ đọc hơn, hướng dẫn này sẽ chỉ cho bạn cách nhập một `DataTable`, áp dụng màu nền xen kẽ, và ghi workbook ra đĩa. Bạn sẽ thấy một ví dụ đầy đủ, có thể chạy được chỉ sử dụng Aspose.Cells và các API cốt lõi của .NET.

Xuất dữ liệu dạng bảng ra Excel là một nhiệm vụ thường xuyên cho báo cáo, phân tích và các tính năng tải xuống của người dùng. Khi kết thúc hướng dẫn này, bạn sẽ có thể **import datatable to excel**, **apply alternating row colors**, và **save excel file c#** chỉ bằng một lời gọi phương thức.

## Yêu cầu trước

* .NET 6.0 hoặc phiên bản mới hơn đã được cài đặt.  
* Giấy phép Aspose.Cells cho .NET (bản dùng thử miễn phí hoạt động cho phát triển).  
* Kiến thức cơ bản về `DataTable`.  
* Visual Studio 2022 hoặc bất kỳ IDE nào hỗ trợ C#.

## Bước 1: Thiết lập dự án và thêm Aspose.Cells

Tạo một dự án console và thêm gói NuGet Aspose.Cells:

```bash
dotnet new console -n ExcelStyler
cd ExcelStyler
dotnet add package Aspose.Cells
```

Gói này cung cấp các kiểu `Workbook`, `Style`, và các kiểu liên quan cần thiết để **save excel file c#** với định dạng tùy chỉnh.

## Bước 2: Chuẩn bị một DataTable mẫu

Để minh họa, chúng ta tạo một `DataTable` nhỏ. Thay thế phần này bằng nguồn dữ liệu của bạn khi cần.

```csharp
using System;
using System.Data;

DataTable GetSampleData()
{
    var table = new DataTable("Report");
    table.Columns.Add("Id", typeof(int));
    table.Columns.Add("Name", typeof(string));
    table.Columns.Add("Score", typeof(double));

    table.Rows.Add(1, "Alice", 85.5);
    table.Rows.Add(2, "Bob", 92.0);
    table.Rows.Add(3, "Charlie", 78.3);
    table.Rows.Add(4, "Diana", 88.8);
    table.Rows.Add(5, "Ethan", 91.2);

    return table;
}
```

## Bước 3: Tạo workbook và định nghĩa kiểu cho các hàng

Cốt lõi của **how to set row background color** là xây dựng một `Style[]` xen kẽ giữa hai tông màu. Aspose.Cells cho phép bạn tạo một đối tượng `Style` mới cho mỗi hàng và tùy chỉnh phần fill của nó.

```csharp
using Aspose.Cells;
using System.Drawing;

// Create a new workbook
var workbook = new Workbook();

// Retrieve the source data
DataTable dataTable = GetSampleData();

// Build a style array – one style per data row
Style[] rowStyles = new Style[dataTable.Rows.Count];
for (int i = 0; i < rowStyles.Length; i++)
{
    // Create a new style instance
    rowStyles[i] = workbook.CreateStyle();

    // Alternate between LightYellow and LightCyan
    rowStyles[i].ForegroundColor = (i % 2 == 0) ? Color.LightYellow : Color.LightCyan;
    rowStyles[i].Pattern = BackgroundType.Solid;
}
```

**Tại sao cách này hoạt động**

* `CreateStyle()` trả về một kiểu cách ly không ảnh hưởng tới các ô khác.  
* Thiết lập `ForegroundColor` cùng với `Pattern = BackgroundType.Solid` sẽ lấp đầy nền ô.  
* Phép toán modulo (`i % 2`) tạo ra hiệu ứng xen kẽ cần cho **apply alternating row colors**.

## Bước 4: Nhập DataTable với mảng kiểu

Bây giờ nhập dữ liệu vào worksheet đầu tiên đồng thời gắn mảng kiểu đã được xây dựng trước. Phương thức `ImportDataTable` overload nhận `Style[]` sẽ áp dụng mỗi kiểu cho hàng tương ứng.

```csharp
// Import the DataTable into the first worksheet, applying the style array
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells.ImportDataTable(dataTable, true, "A1", rowStyles);
```

Các điểm quan trọng:

* `true` cho Aspose.Cells biết ghi tiêu đề cột.  
* `"A1"` đánh dấu ô trên‑trái nơi dữ liệu bắt đầu.  
* Cung cấp `rowStyles` đảm bảo rằng mỗi hàng được nhập sẽ nhận được màu nền đúng.

## Bước 5: Lưu workbook đã định dạng ra đĩa

Cuối cùng, lưu workbook lại. Bước này hoàn thành mục tiêu **save excel file c#**.

```csharp
using System.IO;

// Define the output path – adjust as needed
string outputPath = Path.Combine(
    Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
    "StyledReport.xlsx");

// Save the workbook
workbook.Save(outputPath);

Console.WriteLine($"Workbook saved to: {outputPath}");
```

Khi bạn mở `StyledReport.xlsx` bạn sẽ thấy hàng tiêu đề với kiểu mặc định và mỗi hàng dữ liệu được tô màu xen kẽ giữa LightYellow và LightCyan.

## Ví dụ hoàn chỉnh

Sao chép, dán và chạy chương trình tự chứa dưới đây:

```csharp
using System;
using System.Data;
using System.Drawing;
using System.IO;
using Aspose.Cells;

class Program
{
    static void Main()
    {
        // Step 1: Create sample data
        DataTable dataTable = GetSampleData();

        // Step 2: Initialize workbook
        var workbook = new Workbook();

        // Step 3: Build alternating row styles
        Style[] rowStyles = new Style[dataTable.Rows.Count];
        for (int i = 0; i < rowStyles.Length; i++)


## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây bao gồm các chủ đề liên quan chặt chẽ, dựa trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoàn chỉnh, có giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Áp dụng màu nền xen kẽ cho các hàng trong Excel bằng C# – Hướng dẫn đầy đủ](/cells/english/net/excel-colors-and-background-settings/apply-alternating-row-colors-in-excel-with-c-complete-guide/)
- [Thêm màu nền Excel – Kiểu hàng xen kẽ trong C#](/cells/english/net/excel-colors-and-background-settings/add-background-color-excel-alternating-row-styles-in-c/)
- [Cách thêm màu nền xen kẽ cho các cột trong Excel bằng C#](/cells/english/net/excel-colors-and-background-settings/how-to-add-alternating-column-colors-in-excel-using-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}