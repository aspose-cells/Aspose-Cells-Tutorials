---
category: general
date: 2026-12-20
description: Crie várias planilhas no Excel usando C# com uma planilha mestre, nomes
  amigáveis a duplicatas e salve a pasta de trabalho XLSX programaticamente.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create multiple sheets in Excel using C#
- create master sheet
- save workbook xlsx
- allow duplicate sheet names
- generate excel sheets programmatically
language: pt
lastmod: 2026-12-20
og_description: Crie várias planilhas no Excel usando C#. Aprenda a criar uma planilha
  mestre, permitir nomes de planilhas duplicados e salvar a pasta de trabalho XLSX
  programaticamente.
og_image_alt: Diagram illustrating how to create multiple sheets in an Excel workbook
  with a master sheet
og_title: Create multiple sheets in Excel with C# – step‑by‑step guide
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create multiple sheets in Excel using C# with a master sheet, duplicate‑friendly
    names, and save the workbook XLSX programmatically.
  headline: How to create multiple sheets in Excel using C# and Smart Markers
  type: TechArticle
- description: Create multiple sheets in Excel using C# with a master sheet, duplicate‑friendly
    names, and save the workbook XLSX programmatically.
  name: How to create multiple sheets in Excel using C# and Smart Markers
  steps:
  - name: Prerequisites
    text: '* .NET 6.0 or later installed. * A valid Aspose.Cells for .NET license
      (the free trial works for development). * Basic familiarity with C# and Excel
      concepts.'
  - name: Set up the project and add Aspose.Cells
    text: '1. Create a new console project:'
  - name: Create a master sheet that contains the Smart Marker
    text: The master sheet holds a Smart Marker expression that references the data
      source. When the engine processes the workbook, it creates a new detail sheet
      for each record in the source collection.
  - name: Prepare the data source
    text: Smart Markers read from any object that implements `IEnumerable`. Here we
      use a simple list of anonymous objects.
  - name: Allow duplicate sheet names with SmartMarkerOptions
    text: By default the engine creates unique sheet names (`OrderDetail1`, `OrderDetail2`,
      …). To reuse the same name for every generated sheet you must enable the `IsSameNameAllowed`
      flag and optionally set a base name with `DetailSheetNewName`.
  - name: Process the Smart Marker and generate the sheets
    text: Instead of the non‑existent `CalculateFormula` method, the correct approach
      uses `WorkbookDesigner`.
  - name: Save the workbook XLSX file
    text: '```csharp // 6: Save the workbook as an XLSX file string outputPath = "./DuplicatedSheets.xlsx";
      workbook.Save(outputPath, SaveFormat.Xlsx); System.Console.WriteLine($"Workbook
      saved to {outputPath}"); } } ```'
  type: HowTo
tags:
- C#
- Aspose.Cells
- Excel automation
title: Como criar várias planilhas no Excel usando C# e Smart Markers
url: /pt/net/excel-worksheet-csharp-tutorials/how-to-create-multiple-sheets-in-excel-using-c-and-smart-mar/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como criar várias planilhas no Excel usando C# e Smart Markers

Se você precisa **criar várias planilhas no Excel usando C#**, este guia mostra como fazer isso com uma planilha mestre, nomes de planilhas que permitem duplicatas e uma etapa final de **salvar a pasta de trabalho XLSX**. Você verá um exemplo completo e executável que usa a API Aspose.Cells .NET, explica por que cada configuração é importante e cobre casos de borda comuns.

Ao final deste tutorial, você será capaz de gerar planilhas Excel programaticamente, controlar a nomeação das planilhas e produzir um arquivo XLSX limpo pronto para processamento posterior.

## O que você aprenderá

* Como **criar uma planilha mestre** que dirige a geração de planilhas de detalhe.  
* Como configurar **SmartMarkerOptions** para que nomes de planilhas duplicados sejam permitidos.  
* Como **salvar o arquivo XLSX da pasta de trabalho** no disco com uma única chamada de método.  
* Dicas para lidar com grandes volumes de dados e evitar colisões de nomes ao **permitir nomes de planilha duplicados**.  

### Pré-requisitos

* .NET 6.0 ou superior instalado.  
* Uma licença válida do Aspose.Cells para .NET (a versão de avaliação gratuita funciona para desenvolvimento).  
* Familiaridade básica com C# e conceitos de Excel.  

> **Nota:** Todos os trechos de código compilam como‑estão; nenhum pacote NuGet adicional é necessário além do `Aspose.Cells`.

![Diagram showing create multiple sheets workflow](/images/create-multiple-sheets-workflow.png){.align-center alt="Diagrama ilustrando como criar várias planilhas em uma pasta de trabalho Excel com uma planilha mestre"}

## Criar várias planilhas no Excel usando C#

As seções a seguir percorrem cada passo necessário para construir a pasta de trabalho.

### Etapa 1: Configurar o projeto e adicionar Aspose.Cells

1. Crie um novo projeto de console:

   ```bash
   dotnet new console -n ExcelSmartMarkerDemo
   cd ExcelSmartMarkerDemo
   ```

2. Adicione o pacote Aspose.Cells:

   ```bash
   dotnet add package Aspose.Cells
   ```

3. Abra `Program.cs`. Todo o código subsequente ficará neste arquivo.

### Etapa 2: Criar uma planilha mestre que contém o Smart Marker

A planilha mestre contém uma expressão Smart Marker que referencia a fonte de dados. Quando o mecanismo processa a pasta de trabalho, ele cria uma nova planilha de detalhe para cada registro na coleção de origem.

```csharp
using Aspose.Cells;
using Aspose.Cells.SmartMarkers;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        // 2.1: Create a new workbook and get the first worksheet (master sheet)
        Workbook workbook = new Workbook();
        Worksheet masterSheet = workbook.Worksheets[0];
        masterSheet.Name = "Master";

        // 2.2: Insert a Smart Marker that will generate detail sheets for each order
        // The marker uses the syntax &=SmartMarker:Orders to repeat the block for each item.
        masterSheet.Cells["A1"].PutValue("&=SmartMarker:Orders");
        masterSheet.Cells["A2"].PutValue("Order ID:");
        masterSheet.Cells["B2"].PutValue("&=Orders.OrderID");
        masterSheet.Cells["A3"].PutValue("Customer:");
        masterSheet.Cells["B3"].PutValue("&=Orders.CustomerName");
        masterSheet.Cells["A4"].PutValue("Total:");
        masterSheet.Cells["B4"].PutValue("&=Orders.Total");
```

**Por que isso funciona:**  
`Workbook` cria um arquivo Excel em memória. Renomear a primeira planilha para **Master** torna a intenção explícita. A string Smart Marker `&=SmartMarker:Orders` indica ao Aspose.Cells para iterar sobre uma coleção chamada `Orders` e gerar uma planilha separada para cada elemento.

### Etapa 3: Preparar a fonte de dados

Smart Markers leem de qualquer objeto que implemente `IEnumerable`. Aqui usamos uma lista simples de objetos anônimos.

```csharp
        // 3: Build a sample data source
        var orders = new List<object>
        {
            new { OrderID = 1001, CustomerName = "Alice",   Total = 250.75 },
            new { OrderID = 1002, CustomerName = "Bob",     Total = 120.00 },
            new { OrderID = 1003, CustomerName = "Charlie", Total = 560.40 }
        };
```

**Por que isso funciona:**  
Aspose.Cells inspeciona as propriedades públicas de cada objeto. Os nomes das propriedades (`OrderID`, `CustomerName`, `Total`) correspondem aos marcadores definidos na planilha mestre, permitindo que o mecanismo os substitua automaticamente.

### Etapa 4: Permitir nomes de planilha duplicados com SmartMarkerOptions

Por padrão, o mecanismo cria nomes de planilha únicos (`OrderDetail1`, `OrderDetail2`, …). Para reutilizar o mesmo nome em todas as planilhas geradas, você deve habilitar a flag `IsSameNameAllowed` e, opcionalmente, definir um nome base com `DetailSheetNewName`.

```csharp
        // 4: Configure SmartMarkerOptions to allow duplicate detail sheet names
        SmartMarkerOptions options = new SmartMarkerOptions
        {
            // Allow the same name for every generated sheet
            IsSameNameAllowed = true,
            // Base name for each detail sheet (all will be "OrderDetail")
            DetailSheetNewName = "OrderDetail"
        };
```

**Por que isso funciona:**  
`IsSameNameAllowed = true` indica ao mecanismo que não renomeie automaticamente planilhas duplicadas. `DetailSheetNewName` define o nome exato que será reutilizado.

### Etapa 5: Processar o Smart Marker e gerar as planilhas

Em vez do método inexistente `CalculateFormula`, a abordagem correta usa `WorkbookDesigner`.

```csharp
        // 5: Process the Smart Marker using the configured options and data source
        WorkbookDesigner designer = new WorkbookDesigner(workbook);
        designer.SetDataSource(new { Orders = orders });
        designer.Process(options);
```

**Por que isso funciona:**  
`WorkbookDesigner` é o ponto de entrada para o processamento de Smart Markers. `SetDataSource` fornece o contexto de dados (`Orders`). `Process(options)` avalia todos os marcadores, respeita as `options` que definimos e cria as planilhas **OrderDetail** com nomes duplicados.

### Etapa 6: Salvar o arquivo XLSX da pasta de trabalho

```csharp
        // 6: Save the workbook as an XLSX file
        string outputPath = "./DuplicatedSheets.xlsx";
        workbook.Save(outputPath, SaveFormat.Xlsx);
        System.Console.WriteLine($"Workbook saved to {outputPath}");
    }
}
```

**Por que isso funciona:**  
A sobrecarga `Save` que recebe um caminho de arquivo e `SaveFormat.Xlsx` grava um pacote XLSX compatível com padrões. O arquivo pode ser aberto no Excel, Google Sheets ou qualquer biblioteca que suporte o formato OpenXML.

#### Resultado esperado

Executar `dotnet run` cria `DuplicatedSheets.xlsx` contendo:

* Uma planilha chamada **Master** com o modelo original do Smart Marker.  
* Três planilhas todas nomeadas **OrderDetail**, cada uma preenchida com os dados de um pedido.

Abra o arquivo no Excel para verificar que cada planilha **OrderDetail** exibe o `Order ID`, `Customer` e `Total` corretos.

## Armadilhas comuns e boas práticas

| Problema | Por que acontece | Como evitar |
|----------|------------------|--------------|
| Nomes de planilha duplicados sobrescrevem uns aos outros | O próprio Excel não permite duas planilhas com o mesmo nome em uma única pasta de trabalho. | Use `IsSameNameAllowed = true` somente quando pretender substituir a planilha anterior (por exemplo, ao gerar a pasta de trabalho, processá‑la em outro lugar e descartar a versão antiga). Se precisar que todas as planilhas permaneçam, deixe o Aspose gerar nomes únicos ou adicione um índice manualmente. |
| Grandes volumes de dados causam pressão de memória | O motor de Smart Marker carrega toda a pasta de trabalho na memória antes de processar. | Processar os dados em lotes, ou aumentar o limite de memória do processo. Considere usar `WorkbookDesigner` com opções de streaming para arquivos muito grandes. |
| Marcadores Smart Marker escritos incorretamente | O motor não consegue corresponder um marcador a uma propriedade, deixando a célula vazia. | Verifique se os nomes dos marcadores correspondem exatamente às propriedades. |

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que expandem as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [Master Excel Sheet Manipulation: Copy & Move Sheets Using Aspose.Cells .NET](/cells/english/net/worksheet-management/excel-manipulation-aspose-cells-dotnet/)
- [Create duplicated detail sheets in Excel using C#](/cells/english/net/excel-copy-worksheet/create-duplicated-detail-sheets-in-excel-using-c/)
- [Create Excel workbook programmatically using Smart Markers](/cells/english/net/smart-markers-dynamic-data/create-excel-workbook-programmatically-using-smart-markers/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}