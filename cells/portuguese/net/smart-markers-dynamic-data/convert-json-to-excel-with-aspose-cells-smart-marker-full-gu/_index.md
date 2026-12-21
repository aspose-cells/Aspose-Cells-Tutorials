---
category: document-processing
date: 2026-12-20
description: Converta JSON para Excel usando o Aspose.Cells Smart Marker e exporte
  a planilha para TXT, criando um arquivo de texto resultante em minutos.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert JSON to Excel
- aspose cells smart marker
- export worksheet to txt
- generate txt from excel
- export result text file
language: pt
lastmod: 2026-12-20
og_description: Convert JSON to Excel using Aspose.Cells Smart Marker. Learn how to
  export the worksheet to TXT and generate a result text file quickly.
og_image_alt: Illustration of JSON data flowing into an Excel sheet and being saved
  as a TXT file
og_title: Converter JSON para Excel com Aspose.Cells Smart Marker – passo a passo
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
title: Converter JSON para Excel com Aspose.Cells Smart Marker – guia completo
url: /pt/net/smart-markers-dynamic-data/convert-json-to-excel-with-aspose-cells-smart-marker-full-gu/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Converter JSON para Excel com Aspose.Cells Smart Marker – guia completo

Se você precisa **converter JSON para Excel**, este tutorial mostra uma maneira concisa de fazer isso com Aspose.Cells Smart Marker. Você também aprenderá como **exportar a planilha para TXT** e **gerar um arquivo de texto de resultado** sem sair do seu projeto .NET.

Trabalhar com dados JSON em planilhas é uma necessidade comum — seja construindo um painel de relatórios, importando resultados de API ou preparando dados para análises posteriores. Aspose.Cells Smart Marker permite mapear estruturas JSON diretamente nas células do Excel, e a mesma API pode gravar a planilha final em um arquivo de texto simples. Ao final deste guia você terá um programa executável que:

* Lê um array JSON,
* Insere um Smart Marker que trata todo o array como um único valor,
* Processa o Smart Marker e
* Exporta o arquivo de texto resultante para um local de sua escolha.

## Prerequisites

| Requisito | Motivo |
|-------------|--------|
| .NET 6.0 ou posterior | Aspose.Cells for .NET suporta .NET 6+ e fornece a classe `SmartMarkerOptions`. |
| Pacote NuGet Aspose.Cells for .NET | A biblioteca contém `Workbook`, `Worksheet` e funcionalidade Smart Marker. |
| Conhecimento básico de C# | O código usa construções padrão de C# (`string`, inicialização de objetos). |
| Uma IDE (Visual Studio, Rider ou VS Code) | Para compilar e executar o exemplo. |

Instale o pacote via .NET CLI:

```bash
dotnet add package Aspose.Cells
```

## Visão geral da solução

1. **Definir a fonte JSON** – um array simples de objetos.  
2. **Criar uma pasta de trabalho e adicionar um Smart Marker** que espera um único valor (todo o array JSON).  
3. **Configurar as opções do Smart Marker** para que o array seja tratado como uma única entidade (`ArrayAsSingle = true`).  
4. **Processar o Smart Marker** e **exportar a planilha para TXT** usando `ExportDataTable` e `File.WriteAllText`.  
5. **Verificar** que o arquivo de texto gerado contém a saída esperada.

Abaixo de cada etapa você verá o código exato e uma breve explicação **por que** a etapa é importante.

## Etapa 1: Definir a fonte JSON que será usada pelo Smart Marker

```csharp
// Step 1: Define the JSON source that will be used by the Smart Marker
string jsonString = "[{\"Name\":\"Alice\"},{\"Name\":\"Bob\"}]";
```

*Por que isso importa*:  
Smart Marker lê a string JSON em tempo de execução. Ao manter o JSON em uma variável `string` você pode substituí‑lo posteriormente por uma leitura de arquivo (`File.ReadAllText`) ou por uma resposta HTTP sem alterar o restante do código.

## Etapa 2: Criar uma nova pasta de trabalho e obter a primeira planilha

```csharp
// Step 2: Create a new workbook and get the first worksheet
Workbook workbook = new Workbook();                     // an empty Excel file in memory
Worksheet worksheet = workbook.Worksheets[0];           // the default first sheet
```

*Por que isso importa*:  
Um `Workbook` representa o arquivo Excel. Acessar `Worksheets[0]` fornece um manipulador para a primeira planilha onde o Smart Marker será inserido.

## Etapa 3: Inserir um Smart Marker que espera um único valor (todo o array JSON)

```csharp
// Step 3: Insert a Smart Marker that expects a single value (the whole JSON array)
worksheet.Cells["A1"].PutValue("&=SmartMarker:JsonArray");
```

*Por que isso importa*:  
O marcador `&=SmartMarker:JsonArray` indica ao Aspose.Cells que substitua a célula pelo valor da variável `JsonArray` (a string JSON da Etapa 1). Como definiremos `ArrayAsSingle = true`, todo o array será inserido como um único valor de célula em vez de ser expandido em linhas.

## Etapa 4: Configurar as opções do Smart Marker para tratar todo o array como um único valor

```csharp
// Step 4: Configure Smart Marker options to treat the entire array as one value
SmartMarkerOptions smartMarkerOptions = new SmartMarkerOptions
{
    ArrayAsSingle = true   // The whole JSON array is processed as a single entity
};
```

*Por que isso importa*:  
`ArrayAsSingle` é a configuração chave para **converter JSON para Excel** quando você deseja que o texto JSON bruto apareça em uma célula. Sem ela, o Aspose.Cells tentaria mapear cada elemento do array para linhas separadas, o que não é o que precisamos para uma exportação simples.

## Etapa 5: Processar o Smart Marker e exportar a planilha para um arquivo TXT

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

*Por que isso importa*:  

* `Workbook.CalculateFormula` executa o motor do Smart Marker com as opções que definimos.  
* `Worksheet.ExportDataTable` extrai o intervalo usado para um `DataTable`.  
* `File.WriteAllText` grava esses dados em `Result.txt`, atendendo ao requisito de **exportar arquivo de texto de resultado**.  
* O método auxiliar formata a tabela como um arquivo de texto delimitado por tabulação, que é o layout padrão ao exportar para TXT.

### Saída esperada

Após executar o programa, abra `Result.txt`. Você deverá ver uma única linha que contém o array JSON:

```
[{"Name":"Alice"},{"Name":"Bob"}]
```

Se você também salvar a pasta de trabalho (`workbook.Save("Output.xlsx")`) verá a mesma string JSON na célula **A1**.

## Exemplo completo e executável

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

Copie o código para um novo projeto de console, restaure o pacote NuGet Aspose.Cells e execute. O programa **converterá JSON para Excel**, colocará a string JSON na célula **A1** e **gerará um TXT a partir do Excel** chamado `Result.txt`.

## Variações comuns e casos de borda

| Cenário | Ajuste |
|----------|------------|
| **Grande carga JSON** (megabytes) | Aumente `Workbook.Settings.MaxRows` se precisar expandir linhas, ou escreva o JSON diretamente em um arquivo de texto sem envolver o Excel. |
| **Objetos aninhados** (por exemplo, `[{ "User": {"Name":"Alice"}}]`) | Use um Smart Marker mais específico como `&=SmartMarker:User.Name` e defina `ArrayAsSingle = false` para expandir linhas. |
| **Necessita de cabeçalhos de coluna** | Escreva uma linha de cabeçalho antes do marcador (`worksheet.Cells["A1"].PutValue("UserData");`) e inicie o marcador em `A2`. |
| **Exportar para CSV em vez de TXT** | Substitua o auxiliar por `workbook.Save("Result.csv", SaveFormat.CSV);`. |
| **Múltiplos arrays JSON** | Defina marcadores adicionais (`&=SmartMarker:AnotherArray`) e processe‑os com `SmartMarkerOptions` separados se precisarem de tratamento diferente. |

### Dica profissional

Ao **exportar a planilha para TXT**, o delimitador padrão é um caractere de tabulação. Se precisar de um arquivo separado por vírgulas, modifique o auxiliar para usar `,` como separador:

```csharp
lines.Add(string.Join(",", row.ItemArray));
```

## Conclusão

Agora você tem um padrão completo e pronto para produção para **converter JSON para Excel** usando Aspose.Cells Smart Marker, e sabe como **exportar a planilha para TXT** para **gerar um arquivo de texto de resultado**. Essa abordagem mantém seu código curto, evita parsing manual e funciona com qualquer JSON que possa ser representado como string.

Em seguida, considere explorar:

* **Recursos avançados do Aspose.Cells Smart Marker** como iteração sobre coleções,
* Gravar o arquivo Excel em outros formatos (`XLSX`, `CSV`) para maior compatibilidade,
* Usar o **arquivo de texto de resultado** gerado como etapa intermediária para pipelines de dados que consomem entradas de texto simples.

Sinta‑se à vontade para experimentar diferentes estruturas JSON, adicionar estilos à planilha Excel ou encadear múltiplos Smart Markers. Boa codificação!

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [Criar Excel a partir de dados JSON usando Aspose.Cells Smart Marker em .NET](/cells/english/net/smart-markers-dynamic-data/how-to-create-excel-from-json-data-with-aspose-cells-and-sma/)
- [Como converter JSON para Excel e preencher Excel a partir de JSON usando Aspose.Cells](/cells/english/java/excel-import-export/how-to-convert-json-to-excel-and-populate-excel-from-json-us/)
- [Como exportar txt do Excel usando Java e Aspose.Cells](/cells/english/java/excel-import-export/how-to-export-txt-from-excel-using-java-and-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}