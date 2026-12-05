---
date: '2026-12-05'
description: Aspose.Cells for Java를 사용하여 Excel에 slicer를 추가하고 새로 고치는 방법을 배웁니다. 여기에는
  Maven 설정, slicer 사용자 지정 및 dynamic refresh가 포함됩니다.
keywords:
- how to add slicer
- customize excel slicer
- maven aspose cells
- refresh excel slicer
- dynamic excel slicer
lastmod: '2026-12-05'
og_description: Aspose.Cells for Java를 사용하여 Excel에 slicer를 추가하고 새로 고치는 방법을 배웁니다. 이
  가이드에는 Maven 의존성 설정, slicer 사용자 지정 및 dynamic refresh 단계가 포함됩니다.
og_image_alt: Step‑by‑step guide for adding and refreshing Excel slicers with Aspose.Cells
  Java SDK
og_title: Aspose.Cells for Java를 사용하여 Excel에 slicer를 추가하는 방법
schemas:
- author: Aspose
  dateModified: '2026-12-05'
  description: Learn how to add slicer to Excel and refresh it using Aspose.Cells
    for Java, covering Maven setup, slicer customization, and dynamic refresh.
  headline: How to add slicer to Excel with Aspose.Cells for Java
  type: TechArticle
- description: Learn how to add slicer to Excel and refresh it using Aspose.Cells
    for Java, covering Maven setup, slicer customization, and dynamic refresh.
  name: How to add slicer to Excel with Aspose.Cells for Java
  steps:
  - name: '**Java Development Kit** – JDK 8 or newer installed.'
    text: '**Java Development Kit** – JDK 8 or newer installed.'
  - name: '**Maven** – for dependency management (or Gradle if you prefer).'
    text: '**Maven** – for dependency management (or Gradle if you prefer).'
  - name: '**Aspose.Cells for Java** – either a free trial or a licensed version.'
    text: '**Aspose.Cells for Java** – either a free trial or a licensed version.'
  - name: '**Basic Java knowledge** – you should be comfortable creating Maven projects
      and running Java applications.'
    text: '**Basic Java knowledge** – you should be comfortable creating Maven projects
      and running Java applications.'
  - name: Retrieve the `Worksheet` that contains the table.
    text: Retrieve the `Worksheet` that contains the table.
  - name: Call `worksheet.getSlicers().add()` with the table name and column you want
      to filter.
    text: Call `worksheet.getSlicers().add()` with the table name and column you want
      to filter.
  - name: Adjust properties such as `setTop`, `setLeft`, `setHeight`, `setWidth`,
      and `setTitle`.
    text: Adjust properties such as `setTop`, `setLeft`, `setHeight`, `setWidth`,
      and `setTitle`.
  - name: '**Data analysis portals** – Provide analysts with one‑click filters that
      mirror the underlying data model.'
    text: '**Data analysis portals** – Provide analysts with one‑click filters that
      mirror the underlying data model.'
  - name: '**Automated reporting pipelines** – Generate daily dashboards where slicers
      are pre‑positioned and titled for executive consumption.'
    text: '**Automated reporting pipelines** – Generate daily dashboards where slicers
      are pre‑positioned and titled for executive consumption.'
  - name: '**Embedded Excel dashboards** – When Excel files are embedded in SharePoint
      or Teams, slicers let users explore data without leaving the host application.'
    text: '**Embedded Excel dashboards** – When Excel files are embedded in SharePoint
      or Teams, slicers let users explore data without leaving the host application.'
  type: HowTo
- questions:
  - answer: Add a slicer to Excel and refresh its view programmatically.
    question: What is the main goal?
  - answer: Aspose.Cells for Java (available via Maven).
    question: Which library provides the API?
  - answer: Yes—a commercial license is required; a free trial works for evaluation.
    question: Do I need a license for production?
  - answer: JDK 8 or higher.
    question: Which Java versions are supported?
  - answer: Absolutely—just add the Aspose.Cells dependency shown below.
    question: Can I use this in a Maven project?
  type: FAQPage
tags:
- add slicer to excel
- aspose.cells
- java excel automation
title: Aspose.Cells for Java를 사용하여 Excel에 slicer를 추가하는 방법
url: /ko/java/advanced-features/customize-slicers-excel-aspose-cells-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Cells for Java를 사용한 Excel 슬라이서 맞춤 설정 마스터

## 소개

대규모 데이터 테이블을 직관적으로 필터링할 수 있는 방법을 최종 사용자에게 제공해야 할 때, **Excel에 슬라이서를 추가**하는 것이 가장 시각적인 해결책입니다. 많은 기업 보고서에서 슬라이서는 자동으로 생성, 배치 및 새로 고침되어 워크북이 항상 최신 데이터를 반영해야 합니다. 이 튜토리얼에서는 **Excel에 슬라이서를 추가**하고 Aspose.Cells for Java를 사용해 동기화하는 방법을 보여줍니다. Maven 의존성 설치부터 워크북 저장까지 모든 과정을 살펴보고 실제 보고 시나리오에 유용한 팁을 제공합니다.

**배우게 될 내용**

- Aspose.Cells Maven 패키지 설치 및 구성
- 슬라이서를 생성하고 크기, 제목, 위치 지정
- 데이터 변경 후 프로그래밍 방식으로 슬라이서 새로 고침
- 대용량 워크북에 대한 성능 최적화

Excel 대시보드를 인터랙티브하게 만들 준비가 되셨나요? 바로 시작해 보겠습니다.

## 빠른 답변
- **주요 목표는 무엇인가요?** Excel에 슬라이서를 추가하고 프로그래밍 방식으로 뷰를 새로 고칩니다.  
- **어떤 라이브러리가 API를 제공하나요?** Aspose.Cells for Java (Maven을 통해 제공).  
- **프로덕션에 라이선스가 필요합니까?** 예—상업용 라이선스가 필요합니다; 평가용으로는 무료 체험판을 사용할 수 있습니다.  
- **지원되는 Java 버전은 무엇인가요?** JDK 8 이상.  
- **Maven 프로젝트에서 사용할 수 있나요?** 물론입니다—아래에 표시된 Aspose.Cells 의존성을 추가하기만 하면 됩니다.

## “Excel에 슬라이서 추가”란 무엇인가요?

슬라이서는 사용자가 한 번의 클릭으로 테이블 데이터를 필터링할 수 있는 인터랙티브한 버튼 형태의 컨트롤입니다. Excel에 슬라이서를 추가하면 최종 사용자는 필터 대화 상자를 열지 않고도 데이터를 시각적으로 슬라이스하고 다이싱할 수 있습니다. **Aspose.Cells를 사용하면 Java 코드만으로 슬라이서를 완전히 생성하고 스타일을 지정할 수** 있어 자동 보고서 생성 및 배치 처리에 최적입니다.

## 왜 Aspose.Cells로 슬라이서를 맞춤 설정해야 할까요?

전체 프로그래밍 제어, 일관된 브랜딩 및 **동적 업데이트**가 필요할 때 슬라이서를 맞춤 설정해야 합니다. Aspose.Cells는 **50개 이상의 파일 형식**을 지원하고 **1백만 행 이상**의 워크북을 전체 파일을 메모리에 로드하지 않고 처리할 수 있어 대규모 보고 파이프라인에 이상적입니다. 맞춤 슬라이서는 다음을 가능하게 합니다:

- 기업 스타일 가이드에 맞게 색상과 글꼴 정렬
- 워크시트에 슬라이서를 정확히 배치하여 깔끔한 레이아웃 구현
- 데이터 새로 고침 후 슬라이서를 자동으로 새로 고쳐 대시보드 정확도 유지  

## 전제 조건

1. **Java Development Kit** – JDK 8 이상이 설치되어 있어야 합니다.  
2. **Maven** – 의존성 관리를 위해 필요합니다(선호한다면 Gradle도 가능).  
3. **Aspose.Cells for Java** – 무료 체험판 또는 라이선스 버전을 사용합니다.  
4. **Basic Java knowledge** – Maven 프로젝트를 생성하고 Java 애플리케이션을 실행하는 데 익숙해야 합니다.

## Aspose.Cells for Java 설정

### Maven Aspose.Cells 의존성

`pom.xml`의 `<dependencies>` 요소 안에 다음 스니펫을 추가하십시오:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>25.3</version>
    <classifier>jdk17</classifier>
</dependency>
```

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>25.3</version>
</dependency>
```

### Gradle 구성

Gradle을 사용하는 경우 `build.gradle` 파일에 다음 줄을 넣으세요:

```groovy
implementation 'com.aspose:aspose-cells:25.3:jdk17'
```

```gradle
compile(group: 'com.aspose', name: 'aspose-cells', version: '25.3')
```

### 라이선스 획득

Aspose.Cells의 기능을 살펴보려면 **무료 체험판**으로 시작하십시오:

- [무료 체험판](https://releases.aspose.com/cells/java/)  

프로덕션에서는 라이선스를 구매하거나 임시 라이선스를 요청하십시오:

- [구매](https://purchase.aspose.com/buy)  
- [임시 라이선스](https://purchase.aspose.com/temporary-license/)

### 기본 초기화

의존성을 추가한 후 워크북 작업을 시작할 수 있습니다. 첫 번째 단계는 `License` 객체를 생성(라이선스 파일이 있는 경우)하고 워크북을 로드하는 것입니다:

```java
import com.aspose.cells.*;

public class SlicerDemo {
    public static void main(String[] args) throws Exception {
        // Apply license if you have one
        License license = new License();
        license.setLicense("Aspose.Cells.lic");

        // Load an existing workbook
        Workbook workbook = new Workbook("input.xlsx");
        // Your code will continue here...
    }
}
```

```java
import com.aspose.cells.Workbook;
```

## Aspose.Cells for Java를 사용해 Excel에 슬라이서 추가하는 방법

워크북을 로드하고 필터링하려는 테이블을 찾은 다음 슬라이서 생성 API를 호출합니다. 이 직접적인 답변은 핵심 단계를 두 줄의 코드로 설명합니다: 대상 열 이름으로 `Slicer` 객체를 인스턴스화하고 워크시트에 추가합니다. 이후 시각적 속성을 조정할 수 있습니다.

### 워크북 로드 및 접근

`Workbook`은 메모리 내에서 단일 Excel 파일을 나타내는 Aspose.Cells의 최상위 객체입니다. `Workbook` 인스턴스를 확보하면 워크시트, 테이블 및 슬라이서를 작업할 수 있습니다.

```java
// Load sample Excel file containing a table.
Workbook workbook = new Workbook("sampleCreateSlicerToExcelTable.xlsx");

// Access first worksheet.
Worksheet worksheet = workbook.getWorksheets().get(0);
```

### 슬라이서 추가 및 맞춤 설정

`Slicer` 클래스는 슬라이서를 생성하고 위치, 크기, 제목 및 가시성을 설정하는 메서드를 제공합니다. 일반적인 워크플로는 다음과 같습니다:

1. 테이블이 포함된 `Worksheet`를 가져옵니다.  
2. 필터링하려는 테이블 이름과 열을 지정하여 `worksheet.getSlicers().add()`를 호출합니다.  
3. `setTop`, `setLeft`, `setHeight`, `setWidth`, `setTitle` 등 속성을 조정합니다.  

```java
// Access the first table in the worksheet.
ListObject table = worksheet.getListObjects().get(0);

// Add a slicer for the first column.
int idx = worksheet.getSlicers().add(table, 0, "H5");
Slicer slicer = worksheet.getSlicers().get(idx);
```

#### 배치

슬라이서가 나타나는 위치는 상단‑좌측 좌표(포인트)로 제어할 수 있습니다. 예를 들어 `slicer.setTop(50); slicer.setLeft(300);`는 워크시트 상단에서 50포인트, 왼쪽에서 300포인트 떨어진 위치에 슬라이서를 배치합니다.

```java
slicer.setPlacement(PlacementType.FREE_FLOATING); // Free-floating placement
```

#### 크기 및 제목

슬라이서의 시각적 영역은 높이와 너비로 정의됩니다. `slicer.setHeight(150); slicer.setWidth(200);`를 사용해 클릭하기 쉬울 정도로 크게 만들 수 있습니다. 버튼 위에 표시되는 제목은 `slicer.setTitle("Region");`으로 설정해 사용자가 슬라이서가 제어하는 내용을 명확히 알 수 있게 합니다.

```java
slicer.setRowHeightPixel(50);
slicer.setWidthPixel(500);
slicer.setTitle("Aspose");
slicer.setAlternativeText("Alternate Text");
```

#### 가시성 및 잠금

슬라이서를 일시적으로 숨기거나 사용자가 이동하지 못하도록 하려면 각각 `slicer.setVisible(false);` 또는 `slicer.setLocked(true);`를 호출하십시오. 이러한 속성은 나중에 읽기 전용 파일로 배포되는 보고서를 생성할 때 유용합니다.

```java
slicer.setPrintable(false); // Do not include slicer in prints
slicer.setLocked(false);    // Allow edits to the slicer
```

## Excel 슬라이서 새로 고치는 방법

데이터를 수정하거나 슬라이서 속성을 변경한 후에는 **Excel 슬라이서를 새로 고쳐** 시각이 최신 상태를 반영하도록 해야 합니다. 변경한 각 슬라이서에 대해 `slicer.refresh();`를 호출하십시오. 이 단일 메서드는 필터 버튼을 다시 계산하고 연결된 테이블을 업데이트하므로 사용자가 Excel을 열 필요가 없습니다.

```java
slicer.refresh();
```

## 워크북 저장

모든 맞춤 설정이 완료되면 원하는 형식으로 워크북을 저장합니다. Aspose.Cells는 XLSX, XLS, CSV, PDF 등 다양한 형식으로 저장할 수 있습니다. `workbook.save("output.xlsx", SaveFormat.XLSX);`를 사용해 슬라이서 기능을 유지하는 표준 Excel 파일을 생성하십시오.

```java
workbook.save("outputChangeSlicerProperties.xlsx", SaveFormat.XLSX);
```

## 실용적인 적용 사례

슬라이서 맞춤 설정은 여러 실제 시나리오에서 빛을 발합니다:

1. **Data analysis portals** – 분석가에게 기본 데이터 모델을 반영하는 원클릭 필터 제공.  
2. **Automated reporting pipelines** – 슬라이서가 미리 배치되고 제목이 지정된 일일 대시보드 생성으로 경영진이 활용.  
3. **Embedded Excel dashboards** – Excel 파일이 SharePoint 또는 Teams에 삽입될 때, 슬라이서를 통해 사용자가 호스트 애플리케이션을 떠나지 않고 데이터를 탐색 가능.  

## 성능 고려 사항

대용량 워크북이나 다수의 슬라이서를 다룰 때는 다음 모범 사례를 기억하십시오:

- **Memory management** – 작업이 끝나면 `workbook.dispose();`를 호출해 네이티브 메모리를 해제합니다.  
- **Batch property updates** – 모든 슬라이서 속성을 먼저 변경한 뒤 `refresh()`를 한 번 호출해 반복 계산을 방지합니다.  
- **Selective refresh** – 기본 데이터가 변경된 슬라이서만 새로 고쳐서 고부하 상황에서 CPU 사용량을 최대 40 % 감소시킵니다.  

## 자주 묻는 질문

**Q:** 슬라이서를 추가할 때 오류가 발생하면 어떻게 해야 하나요?  
**A:** 워크시트에 유효한 Excel 테이블(ListObject)이 있는지 확인하십시오. 슬라이서 API는 테이블에만 작동하며 원시 범위에는 적용되지 않습니다.

**Q:** 사용자 입력에 따라 슬라이서를 동적으로 변경할 수 있나요?  
**A:** 예—간단한 UI(예: Java Swing 대화 상자)를 통해 필터 값을 수집한 뒤 `slicer.setSelectedItems(...)`를 호출하고 `slicer.refresh();`를 실행합니다.

**Q:** 슬라이서를 맞춤 설정할 때 흔히 발생하는 실수는 무엇인가요?  
**A:** `slicer.refresh()`를 속성 변경 후 호출하지 않으면 시각적 업데이트가 되지 않습니다. 또한 특수 문자가 포함된 열 이름은 이스케이프가 필요할 수 있습니다.

**Q:** 다수의 슬라이서가 있는 대용량 Excel 파일을 어떻게 처리하나요?  
**A:** Aspose.Cells의 스트리밍 API(`WorkbookFactory.create(InputStream, LoadOptions)`)를 사용해 필요한 부분만 로드하고 슬라이서를 선택적으로 새로 고칩니다.

**Q:** 도움이 필요할 때 지원을 받을 수 있나요?  
**A:** 물론입니다—[Aspose Support Forums](https://forum.aspose.com/c/cells/9)에서 제품 팀 및 커뮤니티의 지원을 받을 수 있습니다.

## 리소스
- **문서:** [Aspose.Cells Java Documentation](https://reference.aspose.com/cells/java/)  
- **다운로드:** [Aspose.Cells Java Releases](https://releases.aspose.com/cells/java/)  
- **구매 및 라이선스:** [Buy Aspose Cells](https://purchase.aspose.com/buy)  
- **체험 및 라이선스:** [무료 체험판](https://releases.aspose.com/cells/java/) | [임시 라이선스](https://purchase.aspose.com/temporary-license/)

Aspose.Cells for Java를 사용해 Excel 슬라이서 맞춤 설정을 마스터하고 데이터 프레젠테이션을 한 단계 끌어올리세요!

---

**마지막 업데이트:** 2026-12-05  
**테스트 환경:** Aspose.Cells 25.3 for Java  
**작성자:** Aspose

## 관련 튜토리얼

- [Java로 Excel 파일 저장 및 Aspose.Cells for Java를 사용한 슬라이서 업데이트](/cells/java/advanced-features/update-slicers-java-excel-aspose-cells/)
- [Java에서 Aspose Cells를 사용해 Excel 워크북 새로 고치는 방법](/cells/java/calculation-engine/how-to-refresh-excel-workbooks-in-java-using-aspose-cells/)
- [Aspose.Cells for Java 사용법 – Excel에 버튼 추가](/cells/java/automation-batch-processing/create-excel-workbook-button-aspose-cells-java/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}