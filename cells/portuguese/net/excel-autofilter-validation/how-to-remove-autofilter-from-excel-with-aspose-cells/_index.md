---
category: general
date: 2026-12-28
description: remover autofiltro do Excel usando C# e Aspose.Cells. Aprenda como excluir
  o autofiltro, desativar o autofiltro e excluir o filtro de tabela do Excel em alguns
  passos simples.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- remove autofilter from excel
- how to delete autofilter
- turn off autofilter
- delete excel table filter
language: pt
lastmod: 2026-12-28
og_description: remova o autofiltro do Excel instantaneamente. siga este guia para
  excluir o autofiltro, desativar o autofiltro e limpar tabelas do Excel usando o
  Aspose.Cells.
og_image_alt: Screenshot showing Excel worksheet after remove autofilter from excel
og_title: Remova o autofiltro do Excel com Aspose.Cells – guia rápido em C#
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: remove autofilter from excel using C# and Aspose.Cells. Learn how to
    delete autofilter, turn off autofilter, and delete excel table filter in a few
    simple steps.
  headline: How to remove autofilter from Excel with Aspose.Cells
  type: TechArticle
tags:
- Aspose.Cells
- C#
- Excel automation
title: Como remover o autofiltro do Excel com Aspose.Cells
url: /pt/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-with-aspose-cells/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como remover o autofilter do Excel com Aspose.Cells

Se você precisa **remover o autofilter do Excel**, este guia mostra uma solução completa, pronta‑para‑executar. Seja limpando um relatório, preparando dados para importação, ou apenas querendo uma planilha organizada, você aprenderá como excluir o autofilter, desativar o autofilter e excluir o filtro de tabela do Excel usando a API Aspose.Cells.

O tutorial cobre tudo o que você precisa: pacotes NuGet necessários, um passo‑a‑passo do código, e dicas para lidar com casos extremos, como várias tabelas na mesma planilha. Ao final, você terá um método C# reutilizável que remove a interface do AutoFilter enquanto preserva os dados subjacentes da tabela.

## Remover autofilter do Excel – visão geral

Esta seção resume brevemente o problema e a solução de alto nível. Você carregará a pasta de trabalho, localizará a tabela alvo, limpará seu AutoFilter e salvará o arquivo de volta ao disco. O mesmo padrão pode ser aplicado a qualquer pasta de trabalho que contenha um filtro a nível de tabela.

## Pré-requisitos

* .NET 6.0 ou posterior (o código também funciona com .NET Core 3.1 e .NET Framework 4.7+)
* Visual Studio 2022 ou qualquer IDE C# de sua preferência
* Uma licença Aspose.Cells (a avaliação gratuita funciona para testes)
* Uma pasta de trabalho que já contém um AutoFilter (o arquivo de exemplo `TableWithAutoFilter.xlsx` é usado no exemplo)

## Instalar Aspose.Cells

Adicione o pacote Aspose.Cells ao seu projeto:

```bash
dotnet add package Aspose.Cells
```

Ou use a interface do NuGet Package Manager no Visual Studio. O pacote fornece as classes `Workbook`, `Worksheet` e `Table` necessárias para manipular arquivos Excel.

## Etapa 1: Carregar a pasta de trabalho que contém a tabela com um AutoFilter

```csharp
using Aspose.Cells;

// Provide the full path to the source workbook
string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";

Workbook workbook = new Workbook(sourcePath);
```

*Por que esta etapa importa*: Carregar a pasta de trabalho cria uma representação em memória do arquivo Excel, permitindo inspecionar e modificar seu conteúdo sem abrir o Excel.

## Etapa 2: Acessar a planilha que contém a tabela

```csharp
// Index 0 refers to the first worksheet; adjust if your table is elsewhere
Worksheet worksheet = workbook.Worksheets[0];
```

Se você tem várias planilhas, pode localizar a correta pelo nome:

```csharp
Worksheet worksheet = workbook.Worksheets["DataSheet"];
```

## Etapa 3: Recuperar a tabela (ListObject) que você deseja limpar

```csharp
// The first ListObject on the sheet is accessed with index 0
Table table = worksheet.ListObjects[0];
```

*Dica*: Quando uma planilha contém várias tabelas, itere através de `worksheet.ListObjects` e escolha a que tem `DisplayName` correspondente ao seu alvo.

## Etapa 4: Remover o AutoFilter mantendo a tabela intacta

```csharp
// Clear any filter criteria applied to the table
if (table.AutoFilter != null)
{
    // Remove all filter columns – this effectively turns off the AutoFilter UI
    table.AutoFilter.FilterColumns.Clear();
}
```

O código acima **desativa o autofilter** para a tabela selecionada sem excluir a própria tabela. Todas as linhas permanecem visíveis, e as fórmulas que referenciam a tabela continuam funcionando.

### Como excluir o autofilter de várias tabelas

```csharp
foreach (Table tbl in worksheet.ListObjects)
{
    if (tbl.AutoFilter != null)
    {
        tbl.AutoFilter.FilterColumns.Clear(); // delete autofilter for each table
    }
}
```

O loop garante que **como excluir o autofilter** de cada tabela na planilha seja tratado em uma única passagem.

## Etapa 5: Salvar a pasta de trabalho sem a interface do AutoFilter

```csharp
// Choose a new file name to avoid overwriting the original
string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";
workbook.Save(outputPath);
```

Após salvar, abrir `Output_NoAutoFilter.xlsx` no Excel mostra a tabela sem nenhum menu suspenso de filtro — exatamente o que você espera ao **remover o autofilter do excel**.

## Exemplo completo e executável

Abaixo está o programa completo que reúne todas as etapas. Copie-o para uma aplicação console e execute.

```csharp
using System;
using Aspose.Cells;

namespace RemoveAutoFilterDemo
{
    class Program
    {
        static void Main()
        {
            // Paths – adjust to your environment
            string sourcePath = @"C:\Data\TableWithAutoFilter.xlsx";
            string outputPath = @"C:\Data\Output_NoAutoFilter.xlsx";

            // 1. Load workbook
            Workbook workbook = new Workbook(sourcePath);

            // 2. Get the first worksheet
            Worksheet worksheet = workbook.Worksheets[0];

            // 3. Ensure the worksheet contains at least one table
            if (worksheet.ListObjects.Count == 0)
            {
                Console.WriteLine("No tables found on the worksheet.");
                return;
            }

            // 4. Access the first table (ListObject)
            Table table = worksheet.ListObjects[0];

            // 5. Remove the AutoFilter – this **turns off autofilter** for the table
            if (table.AutoFilter != null)
            {
                table.AutoFilter.FilterColumns.Clear();
            }

            // Optional: remove autofilter from all tables on the sheet
            // foreach (Table tbl in worksheet.ListObjects)
            // {
            //     if (tbl.AutoFilter != null) tbl.AutoFilter.FilterColumns.Clear();
            // }

            // 6. Save the modified workbook
            workbook.Save(outputPath);

            Console.WriteLine($"AutoFilter removed. Saved file: {outputPath}");
        }
    }
}
```

**Saída esperada**  
Ao executar o programa, o console exibe:

```
AutoFilter removed. Saved file: C:\Data\Output_NoAutoFilter.xlsx
```

Abrir o arquivo Excel resultante mostra a tabela sem setas de filtro, confirmando que a operação **delete excel table filter** foi bem-sucedida.

## Perguntas comuns e

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos estreitamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá-lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Como remover autofilter de tabelas Excel usando C#](/cells/english/net/excel-autofilter-validation/how-to-remove-autofilter-from-excel-tables-using-c/)
- [Remover AutoFilter do Excel – Guia Completo em C#](/cells/english/net/excel-autofilter-validation/remove-autofilter-from-excel-complete-c-guide/)
- [Limpar UI de filtro no Excel com C# – Botão Remover AutoFilter](/cells/english/net/excel-autofilter-validation/clear-filter-ui-in-excel-with-c-remove-autofilter-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}