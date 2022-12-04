# Wyszukiwanie wzorca w tekście przy użyciu algorytmu Knutha-Morrisa-Pratta

## Zakres i cele projektu

Celem projektu była implementacja i porównanie równoległej wersji algorytmu Knutha-Morrisa-Pratta na GPU i CPU. 

## Narzędzia i technologie

Do zaimplementowania algorytmu w wersji na CPU wykorzystano język C++.
Algorytm w wersji na GPU napisano w języku C++ oraz OpenCL.

## Pomiary czasu wykonania algorytmów

Dokonano pomiarów i porównania czasu wykonania algorytmów w wersji jednowątkowej na CPU, wersji wielowątkowej na CPU i wersji na GPU.

Do testów wygenerowano 10 tekstów wejściowych poprzez podzielenie tekstu na fragmenty długości $\frac{1}{10}, \frac{2}{10} ... 1$ całego tekstu. Oznaczono je odpowiednio `text1.txt`, `text2.txt`, ..., `text10.txt`. W ten sam sposób wygenerowano 10 różnych wzorców testowych (`key1.txt`, `key2.txt`, ..., `key10.txt`).

Pełny tekst wejściowy posiadał 4047390 znaków, a pełny wzorzec 20 znaków.

### Pomiar zależności czasu wykonania od liczby znaków tekstu

Wszystkie trzy wersje programu zostały uruchomione dla jednego słowa kluczowego `key1.txt` i 10 tekstów wejściowych (od `text1.txt` do `text10.txt`). Następnie na podstawie wyników narysowano wykres zależności czasu od liczby znaków tekstu.

### Pomiar zależności czasu wykonania od liczby znaków wzorca

Wersja programu na GPU została uruchomiona dla 10 słów kluczowych (od `key1.txt` do `key10.txt`) i jednego tekstu wejściowego `text10.txt`. Następnie na podstawie wyników narysowano wykres zależności czasu od liczby znaków wzorca.

### Środowisko testowe

Program testowany był na systemie Windows 10 z 8-rdzeniowym procesorem Intel Core i7-6700HQ i procesorem graficznym NVIDIA GeForce GTX 960M. Czas wykonania algorytmu został zmierzony wykorzystując bibliotekę std::chrono::steady_clock. 

### Wyniki

Dla każdego zestawu tekstu i wzorca uruchomiono program 10 razy, a na wykresie przedstawiono średni czas.

![time-benchmarks](https://user-images.githubusercontent.com/45066751/205484022-eb62c83f-2f90-4771-8aee-f5d816f1ce8c.png)

Dla tekstu `text10.txt` oraz wzorca `key1.txt` algorytm na GPU wykonuje się 15.40 razy krócej niż w wersji wielowątkowej na CPU i 28.85 razy krócej niż w wersji jednowątkowej na CPU.


 