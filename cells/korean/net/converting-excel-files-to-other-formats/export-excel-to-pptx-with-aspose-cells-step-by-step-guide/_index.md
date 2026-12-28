---
category: general
date: 2026-12-28
description: C#에서 Aspose.Cells를 사용해 Excel을 PPTX로 내보내기. 몇 분 만에 편집 가능한 도형이 포함된 Excel
  워크시트를 PowerPoint로 변환하는 방법을 배워보세요.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to pptx
- convert excel worksheet to powerpoint
- how to export excel as powerpoint
- generate pptx from excel
language: ko
lastmod: 2026-12-28
og_description: C#에서 Aspose.Cells를 사용하여 Excel을 PPTX로 내보내기. 이 튜토리얼은 Excel 워크시트를 PowerPoint로
  변환하면서 편집 가능한 도형과 레이아웃을 보존하는 방법을 안내합니다.
og_image_alt: Screenshot of a PowerPoint slide generated from an Excel sheet using
  Aspose.Cells
og_title: Excel을 PPTX로 내보내기 – 개발자를 위한 완전한 C# 튜토리얼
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
title: Aspose.Cells를 사용한 Excel을 PPTX로 내보내기 – 단계별 가이드
url: /ko/net/converting-excel-files-to-other-formats/export-excel-to-pptx-with-aspose-cells-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Cells를 사용한 Excel을 PPTX로 내보내기 – 단계별 가이드

Excel을 **PPTX로 내보내야** 하는 경우, 이 가이드는 C#에서 Aspose.Cells를 사용하여 수행하는 방법을 보여줍니다. 영업 프레젠테이션을 위해 *Excel 워크시트를 PowerPoint로 변환*하거나 프레젠테이션에 실시간 데이터를 삽입하고 싶다면, 다음 단계들을 통해 편집 가능한 텍스트 상자와 도형을 유지하는 PPTX 파일을 생성할 수 있습니다.

이 튜토리얼에서는 내보내기 옵션을 구성하고, 워크시트 영역을 정의하며, 원본 범위와 정확히 동일하게 보이는 슬라이드를 만드는 방법을 배웁니다. 또한 도형 편집 가능성을 유지하고 큰 범위를 단일 슬라이드에 맞추는 등 일반적인 함정도 다룹니다. 최종적으로 **Excel에서 PPTX를 생성**하는 방법을 .NET 애플리케이션 어디서든 사용할 수 있게 됩니다.

## Prerequisites

시작하기 전에 다음이 설치되어 있는지 확인하세요:

* .NET 6.0 (또는 .NET Framework 4.7.2+)  
* **Aspose.Cells** 및 **Aspose.Slides** 라이선스 사본(무료 평가판도 테스트에 사용 가능)  
* Visual Studio 2022 또는 C# 확장 기능이 포함된 VS Code와 같은 IDE  
* 내보내려는 데이터와 도형이 포함된 Excel 파일 (`input.xlsx`)  

> **Pro tip:** 개발 중 경로 해결 문제를 피하려면 Excel 워크북을 프로젝트와 동일한 폴더에 두세요.

## Export Excel to PPTX – setting up the project

1. **새 콘솔 프로젝트 생성**  

   ```bash
   dotnet new console -n ExcelToPptxDemo
   cd ExcelToPptxDemo
   ```

2. **필요한 NuGet 패키지 추가**  

   ```bash
   dotnet add package Aspose.Cells
   dotnet add package Aspose.Slides
   ```

3. **`input.xlsx`를** 프로젝트 루트 또는 전용 `data` 폴더에 복사합니다.  

   파일 구조는 다음과 같아야 합니다:

   ```
   ExcelToPptxDemo/
   ├─ Program.cs
   ├─ input.xlsx
   └─ ExcelToPptxDemo.csproj
   ```

## Step 1: Load the Excel workbook that contains shapes

첫 번째 코드 라인은 워크북을 엽니다. Aspose.Cells는 Microsoft Office가 설치되지 않아도 파일을 읽을 수 있습니다.

```csharp
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

// Load the workbook
Workbook workbook = new Workbook("input.xlsx");
```

*왜 중요한가:* 워크북을 로드하면 워크시트, 차트 및 나중에 PowerPoint에서 편집 가능하도록 유지하려는 모든 그리기 개체(도형, 텍스트 상자)에 접근할 수 있습니다.

## Step 2: Configure export options to keep shapes editable

Excel을 PowerPoint로 변환할 때 일반적으로 도형이 편집 가능하도록 유지하고 싶습니다. 그렇지 않으면 도형이 정적 이미지가 됩니다. `ImageOrPrintOptions` 클래스를 사용하면 이 동작을 제어할 수 있습니다.

```csharp
// Configure export options
ImageOrPrintOptions exportOptions = new ImageOrPrintOptions
{
    SaveFormat = SaveFormat.Pptx,          // Target format
    ExportEditableShapes = true            // Preserve TextBox/Shape editability
};
```

*왜 중요한가:* `ExportEditableShapes = true`를 설정하면 결과 PPTX 슬라이드에 플랫 이미지가 아니라 네이티브 PowerPoint 도형이 포함됩니다. 이는 내보낸 후 슬라이드를 수정하려는 모든 사용자에게 필수적입니다.

## Step 3: Define the worksheet area to export and fit it to a single slide

전체 시트를 내보내거나 특정 범위만 내보낼 수 있습니다. 여기서는 인쇄 영역(`A1:G20`)을 지정하고 내용을 한 슬라이드에 맞추도록 강제합니다.

```csharp
// Choose the first worksheet
Worksheet sheet = workbook.Worksheets[0];

// Define the printable area (adjust as needed)
sheet.PageSetup.PrintArea = "A1:G20";

// Fit the range to a single slide (1 page wide, 1 page tall)
sheet.PageSetup.FitToPages(1, 1);
```

*왜 중요한가:* `PrintArea`는 내보낼 셀을 제한하고, `FitToPages(1, 1)`은 내용이 추가 슬라이드로 넘어가지 않도록 스케일링합니다. 이는 *Excel을 PowerPoint로 어떻게 내보내는지*에 대한 간결한 프레젠테이션을 만들 때 흔히 요구되는 사항입니다.

## Step 4: Export the range as a PPTX slide

이제 워크시트의 `Cells` 컬렉션에서 `ExportToImage` 메서드를 호출합니다. 메서드 이름에 “image”가 들어 있지만, 우리가 설정한 `SaveFormat`을 따르며 PPTX 파일을 생성할 수 있습니다.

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

*왜 중요한가:* `ExportToImage`는 셀 매트릭스를 읽고, 구성한 옵션을 사용해 렌더링한 뒤 `output.pptx`에 완전히 편집 가능한 PowerPoint 슬라이드를 씁니다. 이 메서드는 페이지 설정에 따라 자동으로 슬라이드를 생성하므로 `FitToPages(1,1)`을 사용하면 정확히 한 슬라이드가 만들어집니다.

### Expected output

`output.pptx`를 Microsoft PowerPoint에서 열어보세요:

* 슬라이드는 원본 Excel 파일의 `A1:G20` 레이아웃을 그대로 반영합니다.  
* 모든 텍스트 상자, 도형 및 차트가 네이티브 PowerPoint 객체로 나타나며 추가 편집이 가능합니다.  
* 서식 손실이 없습니다—폰트, 색상, 테두리가 그대로 유지됩니다.

## Step 5: Verify editability and troubleshoot common issues

1. **도형 편집 가능 여부 확인** – PowerPoint에서 도형을 마우스 오른쪽 버튼으로 클릭하고 **Edit Text**를 선택합니다. 옵션이 보이면 내보내기가 성공한 것입니다.  
2. **도형 누락** – 원본 Excel 도형이 이미지와 그룹화되어 있지 않은지 확인하세요; 그룹화된 객체는 단일 이미지로 렌더링될 수 있습니다.  
3. **큰 범위** – 내용이 너무 빽빽하게 보이면 인쇄 영역을 확대하거나 `FitToPages`를 `(2,1)`로 조정해 가로로 두 슬라이드에 걸쳐 배치합니다.  

> **Pro tip:** 기업 템플릿용 *Excel에서 PPTX를 생성*할 때는 워크시트 페이지 여백을 슬라이드 여백 설정에 맞추세요. 이렇게 하면 나중에 수동으로 위치를 조정해야 하는 작업이 줄어듭니다.

## Full working example

아래는 바로 복사·붙여넣기·실행할 수 있는 전체 `Program.cs` 파일입니다.



## What Should You Learn Next?

다음 튜토리얼들은 이 가이드에서 다룬 기술을 기반으로 하며, 추가 API 기능을 마스터하고 프로젝트에 다양한 구현 방식을 적용할 수 있도록 단계별 코드 예제와 설명을 제공합니다.

- [Copy pivot table and export Excel to PPTX with Aspose.Cells](/cells/english/net/converting-excel-files-to-other-formats/copy-pivot-table-and-export-excel-to-pptx-with-aspose-cells/)
- [Export Excel Workbook and Worksheet Properties to HTML Using Aspose.Cells for .NET](/cells/english/net/workbook-operations/export-excel-properties-to-html-aspose-cells-net/)
- [How to Export Excel to HTML with Grid Lines Using Aspose.Cells for .NET](/cells/english/net/workbook-operations/export-excel-to-html-grid-lines-aspose-cells-net/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}