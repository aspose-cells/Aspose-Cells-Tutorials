---
date: 2026-12-28
description: Dowiedz się, jak dodać tooltips, data labels i zmienić typ wykresu w
  wykresach Excel przy użyciu Aspose.Cells for Java – przewodnik krok po kroku z interaktywnymi
  przykładami.
images:
- /java/advanced-excel-charts/chart-interactivity/og-image.png
keywords:
- how to add tooltips
- how to change chart
- add data labels excel
- how to add labels
- export chart to html
lastmod: 2026-12-28
linktitle: Zmień typ wykresu Excel
og_description: Dowiedz się, jak dodać tooltips, data labels i zmienić typ wykresu
  w wykresach Excel przy użyciu Aspose.Cells for Java – szczegółowy, krok po kroku
  przewodnik, który pokazuje, jak tworzyć interaktywne, gotowe do eksportu wykresy
  na potrzeby pulpitów nawigacyjnych w sieci.
og_image_alt: 'Developer guide: Adding tooltips and data labels to Excel charts with
  Aspose.Cells for Java'
og_title: Jak dodać tooltips i data labels do wykresów Excel w Javie
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Learn how to add tooltips, data labels, and change chart type in Excel
    charts using Aspose.Cells for Java – step‑by‑step guide with interactive examples.
  headline: How to add tooltips and data labels to Excel charts in Java
  type: TechArticle
- questions:
  - answer: You need to create a new chart with the desired `ChartType`. Aspose.Cells
      does not provide an in‑place type conversion, so remove the old chart and add
      a new one.
    question: How can I change the chart type after it’s created?
  - answer: Yes. Use the `DataLabel` properties such as `setFontSize`, `setFontColor`,
      and `setBackgroundColor` to style the tooltip text.
    question: Can I customize the appearance of tooltips?
  - answer: Export the workbook to an HTML or XLSX file and use JavaScript on the
      client side to capture click events on chart elements.
    question: How do I handle user interactions in a web application?
  - answer: Visit the [Aspose.Cells Java API Reference](https://reference.aspose.com/cells/java/)
      for a full list of chart‑related classes and methods.
    question: Where can I find more examples and documentation?
  type: FAQPage
second_title: Aspose.Cells Java Excel Processing API
tags:
- Aspose.Cells
- Java chart
- Excel interactivity
- tooltips
- data labels
title: Jak dodać tooltips i data labels do wykresów Excel w Javie
url: /pl/java/advanced-excel-charts/chart-interactivity/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Dodaj etykiety danych do wykresu Excel i zmień typ wykresu – Aspose.Cells Java

Interaktywne wykresy nadają Twoim raportom Excel nowy poziom wglądu, a **jak dodać podpowiedzi** sprawia, że informacje są od razu czytelne. W tym samouczku dowiesz się, jak **dodać etykiety danych do wykresu Excel**, **zmienić typ wykresu** oraz stworzyć interaktywne rozwiązania w Javie z użyciem Aspose.Cells. Pokażemy także, jak dodać podpowiedzi i prosty link drill‑down, aby odbiorcy mogli dogłębnie eksplorować dane.

## Szybkie odpowiedzi
- **Jakiej biblioteki użyto?** Aspose.Cells for Java  
- **Czy mogę zmienić typ wykresu?** Tak – wystarczy zmodyfikować wyliczenie `ChartType` podczas tworzenia wykresu.  
- **Jak dodać podpowiedzi do wykresu?** Użyj API etykiet danych (`setHasDataLabels(true)`) i włącz wyświetlanie wartości.  
- **Czy obsługiwany jest drill‑down?** Możesz dołączyć hiperłącza do punktów danych, aby uzyskać podstawowe zachowanie drill‑down.  
- **Wymagania wstępne?** IDE Java, Aspose.Cells JAR oraz plik Excel z przykładowymi danymi.

## Co to jest „jak dodać podpowiedzi”?

**Jak dodać podpowiedzi** to proces włączania tekstu wyświetlanego po najechaniu, który pokazuje wartość punktu danych lub niestandardowe informacje na wykresie Excel. W Aspose.Cells odbywa się to poprzez ustawienia etykiet danych wykresu. Podpowiedzi pomagają użytkownikom szybko zrozumieć dane bez zagracania wykresu i mogą być dostosowywane pod względem czcionki, koloru i formatu.

## Dlaczego warto używać interaktywnych wykresów z Aspose.Cells?

Aspose.Cells obsługuje **ponad 50 formatów wejścia i wyjścia** – w tym XLSX, CSV, PDF i HTML – oraz może przetwarzać skoroszyty z **ponad 1 000 arkuszami** bez ładowania całego pliku do pamięci, zapewniając szybkie generowanie wykresów po stronie serwera dla raportów korporacyjnych. Interaktywne wykresy umożliwiają także osadzanie hiperłączy, dynamiczne aktualizacje danych oraz eksport do formatów przyjaznych sieci, co czyni je idealnymi dla pulpitów nawigacyjnych i portali raportowych.

## Wymagania wstępne

Zanim zaczniemy, upewnij się, że masz następujące elementy:

- Środowisko programistyczne Java (zalecany JDK 8+)  
- Biblioteka Aspose.Cells for Java (pobierz ze [strony pobierania Aspose.Cells for Java](https://releases.aspose.com/cells/java/))  
- Przykładowy skoroszyt (`data.xlsx`) zawierający dane, które chcesz zwizualizować  

## Krok 1: konfiguracja projektu Java

1. Utwórz nowy projekt Java w ulubionym IDE (IntelliJ IDEA, Eclipse itp.).  
2. Dodaj plik JAR Aspose.Cells do ścieżki kompilacji projektu lub jako zależność Maven/Gradle.

## Krok 2: ładowanie danych

Aby pracować z wykresami, najpierw musisz załadować skoroszyt do pamięci.

Klasa `Workbook` reprezentuje plik Excel, a `Worksheet` reprezentuje pojedynczy arkusz w tym pliku.

```java
// Load the Excel file
Workbook workbook = new Workbook("data.xlsx");
Worksheet worksheet = workbook.getWorksheets().get(0);
```

## Jak zmienić typ wykresu w Aspose.Cells?

Utwórz nowy wykres z żądanym wyliczeniem `ChartType`; Aspose.Cells nie modyfikuje istniejącego wykresu „w miejscu”, więc musisz dodać nowy wykres odpowiedniego typu i opcjonalnie usunąć stary. Takie podejście zapewnia, że wszystkie serie i osie zostaną poprawnie odtworzone dla nowej reprezentacji wizualnej.

## Krok 3: tworzenie wykresu (i zmiana jego typu)

Możesz wybrać dowolny typ wykresu pasujący do Twojej analizy. Poniżej tworzymy **wykres kolumnowy**, ale łatwo możesz przełączyć się na wykres liniowy, kołowy lub słupkowy, zmieniając wyliczenie `ChartType`.

Obiekt `Chart` udostępnia metody konfiguracyjne wizualnej reprezentacji danych w arkuszu.

```java
// Create a column chart
int chartIndex = worksheet.getCharts().add(ChartType.COLUMN, 5, 0, 15, 5);
Chart chart = worksheet.getCharts().get(chartIndex);
```

> **Pro tip:** Aby **zmienić typ wykresu Excel**, zamień `ChartType.COLUMN` na `ChartType.LINE`, `ChartType.PIE` itp.

## Jak dodać podpowiedzi do wykresu Excel?

Załaduj swój wykres, włącz etykiety danych i ustaw flagę `showValue`. Podpowiedź wyświetli wtedy wartość komórki, gdy użytkownik najedzie na punkt danych w wygenerowanym pliku Excel lub widoku HTML. Możesz także dostosować czcionkę, kolor i tło podpowiedzi, aby pasowały do stylu raportu.

Klasa `DataLabel` kontroluje wygląd i zawartość etykiet danych, które jednocześnie pełnią funkcję podpowiedzi.

```java
// Enable tooltips for data points
chart.getNSeries().get(0).getPoints().setHasDataLabels(true);
chart.getNSeries().get(0).getPoints().getDataLabels().setShowValue(true);
```

## Krok 4: dodawanie interaktywności

### 4.1. Dodawanie podpowiedzi (add tooltips to chart)

Podpowiedzi pojawiają się, gdy użytkownik najedzie na punkt danych. Poniższy kod włącza etykiety danych i wyświetla wartość jako podpowiedź.

```java
// Enable data labels for data points
chart.getNSeries().get(0).getPoints().setHasDataLabels(true);
chart.getNSeries().get(0).getPoints().getDataLabels().setShowLabelAsDataCallout(true);
```

### 4.2. Dodawanie etykiet danych – **add data labels to excel chart**

Etykiety danych zapewniają stałą wizualną wskazówkę bezpośrednio na wykresie. Możesz wyświetlać je jako dymki, aby zwiększyć czytelność.

Klasa `DataLabel` kontroluje wygląd etykiet na każdej serii. Wywołując `setHasDataLabels(true)` i konfigurując właściwości takie jak `setShowValue(true)`, wstawiasz wartość liczbową bezpośrednio na wykres, co sprawia, że jest ona od razu widoczna bez żadnej interakcji. Dodatkowe opcje pozwalają wyświetlać nazwy serii, procenty lub własny tekst dla bogatszego kontekstu.

> **Dlaczego dodawać etykiety danych?** Umieszczenie etykiet danych bezpośrednio na wykresie eliminuje potrzebę najeżdżania lub zgadywania wartości, zwiększając przejrzystość raportu.

### 4.3. Implementacja drill‑down (hiperłącze na punkcie danych)

Prosty sposób na dodanie możliwości drill‑down to dołączenie hiperłącza do konkretnego punktu. Kliknięcie punktu otwiera stronę internetową ze szczegółowymi informacjami.

Klasa `Hyperlink` dołącza klikalny link do elementu wykresu, umożliwiając nawigację drill‑down.

```java
// Add a hyperlink to a data point
String url = "https://example.com/data-details";
chart.getNSeries().get(0).getPoints().get(0).getHyperlinks().add(url);
```

## Jak dodać etykiety danych do wykresu Excel?

Klasa `DataLabel` kontroluje wygląd etykiet na każdej serii. Wywołując `setHasDataLabels(true)` i konfigurując właściwości takie jak `setShowValue(true)`, wstawiasz wartość liczbową bezpośrednio na wykres, co sprawia, że jest ona od razu widoczna bez żadnej interakcji. Dodatkowe opcje pozwalają wyświetlać nazwy serii, procenty lub własny tekst dla bogatszego kontekstu.

## Krok 5: zapisywanie skoroszytu

Po skonfigurowaniu wykresu zapisz skoroszyt, aby interaktywne funkcje zostały zachowane w pliku wyjściowym.

Wywołanie `workbook.save` zapisuje zmodyfikowany skoroszyt do pliku w wybranym formacie.

```java
// Save the workbook
workbook.save("interactive_chart_output.xlsx");
```

## Typowe problemy i rozwiązania

| Problem | Rozwiązanie |
|-------|----------|
| **Podpowiedzi się nie wyświetlają** | Upewnij się, że `setHasDataLabels(true)` jest wywołane przed skonfigurowaniem `setShowValue(true)`. |
| **Hiperłącze nie jest klikalne** | Sprawdź, czy format wyjściowy obsługuje hiperłącza (np. XLSX, a nie CSV). |
| **Typ wykresu się nie zmienia** | Zweryfikuj, czy zmodyfikowano właściwe wyliczenie `ChartType` przy dodawaniu wykresu. |

## Najczęściej zadawane pytania

**P: Jak mogę zmienić typ wykresu po jego utworzeniu?**  
O: Musisz utworzyć nowy wykres z żądanym `ChartType`. Aspose.Cells nie oferuje konwersji typu „w miejscu”, więc usuń stary wykres i dodaj nowy.

**P: Czy mogę dostosować wygląd podpowiedzi?**  
O: Tak. Użyj właściwości klasy `DataLabel`, takich jak `setFontSize`, `setFontColor` i `setBackgroundColor`, aby stylizować tekst podpowiedzi.

**P: Jak obsłużyć interakcje użytkownika w aplikacji webowej?**  
O: Wyeksportuj skoroszyt do pliku HTML lub XLSX i użyj JavaScript po stronie klienta, aby przechwytywać zdarzenia kliknięcia na elementach wykresu.

**P: Gdzie mogę znaleźć więcej przykładów i dokumentacji?**  
O: Odwiedź [Aspose.Cells Java API Reference](https://reference.aspose.com/cells/java/) po pełną listę klas i metod związanych z wykresami.

## Podsumowanie

Teraz wiesz, jak **dodać etykiety danych do wykresu Excel**, **zmienić typ wykresu Excel**, **tworzyć interaktywne rozwiązania Java** oraz wzbogacić je o podpowiedzi, etykiety danych i hiperłącza drill‑down przy użyciu Aspose.Cells for Java. Te ulepszenia sprawiają, że Twoje raporty Excel są znacznie bardziej angażujące i pouczające dla użytkowników końcowych.

---

**Ostatnia aktualizacja:** 2026-12-28  
**Testowano z:** Aspose.Cells for Java 24.12  
**Autor:** Aspose

## Powiązane samouczki

- [How to Modify Excel Charts and Data Labels Using Aspose.Cells for Java](/cells/java/charts-graphs/aspose-cells-java-modify-excel-charts-data-labels/)
- [Extract Excel Chart Axis Labels Using Aspose.Cells Java: A Comprehensive Guide](/cells/java/charts-graphs/aspose-cells-java-excel-chart-axis-labels/)
- [Create Bubble Charts in Excel Using Aspose.Cells for Java: A Step‑By‑Step Guide](/cells/java/charts-graphs/aspose-cells-java-create-bubble-charts/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}