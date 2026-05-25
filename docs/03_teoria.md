# Instrukcja Sekcji: 3. Teoria i Podstawy Teoretyczne

## Cel sekcji

Wprowadzenie czytelnika w merytoryczne i techniczne tło projektu. Zrozumiałe zdefiniowanie wszystkich pojęć statystycznych użytych w pracy oraz szczegółowe opisanie analizowanych zbiorów danych, ich cech oraz uzasadnienie ich wyboru.

## Wymagane elementy (Co musi się znaleźć)

1. **Opis zbioru danych:** Informacja o tym, z jakiego zbioru danych korzystasz (np. `mtcars`, `Iris`), skąd on pochodzi i co ogólnie opisuje.
2. **Szczegółowy opis analizowanych cech:** Pełne i jasne przetłumaczenie każdej analizowanej kolumny/zmiennej na język polski (np. `hp` – moc silnika wyrażona w koniach mechanicznych). Należy zaprezentować informacje o _wszystkich_ analizowanych cechach.
3. **Uzasadnienie wyboru:** Wyraźne wyjaśnienie, _dlaczego_ do analizy wybrano akurat te konkretne dane i parametry.
4. **Definicje pojęć statystycznych i testów (Krytyczne):** Każda statystyka, test lub miara wykorzystana w pracy MUSI zostać teoretycznie zdefiniowana. Wymagane jest **bezwzględne** opisanie następujących zagadnień:
   - **Test normalności Shapiro-Wilka:** Definicja i wyjaśnienie, że służy on do formalnej weryfikacji, czy rozkład badanej zmiennej jest zgodny z rozkładem normalnym.
   - **Zasady doboru testu korelacji:** Teoretyczne uzasadnienie wyboru metody badającej zależności w oparciu o kształt rozkładu. Należy wyraźnie zaznaczyć, że test korelacji Pearsona zakłada i wymaga rozkładu normalnego danych. Złamanie tego założenia (potwierdzone wynikiem testu Shapiro-Wilka) lub skrajna asymetria zmiennych kategorycznie wymuszają użycie metody nieparametrycznej, czyli testu korelacji rang Spearmana.
   - **Pozostałe miary:** Należy również zdefiniować i opisać funkcję innych używanych wskaźników (np. odchylenie standardowe, kurtoza, skośność).
5. **Podgląd danych:** Zaprezentowanie kilku pierwszych wierszy analizowanego zbioru za pomocą funkcji `kable(head(...))`.

## Zakazane elementy (Anty-wzorce i wytyczne z recenzji)

- **Suche wyliczanie (Błąd krytyczny):** Samo wymienienie nazw statystyk (np. "W analizie wykorzystano średnią i odchylenie") jest absolutnie niewystarczające. Wymagana jest definicja każdej z nich.
- **Żargon bez wyjaśnienia:** Zakładanie, że czytelnik wie, czym jest p-value lub asymetria prawostronna. Wszystko musi być wyjaśnione.
- **Brak uzasadnienia:** Rozpoczęcie analizy zmiennych bez podania powodu ich wyboru.

## Standardy Formatowania i Kod

Wykorzystaj tabelę `kable`, aby pokazać fragment danych, upewniając się, że posiada ona polski podpis (`caption`).

```r
kable(head(nazwa_zbioru), caption = "Fragment analizowanego zbioru danych")
```

## Przykład (Złoty standard)
> **Zbiory danych i dobór cech**
> Do przeprowadzenia analiz wykorzystano klasyczny zbiór danych mtcars, wyekstrahowany z amerykańskiego magazynu motoryzacyjnego z 1974 roku. Zbiór ten wybrano ze względu na jego przejrzystość oraz wyraźne zróżnicowanie mechaniczne historycznych modeli pojazdów, co czyni go idealnym do nauki statystyki. Szczegółowej analizie poddano dwie zmienne:
> * `hp` (Gross horsepower) - moc silnika wyrażona w koniach mechanicznych, obrazująca ogólną wydajność jednostki napędowej.
> * `drat` (Rear axle ratio) - przełożenie tylnego mostu napędowego, będące istotnym parametrem wpływającym na dynamikę pojazdu.
> 
> **Podstawy statystyczne**
> W pracy wykorzystano miary tendencji centralnej oraz miary rozproszenia. Odchylenie standardowe określa, jak szeroko wartości danej cechy są rozrzucone wokół średniej arytmetycznej. Do zbadania kształtu rozkładu posłużyła kurtoza (miara spłaszczenia rozkładu) oraz skośność (miara asymetrii). Ponadto, w celu weryfikacji założeń o normalności rozkładu danych zastosowano test Shapiro-Wilka. Jest to kluczowe z punktu widzenia badania zależności między zmiennymi – parametryczny test korelacji Pearsona wymaga rozkładu normalnego. Ponieważ badane dane często nie spełniają tego wymogu lub wykazują asymetrię, w takich przypadkach kategorycznie konieczne jest zastosowanie jego nieparametrycznego odpowiednika, czyli testu korelacji rang Spearmana.
