# Instrukcja Sekcji: 4. Preprocessing (Przygotowanie danych)

## Cel sekcji

[cite_start]Szczegółowy opis wszystkich kroków przygotowania zbioru danych przed wykonaniem głównej analizy[cite: 49, 50]. [cite_start]Sekcja ta obejmuje czyszczenie danych, ich transformację (np. filtrowanie, tworzenie nowych zmiennych) oraz – co krytyczne – weryfikację założeń statystycznych (testy normalności) niezbędnych do uzasadnienia wyboru metod w kolejnych krokach[cite: 53, 54, 58].

## Wymagane elementy (Co musi się znaleźć)

1. **Manipulacja danymi:** Zwięzły opis z wykorzystaniem czasu teraźniejszego wszystkich zastosowanych operacji na zbiorze (np. usunięcie braków danych, wyodrębnienie konkretnego roku, kategoryzacja zmiennych) przy użyciu pakietu `dplyr` (funkcje `filter()`, `mutate()`, `ifelse()`).
2. [cite_start]**Uzasadnienie przekształceń:** Wyjaśnienie, jaki jest cel wykonanych transformacji i filtrowania[cite: 50]. Należy upewnić się, że wykorzystywane są dokładnie te zmienne, których wymaga cel badania.
3. **Formalny test normalności (Krytyczne):** Przeprowadzenie analitycznego testu normalności rozkładu (najlepiej testu Shapiro-Wilka za pomocą funkcji `shapiro.test()`) dla badanych zmiennych ciągłych.
4. **Uzasadnienie metodyki na podstawie p-value:** Wykorzystanie wyników testu normalności (wartości p-value) do sformułowania jawnego uzasadnienia wyboru głównego testu statystycznego (np. odrzucenie normalności wymusza zastosowanie testu korelacji Spearmana zamiast Pearsona).

## Zakazane elementy (Anty-wzorce i wytyczne z recenzji)

- **Ocena wizualna jako jedyny dowód (Krytyczne):** Kategorycznie zabrania się oceniania normalności rozkładu wyłącznie na podstawie wykresów. Wizualna ocena nie jest miarodajna i nie może zastąpić formalnego testu statystycznego.
- **Brak testów założeń:** Pominięcie testu normalności skutkuje niezaliczeniem. Jest on niezbędny do uzasadnienia późniejszego wyboru metody korelacji.
- **Używanie czasu przeszłego:** Cały opis musi być redagowany w czasie teraźniejszym (np. "Filtrujemy dane", "Test wykazuje", a nie "Odfiltrowano", "Test wykazał").

## Standardy Formatowania i Kod

Zawsze dołączaj kod transformacji danych, używając estetycznych bloków o maksymalnej szerokości 80 znaków. Wyniki testu normalności możesz przypisać do zmiennych lub wypisać w tekście.

```r
# Przykład formatowania chunka z transformacją
dane_przygotowane <- zbior_oryginalny %>%
  filter(zmienna_rok == 2020) %>%
  mutate(nowa_kategoria = ifelse(wartosc >= 50, 1, 0))

# Przykład testu normalności
shapiro.test(dane_przygotowane$badana_cecha)
```

## Przykład (Złoty standard)

> **Przygotowanie danych i weryfikacja założeń**
> Zaczynamy od przygotowania zbioru danych, wyodrębniając wyłącznie obserwacje z roku 1987 za pomocą funkcji `filter()`. Zapewnia to jednolitość analizowanej próby historycznej.
>
> Następnie weryfikujemy założenie o normalności rozkładu dla obu analizowanych cech, co jest niezbędne do prawidłowego doboru testu korelacji. Przeprowadzamy formalny test normalności Shapiro-Wilka.
> Dla zmiennej określającej wielkość populacji, test Shapiro-Wilka zwraca wartość p-value znacznie poniżej poziomu istotności $\alpha = 0.05$. Oznacza to odrzucenie hipotezy zerowej o normalności rozkładu. Z uwagi na potwierdzony analitycznie brak rozkładu normalnego, do dalszego badania zależności między zmiennymi wybieramy nieparametryczny test korelacji rang Spearmana.
