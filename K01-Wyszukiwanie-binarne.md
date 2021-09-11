# Wyszukiwanie binarne #

## Zarys problemu ##

Mamy daną posortowaną tablicę i chcemy znaleźć szukaną wartość, bądź stwierdzić, że jej nie ma w tablicy - zwrócić jej rozmiar. 

## Wyszukiwanie liniowe ##

Oczywistym rozwiązaniem problemu wyszukania czegoś w tablicy jest sprawdzenie wszystkich elementów po kolei:

```c++
bool findIndex(int value) {
    for(int i = 0;i < n;++i) {
        if(a[i] == value)
            return i;
    }
    return n;
}
```

## Podstawowe wyszukiwanie binarne ##

### Idea ###

Wyszukiwanie binarne wykorzystuje technikę ***dziel i zwyciężaj*** do optymalizacji przeszukiwania posortowanych danych.
Gdy szukamy kontaktu w telefonie lub hasła w słowniku to nie przeglądamy po kolei każdego wpisu, ale znając kolejność alfabetu staramy się 'wstrzelić' w szukaną frazę. Spróbujemy na podstawie tej techniki utworzyć nasz algorytm. 

### Losowość? ###

Nasze zadanie sprowadza się do ustalenia kolejności sprawdzania elementów. Przy okazji chcemy wykorzystać fakt, że dane są posortowane, co znaczy, że jeśli nie trafimy na szukaną wartość, to przynajmniej dowiemy się czy mamy jej szukać wśród elementów 'mniejszych' czy 'większych'. Jest więc opcja by losować element do sprawdzenia, jak jest za mały to wszystkie mniejsze też możemy odrzucić, analogicznie jak jest za duży. Jeżeli dopisze nam szczęście dostaniemy wynik po kilku próbach. Niestety możemy mieć też pecha i takich strzałów może być równie dużo jak sprawdzanie wszystkiego po kolei.

### Dzielenie na pół ###

Zamiast liczyć na łut szczęścia, skupmy się na pesymistycznym przypadku. Każdy wybór dzieli nam przedział szukany na 2, np:
* tablica `3 5 8 13 21`
* jeśli wybieramy do sprawdzenia *5* to pesymistycznie zostanie nam szukanie w zbiorze `8 13 21`
* jeśli wybierzemy *13* to może nam zostać zbiór `3 5 8`

Wynika stąd, że najlepiej jest wybierać element na *środku* i pozbywać się tym samym co najmniej rozmiar/2 elementów.

---

### Przykładowa implementacja ###

```c++
bool findIndex(int value) {
    int minR = 0, maxR = n-1, res = n;

    while(minR <= maxR) {
        mid = (minR+maxR)/2;
        if(a[mid] == value)
            res = mid;
        if(value <= a[mid]) {
            maxR = mid-1;
        }
        else {
            minR = mid+1;
        }
    }
    return res;
}
```

Przy okazji powyższa implementacja znajduje pierwszy element równy value (jeśli jest ich kilka) - tzw. `lower bound`. Jeśli chcemy znaleźć element pierwszy większy od danego *value* - tzw. `upper bound` to:  

```c++
bool findIndex(int value) {
    int minR = 0, maxR = n-1, res = n-1; // n-1 by przy return zwrócić n w razie braku elementu większego 

    while(minR <= maxR) {
        mid = (minR+maxR)/2;
        if(a[mid] == value)
            res = mid;
        if(value < a[mid]) {
            maxR = mid-1;
        }
        else {
            minR = mid+1;
        }
    }
    return res+1;  // res będzie ostatnim elementem równym, więc pierwszy większy to res+1
}
```

***

# Szykanie binarne po wyniku #

Zauważmy, że możemy tak przeszukiwać dowolne zbiory z zadanym porządkiem. Jeśli mamy zadaną monotoniczną funkcję f, to możemy szukać jej wartości robiąc binsearch po jej argumentach. Warto wtedy odseparować wykonanie funkcji f od samego czytania, dzięki temu kod będzie czytelniejszy. 

## Przykładowe użycie tej techniki w zadaniu "Deski" ##

```c++
#include <bits/stdc++.h>

using namespace std;

bool check(int limit, const vector<pair<int, int>>& deski, const vector<int>& gwo) {
    vector<int> zlicz(1e6 + 5);

    for(int i = 0;i <= limit;++i)
        zlicz[gwo[i]]++;

    for(int i = 1;i < zlicz.size();++i) {
        zlicz[i] += zlicz[i - 1];
    }

    for(int i = 0;i < deski.size();++i) {
        if(zlicz[deski[i].second] - zlicz[deski[i].first - 1] == 0)
            return false;
    }

    return true;
}

int main() {
    ios::sync_with_stdio(false);
    int n, m;

    cin >> n >> m;

    vector<pair<int, int>> deski(n);
    vector<int> gwo(m);

    for(int i = 0;i < n;++i) {
        cin >> deski[i].first >> deski[i].second;
    }
    for(int i = 0;i < m;++i) {
        cin >> gwo[i];
    }

    int L = 0, R = m - 1, res = 0;

    while(L <= R) {
        int mid = (L + R) / 2;

        if(check(mid, deski, gwo)) {
            res = mid + 1;
            R = mid - 1;
        }
        else {
            L = mid + 1;
        }
    }

    cout << res << "\n";

    return 0;
}
```


***


# Inne zastosowania techniki #

Co jeśli posortowaną tablice przesuniemy cyklicznie o jakąś wartość k. Np:

`1 3 4 6 6 10` -> `6 10 1 3 4 6`

Czy wtedy również możemy wykorzystać technikę wyszukiwania binarnego do szukania elementów?

## Wyszukiwanie ternarne ##

Co jeśli nasza funkcja f nie jest monotoniczna, a bardziej przypomina przebiegiem funkcję kwadratową. Czy da się wykorzystać technikę dziel i zwyciężaj do znalezienia minimum/maximum takie funkcji?
