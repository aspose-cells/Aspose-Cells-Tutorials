---
category: general
date: 2027-01-01
description: Como copiar tabelas dinâmicas em Java usando Aspose.Cells. Aprenda a
  duplicar tabelas dinâmicas, definir o intervalo da tabela dinâmica e copiar o intervalo
  entre pastas de trabalho.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to copy pivot
- duplicate pivot table
- duplicate excel pivot
- define pivot table range
- copy range between workbooks
language: pt
lastmod: 2027-01-01
og_description: Como copiar tabelas dinâmicas em Java com Aspose.Cells. Este guia
  mostra como duplicar tabelas dinâmicas, definir o intervalo da tabela dinâmica e
  copiar o intervalo entre pastas de trabalho.
og_image_alt: Screenshot showing how to copy pivot tables between Excel workbooks
  in Java
og_title: Como copiar tabelas dinâmicas entre pastas de trabalho do Excel em Java
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  headline: How to copy pivot tables between Excel workbooks in Java
  type: TechArticle
- description: How to copy pivot tables in Java using Aspose.Cells. Learn to duplicate
    pivot tables, define pivot table range, and copy range between workbooks.
  name: How to copy pivot tables between Excel workbooks in Java
  steps:
  - name: '**Loads** the source file (`source.xlsx`).'
    text: '**Loads** the source file (`source.xlsx`).'
  - name: '**Defines** the exact area that holds the pivot (`A1:G20`).'
    text: '**Defines** the exact area that holds the pivot (`A1:G20`).'
  - name: '**Creates** a brand‑new workbook to avoid cache collisions.'
    text: '**Creates** a brand‑new workbook to avoid cache collisions.'
  - name: '**Copies** the range from source to destination, preserving the pivot definition.'
    text: '**Copies** the range from source to destination, preserving the pivot definition.'
  - name: '**Saves** the result as `dest.xlsx`.'
    text: '**Saves** the result as `dest.xlsx`.'
  type: HowTo
tags:
- Java
- Aspose.Cells
- Excel automation
- Pivot tables
title: Como copiar tabelas dinâmicas entre pastas de trabalho do Excel em Java
url: /pt/java/excel-pivot-tables/how-to-copy-pivot-tables-between-excel-workbooks-in-java/
---

# Como copiar tabelas dinâmicas entre pastas de trabalho do Excel em Java

Se você precisa **how to copy pivot** tabelas de uma pasta de trabalho para outra, este guia fornece uma solução completa, pronta‑para‑executar. Seja construindo um mecanismo de relatórios ou automatizando a consolidação de dados, você verá exatamente como duplicar uma tabela dinâmica sem perder sua definição ou formatação.

Copiar uma tabela dinâmica é mais do que mover células brutas; você deve preservar o cache da tabela dinâmica e o intervalo subjacente. Nos passos abaixo, vamos **duplicate pivot table** objetos, **define pivot table range**, e **copy range between workbooks** usando a biblioteca Aspose.Cells for Java.

## O que você precisará

- Java 17 ou mais recente (o código também compila com JDK 8+)
- Aspose.Cells for Java (versão 23.10 ou posterior) – adicione a dependência Maven mostrada no primeiro bloco de código
- Dois arquivos Excel: uma pasta de trabalho fonte contendo a tabela dinâmica e uma pasta de trabalho de destino vazia (o tutorial cria o destino automaticamente)

## Etapa 1: Adicionar Aspose.Cells ao seu projeto

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>23.10</version>
</dependency>
```

Adicionar a dependência disponibiliza as classes `Workbook`, `Worksheet` e `Range`. Após a conclusão da compilação, você pode começar a escrever código Java que **how to copy pivot** dados.

## Etapa 2: Carregar a pasta de trabalho fonte e localizar o intervalo da tabela dinâmica

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // Load the source workbook that already contains a pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");

        // Get the first worksheet (adjust the index if your pivot lives elsewhere)
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // Define the range that encloses the entire pivot table.
        // This is the essential part of "define pivot table range".
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // -------------------------------------------------------------
        // From here we will duplicate the pivot table into a new workbook.
        // -------------------------------------------------------------
```

**Why we define the range**: Aspose.Cells trata uma tabela dinâmica como um conjunto agrupado de células. Ao criar explicitamente um `Range` que cobre a tabela dinâmica, garantimos que o cache e as configurações de campo viajem com os dados. Pular esta etapa geralmente resulta em uma cópia simples de valores, o que anula o objetivo das operações **duplicate excel pivot**.

## Etapa 3: Criar a pasta de trabalho de destino

```java
        // Create an empty workbook that will receive the copied pivot
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);
```

Criar uma nova pasta de trabalho garante que o destino não contenha um cache de tabela dinâmica conflitante. Esta abordagem é a forma mais segura de **duplicate pivot table** objetos.

## Etapa 4: Copiar o intervalo definido – o núcleo de "copy range between workbooks"

```java
        // Perform the actual copy. The source range includes the pivot definition.
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // Save the new workbook
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");
    }
}
```

O método `copyRange` copia tudo dentro de `pivotRange`, incluindo o cache da tabela dinâmica, as configurações de campo e a formatação. Após esta chamada, a pasta de trabalho de destino contém um **duplicate excel pivot** que se comporta exatamente como o original.

### O que o código faz, passo a passo

1. **Loads** o arquivo fonte (`source.xlsx`).  
2. **Defines** a área exata que contém a tabela dinâmica (`A1:G20`).  
3. **Creates** uma nova pasta de trabalho para evitar colisões de cache.  
4. **Copies** o intervalo da fonte para o destino, preservando a definição da tabela dinâmica.  
5. **Saves** o resultado como `dest.xlsx`.

## Etapa 5: Verificar a tabela dinâmica duplicada

Abra `dest.xlsx` no Excel:

- A tabela dinâmica aparece na célula `A1` da primeira planilha.  
- Atualizar a tabela dinâmica mostra a mesma fonte de dados que a original.  
- A formatação (larguras de coluna, formatos numéricos) permanece intacta.

Se precisar copiar várias tabelas dinâmicas, repita a **Etapa 2** com os endereços de intervalo apropriados e chame `copyRange` para cada uma.

## Lidando com casos de borda comuns

| Situation | How to address it |
|-----------|-------------------|
| **Pivot uses an external data source** | Após a cópia, chame `pivotTable.refresh()` para restabelecer o link, ou defina manualmente a fonte de dados com `pivotTable.setDataSource("Sheet1!A1:D100")`. |
| **Multiple worksheets contain related pivots** | Crie uma planilha de destino para cada planilha fonte, então copie o intervalo para a planilha correspondente. |
| **Preserving slicers or timelines** | Slicers são objetos separados; copie-os com `destinationWorksheet.getShapes().addCopy(sourceWorksheet.getShapes().get(i))`. |
| **Large workbooks ( > 10 MB )** | Use `WorkbookSettings.setMemorySetting(MemorySetting.MEMORY_PREFERENCE)` antes de carregar para reduzir a pressão de memória. |

Essas variações mantêm sua lógica **duplicate excel pivot** robusta em cenários reais.

## Dica profissional: Use intervalos nomeados para cópias à prova de futuro

Em vez de codificar rigidamente `"A1:G20"`, defina um intervalo nomeado na pasta de trabalho fonte (por exemplo, `PivotArea`). Em seguida, recupere-o com:

```java
Name pivotName = sourceWorkbook.getWorksheets().getNames().get("PivotArea");
Range pivotRange = pivotName.getRange();
```

Intervalos nomeados se adaptam automaticamente se a tabela dinâmica expandir, portanto seu script **how to copy pivot** permanece válido sem alterações de código.

## Exemplo completo e executável

```java
import com.aspose.cells.*;

public class PivotCopyDemo {
    public static void main(String[] args) throws Exception {

        // 1️⃣ Load the source workbook containing the pivot table
        Workbook sourceWorkbook = new Workbook("YOUR_DIRECTORY/source.xlsx");
        Worksheet sourceWorksheet = sourceWorkbook.getWorksheets().get(0);

        // 2️⃣ Define the range that includes the pivot table (define pivot table range)
        Range pivotRange = sourceWorksheet.getCells().createRange("A1:G20");

        // 3️⃣ Create a fresh destination workbook
        Workbook destinationWorkbook = new Workbook();
        Worksheet destinationWorksheet = destinationWorkbook.getWorksheets().get(0);

        // 4️⃣ Copy the defined range – this is the core of copy range between workbooks
        destinationWorksheet.getCells().copyRange(
                pivotRange,
                destinationWorksheet.getCells().createRange("A1")
        );

        // 5️⃣ Save the result
        destinationWorkbook.save("YOUR_DIRECTORY/dest.xlsx");

        System.out.println("Pivot table successfully duplicated!");
    }
}
```

Executar o programa imprime *“Pivot table successfully duplicated!”* e produz `dest.xlsx` com uma cópia exata da tabela dinâmica original. Este trecho completo atende ao requisito **how to copy pivot** sem precisar de scripts externos.

## Conclusão

Agora você sabe **how to copy pivot** tabelas entre pastas de trabalho do Excel em Java. Ao **defining the pivot table range**, usar **copy range between workbooks**, e salvar o resultado, você obtém um fluxo de trabalho confiável de **duplicate pivot table**. A partir daqui você pode:

- Estender o script para lidar com múltiplas tabelas dinâmicas ou planilhas.  
- Incorporar a cópia de slicers para interatividade mais rica.  
- Automatizar o processo em um job em lote que consolida dezenas de relatórios.

Sinta-se à vontade para experimentar as variações discutidas e compartilhar suas histórias de sucesso nos comentários. Feliz codificação!

## O que você deve aprender a seguir?

Os tutoriais a seguir cobrem tópicos intimamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá-lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Copiar Tabela Dinâmica Entre Pastas de Trabalho – Guia Java Passo a Passo](/cells/english/java/excel-pivot-tables/copy-pivot-table-between-workbooks-step-by-step-java-guide/)
- [Como duplicar tabelas dinâmicas usando Aspose.Cells Java](/cells/english/java/excel-pivot-tables/how-to-duplicate-pivot-tables-using-aspose-cells-java/)
- [Como copiar uma tabela dinâmica entre planilhas em Java](/cells/english/java/excel-pivot-tables/how-to-copy-a-pivot-table-between-worksheets-in-java/)