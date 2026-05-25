# Instrukcja Sekcji: 1. Tytuł

## Cel sekcji

Wygenerowanie precyzyjnego nagłówka dokumentu, który natychmiast informuje czytelnika o tematyce prowadzonych analiz, zastosowanych metodach oraz badanym zbiorze danych.

## Wymagane elementy (Co musi się znaleźć)

- **Zwięzłość i precyzja:** Tytuł musi być krótki, ale wyczerpująco informować o temacie sprawozdania.
- **Zakres:** Powinien wskazywać na główną metodę analityczną (np. analiza korelacji, klasyfikacja, regresja).
- **Źródło danych:** Wskazanie nazwy analizowanego zbioru danych.

## Zakazane elementy (Czego kategorycznie unikać)

- **Metafory i luźny styl:** Unikaj tytułów publicystycznych (np. "Co nam mówią dane o samochodach?").
- **Zbyt duża ogólnikowość:** Tytuł "Sprawozdanie z analizy danych" jest błędem. Musi być konkretny.
- **Rozwlekłość:** Tytuł nie jest streszczeniem; nie powinien zajmować więcej niż jednej/dwóch linijek tekstu.

## Standardy Formatowania

Jeśli generujesz pełny plik RMarkdown, tytuł powinien zostać umieszczony w bloku YAML na samym początku dokumentu w następujący sposób:

---

title: "Twój Wygenerowany Tytuł"
author: "Autor"
lang: pl

---

Jeśli generujesz sam tekst sekcji dla innego formatu, użyj nagłówka pierwszego poziomu: `# Tytuł Pracy`.

## Przykład (Złoty standard)

- **Zły tytuł:** Sprawozdanie z laboratorium o cukrzycy w R.
- **Dobry tytuł:** Klasyfikacja chorych na cukrzycę metodą drzew decyzyjnych na podstawie zbioru Pima Indians Diabetes.
