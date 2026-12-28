---
category: general
date: 2026-12-28
description: JavaでAspose.Cellsを使用して範囲をコピーする方法。選択したセルのエクスポート、Excelセルのコピー、ワークブック間でのワークシートデータの複製方法を学びましょう。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy range
- export selected cells
- copy excel cells
- copy range between workbooks
- duplicate worksheet data
language: ja
lastmod: 2026-12-28
og_description: Aspose.Cells を使用した Java での範囲コピー方法。このガイドでは、選択したセルのエクスポート、Excel セルのコピー、ワークブック間でのワークシートデータの複製方法を紹介します。
og_image_alt: Screenshot of Java code that copies a range of cells between Excel workbooks
og_title: Javaで範囲をコピーする方法 – 完全なAspose.Cellsチュートリアル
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
title: Aspose.Cells を使って Java で範囲をコピーする方法 – ステップバイステップガイド
url: /ja/java/range-management/how-to-copy-range-in-java-using-aspose-cells-step-by-step-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# JavaでAspose.Cellsを使用して範囲をコピーする方法 – ステップバイステップガイド

Javaアプリケーションで **範囲をコピーする方法** が必要な場合、このチュートリアルはすぐに実行できるソリューションを提供します。1つのブックから選択したセルをエクスポートし、excelセルを別のファイルにコピーし、数式と書式設定をそのまま保持する方法がわかります。

この例は Aspose.Cells for Java 23.12（最新の安定版）で動作します。追加のサードパーティ ライブラリは不要で、コードは任意の Java 11+ ランタイム上で実行できます。

## 前提条件

開始する前に、以下が揃っていることを確認してください。

* Java 11 以上がインストールされていること。
* Maven 3.6+（または他のビルドツール）で依存関係を管理できること。
* IntelliJ IDEA や Eclipse などの IDE – Java コードをコンパイルできるエディタであればどれでも可。

`pom.xml` に Aspose.Cells の依存関係を追加します：

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.12</version>
    <classifier>jdk17</classifier> <!-- use jdk11 if you run on Java 11 -->
</dependency>
```

> **Pro tip:** Gradle を使用する場合は、同等のエントリは `implementation "com.aspose:aspose-cells:23.12"` です。

## Javaで範囲をコピーする方法（コアステップ）

このプロセスは 3 つの論理フェーズで構成されます。

1. ソースブックをロードする。
2. コピーしたい範囲を定義してコピーする。
3. 宛先ブックを保存する。

各フェーズは個別のメソッドにラップされているため、より大規模なプロジェクトでもロジックを再利用できます。

### Step 1: Load the source workbook

```java
import com.aspose.cells.*;

public class RangeCopyDemo {

    private static Workbook loadSource(String path) throws Exception {
        // Loads the source Excel file from the given file system location.
        return new Workbook(path);
    }
}
```

*Why this matters*: ワークブックをロードすると、すべてのワークシート、スタイル、数式のインメモリ表現が作成されます。Aspose.Cells はファイルを一度だけ解析するため、以降の操作は高速です。

### Step 2: Define the range you want to export selected cells

```java
private static Range getSourceRange(Workbook source, String address) {
    // Access the first worksheet (index 0) – adjust if you need a different sheet.
    Worksheet sheet = source.getWorksheets().get(0);
    // Create a Range object that covers the address you specify.
    return sheet.getCells().createRange(address);
}
```

任意の A1 形式のアドレスを渡すことができます（例: `"A1:G20"` や `"B2:D5"`）。このメソッドは、数式、結合領域、ピボットテーブルを含む **copy excel cells** に対して機能し、基になるデータ構造を保持します。

### Step 3: Copy the range to a new workbook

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

`copyRange` メソッドは **duplicate worksheet data** をコピーし、セルの値、数式、書式設定、コメントをすべて転送します。ソース範囲にピボットテーブルが含まれている場合、ピボットキャッシュも転送され、宛先ブックが正しく再計算できるようになります。

### Step 4: Save the destination workbook

```java
private static void saveDestination(Workbook dest, String outPath) throws Exception {
    // Saves the workbook in XLSX format. You can change the format by using a different extension.
    dest.save(outPath);
}
```

### 完全な動作例

これらの部品を組み合わせると、**copy range between workbooks** を示す簡潔なプログラムが完成します：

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

**期待される出力**

プログラムを実行すると次のように表示されます：

```
Range copied successfully to YOUR_DIRECTORY/copied.xlsx
```

ファイル `copied.xlsx` には **Copy** という名前のワークシートが作成され、元の `source.xlsx` の `"A1:G20"` ブロックにあったデータ、書式設定、数式がそのまま含まれます。

## 一般的なバリエーションとエッジケースの取り扱い

### 結合セルのコピー

結合セルは範囲メタデータの一部です。`copyRange` 呼び出しは自動的に結合情報を再現します。後で結合を解除したい場合は、対象領域に対して `destSheet.getCells().unmerge()` を呼び出してください。

### 条件付き書式の保持

ソース範囲に付随する条件付き書式ルールはコピー操作と共に移行します。追加のコードは不要ですが、外部範囲を参照しているルールはコピー後に調整が必要になる場合があります。

### 大容量ファイルの取り扱い

100 MB を超えるブックから範囲をコピーする場合は、**memory‑optimized loading** を有効にすることを検討してください：

```java
LoadOptions opts = new LoadOptions(LoadOptions.XLSX);
opts.setMemorySetting(LoadOptions.MemorySetting.MEMORY_PREFERENCE);
Workbook largeWorkbook = new Workbook("bigfile.xlsx", opts);
```

### 異なるファイル形式間のコピー

Aspose.Cells は XLS、XLSX、CSV、ODS をサポートしています。同じコードが使用でき、`save` 呼び出しの拡張子を変更するだけです。CSV 出力の場合は `dest.save("out.csv", SaveFormat.CSV);` を使用します。

## よくある質問

**Q: 複数のワークシートにまたがる範囲をコピーできますか？**  
A: `copyRange` は一度に単一のワークシートでのみ動作します。シート間でコピーしたい場合は、各シートごとにこのプロセスを繰り返し、宛先アドレスを適宜調整してください。

**Q: 宛先ブックに既にデータがある場合はどうなりますか？**  
A: `copyRange` メソッドは対象領域の既存セルを上書きします。既存データを保持したい場合は、既存セルと交差しない宛先アドレスを選択してください。

**Q: コピーされたセルにリンクされたチャートオブジェクトは保持されますか？**  
A: `copyRange` ではチャートはコピーされません。チャートを複製するには、`sourceWorksheet.copy(destinationWorksheet)` のようにワークシート全体をコピーするか、プログラムでチャートを再作成する必要があります。

## まとめ

これで **Javaで範囲をコピーする方法** と、**選択したセルをエクスポートする方法**、**数式と書式設定を保持しながら excelセルをコピーする方法**、そして **ブック間でワークシートデータを複製する方法** が理解できました。完全な実行可能サンプルは任意の Java プロジェクトにそのまま組み込めます。

## 次のステップ

* `sourceWorksheet.copy(destinationWorksheet)` を使用して、シート全体を **copy range between workbooks** でコピーする方法を探求してください。
* `SaveFormat.CSV` や `SaveFormat.PDF` を使って、コピーした範囲を CSV や PDF にエクスポートしてみましょう。
* アップロードされた Excel ファイルを受け取り、フィルタ済みブックを返す Web サービスにこのロジックを統合してください。

さまざまな範囲アドレス、ブック形式、エラーハンドリング戦略を試してみてください。ここで取り上げていないシナリオに遭遇した場合は、Aspose.Cells API リファレンスで高度なコピーオプションの詳細ガイダンスを確認できます。Happy coding!

## 次に学ぶべきこと

以下のチュートリアルは、本ガイドで示したテクニックを基にした、密接に関連するトピックをカバーしています。各リソースには、ステップバイステップの解説と完全な動作コード例が含まれており、追加の API 機能を習得したり、独自プロジェクトで代替実装アプローチを探求したりするのに役立ちます。

- [How to copy cells between Excel workbooks in Java](/cells/english/java/workbook-operations/how-to-copy-cells-between-excel-workbooks-in-java/)
- [Create new worksheet and copy Excel range with Aspose.Cells](/cells/english/java/range-management/create-new-worksheet-and-copy-excel-range-with-aspose-cells/)
- [How to export Excel range as image in Java with Aspose.Cells](/cells/english/java/images-shapes/how-to-export-excel-range-as-image-in-java-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}