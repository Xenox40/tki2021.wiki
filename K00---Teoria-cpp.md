# Teoria C++ do pierwszych zajęć #

## Optymalizacja operacji wejścia-wyjścia ##

### Ten fragment ma pomóc zrozumieć wam co robią te 'magiczne' linijki, które przyspieszają wasze rozwiązania. ###

Ponieważ operacja wyświetlania rzeczy w konsoli trwa stosunkowo długo, stosuje się buforowanie. Rzeczy do wyświetlenia czekają aż się ich trochę uzbiera i potem wyświetla się je wszystkie na raz. Aby wymusić wyświetlenie tego co jest z buforze stosuje się `cout.flush()` lub `endl`, który go wywołuje. Stąd wychodzą pułapki przy debugowaniu:
* czasami się zastanawiamy czemu się coś nie wyświetla, a być może problem jest gdzieś dalej, a nasz tekst czeka w buforze. Potem program się wywala i nie bufor nie zdąży się opróżnić. Wszystkie 'debugi' warto kończyć `endl`
* czasem przez losowe momenty wypisywania miesza nam się to co wpisujemy z tym co nasz program wypisuje
* w przypadku wyświetlania wielu linii wyjścia w zadaniach warto korzystać z `\n` zamiast `endl`, aby za każdym razie nie czyścić bufora
---

Jako, że domyślnie operacja `cin` czyści bufor wyjścia (wywołuje `cout.flush()`), jeśli naprzemiennie będziemy wczytywać i wypisywać rzeczy warto wyłączyć te funkcję: `cin.tie(nullptr)`.

Należy jednak pamiętać, że wtedy rzeczy będą wypisywać się z opóźnieniem, dla zadanek to nie przeszkoda, ale nie nadaje się do programów interaktywnych.

> Once std::cin is constructed, std::cin.tie() returns &std::cout, and likewise, std::wcin.tie() returns &std::wcout. This means that any formatted input operation on std::cin forces a call to std::cout.flush() if any characters are pending for output. 
[Źródło](https://en.cppreference.com/w/cpp/io/cin)

---

Poniższa linijka wyłącza synchronizacje między strumieniami z C++ (iostream - cout, cin) a funkcjami IO z C (stdio - scanf, printf). Po jej zastosowaniu nie należy korzystać z cstdio oraz nie korzystać z iostream z wielu wątków jednocześnie.

```c++
ios::sync_with_stdio(false);
```

>By default, all eight standard C++ streams are synchronized with their respective C streams.

>In practice, this means that the C++ and the C streams use the same buffer, and therefore, can be mixed freely. In addition, synchronized C++ streams are guaranteed to be thread-safe (individual characters output from multiple threads may interleave, but no data races occur)

>If the synchronization is turned off, the C++ standard streams are allowed to buffer their I/O independently, which may be considerably faster in some cases.

>It is implementation-defined if this function has any effect if called after some I/O occurred on the standard stream. 
[Źródło](https://en.cppreference.com/w/cpp/io/ios_base/sync_with_stdio)

---

Ponieważ `endl` prócz znaku końca linii wywołuje `cout.flush()`, zalecam stosować `'\n'`.

> Inserts a newline character into the output sequence os and flushes it as if by calling os.put(os.widen('\n')) followed by os.flush().
[Źródło](https://en.cppreference.com/w/cpp/io/manip/endl)

---

## Stałe ##

Zwykle wyróżnia się jedynie `hard-coded values`, czyli konkretne przypisane wartości. Wyróżnia się się np pisząc wszystko wielkimi literami lub jak tytuł:

```c++
int MAXN = 1e6; // wersja UPPER_CASE
int MaxN = 1e6; // wersja stosowana w C#, tzw. TitleCase
```

Inne stałe zapisujemy normalnie, np stałe referencje:

```c++
void f(const vector<int> &vec) {}
```

---

## Typedef ##

`typedef` przypisuje nazwę alternatywną dla istniejącego typu:

```c++
typedef long long ll; // ll od teraz też oznacza long long
typedef pair<int, pair<int, int> > pipii;
``` 

---
 
## Notacja naukowa ##

Notacja naukowa to zapis a***e***b, co oznacza `a * 10^b`.

```c++
int x = 1e6 // x = 1000 000
int x = 3e4 // x = 30 000
```

Należy pamiętać, że notacja naukowa to typ **double**. Nie należy robić czegoś takiego:
```c++
int a[1e6] // Błąd - rozmiar tablicy nie może być typu double
```

---

## Przesunięcia bitowe ##

* `<<` - przesunięcie bitowe w lewo, dodaje zera na koniec liczby w postaci dwójkowej `x << 1 = 2*x`
* `>>` - przesunięcie bitowe w prawo, kasuje ostatnie liczby zapisu bitowego `x >> 1 = x/2`


```c++
int x = 1<<4 // x = 16 = 2^4
int x = 1<<10 // x = 1024 = 2^10
```

---

## 'Magiczna' biblioteczka

```c++
#include <bits/stdc++.h>
``` 
Dodaje praktycznie wszystkie potrzebne wam do zadań biblioteki. Zabiera to jednak pamięć, więc jakby wam kiedyś wyskakiwały limity pamięci to usunięcie tego jest jakimś sposobem optymalizacji.

---

## Sortowanie ##

### Sortowanie klasycznych tablic ###

Gdy chcemy posortować coś niemalejąco możemy skorzystać z funkcji `std::sort` z biblioteki `algorithm`:

```c++
sort(tab, tab+n); //sortuje tablice wielkości n
sort(vec.begin(), vec.end()); // sortuje wektor
```

Gdy chcemy posortować tablice intów nierosnąco:
```c++
sort(tab, tab+n, greater<int>());
```

Słowo kluczowe `greater` będzie naszym komparatorem (czymś co porównuje) i będzie decydować czy coś ma być wcześniej czy dalej w posortowanej tablicy. Możemy też tworzyć własne komparatory. Odpowiednikiem `greater` byłoby:
```c++
bool cmp(const int &a, const int &b)
{
    return a > b;
}

sort(tab, tab + n, cmp);
```

### Sortowanie wektora struktur ###

Nasz komparator musi zdecydować co jest wcześniej dla dowolnego zestawu danych. Powinien zwracać:
* `true` jeśli podane elementy są już w dobrej kolejności
* `false` jeśli należy odwrócić kolejność elementów

```c++
struct Event {
    int type;
    int pos;
    int id;
};
 
vector<Event> events;

// Sortujemy najpierw po pozycji eventu, jeśli jest taka sama to po typie eventu, ostatecznie po id
bool cmp(const Event &e1, const Event &e2) {
    if(e1.pos == e2.pos) {
        if(e1.type == e2.type) {
            return e1.id < e2.id;
        }

        return e1.type < e2.type;
    }

    return e1.pos < e2.pos;
}
 
sort(events.begin(), events.end(), cmp);
```

