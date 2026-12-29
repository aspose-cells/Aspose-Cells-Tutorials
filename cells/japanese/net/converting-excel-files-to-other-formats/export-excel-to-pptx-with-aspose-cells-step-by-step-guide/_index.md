---
category: general
date: 2026-12-28
description: C#でAspose.Cellsを使用してExcelをPPTXにエクスポート。数分でExcelワークシートをPowerPointに変換し、編集可能なシェイプを取得する方法を学びましょう。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- export excel to pptx
- convert excel worksheet to powerpoint
- how to export excel as powerpoint
- generate pptx from excel
language: ja
lastmod: 2026-12-28
og_description: C# で Aspose.Cells を使用して Excel を PPTX にエクスポートします。このチュートリアルでは、Excel
  ワークシートを PowerPoint に変換し、編集可能なシェイプとレイアウトを保持する方法を順を追って説明します。
og_image_alt: Screenshot of a PowerPoint slide generated from an Excel sheet using
  Aspose.Cells
og_title: Excel を PPTX にエクスポート – 開発者向け完全 C# チュートリアル
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  headline: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  type: TechArticle
- description: Export Excel to PPTX using Aspose.Cells in C#. Learn how to convert
    an Excel worksheet to PowerPoint with editable shapes in minutes.
  name: Export Excel to PPTX with Aspose.Cells – step‑by‑step guide
  steps:
  - name: '**Create a new console project**'
    text: '**Create a new console project**'
  - name: '**Add the required NuGet packages**'
    text: '**Add the required NuGet packages**'
  - name: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
    text: '**Copy `input.xlsx`** into the project root or a dedicated `data` folder.'
  - name: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
    text: '**Check shape editability** – Right‑click a shape in PowerPoint and choose
      **Edit Text**. If the option is available, the export succeeded.'
  - name: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
    text: '**Missing shapes** – Ensure the original Excel shapes are not grouped with
      images; grouped objects may be rendered as a single image.'
  - name: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
    text: '**Large ranges** – If the content looks cramped, increase the print area
      or adjust `FitToPages` to `(2,1)` to spread across two slides horizontally.'
  type: HowTo
tags:
- Aspose.Cells
- C#
- PowerPoint automation
title: Aspose.Cells を使用した Excel から PPTX へのエクスポート – ステップバイステップガイド
url: /ja/net/converting-excel-files-to-other-formats/export-excel-to-pptx-with-aspose-cells-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Cells を使用した Excel から PPTX へのエクスポート – ステップバイステップ ガイド

If you need to **export Excel to PPTX**, this guide shows you how to do it with Aspose.Cells in C#. Whether you want to *convert an Excel worksheet to PowerPoint* for a sales deck or embed live data in a presentation, the following steps let you generate a PPTX file that retains editable text boxes and shapes.

You’ll learn how to configure the export options, define the worksheet area, and produce a slide that looks exactly like the source range. The tutorial also covers common pitfalls, such as preserving shape editability and fitting large ranges onto a single slide. By the end, you’ll be able to **generate PPTX from Excel** in any .NET application.

## 前提条件

* .NET 6.0（または .NET Framework 4.7.2+）がインストールされていること  
* **Aspose.Cells** と **Aspose.Slides** のライセンス版（無料評価版でもテストは可能）  
* Visual Studio 2022 や VS Code（C# 拡張機能付き）などの IDE  
* エクスポートしたいデータと図形が含まれる Excel ファイル（`input.xlsx`）

> **Pro tip:** 開発中にパス解決の問題を避けるため、Excel ブックをプロジェクトと同じフォルダーに置いてください。

## Excel を PPTX にエクスポート – プロジェクトの設定

1. **新しいコンソールプロジェクトを作成する**  

   ```bash
   dotnet new console -n ExcelToPptxDemo
   cd ExcelToPptxDemo
   ```

2. **必要な NuGet パッケージを追加する**  

   ```bash
   dotnet add package Aspose.Cells
   dotnet add package Aspose.Slides
   ```

3. **`input.xlsx` をコピーする** into the project root or a dedicated `data` folder.  

   ファイル構成は次のようになります：

   ```
   ExcelToPptxDemo/
   ├─ Program.cs
   ├─ input.xlsx
   └─ ExcelToPptxDemo.csproj
   ```

## 手順 1: 図形を含む Excel ワークブックをロードする

最初のコード行でワークブックを開きます。Aspose.Cells は Microsoft Office がインストールされていなくてもファイルを読み取ります。

```csharp
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

// Load the workbook
Workbook workbook = new Workbook("input.xlsx");
```

*なぜ重要か:* ワークブックをロードすると、ワークシート、チャート、そして後で PowerPoint で編集可能にしたい描画オブジェクト（図形、テキストボックス）にアクセスできるようになります。

## 手順 2: 図形を編集可能に保つためのエクスポートオプションを設定する

Excel を PowerPoint に変換する際、通常は図形を編集可能なままにしたいです。そうしないと静的な画像になってしまいます。`ImageOrPrintOptions` クラスを使用すると、この動作を制御できます。

```csharp
// Configure export options
ImageOrPrintOptions exportOptions = new ImageOrPrintOptions
{
    SaveFormat = SaveFormat.Pptx,          // Target format
    ExportEditableShapes = true            // Preserve TextBox/Shape editability
};
```

*なぜ重要か:* `ExportEditableShapes = true` を設定すると、生成される PPTX スライドにフラット化された画像ではなく、ネイティブな PowerPoint 図形が含まれるようになります。エクスポート後にスライドを調整する予定のある方には必須の設定です。

## 手順 3: エクスポートするワークシート領域を定義し、単一スライドに収める

シート全体または特定の範囲をエクスポートできます。ここでは印刷領域を (`A1:G20`) に設定し、コンテンツを1枚のスライドに収めるように強制しています。

```csharp
// Choose the first worksheet
Worksheet sheet = workbook.Worksheets[0];

// Define the printable area (adjust as needed)
sheet.PageSetup.PrintArea = "A1:G20";

// Fit the range to a single slide (1 page wide, 1 page tall)
sheet.PageSetup.FitToPages(1, 1);
```

*なぜ重要か:* `PrintArea` はエクスポート対象を必要なセルに限定し、`FitToPages(1, 1)` はコンテンツを拡大縮小して追加のスライドにまたがらないようにします。簡潔なプレゼンテーションのために *how to export Excel as PowerPoint* する際の一般的な要件です。

## 手順 4: 範囲を PPTX スライドとしてエクスポートする

ここではワークシートの `Cells` コレクションに対して `ExportToImage` メソッドを呼び出します。メソッド名に「image」とありますが、設定した `SaveFormat` を尊重し、PPTX ファイルを生成できます。

```csharp
// Export the defined range to PPTX
sheet.Cells.ExportToImage(
    startRow: 0,
    startColumn: 0,
    totalRows: sheet.Cells.MaxDataRow + 1,
    totalColumns: sheet.Cells.MaxDataColumn + 1,
    exportOptions,
    "output.pptx");
```

*なぜ重要か:* `ExportToImage` はセルマトリックスを読み取り、設定したオプションでレンダリングし、`output.pptx` に完全に編集可能な PowerPoint スライドを書き出します。このメソッドはページ設定ごとにスライドを自動的に作成するため、`FitToPages(1,1)` を使用すれば正確に1枚のスライドが得られます。

### 期待される出力

Microsoft PowerPoint で `output.pptx` を開くと：

* スライドは元の Excel ファイルの `A1:G20` のレイアウトをそのまま反映しています。  
* すべてのテキストボックス、図形、チャートがネイティブな PowerPoint オブジェクトとして表示され、さらに編集可能です。  
* 書式が失われません — フォント、色、枠線が保持されています。

## 手順 5: 編集可能性の確認と一般的な問題のトラブルシューティング

1. **形状の編集可能性を確認する** – PowerPoint で図形を右クリックし、**Edit Text** を選択します。このオプションが利用できればエクスポートは成功です。  

2. **図形が欠落** – 元の Excel の図形が画像とグループ化されていないことを確認してください。グループ化されたオブジェクトは単一の画像としてレンダリングされる可能性があります。  

3. **大きな範囲** – コンテンツが詰まって見える場合は、印刷領域を拡大するか、`FitToPages` を `(2,1)` に調整して横方向に2枚のスライドに分割してください。  

> **Pro tip:** 企業用テンプレート向けに *generate PPTX from Excel* する際は、ワークシートのページ余白をスライドの余白設定に合わせてください。これにより、後で手動で位置調整する必要が減ります。

## 完全な動作例

以下は、直接コピーして貼り付け、実行できる完全な `Program.cs` ファイルです。

```csharp
using System;
using Aspose.Cells;
using Aspose.Slides;   // required for PPTX output

namespace ExcelTo


## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックを取り上げています。各リソースには、ステップバイステップの解説と完全な動作コード例が含まれており、追加の API 機能を習得し、独自プロジェクトで代替実装アプローチを検討するのに役立ちます。

- [Copy pivot table and export Excel to PPTX with Aspose.Cells](/cells/english/net/converting-excel-files-to-other-formats/copy-pivot-table-and-export-excel-to-pptx-with-aspose-cells/)
- [Export Excel Workbook and Worksheet Properties to HTML Using Aspose.Cells for .NET](/cells/english/net/workbook-operations/export-excel-properties-to-html-aspose-cells-net/)
- [How to Export Excel to HTML with Grid Lines Using Aspose.Cells for .NET](/cells/english/net/workbook-operations/export-excel-to-html-grid-lines-aspose-cells-net/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}