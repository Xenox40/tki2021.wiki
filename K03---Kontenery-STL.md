# Kontenery STL #

Warto znać poniższe kontenery, gdyż potrafią znacząco ułatwić nam implementacje wielu rzeczy.

## C++11 ##

Standard C++11 wprowadził wiele przydatnych rzeczy, w tym `auto`. Służy ono do domyślania się przez kompilatora typu zmiennej. Przykład:

```c++
auto n = 5; // n jest typu int
auto n = 5LL; // typ long long
auto n = 0.5; // typ double
auto n = 0.5f; // typ float
auto n; // BŁĄD - kompilator nie ma jak domyślić się typu
```

## Stos ##

Działa jak stos książek, dokładamy na górę i zdejmujemy z góry. Tzw. FILO - First Input Last Output.

```c++
stack<int> s;
s.push(x); // wrzuć na stos
s.pop(); // zdejmij ze stosu
s.top(); // zwraca ostatni element na stosie
s.size(); // wielkosc
s.empty(); // czy puste - zwraca true jeśli stos jest pusty
```

## Kolejka ##

Działa jak 'idealna' kolejka w sklepie - niestety nierealne :( - nowe osoby dochodzą na koniec, wybierane są osoby z przodu. Tzw. FIFO - First Input First Output.

```c++ 
queue<int> q;
q.push(x); // wrzuć 'x' na koniec kolejki
q.pop(); // zdejmij pierwszy element z kolejki
q.front(); // zwraca pierwszy element kolejki
q.size(); // wielkość
q.empty(); // czy puste - true, gdy kolejka jest pusta
```

## Vector ##

```c++ 
vector<int> v(wielkosc, domyslna_wartosc); // wielkość i domyślna wartość są opcjonalne
v.push_back(x) // wrzuca na koniec
v.pop_back() // zdejmuje z końca
v.back() // zwraca referencję na ostatni element
v.reserve(n) // rezerwuje pamięć na 'n' zmiennych, nie zmieniając rozmiaru
v.size() // zwraca rozmiar
v.empty() // czy puste
```

### Sortowanie vectora ###

```c++
sort(v.begin(), v.end(), cmp); // cmp - tzw. komparator, funkcja zwracająca bool, nie obowiązkowa, jeśli typ vectora ma operator `<`
```

### Iterowanie się po vectorze ###

Są różne możliwości:

1. Analogicznie jak z tablicą:

```c++
for(int i = 0;i < myvector.size();++i)
{
    cout << myvector[i] << "\n";
}
```

2. Iteratorem - iterator to specyficzny obiekt pozwalający na dostęp do elementu i zarazem elementów sąsiednich

```c++
for (std::vector<int>::iterator it = myvector.begin();it != myvector.end();++it)
    std::cout << *it << "\n";
```
Ta * jest ważna, bo iterator wskazuje na miejsce w pamięci, by dostać wartość trzeba użyć właśnie operatora *.

3. Korzystając z możliwości c++11 i iteratorów:

```c++
for(int I : myvector)
    cout << I << "\n";
```
Operator : (colon operator) oznacza tutaj przedział. Specjalnie napisałem tutaj I wielką literą, bo nie jest ono indeksem a samym elementem - a konkretniej jego kopią, jeśli chcemy zmienić element w vectorze musimy dodać *&* jak w przypadku funkcji by dostać referencje:

```c++
for(int &I : myvector)
    cin >> I;
```

Jeśli byśmy nie zastosowali referencji, nasz vector nie zawierałby liczb z wejścia.

---

## Kolejka piorytetowa ##

***WIĘKSZY/SILNIEJSZY MA ZAWSZE RACJĘ***

Kolejki priorytetowe nie sortują tak naprawdę elementów, ale zwracają je w kolejności (domyślnie nierosnącej).

```c++
priority_queue<int> q; //kolejka "sortująca" od największej
priority_queue<int, std::vector<int>, std::greater<int> > q; //kolejka "sortujaca" preferująca mniejsze wartości
// funkcje jak przy STOSIE, top() zwraca najmniejszy/największy element, tak samo jak stos nie posiada iteratora
``` 
 
## Zbiór ##

Zbiór sortuje od najmniejszej do największej i ma kilka przydatnych funkcji. Należy pamiętać, że elementy zbioru się nie powtarzają - dodając do zbioru dwie 1, w zbiorze znajdziemy tylko 1.

```c++ 
set<int> s;
s.insert(1); s.insert(1); //dodanie dwóch 1
s.size(); //zwróci 1
```
 
### Funkcje seta ###

```c++
s.insert(x) //dodaj do zbioru
(*s.begin()) //zwraca 1 element - bez gwizdki zwraca iterator na 1 element
s.erase(s.begin()); // usuwa 1 element - można usunąć dowolny
s.erase(x); // szuka a następnie usuwa wartość 'x' ze zbioru (o ile takowa jest)
s.size() // zwraca ilość elementów
s.empty() // czy puste
s.find(x) // zwraca iterator na element zawierający 'x' lub s.end() jeśli nie znaleziono
s.lower_bound(x) // zwraca iterator na element o wartości co najmniej 'x' lub s.end() jeśli takowego nie ma
s.upper_bound(x) // zwraca iterator na element pierwszy większy od 'x' lub s.end() jeśli nie znaleziono
```

### Porządek ###

Zauważmy, że set jest matematycznie posetem - zbiorem z porządkiem liniowym. Ten porządek jest określany domyślnie na podstawie operatora '<' natomiast można go zastąpić innym `obiektem porównującym` - to o tyle kluczowe, że nie chodzi już nam o funkcję, a konkretnie obiekt jakieś struktury/klasy mającej opeartor() przyjmujący 2 obiekty o typie elementów naszego seta. Przykład:

```c++

struct Point {
    int x, y;
};

struct Cmp {
    bool operator()(const Point& p1, const Point& p2) const {
        if(p1.x == p2.x) return p1.y < p2.y;

        return p1.x < p2.x;
    }
};


set<Point, Cmp> s;

```

## Multi zbiór ##
 
Jeśli chcemy mieć zbiór, który przechowuje wiele takich samych wartości to mamy multiset:

```c++
multiset<int> ms;
```

Funkcje jak wyżej z tym, że tu elementy mogą się powtarzać i:

```c++
ms.erase(x); // usunie wszystkie elementy, które mają wartość x
```

## Mapa ##

Mapa pozwala np sortować przez zliczanie duże liczby, albo służy jako słownik (`m[klucz] = wartosc`). 

```c++
map<int, int> m; // mapa int na int
m[x] = y // przypisanie jak w tablicy, mapa sama zwiększa rozmiar o 1 jeśli x to nowy nieznany dotąd klucz
m.size() // wielkość mapy
m.count(klucz) // zwraca 1 jak klucz jest w mapie, 0 jeśli go nie ma, nie dodając przy tym klucza do mapy
m[klucz] // zwraca referencje na wartość elementu o zadanym kluczu, jeśli klucza nie było w mapie dodaje go tworząc wartość dla klucza jego konstruktorem domyślnym
``` 

Kluczowy w `count(key)` jest fakt iż sprawdzenie wartości `m[key]` skończy się dodaniem nowego elementu do mapy jeśli do tej pory nie istniał co może prowadzić do przekroczenia limitu pamięci.

### Iteracja po mapie ###

Niestety nie możemy po prostu się iterować od jakiegoś 0 do n, mapa trzyma tylko te elementy które dodaliśmy do niej.

```c++
for(map<int, int>::iterator it = m.begin();it != m.end();it++)
{
    cout << *it.first << " " << *it.second; // gwiazdka wskazuje, że chodzi nam o wartość a nie adres w pamięci
}

// od c++11
for(auto I : m)
{
    cout << I.first << " " << I.second << "\n"; // tu jak w wektorze nie trzeba gwaizdek, mamy de facto parę trzymającą kopie klucza i wartości
}
```
**First** w tym przypadku oznacza klucz, a **second** oznacza wartość.

Więcej: [cppreference](https://en.cppreference.com/w/cpp/language/range-for)

### Różne typy ###

Klucze i wartości mogą mieć dowolne typy:

```c++
map<string, int> m;
m["Abc"] = 1;
m["ucze sie"] = 2;
```
 