---
category: general
date: 2026-12-20
description: Learn how to create Excel workbook Python, insert dates, format cells
  with mm/dd/yyyy, color cells based on date, and save workbook as XLSX.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create excel workbook python
- color cells based on date
- save workbook as xlsx
- insert dates into excel cells
- format cells with mm/dd/yyyy
language: pt
lastmod: 2026-12-20
og_description: Criar pasta de trabalho Excel com Python, inserir datas, aplicar formato
  mm/dd/yyyy, colorir células com base na data e salvar como XLSX – guia completo
  passo a passo.
og_image_alt: Screenshot of an Excel sheet where rows are colored pink for dates that
  fall on yesterday
og_title: Criar planilha Excel em Python – adicionar datas, formatar e colorir células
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
url: /pt/python/formatting/how-to-create-excel-workbook-in-python-and-format-dates/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como criar uma pasta de trabalho Excel em Python e formatar datas

Se você precisa **criar Excel workbook Python** e aplicar indicadores visuais baseados em datas, este guia mostra os passos exatos. Você verá como inserir datas em células do Excel, formatar essas células com `mm/dd/yyyy`, colorir células com base na data e, finalmente, **salvar a pasta de trabalho como XLSX**.

Trabalhar com datas em planilhas é uma necessidade comum para relatórios, dashboards e validação de dados. Ao final deste tutorial você terá um script pronto‑para‑executar que produz uma pasta de trabalho onde as datas de ontem são destacadas em rosa, tornando as tendências visíveis instantaneamente.

## Pré‑requisitos

Antes de começar, certifique‑se de que você tem:

* Python 3.8+ instalado  
* Pacote Python `aspose-cells` (a biblioteca comercial usada no exemplo)  
* Familiaridade básica com funções Python e código orientado a objetos  

Você pode instalar o pacote Aspose.Cells com pip:

```bash
pip install aspose-cells
```

> **Nota:** Aspose.Cells oferece um modo de avaliação gratuito que funciona sem licença para fins de teste.

## Etapa 1: Configurar a estrutura do projeto

Crie uma nova pasta para o tutorial, por exemplo `excel_date_demo`. Dentro dessa pasta, adicione um arquivo chamado `main.py`. Manter o script isolado facilita a execução e a reutilização.

```text
excel_date_demo/
├── main.py
└── README.md   # optional documentation
```

## Etapa 2: Criar pasta de trabalho Excel em Python

O primeiro passo acionável é **criar Excel workbook Python** usando Aspose.Cells. Um objeto `Workbook` representa o arquivo inteiro, e a primeira planilha está pronta para inserção de dados.

```python
# main.py
from aspose.cells import Workbook, FormatConditionType, BackgroundType, TimePeriodType, SaveFormat
from aspose.pydrawing import Color
from datetime import datetime

# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.worksheets[0]
```

Criar a pasta de trabalho dessa forma lhe dá controle total sobre planilhas, células e formatação sem precisar abrir o Excel.

## Etapa 3: Inserir datas em células do Excel

Em seguida, **insira datas em células do Excel**. O exemplo grava duas datas de amostra — 30 de julho 2008 e 3 de agosto 2008 — nas células `I19` e `K20`. Você pode estender o dicionário com qualquer data que precisar.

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

A linha `style.number = 30` implementa o requisito **formatar células com mm/dd/yyyy**, garantindo que o Excel exiba a data exatamente como desejado.

## Etapa 4: Definir formatação condicional para colorir células com base na data

Agora abordamos o requisito **colorir células com base na data**. Aspose.Cells suporta tipos de formatação condicional, incluindo `TIME_PERIOD`. Vamos destacar qualquer célula que contenha uma data correspondente a “Ontem”.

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

A linha `condition.time_period = TimePeriodType.YESTERDAY` indica ao Excel que avalie cada célula no intervalo e aplique o fundo rosa quando a data for igual à de ontem.

### Rótulo opcional para clareza

Adicionar um rótulo ajuda os leitores a entender por que uma célula está colorida.

```python
# Optional: add a label indicating the condition
worksheet.cells["I20"].put_value("Yesterday")
```

## Etapa 5: Ajustar automaticamente a largura das colunas para que as células formatadas fiquem totalmente visíveis

O Excel pode truncar o conteúdo das células se as larguras das colunas forem muito estreitas. O ajuste automático garante que as datas e o fundo rosa fiquem totalmente visíveis.

```python
# Auto‑fit column L (index 12) to show the formatted cells
worksheet.auto_fit_column(12)
```

## Etapa 6: Salvar pasta de trabalho como XLSX

Por fim, **salve a pasta de trabalho como XLSX**. Escolha um diretório onde você tenha permissão de escrita; o script imprime o caminho completo assim que o arquivo for salvo.

```python
# Save the workbook
output_path = "TimePeriodExample.xlsx"   # adjust path as needed
workbook.save(output_path, SaveFormat.XLSX)

print(f"Workbook saved to: {output_path}")
```

Executar `main.py` cria `TimePeriodExample.xlsx` na mesma pasta. Abrir o arquivo no Excel mostra as duas datas, ambas formatadas como `mm/dd/yyyy`. Se alguma das datas for ontem, o fundo da célula aparecerá rosa.

## Etapa 7: Verificar o resultado

Para confirmar que tudo funcionou:

1. Abra `TimePeriodExample.xlsx` no Microsoft Excel ou LibreOffice Calc.  
2. Verifique se as células `I19` e `K20` exibem datas no formato `mm/dd/yyyy`.  
3. Se uma das datas for a de ontem, o fundo da célula deve estar rosa.  
4. O rótulo “Yesterday” aparece na célula `I20`.

Se as cores não aparecerem, verifique se o intervalo de formatação condicional (`I19:K20`) cobre as células-alvo e se a constante `TimePeriodType.YESTERDAY` está configurada corretamente.

## Variações comuns e casos de borda

| Situação | Ajuste |
|-----------|------------|
| **Intervalo de datas diferente** | Altere a string do intervalo em `add_range("I19:K20")` para corresponder aos seus dados. |
| **Outros períodos de tempo** | Substitua `TimePeriodType.YESTERDAY` por `TODAY`, `LAST_WEEK`, `NEXT_MONTH`, etc. |
| **Múltiplas cores** | Adicione condições adicionais ao mesmo `cond_range` com valores diferentes de `background_color`. |
| **Conjuntos de dados grandes** | Percorra as linhas programaticamente e aplique formatação condicional à coluna inteira (ex.: `"A2:A1000"`). |
| **Sem licença Aspose** | O modo de avaliação funciona, mas uma marca d'água aparecerá no arquivo salvo. Adquira uma licença para uso em produção. |

## Dica profissional: reutilizar a lógica de formatação

Se precisar aplicar a mesma regra **colorir células com base na data** em várias planilhas, encapsule a lógica em uma função:

```python
def apply_yesterday_highlight(worksheet, address_range):
    cond_range = worksheet.conditional_formattings.add_range(address_range)
    cond_index = cond_range.add_condition(FormatConditionType.TIME_PERIOD)
    condition = cond_range[cond_index]
    condition.style.background_color = Color.pink
    condition.style.pattern = BackgroundType.SOLID
    condition.time_period = TimePeriodType.YESTERDAY
```

Chame `apply_yesterday_highlight(worksheet, "I19:K20")` onde precisar da regra.

## Conclusão

Agora você sabe como **criar Excel workbook Python**, **inserir datas em células do Excel**, **formatar células com mm/dd/yyyy**, **colorir células com base na data** e **salvar a pasta de trabalho como XLSX** usando Aspose.Cells. O script completo roda sem instalações externas do Excel e produz um arquivo com aparência profissional pronto para relatórios ou automação adicional.

Em seguida, explore tópicos relacionados, como:

* Adicionar gráficos que reagem à formatação condicional  
* Exportar a pasta de trabalho para PDF com `SaveFormat.PDF`  
* Usar alternativas de código aberto como `openpyxl` para estilização básica  

Experimente diferentes intervalos de datas, cores e regras condicionais para adequar ao seu caso de uso específico. Boa codificação!

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Create Excel Workbook Python with Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-with-aspose-cells/)
- [Create Excel Workbook Python – Step‑by‑Step Guide with Aspose.Cells](/cells/english/python/workbook-operations/create-excel-workbook-python-step-by-step-guide-with-aspose/)
- [Create Excel Workbook Python – Full Guide with Aspose.Cells](/cells/english/python/formatting/create-excel-workbook-python-full-guide-with-aspose-cells/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}