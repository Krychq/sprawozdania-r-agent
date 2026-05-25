# Instrukcja Sekcji: 3. Teoria i Podstawy Teoretyczne

## Cel sekcji

Wprowadzenie czytelnika w merytoryczne i techniczne tło projektu. Zrozumiałe zdefiniowanie wszystkich pojęć statystycznych użytych w pracy oraz szczegółowe opisanie analizowanych zbiorów danych, ich cech oraz uzasadnienie ich wyboru.

## Wymagane elementy (Co musi się znaleźć)

1. **Opis zbioru danych:** Informacja o tym, z jakiego zbioru danych korzystasz (np. `mtcars`, `Iris`), skąd on pochodzi i co ogólnie opisuje.
2. **Szczegółowy opis analizowanych cech:** Pełne i jasne przetłumaczenie każdej analizowanej kolumny/zmiennej na język polski (np. `hp` – moc silnika wyrażona w koniach mechanicznych). Należy zaprezentować informacje o _wszystkich_ analizowanych cechach.
3. **Uzasadnienie wyboru:** Wyraźne wyjaśnienie, _dlaczego_ do analizy wybrano akurat te konkretne dane i parametry.
4. **Definicje pojęć statystycznych (Krytyczne):** Każda statystyka, test lub miara wykorzystana w dalszej części sprawozdania (np. odchylenie standardowe, korelacja Spearmana, kurtoza, test normalności Shapiro-Wilka) MUSI zostać tutaj teoretycznie zdefiniowana i krótko opisana. Czytelnik ma prawo nie znać tych pojęć.
5. **Podgląd danych:** Zaprezentowanie kilku pierwszych wierszy analizowanego zbioru za pomocą funkcji `kable(head(...))`.

## Zakazane elementy (Anty-wzorce i wytyczne z recenzji)

- **Suche wyliczanie (Błąd krytyczny):** Samo wymienienie nazw statystyk (np. "W analizie wykorzystano średnią i odchylenie") jest absolutnie niewystarczające. Wymagana jest definicja.
- **Żargon bez wyjaśnienia:** Zakładanie, że czytelnik wie, czym jest p-value lub asymetria prawostronna. Wszystko musi być wyjaśnione.
- **Brak uzasadnienia:** Rozpoczęcie analizy zmiennych bez podania powodu ich wyboru.

## Standardy Formatowania i Kod

Wykorzystaj tabelę `kable`, aby pokazać fragment danych, upewniając się, że posiada ona polski podpis (`caption`).

```r
kable(head(nazwa_zbioru), caption = "Fragment analizowanego zbioru danych")
```

## Przykład (Złoty standard)

> **Zbiory danych i dobór cech**
> Do przeprowadzenia analiz wykorzystano klasyczny zbiór danych `mtcars`, wyekstrahowany z amerykańskiego magazynu motoryzacyjnego z 1974 roku. Zbiór ten wybrano ze względu na jego przejrzystość oraz wyraźne zróżnicowanie mechaniczne historycznych modeli pojazdów, co czyni go idealnym do nauki statystyki. Szczegółowej analizie poddano dwie zmienne:
>
> - **`hp` (Gross horsepower)** - moc silnika wyrażona w koniach mechanicznych, obrazująca ogólną wydajność jednostki napędowej.
> - **`drat` (Rear axle ratio)** - przełożenie tylnego mostu napędowego, będące istotnym parametrem wpływającym na dynamikę pojazdu.
>
> **Podstawy statystyczne**
> W pracy wykorzystano miary tendencji centralnej oraz miary rozproszenia. Odchylenie standardowe określa, jak szeroko wartości danej cechy są rozrzucone wokół średniej arytmetycznej. Do zbadania kształtu rozkładu posłużyła kurtoza (miara spłaszczenia rozkładu) oraz skośność (miara asymetrii). Ponieważ dane często nie mają rozkładu normalnego (co sprawdza się testem normalności Shapiro-Wilka), do badania zależności wybrano nieparametryczny test korelacji rang Spearmana.
