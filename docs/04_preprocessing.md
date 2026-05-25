# Instrukcja Sekcji: 4. Preprocessing (Przygotowanie danych)

## Cel sekcji

Szczegółowy opis wszystkich kroków przygotowania zbioru danych przed wykonaniem głównej analizy. Sekcja ta obejmuje czyszczenie danych, ich transformację (np. filtrowanie, tworzenie nowych zmiennych) oraz – co krytyczne – weryfikację założeń statystycznych (testy normalności) niezbędnych do uzasadnienia wyboru metod w kolejnych krokach.

## Wymagane elementy (Co musi się znaleźć)

1. **Manipulacja danymi:** Zwięzły opis z wykorzystaniem czasu teraźniejszego wszystkich zastosowanych operacji na zbiorze (np. usunięcie braków danych, wyodrębnienie konkretnego roku, kategoryzacja zmiennych) przy użyciu pakietu `dplyr` (funkcje `filter()`, `mutate()`, `ifelse()`).
2. **Uzasadnienie przekształceń:** Wyjaśnienie, jaki jest cel wykonanych transformacji i filtrowania. Należy upewnić się, że wykorzystywane są dokładnie te zmienne, których wymaga cel badania.
3. **Formalny test normalności (Krytyczne):** Przeprowadzenie analitycznego testu normalności rozkładu (najlepiej testu Shapiro-Wilka za pomocą funkcji `shapiro.test()`) dla badanych zmiennych ciągłych.
4. **Żelazny algorytm decyzyjny doboru testu (Krytyczny nakaz dla Agenta):** Wynik testu normalności definiuje dalszą metodykę. Wymagane jest ścisłe zastosowanie poniższej reguły logicznej podczas redagowania opisu:
   - **Krok 1:** Uruchom `shapiro.test()` dla każdej z analizowanych zmiennych.
   - **Krok 2:** Sprawdź wartość p-value w wynikach obu testów.
   - **Krok 3:** Jeśli dla **którejkolwiek** ze zmiennych `p-value < 0.05` (co oznacza brak rozkładu normalnego), **kategorycznie zablokuj możliwość użycia korelacji Pearsona**. W takiej sytuacji jedynym dozwolonym wyborem jest zastosowanie nieparametrycznego testu **korelacji rang Spearmana**, co należy jawnie opisać i uzasadnić w tekście.

## Zakazane elementy (Anty-wzorce i wytyczne z recenzji)

- **Ocena wizualna jako jedyny dowód (Błąd Krytyczny):** Kategorycznie zabrania się oceniania normalności rozkładu wyłącznie na podstawie wykresów (np. histogramów czy Q-Q plot). Wizualna ocena z natury nie jest miarodajna i **nie może zastąpić** formalnego testu statystycznego.
- **Brak testów założeń:** Pominięcie testu normalności skutkuje niezaliczeniem. Jest on niezbędny do uruchomienia wyżej opisanego algorytmu decyzyjnego doboru metody korelacji.
- **Używanie czasu przeszłego:** Cały opis musi być redagowany w czasie teraźniejszym (np. "Filtrujemy dane", "Test wykazuje", a nie "Odfiltrowano", "Test wykazał").

## Standardy Formatowania i Kod

Zawsze dołączaj kod transformacji danych, używając estetycznych bloków o maksymalnej szerokości 80 znaków. Wyniki testu normalności możesz przypisać do zmiennych lub wypisać w tekście.

```r
# Przykład formatowania chunka z transformacją
dane_przygotowane <- zbior_oryginalny %>%
  filter(zmienna_rok == 2020) %>%
  mutate(nowa_kategoria = ifelse(wartosc >= 50, 1, 0))

# Przykład weryfikacji założeń (Algorytm decyzyjny)
shapiro.test(dane_przygotowane$badana_cecha_1)
shapiro.test(dane_przygotowane$badana_cecha_2)
```

## Przykład (Złoty standard)
> **Przygotowanie danych i weryfikacja założeń**
> 
> Zaczynamy od przygotowania zbioru danych, wyodrębniając wyłącznie obserwacje z roku 1987 za pomocą funkcji filter(). Zapewnia to jednolitość analizowanej próby historycznej.
> 
> Następnie weryfikujemy założenie o normalności rozkładu dla obu analizowanych cech, co jest niezbędne do prawidłowego doboru testu korelacji. Ponieważ poleganie wyłącznie na ocenie wizualnej nie jest miarodajne, przeprowadzamy formalny test normalności Shapiro-Wilka.
> 
> Dla zmiennej określającej wielkość populacji, test Shapiro-Wilka zwraca wartość p-value znacznie poniżej poziomu istotności α=0.05 (np. p < 0.001). Oznacza to odrzucenie hipotezy zerowej o normalności rozkładu. Zgodnie z naszym algorytmem decyzyjnym, z uwagi na potwierdzony analitycznie brak rozkładu normalnego, blokujemy użycie testu Pearsona i do dalszego badania zależności między zmiennymi wybieramy nieparametryczny test korelacji rang Spearmana.
