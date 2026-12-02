---
category: general
date: 2026-12-02
description: Aspose.Cells Java를 사용하여 Excel에서 피벗 테이블을 복제하는 방법. 행을 복사하고 피벗을 보존하며 워크북을
  효율적으로 저장하는 방법을 배워보세요.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to duplicate pivot
- how to copy rows
- copy rows excel workbook
- copy rows with pivot
- aspose.cells copy rows
language: ko
lastmod: 2026-12-02
og_description: Aspose.Cells Java를 사용하여 피벗 테이블을 복제하는 방법. 행을 복사하고 피벗을 그대로 유지하며 워크북을
  저장하는 단계별 가이드를 따라보세요.
og_image_alt: Screenshot showing how to duplicate pivot tables by copying rows in
  an Excel workbook
og_title: Aspose.Cells Java를 이용한 Excel 피벗 테이블 복제
schemas:
- author: Aspose
  dateModified: '2026-12-02'
  description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  headline: How to duplicate pivot tables using Aspose.Cells Java
  type: TechArticle
- description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  name: How to duplicate pivot tables using Aspose.Cells Java
  steps:
  - name: Common variations
    text: '| Variation | Code snippet | When to use | |-----------|--------------|-------------|
      | Copy a different range | `worksheet.getCells().copyRows(5, 10, 50);` | When
      the pivot starts at a later row. | | Preserve original formatting only | `CopyOptions
      options = new CopyOptions(); options.setPasteType('
  - name: 1. Multiple pivot tables on the same sheet
    text: 'If the source range includes more than one pivot, `copyRows` duplicates
      **all** pivots in that range. To copy a single pivot, isolate its range first:'
  - name: 2. Large workbooks
    text: Copying thousands of rows can consume memory. Use `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)`
      to let Aspose.Cells work in a low‑memory mode.
  - name: 3. Preserving formulas that reference the original pivot
    text: 'Formulas that point to the original pivot remain unchanged. If you need
      them to reference the new pivot, adjust the formulas after copying:'
  - name: 4. When the pivot uses an external data source
    text: The duplicated pivot continues to use the same external connection. Ensure
      the connection is still valid, or recreate it using `PivotTable.setDataSource()`.
  - name: 5. Copying rows without a pivot
    text: If the source range does **not** contain a pivot, `copyRows` behaves like
      a normal row copy. This is useful when you want to **copy rows excel workbook**
      for other purposes, such as moving header rows.
  type: HowTo
- questions:
  - answer: Yes. By default Aspose.Cells copies values, formulas, formats, and merged
      cells. Use `CopyOptions` to change this behavior.
    question: Does `copyRows` also copy cell styles?
  - answer: Not directly with `copyRows`. Instead, copy the range to a `Range` object
      and then use `range.copy(anotherWorksheet.getCells())`.
    question: Can I copy rows to a different worksheet?
  - answer: 'The method overwrites existing rows starting at the destination index.
      Clear the target rows first if you need to preserve them. ## Conclusion You
      now know **how to duplicate pivot** tables in an Excel workbook by using Aspose.Cells
      Java’s `copyRows` method {{< /blocks/products/pf/tutorial-page-sect'
    question: What if the destination row already contains data?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
- Pivot tables
title: Aspose.Cells Java를 사용하여 피벗 테이블 복제하는 방법
url: /ko/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Cells Java를 사용하여 피벗 테이블 복제하는 방법

Excel 워크북에서 **how to duplicate pivot** 테이블을 복제해야 하는 경우, 이 가이드는 완전하고 바로 실행할 수 있는 솔루션을 보여줍니다. 원본 피벗이 포함된 행을 복사하면 Aspose.Cells가 자동으로 새 위치에 복제된 피벗을 생성하며 모든 데이터 연결 및 서식을 보존합니다.

피벗 테이블이 포함된 경우 Excel에서 행을 복사하는 것은 까다로울 수 있지만, Aspose.Cells가 기본 범위 로직을 처리해 줍니다. 아래 섹션에서는 **how to copy rows** 방법을 확인하고, 피벗을 그대로 유지하며, 수정된 파일을 저장하는 과정을 순수 Java 코드로 보여줍니다.

## 사전 요구 사항

- IDE에 Java 17(또는 그 이상)이 설치되고 구성되어 있어야 합니다.
- Aspose.Cells for Java 23.9 이상 버전. [Aspose 웹사이트](https://purchase.aspose.com/)에서 구입할 수 있습니다.
- 첫 번째 워크시트에 최소 하나의 피벗 테이블이 포함된 Excel 워크북(`input.xlsx`).
- Java 프로젝트 구조와 Maven/Gradle 의존성 관리에 대한 기본적인 이해.

## 단계 1: 피벗 테이블이 포함된 워크북 로드하기

첫 번째 작업은 소스 워크북을 여는 것입니다. Aspose.Cells는 파일을 `Workbook` 객체로 읽어들여 모든 워크시트, 셀 및 피벗 테이블에 접근할 수 있게 합니다.

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");
```

**왜 중요한가:** 파일을 로드하면 메모리 내 표현이 생성되어, **copy rows with pivot**와 같은 후속 작업이 디스크상의 원본 파일을 변경하지 않고 수행됩니다.

## 단계 2: 피벗이 위치한 워크시트에 접근하기

대부분의 워크북은 피벗을 첫 번째 시트에 배치하지만, 인덱스나 이름으로 원하는 시트를 선택할 수 있습니다. 여기서는 첫 번째 워크시트(`0` 기반 인덱스)를 가져옵니다.

```java
        // Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

**팁:** 피벗이 여러 개 있는 경우, 행을 복사하기 전에 `worksheet.getPivotTables().get(index)`를 사용하여 특정 피벗을 지정하세요.

## 단계 3: 행 0‑20을 복사하여 행 30에 시작하기 (피벗 복제)

`copyRows` 메서드는 임베디드 피벗 테이블을 포함한 전체 행 블록을 복사합니다. 아래 호출은 행 0‑20을 복사하고 복제본을 행 30부터 삽입합니다.

```java
        // Copy rows 0‑20 to start at row 30.
        // This range copy also duplicates the pivot table within the new area.
        worksheet.getCells().copyRows(0, 20, 30);
```

**작동 방식:**  
- `firstRow` = 0 – 복사할 첫 번째 행의 인덱스(0 기반).  
- `totalRows` = 20 – 복사할 행 수.  
- `newRowIndex` = 30 – 대상 시작 행.  

소스 범위에 피벗이 포함되어 있기 때문에, Aspose.Cells는 대상 범위에 새로운 피벗 정의를 자동으로 생성합니다. 이는 피벗 캐시를 수동으로 재생성하지 않고 **how to duplicate pivot**를 수행하는 핵심입니다.

### 일반적인 변형

| 변형 | 코드 스니펫 | 사용 시점 |
|-----------|--------------|-------------|
| 다른 범위 복사 | `worksheet.getCells().copyRows(5, 10, 50);` | 피벗이 더 아래 행에서 시작할 때. |
| 원본 서식만 보존 | `CopyOptions options = new CopyOptions(); options.setPasteType(PasteType.ALL); worksheet.getCells().copyRows(0, 20, 30, options);` | 복사할 항목을 세밀하게 제어해야 할 경우. |
| 여러 피벗 복제 | Loop over `worksheet.getPivotTables()` and call `copyRows` for each pivot’s range. | 같은 시트에 여러 피벗 테이블이 있는 워크북. |

## 단계 4: 수정된 워크북 저장하기

복사 작업이 끝난 후 워크북을 디스크에 다시 씁니다. 원본 파일을 덮어쓰거나 새 파일을 만들 수 있습니다.

```java
        // Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**결과 확인:** `output.xlsx`를 Excel에서 열어보세요. 원본 피벗 테이블은 그대로 유지되고, 행 31부터 시작하는 두 번째 피벗이 표시됩니다(행은 0 기반이므로 행 30은 31번째 행). 모든 데이터 필드, 필터 및 계산된 항목이 보존됩니다.

## 전체 실행 가능한 예제

위의 내용을 종합하면, 바로 Java 클래스에 붙여넣어 실행할 수 있는 전체 프로그램은 다음과 같습니다:

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");

        // 2️⃣ Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);

        // 3️⃣ Copy rows 0‑20 to start at row 30.
        //    This duplicates the pivot table together with its data.
        worksheet.getCells().copyRows(0, 20, 30);

        // 4️⃣ Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**예상 출력:**  
- `output.xlsx`에는 원래 위치에 원본 피벗이 포함됩니다.  
- 두 번째 피벗이 행 31부터 나타나며, 원본 레이아웃 및 데이터 소스를 그대로 복제합니다.

이제 복제된 피벗을 비교 분석, 다른 기간에 대한 보고, 혹은 단순히 백업 복사본으로 사용할 수 있습니다.

## 엣지 케이스 및 모범 사례 팁

### 1. 동일 시트에 여러 피벗 테이블

소스 범위에 피벗이 두 개 이상 포함된 경우, `copyRows`는 해당 범위에 있는 **전체** 피벗을 복제합니다. 단일 피벗만 복사하려면 먼저 해당 피벗의 범위를 분리하세요:

```java
int pivotStart = worksheet.getPivotTables().get(0).getRow();
int pivotRows = worksheet.getPivotTables().get(0).getRowCount();
worksheet.getCells().copyRows(pivotStart, pivotRows, newRow);
```

### 2. 대용량 워크북

수천 개의 행을 복사하면 메모리를 많이 사용할 수 있습니다. `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)`를 사용하여 Aspose.Cells가 저메모리 모드로 작동하도록 하세요.

### 3. 원본 피벗을 참조하는 수식 보존

원본 피벗을 참조하는 수식은 변경되지 않습니다. 새 피벗을 참조하도록 하려면 복사 후 수식을 조정하세요:

```java
worksheet.getCells().replace("\\$A\\$1", "$A$31", new ReplaceOptions(ReplaceOptions.REGEX));
```

### 4. 피벗이 외부 데이터 소스를 사용하는 경우

복제된 피벗은 동일한 외부 연결을 계속 사용합니다. 연결이 여전히 유효한지 확인하거나 `PivotTable.setDataSource()`를 사용해 다시 생성하세요.

### 5. 피벗 없이 행 복사

소스 범위에 피벗이 **포함되지 않은** 경우, `copyRows`는 일반 행 복사와 동일하게 동작합니다. 이는 헤더 행을 이동하는 등 다른 목적을 위해 **copy rows excel workbook**을 수행하려는 경우에 유용합니다.

## 자주 묻는 질문

**Q: Does `copyRows` also copy cell styles?**  
A: Yes. By default Aspose.Cells copies values, formulas, formats, and merged cells. Use `CopyOptions` to change this behavior.

**Q: Can I copy rows to a different worksheet?**  
A: Not directly with `copyRows`. Instead, copy the range to a `Range` object and then use `range.copy(anotherWorksheet.getCells())`.

**Q: What if the destination row already contains data?**  
A: The method overwrites existing rows starting at the destination index. Clear the target rows first if you need to preserve them.

## 결론

이제 Aspose.Cells Java의 `copyRows` 메서드를 사용하여 Excel 워크북에서 **how to duplicate pivot** 테이블을 복제하는 방법을 알게 되었습니다.

## 다음에 배워야 할 내용은?

다음 튜토리얼은 이 가이드에서 시연한 기술을 기반으로 하는 밀접한 관련 주제를 다룹니다. 각 리소스에는 단계별 설명과 함께 완전한 작동 코드 예제가 포함되어 있어 추가 API 기능을 마스터하고 프로젝트에서 대체 구현 방식을 탐색하는 데 도움이 됩니다.

- [Java에서 Aspose.Cells를 사용하여 피벗 테이블 복사하기 – 단계별 가이드](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-table-in-java-with-aspose-cells-step-by-st/)
- [Java에서 Excel 워크북 간 피벗 테이블 복사하기](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/)
- [Aspose.Cells for Java를 사용하여 Excel에서 피벗 테이블 만들기: 종합 가이드](/cells/english/java/data-analysis/create-pivot-tables-excel-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}