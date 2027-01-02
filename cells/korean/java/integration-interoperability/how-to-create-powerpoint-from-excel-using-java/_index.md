---
category: general
date: 2027-01-01
description: Java로 Excel에서 PowerPoint를 만들기. Excel을 PPTX로 변환하고, Excel을 PPTX로 내보내며,
  몇 가지 명확한 단계로 Excel을 PowerPoint로 저장합니다.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create powerpoint from excel
- convert excel to pptx
- convert xlsx to pptx
- save excel as powerpoint
- export excel to pptx
language: ko
lastmod: 2027-01-01
og_description: Java를 사용하여 Excel에서 PowerPoint를 만들기. 이 튜토리얼에서는 Excel을 PPTX로 변환하고, Excel을
  PPTX로 내보내며, Aspose.Cells를 사용해 Excel을 PowerPoint로 저장하는 방법을 보여줍니다.
og_image_alt: Screenshot of Java code that creates a PowerPoint file from an Excel
  workbook
og_title: Java를 사용하여 Excel에서 PowerPoint 만들기 – 단계별 가이드
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: Create PowerPoint from Excel with Java. Convert Excel to PPTX, export
    Excel to PPTX, and save Excel as PowerPoint in a few clear steps.
  headline: How to create PowerPoint from Excel using Java
  type: TechArticle
- description: Create PowerPoint from Excel with Java. Convert Excel to PPTX, export
    Excel to PPTX, and save Excel as PowerPoint in a few clear steps.
  name: How to create PowerPoint from Excel using Java
  steps:
  - name: Expected output
    text: 'When you run the program, you should see:'
  - name: Converting a large workbook
    text: 'If the source Excel file contains many sheets or high‑resolution images,
      you may run into memory pressure. Consider enabling streaming mode:'
  - name: Preserving sheet order
    text: 'Aspose.Cells follows the original sheet order when creating slides. If
      you need a custom order, rearrange the sheets before saving:'
  - name: Converting only selected sheets
    text: 'You can limit the conversion to specific worksheets:'
  - name: Exporting to PDF instead of PPTX
    text: 'If you later decide to **convert xlsx to pptx** and then to PDF, you can
      reuse the same `PdfSaveOptions` but change the format:'
  - name: Next steps
    text: '* Explore **convert xlsx to pptx** with custom slide layouts by using `Worksheet.getPageSetup()`
      to control slide dimensions. * Combine this conversion with **Apache POI** if
      you need to manipulate Excel files before exporting. * Automate batch processing:
      loop over a directory of `.xlsx` files and '
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel
- PowerPoint
- File conversion
title: Java를 사용해 Excel에서 PowerPoint 만드는 방법
url: /ko/java/integration-interoperability/how-to-create-powerpoint-from-excel-using-java/
---

# How to create PowerPoint from Excel using Java

Java 애플리케이션에서 **Excel에서 PowerPoint 만들기**가 필요하다면, 이 가이드는 완전하고 바로 실행 가능한 솔루션을 제공합니다. **Excel을 PPTX로 변환**하고, 워크북의 차트와 테이블을 내보내며, 결과를 PowerPoint 프레젠테이션으로 저장하는 방법을 Aspose.Cells for Java 라이브러리를 사용해 보여줍니다.

이 튜토리얼은 필요한 모든 것을 다룹니다: 필수 의존성, 전체 코드 목록, 각 라인이 중요한 이유에 대한 설명, 대용량 워크북이나 사용자 정의 시트 레이아웃과 같은 일반적인 엣지 케이스를 처리하기 위한 팁. 끝까지 따라오면 어떤 Java 프로젝트에도 변환 기능을 통합할 수 있습니다.

## Prerequisites

시작하기 전에 다음을 준비하세요:

* Java Development Kit 17 이상.  
* Maven 3.6+ (또는 선호한다면 Gradle).  
* 유효한 Aspose.Cells for Java 라이선스 (무료 평가판도 테스트에 사용 가능).  
* PowerPoint 파일에 표시하고 싶은 데이터나 차트가 포함된 Excel 파일(`.xlsx`).

> **Pro tip:** Excel 파일을 프로젝트의 `resources` 폴더와 같은 디렉터리에 두면 경로 관련 오류를 피할 수 있습니다.

## Add Aspose.Cells to your project

Maven을 사용하는 경우 `pom.xml`에 다음 의존성을 추가합니다:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest version -->
</dependency>
```

Gradle을 사용하는 경우 `build.gradle`에 이 줄을 넣으세요:

```gradle
implementation 'com.aspose:aspose-cells:24.9'
```

이 좌표는 변환 코드에서 사용되는 `Workbook`, `PdfSaveOptions`, `SaveFormat` 클래스를 제공하는 **Aspose.Cells** 라이브러리를 가져옵니다.

## Step 1: Load the workbook that contains the charts

첫 번째 작업은 Excel 워크북을 여는 것입니다. `Workbook`은 파일 전체를 메모리로 읽어 시트, 차트, 서식에 접근할 수 있게 합니다.

```java
import com.aspose.cells.Workbook;
import com.aspose.cells.SaveFormat;

public class ExcelToPowerPoint {
    public static void main(String[] args) throws Exception {
        // Load the workbook containing the charts and data
        Workbook workbook = new Workbook("src/main/resources/charts.xlsx");
```

*Why this matters:* 워크북을 로드하면 파일 형식이 검증되고 모든 내부 객체가 준비됩니다. 파일이 없거나 손상된 경우 Aspose.Cells는 명확한 `FileNotFoundException` 또는 `CellsException`을 발생시키며, 이를 잡아 사용자 친화적인 오류 메시지를 제공할 수 있습니다.

## Step 2: Configure the save options for PowerPoint export

Aspose.Cells는 `PdfSaveOptions`를 사용해 대상 형식이 PowerPoint(`.pptx`)일 때 Excel 내용이 어떻게 변환되는지 제어합니다. **editable text boxes**를 활성화하면 결과 PPTX의 텍스트 도형을 PowerPoint에서 직접 편집할 수 있습니다.

```java
        // Create save options specific to PPTX conversion
        com.aspose.cells.PdfSaveOptions saveOptions = new com.aspose.cells.PdfSaveOptions();
        // Export shapes as editable text boxes so users can modify them later
        saveOptions.setExportEditableTextBoxes(true);
```

*Why this matters:* 기본적으로 도형은 정적 이미지로 렌더링되어 사용자가 제목이나 레이블을 편집할 수 없습니다. `setExportEditableTextBoxes(true)`를 설정하면 원본 텍스트가 PowerPoint 텍스트 프레임으로 보존되어 변환 **save excel as powerpoint**이 실제로 다운스트림 편집에 유용해집니다.

## Step 3: Save the workbook as a PowerPoint file

이제 Aspose.Cells에 워크북을 `.pptx` 파일로 저장하도록 지시합니다. `save` 메서드는 출력 경로와 `SaveFormat.PPTX` 상수를 받습니다.

```java
        // Save the workbook as a PowerPoint presentation
        workbook.save("output/presentation.pptx", SaveFormat.PPTX, saveOptions);
        System.out.println("PowerPoint file created successfully.");
    }
}
```

*Why this matters:* `save` 호출이 핵심 작업을 수행합니다: 각 워크시트가 슬라이드로 변환되고, 차트는 PowerPoint 차트 객체가 되며, 테이블은 편집 가능한 PowerPoint 테이블이 됩니다. 이전 단계에서 설정한 옵션을 그대로 적용하므로 결과 파일은 완전히 편집 가능합니다.

## Full, runnable example

세 단계를 하나로 합치면 즉시 컴파일하고 실행할 수 있는 독립형 Java 클래스를 얻을 수 있습니다:

```java
import com.aspose.cells.Workbook;
import com.aspose.cells.SaveFormat;
import com.aspose.cells.PdfSaveOptions;

public class ExcelToPowerPoint {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook containing the charts
        Workbook workbook = new Workbook("src/main/resources/charts.xlsx");

        // 2️⃣ Configure export options to keep text editable
        PdfSaveOptions saveOptions = new PdfSaveOptions();
        saveOptions.setExportEditableTextBoxes(true);   // makes shapes editable in PPTX

        // 3️⃣ Convert Excel to PPTX and write the file
        workbook.save("output/presentation.pptx", SaveFormat.PPTX, saveOptions);

        System.out.println("PowerPoint file created successfully at output/presentation.pptx");
    }
}
```

### Expected output

프로그램을 실행하면 다음과 같은 출력이 표시됩니다:

```
PowerPoint file created successfully at output/presentation.pptx
```

`output/presentation.pptx`를 Microsoft PowerPoint에서 열어 보세요. 각 워크시트가 별개의 슬라이드로 나타나고, 차트는 완전하게 작동하며, 모든 텍스트 박스를 직접 편집할 수 있습니다.

## Handling common variations and edge cases

### Converting a large workbook

소스 Excel 파일에 시트가 많거나 고해상도 이미지가 포함된 경우 메모리 압박이 발생할 수 있습니다. 스트리밍 모드를 활성화해 보세요:

```java
PdfSaveOptions saveOptions = new PdfSaveOptions();
saveOptions.setExportEditableTextBoxes(true);
saveOptions.setUseMemoryCache(true); // reduces heap usage
```

### Preserving sheet order

Aspose.Cells는 슬라이드 생성 시 원본 시트 순서를 따릅니다. 사용자 정의 순서가 필요하면 저장하기 전에 시트 순서를 재배열하세요:

```java
workbook.getWorksheets().moveTo(2, 0); // move sheet at index 2 to the first position
```

### Converting only selected sheets

특정 워크시트만 변환하도록 제한할 수 있습니다:

```java
saveOptions.setSheetIndex(0); // export only the first sheet as a slide
```

### Exporting to PDF instead of PPTX

나중에 **convert xlsx to pptx** 후 PDF로 변환하고 싶다면 동일한 `PdfSaveOptions`를 재사용하되 포맷만 변경하면 됩니다:

```java
workbook.save("output/presentation.pdf", SaveFormat.PDF, saveOptions);
```

## Best practices and troubleshooting

| Situation                              | Recommended action |
|----------------------------------------|--------------------|
| `java.lang.OutOfMemoryError`           | `setUseMemoryCache(true)`를 활성화하고 JVM `-Xmx` 플래그를 늘리세요. |
| Text boxes appear as images            | `save` 전에 `setExportEditableTextBoxes(true)`가 설정됐는지 확인하세요. |
| Slides are missing charts              | Excel 파일에서 차트가 숨겨져 있지 않은지 확인하세요; Aspose.Cells는 숨긴 객체를 건너뜁니다. |
| License exception                      | 워크북을 로드하기 전에 `License license = new License(); license.setLicense("Aspose.Cells.lic");`와 같이 유효한 Aspose.Cells 라이선스를 적용하세요. |

## Conclusion

이제 Java와 Aspose.Cells를 사용해 **Excel에서 PowerPoint 만들기** 방법을 알게 되었습니다. 튜토리얼을 통해 **Excel을 PPTX로 변환**, **Excel을 PPTX로 내보내기**, **Excel을 PowerPoint로 저장**하면서 편집 가능한 텍스트를 보존하는 방법을 배웠습니다. `PdfSaveOptions`를 조정하고 메모리 고려 사항을 처리하면 이 솔루션을 다양한 실제 시나리오에 맞게 적용할 수 있습니다.

### Next steps

* `Worksheet.getPageSetup()`을 사용해 슬라이드 크기를 제어하면서 **convert xlsx to pptx**를 사용자 정의 슬라이드 레이아웃으로 확장해 보세요.  
* 내보내기 전에 Excel 파일을 조작해야 한다면 **Apache POI**와 결합하세요.  
* 배치 처리 자동화: `.xlsx` 파일이 들어 있는 디렉터리를 순회하면서 각각에 대해 PowerPoint를 생성하세요.

다양한 차트 유형, 테이블 스타일, 슬라이드 전환 효과를 실험해 보세요. 동일한 패턴을 다른 문서 형식에도 적용할 수 있으니 PDF, 이미지, 혹은 HTML 보고서를 Excel 데이터에서 생성하도록 확장할 수 있습니다. Happy coding!

## What Should You Learn Next?

다음 튜토리얼들은 이 가이드에서 다룬 기술을 기반으로 하며, 밀접하게 관련된 주제를 다룹니다. 각 리소스는 단계별 설명과 완전한 작업 코드 예제를 포함하고 있어 추가 API 기능을 마스터하고 프로젝트에 다양한 구현 방식을 적용하는 데 도움이 됩니다.

- [Create PowerPoint from Excel – Full Java Guide](/cells/english/java/integration-interoperability/create-powerpoint-from-excel-full-java-guide/)
- [How to export Excel sheet to PowerPoint with Aspose.Cells in Java](/cells/english/java/excel-import-export/how-to-export-excel-sheet-to-powerpoint-with-aspose-cells-in/)
- [How to export shape from Excel to PowerPoint using Java](/cells/english/java/integration-interoperability/how-to-export-shape-from-excel-to-powerpoint-using-java/)