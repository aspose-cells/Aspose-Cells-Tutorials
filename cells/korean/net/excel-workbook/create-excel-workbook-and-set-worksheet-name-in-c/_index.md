---
category: general
date: 2026-12-28
description: C#에서 엑셀 워크북을 만들고 사용자 정의 메타데이터를 작성하면서 엑셀 워크시트의 이름을 지정합니다. 이 단계별 가이드를 따라
  XLSB 파일을 생성하세요.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook
- set worksheet name
- name excel worksheet
- create worksheet with name
- write custom metadata
language: ko
lastmod: 2026-12-28
og_description: C#에서 엑셀 워크북을 생성하고 사용자 정의 메타데이터를 작성하면서 엑셀 워크시트의 이름을 지정합니다. 이 튜토리얼은
  완전하고 실행 가능한 솔루션을 보여줍니다.
og_image_alt: Create excel workbook illustration showing a saved XLSB file with custom
  metadata
og_title: C#에서 엑셀 워크북 만들고 워크시트 이름 설정하기 – 전체 가이드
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
title: C#에서 엑셀 워크북을 만들고 워크시트 이름 설정
url: /ko/net/excel-workbook/create-excel-workbook-and-set-worksheet-name-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C#에서 Excel 워크북 만들기 및 워크시트 이름 설정

프로그램matically **Excel 워크북 만들기** 필요가 있다면, 이 가이드가 정확히 어떻게 하는지 보여줍니다. 워크시트 이름을 설정하고, 사용자 정의 메타데이터를 추가하며, 파일을 바이너리 XLSB 워크북으로 저장하는 방법을 몇 단계에 걸쳐 배울 수 있습니다.

Excel 파일 작업은 보고서 작성, 데이터 내보내기 또는 자동 문서 생성에 흔히 요구됩니다. 이 튜토리얼은 프로젝트 설정부터 최종 저장 파일까지 필요한 모든 것을 다루며, Aspose.Cells 라이브러리를 사용합니다. 이 라이브러리는 호스트 머신에 Microsoft Office가 없어도 XLSB 형식을 처리할 수 있기 때문입니다.

## 사전 요구 사항

시작하기 전에 다음이 준비되어 있는지 확인하세요:

* .NET 6.0 SDK 또는 그 이후 버전 (코드는 .NET Framework 4.6+에서도 작동합니다).  
* Visual Studio 2022 또는 VS Code와 같은 개발 환경.  
* **Aspose.Cells for .NET** NuGet 패키지 (`Install-Package Aspose.Cells`).  
* 지정할 출력 디렉터리에 대한 쓰기 권한.

추가 설정은 필요하지 않습니다; 라이브러리는 XLSB에 필요한 모든 코덱을 포함하고 있습니다.

## 단계 1: Aspose.Cells로 Excel 워크북 만들기

첫 번째 작업은 **Workbook** 객체를 인스턴스화하는 것입니다. 이 객체는 전체 Excel 파일을 나타내며 워크시트 컬렉션에 접근할 수 있게 해줍니다.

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

이와 같이 워크북을 만들면 파일이 **in memory** 상태가 되어 디스크에 쓰기 전에 추가 수정이 가능해집니다.

## 단계 2: 워크시트 이름 설정 (set worksheet name)

이제 워크시트 참조가 있으므로 **set worksheet name** 할 수 있습니다. 의미 있는 이름을 지정하면 사용자가 나중에 파일을 열었을 때 가독성이 향상됩니다.

```csharp
            // Step 2: Rename the default worksheet
            sheet.Name = "DataSheet";

            // Alternative: create a new worksheet with a specific name
            // Worksheet newSheet = workbook.Worksheets.Add("Summary");
```

`Name` 속성은 **name excel worksheet** 하는 가장 직접적인 방법입니다. 나중에 **create worksheet with name** 이 필요하면 주석에 표시된 대로 `Add(string)` 오버로드를 사용하세요.

## 단계 3: 사용자 정의 메타데이터 쓰기 (write custom metadata)

Excel 워크북은 *custom document properties* 라는 임의의 키‑값 쌍을 저장할 수 있습니다. 이는 보고서 ID, 작성자 정보 또는 기타 비즈니스 컨텍스트를 추적하는 데 유용합니다.

```csharp
            // Step 3: Add custom document properties to the workbook
            workbook.CustomDocumentProperties.Add("ReportId", 12345);
            workbook.CustomDocumentProperties.Add("GeneratedBy", "MyApp");
```

`CustomDocumentProperties` 컬렉션은 사전처럼 동작합니다. 각 항목은 XLSX/XLSB 파일 내부에 영구 저장되며 다른 도구나 이후 애플리케이션 실행 시 읽어올 수 있습니다.

## 단계 4: 바이너리 XLSB 형식으로 워크북 저장

마지막으로 `Save` 메서드를 사용해 워크북을 디스크에 영구 저장합니다. `SaveFormat.Xlsb` 열거형은 Aspose.Cells에 표준 XLSX보다 더 압축된 바이너리 XLSB 파일을 쓰도록 지시합니다.

```csharp
            // Step 4: Save the workbook as an XLSB file
            string outputPath = @"YOUR_DIRECTORY\output.xlsb";
            workbook.Save(outputPath, SaveFormat.Xlsb);

            Console.WriteLine($"Workbook saved successfully to {outputPath}");
        }
    }
}
```

프로그램을 실행하면 새로 만든 파일 위치를 확인하는 콘솔 메시지가 표시됩니다.

### 예상 결과

* 지정된 디렉터리에 `output.xlsb` 파일이 생성됩니다.  
* Excel에서 파일을 열면 **DataSheet**라는 단일 시트가 표시됩니다.  
* **File → Info → Properties → Advanced Properties → Custom** 에서 두 개의 사용자 정의 속성(`ReportId` = 12345, `GeneratedBy` = MyApp)을 확인할 수 있습니다.

![Create excel workbook illustration](image.png){.align-center alt="사용자 정의 메타데이터가 포함된 저장된 XLSB 파일을 보여주는 Excel 워크북 생성 일러스트"}

## 일반적인 변형 및 엣지 케이스

### 특정 이름을 가진 여러 워크시트 추가

보고서에 여러 시트가 필요하면 `Add` 메서드를 반복합니다:

```csharp
Worksheet summary = workbook.Worksheets.Add("Summary");
Worksheet details = workbook.Worksheets.Add("Details");
```

### 기존 파일 처리

Excel에서 열려 있는 파일을 덮어쓰려고 하면 `IOException`이 발생합니다. `Save` 호출을 `try/catch` 블록으로 감싸 파일을 닫거나 새 이름을 선택하세요.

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

### 워크시트 수준 데이터 설정

셀을 채우려면 워크시트의 `Cells` 컬렉션을 사용합니다:

```csharp
sheet.Cells["A1"].PutValue("Hello, world!");
sheet.Cells["B2"].PutValue(2024);
```

### 워크북 수준 사용자 정의 속성 설정

Step 3에서 보여준 것처럼 전체 워크북에 적용되는 메타데이터가 필요하면 `workbook.CustomDocumentProperties` 를 계속 사용하세요. Aspose.Cells에는 별도의 워크시트 수준 사용자 정의 속성 컬렉션이 없습니다.

## 전문가 팁

* **Performance tip:** 대용량 워크북을 만들 때는 모든 데이터를 채운 후에 `workbook.Settings.CalculateFormula = false` 로 자동 계산을 비활성화하세요.  
* **Memory tip:** 매우 큰 XLSB 파일의 경우 `Workbook.CreateStream` 같은 스트리밍 API를 고려해 전체 파일을 메모리에 로드하는 것을 피하세요.  
* **Compatibility tip:** XLSB는 Excel 2007 이후 버전에서 지원됩니다. 이전 버전을 지원해야 하면 `SaveFormat.Xlsx` 로 전환하세요.

## 결론

이제 Aspose.Cells를 사용해 C#에서 **Excel 워크북 만들기**, **워크시트 이름 설정**, **사용자 정의 메타데이터 쓰기** 방법을 알게 되었습니다. 완전한 솔루션은 깨끗하고 재사용 가능한 패턴을 보여주며, 다중 시트 보고서, 풍부한 메타데이터, 또는 XLSX·CSV와 같은 대체 출력 형식으로 확장할 수 있습니다.

다음과 같은 주제를 탐색해 볼 수 있습니다:

* **populate cells with data** (`sheet.Cells["A1"].PutValue("Hello")`);
* **apply styling** (`Style style = workbook.CreateStyle(); style.Font.Color = System.Drawing.Color.Blue;`);
* **export to PDF** (`workbook.Save("report.pdf", SaveFormat.Pdf)`).

이 주제들은 여기서 다룬 개념을 직접 확장하며, 모든 .NET 애플리케이션에서 견고하고 자동화된 Excel 솔루션을 만드는 데 도움이 됩니다. 즐거운 코딩 되세요!

## 다음에 배울 내용은 무엇인가요?

다음 튜토리얼은 이 가이드에서 시연한 기술을 기반으로 하는 밀접한 관련 주제를 다룹니다. 각 리소스는 단계별 설명과 완전한 코드 예제를 포함해 추가 API 기능을 마스터하고 프로젝트에서 대체 구현 방식을 탐색하도록 돕습니다.

- [Excel 워크북 만들기 – 사용자 정의 속성 추가 및 XLSB로 저장](/cells/english/net/document-properties/create-excel-workbook-add-custom-properties-and-save-as-xlsb/)
- [Excel 워크북 만들기 및 C#에서 데이터 쓰기 – 전체 단계별 가이드](/cells/english/net/excel-workbook/create-excel-workbook-and-write-data-in-c-full-step-by-step/)
- [C#에서 Excel 워크북 만들기 및 워크시트에 날짜 추가](/cells/english/net/excel-workbook/create-excel-workbook-and-add-date-to-worksheet-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}