# Instrukcja Sekcji: 5. Analiza (Część analityczna)

## Cel sekcji

Przedstawienie logicznego i szczegółowego planu oraz procedur badawczych, które są wykonywane w celu uzyskania wyników. Sekcja ta opisuje strukturę doświadczenia, kolejność kroków analitycznych oraz sposób, w jaki zastosowane metody teoretyczne przekładają się na praktyczną obróbkę danych.

## Wymagane elementy (Co musi się znaleźć)

1. **Jasne wydzielenie poszczególnych analiz (Krytyczne dla czytelności):** Struktura tej sekcji musi wyraźnie separować od siebie różne etapy lub podzbiory badań (np. wyraźny podział na Część 1: Analiza parametrów technicznych pojazdów oraz Część 2: Analiza globalnych trendów demograficznych).
2. **Opis procedury badawczej:** Krok po kroku opisz, co jest robione z danymi (np. "W pierwszym kroku wyliczamy miary tendencji centralnej i rozproszenia, w kolejnym przechodzimy do weryfikacji graficznej, a proces kończymy testem korelacji").
3. **Wskazanie narzędzi i funkcji:** Wymień konkretne funkcje języka R i pakiety, które zostaną uruchomione do wykonania obliczeń (np. funkcja `cor.test()` z parametrem `method="spearman"`, funkcje `skewness()` i `kurtosis()` z pakietu `e1071`).
4. **Konsekwentny czas teraźniejszy:** Opisuj działania jako proces dziejący się teraz (np. "Wyliczamy statystyki opisowe", "Generujemy wykresy", a nie "Wyliczono", "Wygenerowano").

## Zakazane elementy (Anty-wzorce i wytyczne z recenzji)

- **Brak struktury i zlewanie tekstu (Krytyczne):** Niedopuszczalne jest pisanie tej sekcji jako jednego, długiego bloku tekstu. Brak jasnego wydzielenia analiz drastycznie zmniejsza czytelność.
- **Prezentowanie właściwych wyników i liczb:** W tej sekcji opisujemy _jak_ badamy, a nie _co_ wyszło. Nie umieszczaj tutaj tabel z wynikami, wartości p-value ani wykresów – na to miejsce jest wyłącznie w sekcji 6 (Wyniki).
- **Własne opinie i dygresje:** Zachowaj całkowity obiektywizm i chłód akademicki. Żadnych komentarzy inżynieryjnych ani interpretacji życiowych.

## Standardy Formatowania i Kod

Ta sekcja składa się głównie z tekstu strukturyzowanego za pomocą list numerowanych lub podpunktów (nagłówki `##` lub `###`), które rozdzielają poszczególne zadania badawcze. Kod R zazwyczaj nie jest tu wymagany, chyba że opisujesz niestandardowy potok przetwarzania.

## Przykład (Złoty standard)

> # Część analityczna
>
> Procedura badawcza oraz analiza statystyczna podzielona jest na dwa niezależne etapy w celu zapewnienia maksymalnej czytelności raportu.
>
> ## 1. Analiza charakterystyki technicznej pojazdów (Zbiór mtcars)
>
> W pierwszym etapie badamy strukturę zmiennych dotyczących mocy silnika oraz przełożenia tylnego mostu.
>
> - **Eksploracja numeryczna:** Za pomocą metod klasycznych wyliczamy średnią arytmetyczną, medianę oraz odchylenie standardowe. Do oceny kształtu rozkładu wykorzystujemy współczynniki skośności oraz kurtozy z pakietu `e1071`.
> - **Weryfikacja wizualna:** Dla obu zmiennych tworzymy histogramy oraz wykresy pudełkowe w celu wykrycia potencjalnych obserwacji odstających.
> - **Badanie współzależności:** Wykorzystujemy bezparametryczny test korelacji rang Spearmana (`cor.test`), aby sprawdzić siłę i kierunek związku pomiędzy parametrami.
>
> ## 2. Globalna analiza demograficzna (Zbiór gapminder)
>
> Drugi etap koncentruje się na wskaźnikach rozwoju państw w roku 1987.
>
> - **Filtracja:** Ograniczamy zbiór danych wyłącznie do wymaganego punktu czasowego.
> - **Opis statystyczny:** Wyznaczamy parametry położenia i zmienności dla liczby ludności oraz oczekiwanej długości życia.
> - **Wizualizacja i korelacja:** Z uwagi na spodziewane dysproporcje wielkościowe państw, generujemy histogramy i badamy monotoniczność relacji za pomocą testu Spearmana.
