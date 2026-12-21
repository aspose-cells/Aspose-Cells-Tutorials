---
category: general
date: 2026-12-20
description: PythonでExcelブックを作成し、日付を挿入し、セルをmm/dd/yyyy形式でフォーマットし、日付に基づいてセルに色を付け、XLSXとしてブックを保存する方法を学びましょう。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook python
- color cells based on date
- save workbook as xlsx
- insert dates into excel cells
- format cells with mm/dd/yyyy
language: ja
lastmod: 2026-12-20
og_description: Create Excel workbook Python, insert dates, apply mm/dd/yyyy format,
  color cells based on date and save as XLSX – complete step‑by‑step guide.
og_image_alt: Screenshot of an Excel sheet where rows are colored pink for dates that
  fall on yesterday
og_title: PythonでExcelワークブックを作成 – 日付を追加、書式設定、セルの色付け
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Learn how to create Excel workbook Python, insert dates, format cells
    with mm/dd/yyyy, color cells based on date, and save workbook as XLSX.
  headline: How to create Excel workbook in Python and format dates
  type: TechArticle
- description: Learn how to create Excel workbook Python, insert dates, format cells
    with mm/dd/yyyy, color cells based on date, and save workbook as XLSX.
  name: How to create Excel workbook in Python and format dates
  steps:
  - name: Open `TimePeriodExample.xlsx` in Microsoft Excel or LibreOffice Calc.
    text: Open `TimePeriodExample.xlsx` in Microsoft Excel or LibreOffice Calc.
  - name: Check that cells `I19` and `K20` display dates in the `mm/dd/yyyy` format.
    text: Check that cells `I19` and `K20` display dates in the `mm/dd/yyyy` format.
  - name: If one of the dates equals yesterday’s date, the cell background should
      be pink.
    text: If one of the dates equals yesterday’s date, the cell background should
      be pink.
  - name: The label “Yesterday” appears in cell `I20`.
    text: The label “Yesterday” appears in cell `I20`.
  type: HowTo
tags:
- Python
- Excel automation
- Aspose.Cells
- Date formatting
title: How to create Excel workbook in Python and format dates
url: /ja/python/formatting/how-to-create-excel-workbook-in-python-and-format-dates/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# PythonでExcelブックを作成し、日付をフォーマットする方法

**PythonでExcelブックを作成**し、日付に基づくビジュアルキューを適用したい場合、このガイドでは正確な手順を示します。Excelセルに日付を挿入し、`mm/dd/yyyy` 形式でセルをフォーマットし、日付に応じてセルの色を付け、最後に **XLSXとしてブックを保存** する方法が分かります。

スプレッドシートでの日付操作は、レポートやダッシュボード、データ検証でよく求められる要件です。このチュートリアルを終える頃には、昨日の日付がピンクでハイライトされたブックを生成する、すぐに実行できるスクリプトが手に入ります。

## 前提条件

開始する前に、以下がインストールされていることを確認してください。

* Python 3.8+ がインストール済み  
* `aspose-cells` Python パッケージ（サンプルで使用している商用ライブラリ）  
* Python の関数やオブジェクト指向コードに関する基本的な知識  

pip で Aspose.Cells パッケージをインストールできます:

```bash
pip install aspose-cells
```

> **注:** Aspose.Cells には、ライセンスなしでもテスト目的で使用できる無料評価モードがあります。

## 手順 1: プロジェクト構成を作成

チュートリアル用に新しいフォルダー（例: `excel_date_demo`）を作成します。そのフォルダー内に `main.py` という名前のファイルを追加します。スクリプトを分離しておくことで、実行や再利用が容易になります。

```text
excel_date_demo/
├── main.py
└── README.md   # optional documentation
```

## 手順 2: PythonでExcelブックを作成

最初の実装ステップは、Aspose.Cells を使って **PythonでExcelブックを作成** することです。`Workbook` オブジェクトはファイル全体を表し、最初のワークシートはデータ入力の準備ができています。

```python
# main.py
from aspose.cells import Workbook, FormatConditionType, BackgroundType, TimePeriodType, SaveFormat
from aspose.pydrawing import Color
from datetime import datetime

# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.worksheets[0]
```

この方法でブックを作成すると、Excel を起動せずにシート・セル・書式設定をフルコントロールできます。

## 手順 3: Excelセルに日付を挿入

次に、**Excelセルに日付を挿入** します。サンプルでは 2008 年 7 月 30 日と 2008 年 8 月 3 日をそれぞれ `I19` と `K20` に書き込みます。辞書に任意の日付を追加すれば拡張可能です。

```python
# Insert sample dates and apply a standard date number format (mm/dd/yyyy)
sample_dates = {
    "I19": datetime(2008, 7, 30),
    "K20": datetime(2008, 8, 3)
}

for address, date_value in sample_dates.items():
    cell = worksheet.cells[address]
    cell.put_value(date_value)          # place the datetime object
    style = cell.get_style()
    style.number = 30                    # 30 = "mm/dd/yyyy"
    cell.set_style(style)                # apply the mm/dd/yyyy format
```

`style.number = 30` 行は **mm/dd/yyyy 形式でセルをフォーマット** する要件を実装しており、Excel が希望通りに日付を表示します。

## 手順 4: 日付に基づく条件付き書式でセルの色を設定

ここで **日付に基づくセルの色付け** 要件に取り組みます。Aspose.Cells は `TIME_PERIOD` などの条件付き書式タイプをサポートしています。今回は「昨日」に該当する日付のセルをピンクでハイライトします。

```python
# Add a Time‑Period conditional format (Yesterday) to the range I19:K20
cond_range = worksheet.conditional_formattings.add_range("I19:K20")
cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
condition = cond_range[cond_index]

# Define the visual style applied when the condition matches
condition.style.background_color = Color.pink
condition.style.pattern = BackgroundType.SOLID
condition.time_period = TimePeriodType.YESTERDAY
```

`condition.time_period = TimePeriodType.YESTERDAY` 行は、指定範囲内の各セルを評価し、日付が昨日と一致した場合にピンクの背景を適用するよう Excel に指示します。

### 明確さのためのオプションラベル

ラベルを追加すると、セルが色付けされた理由が読者に伝わりやすくなります。

```python
# Optional: add a label indicating the condition
worksheet.cells["I20"].put_value("Yesterday")
```

## 手順 5: 列幅を自動調整して書式設定されたセルを完全に表示

列幅が狭すぎるとセル内容が切り捨てられることがあります。自動調整を行うことで、日付とピンクの背景がすべて見えるようになります。

```python
# Auto‑fit column L (index 12) to show the formatted cells
worksheet.auto_fit_column(12)
```

## 手順 6: XLSXとしてブックを保存

最後に **XLSXとしてブックを保存** します。書き込み権限のあるディレクトリを選択してください。スクリプトは保存完了後にフルパスを出力します。

```python
# Save the workbook
output_path = "TimePeriodExample.xlsx"   # adjust path as needed
workbook.save(output_path, SaveFormat.XLSX)

print(f"Workbook saved to: {output_path}")
```

`main.py` を実行すると、同じフォルダーに `TimePeriodExample.xlsx` が作成されます。Excel でファイルを開くと、2 つの日付が `mm/dd/yyyy` 形式で表示され、いずれかが昨日であればセルの背景がピンクになります。

## 手順 7: 結果を検証

すべてが正しく動作したか確認するには:

1. Microsoft Excel または LibreOffice Calc で `TimePeriodExample.xlsx` を開く。  
2. セル `I19` と `K20` が `mm/dd/yyyy` 形式で日付を表示していることを確認。  
3. いずれかの日付が昨日であれば、セルの背景がピンクになっていることを確認。  
4. ラベル「Yesterday」がセル `I20` に表示されていることを確認。

色が表示されない場合は、条件付き書式の範囲 (`I19:K20`) が対象セルをカバーしているか、`TimePeriodType.YESTERDAY` 定数が正しく設定されているかを確認してください。

## よくあるバリエーションとエッジケース

| 状況 | 調整方法 |
|-----------|------------|
| **異なる日付範囲** | `add_range("I19:K20")` の範囲文字列をデータに合わせて変更 |
| **他の期間** | `TimePeriodType.YESTERDAY` を `TODAY`, `LAST_WEEK`, `NEXT_MONTH` などに置き換え |
| **複数の色** | 同じ `cond_range` に別の `background_color` を持つ条件を追加 |
| **大規模データセット** | 行をプログラムでループし、列全体（例: `"A2:A1000"`）に条件付き書式を適用 |
| **Aspose ライセンスなし** | 評価モードは動作しますが、保存ファイルに透かしが入ります。本番利用にはライセンスを取得してください |

## プロのコツ: 書式ロジックを再利用

多くのワークシートで同じ **日付に基づくセルの色付け** ルールを適用したい場合は、ロジックを関数にまとめておくと便利です:

```python
def apply_yesterday_highlight(worksheet, address_range):
    cond_range = worksheet.conditional_formattings.add_range(address_range)
    cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
    condition = cond_range[cond_index]
    condition.style.background_color = Color.pink
    condition.style.pattern = BackgroundType.SOLID
    condition.time_period = TimePeriodType.YESTERDAY
```

必要な場所で `apply_yesterday_highlight(worksheet, "I19:K20")` を呼び出してください。

## 結論

これで **PythonでExcelブックを作成**、**Excelセルに日付を挿入**、**mm/dd/yyyy 形式でセルをフォーマット**、**日付に基づくセルの色付け**、そして **XLSXとしてブックを保存** する方法が分かりました。Aspose.Cells を使えば、外部の Excel インストールが不要で、レポートや自動化に適したプロフェッショナルなファイルを生成できます。

次に取り組むべき関連トピック:

* 条件付き書式に反応するチャートの追加  
* `SaveFormat.PDF` を使ったブックの PDF へのエクスポート  
* 基本的なスタイリング向けに `openpyxl` などのオープンソース代替を使用  

さまざまな日付範囲、色、条件付きルールを試して、あなたのユースケースに最適な形にカスタマイズしてください。ハッピーコーディング！

## 次に学ぶべきこと

以下のチュートリアルは、本ガイドで示したテクニックを基にした、密接に関連するトピックをカバーしています。各リソースには、完全な動作コード例とステップバイステップの解説が含まれており、API の追加機能を習得したり、独自プロジェクトで代替実装アプローチを探求したりするのに役立ちます。

- [Create Excel Workbook Python with Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-with-aspose-cells/)
- [Create Excel Workbook Python – Step‑by‑Step Guide with Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-step-by-step-guide-with-aspose/)
- [Create Excel Workbook Python – Full Guide with Aspose.Cells](/cells/english/python/formatting/create-excel-workbook-python-full-guide-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}