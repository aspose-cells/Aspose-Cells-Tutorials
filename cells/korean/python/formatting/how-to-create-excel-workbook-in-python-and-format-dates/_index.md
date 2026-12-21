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
language: ko
lastmod: 2026-12-20
og_description: Python으로 Excel 워크북 만들기, 날짜 삽입, mm/dd/yyyy 형식 적용, 날짜에 따라 셀 색상 지정 및
  XLSX로 저장 – 완전한 단계별 가이드.
og_image_alt: Screenshot of an Excel sheet where rows are colored pink for dates that
  fall on yesterday
og_title: Python으로 Excel 워크북 만들기 – 날짜 추가, 서식 지정 및 셀 색상 지정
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
title: Python으로 Excel 워크북을 만들고 날짜를 포맷하는 방법
url: /ko/python/formatting/how-to-create-excel-workbook-in-python-and-format-dates/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Python에서 Excel 워크북을 만들고 날짜를 포맷하는 방법

날짜를 기준으로 시각적 표시를 적용해야 한다면, 이 가이드에서 **Excel 워크북을 Python**으로 **생성**하고 정확한 단계를 보여줍니다. Excel 셀에 날짜를 삽입하고, 해당 셀을 `mm/dd/yyyy` 형식으로 포맷하며, 날짜에 따라 셀에 색을 입히고, 마지막으로 **워크북을 XLSX로 저장**하는 방법을 확인할 수 있습니다.

스프레드시트에서 날짜를 다루는 것은 보고서, 대시보드, 데이터 검증 등에 흔히 요구되는 작업입니다. 이 튜토리얼을 마치면 어제 날짜가 핑크색으로 강조된 워크북을 즉시 생성할 수 있는 실행 가능한 스크립트를 얻게 됩니다.

## Prerequisites

시작하기 전에 다음이 설치되어 있는지 확인하세요:

* Python 3.8+ 설치  
* `aspose-cells` Python 패키지 (예제에서 사용된 상용 라이브러리)  
* Python 함수와 객체지향 코드에 대한 기본적인 이해  

pip로 Aspose.Cells 패키지를 설치할 수 있습니다:

```bash
pip install aspose-cells
```

> **Note:** Aspose.Cells는 라이선스 없이도 테스트용으로 사용할 수 있는 무료 평가 모드를 제공합니다.

## Step 1: Set up the project structure

튜토리얼용 새 폴더를 만들고, 예를 들어 `excel_date_demo` 라고 이름 짓습니다. 그 폴더 안에 `main.py` 파일을 추가합니다. 스크립트를 격리하면 실행 및 재사용이 쉬워집니다.

```text
excel_date_demo/
├── main.py
└── README.md   # optional documentation
```

## Step 2: Create Excel workbook in Python

첫 번째 실질적인 단계는 Aspose.Cells를 사용해 **Python으로 Excel 워크북을 생성**하는 것입니다. `Workbook` 객체는 전체 파일을 나타내며, 첫 번째 워크시트가 데이터 입력을 위해 준비됩니다.

```python
# main.py
from aspose.cells import Workbook, FormatConditionType, BackgroundType, TimePeriodType, SaveFormat
from aspose.pydrawing import Color
from datetime import datetime

# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.worksheets[0]
```

이와 같이 워크북을 생성하면 Excel 자체를 실행하지 않고도 시트, 셀, 서식을 완전히 제어할 수 있습니다.

## Step 3: Insert dates into Excel cells

다음으로 **Excel 셀에 날짜를 삽입**합니다. 예제에서는 두 개의 샘플 날짜—2008년 7월 30일과 2008년 8월 3일—을 `I19`와 `K20` 셀에 기록합니다. 필요에 따라 사전을 확장해 원하는 날짜를 추가할 수 있습니다.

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

`style.number = 30` 라인은 **mm/dd/yyyy 형식으로 셀 포맷** 요구사항을 구현하여 Excel이 날짜를 정확히 원하는 형태로 표시하도록 합니다.

## Step 4: Define a conditional format to color cells based on date

이제 **날짜에 따라 셀에 색을 입히는** 요구사항을 처리합니다. Aspose.Cells는 `TIME_PERIOD` 등 다양한 조건부 서식 유형을 지원합니다. 우리는 “Yesterday”(어제)와 일치하는 날짜가 있는 셀을 핑크색 배경으로 강조합니다.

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

`condition.time_period = TimePeriodType.YESTERDAY` 라인은 지정된 범위의 각 셀을 평가하고 날짜가 어제와 같을 때 핑크색 배경을 적용하도록 Excel에 지시합니다.

### Optional label for clarity

라벨을 추가하면 왜 셀이 색칠되었는지 독자가 쉽게 이해할 수 있습니다.

```python
# Optional: add a label indicating the condition
worksheet.cells["I20"].put_value("Yesterday")
```

## Step 5: Auto‑fit columns so the formatted cells are fully visible

열 너비가 너무 좁으면 Excel이 셀 내용을 잘라낼 수 있습니다. 자동 맞춤을 사용하면 날짜와 핑크색 배경이 완전히 보이도록 할 수 있습니다.

```python
# Auto‑fit column L (index 12) to show the formatted cells
worksheet.auto_fit_column(12)
```

## Step 6: Save workbook as XLSX

마지막으로 **워크북을 XLSX로 저장**합니다. 쓰기 권한이 있는 디렉터리를 선택하고, 스크립트가 저장 후 전체 경로를 출력하도록 합니다.

```python
# Save the workbook
output_path = "TimePeriodExample.xlsx"   # adjust path as needed
workbook.save(output_path, SaveFormat.XLSX)

print(f"Workbook saved to: {output_path}")
```

`main.py`를 실행하면 동일한 폴더에 `TimePeriodExample.xlsx` 파일이 생성됩니다. Excel에서 파일을 열면 두 날짜가 `mm/dd/yyyy` 형식으로 표시됩니다. 두 날짜 중 하나가 어제라면 해당 셀 배경이 핑크색으로 나타납니다.

## Step 7: Verify the result

모든 것이 정상적으로 동작했는지 확인하려면:

1. Microsoft Excel 또는 LibreOffice Calc에서 `TimePeriodExample.xlsx`를 엽니다.  
2. 셀 `I19`와 `K20`이 `mm/dd/yyyy` 형식으로 날짜를 표시하는지 확인합니다.  
3. 날짜 중 하나가 어제와 일치한다면 셀 배경이 핑크색이어야 합니다.  
4. 라벨 “Yesterday”가 셀 `I20`에 표시됩니다.  

색상이 나타나지 않으면 조건부 서식 범위(`I19:K20`)가 대상 셀을 포함하고 있는지, `TimePeriodType.YESTERDAY` 상수가 올바르게 설정되었는지 확인하세요.

## Common variations and edge cases

| 상황 | 조정 |
|-----------|------------|
| **다른 날짜 범위** | `add_range("I19:K20")`의 범위 문자열을 데이터에 맞게 변경합니다. |
| **다른 시간 기간** | `TimePeriodType.YESTERDAY`를 `TODAY`, `LAST_WEEK`, `NEXT_MONTH` 등으로 교체합니다. |
| **다중 색상** | 같은 `cond_range`에 다른 `background_color` 값을 사용하여 추가 조건을 추가합니다. |
| **대용량 데이터셋** | 행을 프로그래밍 방식으로 반복하고 전체 열(예: `"A2:A1000"` )에 조건부 서식을 적용합니다. |
| **Aspose 라이선스 없음** | 평가 모드도 동작하지만 저장된 파일에 워터마크가 표시됩니다. 프로덕션 사용을 위해 라이선스를 구매하세요. |

## Pro tip: reuse the formatting logic

많은 워크시트에 동일한 **날짜에 따라 셀에 색을 입히는** 규칙을 적용해야 한다면, 로직을 함수로 캡슐화하세요:

```python
def apply_yesterday_highlight(worksheet, address_range):
    cond_range = worksheet.conditional_formattings.add_range(address_range)
    cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
    condition = cond_range[cond_index]
    condition.style.background_color = Color.pink
    condition.style.pattern = BackgroundType.SOLID
    condition.time_period = TimePeriodType.YESTERDAY
```

필요한 곳마다 `apply_yesterday_highlight(worksheet, "I19:K20")`를 호출하면 됩니다.

## Conclusion

이제 **Python으로 Excel 워크북을 만들고**, **Excel 셀에 날짜를 삽입하고**, **셀을 mm/dd/yyyy 형식으로 포맷하고**, **날짜에 따라 셀에 색을 입히고**, **워크북을 XLSX로 저장**하는 방법을 Aspose.Cells를 사용해 알게 되었습니다. 완전한 스크립트는 외부 Excel 설치 없이 실행되며, 보고서나 추가 자동화에 바로 사용할 수 있는 전문적인 파일을 생성합니다.

다음과 같은 관련 주제도 살펴보세요:

* 조건부 서식에 반응하는 차트 추가  
* `SaveFormat.PDF`를 사용해 워크북을 PDF로 내보내기  
* 기본 스타일링을 위한 `openpyxl` 같은 오픈소스 대안 사용  

다양한 날짜 범위, 색상, 조건부 규칙을 실험해 보면서 자신의 사용 사례에 맞게 조정해 보세요. 즐거운 코딩 되세요!

## What Should You Learn Next?

다음 튜토리얼은 이 가이드에서 시연한 기술을 기반으로 하며, 밀접하게 연관된 주제를 다룹니다. 각 리소스는 완전한 코드 예제와 단계별 설명을 포함해 추가 API 기능을 마스터하고 프로젝트에 적용할 수 있는 대체 구현 방식을 탐색하도록 돕습니다.

- [Aspose.Cells로 Python Excel 워크북 만들기](/cells/english/python/workbook-operations/create-excel-workbook-python-with-aspose-cells/)
- [Aspose.Cells와 함께하는 Python Excel 워크북 만들기 – 단계별 가이드](/cells/english/python/workbook-operations/create-excel-workbook-python-step-by-step-guide-with-aspose/)
- [Aspose.Cells 완전 가이드로 Python Excel 워크북 만들기](/cells/english/python/formatting/create-excel-workbook-python-full-guide-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}