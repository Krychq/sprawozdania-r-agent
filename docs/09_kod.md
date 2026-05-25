# Instrukcja Sekcji: 9. Kod (Załącznik)

## Cel sekcji

Dostarczenie pełnego, czystego i powtarzalnego skryptu R, który posłużył do wygenerowania wszystkich wyników, tabel i wykresów w sprawozdaniu. Umożliwia to recenzentowi lub prowadzącemu dokładną weryfikację poprawności technicznej wykonanych obliczeń.

## Wymagane elementy (Co musi się znaleźć)

1. **Całościowy skrypt R:** Zebranie całego kodu użytego w poprzednich sekcjach w jeden, duży blok (chunk) na samym końcu dokumentu.
2. **Komentarze (`#`):** Kod musi być logicznie podzielony komentarzami, które wyjaśniają poszczególne etapy analizy (np. `# Ładowanie danych`, `# Test normalności`, `# Korelacja`).
3. **Parametry bloku kodu (Krytyczne):** Chunk ten ma służyć wyłącznie do wglądu – nie może ponownie generować wyników, aby nie dublować raportu. Musi zawierać parametry `eval=FALSE` oraz `echo=TRUE`.

## Zakazane elementy (Anty-wzorce i wytyczne techniczne)

- **Wychodzenie poza margines (Błąd krytyczny przy PDF):** Żadna linijka kodu nie może przekraczać 80 znaków. Jeśli używasz długiej funkcji (np. `data.frame()` lub `kable()`), obowiązkowo łam linię po przecinku. Niezastosowanie się do tego zniszczy formatowanie pliku PDF.
- **Dublowanie zmiennych:** Kod ma być ułożony sekwencyjnie. Upewnij się, że zachowany jest logiczny potok (od załadowania pakietów, przez preprocessing, aż po analizę).

## Standardy Formatowania i Kod

Sekcja składa się z nagłówka i pojedynczego, dużego bloku RMarkdown.

````markdown
# Kod

```{r full-code-appendix, eval=FALSE, echo=TRUE}
# =========================================================
# PAKIETY I USTAWIENIA WSTĘPNE
# =========================================================
library(dplyr)
library(knitr)
library(e1071)

# =========================================================
# PRZYGOTOWANIE DANYCH
# =========================================================
dane_czyste <- zbiory_surowe %>%
  filter(wiek > 18) %>%
  mutate(kategoria = ifelse(wynik > 50, 1, 0))

# =========================================================
# WYNIKI I KORELACJA
# =========================================================
# Wymuszenie złamania długiej linii dla ochrony marginesu PDF
wynik_testu <- cor.test(
  dane_czyste$zmienna_x,
  dane_czyste$zmienna_y,
  method = "spearman"
)
```
````

```

## Przykład (Złoty standard)
*(Brak przykładu tekstowego, referencją jest prawidłowo sformatowany blok kodu powyżej, złamany na odpowiedniej długości).*
```
