# Instrukcja Sekcji: 6. Wyniki (Prezentacja i Interpretacja Statystyczna)

## Cel sekcji

Przedstawienie uzyskanych wyników obliczeń, tabel oraz wykresów wraz z ich ścisłą, matematyczną i obiektywną interpretacją słowną. Sekcja ta stanowi merytoryczne serce dokumentu, w którym surowe dane liczbowe i graficzne zostają przekształcone w sformalizowane wnioski statystyczne.

## Wymagane elementy (Co musi się znaleźć)

1. **Prezentacja tabelaryczna (`kable`):** Wszystkie wyliczone statystyki opisowe oraz wyniki testów korelacji muszą zostać wyświetlone za pomocą funkcji `kable()` z pakietu `knitr` (obowiązkowe polskie podpisy `caption = "Tabela X: ..."` oraz czytelne nagłówki `col.names`).
2. **Słowna interpretacja statystyk opisowych:**
   - W przypadku wykrycia asymetrii rozkładu, obowiązkowo wskaż i skomentuj różnicę pomiędzy średnią arytmetyczną a medianą.
   - Analizując odchylenie standardowe (rozproszenie), zawsze podpieraj się i odwołuj do konkretnych wartości minimum oraz maksimum w badanej próbie.
3. **Weryfikacja wizualna (Omówienie wykresów):** Dokładnie omów kształt rozkładów widoczny na histogramach oraz jawnie wskaż obecność lub brak obserwacji odstających (outlierów) na podstawie wygenerowanych wykresów pudełkowych (`boxplot`).
4. **Prezentacja testów korelacji (Krytyczne):**
   - **Liczbowy dowód doboru metody:** Bezpośrednio przed omówieniem wyników korelacji masz absolutny obowiązek przytoczyć konkretne wartości **p-value z testu Shapiro-Wilka** dla badanych zmiennych. Musisz jawnie napisać, że to właśnie te liczby wymusiły wybór danej metody (np. testu Spearmana, gdy przynajmniej jedno p-value < 0.05).
   - Dla każdego wykonanego testu korelacji musisz jawnie i w widocznym miejscu (w tabeli lub tekście) podać wartość współczynnika korelacji (np. $\rho$ dla testu Spearmana) oraz dokładną wartość istotności statystycznej (**p-value**).
   - W tekście ciągłym stosuj poprawną notację matematyczną LaTeX (np. `$\rho = -0.52$`, `$p\text{-value} = 0.0023$`).
5. **Rygorystyczna interpretacja p-value:**
   - Pamiętaj, że wysokie p-value (powyżej poziomu istotności $\alpha = 0.05$) oznacza brak istotności statystycznej.
   - **Zasada z recenzji:** W przypadku korelacji nieistotnej statystycznie nie wolno mówić o jej istnieniu ani o jej braku – należy jasno stwierdzić, że na podstawie zebranych danych nie można z pewnością wykazać istnienia korelacji w populacji.

## Zakazane elementy (Anty-wzorce i wytyczne z recenzji)

- **Własne opinie i komentarze inżynieryjne (Błąd krytyczny):** Sekcja wynikowa służy _wyłącznie_ do przekazywania suchych, obiektywnych informacji na podstawie obliczeń. Kategorycznie zabrania się umieszczania tu własnych przemyśleń, opinii czy przekładania liczb na rzeczywistość życiową/inżynieryjną (np. tłumaczenie jak parametr `drat` wpływa na prędkość maksymalną auta na drodze). Wszystkie takie komentarze muszą znaleźć się w Podsumowaniu.
- **Ukrywanie p-value lub współczynników:** Niedopuszczalne jest stwierdzenie, że "zmienne są skorelowane" bez jawnego podania wartości liczbowych współczynnika oraz p-value, tak samo jak niedopuszczalne jest podanie metody korelacji bez uprzedniego udowodnienia jej wyboru wynikami p-value z testu Shapiro-Wilka.
- **Używanie czasu przeszłego:** Opisuj tabele i wykresy wyłącznie w czasie teraźniejszym (nie: "Mediana wyniosła", "Test wykazał"; tak: "Mediana wynosi", "Test wykazuje").

## Standardy Formatowania i Kod

Tabele generuj za pomocą czystego kodu R w chunkach, dbając o wyrównanie kolumn (`align`) oraz formatowanie liczb do określonej liczby miejsc po przecinku (np. za pomocą parametru `digits = 2`).

```r
# Przykład prawidłowego formatowania tabeli wynikowej testu
wynik_testu <- data.frame(
  Test = "Korelacja rang Spearmana",
  Wspolczynnik = test_cor$estimate,
  P_value = test_cor$p.value
)

kable(wynik_testu,
      digits = 4,
      align = "lcc",
      caption = "Wynik testu korelacji dla badanych zmiennych",
      col.names = c("Zastosowany test", "Współczynnik (rho)", "Wartość p (p-value)"))
```

## Przykład (Złoty standard)
> **Analiza korelacji: populacja a długość życia (Zbiór gapminder)**
> 
> Przed zbadaniem współzależności, ostatecznie weryfikujemy dobór metody za pomocą wyników testu normalności Shapiro-Wilka. Dla zmiennej określającej wielkość populacji test zwraca wartość p-value=0.0014, natomiast dla oczekiwanej długości życia p-value=0.1102. Ponieważ przynajmniej dla jednej z cech wartość p-value jest mniejsza od przyjętego poziomu istotności α=0.05 (co oznacza brak rozkładu normalnego), do zbadania korelacji bezwzględnie używamy nieparametrycznego testu korelacji rang Spearmana.
> 
> W celu sformalizowania obserwacji graficznych, wyliczamy współczynnik korelacji i przeprowadzamy test istotności statystycznej. Wyniki zestawione są w Tabeli 3.
> 
> **Fragment kodu**
> `# Blok generujący tabelę (w sprawozdaniu będzie tu czysta tabela kable)`
> 
> Wyliczony współczynnik korelacji rang Spearmana ($\rho$) wynosi zaledwie 0.053, co świadczy o bardzo słabej zależności monotonicznej w próbie. Kluczowa dla oceny jest wartość prawdopodobieństwa testowego, która wynosi p-value=0.5278. Ponieważ wartość ta jest znacznie wyższa od przyjętego poziomu istotności, brak jest podstaw do odrzucenia hipotezy zerowej o braku korelacji. Z uwagi na brak istotności statystycznej, na podstawie zebranych danych nie można z pewnością stwierdzić istnienia korelacji liniowej ani monotonicznej pomiędzy wielkością populacji a oczekiwaną długością życia.
