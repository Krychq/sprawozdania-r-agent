# Instrukcja Sekcji: 2. Wstęp (Wprowadzenie)

## Cel sekcji

[cite_start]Inicjalizacja środowiska R (blok setup) oraz jasne, merytoryczne zarysowanie tematu, celu i zakresu sprawozdania[cite: 14, 15]. Czytelnik po przeczytaniu tej sekcji musi dokładnie wiedzieć, po co powstał dokument i jakie zjawisko będzie badane.

## Wymagane elementy (Co musi się znaleźć)

1. **Blok konfiguracyjny R (Setup):** Zawsze rozpoczynaj tę sekcję od niewidocznego chunka konfiguracyjnego, który ładuje biblioteki i ustawia globalne parametry dla poprawnego renderowania PDF z polskimi znakami (wymagane `dev = "cairo_pdf"` i `echo = FALSE`).
2. **Tag nowej strony:** Zaraz po bloku setup dodaj komendę `\newpage`.
3. [cite_start]**Zarysowanie tematu:** Krótkie wprowadzenie w dziedzinę, której dotyczą dane (np. statystyki motoryzacyjne, medycyna, demografia)[cite: 17].
4. [cite_start]**Cel sprawozdania:** Wyraźne określenie, dlaczego wykonano daną pracę i na czym polega główne zadanie (np. zbadanie korelacji między konkretnymi cechami, sklasyfikowanie pacjentów)[cite: 15].
5. [cite_start]**Zakres pracy:** Krótkie wyjaśnienie, jakie dokładnie aspekty i zmienne były analizowane[cite: 15].

## Zakazane elementy (Anty-wzorce i wytyczne z recenzji)

- **Kopiowanie treści (Krytyczne):** Kategoryczny zakaz kopiowania opisów i definicji z poleceń lub internetu. Cały wstęp musi być sparafrazowany i napisany całkowicie własnymi słowami.
- **Brak jasnego wprowadzenia:** Złym wstępem jest taki, w którym czytelnik po pierwszym akapicie nie wie, w jakim kontekście osadzone są analizowane dane.
- **Przedwczesne wnioski i analizy:** We wstępie nie podajemy żadnych wyników liczbowych, p-value ani końcowych konkluzji.

## Standardy Formatowania i Kod

Zawsze rozpoczynaj tę sekcję od poniższej struktury:

```r
knitr::opts_chunk$set(echo = FALSE, dev = "cairo_pdf")

# Tutaj załaduj niezbędne biblioteki, np.:
library(dplyr)
library(knitr)
library(e1071)
```

\newpage

# Wprowadzenie

[Twój tekst wstępu pisany własnymi słowami...]

## Przykład (Złoty standard)

> [cite_start]**WPROWADZENIE** [cite: 16]
> [cite_start]Cukrzyca jest przewlekłą chorobą metaboliczną, która stanowi jedno z największych wyzwań zdrowotnych współczesnego świata[cite: 17]. [cite_start]Według Światowej Organizacji Zdrowia liczba osób cierpiących na cukrzycę stale rośnie, co niesie za sobą poważne konsekwencje dla systemów opieki zdrowotnej na całym świecie[cite: 18]. [cite_start]Wczesne wykrycie i skuteczne zarządzanie cukrzycą są kluczowe dla zmniejszenia ryzyka powikłań oraz poprawy jakości życia pacjentów[cite: 19].
> [cite_start]Celem tego projektu jest sklasyfikowanie chorych na cukrzycę metodą drzew decyzyjnych, bazując na danych "Pima Indians Diabetes Database" z National Institute of Diabetes and Digestive and Kidney Diseases[cite: 20].
