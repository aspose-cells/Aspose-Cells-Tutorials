---
category: general
date: 2026-12-02
description: Aspose.Cells Java を使用して Excel のピボットテーブルを複製する方法。行のコピー方法、ピボットテーブルを保持する方法、そしてワークブックを効率的に保存する方法を学びましょう。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to duplicate pivot
- how to copy rows
- copy rows excel workbook
- copy rows with pivot
- aspose.cells copy rows
language: ja
lastmod: 2026-12-02
og_description: Aspose.Cells Java を使用してピボットテーブルを複製する方法。行をコピーし、ピボットテーブルをそのまま保持し、ブックを保存するステップバイステップガイドです。
og_image_alt: Screenshot showing how to duplicate pivot tables by copying rows in
  an Excel workbook
og_title: Aspose.Cells Java で Excel のピボットテーブルを複製する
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
title: Aspose.Cells Java を使用してピボットテーブルを複製する方法
url: /ja/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Cells Java を使用したピボットテーブルの複製方法

Excelブックでピボットテーブルを **how to duplicate pivot** したい場合、このガイドでは完全な実行可能なソリューションを示します。元のピボットを含む行をコピーすることで、Aspose.Cells は新しい場所にピボットの複製を自動的に作成し、すべてのデータ接続と書式設定を保持します。

ピボットテーブルが関与する場合、Excelで行をコピーするのは難しいことがありますが、Aspose.Cells が基礎となる範囲ロジックを処理します。以下のセクションでは、**how to copy rows** の方法、ピボットをそのまま保持する方法、そして変更されたファイルを保存する方法を、純粋な Java コードで示します。

## 前提条件

- IDEにインストールされ、設定された Java 17（またはそれ以降）。
- Aspose.Cells for Java 23.9 以上。[Aspose website](https://purchase.aspose.com/) から入手できます。
- 最初のワークシートに少なくとも1つのピボットテーブルが含まれる Excel ブック（`input.xlsx`）。
- Java プロジェクト構造と Maven/Gradle の依存関係管理に関する基本的な知識。

## 手順 1: ピボットテーブルを含むブックをロードする

最初の操作はソースブックを開くことです。Aspose.Cells はファイルを `Workbook` オブジェクトに読み込み、すべてのワークシート、セル、ピボットテーブルにアクセスできるようにします。

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");
```

**Why this matters:** ファイルをロードするとメモリ上の表現が作成されるため、**copy rows with pivot** のような後続の操作はディスク上の元ファイルを変更せずに実行されます。

## 手順 2: ピボットが存在するワークシートにアクセスする

ほとんどのブックはピボットを最初のシートに配置しますが、インデックスまたは名前で任意のシートを選択できます。ここでは最初のワークシート（`0` ベースのインデックス）を取得します。

```java
        // Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

**Tip:** 複数のピボットがある場合、行をコピーする前に `worksheet.getPivotTables().get(index)` を使用して特定のピボットを対象にしてください。

## 手順 3: 行 0‑20 をコピーして行 30 から開始する（ピボットを複製）

`copyRows` メソッドは、埋め込まれたピボットテーブルを含む行のブロック全体をコピーします。以下の呼び出しは行 0‑20 をコピーし、複製を行 30 から挿入します。

```java
        // Copy rows 0‑20 to start at row 30.
        // This range copy also duplicates the pivot table within the new area.
        worksheet.getCells().copyRows(0, 20, 30);
```

**How it works:**  
- `firstRow` = 0 – コピーする最初の行のインデックス（0 ベース）。  
- `totalRows` = 20 – コピーする行数。  
- `newRowIndex` = 30 – コピー先の開始行。  

ソース範囲にピボットが含まれているため、Aspose.Cells は自動的にコピー先範囲に新しいピボット定義を作成します。これが **how to duplicate pivot** の核心であり、ピボットキャッシュを手動で再作成する必要がありません。

### 一般的なバリエーション

| バリエーション | コードスニペット | 使用する場面 |
|-----------|--------------|-------------|
| 別の範囲をコピー | `worksheet.getCells().copyRows(5, 10, 50);` | ピボットが後方の行から開始する場合。 |
| 元の書式のみを保持 | `CopyOptions options = new CopyOptions(); options.setPasteType(PasteType.ALL); worksheet.getCells().copyRows(0, 20, 30, options);` | コピーする内容を細かく制御したい場合。 |
| 複数のピボットを複製 | Loop over `worksheet.getPivotTables()` and call `copyRows` for each pivot’s range. | 同じシートに複数のピボットテーブルがあるブックの場合。 |

## 手順 4: 変更されたブックを保存する

コピー操作の後、ブックを書き戻してディスクに保存します。元のファイルを上書きすることも、新しいファイルを作成することも可能です。

```java
        // Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Result verification:** Excel で `output.xlsx` を開きます。元のピボットテーブルは変更されていないまま、行 31（行は 0 ベースなので、行 30 は 31 行目）から開始する2つ目のピボットが表示されます。すべてのデータフィールド、フィルター、計算項目が保持されています。

## 完全な実行可能サンプル

部品を組み合わせて、以下の完全なプログラムを Java クラスに貼り付けてすぐに実行できます：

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

**Expected output:**  
- `output.xlsx` には元の位置に元のピボットが含まれます。  
- 2つ目のピボットが行 31 から開始し、元のレイアウトとデータソースを鏡像します。

これで、複製したピボットを比較分析や異なる期間のレポート、または単なるバックアップコピーとして使用できます。

## エッジケースとベストプラクティスのヒント

### 1. 同じシート上の複数ピボットテーブル
ソース範囲に複数のピボットが含まれる場合、`copyRows` はその範囲内の **すべての** ピボットを複製します。単一のピボットだけをコピーするには、まずその範囲を分離してください：

```java
int pivotStart = worksheet.getPivotTables().get(0).getRow();
int pivotRows = worksheet.getPivotTables().get(0).getRowCount();
worksheet.getCells().copyRows(pivotStart, pivotRows, newRow);
```

### 2. 大規模ブック
数千行のコピーはメモリを消費する可能性があります。`Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` を使用して、Aspose.Cells が低メモリモードで動作するようにしてください。

### 3. 元のピボットを参照する数式の保持
元のピボットを参照する数式は変更されません。新しいピボットを参照させる必要がある場合は、コピー後に数式を調整してください：

```java
worksheet.getCells().replace("\\$A\\$1", "$A$31", new ReplaceOptions(ReplaceOptions.REGEX));
```

### 4. ピボットが外部データソースを使用している場合
複製されたピボットは同じ外部接続を引き続き使用します。接続が有効であることを確認するか、`PivotTable.setDataSource()` を使用して再作成してください。

### 5. ピボットなしで行をコピーする
ソース範囲にピボットが **含まれていない** 場合、`copyRows` は通常の行コピーとして動作します。ヘッダー行の移動など、他の目的で **copy rows excel workbook** を行いたいときに便利です。

## よくある質問

**Q: `copyRows` はセルのスタイルもコピーしますか？**  
A: はい。デフォルトでは Aspose.Cells は値、数式、書式、結合セルをコピーします。動作を変更するには `CopyOptions` を使用してください。

**Q: 行を別のワークシートにコピーできますか？**  
A: `copyRows` では直接できません。代わりに範囲を `Range` オブジェクトにコピーし、`range.copy(anotherWorksheet.getCells())` を使用してください。

**Q: コピー先の行にすでにデータがある場合はどうなりますか？**  
A: メソッドはコピー先インデックスから既存の行を上書きします。保持したい場合は、事前に対象行をクリアしてください。

## 結論

これで、Aspose.Cells Java の `copyRows` メソッドを使用して Excel ブック内のピボットテーブルを **how to duplicate pivot** する方法が分かりました。

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法に基づく密接に関連したトピックを取り上げています。各リソースには、ステップバイステップの解説と完全な動作コード例が含まれており、追加の API 機能を習得し、独自プロジェクトで代替実装アプローチを探求するのに役立ちます。

- [Java で Aspose.Cells を使用してピボットテーブルをコピーする方法 – ステップバイステップガイド](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-table-in-java-with-aspose-cells-step-by-st/)
- [Java で Excel ブック間のピボットテーブルをコピーする方法](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/)
- [Aspose.Cells for Java を使用して Excel でピボットテーブルを作成する方法：包括的ガイド](/cells/english/java/data-analysis/create-pivot-tables-excel-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}