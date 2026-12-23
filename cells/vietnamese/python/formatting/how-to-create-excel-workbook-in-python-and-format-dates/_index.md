---
category: general
date: 2026-12-20
description: Learn how to create Excel workbook Python, insert dates, format cells
  with mm/dd/yyyy, color cells based on date, and save workbook as XLSX.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook python
- color cells based on date
- save workbook as xlsx
- insert dates into excel cells
- format cells with mm/dd/yyyy
language: vi
lastmod: 2026-12-20
og_description: Create Excel workbook Python, insert dates, apply mm/dd/yyyy format,
  color cells based on date and save as XLSX – complete step‑by‑step guide.
og_image_alt: Screenshot of an Excel sheet where rows are colored pink for dates that
  fall on yesterday
og_title: Tạo sổ làm việc Excel trong Python – thêm ngày, định dạng và tô màu các
  ô
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Learn how to create Excel workbook Python, insert dates, format cells
    with mm/dd/yyyy, color cells based on date, and save workbook as XLSX.
  headline: How to create Excel workbook in Python and format dates
  type: TechArticle
- description: Learn how to create Excel workbook Python, insert dates, format cells
    with mm/dd/yyyy, color cells based on date, and save workbook as XLSX.
  name: How to create Excel workbook in Python and format dates
  steps:
  - name: Open `TimePeriodExample.xlsx` in Microsoft Excel or LibreOffice Calc.
    text: Open `TimePeriodExample.xlsx` in Microsoft Excel or LibreOffice Calc.
  - name: Check that cells `I19` and `K20` display dates in the `mm/dd/yyyy` format.
    text: Check that cells `I19` and `K20` display dates in the `mm/dd/yyyy` format.
  - name: If one of the dates equals yesterday’s date, the cell background should
      be pink.
    text: If one of the dates equals yesterday’s date, the cell background should
      be pink.
  - name: The label “Yesterday” appears in cell `I20`.
    text: The label “Yesterday” appears in cell `I20`.
  type: HowTo
tags:
- Python
- Excel automation
- Aspose.Cells
- Date formatting
title: Cách tạo workbook Excel trong Python và định dạng ngày
url: /vi/python/formatting/how-to-create-excel-workbook-in-python-and-format-dates/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách tạo workbook Excel trong Python và định dạng ngày

Nếu bạn cần **tạo workbook Excel Python** và áp dụng các dấu hiệu trực quan dựa trên ngày tháng, hướng dẫn này sẽ chỉ cho bạn các bước chi tiết. Bạn sẽ thấy cách chèn ngày vào các ô Excel, định dạng các ô đó với `mm/dd/yyyy`, tô màu các ô dựa trên ngày, và cuối cùng **lưu workbook dưới dạng XLSX**.

Làm việc với ngày tháng trong bảng tính là yêu cầu phổ biến cho báo cáo, bảng điều khiển và kiểm tra dữ liệu. Khi kết thúc tutorial này, bạn sẽ có một script sẵn sàng chạy, tạo ra một workbook trong đó các ngày của hôm qua được tô màu hồng, giúp xu hướng trở nên rõ ràng ngay lập tức.

## Yêu cầu trước

Trước khi bắt đầu, hãy chắc chắn rằng bạn đã có:

* Python 3.8+ được cài đặt  
* Gói Python `aspose-cells` (thư viện thương mại được sử dụng trong ví dụ)  
* Kiến thức cơ bản về hàm Python và lập trình hướng đối tượng  

Bạn có thể cài đặt gói Aspose.Cells bằng pip:

```bash
pip install aspose-cells
```

> **Lưu ý:** Aspose.Cells cung cấp chế độ đánh giá miễn phí hoạt động mà không cần giấy phép cho mục đích thử nghiệm.

## Bước 1: Thiết lập cấu trúc dự án

Tạo một thư mục mới cho tutorial, ví dụ `excel_date_demo`. Bên trong thư mục đó, thêm một file có tên `main.py`. Việc giữ script riêng biệt giúp dễ chạy và tái sử dụng.

```text
excel_date_demo/
├── main.py
└── README.md   # optional documentation
```

## Bước 2: Tạo workbook Excel trong Python

Bước thực hiện đầu tiên là **tạo workbook Excel Python** bằng Aspose.Cells. Đối tượng `Workbook` đại diện cho toàn bộ file, và worksheet đầu tiên đã sẵn sàng để nhập dữ liệu.

```python
# main.py
from aspose.cells import Workbook, FormatConditionType, BackgroundType, TimePeriodType, SaveFormat
from aspose.pydrawing import Color
from datetime import datetime

# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.worksheets[0]
```

Tạo workbook theo cách này cho phép bạn kiểm soát toàn bộ sheet, ô và định dạng mà không cần mở Excel.

## Bước 3: Chèn ngày vào các ô Excel

Tiếp theo, **chèn ngày vào các ô Excel**. Ví dụ ghi hai ngày mẫu—30 Tháng 7 2008 và 3 Tháng 8 2008—vào các ô `I19` và `K20`. Bạn có thể mở rộng dictionary với bất kỳ ngày nào bạn cần.

```python
# Insert sample dates and apply a standard date number format (mm/dd/yyyy)
sample_dates = {
    "I19": datetime(2008, 7, 30),
    "K20": datetime(2008, 8, 3)
}

for address, date_value in sample_dates.items():
    cell = worksheet.cells[address]
    cell.put_value(date_value)          # place the datetime object
    style = cell.get_style()
    style.number = 30                    # 30 = "mm/dd/yyyy"
    cell.set_style(style)                # apply the mm/dd/yyyy format
```

Dòng `style.number = 30` thực hiện yêu cầu **định dạng ô với mm/dd/yyyy**, đảm bảo Excel hiển thị ngày đúng như mong muốn.

## Bước 4: Định nghĩa định dạng có điều kiện để tô màu ô dựa trên ngày

Bây giờ chúng ta giải quyết yêu cầu **tô màu ô dựa trên ngày**. Aspose.Cells hỗ trợ các loại định dạng có điều kiện, bao gồm `TIME_PERIOD`. Chúng ta sẽ tô sáng bất kỳ ô nào chứa ngày trùng với “Yesterday”.

```python
# Add a Time‑Period conditional format (Yesterday) to the range I19:K20
cond_range = worksheet.conditional_formattings.add_range("I19:K20")
cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
condition = cond_range[cond_index]

# Define the visual style applied when the condition matches
condition.style.background_color = Color.pink
condition.style.pattern = BackgroundType.SOLID
condition.time_period = TimePeriodType.YESTERDAY
```

Dòng `condition.time_period = TimePeriodType.YESTERDAY` chỉ định cho Excel đánh giá mỗi ô trong phạm vi và áp dụng nền màu hồng khi ngày bằng ngày hôm qua.

### Nhãn tùy chọn để làm rõ

Thêm nhãn giúp người đọc hiểu lý do tại sao một ô lại được tô màu.

```python
# Optional: add a label indicating the condition
worksheet.cells["I20"].put_value("Yesterday")
```

## Bước 5: Tự động điều chỉnh độ rộng cột để các ô đã định dạng hiển thị đầy đủ

Excel có thể cắt ngắn nội dung ô nếu độ rộng cột quá hẹp. Tự động điều chỉnh đảm bảo ngày và nền màu hồng hiển thị đầy đủ.

```python
# Auto‑fit column L (index 12) to show the formatted cells
worksheet.auto_fit_column(12)
```

## Bước 6: Lưu workbook dưới dạng XLSX

Cuối cùng, chúng ta **lưu workbook dưới dạng XLSX**. Chọn một thư mục mà bạn có quyền ghi; script sẽ in ra đường dẫn đầy đủ sau khi lưu.

```python
# Save the workbook
output_path = "TimePeriodExample.xlsx"   # adjust path as needed
workbook.save(output_path, SaveFormat.XLSX)

print(f"Workbook saved to: {output_path}")
```

Chạy `main.py` sẽ tạo file `TimePeriodExample.xlsx` trong cùng thư mục. Mở file trong Excel sẽ hiển thị hai ngày, cả hai đều được định dạng là `mm/dd/yyyy`. Nếu một trong các ngày trùng với ngày hôm qua, nền ô sẽ hiện màu hồng.

## Bước 7: Xác minh kết quả

Để xác nhận mọi thứ hoạt động đúng:

1. Mở `TimePeriodExample.xlsx` trong Microsoft Excel hoặc LibreOffice Calc.  
2. Kiểm tra rằng các ô `I19` và `K20` hiển thị ngày ở định dạng `mm/dd/yyyy`.  
3. Nếu một trong các ngày bằng ngày hôm qua, nền ô phải màu hồng.  
4. Nhãn “Yesterday” xuất hiện ở ô `I20`.

Nếu màu không hiển thị, hãy chắc chắn rằng phạm vi định dạng có điều kiện (`I19:K20`) bao phủ các ô mục tiêu và hằng số `TimePeriodType.YESTERDAY` được đặt đúng.

## Các biến thể phổ biến và trường hợp đặc biệt

| Tình huống | Điều chỉnh |
|-----------|------------|
| **Phạm vi ngày khác** | Thay đổi chuỗi phạm vi trong `add_range("I19:K20")` để phù hợp với dữ liệu của bạn. |
| **Các khoảng thời gian khác** | Thay `TimePeriodType.YESTERDAY` bằng `TODAY`, `LAST_WEEK`, `NEXT_MONTH`, v.v. |
| **Nhiều màu** | Thêm các điều kiện bổ sung vào cùng `cond_range` với các giá trị `background_color` khác nhau. |
| **Bộ dữ liệu lớn** | Lặp qua các hàng bằng chương trình và áp dụng định dạng có điều kiện cho toàn bộ cột (ví dụ, `"A2:A1000"`). |
| **Không có giấy phép Aspose** | Chế độ đánh giá vẫn hoạt động, nhưng sẽ có watermark xuất hiện trong file đã lưu. Mua giấy phép để sử dụng trong môi trường sản xuất. |

## Mẹo chuyên nghiệp: tái sử dụng logic định dạng

Nếu bạn cần áp dụng cùng một quy tắc **tô màu ô dựa trên ngày** trên nhiều worksheet, hãy đóng gói logic vào một hàm:

```python
def apply_yesterday_highlight(worksheet, address_range):
    cond_range = worksheet.conditional_formattings.add_range(address_range)
    cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
    condition = cond_range[cond_index]
    condition.style.background_color = Color.pink
    condition.style.pattern = BackgroundType.SOLID
    condition.time_period = TimePeriodType.YESTERDAY
```

Gọi `apply_yesterday_highlight(worksheet, "I19:K20")` ở bất kỳ nơi nào bạn cần quy tắc này.

## Kết luận

Bạn đã biết cách **tạo workbook Excel Python**, **chèn ngày vào các ô Excel**, **định dạng ô với mm/dd/yyyy**, **tô màu ô dựa trên ngày**, và **lưu workbook dưới dạng XLSX** bằng Aspose.Cells. Script hoàn chỉnh chạy mà không cần cài đặt Excel bên ngoài và tạo ra một file chuyên nghiệp, sẵn sàng cho báo cáo hoặc tự động hoá tiếp theo.

Tiếp theo, khám phá các chủ đề liên quan như:

* Thêm biểu đồ phản hồi với định dạng có điều kiện  
* Xuất workbook sang PDF bằng `SaveFormat.PDF`  
* Sử dụng các giải pháp mã nguồn mở như `openpyxl` cho việc tạo kiểu cơ bản  

Hãy thử nghiệm với các phạm vi ngày, màu sắc và quy tắc có điều kiện khác nhau để phù hợp với nhu cầu cụ thể của bạn. Chúc bạn lập trình vui vẻ!

## Bạn Nên Học Gì Tiếp Theo?

Các tutorial sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật đã được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ code đầy đủ và giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Create Excel Workbook Python with Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-with-aspose-cells/)
- [Create Excel Workbook Python – Step‑by‑Step Guide with Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-step-by-step-guide-with-aspose/)
- [Create Excel Workbook Python – Full Guide with Aspose.Cells](/cells/english/python/formatting/create-excel-workbook-python-full-guide-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}