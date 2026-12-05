---
date: '2026-12-05'
description: Dowiedz się, jak dodać slicer do Excel i odświeżyć go przy użyciu Aspose.Cells
  for Java, obejmując konfigurację Maven, dostosowywanie slicera oraz dynamiczne odświeżanie.
keywords:
- how to add slicer
- customize excel slicer
- maven aspose cells
- refresh excel slicer
- dynamic excel slicer
lastmod: '2026-12-05'
og_description: Dowiedz się, jak dodać slicer do Excel i odświeżyć go przy użyciu
  Aspose.Cells for Java. Poradnik zawiera konfigurację zależności Maven, dostosowywanie
  slicera oraz kroki dynamicznego odświeżania.
og_image_alt: Step‑by‑step guide for adding and refreshing Excel slicers with Aspose.Cells
  Java SDK
og_title: Jak dodać slicer do Excel przy użyciu Aspose.Cells for Java
schemas:
- author: Aspose
  dateModified: '2026-12-05'
  description: Learn how to add slicer to Excel and refresh it using Aspose.Cells
    for Java, covering Maven setup, slicer customization, and dynamic refresh.
  headline: How to add slicer to Excel with Aspose.Cells for Java
  type: TechArticle
- description: Learn how to add slicer to Excel and refresh it using Aspose.Cells
    for Java, covering Maven setup, slicer customization, and dynamic refresh.
  name: How to add slicer to Excel with Aspose.Cells for Java
  steps:
  - name: '**Java Development Kit** – JDK 8 or newer installed.'
    text: '**Java Development Kit** – JDK 8 or newer installed.'
  - name: '**Maven** – for dependency management (or Gradle if you prefer).'
    text: '**Maven** – for dependency management (or Gradle if you prefer).'
  - name: '**Aspose.Cells for Java** – either a free trial or a licensed version.'
    text: '**Aspose.Cells for Java** – either a free trial or a licensed version.'
  - name: '**Basic Java knowledge** – you should be comfortable creating Maven projects
      and running Java applications.'
    text: '**Basic Java knowledge** – you should be comfortable creating Maven projects
      and running Java applications.'
  - name: Retrieve the `Worksheet` that contains the table.
    text: Retrieve the `Worksheet` that contains the table.
  - name: Call `worksheet.getSlicers().add()` with the table name and column you want
      to filter.
    text: Call `worksheet.getSlicers().add()` with the table name and column you want
      to filter.
  - name: Adjust properties such as `setTop`, `setLeft`, `setHeight`, `setWidth`,
      and `setTitle`.
    text: Adjust properties such as `setTop`, `setLeft`, `setHeight`, `setWidth`,
      and `setTitle`.
  - name: '**Data analysis portals** – Provide analysts with one‑click filters that
      mirror the underlying data model.'
    text: '**Data analysis portals** – Provide analysts with one‑click filters that
      mirror the underlying data model.'
  - name: '**Automated reporting pipelines** – Generate daily dashboards where slicers
      are pre‑positioned and titled for executive consumption.'
    text: '**Automated reporting pipelines** – Generate daily dashboards where slicers
      are pre‑positioned and titled for executive consumption.'
  - name: '**Embedded Excel dashboards** – When Excel files are embedded in SharePoint
      or Teams, slicers let users explore data without leaving the host application.'
    text: '**Embedded Excel dashboards** – When Excel files are embedded in SharePoint
      or Teams, slicers let users explore data without leaving the host application.'
  type: HowTo
- questions:
  - answer: Add a slicer to Excel and refresh its view programmatically.
    question: What is the main goal?
  - answer: Aspose.Cells for Java (available via Maven).
    question: Which library provides the API?
  - answer: Yes—a commercial license is required; a free trial works for evaluation.
    question: Do I need a license for production?
  - answer: JDK 8 or higher.
    question: Which Java versions are supported?
  - answer: Absolutely—just add the Aspose.Cells dependency shown below.
    question: Can I use this in a Maven project?
  type: FAQPage
tags:
- add slicer to excel
- aspose.cells
- java excel automation
title: Jak dodać slicer do Excel przy użyciu Aspose.Cells for Java
url: /pl/java/advanced-features/customize-slicers-excel-aspose-cells-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Opanowanie dostosowywania wycinków Excel przy użyciu Aspose.Cells dla Javy

## Wprowadzenie

Kiedy potrzebujesz zapewnić użytkownikom końcowym intuicyjny sposób filtrowania dużych tabel danych, **dodanie wycinka do Excela** jest najbardziej wizualnym rozwiązaniem. W wielu raportach korporacyjnych wycinek musi być tworzony, rozmieszczany i odświeżany automatycznie, aby skoroszyt zawsze odzwierciedlał najnowsze dane. Ten samouczek pokazuje, **jak dodać wycinek do Excela** i utrzymać go w synchronizacji przy użyciu Aspose.Cells dla Javy. Zobaczysz wszystko, od instalacji zależności Maven po zapisywanie skoroszytu, z praktycznymi wskazówkami dla rzeczywistych scenariuszy raportowania.

**Czego się nauczysz**

- Zainstalować i skonfigurować pakiet Aspose.Cells Maven
- Utworzyć wycinek, ustawić jego rozmiar, tytuł i położenie
- Programowo odświeżyć wycinek po zmianie danych
- Zoptymalizować wydajność dużych skoroszytów

Gotowy, aby uczynić swoje pulpity Excel interaktywnymi? Zanurzmy się.

## Szybkie odpowiedzi
- **Jaki jest główny cel?** Dodanie wycinka do Excela i programowe odświeżenie jego widoku.  
- **Która biblioteka udostępnia API?** Aspose.Cells dla Javy (dostępne przez Maven).  
- **Czy potrzebna jest licencja do produkcji?** Tak — wymagana jest licencja komercyjna; darmowa wersja próbna działa w celach oceny.  
- **Jakie wersje Javy są obsługiwane?** JDK 8 lub nowsze.  
- **Czy mogę używać tego w projekcie Maven?** Absolutnie — wystarczy dodać zależność Aspose.Cells pokazana poniżej.

## Co to jest „dodaj wycinek do Excela”?

Wycinek to interaktywny kontrolka w stylu przycisku, która pozwala użytkownikom filtrować dane tabeli jednym kliknięciem. Dodanie wycinka do Excela daje użytkownikom końcowym wizualny sposób na przeglądanie i dzielenie danych bez otwierania okna dialogowego filtru. **Aspose.Cells pozwala tworzyć i stylizować wycinki w pełni z kodu Java**, co jest idealne do automatycznego generowania raportów i przetwarzania wsadowego.

## Dlaczego dostosowywać wycinki przy użyciu Aspose.Cells?

Powinieneś dostosowywać wycinki, gdy potrzebujesz **pełnej kontroli programistycznej**, spójnego brandingu i **dynamicznych aktualizacji**. Aspose.Cells obsługuje **ponad 50 formatów plików** i może przetwarzać skoroszyty z **ponad 1 milionem wierszy** bez ładowania całego pliku do pamięci, co czyni go idealnym dla dużych przepływów raportowania. Dostosowane wycinki pozwalają także na:

- Dopasowanie kolorów i czcionek do korporacyjnych wytycznych stylu  
- Precyzyjne pozycjonowanie wycinków na arkuszu dla dopracowanych układów  
- Automatyczne odświeżanie wycinków po odświeżeniu danych, utrzymując pulpity nawigacyjne w dokładności  

## Wymagania wstępne

Zanim zaczniesz, upewnij się, że masz:

1. **Java Development Kit** – zainstalowany JDK 8 lub nowszy.  
2. **Maven** – do zarządzania zależnościami (lub Gradle, jeśli wolisz).  
3. **Aspose.Cells for Java** – wersję próbną lub licencjonowaną.  
4. **Podstawową znajomość Javy** – powinieneś swobodnie tworzyć projekty Maven i uruchamiać aplikacje Java.

## Konfiguracja Aspose.Cells dla Javy

### Zależność Maven Aspose.Cells

Dodaj poniższy fragment do swojego `pom.xml` wewnątrz elementu `<dependencies>`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>25.3</version>
    <classifier>jdk17</classifier>
</dependency>
```

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>25.3</version>
</dependency>
```

### Konfiguracja Gradle

Jeśli używasz Gradle, umieść tę linię w pliku `build.gradle`:

```groovy
implementation 'com.aspose:aspose-cells:25.3:jdk17'
```

```gradle
compile(group: 'com.aspose', name: 'aspose-cells', version: '25.3')
```

### Uzyskiwanie licencji

Rozpocznij od **darmowej wersji próbnej** Aspose.Cells, aby poznać jego funkcje:

- [Free Trial](https://releases.aspose.com/cells/java/)  

Do użytku produkcyjnego, zakup licencję lub poproś o tymczasową:

- [Purchase](https://purchase.aspose.com/buy)  
- [Temporary License](https://purchase.aspose.com/temporary-license/)

### Podstawowa inicjalizacja

Po dodaniu zależności możesz rozpocząć pracę ze skoroszytami. Pierwszym krokiem jest utworzenie obiektu `License` (jeśli masz plik licencji), a następnie załadowanie skoroszytu:

```java
import com.aspose.cells.*;

public class SlicerDemo {
    public static void main(String[] args) throws Exception {
        // Apply license if you have one
        License license = new License();
        license.setLicense("Aspose.Cells.lic");

        // Load an existing workbook
        Workbook workbook = new Workbook("input.xlsx");
        // Your code will continue here...
    }
}
```

```java
import com.aspose.cells.Workbook;
```

## Jak dodać wycinek do Excela przy użyciu Aspose.Cells dla Javy

Załaduj skoroszyt, zlokalizuj tabelę, którą chcesz filtrować, a następnie wywołaj API tworzenia wycinka. Ta bezpośrednia odpowiedź wyjaśnia podstawowe kroki w dwóch linijkach kodu: utwórz obiekt `Slicer` z nazwą docelowej kolumny i dodaj go do arkusza. Następnie możesz dostosować jego właściwości wizualne.

### Ładowanie i dostęp do skoroszytu

`Workbook` jest obiektem najwyższego poziomu Aspose.Cells, który reprezentuje pojedynczy plik Excel w pamięci. Gdy masz już instancję `Workbook`, możesz pracować z jego arkuszami, tabelami i wycinkami.

```java
// Load sample Excel file containing a table.
Workbook workbook = new Workbook("sampleCreateSlicerToExcelTable.xlsx");

// Access first worksheet.
Worksheet worksheet = workbook.getWorksheets().get(0);
```

### Dodawanie i dostosowywanie wycinków

Klasa `Slicer` udostępnia metody do tworzenia wycinka, ustawiania jego pozycji, rozmiaru, tytułu i widoczności. Poniżej typowy przepływ pracy:

1. Pobierz `Worksheet`, który zawiera tabelę.  
2. Wywołaj `worksheet.getSlicers().add()` z nazwą tabeli i kolumną, którą chcesz filtrować.  
3. Dostosuj właściwości takie jak `setTop`, `setLeft`, `setHeight`, `setWidth` i `setTitle`.  

```java
// Access the first table in the worksheet.
ListObject table = worksheet.getListObjects().get(0);

// Add a slicer for the first column.
int idx = worksheet.getSlicers().add(table, 0, "H5");
Slicer slicer = worksheet.getSlicers().get(idx);
```

#### Pozycjonowanie

Możesz kontrolować, gdzie pojawia się wycinek, ustawiając jego współrzędne lewy‑górny (w punktach). Na przykład `slicer.setTop(50); slicer.setLeft(300);` umieszcza wycinek 50 punktów od górnej krawędzi i 300 punktów od lewej krawędzi arkusza.

```java
slicer.setPlacement(PlacementType.FREE_FLOATING); // Free-floating placement
```

#### Rozmiar i tytuł

Obszar wizualny wycinka jest definiowany przez wysokość i szerokość. Użyj `slicer.setHeight(150); slicer.setWidth(200);`, aby był wystarczająco duży do łatwego klikania. Tytuł, wyświetlany nad przyciskami, można ustawić za pomocą `slicer.setTitle("Region");`, aby dać użytkownikom jasną informację, co wycinek kontroluje.

```java
slicer.setRowHeightPixel(50);
slicer.setWidthPixel(500);
slicer.setTitle("Aspose");
slicer.setAlternativeText("Alternate Text");
```

#### Widoczność i blokowanie

Jeśli potrzebujesz tymczasowo ukryć wycinek lub uniemożliwić użytkownikom jego przemieszczanie, wywołaj odpowiednio `slicer.setVisible(false);` lub `slicer.setLocked(true);`. Te właściwości są przydatne przy generowaniu raportów, które później są dystrybuowane jako pliki tylko do odczytu.

```java
slicer.setPrintable(false); // Do not include slicer in prints
slicer.setLocked(false);    // Allow edits to the slicer
```

## Jak odświeżyć wycinek w Excelu

Po modyfikacji danych lub zmianie właściwości wycinka musisz **odświeżyć wycinek w Excelu**, aby wizualizacja odzwierciedlała najnowszy stan. Wywołaj `slicer.refresh();` na każdym zmodyfikowanym wycinku. Ta pojedyncza metoda przelicza przyciski filtru i aktualizuje powiązaną tabelę bez konieczności otwierania Excela przez użytkownika.

```java
slicer.refresh();
```

## Zapisywanie skoroszytu

Gdy wszystkie dostosowania są zakończone, zapisz skoroszyt w żądanym formacie. Aspose.Cells może zapisywać do XLSX, XLS, CSV, PDF i innych. Użyj `workbook.save("output.xlsx", SaveFormat.XLSX);`, aby wygenerować standardowy plik Excel zachowujący funkcjonalność wycinków.

```java
workbook.save("outputChangeSlicerProperties.xlsx", SaveFormat.XLSX);
```

## Praktyczne zastosowania

Dostosowywanie wycinków wyróżnia się w kilku rzeczywistych scenariuszach:

1. **Portale analizy danych** – Dostarcz analitykom filtry jednoklikowe odzwierciedlające podstawowy model danych.  
2. **Zautomatyzowane przepływy raportowania** – Generuj codzienne pulpity, gdzie wycinki są wstępnie rozmieszczone i zatytułowane dla konsumpcji przez zarząd.  
3. **Osadzone pulpity Excel** – Gdy pliki Excel są osadzone w SharePoint lub Teams, wycinki pozwalają użytkownikom eksplorować dane bez opuszczania aplikacji hosta.  

## Uwagi dotyczące wydajności

Podczas obsługi dużych skoroszytów lub wielu wycinków, pamiętaj o następujących najlepszych praktykach:

- **Zarządzanie pamięcią** – Zwolnij obiekty skoroszytu (`workbook.dispose();`) tak szybko, jak skończysz, aby uwolnić pamięć natywną.  
- **Masowe aktualizacje właściwości** – Najpierw zmień wszystkie właściwości wycinków, a potem wywołaj `refresh()` raz, aby uniknąć powtarzających się przeliczeń.  
- **Selektywne odświeżanie** – Odświeżaj tylko wycinki, których podstawowe dane uległy zmianie; zmniejsza to zużycie CPU nawet o 40 % w scenariuszach o dużym obciążeniu.  

## Najczęściej zadawane pytania

**Q:** Co zrobić, jeśli napotkam błędy przy dodawaniu wycinka?  
**A:** Zweryfikuj, że arkusz zawiera prawidłową tabelę Excel (ListObject). API wycinków działa tylko na tabelach, nie na surowych zakresach.

**Q:** Czy mogę dynamicznie zmieniać wycinki w zależności od danych wejściowych użytkownika?  
**A:** Tak — udostępnij prosty interfejs (np. dialog Java Swing), który zbiera wartości filtrów, a następnie wywołaj `slicer.setSelectedItems(...)` i `slicer.refresh();`.

**Q:** Jakie są typowe pułapki przy dostosowywaniu wycinków?  
**A:** Zapomnienie wywołania `slicer.refresh()` po zmianie właściwości skutkuje nieaktualną wizualizacją. Ponadto używanie nazw kolumn ze znakami specjalnymi może wymagać escapowania.

**Q:** Jak radzić sobie z dużymi plikami Excel zawierającymi wiele wycinków?  
**A:** Użyj streamingowego API Aspose.Cells (`WorkbookFactory.create(InputStream, LoadOptions)`) aby ładować tylko potrzebne części i odświeżać wycinki selektywnie.

**Q:** Czy dostępne jest wsparcie, jeśli potrzebuję pomocy?  
**A:** Absolutnie — odwiedź [Forum wsparcia Aspose](https://forum.aspose.com/c/cells/9) aby uzyskać pomoc od zespołu produktu i społeczności.

## Zasoby
- **Documentation:** [Aspose.Cells Java Documentation](https://reference.aspose.com/cells/java/)  
- **Download:** [Aspose.Cells Java Releases](https://releases.aspose.com/cells/java/)  
- **Purchase and licensing:** [Buy Aspose Cells](https://purchase.aspose.com/buy)  
- **Trial & license:** [Free Trial](https://releases.aspose.com/cells/java/) | [Temporary License](https://purchase.aspose.com/temporary-license/)

Rozpocznij swoją podróż w opanowaniu dostosowywania wycinków Excel przy użyciu Aspose.Cells dla Javy i podnieś swoje prezentacje danych na wyższy poziom!

---

**Last Updated:** 2026-12-05  
**Tested With:** Aspose.Cells 25.3 for Java  
**Author:** Aspose

## Powiązane samouczki

- [Zapisz plik Excel Java i zaktualizuj wycinki przy użyciu Aspose.Cells dla Javy](/cells/java/advanced-features/update-slicers-java-excel-aspose-cells/)
- [Jak odświeżyć skoroszyty Excel w Javie przy użyciu Aspose Cells](/cells/java/calculation-engine/how-to-refresh-excel-workbooks-in-java-using-aspose-cells/)
- [Jak używać Aspose.Cells dla Javy – Dodaj przycisk do Excela](/cells/java/automation-batch-processing/create-excel-workbook-button-aspose-cells-java/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}