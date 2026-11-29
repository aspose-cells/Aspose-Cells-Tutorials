---
category: general
date: 2026-11-28
description: Aspose.Cells를 사용하여 Excel에서 txt를 내보내는 방법. 유효숫자를 설정하고 유지하는 방법을 배우고, 몇 단계만으로
  워크북을 txt로 저장하세요.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export txt
- set significant digits
- keep significant digits
- export excel to txt
- save workbook as txt
language: ko
lastmod: 2026-11-28
og_description: Aspose.Cells를 사용하여 Excel에서 txt를 내보내는 방법. 이 가이드는 유효숫자를 설정하고, 유효숫자를
  유지하며, 워크북을 효율적으로 txt로 저장하는 방법을 보여줍니다.
og_image_alt: Screenshot of Java code that demonstrates how to export txt from Excel
  while preserving significant digits
og_title: Java로 Excel에서 txt 파일 내보내기 – 전체 단계별 가이드
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  headline: How to export txt from Excel using Java and Aspose.Cells
  type: TechArticle
- description: How to export txt from Excel with Aspose.Cells. Learn to set significant
    digits, keep significant digits, and save workbook as txt in a few steps.
  name: How to export txt from Excel using Java and Aspose.Cells
  steps:
  - name: Expected output
    text: 'After execution, open `output/SigDigits.txt`. You should see:'
  - name: Exporting an entire range
    text: If you need to **export excel to txt** for a specific range rather than
      the whole sheet, set the `setRange` property on `TxtSaveOptions`.
  - name: Using a custom delimiter
    text: 'By default Aspose.Cells separates columns with a tab character. To change
      the delimiter (e.g., to a comma), use:'
  - name: Handling empty cells
    text: 'Empty cells are written as empty strings. If you prefer a placeholder such
      as `NULL`, configure:'
  - name: Large workbooks
    text: 'When dealing with worksheets that contain millions of rows, enable streaming
      to reduce memory consumption:'
  type: HowTo
tags:
- Aspose.Cells
- Java
- TXT export
- Excel automation
title: Java와 Aspose.Cells를 사용하여 Excel에서 txt를 내보내는 방법
url: /ko/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java와 Aspose.Cells를 사용하여 Excel에서 txt 내보내는 방법

Excel 워크북에서 **txt 내보내는 방법**이 필요하다면, 이 가이드는 완전한 솔루션을 제공합니다. 중요한 자릿수를 설정하고, 중요한 자릿수를 유지하며, 마지막으로 몇 줄의 Java 코드만으로 워크북을 txt로 저장하는 방법을 확인할 수 있습니다.

데이터 파이프라인, 레거시 시스템 또는 간단한 보고서를 위해 데이터를 일반 텍스트 파일로 내보내는 경우가 흔합니다. 아래 예제는 Aspose.Cells for Java 라이브러리를 사용하며, TXT 변환 프로세스를 세밀하게 제어할 수 있습니다. 이 튜토리얼을 마치면 Excel 파일을 생성하고, 특정 중요한 자릿수로 숫자를 포맷한 뒤, 결과를 TXT 파일로 기록하는 실행 가능한 프로그램을 얻을 수 있습니다.

## 사전 요구 사항

시작하기 전에 다음이 준비되어 있는지 확인하세요:

* Java Development Kit 17(이상) 설치
* Maven 또는 Gradle을 사용하여 종속성 관리
* 활성화된 Aspose.Cells for Java 라이선스(평가용 무료 체험 가능)
* Java 구문 및 Maven 프로젝트 구조에 대한 기본 지식

## 1단계: Maven 프로젝트 설정

새 Maven 프로젝트를 만들거나 기존 프로젝트에 Aspose.Cells 의존성을 추가합니다.

```xml
<!-- pom.xml snippet -->
<dependencies>
    <dependency>
        <groupId>com.aspose</groupId>
        <artifactId>aspose-cells</artifactId>
        <version>24.10</version> <!-- Use the latest stable version -->
    </dependency>
</dependencies>
```

의존성을 추가하면 라이브러리와 전이적 JAR 파일이 다운로드되어 수동으로 JAR를 다루지 않고도 API를 사용할 수 있습니다.

## 2단계: 워크북을 생성하고 작은 숫자 값을 기록하기

첫 번째 코드 블록은 새로운 `Workbook` 객체를 생성하고, 기본 워크시트에 접근한 뒤, **A1** 셀에 아주 작은 숫자를 넣습니다. 이 값은 **set significant digits** 옵션이 출력에 어떤 영향을 주는지 보여줍니다.

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);
```

`putValue` 메서드는 원시 double‑precision 숫자를 저장합니다. 현재 워크북은 메모리 상에만 존재합니다.

## 3단계: 중요한 자릿수를 유지하도록 TXT 저장 옵션 구성

Aspose.Cells는 `TxtSaveOptions` 클래스를 제공하여 숫자를 일반 텍스트 파일에 기록하는 방식을 제어할 수 있습니다. `setSignificantDigitsCount` 메서드는 고정 소수점 형식을 사용하지 않고 **중요한 자릿수를 유지**하도록 내보내기 설정을 지정합니다.

```java
        // Configure TXT save options
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        // Retain 5 significant digits when exporting
        txtOptions.setSignificantDigitsCount(5); // keep significant digits
```

카운트를 `5`로 설정하면 원본 값의 첫 번째 다섯 개 비영(非零) 자릿수가 출력에 포함됩니다(크기에 관계없이). 이는 정밀도가 중요한 경우 **export excel to txt** 요구 사항의 핵심입니다.

## 4단계: 구성된 옵션을 사용하여 워크북을 txt로 저장하기

이제 `save` 메서드를 호출하면서 원하는 파일 경로와 `TxtSaveOptions` 인스턴스를 전달합니다. 이 단계가 **save workbook as txt** 작업을 완료합니다.

```java
        // Save the workbook as a TXT file
        String outputPath = "output/SigDigits.txt";
        workbook.save(outputPath, txtOptions);
    }
}
```

프로그램을 실행하면 `output` 폴더에 `SigDigits.txt` 파일이 생성됩니다. 파일에는 한 줄만 포함됩니다:

```
0.00012346
```

숫자가 다섯 자리 중요한 자릿수(`12346`)로 반올림된 것을 확인할 수 있으며, 이는 **step 3**에서 설정한 내용과 일치합니다. `setSignificantDigitsCount`를 `3`으로 변경하면 파일에 `0.000123`이 들어갑니다.

## 전체 작업 예제

아래는 컴파일 및 실행이 가능한 전체 Java 소스 파일입니다. 추가 코드는 필요하지 않습니다.

```java
import com.aspose.cells.*;

public class TxtExportDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new workbook and access the first worksheet
        Workbook workbook = new Workbook();
        Worksheet sheet = workbook.getWorksheets().get(0);

        // Step 2: Put a small numeric value into cell A1
        Cell cell = sheet.getCells().get("A1");
        cell.putValue(0.000123456789);

        // Step 3: Configure TXT save options to keep a specific number of significant digits
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        txtOptions.setSignificantDigitsCount(5); // retain 5 significant digits

        // Step 4: Save the workbook as a TXT file using the configured options
        workbook.save("output/SigDigits.txt", txtOptions);
    }
}
```

### 예상 출력

실행 후 `output/SigDigits.txt`를 열면 다음과 같은 내용이 표시됩니다:

```
0.00012346
```

파일에는 정확히 다섯 자리 중요한 자릿수로 포맷된 숫자가 들어 있으며, **set significant digits** 기능이 의도대로 동작함을 보여줍니다.

## 고정 소수점 대신 중요한 자릿수를 사용하는 이유

* **Data integrity** – 일부 과학·재무 데이터셋은 여러 규모에 걸쳐 동일한 상대 정밀도를 요구합니다. 고정 소수점은 중요한 정보를 잘라내거나 불필요한 뒤쪽 0을 추가할 수 있습니다.
* **Compatibility** – 일반 텍스트를 소비하는 레거시 시스템은 종종 과학적 표기법이나 특정 정밀도의 숫자를 기대합니다. 중요한 자릿수를 제어하면 후처리 없이 이러한 기대를 충족할 수 있습니다.
* **Readability** – 최종 사용자에게 데이터를 제시할 때, 의미 있는 적은 수의 자릿수가 가독성을 높입니다.

## 일반적인 변형 및 엣지 케이스

### 전체 범위 내보내기

전체 시트가 아니라 특정 범위만 **export excel to txt** 해야 하는 경우, `TxtSaveOptions`의 `setRange` 속성을 설정합니다.

```java
txtOptions.setRange("A1:B10"); // only export cells A1 through B10
```

### 사용자 정의 구분자 사용

기본적으로 Aspose.Cells는 탭 문자로 열을 구분합니다. 구분자를 쉼표 등으로 바꾸려면 다음과 같이 사용합니다:

```java
txtOptions.setSeparator(',');
```

### 빈 셀 처리

빈 셀은 빈 문자열로 기록됩니다. `NULL`과 같은 플레이스홀더를 사용하려면 다음과 같이 구성합니다:

```java
txtOptions.setEmptyCellString("NULL");
```

### 대용량 워크북

수백만 행을 포함하는 워크시트를 다룰 때는 메모리 사용량을 줄이기 위해 스트리밍을 활성화합니다:

```java
txtOptions.setEnableMemoryOptimization(true);
```

## 전문가 팁

* **Reuse the same `TxtSaveOptions`** 객체를 여러 번 저장할 때 포맷 규칙이 변하지 않으면 재사용하세요. 객체 생성을 반복하지 않아 성능이 향상됩니다.
* **Validate the output** 은 생성된 TXT 파일을 `BufferedReader`로 다시 읽어 자릿수 수를 확인합니다. 자동화된 테스트를 통해 **keep significant digits** 설정이 회귀하지 않도록 보장할 수 있습니다.
* **License placement** – Aspose.Cells 라이선스 파일(`Aspose.Total.lic`)을 클래스패스 루트에 배치합니다. 워크북을 만들기 전에 `License license = new License(); license.setLicense("Aspose.Total.lic");`를 호출하여 평가용 워터마크가 나타나지 않게 합니다.

## 결론

이제 Java와 Aspose.Cells를 사용하여 Excel 워크북에서 **txt 내보내는 방법**, **set significant digits** 설정 방법, 내보낸 파일에서 **keep significant digits** 유지 방법, 그리고 **save workbook as txt** 를 완전하게 제어하는 방법을 알게 되었습니다. 이 접근 방식은 단일 셀 예제뿐 아니라 대용량 데이터 세트에도 적용 가능하며, 다양한 다운스트림 시스템에 맞게 내보내기 프로세스를 유연하게 조정할 수 있습니다.

다음으로 **export excel to csv**, **convert Excel to JSON with Aspose.Cells**, **apply custom number formats before export** 와 같은 관련 주제를 살펴보세요. 각각은 동일한 API를 기반으로 하며 데이터 교환 워크플로를 더욱 효율화할 수 있습니다.

프로젝트 요구 사항에 맞게 자릿수, 구분자, 범위 선택 등을 자유롭게 실험해 보세요. 즐거운 코딩 되세요!

## 다음에 배워야 할 내용은?

다음 튜토리얼들은 이 가이드에서 시연한 기술을 기반으로 하는 밀접한 주제를 다룹니다. 각 리소스에는 단계별 설명과 함께 완전한 코드 예제가 포함되어 있어 추가 API 기능을 마스터하고 프로젝트에 적용할 수 있는 다양한 구현 방식을 탐색하는 데 도움이 됩니다.

- [Save Excel as txt – Complete C# Guide to Export Numbers with Significant Digits](/cells/english/net/converting-excel-files-to-other-formats/save-excel-as-txt-complete-c-guide-to-export-numbers-with-si/)
- [How to export Excel to TXT with limited significant digits using Java](/cells/english/java/excel-import-export/how-to-export-excel-to-txt-with-limited-significant-digits-u/)
- [Set Custom Cell Separator – Export Excel Table to TXT](/cells/english/java/excel-import-export/set-custom-cell-separator-export-excel-table-to-txt/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}