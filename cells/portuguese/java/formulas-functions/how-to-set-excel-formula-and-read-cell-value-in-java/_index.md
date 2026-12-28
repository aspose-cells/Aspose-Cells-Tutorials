---
category: general
date: 2026-12-28
description: Defina fórmula do Excel em Java com Aspose.Cells, leia o valor da célula
  e imprima a saída da célula do Excel. Aprenda a escrever fórmula de matriz e a expandir
  exemplos de matriz no Excel.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- set excel formula
- read cell value
- print excel cell
- write array formula
- expand array excel
language: pt
lastmod: 2026-12-28
og_description: Defina a fórmula do Excel em Java, leia o valor da célula e imprima
  os resultados da célula do Excel. Este tutorial mostra como escrever fórmula de
  matriz e expandir a matriz do Excel com Aspose.Cells.
og_image_alt: Screenshot showing set Excel formula result in Java console
og_title: Defina fórmula do Excel em Java – guia completo para ler e imprimir células
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Set Excel formula in Java with Aspose.Cells, read cell value, and print
    Excel cell output. Learn to write array formula and expand array Excel examples.
  headline: How to set Excel formula and read cell value in Java
  type: TechArticle
- description: Set Excel formula in Java with Aspose.Cells, read cell value, and print
    Excel cell output. Learn to write array formula and expand array Excel examples.
  name: How to set Excel formula and read cell value in Java
  steps:
  - name: Create a workbook.
    text: Create a workbook.
  - name: '**Set Excel formula** (`EXPAND`) in a target cell.'
    text: '**Set Excel formula** (`EXPAND`) in a target cell.'
  - name: Recalculate the worksheet.
    text: Recalculate the worksheet.
  - name: '**Read cell value** and display it.'
    text: '**Read cell value** and display it.'
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel automation
title: Como definir fórmula do Excel e ler o valor da célula em Java
url: /pt/java/formulas-functions/how-to-set-excel-formula-and-read-cell-value-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como definir fórmula do Excel e ler o valor da célula em Java

Se você precisa **definir fórmula do Excel** a partir de código Java, este guia mostra exatamente como fazer isso usando Aspose.Cells. Você também aprenderá a **ler o valor da célula**, **imprimir o conteúdo da célula do Excel** e **escrever fórmula de matriz** com a função `EXPAND` – uma maneira comum de **expandir cálculos de matriz no Excel**.

Nas seções a seguir cobrimos cada passo, desde a criação de uma pasta de trabalho até a exibição do resultado final, para que você possa copiar‑colar um programa completo e executável em seu projeto.

## Pré‑requisitos

Antes de começar, certifique‑se de que você tem:

* Java 17 ou superior (o código compila com qualquer JDK recente)
* Aspose.Cells para Java 23.9 ou mais recente – faça o download no [site da Aspose](https://purchase.aspose.com/).
* Um ambiente de desenvolvimento como IntelliJ IDEA, Eclipse ou VS Code.

Nenhuma configuração adicional de Maven ou Gradle é necessária para este tutorial; usaremos uma execução simples via `classpath`.

## Etapa 1: Criar uma pasta de trabalho e acessar sua primeira planilha

A primeira coisa que você deve fazer é **definir fórmula do Excel** em uma pasta de trabalho nova. Criar uma pasta de trabalho fornece uma tela limpa onde você pode experimentar fórmulas com segurança, sem afetar arquivos existentes.

```java
import com.aspose.cells.*;

public class SetExcelFormulaExample {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Create a new workbook (in‑memory) and get the first worksheet
        Workbook workbook = new Workbook();                 // empty workbook
        Worksheet worksheet = workbook.getWorksheets().get(0);
        Cells cells = worksheet.getCells();
```

*Por que isso importa*: `Workbook` é o ponto de entrada para todas as operações do Excel. Ao trabalhar com uma pasta de trabalho em memória, você evita a sobrecarga de I/O enquanto testa fórmulas.

## Etapa 2: Escrever uma fórmula de matriz usando a função EXPAND

Agora nós **escrevemos fórmula de matriz** que expande uma matriz estática `{1,2,3}` em um intervalo de 5 linhas por 1 coluna. A função `EXPAND` faz parte do mecanismo de matriz dinâmica do Excel e é perfeita para gerar dados programaticamente.

```java
        // 2️⃣ Set the formula that expands an array and place it in cell A1
        cells.get("A1").setFormula("=EXPAND({1,2,3},5,1)"); // write array formula
```

*Explicação*:  
* `EXPAND(array, rows, columns)` indica ao Excel que ele deve pegar a matriz fornecida e preenchê‑la em uma grade do tamanho solicitado.  
* `{1,2,3}` é uma matriz literal; 5 linhas e 1 coluna produzem uma lista vertical: 1, 2, 3, 0, 0 (células vazias são mostradas como 0 quando lidas como string).

## Etapa 3: Recalcular a planilha para que a fórmula seja avaliada

Aspose.Cells não avalia automaticamente as fórmulas após você defini‑las. É necessário disparar uma passagem de cálculo.

```java
        // 3️⃣ Force calculation so the EXPAND formula is evaluated
        cells.calculate();   // recalculate the worksheet
```

*Por quê*: Sem essa chamada, a célula ainda conterá o texto da fórmula, e qualquer operação posterior de **ler valor da célula** retornará a expressão não avaliada.

## Etapa 4: Ler o valor da célula e imprimir a célula do Excel

Finalmente nós **lemos o valor da célula** de `A1` e **imprimimos a célula do Excel** no console. Isso demonstra que a fórmula foi avaliada com sucesso.

```java
        // 4️⃣ Retrieve the calculated value from A1 and print it
        String result = cells.get("A1").getStringValue(); // read cell value
        System.out.println("Result in A1: " + result);    // print excel cell
    }
}
```

Ao executar o programa, você deverá ver:

```
Result in A1: 1
```

Apenas o primeiro elemento da matriz expandida aparece em `A1`; as linhas restantes (`A2`‑`A5`) contêm os outros valores. Você pode verificá‑los recuperando `A2`‑`A5` de maneira semelhante.

## Código‑fonte completo (pronto para copiar)

```java
import com.aspose.cells.*;

public class SetExcelFormulaExample {
    public static void main(String[] args) throws Exception {
        // Step 1 – create workbook and worksheet
        Workbook workbook = new Workbook();
        Worksheet worksheet = workbook.getWorksheets().get(0);
        Cells cells = worksheet.getCells();

        // Step 2 – write array formula that expands {1,2,3} to 5 rows, 1 column
        cells.get("A1").setFormula("=EXPAND({1,2,3},5,1)");

        // Step 3 – calculate the worksheet so the formula takes effect
        cells.calculate();

        // Step 4 – read the evaluated value and print it
        String result = cells.get("A1").getStringValue(); // read cell value
        System.out.println("Result in A1: " + result);    // print excel cell
    }
}
```

### Saída esperada

```
Result in A1: 1
```

Se você consultar `A2` até `A5` receberá `2`, `3`, `0` e `0`, respectivamente.

## Armadilhas comuns e dicas de boas práticas

| Problema | Por que acontece | Solução |
|----------|------------------|--------|
| **Fórmula não avaliada** | Esquecer de chamar `cells.calculate()` deixa a célula com a string da fórmula bruta. | Sempre chame `calculate()` após definir uma fórmula. |
| **Dimensões de matriz incorretas** | Fornecer um número de linhas menor que a matriz de origem trunca os dados. | Garanta que o argumento `rows` seja ≥ ao número de elementos da matriz de origem. |
| **Leitura do tipo de dado errado** | Usar `getDoubleValue()` em uma célula que contém apenas texto gera exceção. | Use `getStringValue()` para leituras genéricas, ou `getDoubleValue()` somente quando souber que a célula contém um resultado numérico. |
| **JAR do Aspose.Cells ausente** | O programa não compila se a biblioteca não estiver no classpath. | Adicione `aspose-cells-23.9.jar` ao caminho de construção do seu projeto ou às dependências Maven/Gradle. |

## Estendendo o exemplo

Você pode adaptar facilmente esse padrão a outros cenários:

* **Escrever uma fórmula de matriz em várias células** – defina a fórmula na célula superior‑esquerda de um intervalo e deixe `EXPAND` preencher o restante.  
* **Ler todo o intervalo expandido** – percorra `cells.getRows().get(i).get("A"+i)` para coletar todos os valores.  
* **Exportar para um arquivo .xlsx real** – após o cálculo, chame `workbook.save("output.xlsx");` para persistir os resultados.

Essas extensões permitem que você construa pipelines de automação do Excel completos, mantendo os passos centrais — **definir fórmula do Excel**, **ler valor da célula**, **imprimir célula do Excel** — inalterados.

## Conclusão

Agora você tem uma solução completa, de ponta a ponta, para **definir fórmula do Excel** a partir de Java, **escrever fórmula de matriz** com `EXPAND`, **ler valor da célula** e **imprimir a célula do Excel** usando Aspose.Cells. O exemplo demonstra o fluxo de trabalho essencial:

1. Crie uma pasta de trabalho.  
2. **Defina fórmula do Excel** (`EXPAND`) em uma célula alvo.  
3. Recalcule a planilha.  
4. **Leia o valor da célula** e exiba‑o.

A partir daqui, você pode explorar funções mais avançadas, conjuntos de dados maiores ou integrar a lógica em serviços web, jobs em lote ou ferramentas desktop. Boa codificação!

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [Read Excel File Java – Master Workbook Cell Manipulation with Aspose.Cells](/cells/english/java/cell-operations/aspose-cells-java-workbook-cell-manipulation/)
- [Sort Unique Values Excel – Complete Java Guide to Set Array Formulas](/cells/english/java/formulas-functions/sort-unique-values-excel-complete-java-guide-to-set-array-fo/)
- [Mastering Aspose.Cells Java: How to interrupt formula calculation in Excel](/cells/english/java/calculation-engine/master-aspose-cells-java-interrupt-formula-calculation-workbook/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}