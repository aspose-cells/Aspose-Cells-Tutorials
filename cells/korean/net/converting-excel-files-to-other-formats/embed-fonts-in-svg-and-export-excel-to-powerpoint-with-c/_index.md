---
category: general
date: 2026-11-28
description: Aspose.Cells for .NET을 사용하여 SVG에 글꼴을 포함하고, Excel을 PowerPoint로 내보내는 방법,
  워크북을 SVG로 저장하는 방법, 그리고 C#에서 JSON으로 Excel을 채우는 방법을 배웁니다.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- embed fonts in svg
- export excel to powerpoint
- save workbook as svg
- populate excel from json
language: ko
lastmod: 2026-11-28
og_description: Aspose.Cells for .NET을 사용하여 SVG에 글꼴을 포함하고, Excel을 PowerPoint로 내보내며,
  워크북을 SVG로 저장하고, C#로 JSON에서 Excel을 채웁니다.
og_image_alt: Screenshot showing an SVG file with embedded fonts generated from a
  C# workbook
og_title: SVG에 글꼴 포함 및 Excel을 PowerPoint로 내보내기 – C# 가이드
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
title: SVG에 글꼴 삽입 및 C#로 Excel을 PowerPoint로 내보내기
url: /ko/net/converting-excel-files-to-other-formats/embed-fonts-in-svg-and-export-excel-to-powerpoint-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C#를 사용하여 SVG에 글꼴 삽입 및 Excel을 PowerPoint로 내보내기

C#에서 Excel 파일을 다룰 때 **SVG에 글꼴을 삽입**해야 한다면, 이 가이드는 완전한 엔드‑투‑엔드 솔루션을 제공합니다. 또한 **Excel을 PowerPoint로 내보내기**, **워크북을 SVG로 저장하기**, 그리고 Aspose.Cells for .NET을 사용하여 **JSON에서 Excel 채우기** 방법을 배울 수 있습니다.

이러한 시나리오는 보고 대시보드를 구축하거나, 인쇄 가능한 그래픽을 생성하거나, 데이터 기반 프레젠테이션을 자동화할 때 일반적입니다. 튜토리얼이 끝날 때쯤이면 .NET 프로젝트에 바로 넣어 사용할 수 있는 네 개의 실행 가능한 코드 샘플을 얻게 됩니다.

## 사전 요구 사항

- .NET 6.0 이상 (코드는 .NET Framework 4.7+에서도 작동합니다)
- Aspose.Cells for .NET NuGet 패키지 (`Install-Package Aspose.Cells`)
- C# 및 JSON 구문에 대한 기본적인 이해
- Visual Studio 2022와 같은 IDE (`.cs` 파일을 지원하는 편집기라면 모두 사용 가능)

---

![SVG에 글꼴을 삽입한 예시](/images/embed-fonts-svg.png){: .align-center }

*위 이미지는 글꼴 데이터가 삽입된 SVG 파일을 보여주며, 텍스트가 모든 장치에서 올바르게 렌더링되도록 보장합니다.*

## 1. Aspose.Cells를 사용하여 SVG에 글꼴 삽입

글꼴을 삽입하면 생성된 SVG가 원본 서체가 설치되지 않은 경우에도 모든 브라우저에서 동일하게 보입니다. Aspose.Cells는 이를 위해 `SvgSaveOptions`에 두 가지 속성을 제공합니다:

- `EmbedFonts` – SVG 내부에 글꼴 파일을 포함합니다.
- `FontVariationSelectors` – 유니코드 변형 선택자 지원을 추가합니다(복잡한 스크립트에 유용).

### 단계별 구현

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

**왜 작동하나요:**  
`EmbedFonts`는 워크북에서 참조하는 글꼴 파일을 SVG의 `<defs>` 섹션으로 복사합니다. 브라우저가 파일을 로드하면 삽입된 `<font-face>` 정의를 읽어 Excel에 표시된 대로 텍스트를 정확히 렌더링합니다. `FontVariationSelectors`는 유니코드 변형 선택자가 필요한 문자(예: 이모지 또는 특정 아시아 스크립트)가 보존되도록 합니다.

**일반적인 함정**

- 소스 워크북은 코드가 실행되는 머신에 설치된 글꼴을 사용해야 합니다. 그렇지 않으면 Aspose가 글꼴을 삽입할 수 없습니다.
- 큰 글꼴 파일은 SVG 크기를 증가시킵니다. 실제로 필요한 글꼴만 사용하십시오.

---

## 2. 워크북을 SVG로 저장 (글꼴 삽입 없이)

때때로 가벼운 SVG만 필요하고 뷰어에 설치된 글꼴에 의존해도 괜찮을 때가 있습니다. 동일한 `SvgSaveOptions` 클래스를 사용하면 삽입을 끌 수 있습니다.

### 코드 예시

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

**결과:** 생성된 `Sample.svg`는 원본 글꼴 패밀리 이름을 참조하는 일반 텍스트 요소를 포함합니다. 뷰어에 해당 글꼴이 없으면 텍스트는 시스템 기본값으로 대체됩니다.

---

## 3. OLE 객체를 편집 가능하게 유지하면서 Excel을 PowerPoint로 내보내기

PowerPoint 프레젠테이션에서는 차트, 표 또는 기타 OLE 객체를 삽입하고 내보낸 후에도 편집 가능하도록 유지해야 할 때가 많습니다. Aspose.Cells의 `PresentationExportOptions`는 OLE 콘텐츠를 보존하는 단일 스위치를 제공합니다.

### 단계별 구현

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

**설명:**  
`ExportOleObjects`가 `true`이면 워크시트의 각 OLE 객체가 원본 삽입 파일을 보존하는 PowerPoint 기본 도형으로 변환됩니다. 사용자는 PowerPoint에서 해당 도형을 더블 클릭하여 OLE 콘텐츠를 원본 애플리케이션(Word, Excel 등)에서 열고 직접 편집할 수 있습니다.

**팁**

- 대상 PowerPoint 뷰어가 OLE 편집을 지원하는지 확인하십시오(데스크톱 PowerPoint는 지원하지만 일부 온라인 뷰어는 지원하지 않을 수 있습니다).
- 큰 OLE 객체는 PPTX 크기를 증가시킵니다; 삽입하기 전에 이미지를 압축하는 것을 고려하십시오.

---

## 4. Smart Marker를 사용하여 JSON에서 Excel 채우기 (마스터‑디테일)

Smart Marker를 사용하면 루프 코드를 작성하지 않고도 JSON, XML 또는 DataTable 데이터를 Excel 템플릿에 병합할 수 있습니다. `RepeatWorksheet` 옵션은 각 마스터 레코드마다 새 워크시트를 생성하며, 주문과 라인 아이템 같은 마스터‑디테일 보고서에 적합합니다.

### 전체 단계별 안내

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

**작동 방식:**  
Smart Marker는 `${}` 로 둘러싸인 자리 표시자를 템플릿에서 검색합니다. `RepeatWorksheet`가 `true`이면 프로세서는 최상위 JSON 객체(각 주문)마다 템플릿 워크시트를 복제합니다. 복제된 각 시트 안에서 `Lines` 배열이 테이블로 확장되어 고전적인 마스터‑디테일 레이아웃을 만듭니다.

**고려해야 할 경계 상황**

- JSON 구조에 null 값이 포함되어 있으면 Smart Marker는 빈 셀을 기록합니다; 이 동작은 `sm.Options.NullValue`로 사용자 정의할 수 있습니다.
- 큰 JSON 페이로드는 메모리 사용량을 높일 수 있으므로 데이터를 스트리밍하거나 배치 처리하는 것을 고려하십시오.

---

## 5. 전체 합치기 – 완전한 샘플 프로젝트

아래는 네 가지 시나리오를 모두 하나의 실행 파일에서 보여주는 최소 콘솔 애플리케이션입니다. 파일 경로를 조정한 후 실행할 수 있습니다.



## 다음에 배워야 할 내용은?

다음 튜토리얼은 이 가이드에서 시연한 기술을 기반으로 하는 밀접한 관련 주제를 다룹니다. 각 자료에는 전체 작업 코드 예제와 단계별 설명이 포함되어 있어 추가 API 기능을 마스터하고 자체 프로젝트에서 대체 구현 방식을 탐색하는 데 도움이 됩니다.

- [Excel 파일을 SVG 및 PowerPoint로 변환할 때 SVG에 글꼴을 삽입하는 방법](/cells/english/net/converting-excel-files-to-other-formats/how-to-embed-fonts-in-svg-when-converting-excel-files-to-svg/)
- [Aspose.Cells for .NET를 사용하여 사용자 지정 글꼴로 Excel 워크북을 PDF로 저장하기](/cells/english/net/workbook-operations/save-excel-workbook-pdf-custom-fonts-aspose-cells-net/)
- [HTML에 글꼴 삽입 – Aspose.Cells로 Excel 워크북을 HTML로 내보내기](/cells/english/net/exporting-excel-to-html-with-advanced-options/embed-fonts-in-html-export-excel-workbook-to-html-with-aspos/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}