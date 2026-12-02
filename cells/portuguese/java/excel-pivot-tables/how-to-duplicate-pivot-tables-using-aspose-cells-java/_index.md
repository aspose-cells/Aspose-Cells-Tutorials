---
category: general
date: 2026-12-02
description: Como duplicar tabelas dinâmicas no Excel com Aspose.Cells Java. Aprenda
  a copiar linhas, preservar as tabelas dinâmicas e salvar a pasta de trabalho de
  forma eficiente.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to duplicate pivot
- how to copy rows
- copy rows excel workbook
- copy rows with pivot
- aspose.cells copy rows
language: pt
lastmod: 2026-12-02
og_description: Como duplicar tabelas dinâmicas usando Aspose.Cells Java. Siga este
  guia passo a passo para copiar linhas, manter a tabela dinâmica intacta e salvar
  a pasta de trabalho.
og_image_alt: Screenshot showing how to duplicate pivot tables by copying rows in
  an Excel workbook
og_title: Duplicar tabelas dinâmicas no Excel com Aspose.Cells Java
schemas:
- author: Aspose
  dateModified: '2026-12-02'
  description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  headline: How to duplicate pivot tables using Aspose.Cells Java
  type: TechArticle
- description: How to duplicate pivot tables in Excel with Aspose.Cells Java. Learn
    how to copy rows, preserve pivots, and save the workbook efficiently.
  name: How to duplicate pivot tables using Aspose.Cells Java
  steps:
  - name: Common variations
    text: '| Variation | Code snippet | When to use | |-----------|--------------|-------------|
      | Copy a different range | `worksheet.getCells().copyRows(5, 10, 50);` | When
      the pivot starts at a later row. | | Preserve original formatting only | `CopyOptions
      options = new CopyOptions(); options.setPasteType('
  - name: 1. Multiple pivot tables on the same sheet
    text: 'If the source range includes more than one pivot, `copyRows` duplicates
      **all** pivots in that range. To copy a single pivot, isolate its range first:'
  - name: 2. Large workbooks
    text: Copying thousands of rows can consume memory. Use `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)`
      to let Aspose.Cells work in a low‑memory mode.
  - name: 3. Preserving formulas that reference the original pivot
    text: 'Formulas that point to the original pivot remain unchanged. If you need
      them to reference the new pivot, adjust the formulas after copying:'
  - name: 4. When the pivot uses an external data source
    text: The duplicated pivot continues to use the same external connection. Ensure
      the connection is still valid, or recreate it using `PivotTable.setDataSource()`.
  - name: 5. Copying rows without a pivot
    text: If the source range does **not** contain a pivot, `copyRows` behaves like
      a normal row copy. This is useful when you want to **copy rows excel workbook**
      for other purposes, such as moving header rows.
  type: HowTo
- questions:
  - answer: Yes. By default Aspose.Cells copies values, formulas, formats, and merged
      cells. Use `CopyOptions` to change this behavior.
    question: Does `copyRows` also copy cell styles?
  - answer: Not directly with `copyRows`. Instead, copy the range to a `Range` object
      and then use `range.copy(anotherWorksheet.getCells())`.
    question: Can I copy rows to a different worksheet?
  - answer: 'The method overwrites existing rows starting at the destination index.
      Clear the target rows first if you need to preserve them. ## Conclusion You
      now know **how to duplicate pivot** tables in an Excel workbook by using Aspose.Cells
      Java’s `copyRows` method {{< /blocks/products/pf/tutorial-page-sect'
    question: What if the destination row already contains data?
  type: FAQPage
tags:
- Aspose.Cells
- Java
- Excel automation
- Pivot tables
title: Como duplicar tabelas dinâmicas usando Aspose.Cells Java
url: /pt/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como duplicar tabelas dinâmicas usando Aspose.Cells Java

Se você precisa **como duplicar tabelas dinâmicas** em uma pasta de trabalho Excel, este guia mostra uma solução completa, pronta‑para‑executar. Ao copiar linhas que contêm a tabela dinâmica original, o Aspose.Cells cria automaticamente uma cópia da tabela dinâmica no novo local, preservando todas as conexões de dados e formatação.

Copiar linhas no Excel pode ser complicado quando há uma tabela dinâmica envolvida, mas o Aspose.Cells lida com a lógica de intervalo subjacente para você. Nas seções abaixo, você verá como **copiar linhas**, manter a tabela dinâmica intacta e salvar o arquivo modificado — tudo com código Java puro.

## Pré-requisitos

- Java 17 (ou superior) instalado e configurado na sua IDE.
- Aspose.Cells for Java 23.9 ou mais recente. Você pode obtê-lo no [Aspose website](https://purchase.aspose.com/).
- Uma pasta de trabalho Excel (`input.xlsx`) que contém ao menos uma tabela dinâmica na primeira planilha.
- Familiaridade básica com a estrutura de projetos Java e gerenciamento de dependências Maven/Gradle.

## Etapa 1: Carregar a pasta de trabalho que contém a tabela dinâmica

A primeira operação é abrir a pasta de trabalho fonte. O Aspose.Cells lê o arquivo em um objeto `Workbook`, proporcionando acesso a cada planilha, célula e tabela dinâmica.

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");
```

**Por que isso importa:** Carregar o arquivo cria uma representação em memória, de modo que operações subsequentes, como **copiar linhas com tabela dinâmica**, são realizadas sem alterar o arquivo original no disco.

## Etapa 2: Acessar a planilha onde a tabela dinâmica está localizada

A maioria das pastas de trabalho coloca a tabela dinâmica na primeira planilha, mas você pode selecionar qualquer planilha por índice ou nome. Aqui, pegamos a primeira planilha (`índice baseado em 0`).

```java
        // Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);
```

**Dica:** Se você tem várias tabelas dinâmicas, use `worksheet.getPivotTables().get(index)` para direcionar uma específica antes de copiar linhas.

## Etapa 3: Copiar linhas 0‑20 para iniciar na linha 30 (duplicar a tabela dinâmica)

O método `copyRows` copia um bloco inteiro de linhas, incluindo quaisquer tabelas dinâmicas incorporadas. A chamada abaixo copia as linhas 0‑20 e insere a duplicata começando na linha 30.

```java
        // Copy rows 0‑20 to start at row 30.
        // This range copy also duplicates the pivot table within the new area.
        worksheet.getCells().copyRows(0, 20, 30);
```

**Como funciona:**  
- `firstRow` = 0 – o índice da primeira linha a copiar (baseado em zero).  
- `totalRows` = 20 – número de linhas a copiar.  
- `newRowIndex` = 30 – a linha de início do destino.  

Como o intervalo de origem contém uma tabela dinâmica, o Aspose.Cells cria automaticamente uma nova definição de tabela dinâmica no intervalo de destino. Este é o núcleo de **como duplicar tabelas dinâmicas** sem recriar manualmente o cache da tabela dinâmica.

### Variações comuns

| Variação | Trecho de código | Quando usar |
|-----------|--------------|-------------|
| Copiar um intervalo diferente | `worksheet.getCells().copyRows(5, 10, 50);` | Quando a tabela dinâmica começa em uma linha posterior. |
| Preservar apenas a formatação original | `CopyOptions options = new CopyOptions(); options.setPasteType(PasteType.ALL); worksheet.getCells().copyRows(0, 20, 30, options);` | Se você precisar de controle granular sobre o que é copiado. |
| Duplicar várias tabelas dinâmicas | Loop over `worksheet.getPivotTables()` and call `copyRows` for each pivot’s range. | Pastas de trabalho com várias tabelas dinâmicas na mesma planilha. |

## Etapa 4: Salvar a pasta de trabalho modificada

Após a operação de cópia, grave a pasta de trabalho de volta ao disco. Você pode sobrescrever o arquivo original ou criar um novo.

```java
        // Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Verificação do resultado:** Abra `output.xlsx` no Excel. Você verá a tabela dinâmica original inalterada, mais uma segunda tabela dinâmica começando na linha 31 (já que as linhas são baseadas em zero, a linha 30 é a 31ª linha). Todos os campos de dados, filtros e itens calculados são preservados.

## Exemplo completo e executável

Juntando as peças, aqui está o programa completo que você pode colar em uma classe Java e executar imediatamente:

```java
import com.aspose.cells.*;

public class CopyPivotTableTutorial {
    public static void main(String[] args) throws Exception {
        // 1️⃣ Load the workbook that contains the pivot table
        Workbook workbook = new Workbook("YOUR_DIRECTORY/input.xlsx");

        // 2️⃣ Access the first worksheet where the pivot table resides
        Worksheet worksheet = workbook.getWorksheets().get(0);

        // 3️⃣ Copy rows 0‑20 to start at row 30.
        //    This duplicates the pivot table together with its data.
        worksheet.getCells().copyRows(0, 20, 30);

        // 4️⃣ Save the modified workbook with the copied pivot table
        workbook.save("YOUR_DIRECTORY/output.xlsx");
    }
}
```

**Saída esperada:**  
- `output.xlsx` contém a tabela dinâmica original em sua localização original.  
- Uma segunda tabela dinâmica aparece a partir da linha 31, espelhando o layout e a fonte de dados originais.

Agora você pode usar a tabela dinâmica duplicada para análise comparativa, relatórios de diferentes períodos ou simplesmente como uma cópia de backup.

## Casos de borda e dicas de boas práticas

### 1. Múltiplas tabelas dinâmicas na mesma planilha
Se o intervalo de origem inclui mais de uma tabela dinâmica, `copyRows` duplica **todas** as tabelas dinâmicas nesse intervalo. Para copiar uma única tabela dinâmica, isole seu intervalo primeiro:

```java
int pivotStart = worksheet.getPivotTables().get(0).getRow();
int pivotRows = worksheet.getPivotTables().get(0).getRowCount();
worksheet.getCells().copyRows(pivotStart, pivotRows, newRow);
```

### 2. Pastas de trabalho grandes
Copiar milhares de linhas pode consumir memória. Use `Workbook.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` para permitir que o Aspose.Cells trabalhe em modo de baixa memória.

### 3. Preservar fórmulas que referenciam a tabela dinâmica original
Fórmulas que apontam para a tabela dinâmica original permanecem inalteradas. Se precisar que elas referenciem a nova tabela dinâmica, ajuste as fórmulas após a cópia:

```java
worksheet.getCells().replace("\\$A\\$1", "$A$31", new ReplaceOptions(ReplaceOptions.REGEX));
```

### 4. Quando a tabela dinâmica usa uma fonte de dados externa
A tabela dinâmica duplicada continua a usar a mesma conexão externa. Certifique‑se de que a conexão ainda seja válida ou recrie‑a usando `PivotTable.setDataSource()`.

### 5. Copiar linhas sem uma tabela dinâmica
Se o intervalo de origem **não** contiver uma tabela dinâmica, `copyRows` se comporta como uma cópia normal de linhas. Isso é útil quando você deseja **copiar linhas de uma pasta de trabalho Excel** para outros fins, como mover linhas de cabeçalho.

## Perguntas frequentes

**Q: O `copyRows` também copia estilos de célula?**  
A: Sim. Por padrão, o Aspose.Cells copia valores, fórmulas, formatos e células mescladas. Use `CopyOptions` para alterar esse comportamento.

**Q: Posso copiar linhas para uma planilha diferente?**  
A: Não diretamente com `copyRows`. Em vez disso, copie o intervalo para um objeto `Range` e então use `range.copy(anotherWorksheet.getCells())`.

**Q: E se a linha de destino já contiver dados?**  
A: O método sobrescreve as linhas existentes a partir do índice de destino. Limpe as linhas de destino primeiro se precisar preservá‑las.

## Conclusão

Agora você sabe **como duplicar tabelas dinâmicas** em uma pasta de trabalho Excel usando o método `copyRows` do Aspose.Cells para Java.

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos estreitamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Como copiar tabela dinâmica em Java com Aspose.Cells – guia passo a passo](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-table-in-java-with-aspose-cells-step-by-st/)
- [Como copiar tabelas dinâmicas entre pastas de trabalho Excel em Java](/cells/english/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/)
- [Como criar tabelas dinâmicas no Excel usando Aspose.Cells para Java: Um guia abrangente](/cells/english/java/data-analysis/create-pivot-tables-excel-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}