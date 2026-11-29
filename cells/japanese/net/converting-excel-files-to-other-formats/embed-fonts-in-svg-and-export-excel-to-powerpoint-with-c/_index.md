---
category: general
date: 2026-11-28
description: Aspose.Cells for .NET を使用して SVG にフォントを埋め込み、Excel を PowerPoint にエクスポートする方法、ブックを
  SVG として保存する方法、そして C# で JSON から Excel を入力する方法を学びます。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- embed fonts in svg
- export excel to powerpoint
- save workbook as svg
- populate excel from json
language: ja
lastmod: 2026-11-28
og_description: .NET 用 Aspose.Cells で SVG にフォントを埋め込み、Excel を PowerPoint にエクスポートし、ブックを
  SVG として保存し、C# で JSON から Excel にデータを入力します。
og_image_alt: Screenshot showing an SVG file with embedded fonts generated from a
  C# workbook
og_title: SVGにフォントを埋め込み、ExcelをPowerPointにエクスポートする – C#ガイド
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  headline: Embed fonts in SVG and export Excel to PowerPoint with C#
  type: TechArticle
- description: Embed fonts in SVG using Aspose.Cells for .NET and learn how to export
    Excel to PowerPoint, save workbook as SVG, and populate Excel from JSON in C#.
  name: Embed fonts in SVG and export Excel to PowerPoint with C#
  steps:
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Rendering;'
  - name: Code example
    text: '```csharp using Aspose.Cells;'
  - name: Step‑by‑step implementation
    text: '```csharp using Aspose.Cells; using Aspose.Cells.Export;'
  - name: Full walkthrough
    text: '```csharp using Aspose.Cells; using Aspose.Cells.SmartMarkers;'
  type: HowTo
tags:
- Aspose.Cells
- C#
- Excel automation
title: C#でSVGにフォントを埋め込み、ExcelをPowerPointにエクスポート
url: /ja/net/converting-excel-files-to-other-formats/embed-fonts-in-svg-and-export-excel-to-powerpoint-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C# で SVG にフォントを埋め込み、Excel を PowerPoint にエクスポートする方法

Excel ファイルを C# で扱う際に **SVG にフォントを埋め込み** たい場合は、このガイドがエンドツーエンドの完全なソリューションを示します。また、**Excel を PowerPoint にエクスポート**、**ブックを SVG として保存**、そして Aspose.Cells for .NET を使用した **JSON から Excel へのデータ投入** も学べます。

これらのシナリオは、レポート ダッシュボードの作成、印刷可能なグラフィックの生成、データ駆動型プレゼンテーションの自動化などで一般的です。チュートリアルの最後までに、.NET プロジェクトにそのまま組み込める 4 つの実行可能サンプルコードが手に入ります。

## 前提条件

- .NET 6.0 以降（.NET Framework 4.7+ でも動作します）
- Aspose.Cells for .NET NuGet パッケージ（`Install-Package Aspose.Cells`）
- C# と JSON 構文の基本的な知識
- Visual Studio 2022 などの IDE（.cs ファイルを扱えるエディタなら可）

---

![Embed fonts in SVG example](/images/embed-fonts-svg.png){: .align-center }

*上図は、フォント データが埋め込まれた SVG ファイルの例で、任意のデバイスでテキストが正しく表示されることを示しています。*

## 1. Aspose.Cells で SVG にフォントを埋め込む

フォントを埋め込むことで、生成した SVG がどのブラウザでも同一に表示されます。たとえ対象マシンに元のフォントがインストールされていなくても問題ありません。Aspose.Cells では `SvgSaveOptions` の 2 つのプロパティでこれを実現します。

- `EmbedFonts` – フォント ファイルを SVG 内に含めます。
- `FontVariationSelectors` – Unicode バリエーション セレクタのサポートを追加します（複雑なスクリプトに有用）。

### 手順実装

```csharp
using Aspose.Cells;
using Aspose.Cells.Rendering;

// 1️⃣ Create a workbook (or load an existing one)
Workbook workbook = new Workbook();               // starts with a blank workbook
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells["A1"].PutValue("Hello, world!");

// 2️⃣ Configure SVG save options to embed fonts
SvgSaveOptions svgOptions = new SvgSaveOptions
{
    EmbedFonts = true,                     // embed the font data
    FontVariationSelectors = true         // enable variation selector support (v25.9)
};

// 3️⃣ Save the workbook as an SVG file
string svgPath = @"C:\Temp\EmbeddedFont.svg";
workbook.Save(svgPath, svgOptions);
```

**動作の理由:**  
`EmbedFonts` は、ブックで参照されているフォント ファイルを SVG の `<defs>` セクションにコピーします。ブラウザがファイルを読み込むと、埋め込まれた `<font-face>` 定義を参照して、Excel と同じ見た目でテキストを描画します。`FontVariationSelectors` は、Unicode バリエーション セレクタが必要な文字（例: 絵文字や一部のアジア文字）を正しく保持します。

**よくある落とし穴**

- ソース ブックで使用しているフォントが実行マシンにインストールされていないと、Aspose は埋め込めません。
- フォント ファイルが大きいと SVG のサイズが増大します。必要なフォントだけを使用してください。

---

## 2. フォント埋め込みなしでブックを SVG として保存

軽量な SVG が必要で、ビューア側のフォントに依存しても構わない場合は、同じ `SvgSaveOptions` クラスで埋め込みをオフにできます。

### コード例

```csharp
using Aspose.Cells;

Workbook wb = new Workbook(@"C:\Data\Sample.xlsx");

// Disable font embedding for a smaller file
SvgSaveOptions opts = new SvgSaveOptions
{
    EmbedFonts = false,
    FontVariationSelectors = false
};

wb.Save(@"C:\Output\Sample.svg", opts);
```

**結果:** 生成された `Sample.svg` には、元のフォント ファミリ名を参照するプレーン テキスト要素が含まれます。ビューアにそのフォントが無い場合は、システム デフォルトにフォールバックします。

---

## 3. OLE オブジェクトを編集可能なまま Excel を PowerPoint にエクスポート

PowerPoint プレゼンテーションでは、チャートやテーブルなどの OLE オブジェクトを埋め込み、エクスポート後も編集可能にしたいことがあります。Aspose.Cells の `PresentationExportOptions` には、OLE コンテンツを保持するスイッチが用意されています。

### 手順実装

```csharp
using Aspose.Cells;
using Aspose.Cells.Export;

// Load a workbook that contains an OLE object (e.g., an embedded Word document)
Workbook wb = new Workbook(@"C:\Data\OleObject.xlsx");

// Configure export options to retain OLE objects
PresentationExportOptions pptOptions = new PresentationExportOptions
{
    ExportOleObjects = true   // keep OLE objects editable in the PPTX
};

// Save as PowerPoint presentation
wb.Save(@"C:\Output\ExcelToPpt.pptx", SaveFormat.Pptx, pptOptions);
```

**解説:**  
`ExportOleObjects` を `true` に設定すると、ワークシート上の各 OLE オブジェクトが PowerPoint のネイティブ シェイプに変換され、元の埋め込みファイルが保持されます。PowerPoint でシェイプをダブルクリックすると、元アプリケーション（Word、Excel など）で OLE コンテンツが開き、直接編集できます。

**ヒント**

- 対象の PowerPoint ビューアが OLE 編集に対応しているか確認してください（デスクトップ版 PowerPoint は対応、オンラインビューアは未対応の場合があります）。
- 大きな OLE オブジェクトは PPTX のサイズを増やすので、埋め込む前に画像を圧縮するなどの対策を検討してください。

---

## 4. Smart Marker（マスタ‑詳細）で JSON から Excel を自動入力

Smart Marker を使えば、JSON、XML、DataTable のデータを Excel テンプレートにループ処理を書かずにマージできます。`RepeatWorksheet` オプションを有効にすると、マスターレコードごとに新しいシートが作成され、注文と明細行のようなマスタ‑詳細レポートに最適です。

### 完全な手順

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;

// 1️⃣ Sample JSON representing master records with detail lines
string json = @"
[
  {
    ""OrderId"": 1,
    ""Customer"": ""Acme Corp"",
    ""Lines"": [
      { ""Item"": ""Widget A"", ""Qty"": 2, ""Price"": 9.99 },
      { ""Item"": ""Widget B"", ""Qty"": 1, ""Price"": 19.99 }
    ]
  },
  {
    ""OrderId"": 2,
    ""Customer"": ""Beta Ltd"",
    ""Lines"": [
      { ""Item"": ""Gadget C"", ""Qty"": 5, ""Price"": 4.99 }
    ]
  }
]";

// 2️⃣ Load the Excel template that contains Smart Marker tags
// Example tags in TemplateSheet.xlsx:
//   ${OrderId}   ${Customer}
//   ${Lines.Item}   ${Lines.Qty}   ${Lines.Price}
SmartMarkerProcessor sm = new SmartMarkerProcessor(new Workbook(@"C:\Templates\TemplateSheet.xlsx"));

// Enable worksheet repetition for each master record
sm.Options.RepeatWorksheet = true;

// 3️⃣ Process the JSON and generate the result workbook
sm.Process(json);

// 4️⃣ Save the populated workbook
sm.Workbook.Save(@"C:\Output\MasterDetailResult.xlsx");
```

**仕組み:**  
Smart Marker はテンプレート内の `${}` で囲まれたプレースホルダーを走査します。`RepeatWorksheet` が `true` の場合、プロセッサはトップレベルの JSON オブジェクト（各注文）ごとにテンプレート シートをクローンします。クローンされたシート内で `Lines` 配列がテーブルに展開され、典型的なマスタ‑詳細レイアウトが生成されます。

**考慮すべきエッジケース**

- JSON に null 値が含まれると、Smart Marker は空セルを書き込みます。`sm.Options.NullValue` でこの動作をカスタマイズできます。
- 大容量の JSON はメモリ使用量が増大するため、データをストリーミングしたりバッチ処理したりすることを検討してください。

---

## 5. すべてをまとめたサンプル プロジェクト

以下は、4 つのシナリオすべてを 1 つの実行可能ファイルでデモンストレーションする最小コンソール アプリケーションです。ファイル パスを環境に合わせて調整すればすぐに実行できます。



## 次に学ぶべきこと

以下のチュートリアルは、本ガイドで示したテクニックを発展させた関連トピックを扱っています。各リソースには、ステップバイステップの解説と完全な動作コード例が含まれており、API の追加機能習得や代替実装アプローチの探索に役立ちます。

- [How to embed fonts in SVG when converting Excel files to SVG and PowerPoint](/cells/english/net/converting-excel-files-to-other-formats/how-to-embed-fonts-in-svg-when-converting-excel-files-to-svg/)
- [Save Excel Workbook as PDF with Custom Fonts using Aspose.Cells for .NET](/cells/english/net/workbook-operations/save-excel-workbook-pdf-custom-fonts-aspose-cells-net/)
- [Embed Fonts in HTML – Export Excel Workbook to HTML with Aspose.Cells](/cells/english/net/exporting-excel-to-html-with-advanced-options/embed-fonts-in-html-export-excel-workbook-to-html-with-aspos/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}