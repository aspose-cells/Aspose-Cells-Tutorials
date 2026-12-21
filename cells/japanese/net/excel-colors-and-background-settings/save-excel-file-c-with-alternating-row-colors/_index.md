---
category: general
date: 2026-12-20
description: C#でExcelファイルを保存し、DataTableをインポートして数ステップで行のスタイルを設定し、交互に行の色を適用する。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save excel file c#
- apply alternating row colors
- import datatable to excel
- generate excel with alternating colors
- how to set row background color
language: ja
lastmod: 2026-12-20
og_description: C#でExcelファイルを保存し、即座に交互の行色を付けます。DataTableのインポート、行のスタイリング、そしてスタイル付きブックの生成方法を学びましょう。
og_image_alt: C# console app saving an Excel workbook with alternating row colors
og_title: Save excel file c# – quick guide to alternating row colors
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Save excel file c# and apply alternating row colors by importing a
    DataTable and styling rows in just a few steps.
  headline: Save excel file c# with alternating row colors
  type: TechArticle
tags:
- C#
- Excel automation
- Aspose.Cells
title: Save excel file c# with alternating row colors
url: /ja/net/excel-colors-and-background-settings/save-excel-file-c-with-alternating-row-colors/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 交互に行の色を付けた Excel ファイルを C# で保存する

If you need to **save excel file c#** and make the rows easier to read, this guide shows you how to import a `DataTable`, apply alternating background colors, and write the workbook to disk. You’ll see a complete, runnable example that uses only Aspose.Cells and core .NET APIs.

エクセルへの表形式データのエクスポートは、レポート作成、分析、ユーザー向けダウンロード機能などで頻繁に行われます。このチュートリアルを終える頃には、**import datatable to excel**、**apply alternating row colors**、そして **save excel file c#** を単一のメソッド呼び出しで実行できるようになります。

## 前提条件

* .NET 6.0 以降がインストールされていること。
* Aspose.Cells for .NET のライセンス（開発用には無料トライアルで可）。
* `DataTable` の基本的な知識。
* Visual Studio 2022 または C# に対応した任意の IDE。

## 手順 1: プロジェクトの設定と Aspose.Cells の追加

コンソールプロジェクトを作成し、Aspose.Cells の NuGet パッケージを追加します。

```bash
dotnet new console -n ExcelStyler
cd ExcelStyler
dotnet add package Aspose.Cells
```

このパッケージは `Workbook`、`Style`、およびカスタム書式設定で **save excel file c#** を実現するために必要な型を提供します。

## 手順 2: サンプル DataTable の準備

デモ用に小さな `DataTable` を作成します。必要に応じてご自身のデータソースに置き換えてください。

```csharp
using System;
using System.Data;

DataTable GetSampleData()
{
    var table = new DataTable("Report");
    table.Columns.Add("Id", typeof(int));
    table.Columns.Add("Name", typeof(string));
    table.Columns.Add("Score", typeof(double));

    table.Rows.Add(1, "Alice", 85.5);
    table.Rows.Add(2, "Bob", 92.0);
    table.Rows.Add(3, "Charlie", 78.3);
    table.Rows.Add(4, "Diana", 88.8);
    table.Rows.Add(5, "Ethan", 91.2);

    return table;
}
```

## 手順 3: ワークブックの作成と行スタイルの定義

**how to set row background color** の核心は、2 つの色調を交互に使用する `Style[]` を構築することです。Aspose.Cells では各行ごとに新しい `Style` オブジェクトを作成し、塗りつぶしをカスタマイズできます。

```csharp
using Aspose.Cells;
using System.Drawing;

// Create a new workbook
var workbook = new Workbook();

// Retrieve the source data
DataTable dataTable = GetSampleData();

// Build a style array – one style per data row
Style[] rowStyles = new Style[dataTable.Rows.Count];
for (int i = 0; i < rowStyles.Length; i++)
{
    // Create a new style instance
    rowStyles[i] = workbook.CreateStyle();

    // Alternate between LightYellow and LightCyan
    rowStyles[i].ForegroundColor = (i % 2 == 0) ? Color.LightYellow : Color.LightCyan;
    rowStyles[i].Pattern = BackgroundType.Solid;
}
```

**この仕組み**

* `CreateStyle()` は他のセルに影響を与えない独立したスタイルを返します。  
* `ForegroundColor` と `Pattern = BackgroundType.Solid` を設定するとセルの背景が塗りつぶされます。  
* モジュロ演算 (`i % 2`) により **apply alternating row colors** に必要な交互効果が生まれます。

## 手順 4: スタイル配列で DataTable をインポートする

事前に作成したスタイル配列を添付しながら、データを最初のワークシートにインポートします。`Style[]` を受け取る `ImportDataTable` のオーバーロードが各行に対応するスタイルを適用します。

```csharp
// Import the DataTable into the first worksheet, applying the style array
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells.ImportDataTable(dataTable, true, "A1", rowStyles);
```

**ポイント**

* `true` は Aspose.Cells に列ヘッダーを書き込むよう指示します。  
* `"A1"` はデータ開始位置の左上セルを示します。  
* `rowStyles` を指定することで、インポートされたすべての行が正しい背景色を取得します。

## 手順 5: スタイル付きワークブックをディスクに保存する

最後にワークブックを永続化します。このステップで **save excel file c#** の目的が達成されます。

```csharp
using System.IO;

// Define the output path – adjust as needed
string outputPath = Path.Combine(
    Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
    "StyledReport.xlsx");

// Save the workbook
workbook.Save(outputPath);

Console.WriteLine($"Workbook saved to: {outputPath}");
```

`StyledReport.xlsx` を開くと、ヘッダー行はデフォルトの書式で表示され、各データ行は LightYellow と LightCyan が交互に塗られていることが確認できます。

## 完全な動作例

以下の自己完結型プログラムをコピーして貼り付け、実行してください。



## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックをカバーしています。各リソースには、ステップバイステップの解説と完全な動作コード例が含まれており、追加の API 機能を習得したり、プロジェクトで代替実装アプローチを検討したりするのに役立ちます。

- [C# で Excel の交互行色を適用する – 完全ガイド](/cells/english/net/excel-colors-and-background-settings/apply-alternating-row-colors-in-excel-with-c-complete-guide/)
- [Excel に背景色を追加 – C# の交互行スタイル](/cells/english/net/excel-colors-and-background-settings/add-background-color-excel-alternating-row-styles-in-c/)
- [C# を使用して Excel に交互列色を追加する方法](/cells/english/net/excel-colors-and-background-settings/how-to-add-alternating-column-colors-in-excel-using-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}