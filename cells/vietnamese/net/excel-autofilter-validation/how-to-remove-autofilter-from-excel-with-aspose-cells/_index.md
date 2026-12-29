---
category: general
date: 2026-12-28
description: Xóa autofilter khỏi Excel bằng C# và Aspose.Cells. Tìm hiểu cách xóa
  autofilter, tắt autofilter và xóa bộ lọc bảng Excel trong vài bước đơn giản.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from excel
- how to delete autofilter
- turn off autofilter
- delete excel table filter
language: vi
lastmod: 2026-12-28
og_description: Xóa bộ lọc tự động khỏi Excel ngay lập tức. Hãy làm theo hướng dẫn
  này để xóa bộ lọc tự động, tắt bộ lọc tự động và làm sạch các bảng Excel bằng Aspose.Cells.
og_image_alt: Screenshot showing Excel worksheet after remove autofilter from excel
og_title: Xóa bộ lọc tự động khỏi Excel bằng Aspose.Cells – hướng dẫn nhanh C#
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: remove autofilter from excel using C# and Aspose.Cells. Learn how to
    delete autofilter, turn off autofilter, and delete excel table filter in a few
    simple steps.
  headline: How to remove autofilter from Excel with Aspose.Cells
  type: TechArticle
tags:
- Aspose.Cells
- C#
- Excel automation
title: Cách loại bỏ bộ lọc tự động khỏi Excel bằng Aspose.Cells
url: /vi/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-with-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách xóa autofilter khỏi Excel bằng Aspose.Cells

Nếu bạn cần **remove autofilter from Excel**, hướng dẫn này sẽ cho bạn một giải pháp hoàn chỉnh, sẵn sàng chạy. Dù bạn đang dọn dẹp một báo cáo, chuẩn bị dữ liệu để nhập, hay chỉ muốn một workbook gọn gàng, bạn sẽ học cách delete autofilter, turn off autofilter và delete excel table filter bằng API Aspose.Cells.

Bài hướng dẫn bao gồm mọi thứ bạn cần: các gói NuGet cần thiết, hướng dẫn code từng bước, và các mẹo xử lý các trường hợp đặc biệt như nhiều bảng trên cùng một sheet. Khi kết thúc, bạn sẽ có một phương thức C# có thể tái sử dụng để xóa UI AutoFilter trong khi vẫn giữ dữ liệu bảng gốc.

## Xóa autofilter khỏi Excel – tổng quan

Phần này tóm tắt ngắn gọn vấn đề và giải pháp cấp cao. Bạn sẽ tải workbook, xác định bảng mục tiêu, xóa AutoFilter của nó, và lưu file lại lên đĩa. Mẫu này có thể áp dụng cho bất kỳ workbook nào chứa bộ lọc ở mức bảng.

## Yêu cầu trước

* .NET 6.0 hoặc mới hơn (code cũng hoạt động với .NET Core 3.1 và .NET Framework 4.7+)
* Visual Studio 2022 hoặc bất kỳ IDE C# nào bạn thích
* Giấy phép Aspose.Cells (phiên bản dùng thử miễn phí đủ cho việc thử nghiệm)
* Một workbook đã chứa AutoFilter (tệp mẫu `TableWithAutoFilter.xlsx` được sử dụng trong ví dụ)

## Cài đặt Aspose.Cells

Thêm gói Aspose.Cells vào dự án của bạn:

```bash
dotnet add package Aspose.Cells
```

Hoặc sử dụng giao diện NuGet Package Manager trong Visual Studio. Gói này cung cấp các lớp `Workbook`, `Worksheet` và `Table` cần thiết để thao tác với các tệp Excel.

## Bước 1: Tải workbook chứa bảng có AutoFilter

```csharp
using Aspose.Cells;

// Provide the full path to the source workbook
string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";

Workbook workbook = new Workbook(sourcePath);
```

*Why this step matters*: Việc tải workbook tạo ra một biểu diễn trong bộ nhớ của tệp Excel, cho phép bạn kiểm tra và sửa đổi nội dung mà không cần mở Excel.

## Bước 2: Truy cập worksheet chứa bảng

```csharp
// Index 0 refers to the first worksheet; adjust if your table is elsewhere
Worksheet worksheet = workbook.Worksheets[0];
```

Nếu bạn có nhiều worksheet, bạn có thể xác định đúng worksheet bằng tên:

```csharp
Worksheet worksheet = workbook.Worksheets["DataSheet"];
```

## Bước 3: Lấy bảng (ListObject) bạn muốn làm sạch

```csharp
// The first ListObject on the sheet is accessed with index 0
Table table = worksheet.ListObjects[0];
```

*Tip*: Khi một sheet chứa nhiều bảng, hãy lặp qua `worksheet.ListObjects` và chọn bảng có `DisplayName` khớp với mục tiêu của bạn.

## Bước 4: Xóa AutoFilter trong khi giữ nguyên bảng

```csharp
// Clear any filter criteria applied to the table
if (table.AutoFilter != null)
{
    // Remove all filter columns – this effectively turns off the AutoFilter UI
    table.AutoFilter.FilterColumns.Clear();
}
```

Mã trên **turns off autofilter** cho bảng đã chọn mà không xóa bảng. Tất cả các hàng vẫn hiển thị, và các công thức tham chiếu tới bảng vẫn hoạt động.

### Cách xóa autofilter khỏi nhiều bảng

```csharp
foreach (Table tbl in worksheet.ListObjects)
{
    if (tbl.AutoFilter != null)
    {
        tbl.AutoFilter.FilterColumns.Clear(); // delete autofilter for each table
    }
}
```

Vòng lặp đảm bảo rằng **how to delete autofilter** từ mọi bảng trên sheet được xử lý trong một lần duyệt.

## Bước 5: Lưu workbook mà không có UI AutoFilter

```csharp
// Choose a new file name to avoid overwriting the original
string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";
workbook.Save(outputPath);
```

Sau khi lưu, mở `Output_NoAutoFilter.xlsx` trong Excel sẽ hiển thị bảng mà không có bất kỳ dropdown bộ lọc nào — chính xác những gì bạn mong đợi khi **remove autofilter from excel**.

## Ví dụ đầy đủ, có thể chạy

Dưới đây là chương trình hoàn chỉnh kết hợp tất cả các bước. Sao chép nó vào một ứng dụng console và chạy.

```csharp
using System;
using Aspose.Cells;

namespace RemoveAutoFilterDemo
{
    class Program
    {
        static void Main()
        {
            // Paths – adjust to your environment
            string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";
            string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";

            // 1. Load workbook
            Workbook workbook = new Workbook(sourcePath);

            // 2. Get the first worksheet
            Worksheet worksheet = workbook.Worksheets[0];

            // 3. Ensure the worksheet contains at least one table
            if (worksheet.ListObjects.Count == 0)
            {
                Console.WriteLine("No tables found on the worksheet.");
                return;
            }

            // 4. Access the first table (ListObject)
            Table table = worksheet.ListObjects[0];

            // 5. Remove the AutoFilter – this **turns off autofilter** for the table
            if (table.AutoFilter != null)
            {
                table.AutoFilter.FilterColumns.Clear();
            }

            // Optional: remove autofilter from all tables on the sheet
            // foreach (Table tbl in worksheet.ListObjects)
            // {
            //     if (tbl.AutoFilter != null) tbl.AutoFilter.FilterColumns.Clear();
            // }

            // 6. Save the modified workbook
            workbook.Save(outputPath);

            Console.WriteLine($"AutoFilter removed. Saved file: {outputPath}");
        }
    }
}
```

**Kết quả mong đợi**  
Khi bạn chạy chương trình, console sẽ in:

```
AutoFilter removed. Saved file: C:\Data\Output_NoAutoFilter.xlsx
```

Mở tệp Excel kết quả sẽ hiển thị bảng mà không có bất kỳ mũi tên bộ lọc nào, xác nhận rằng thao tác **delete excel table filter** đã thành công.

## Các câu hỏi thường gặp và

## Bạn Nên Học Gì Tiếp Theo?

Các hướng dẫn sau đây bao gồm các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ code hoàn chỉnh với giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Cách xóa autofilter khỏi các bảng Excel bằng C#](/cells/english/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-tables-using-c/)
- [Xóa AutoFilter khỏi Excel – Hướng dẫn C# đầy đủ](/cells/english/net/excel-autofilter-validation/remove-autofilter-from-excel-complete-c-guide/)
- [Xóa UI bộ lọc trong Excel bằng C# – Nút Remove AutoFilter](/cells/english/net/excel-autofilter-validation/clear-filter-ui-in-excel-with-c-remove-autofilter-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}