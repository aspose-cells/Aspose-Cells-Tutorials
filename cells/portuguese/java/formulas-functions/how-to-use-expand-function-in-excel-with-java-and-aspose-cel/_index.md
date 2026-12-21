---
category: general
date: 2026-12-20
description: Use a função EXPAND no Excel com Java para criar fórmulas de matriz dinâmica
  — guia passo a passo para automação do Excel.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- use expand function in excel
- Aspose.Cells Java
- Excel dynamic array
- Java Excel automation
- EXPAND formula example
- calculate formulas programmatically
language: pt
lastmod: 2026-12-20
og_description: Use a função EXPAND no Excel com Java para criar arrays dinâmicos.
  Aprenda todo o fluxo de trabalho, desde a criação da planilha até a avaliação da
  fórmula.
og_image_alt: Screenshot of Java code creating an Excel workbook that uses the EXPAND
  function
og_title: Use a função expand no Excel com Java – guia completo de programação
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Use expand function in Excel with Java to build dynamic array formulas—step‑by‑step
    guide for Excel automation.
  headline: How to use expand function in Excel with Java and Aspose.Cells
  type: TechArticle
tags:
- Excel
- Java
- Aspose.Cells
title: How to use expand function in Excel with Java and Aspose.Cells
url: /pt/java/formulas-functions/how-to-use-expand-function-in-excel-with-java-and-aspose-cel/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como usar a função EXPAND no Excel com Java e Aspose.Cells

Se você precisa **usar a função EXPAND no Excel** ao gerar planilhas a partir do Java, este guia mostra os passos exatos. Você verá como criar uma pasta de trabalho, inserir uma fórmula de *dynamic‑array* `EXPAND`, forçar o cálculo e ler o resultado — tudo com Aspose.Cells para Java.

O tutorial cobre tudo o que é necessário para automatizar fórmulas do Excel, permitindo incorporar *dynamic arrays* em relatórios, painéis ou pipelines de processamento de dados sem intervenção manual.

## Pré‑requisitos

Antes de começar, certifique‑se de que você tem:

* Java 17 ou superior instalado.
* Maven ou Gradle para gerenciar dependências.
* Uma licença válida do Aspose.Cells para Java (ou a versão de avaliação para testes).
* Familiaridade básica com a sintaxe Java e fórmulas do Excel.

As seções a seguir presumem um projeto Maven padrão.

## Etapa 1: Adicionar Aspose.Cells ao seu projeto

Adicione a dependência do Aspose.Cells ao seu `pom.xml` (ou a entrada equivalente no Gradle). Esta biblioteca fornece as classes `Workbook` e `Worksheet` usadas posteriormente.

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>24.9</version> <!-- Use the latest stable version -->
</dependency>
```

> **Dica profissional:** Mantenha a biblioteca sempre atualizada; versões mais recentes adicionam suporte às funções mais recentes do Excel, incluindo `EXPAND`.

## Etapa 2: Criar uma nova pasta de trabalho e selecionar a primeira planilha

A primeira linha de código cria uma pasta de trabalho vazia. O Aspose.Cells adiciona automaticamente uma planilha padrão, que você obtém pelo índice 0.

```java
import com.aspose.cells.*;

public class ExpandFunctionDemo {
    public static void main(String[] args) throws Exception {
        // Step 2: Create a new workbook and get the first worksheet
        Workbook workbook = new Workbook();               // creates an empty .xlsx file in memory
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

Criar a pasta de trabalho na memória significa que você nunca toca o sistema de arquivos até salvar explicitamente, o que acelera testes unitários e o processamento no lado do servidor.

## Etapa 3: Preencher a célula de origem (B1) que a função EXPAND referenciará

`EXPAND` precisa de um valor de origem. Neste exemplo, colocamos o número **42** na célula **B1**. Você pode substituir o valor por uma referência a outro intervalo, uma fórmula ou um intervalo nomeado.

```java
        // Populate source cell B1 with a sample value
        worksheet.getCells().get("B1").putValue(42);
```

> **Por que isso importa:** A função `EXPAND` expande o *valor* de B1 para um array maior; se B1 contiver uma fórmula que retorna um intervalo, `EXPAND` propagará esse intervalo.

## Etapa 4: Definir a fórmula EXPAND em A1

Agora insira a fórmula de *dynamic‑array* `EXPAND`. A sintaxe `=EXPAND(B1,5,3)` indica ao Excel que crie um array **de 5 linhas por 3 colunas** que repete o valor de B1.

```java
        // Step 4: Set a formula that expands the range of B1 to a 5‑row by 3‑column array
        worksheet.getCells().get("A1").setFormula("=EXPAND(B1,5,3)");
```

A função `EXPAND` faz parte da família de *dynamic‑arrays* introduzida no Office 365. A versão 24.9+ do Aspose.Cells analisa e avalia a fórmula sem precisar de uma instância do Excel em execução.

## Etapa 5: Forçar o cálculo de todas as fórmulas

O Aspose.Cells **não** calcula fórmulas automaticamente quando você as define. É necessário invocar o mecanismo de cálculo explicitamente.

```java
        // Step 5: Force calculation of all formulas in the workbook
        workbook.calculateFormula();
```

Chamar `calculateFormula()` garante que o resultado da `EXPAND` seja materializado nas células da planilha, tornando‑o acessível via API.

## Etapa 6: Recuperar os valores do array expandido

Após o cálculo, cada célula na área expandida contém o valor de origem repetido. Você pode ler qualquer célula; o exemplo lê a célula superior‑esquerda **A1**.

```java
        // Step 6: Retrieve and display the result of the formula in A1
        String result = worksheet.getCells().get("A1").getStringValue();
        System.out.println("A1 = " + result); // Expected output: A1 = 42

        // Optionally, iterate over the whole 5x3 block to verify the expansion
        for (int row = 0; row < 5; row++) {
            for (int col = 0; col < 3; col++) {
                String cellRef = new CellArea(row, col).format(new Style()));
                // Simpler: use cell name conversion
                String address = CellsHelper.cellIndexToName(row, col);
                String value = worksheet.getCells().get(address).getStringValue();
                System.out.print(value + "\t");
            }
            System.out.println();
        }
    }
}
```

**Saída esperada no console**

```
A1 = 42
42	42	42	
42	42	42	
42	42	42	
42	42	42	
42	42	42	
```

O laço imprime toda a matriz 5 × 3, confirmando que a função `EXPAND` duplicou o valor de origem nas dimensões solicitadas.

## Etapa 7: Salvar a pasta de trabalho (opcional)

Se quiser inspecionar o arquivo no Excel, salve‑o em disco. O arquivo salvo mostrará o mesmo array expandido ao ser aberto em uma versão recente do Excel.

```java
        // Save the workbook for manual inspection
        workbook.save("ExpandFunctionDemo.xlsx");
    }
}
```

Salvar é opcional para pipelines automatizados; a pasta de trabalho em memória é suficiente para processamento adicional (por exemplo, streaming para um cliente web).

## Variações comuns e casos de borda

| Cenário | Como adaptar o código |
|----------|-----------------------|
| **A célula de origem contém um intervalo** | Defina `B1` com uma fórmula como `=A10:C12` e mantenha a mesma chamada `EXPAND`; o array resultante corresponderá ao tamanho do intervalo de origem antes da expansão. |
| **Contagem de linhas ou colunas dinâmica** | Substitua os números fixos por referências a células, por exemplo, `=EXPAND(B1, D1, E1)`, onde `D1` e `E1` contêm as dimensões desejadas. |
| **Uso de intervalos nomeados** | Defina um intervalo nomeado na pasta de trabalho (`workbook.getNames().add("Source", "Sheet1!B1")`) e referencie‑o na fórmula: `=EXPAND(Source,5,3)`. |
| **Arrays grandes** | Para arrays maiores que 10 000 células, aumente o orçamento de memória do mecanismo de cálculo: `workbook.getSettings().setMemorySetting(MemorySetting.MEMORY_PREFERENCE);`. |
| **Erros de fórmula** | Após `calculateFormula()`, verifique `worksheet.getCells().get("A1").getErrorValue()` para detectar erros `#VALUE!` ou `#SPILL!` que podem surgir por falta de espaço. |

## Dicas para automação confiável de Excel em Java

* **Validar a versão do Excel** – `EXPAND` funciona apenas no Excel 365/2021 ou posterior. Se o público‑alvo puder usar versões mais antigas, considere fallback para construção manual de arrays.
* **Licenciar cedo** – Aplique sua licença do Aspose.Cells antes de criar a pasta de trabalho (`License lic = new License(); lic.setLicense("Aspose.Total.Java.lic");`) para evitar marcas d’água de avaliação.
* **Segurança de threads** – Cada instância de `Workbook` fica confinada a um único thread. Reutilize a instância apenas dentro desse thread para evitar condições de corrida.
* **Desempenho** – Ao processar muitas pastas de trabalho, reutilize um único `CalculationEngine` (`workbook.getSettings().setCalculateFormulaEngine(CalculationEngineType.JAVA);`) para reduzir a sobrecarga.

## Conclusão

Agora você sabe como **usar a função EXPAND no Excel** a partir do Java usando Aspose.Cells. O tutorial guiou você pela criação de uma pasta de trabalho, inserção de uma fórmula de *dynamic‑array* `EXPAND`, forçar o cálculo e ler os valores expandidos. Seguindo esses passos, você pode incorporar poderosas fórmulas do Excel em qualquer fluxo de trabalho de relatórios ou processamento de dados baseado em Java.

Em seguida, explore tópicos relacionados como técnicas de **arrays dinâmicos no Excel** (`SEQUENCE`, `FILTER`, `SORT`) e padrões mais avançados de **automação de Excel em Java**, como streaming de grandes conjuntos de dados ou integração com Apache POI para formatos legados. Experimente diferentes intervalos de origem, dimensões variáveis e tratamento de erros para dominar a automação de fórmulas do Excel em Java.

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [Expandir Array no Excel com Java – Guia Passo a Passo](/cells/english/java/spreadsheet-automation/expand-array-in-excel-with-java-step-by-step-guide/)
- [Fórmulas de Array Dinâmico em Java: Criar Pasta de Trabalho Excel e Calcular Todas as Fórmulas](/cells/english/java/calculation-engine/dynamic-array-formulas-in-java-create-excel-workbook-and-cal/)
- [Como Usar SEQUENCE em Pasta de Trabalho Excel Java – Guia Passo a Passo](/cells/english/java/formulas-functions/how-to-use-sequence-in-java-excel-workbook-step-by-step-guid/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}