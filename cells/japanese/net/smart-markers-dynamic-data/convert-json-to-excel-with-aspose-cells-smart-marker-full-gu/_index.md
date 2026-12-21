---
category: document-processing
date: 2026-12-20
description: Aspose.Cells Smart Marker を使用して JSON を Excel に変換し、ワークシートを TXT にエクスポートして、数分で結果のテキストファイルを作成します。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert JSON to Excel
- aspose cells smart marker
- export worksheet to txt
- generate txt from excel
- export result text file
language: ja
lastmod: 2026-12-20
og_description: Aspose.Cells Smart Marker を使用して JSON を Excel に変換します。ワークシートを TXT にエクスポートし、結果のテキストファイルを迅速に生成する方法を学びましょう。
og_image_alt: Illustration of JSON data flowing into an Excel sheet and being saved
  as a TXT file
og_title: Convert JSON to Excel with Aspose.Cells Smart Marker – step‑by‑step
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Convert JSON to Excel using Aspose.Cells Smart Marker and export the
    worksheet to TXT, creating a result text file in minutes.
  headline: Convert JSON to Excel with Aspose.Cells Smart Marker – full guide
  type: TechArticle
- description: Convert JSON to Excel using Aspose.Cells Smart Marker and export the
    worksheet to TXT, creating a result text file in minutes.
  name: Convert JSON to Excel with Aspose.Cells Smart Marker – full guide
  steps:
  - name: '**Define the JSON source** – a simple array of objects.'
    text: '**Define the JSON source** – a simple array of objects.'
  - name: '**Create a workbook and add a Smart Marker** that expects a single value
      (the whole JSON array).'
    text: '**Create a workbook and add a Smart Marker** that expects a single value
      (the whole JSON array).'
  - name: '**Configure Smart Marker options** so the array is treated as one entity
      (`ArrayAsSingle = true`).'
    text: '**Configure Smart Marker options** so the array is treated as one entity
      (`ArrayAsSingle = true`).'
  - name: '**Process the Smart Marker** and **export the worksheet to TXT** using
      `ExportDataTable` and `File.WriteAllText`.'
    text: '**Process the Smart Marker** and **export the worksheet to TXT** using
      `ExportDataTable` and `File.WriteAllText`.'
  - name: '**Verify** that the generated text file contains the expected output.'
    text: '**Verify** that the generated text file contains the expected output.'
  type: HowTo
tags:
- Aspose.Cells
- JSON
- Excel automation
- Text export
title: Aspose.Cells スマートマーカーでJSONをExcelに変換する – 完全ガイド
url: /ja/net/smart-markers-dynamic-data/convert-json-to-excel-with-aspose-cells-smart-marker-full-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Cells Smart Marker を使用した JSON から Excel への変換 – 完全ガイド

**JSON を Excel に変換**する必要がある場合、このチュートリアルでは Aspose.Cells Smart Marker を使用した簡潔な方法を示します。また、**ワークシートを TXT にエクスポート**し、**結果テキストファイルを生成**する方法も、.NET プロジェクトを離れることなく学べます。

スプレッドシートで JSON データを扱うことは一般的な要件です――レポート ダッシュボードの構築、API 結果のインポート、または下流の分析用データの準備など、さまざまなシナリオがあります。Aspose.Cells Smart Marker を使用すると、JSON 構造を直接 Excel のセルにマッピングでき、同じ API で最終シートをプレーンテキスト ファイルに書き出すことも可能です。このガイドの最後までに、以下のことができる実行可能なプログラムが手に入ります。

* JSON 配列を読み取る
* 配列全体を単一の値として扱う Smart Marker を挿入する
* Smart Marker を処理する
* 結果テキストファイルを任意の場所にエクスポートする

## 前提条件

| Requirement | Reason |
|-------------|--------|
| .NET 6.0 or later | Aspose.Cells for .NET は .NET 6 以降をサポートし、`SmartMarkerOptions` クラスを提供します。 |
| Aspose.Cells for .NET NuGet package | このライブラリには `Workbook`、`Worksheet`、および Smart Marker 機能が含まれています。 |
| Basic C# knowledge | コードは標準的な C# 構文（`string`、オブジェクト初期化）を使用しています。 |
| An IDE (Visual Studio, Rider, or VS Code) | サンプルをコンパイルして実行するためです。 |

Install the package via the .NET CLI:

```bash
dotnet add package Aspose.Cells
```

## ソリューションの概要

1. **JSON ソースを定義** – オブジェクトのシンプルな配列。  
2. **ワークブックを作成し、単一の値（JSON 配列全体）を期待する Smart Marker を追加**。  
3. **Smart Marker オプションを設定**し、配列を単一エンティティとして扱う（`ArrayAsSingle = true`）。  
4. **Smart Marker を処理**し、`ExportDataTable` と `File.WriteAllText` を使用して **ワークシートを TXT にエクスポート**。  
5. **検証**：生成されたテキストファイルに期待通りの出力が含まれていることを確認。

各ステップの下には、正確なコードとそのステップが重要な理由の簡潔な説明が表示されます。

## ステップ 1: Smart Marker が使用する JSON ソースを定義する

```csharp
// Step 1: Define the JSON source that will be used by the Smart Marker
string jsonString = "[{\"Name\":\"Alice\"},{\"Name\":\"Bob\"}]";
```

*このステップが重要な理由*：  
Smart Marker は実行時に JSON 文字列を読み取ります。JSON を `string` 変数に保持しておくことで、後で `File.ReadAllText` によるファイル読み取りや HTTP 応答に置き換えても、他のコードを変更する必要がありません。

## ステップ 2: 新しいワークブックを作成し、最初のワークシートを取得する

```csharp
// Step 2: Create a new workbook and get the first worksheet
Workbook workbook = new Workbook();                     // an empty Excel file in memory
Worksheet worksheet = workbook.Worksheets[0];           // the default first sheet
```

*このステップが重要な理由*：  
`Workbook` は Excel ファイルを表します。`Worksheets[0]` にアクセスすると、Smart Marker を配置する最初のシートへのハンドルが取得できます。

## ステップ 3: 単一の値（JSON 配列全体）を期待する Smart Marker を挿入する

```csharp
// Step 3: Insert a Smart Marker that expects a single value (the whole JSON array)
worksheet.Cells["A1"].PutValue("&=SmartMarker:JsonArray");
```

*このステップが重要な理由*：  
マーカー `&=SmartMarker:JsonArray` は、Aspose.Cells に対してセルを `JsonArray` 変数（ステップ 1 の JSON 文字列）の値で置き換えるよう指示します。`ArrayAsSingle = true` を設定するため、配列全体が単一のセル値として挿入され、行に展開されません。

## ステップ 4: 配列全体を単一の値として扱うように Smart Marker オプションを設定する

```csharp
// Step 4: Configure Smart Marker options to treat the entire array as one value
SmartMarkerOptions smartMarkerOptions = new SmartMarkerOptions
{
    ArrayAsSingle = true   // The whole JSON array is processed as a single entity
};
```

*このステップが重要な理由*：  
`ArrayAsSingle` は、セルに生の JSON テキストを表示したい場合の **JSON を Excel に変換** の重要な設定です。これを設定しないと、Aspose.Cells は各配列要素を別々の行にマッピングしようとしますが、シンプルなエクスポートでは不要です。

## ステップ 5: Smart Marker を処理し、ワークシートを TXT ファイルにエクスポートする

```csharp
// Step 5: Process the Smart Marker and export the worksheet to a TXT file
workbook.CalculateFormula(smartMarkerOptions); // runs the Smart Marker engine

// Export the used range of the worksheet to a DataTable
DataTable dt = worksheet.ExportDataTable(0, 0, true);

// Write the DataTable content to a plain‑text file (tab‑delimited by default)
string outputPath = Path.Combine(Environment.CurrentDirectory, "Result.txt");
File.WriteAllText(outputPath, ConvertDataTableToText(dt));

Console.WriteLine($"Result text file created at: {outputPath}");
```

```csharp
// Helper method that converts a DataTable to a tab‑delimited string
static string ConvertDataTableToText(DataTable table)
{
    var lines = new List<string>();

    // Optional: include column headers
    lines.Add(string.Join("\t", table.Columns.Cast<DataColumn>()
                                          .Select(col => col.ColumnName)));

    foreach (DataRow row in table.Rows)
    {
        lines.Add(string.Join("\t", row.ItemArray));
    }

    return string.Join(Environment.NewLine, lines);
}
```

*このステップが重要な理由*：  

* `Workbook.CalculateFormula` は、定義したオプションで Smart Marker エンジンを実行します。  
* `Worksheet.ExportDataTable` は、使用された範囲を `DataTable` に抽出します。  
* `File.WriteAllText` はそのデータを `Result.txt` に書き込み、**結果テキストファイルのエクスポート**要件を満たします。  
* ヘルパーメソッドはテーブルをタブ区切りテキストファイルとしてフォーマットし、TXT エクスポート時のデフォルトレイアウトとなります。

### 期待される出力

プログラムを実行した後、`Result.txt` を開きます。JSON 配列が含まれた 1 行が表示されるはずです。

```
[{"Name":"Alice"},{"Name":"Bob"}]
```

ワークブックも保存する場合（`workbook.Save("Output.xlsx")`）、セル **A1** に同じ JSON 文字列が表示されます。

## 完全な実行可能サンプル

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.IO;
using Aspose.Cells;

class JsonToExcelDemo
{
    static void Main()
    {
        // 1. JSON source
        string jsonString = "[{\"Name\":\"Alice\"},{\"Name\":\"Bob\"}]";

        // 2. Create workbook and worksheet
        Workbook workbook = new Workbook();
        Worksheet worksheet = workbook.Worksheets[0];

        // 3. Insert Smart Marker that expects the whole JSON array
        worksheet.Cells["A1"].PutValue("&=SmartMarker:JsonArray");

        // 4. Configure Smart Marker to treat the array as a single value
        SmartMarkerOptions options = new SmartMarkerOptions
        {
            ArrayAsSingle = true
        };

        // 5. Process Smart Marker
        workbook.CalculateFormula(options);

        // 6. Export worksheet content to a TXT file
        DataTable dt = worksheet.ExportDataTable(0, 0, true);
        string txtPath = Path.Combine(Environment.CurrentDirectory, "Result.txt");
        File.WriteAllText(txtPath, ConvertDataTableToText(dt));

        Console.WriteLine($"JSON has been converted to Excel and exported to: {txtPath}");
    }

    // Helper: convert DataTable to tab‑delimited text
    static string ConvertDataTableToText(DataTable table)
    {
        var lines = new List<string>();
        lines.Add(string.Join("\t", table.Columns.Cast<DataColumn>()
                                                .Select(col => col.ColumnName)));
        foreach (DataRow row in table.Rows)
        {
            lines.Add(string.Join("\t", row.ItemArray));
        }
        return string.Join(Environment.NewLine, lines);
    }
}
```

コードを新しいコンソール プロジェクトに貼り付け、Aspose.Cells の NuGet パッケージを復元して実行してください。プログラムは **JSON を Excel に変換**し、JSON 文字列をセル **A1** に配置し、`Result.txt` という名前の **Excel からの TXT を生成**します。

## 一般的なバリエーションとエッジケース

| Scenario | Adjustment |
|----------|------------|
| **Large JSON payload**（メガバイト） | 行を拡張する必要がある場合は `Workbook.Settings.MaxRows` を増やすか、Excel を介さずに JSON を直接テキストファイルに書き出してください。 |
| **Nested objects**（例: `[{ \"User\": {\"Name\":\"Alice\"}}]`） | `&=SmartMarker:User.Name` のようなより具体的な Smart Marker を使用し、`ArrayAsSingle = false` に設定して行を展開します。 |
| **Need column headers** | マーカーの前にヘッダー行を書き込み（`worksheet.Cells["A1"].PutValue("UserData");`）、マーカーは `A2` から開始します。 |
| **Export to CSV instead of TXT** | ヘルパーを `workbook.Save("Result.csv", SaveFormat.CSV);` に置き換えます。 |
| **Multiple JSON arrays** | 追加のマーカー（`&=SmartMarker:AnotherArray`）を定義し、必要に応じて別々の `SmartMarkerOptions` で処理します。 |

### プロのコツ

**ワークシートを TXT にエクスポート**する際、デフォルトの区切り文字はタブです。カンマ区切りのファイルが必要な場合は、ヘルパーを `,` を区切り文字として使用するように変更してください。

```csharp
lines.Add(string.Join(",", row.ItemArray));
```

## 結論

これで、Aspose.Cells Smart Marker を使用した **JSON を Excel に変換** の完全な本番対応パターンが手に入り、**ワークシートを TXT にエクスポート**して **結果テキストファイルを生成**する方法もわかりました。このアプローチによりコードは短く保たれ、手動のパースを回避でき、文字列として表現できるあらゆる JSON に対応します。

次に、以下を検討してください：

* **Aspose.Cells Smart Marker** のコレクションループなど高度な機能  
* Excel ファイルを他の形式（`XLSX`、`CSV`）で書き出し、互換性を拡大する  
* 生成された **結果テキストファイル** を、プレーンテキスト入力を消費するデータパイプラインの中間ステップとして使用する

さまざまな JSON 構造で実験したり、Excel シートにスタイリングを追加したり、複数の Smart Marker を連結したりしてみてください。コーディングを楽しんで！

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックを取り上げています。各リソースには、ステップバイステップの解説と完全な動作コード例が含まれており、追加の API 機能を習得し、プロジェクトで代替実装アプローチを検討するのに役立ちます。

- [Aspose.Cells Smart Marker を使用して .NET で JSON データから Excel を作成する](/cells/english/net/smart-markers-dynamic-data/how-to-create-excel-from-json-data-with-aspose-cells-and-sma/)
- [Aspose.Cells を使用して JSON を Excel に変換し、JSON から Excel にデータを入力する方法](/cells/english/java/excel-import-export/how-to-convert-json-to-excel-and-populate-excel-from-json-us/)
- [Java と Aspose.Cells を使用して Excel から txt をエクスポートする方法](/cells/english/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}