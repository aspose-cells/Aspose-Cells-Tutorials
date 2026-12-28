---
category: general
date: 2026-12-28
description: Aspose.Cells를 사용한 Java에서 범위 복사 방법. 선택한 셀을 내보내고, 엑셀 셀을 복사하며, 워크북 간에 워크시트
  데이터를 복제하는 방법을 배워보세요.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy range
- export selected cells
- copy excel cells
- copy range between workbooks
- duplicate worksheet data
language: ko
lastmod: 2026-12-28
og_description: Aspose.Cells를 사용한 Java에서 범위 복사 방법. 이 가이드는 선택한 셀을 내보내고, Excel 셀을 복사하며,
  워크북 간에 워크시트 데이터를 복제하는 방법을 보여줍니다.
og_image_alt: Screenshot of Java code that copies a range of cells between Excel workbooks
og_title: Java에서 범위 복사하는 방법 – 완전한 Aspose.Cells 튜토리얼
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  headline: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: How to copy range in Java with Aspose.Cells. Learn to export selected
    cells, copy excel cells, and duplicate worksheet data between workbooks.
  name: How to copy range in Java using Aspose.Cells – step‑by‑step guide
  steps:
  - name: Load the source workbook
    text: '```java import com.aspose.cells.*;'
  - name: Define the range you want to export selected cells
    text: '```java private static Range getSourceRange(Workbook source, String address)
      { // Access the first worksheet (index 0) – adjust if you need a different sheet.
      Worksheet sheet = source.getWorksheets().get(0); // Create a Range object that
      covers the address you specify. return sheet.getCells().create'
  - name: Copy the range to a new workbook
    text: '```java private static Workbook copyRangeToNewWorkbook(Range sourceRange)
      throws Exception { // Create an empty workbook that will receive the copied
      data. Workbook dest = new Workbook(); // Add a new worksheet named "Copy". The
      default sheet can be removed if you prefer. Worksheet destSheet = dest.'
  - name: Save the destination workbook
    text: '```java private static void saveDestination(Workbook dest, String outPath)
      throws Exception { // Saves the workbook in XLSX format. You can change the
      format by using a different extension. dest.save(outPath); } ```'
  - name: Full working example
    text: 'Putting the pieces together yields a concise program that demonstrates
      **copy range between workbooks**:'
  - name: Copying merged cells
    text: Merged cells are part of the range metadata. The `copyRange` call automatically
      reproduces the merge information. If you later need to unmerge them, call `destSheet.getCells().unmerge()`
      on the relevant area.
  - name: Preserving conditional formatting
    text: Conditional formatting rules attached to the source range travel with the
      copy operation. No extra code is required, but be aware that rules referencing
      external ranges may need adjustment after the copy.
  - name: Working with large files
    text: 'When copying ranges from workbooks larger than 100 MB, consider enabling
      **memory‑optimized loading**:'
  - name: Copying between different file formats
    text: Aspose.Cells supports XLS, XLSX, CSV, and ODS. The same code works; just
      change the file extensions in the `save` call. For CSV output, use `dest.save("out.csv",
      SaveFormat.CSV);`.
  type: HowTo
- questions:
  - answer: '`copyRange` works on a single worksheet at a time. To copy across sheets,
      repeat the process for each sheet and adjust the destination address accordingly.'
    question: Can I copy a range that spans multiple worksheets?
  - answer: The `copyRange` method overwrites any existing cells in the target area.
      If you need to preserve existing data, choose a destination address that does
      not intersect with populated cells.
    question: What if the destination workbook already contains data?
  - answer: 'Charts are not copied by `copyRange`. To duplicate charts, you must copy
      the entire worksheet (`sourceWorksheet.copy(destinationWorksheet)`) or recreate
      the chart programmatically. ## Recap You now know **how to copy range** in Java
      with Aspose.Cells, how to **export selected cells**, how to **copy '
    question: Does this approach keep chart objects linked to the copied cells?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
title: Aspose.Cells를 사용하여 Java에서 범위 복사하는 방법 – 단계별 가이드
url: /ko/java/range-management/how-to-copy-range-in-java-using-aspose-cells-step-by-step-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java에서 Aspose.Cells를 사용하여 범위 복사하는 방법 – 단계별 가이드

Java 애플리케이션에서 **범위 복사 방법**이 필요하다면, 이 튜토리얼은 바로 실행할 수 있는 솔루션을 제공합니다. 하나의 워크북에서 선택한 셀을 내보내고, Excel 셀을 다른 파일로 복사하며, 수식과 서식을 그대로 유지하는 방법을 확인할 수 있습니다.

예제는 최신 안정 버전인 Aspose.Cells for Java 23.12와 함께 작동합니다. 추가 서드파티 라이브러리는 필요 없으며, 코드는 Java 11+ 런타임에서 실행됩니다.

## 사전 요구 사항

* Java 11 이상이 설치되어 있어야 합니다.
* Maven 3.6+ (또는 다른 빌드 도구)로 의존성을 관리합니다.
* IntelliJ IDEA 또는 Eclipse와 같은 IDE – Java 코드를 컴파일할 수 있는 편집기라면 모두 사용 가능합니다.

`pom.xml`에 Aspose.Cells 의존성을 추가합니다:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.12</version>
    <classifier>jdk17</classifier> <!-- use jdk11 if you run on Java 11 -->
</dependency>
```

> **Pro tip:** Gradle를 선호한다면, 동일한 항목은 `implementation "com.aspose:aspose-cells:23.12"` 입니다.

## Java에서 범위 복사 방법 (핵심 단계)

이 과정은 세 가지 논리적 단계로 구성됩니다:

1. 원본 워크북을 로드합니다.
2. 원하는 범위를 정의하고 복사합니다.
3. 대상 워크북을 저장합니다.

각 단계는 별도의 메서드로 감싸져 있어, 더 큰 프로젝트에서 로직을 재사용할 수 있습니다.

### 단계 1: 원본 워크북 로드

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    private static Workbook loadSource(String path) throws Exception {
        // Loads the source Excel file from the given file system location.
        return new Workbook(path);
    }
}
```

*왜 중요한가*: 워크북을 로드하면 모든 워크시트, 스타일 및 수식의 메모리 내 표현이 생성됩니다. Aspose.Cells는 파일을 한 번만 파싱하므로 이후 작업이 빠릅니다.

### 단계 2: 내보낼 선택된 셀의 범위 정의

```java
private static Range getSourceRange(Workbook source, String address) {
    // Access the first worksheet (index 0) – adjust if you need a different sheet.
    Worksheet sheet = source.getWorksheets().get(0);
    // Create a Range object that covers the address you specify.
    return sheet.getCells().createRange(address);
}
```

A1 스타일 주소를 자유롭게 전달할 수 있습니다. 예를 들어 `"A1:G20"` 또는 `"B2:D5"`와 같습니다. 이 메서드는 수식, 병합 영역 또는 피벗 테이블을 포함하는 **copy excel cells**에 대해 작동하며, 기본 데이터 구조를 보존합니다.

### 단계 3: 범위를 새 워크북으로 복사

```java
private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
    // Create an empty workbook that will receive the copied data.
    Workbook dest = new Workbook();
    // Add a new worksheet named "Copy". The default sheet can be removed if you prefer.
    Worksheet destSheet = dest.getWorksheets().add("Copy");
    // Perform the actual copy. The destination address "A1" marks the top‑left corner.
    destSheet.getCells().copyRange(sourceRange, "A1");
    return dest;
}
```

`copyRange` 메서드는 셀 값, 수식, 서식 및 주석을 포함한 **duplicate worksheet data**를 복사합니다. 원본 범위에 피벗 테이블이 포함된 경우 피벗 캐시도 전송되어 대상 워크북이 올바르게 재계산됩니다.

### 단계 4: 대상 워크북 저장

```java
private static void saveDestination(Workbook dest, String outPath) throws Exception {
    // Saves the workbook in XLSX format. You can change the format by using a different extension.
    dest.save(outPath);
}
```

### 전체 작업 예제

각 부분을 결합하면 **copy range between workbooks**를 보여주는 간결한 프로그램이 완성됩니다:

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    public static void main(String[] args) throws Exception {
        // Adjust these paths to match your environment.
        String sourcePath = "YOUR_DIRECTORY/source.xlsx";
        String destinationPath = "YOUR_DIRECTORY/copied.xlsx";

        // 1. Load the source workbook.
        Workbook sourceWorkbook = loadSource(sourcePath);

        // 2. Define the range you want to copy (including any pivot tables).
        Range sourceRange = getSourceRange(sourceWorkbook, "A1:G20");

        // 3. Copy the range into a new workbook.
        Workbook destinationWorkbook = copyRangeToNewWorkbook(sourceRange);

        // 4. Save the result.
        saveDestination(destinationWorkbook, destinationPath);

        System.out.println("Range copied successfully to " + destinationPath);
    }

    private static Workbook loadSource(String path) throws Exception {
        return new Workbook(path);
    }

    private static Range getSourceRange(Workbook source, String address) {
        Worksheet sheet = source.getWorksheets().get(0);
        return sheet.getCells().createRange(address);
    }

    private static Workbook copyRangeToNewWorkbook(Range sourceRange) throws Exception {
        Workbook dest = new Workbook();
        Worksheet destSheet = dest.getWorksheets().add("Copy");
        destSheet.getCells().copyRange(sourceRange, "A1");
        return dest;
    }

    private static void saveDestination(Workbook dest, String outPath) throws Exception {
        dest.save(outPath);
    }
}
```

**예상 출력**

Running the program prints:

```
Range copied successfully to YOUR_DIRECTORY/copied.xlsx
```

`copied.xlsx` 파일에는 이제 **Copy**라는 워크시트가 포함되어 있으며, 원본 `source.xlsx`의 `"A1:G20"` 블록에 있던 정확한 데이터, 서식 및 수식이 그대로 들어 있습니다.

## 일반적인 변형 및 엣지 케이스 처리

### 병합 셀 복사

병합 셀은 범위 메타데이터의 일부입니다. `copyRange` 호출은 병합 정보를 자동으로 재현합니다. 나중에 병합을 해제해야 하면 해당 영역에서 `destSheet.getCells().unmerge()`를 호출하면 됩니다.

### 조건부 서식 보존

원본 범위에 연결된 조건부 서식 규칙은 복사 작업과 함께 이동합니다. 추가 코드는 필요 없지만, 외부 범위를 참조하는 규칙은 복사 후 조정이 필요할 수 있습니다.

### 대용량 파일 작업

워크북 크기가 100 MB를 초과하는 경우, **memory‑optimized loading**을 활성화하는 것을 고려하세요:

```java
LoadOptions opts = new LoadOptions(LoadOptions.XLSX);
opts.setMemorySetting(LoadOptions.MemorySetting.MEMORY_PREFERENCE);
Workbook largeWorkbook = new Workbook("bigfile.xlsx", opts);
```

### 서로 다른 파일 형식 간 복사

Aspose.Cells는 XLS, XLSX, CSV, ODS를 지원합니다. 동일한 코드가 작동하므로 `save` 호출에서 파일 확장자만 변경하면 됩니다. CSV 출력의 경우 `dest.save("out.csv", SaveFormat.CSV);`을 사용하세요.

## 자주 묻는 질문

**Q: 여러 워크시트에 걸친 범위를 복사할 수 있나요?**  
A: `copyRange`는 한 번에 하나의 워크시트에서만 작동합니다. 시트 간 복사를 하려면 각 시트마다 과정을 반복하고 대상 주소를 적절히 조정하세요.

**Q: 대상 워크북에 이미 데이터가 있는 경우는 어떻게 하나요?**  
A: `copyRange` 메서드는 대상 영역의 기존 셀을 모두 덮어씁니다. 기존 데이터를 보존해야 한다면, 채워진 셀과 겹치지 않는 주소를 선택하세요.

**Q: 이 방법이 복사된 셀에 연결된 차트 객체를 유지하나요?**  
A: 차트는 `copyRange`로 복사되지 않습니다. 차트를 복제하려면 전체 워크시트(`sourceWorksheet.copy(destinationWorksheet)`)를 복사하거나 프로그램matically 차트를 다시 만들어야 합니다.

## 요약

이제 Java에서 Aspose.Cells를 사용하여 **how to copy range**를 수행하고, **export selected cells**하는 방법, 수식과 서식을 보존하면서 **copy excel cells**하는 방법, 그리고 워크북 간에 **duplicate worksheet data**를 복제하는 방법을 알게 되었습니다. 완전하고 실행 가능한 예제는 어떤 Java 프로젝트에도 바로 넣어 사용할 수 있습니다.

## 다음 단계

* `sourceWorksheet.copy(destinationWorksheet)`를 사용하여 전체 시트에 대해 **copy range between workbooks**를 탐색합니다.
* `SaveFormat.CSV` 또는 `SaveFormat.PDF`를 사용해 복사된 범위를 CSV 또는 PDF로 내보내 보세요.
* 업로드된 Excel 파일을 받아 필터링된 워크북을 반환하는 웹 서비스에 이 로직을 통합합니다.

다양한 범위 주소, 워크북 형식 및 오류 처리 전략을 자유롭게 실험해 보세요. 여기서 다루지 않은 상황이 발생하면 Aspose.Cells API 레퍼런스에서 고급 복사 옵션에 대한 자세한 안내를 확인할 수 있습니다. 즐거운 코딩 되세요!

## 다음에 배워야 할 내용은?

다음 튜토리얼은 이 가이드에서 시연한 기술을 기반으로 하는 밀접한 관련 주제를 다룹니다. 각 자료에는 단계별 설명과 함께 완전한 코드 예제가 포함되어 있어 추가 API 기능을 마스터하고 프로젝트에서 대체 구현 방식을 탐색하는 데 도움이 됩니다.

- [Java에서 Excel 워크북 간 셀 복사 방법](/cells/english/java/workbook-operations/how-to-copy-cells-between-excel-workbooks-in-java/)
- [Aspose.Cells로 새 워크시트 만들고 Excel 범위 복사](/cells/english/java/range-management/create-new-worksheet-and-copy-excel-range-with-aspose-cells/)
- [Java에서 Aspose.Cells로 Excel 범위를 이미지로 내보내는 방법](/cells/english/java/images-shapes/how-to-export-excel-range-as-image-in-java-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}