---
category: general
date: 2026-11-28
description: Aspose.Cells を使用して Excel から txt をエクスポートする方法。 有効数字の設定と保持、数ステップでブックを txt
  として保存する方法を学びましょう。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to export txt
- set significant digits
- keep significant digits
- export excel to txt
- save workbook as txt
language: ja
lastmod: 2026-11-28
og_description: Aspose.Cells を使用して Excel から txt をエクスポートする方法。このガイドでは、有効数字を設定し、有効数字を保持し、ワークブックを効率的に
  txt として保存する方法を示します。
og_image_alt: Screenshot of Java code that demonstrates how to export txt from Excel
  while preserving significant digits
og_title: JavaでExcelからtxtをエクスポートする方法 – 完全ステップバイステップガイド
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
title: Java と Aspose.Cells を使用して Excel から txt をエクスポートする方法
url: /ja/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# ExcelからJavaとAspose.Cellsを使用してtxtをエクスポートする方法

Excelブックから **txtをエクスポートする方法** が必要な場合、このガイドは完全なソリューションを提供します。 有意数字の設定方法、保持方法、そして最終的に数行のJavaコードでブックをtxtとして保存する方法が分かります。

データをプレーンテキストファイルにエクスポートすることは、データパイプライン、レガシーシステム、またはシンプルなレポート作成で一般的な要件です。以下の例は Aspose.Cells for Java ライブラリを使用しており、TXT 変換プロセスを細かく制御できます。このチュートリアルの最後までに、Excel ファイルを作成し、特定の有意数字で数値をフォーマットし、その結果を TXT ファイルに書き出す実行可能なプログラムが完成します。

## 前提条件

* Java Development Kit 17（またはそれ以降）をインストール済み
* Maven または Gradle で依存関係を管理
* 有効な Aspose.Cells for Java ライセンス（評価用の無料トライアルでも可）
* Java 構文と Maven プロジェクト構造の基本的な知識

## 手順 1: Mavenプロジェクトのセットアップ

新しい Maven プロジェクトを作成するか、既存のプロジェクトに Aspose.Cells の依存関係を追加します。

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

依存関係を追加すると、ライブラリとそのトランジティブ JAR がダウンロードされるため、手動で JAR を扱うことなく API を使用できます。

## 手順 2: ワークブックを作成し、小さな数値を書き込む

最初のコードブロックは新しい `Workbook` オブジェクトを作成し、デフォルトのワークシートにアクセスし、セル **A1** に極小の数値を入れます。この値は **set significant digits** オプションが出力に与える影響を示すためのものです。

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

`putValue` メソッドは生の double 精度の数値を格納します。この時点ではワークブックはメモリ上にのみ存在しています。

## 手順 3: 有意数字を保持するためのTXT保存オプションを設定

Aspose.Cells は `TxtSaveOptions` クラスを提供しており、数値をプレーンテキストファイルに書き込む方法を制御できます。`setSignificantDigitsCount` メソッドは、固定小数点形式を使用する代わりに **keep significant digits** するようエクスポーターに指示します。

```java
        // Configure TXT save options
        TxtSaveOptions txtOptions = new TxtSaveOptions();
        // Retain 5 significant digits when exporting
        txtOptions.setSignificantDigitsCount(5); // keep significant digits
```

カウントを `5` に設定すると、元の値の最初の 5 桁の非ゼロ数字が出力に含まれ、値の大きさに関係なく保持されます。これは精度が重要な場合の **export excel to txt** 要件の核心です。

## 手順 4: 設定したオプションを使用してワークブックをtxtとして保存

ここで `save` メソッドを呼び出し、目的のファイルパスと `TxtSaveOptions` インスタンスを渡します。この手順で **save workbook as txt** 操作が完了します。

```java
        // Save the workbook as a TXT file
        String outputPath = "output/SigDigits.txt";
        workbook.save(outputPath, txtOptions);
    }
}
```

プログラムを実行すると、`output` フォルダーに `SigDigits.txt` という名前のファイルが生成されます。ファイルの内容は 1 行です：

```
0.00012346
```

数値が 5 桁の有意数字（`12346`）に丸められていることに注目してください。これは **step 3** の設定と一致します。`setSignificantDigitsCount` を `3` に変更すると、ファイルには `0.000123` が書き込まれます。

## 完全な動作例

以下はコンパイルして実行できる完全な Java ソースファイルです。追加のコードは不要です。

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

### 期待される出力

実行後、`output/SigDigits.txt` を開くと次のようになっているはずです：

```
0.00012346
```

ファイルには正確に 5 桁の有意数字でフォーマットされた数値が含まれており、**set significant digits** 機能が意図通りに動作していることが確認できます。

## なぜ固定小数点ではなく有意数字を使用するのか？

* **Data integrity** – 科学的または金融データセットの多くは、桁数が大きく変わっても同じ相対精度が求められます。固定小数点では重要な情報が切り捨てられたり、不要な末尾ゼロが付加されたりします。
* **Compatibility** – プレーンテキストを消費するレガシーシステムは、科学表記や特定の精度での数値を期待することが多いです。有意数字を制御することで、後処理なしでこれらの期待に応えられます。
* **Readability** – エンドユーザーにデータを提示する際、意味のある桁数だけを残すことで可読性が向上します。

## 一般的なバリエーションとエッジケース

### 全範囲のエクスポート

特定の範囲だけを **export excel to txt** したい場合は、`TxtSaveOptions` の `setRange` プロパティを設定します。

```java
txtOptions.setRange("A1:B10"); // only export cells A1 through B10
```

### カスタム区切り文字の使用

デフォルトでは Aspose.Cells はタブ文字で列を区切ります。区切り文字をカンマなどに変更したい場合は以下を使用します：

```java
txtOptions.setSeparator(',');
```

### 空セルの処理

空セルは空文字列として書き込まれます。`NULL` などのプレースホルダーを使用したい場合は次のように設定します：

```java
txtOptions.setEmptyCellString("NULL");
```

### 大規模ワークブック

数百万行を含むワークシートを扱う場合は、ストリーミングを有効にしてメモリ使用量を削減します：

```java
txtOptions.setEnableMemoryOptimization(true);
```

## プロのコツ

* **Reuse the same `TxtSaveOptions`** オブジェクトを複数回の保存で使い回すと、フォーマット規則が一定の場合にオブジェクト生成の繰り返しを防げます。
* **Validate the output** 生成された TXT ファイルを `BufferedReader` で読み戻し、桁数をチェックします。自動テストにより **keep significant digits** 設定が回帰しないことを保証できます。
* **License placement** – Aspose.Cells のライセンスファイル（`Aspose.Total.lic`）をクラスパスのルートに配置します。ワークブック作成前に `License license = new License(); license.setLicense("Aspose.Total.lic");` を呼び出すことで評価版の透かしを回避できます。

## 結論

これで **Excelブックから txt をエクスポートする方法** を Java と Aspose.Cells を使って習得し、**set significant digits** の設定方法、エクスポートファイルでの **keep significant digits** の保持方法、そして **save workbook as txt** を出力形式を完全にコントロールしながら実行できるようになりました。この手法は単一セルの例だけでなく大規模データセットにも適用でき、さまざまな下流システムへのエクスポートプロセスを柔軟に調整できます。

次に、**export excel to csv**、**convert Excel to JSON with Aspose.Cells**、または **apply custom number formats before export** といった関連トピックを探求してください。これらは同じ API を基盤としており、データ交換ワークフローをさらに効率化できます。

プロジェクトの正確な要件に合わせて、桁数、区切り文字、範囲選択を自由に試してみてください。ハッピーコーディング！

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法に基づく密接に関連したトピックをカバーしています。各リソースには、ステップバイステップの解説付きの完全なコード例が含まれており、追加の API 機能を習得したり、独自プロジェクトで代替実装アプローチを検討したりするのに役立ちます。

- [Excelをtxtとして保存 – 有意数字で数値をエクスポートする完全なC#ガイド](/cells/english/net/converting-excel-files-to-other-formats/save-excel-as-txt-complete-c-guide-to-export-numbers-with-si/)
- [Javaで有意数字を制限してExcelをTXTにエクスポートする方法](/cells/english/java/excel-import-export/how-to-export-excel-to-txt-with-limited-significant-digits-u/)
- [カスタムセル区切り文字の設定 – ExcelテーブルをTXTにエクスポート](/cells/english/java/excel-import-export/set-custom-cell-separator-export-excel-table-to-txt/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}