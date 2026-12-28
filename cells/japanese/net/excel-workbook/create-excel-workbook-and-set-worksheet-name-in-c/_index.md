---
category: general
date: 2026-12-28
description: C#でExcelブックを作成し、カスタムメタデータを書き込みながらExcelシートに名前を付けます。ステップバイステップのガイドに従ってXLSBファイルを生成してください。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook
- set worksheet name
- name excel worksheet
- create worksheet with name
- write custom metadata
language: ja
lastmod: 2026-12-28
og_description: C#でExcelブックを作成し、カスタムメタデータを書き込みながらExcelワークシートに名前を付けます。このチュートリアルでは、完全な実行可能なソリューションを示します。
og_image_alt: Create excel workbook illustration showing a saved XLSB file with custom
  metadata
og_title: C#でExcelブックを作成し、ワークシート名を設定する完全ガイド
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Create excel workbook in C# and name excel worksheet while writing
    custom metadata. Follow this step‑by‑step guide to generate an XLSB file.
  headline: Create excel workbook and set worksheet name in C#
  type: TechArticle
- description: Create excel workbook in C# and name excel worksheet while writing
    custom metadata. Follow this step‑by‑step guide to generate an XLSB file.
  name: Create excel workbook and set worksheet name in C#
  steps:
  - name: Expected result
    text: '* A file named `output.xlsb` appears in the specified directory. * Opening
      the file in Excel shows a single sheet titled **DataSheet**. * In **File → Info
      → Properties → Advanced Properties → Custom**, you’ll find the two custom properties
      (`ReportId` = 12345, `GeneratedBy` = MyApp).'
  - name: Adding multiple worksheets with specific names
    text: 'If your report needs several sheets, repeat the `Add` method:'
  - name: Handling existing files
    text: Attempting to overwrite a file that is open in Excel throws an `IOException`.
      Wrap the `Save` call in a `try/catch` block and either close the file or choose
      a new name.
  - name: Setting worksheet‑level data
    text: 'To populate cells, use the `Cells` collection of a worksheet:'
  - name: Setting workbook‑level custom properties
    text: If you need metadata that applies to the whole workbook (as shown in Step
      3), keep using `workbook.CustomDocumentProperties`. There is no separate worksheet‑level
      custom‑property collection in Aspose.Cells.
  type: HowTo
tags:
- C#
- Aspose.Cells
- Excel automation
title: C#でExcelブックを作成し、ワークシート名を設定する
url: /ja/net/excel-workbook/create-excel-workbook-and-set-worksheet-name-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C# で Excel ワークブックを作成し、ワークシート名を設定する

プログラムで **Excel ワークブックを作成** したい場合、このガイドが手順をすべて示します。ワークシート名の設定、カスタム メタデータの追加、バイナリ XLSB ワークブックとしての保存方法を、簡潔なステップで学べます。

Excel ファイルの操作は、レポート作成、データエクスポート、または自動文書生成などで一般的な要件です。本チュートリアルでは、プロジェクトのセットアップから最終的な保存ファイルまでを網羅し、Microsoft Office がインストールされていない環境でも XLSB 形式を扱える Aspose.Cells ライブラリを使用します。

## 前提条件

開始する前に、以下が揃っていることを確認してください。

* .NET 6.0 SDK 以上（コードは .NET Framework 4.6+ でも動作します）。  
* Visual Studio 2022 や VS Code などの開発環境。  
* **Aspose.Cells for .NET** NuGet パッケージ（`Install-Package Aspose.Cells`）。  
* 出力先ディレクトリへの書き込み権限。

追加の設定は不要です。ライブラリには XLSB に必要なすべてのコーデックが同梱されています。

## 手順 1: Aspose.Cells で Excel ワークブックを作成する

最初の操作は **Workbook** オブジェクトをインスタンス化することです。このオブジェクトは Excel ファイル全体を表し、ワークシート コレクションへのアクセスを提供します。

```csharp
using System;
using Aspose.Cells;

namespace ExcelDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Create a new workbook instance
            Workbook workbook = new Workbook();

            // The workbook automatically contains one default worksheet at index 0
            Worksheet sheet = workbook.Worksheets[0];
```

このようにワークブックを作成すると、ファイルは **メモリ上** に保持され、ディスクに書き込む前にさらに変更を加えることができます。

## 手順 2: ワークシート名を設定する（set worksheet name）

ワークシート参照が取得できたら、**ワークシート名を設定** します。意味のある名前を付けることで、後でユーザーがファイルを開いたときの可読性が向上します。

```csharp
            // Step 2: Rename the default worksheet
            sheet.Name = "DataSheet";

            // Alternative: create a new worksheet with a specific name
            // Worksheet newSheet = workbook.Worksheets.Add("Summary");
```

`Name` プロパティは **Excel ワークシートに名前を付ける** 最も直接的な方法です。後で **名前付きワークシートを作成** したい場合は、コメントに示したように `Add(string)` オーバーロードを使用してください。

## 手順 3: カスタム メタデータを書き込む（write custom metadata）

Excel ワークブックは *カスタム ドキュメント プロパティ* と呼ばれる任意のキー‑バリュー ペアを格納できます。レポート ID、作成者情報、その他ビジネス コンテキストの追跡に便利です。

```csharp
            // Step 3: Add custom document properties to the workbook
            workbook.CustomDocumentProperties.Add("ReportId", 12345);
            workbook.CustomDocumentProperties.Add("GeneratedBy", "MyApp");
```

`CustomDocumentProperties` コレクションは辞書のように動作します。各エントリは XLSX/XLSB ファイル内部に永続化され、他のツールや後続のアプリケーション実行時に読み取ることができます。

## 手順 4: バイナリ XLSB 形式でワークブックを保存する

最後に、`Save` メソッドを使ってワークブックをディスクに永続化します。`SaveFormat.Xlsb` 列挙体は Aspose.Cells に対し、標準の XLSX よりもコンパクトなバイナリ XLSB ファイルを書き出すよう指示します。

```csharp
            // Step 4: Save the workbook as an XLSB file
            string outputPath = @"YOUR_DIRECTORY\output.xlsb";
            workbook.Save(outputPath, SaveFormat.Xlsb);

            Console.WriteLine($"Workbook saved successfully to {outputPath}");
        }
    }
}
```

プログラムを実行すると、コンソールに新規作成されたファイルの場所が表示されます。

### 期待される結果

* 指定ディレクトリに `output.xlsb` という名前のファイルが作成されます。  
* Excel でファイルを開くと、シート名 **DataSheet** の単一シートが表示されます。  
* **ファイル → 情報 → プロパティ → 詳細プロパティ → カスタム** に、2 つのカスタム プロパティ（`ReportId` = 12345、`GeneratedBy` = MyApp）が確認できます。

![Create excel workbook illustration](image.png){.align-center alt="カスタム メタデータを含む保存済み XLSB ファイルを示す Excel ワークブック作成イラスト"}

## よくあるバリエーションとエッジケース

### 特定の名前で複数シートを追加する

レポートに複数シートが必要な場合は、`Add` メソッドを繰り返します。

```csharp
Worksheet summary = workbook.Worksheets.Add("Summary");
Worksheet details = workbook.Worksheets.Add("Details");
```

### 既存ファイルの取り扱い

Excel で開かれているファイルを上書きしようとすると `IOException` がスローされます。`Save` 呼び出しを `try/catch` でラップし、ファイルを閉じるか別名を選択してください。

```csharp
try
{
    workbook.Save(outputPath, SaveFormat.Xlsb);
}
catch (IOException ex)
{
    Console.WriteLine("File is in use. Choose a different name or close the file.");
}
```

### ワークシートレベルのデータ設定

セルに値を入力するには、ワークシートの `Cells` コレクションを使用します。

```csharp
sheet.Cells["A1"].PutValue("Hello, world!");
sheet.Cells["B2"].PutValue(2024);
```

### ワークブックレベルのカスタム プロパティ設定

ステップ 3 で示したように、ワークブック全体に適用されるメタデータが必要な場合は `workbook.CustomDocumentProperties` を引き続き使用します。Aspose.Cells にはシート単位のカスタム プロパティ コレクションはありません。

## プロのコツ

* **パフォーマンスのコツ:** 大規模ワークブックを作成する際は、すべてのデータを入力し終えるまで自動計算を無効化します（`workbook.Settings.CalculateFormula = false`）。  
* **メモリのコツ:** 非常に大きな XLSB ファイルの場合は、`Workbook.CreateStream` などのストリーミング API を検討し、メモリへの全体ロードを回避します。  
* **互換性のコツ:** XLSB は Excel 2007 以降でサポートされています。古いバージョンを対象にする場合は `SaveFormat.Xlsx` に切り替えてください。

## 結論

これで、Aspose.Cells を使用した **Excel ワークブックの作成**、**ワークシート名の設定**、**カスタム メタデータの書き込み** 方法がマスターできました。示したソリューションはクリーンで再利用可能なパターンであり、マルチシート レポートやリッチなメタデータ、XLSX や CSV といった別形式への出力にも拡張可能です。

次に試してみると良いでしょう:

* **セルにデータを入力** (`sheet.Cells["A1"].PutValue("Hello")`);
* **スタイルを適用** (`Style style = workbook.CreateStyle(); style.Font.Color = System.Drawing.Color.Blue;`);
* **PDF にエクスポート** (`workbook.Save("report.pdf", SaveFormat.Pdf)`).

これらのトピックは本稿で扱った概念を直接応用でき、.NET アプリケーション向けの堅牢な自動 Excel ソリューション構築に役立ちます。コーディングを楽しんでください！

## 次に学ぶべきこと

以下のチュートリアルは、本ガイドで示した手法を踏まえてさらに深く学べる関連トピックです。各リソースには完全なコード例とステップバイステップの解説が含まれており、API の追加機能習得や代替実装アプローチの探索に役立ちます。

- [Excel ワークブックの作成 – カスタム プロパティを追加し XLSB として保存](/cells/english/net/document-properties/create-excel-workbook-add-custom-properties-and-save-as-xlsb/)
- [Excel ワークブックを作成しデータを書き込む C# 完全ステップバイステップ ガイド](/cells/english/net/excel-workbook/create-excel-workbook-and-write-data-in-c-full-step-by-step/)
- [C# で Excel ワークブックを作成し、シートに日付を追加する](/cells/english/net/excel-workbook/create-excel-workbook-and-add-date-to-worksheet-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}