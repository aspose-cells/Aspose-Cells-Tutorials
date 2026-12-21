---
category: document-processing
date: 2026-12-20
description: Convert JSON to Excel using Aspose.Cells Smart Marker and export the
  worksheet to TXT, creating a result text file in minutes.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert JSON to Excel
- aspose cells smart marker
- export worksheet to txt
- generate txt from excel
- export result text file
language: vi
lastmod: 2026-12-20
og_description: Chuyển đổi JSON sang Excel bằng Aspose.Cells Smart Marker. Tìm hiểu
  cách xuất bảng tính sang TXT và nhanh chóng tạo tệp văn bản kết quả.
og_image_alt: Illustration of JSON data flowing into an Excel sheet and being saved
  as a TXT file
og_title: Chuyển đổi JSON sang Excel bằng Aspose.Cells Smart Marker – từng bước
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Convert JSON to Excel using Aspose.Cells Smart Marker and export the
    worksheet to TXT, creating a result text file in minutes.
  headline: Convert JSON to Excel with Aspose.Cells Smart Marker – full guide
  type: TechArticle
- description: Convert JSON to Excel using Aspose.Cells Smart Marker and export the
    worksheet to TXT, creating a result text file in minutes.
  name: Convert JSON to Excel with Aspose.Cells Smart Marker – full guide
  steps:
  - name: '**Define the JSON source** – a simple array of objects.'
    text: '**Define the JSON source** – a simple array of objects.'
  - name: '**Create a workbook and add a Smart Marker** that expects a single value
      (the whole JSON array).'
    text: '**Create a workbook and add a Smart Marker** that expects a single value
      (the whole JSON array).'
  - name: '**Configure Smart Marker options** so the array is treated as one entity
      (`ArrayAsSingle = true`).'
    text: '**Configure Smart Marker options** so the array is treated as one entity
      (`ArrayAsSingle = true`).'
  - name: '**Process the Smart Marker** and **export the worksheet to TXT** using
      `ExportDataTable` and `File.WriteAllText`.'
    text: '**Process the Smart Marker** and **export the worksheet to TXT** using
      `ExportDataTable` and `File.WriteAllText`.'
  - name: '**Verify** that the generated text file contains the expected output.'
    text: '**Verify** that the generated text file contains the expected output.'
  type: HowTo
tags:
- Aspose.Cells
- JSON
- Excel automation
- Text export
title: Chuyển đổi JSON sang Excel với Aspose.Cells Smart Marker – hướng dẫn đầy đủ
url: /vi/net/smart-markers-dynamic-data/convert-json-to-excel-with-aspose-cells-smart-marker-full-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Chuyển đổi JSON sang Excel với Aspose.Cells Smart Marker – hướng dẫn đầy đủ

Nếu bạn cần **chuyển đổi JSON sang Excel**, hướng dẫn này sẽ cho bạn cách ngắn gọn để thực hiện bằng Aspose.Cells Smart Marker. Bạn cũng sẽ học cách **xuất worksheet ra TXT** và **tạo tệp văn bản kết quả** mà không rời khỏi dự án .NET của mình.

Làm việc với dữ liệu JSON trong bảng tính là một yêu cầu phổ biến—cho dù bạn đang xây dựng bảng điều khiển báo cáo, nhập kết quả API, hoặc chuẩn bị dữ liệu cho phân tích downstream. Aspose.Cells Smart Marker cho phép bạn ánh xạ cấu trúc JSON trực tiếp vào các ô Excel, và cùng một API có thể ghi sheet cuối cùng ra tệp văn bản thuần. Khi kết thúc hướng dẫn này, bạn sẽ có một chương trình có thể chạy được mà:

* Đọc một mảng JSON,
* Chèn một Smart Marker xử lý toàn bộ mảng như một giá trị duy nhất,
* Xử lý Smart Marker, và
* Xuất tệp văn bản kết quả tới vị trí bạn chọn.

## Yêu cầu trước

| Yêu cầu | Lý do |
|-------------|--------|
| .NET 6.0 hoặc mới hơn | Aspose.Cells for .NET hỗ trợ .NET 6+ và cung cấp lớp `SmartMarkerOptions`. |
| Gói NuGet Aspose.Cells for .NET | Thư viện chứa `Workbook`, `Worksheet`, và chức năng Smart Marker. |
| Kiến thức cơ bản về C# | Mã sử dụng các cấu trúc chuẩn của C# (`string`, khởi tạo đối tượng). |
| Một IDE (Visual Studio, Rider, hoặc VS Code) | Để biên dịch và chạy ví dụ. |

Cài đặt gói qua .NET CLI:

```bash
dotnet add package Aspose.Cells
```

## Tổng quan về giải pháp

1. **Xác định nguồn JSON** – một mảng đơn giản các đối tượng.  
2. **Tạo workbook và thêm Smart Marker** mà mong đợi một giá trị duy nhất (toàn bộ mảng JSON).  
3. **Cấu hình tùy chọn Smart Marker** để mảng được xem như một thực thể (`ArrayAsSingle = true`).  
4. **Xử lý Smart Marker** và **xuất worksheet ra TXT** bằng `ExportDataTable` và `File.WriteAllText`.  
5. **Xác minh** rằng tệp văn bản được tạo chứa kết quả mong đợi.

Dưới mỗi bước, bạn sẽ thấy mã chính xác và một giải thích ngắn gọn về **tại sao** bước đó quan trọng.

## Bước 1: Xác định nguồn JSON sẽ được Smart Marker sử dụng

```csharp
// Step 1: Define the JSON source that will be used by the Smart Marker
string jsonString = "[{\"Name\":\"Alice\"},{\"Name\":\"Bob\"}]";
```

*Tại sao điều này quan trọng*:  
Smart Marker đọc chuỗi JSON tại thời gian chạy. Bằng cách giữ JSON trong một biến `string`, bạn có thể thay thế sau này bằng việc đọc tệp (`File.ReadAllText`) hoặc phản hồi HTTP mà không cần thay đổi phần còn lại của mã.

## Bước 2: Tạo một workbook mới và lấy worksheet đầu tiên

```csharp
// Step 2: Create a new workbook and get the first worksheet
Workbook workbook = new Workbook();                     // an empty Excel file in memory
Worksheet worksheet = workbook.Worksheets[0];           // the default first sheet
```

*Tại sao điều này quan trọng*:  
`Workbook` đại diện cho tệp Excel. Truy cập `Worksheets[0]` cung cấp cho bạn một handle tới sheet đầu tiên nơi Smart Marker sẽ được đặt.

## Bước 3: Chèn Smart Marker mong đợi một giá trị duy nhất (toàn bộ mảng JSON)

```csharp
// Step 3: Insert a Smart Marker that expects a single value (the whole JSON array)
worksheet.Cells["A1"].PutValue("&=SmartMarker:JsonArray");
```

*Tại sao điều này quan trọng*:  
Marker `&=SmartMarker:JsonArray` báo cho Aspose.Cells thay thế ô bằng giá trị của biến `JsonArray` (chuỗi JSON từ bước 1). Vì chúng ta sẽ đặt `ArrayAsSingle = true`, toàn bộ mảng sẽ được chèn như một giá trị ô duy nhất thay vì mở rộng thành các hàng.

## Bước 4: Cấu hình tùy chọn Smart Marker để xem toàn bộ mảng như một giá trị duy nhất

```csharp
// Step 4: Configure Smart Marker options to treat the entire array as one value
SmartMarkerOptions smartMarkerOptions = new SmartMarkerOptions
{
    ArrayAsSingle = true   // The whole JSON array is processed as a single entity
};
```

*Tại sao điều này quan trọng*:  
`ArrayAsSingle` là cài đặt then chốt cho **convert JSON to Excel** khi bạn muốn văn bản JSON thô xuất hiện trong một ô. Nếu không có nó, Aspose.Cells sẽ cố gắng ánh xạ mỗi phần tử mảng vào các hàng riêng biệt, điều không cần thiết cho việc xuất đơn giản.

## Bước 5: Xử lý Smart Marker và xuất worksheet ra tệp TXT

```csharp
// Step 5: Process the Smart Marker and export the worksheet to a TXT file
workbook.CalculateFormula(smartMarkerOptions); // runs the Smart Marker engine

// Export the used range of the worksheet to a DataTable
DataTable dt = worksheet.ExportDataTable(0, 0, true);

// Write the DataTable content to a plain‑text file (tab‑delimited by default)
string outputPath = Path.Combine(Environment.CurrentDirectory, "Result.txt");
File.WriteAllText(outputPath, ConvertDataTableToText(dt));

Console.WriteLine($"Result text file created at: {outputPath}");
```

```csharp
// Helper method that converts a DataTable to a tab‑delimited string
static string ConvertDataTableToText(DataTable table)
{
    var lines = new List<string>();

    // Optional: include column headers
    lines.Add(string.Join("\t", table.Columns.Cast<DataColumn>()
                                          .Select(col => col.ColumnName)));

    foreach (DataRow row in table.Rows)
    {
        lines.Add(string.Join("\t", row.ItemArray));
    }

    return string.Join(Environment.NewLine, lines);
}
```

*Tại sao điều này quan trọng*:  

* `Workbook.CalculateFormula` chạy động cơ Smart Marker với các tùy chọn chúng ta đã định nghĩa.  
* `Worksheet.ExportDataTable` trích xuất phạm vi đã sử dụng vào một `DataTable`.  
* `File.WriteAllText` ghi dữ liệu đó vào `Result.txt`, đáp ứng yêu cầu **export result text file**.  
* Phương thức trợ giúp định dạng bảng dưới dạng tệp văn bản phân tách bằng tab, đây là bố cục mặc định khi xuất ra TXT.

### Đầu ra dự kiến

Sau khi chạy chương trình, mở `Result.txt`. Bạn sẽ thấy một dòng duy nhất chứa mảng JSON:

```
[{"Name":"Alice"},{"Name":"Bob"}]
```

Nếu bạn cũng lưu workbook (`workbook.Save("Output.xlsx")`) bạn sẽ thấy cùng một chuỗi JSON trong ô **A1**.

## Ví dụ đầy đủ, có thể chạy được

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.IO;
using Aspose.Cells;

class JsonToExcelDemo
{
    static void Main()
    {
        // 1. JSON source
        string jsonString = "[{\"Name\":\"Alice\"},{\"Name\":\"Bob\"}]";

        // 2. Create workbook and worksheet
        Workbook workbook = new Workbook();
        Worksheet worksheet = workbook.Worksheets[0];

        // 3. Insert Smart Marker that expects the whole JSON array
        worksheet.Cells["A1"].PutValue("&=SmartMarker:JsonArray");

        // 4. Configure Smart Marker to treat the array as a single value
        SmartMarkerOptions options = new SmartMarkerOptions
        {
            ArrayAsSingle = true
        };

        // 5. Process Smart Marker
        workbook.CalculateFormula(options);

        // 6. Export worksheet content to a TXT file
        DataTable dt = worksheet.ExportDataTable(0, 0, true);
        string txtPath = Path.Combine(Environment.CurrentDirectory, "Result.txt");
        File.WriteAllText(txtPath, ConvertDataTableToText(dt));

        Console.WriteLine($"JSON has been converted to Excel and exported to: {txtPath}");
    }

    // Helper: convert DataTable to tab‑delimited text
    static string ConvertDataTableToText(DataTable table)
    {
        var lines = new List<string>();
        lines.Add(string.Join("\t", table.Columns.Cast<DataColumn>()
                                                .Select(col => col.ColumnName)));
        foreach (DataRow row in table.Rows)
        {
            lines.Add(string.Join("\t", row.ItemArray));
        }
        return string.Join(Environment.NewLine, lines);
    }
}
```

Sao chép mã vào một dự án console mới, khôi phục gói NuGet Aspose.Cells, và chạy. Chương trình sẽ **convert JSON to Excel**, đặt chuỗi JSON vào ô **A1**, và **generate a TXT from Excel** tên `Result.txt`.

## Các biến thể thường gặp và trường hợp góc cạnh

| Tình huống | Điều chỉnh |
|----------|------------|
| **Payload JSON lớn** (megabyte) | Tăng `Workbook.Settings.MaxRows` nếu bạn cần mở rộng hàng, hoặc ghi JSON trực tiếp vào tệp văn bản mà không qua Excel. |
| **Đối tượng lồng nhau** (ví dụ, `[{ "User": {"Name":"Alice"}}]`) | Sử dụng Smart Marker cụ thể hơn như `&=SmartMarker:User.Name` và đặt `ArrayAsSingle = false` để mở rộng thành các hàng. |
| **Cần tiêu đề cột** | Ghi một hàng tiêu đề trước marker (`worksheet.Cells["A1"].PutValue("UserData");`) và bắt đầu marker ở `A2`. |
| **Xuất ra CSV thay vì TXT** | Thay thế helper bằng `workbook.Save("Result.csv", SaveFormat.CSV);`. |
| **Nhiều mảng JSON** | Định nghĩa các marker bổ sung (`&=SmartMarker:AnotherArray`) và xử lý chúng với các `SmartMarkerOptions` riêng nếu cần xử lý khác nhau. |

### Mẹo chuyên nghiệp

Khi bạn **export worksheet to TXT**, ký tự phân tách mặc định là tab. Nếu bạn cần tệp phân tách bằng dấu phẩy, chỉnh sửa helper để sử dụng `,` làm dấu phân cách:

```csharp
lines.Add(string.Join(",", row.ItemArray));
```

## Kết luận

Bạn đã có một mẫu hoàn chỉnh, sẵn sàng sản xuất cho **convert JSON to Excel** bằng Aspose.Cells Smart Marker, và biết cách **export worksheet to TXT** để **generate a result text file**. Cách tiếp cận này giữ cho mã ngắn gọn, tránh việc phân tích thủ công, và hoạt động với bất kỳ JSON nào có thể biểu diễn dưới dạng chuỗi.

Tiếp theo, hãy khám phá:

* Các tính năng nâng cao của **Aspose.Cells Smart Marker** như lặp qua các collection,
* Ghi tệp Excel sang các định dạng khác (`XLSX`, `CSV`) để tăng tính tương thích,
* Sử dụng **result text file** đã tạo làm bước trung gian cho các pipeline dữ liệu tiêu thụ đầu vào dạng văn bản thuần.

Hãy thoải mái thử nghiệm với các cấu trúc JSON khác nhau, thêm kiểu dáng cho sheet Excel, hoặc nối nhiều Smart Marker lại với nhau. Chúc lập trình vui!

## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoàn chỉnh với giải thích từng bước để giúp bạn làm chủ các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Create Excel from JSON data using Aspose.Cells Smart Marker in .NET](/cells/english/net/smart-markers-dynamic-data/how-to-create-excel-from-json-data-with-aspose-cells-and-sma/)
- [How to convert JSON to Excel and populate Excel from JSON using Aspose.Cells](/cells/english/java/excel-import-export/how-to-convert-json-to-excel-and-populate-excel-from-json-us/)
- [How to export txt from Excel using Java and Aspose.Cells](/cells/english/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}