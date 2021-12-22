# Wprowadzenie do teorii grafów #

## Definicja ##

Graf definiujemy jako parę uporządkowaną G = (V, E), gdzie V to zbiór (wierzchołków), a E zbiór par elementów zbioru V (krawędzie).

### Interpretacja graficzna ###

Często graf przedstawiamy za pomocą węzłów i kresek. Często będziemy reprezentować mapę miasta/kraju za pomocą grafu, gdzie węzły to skrzyżowania/miasta, a krawędzie to drogi.

## Implementacja ##

Najczęściej będziemy trzymać graf jako tablicę list sąsiadów danych wierzchołków, np. ```vector<vector<int>> graf(ilosc_wierzcholkow);```.

### Dodawanie nowej krawędzi (a, b) ###

```c++
graf[a].push_back(b);
```

Jeśli krawędź ma być nieskierowana - droga dwukierunkowa:

```c++
graf[a].push_back(b);
graf[b].push_back(a);
```


## Przeszukiwanie grafu w głąb (DFS) ##

Będziemy chcieli odwiedzić każdy wierzchołek w grafie dokładnie raz. Gdy natrafiamy na nowy wierzchołek od razu do niego wchodzimy

### Wersja rekurencyjna:  ###

```c++
void dfs(int s) {
    visited[s] = true; // oznaczamy wierzchołek jako odwiedzony
    for(auto I : g[s]) { // przechodzimy po wszystkich sąsiadach
        if(!visited[I]) { // jeśli jeszcze nie odwiedziliśmy jakiegoś sąsiada
            dfs(I); // wywołujemy się rekurencyjnie na nowym wierzchołku
        }
    }
}
```

Zauważmy, że potrzebujemy wiedzieć czy już nie odwiedziliśmy kiedyś jakiegoś wierzchołka, do tego potrzebna jest nam tablica visited.

### Wersja iteracyjna - stos ###

Możemy też użyć stosu

```c++
void dfs(int s) {
    stack<int> cur;
    cur.push(s);
    visited[s] = true;
    while(!cur.empty()) {
        s = cur.top();
        cur.pop();
        for(auto I : g[s]) { // przechodzimy po wszystkich sąsiadach
            if(!visited[I]) { // jeśli jeszcze nie odwiedziliśmy jakiegoś sąsiada
                cur.push(I); // wrzucamy go na stos
                visited[I] = true;
            }
        }
    }
}
```

## Przeszukiwanie grafu wszerz (BFS) ##

Będziemy chcieli odwiedzić każdy wierzchołek w grafie dokładnie raz. Gdy natrafiamy na nowy wierzchołek wrzucamy go do kolejki. Tym samym utrzymujemy rosnące odległości.

### Wersja iteracyjna:  ###

```c++

vector<int> dist(N);

void bfs(int s) {
    queue<int> cur;
    cur.push(s);
    dist[s] = 0;
    visited[s] = true;

    while(!cur.empty()) {
        s = cur.front();
        cur.pop();
        for(auto I : g[s]) { // przechodzimy po wszystkich sąsiadach
            if(!visited[I]) { // jeśli jeszcze nie odwiedziliśmy jakiegoś sąsiada
                cur.push(I); // wrzucamy go do kolejki
                visited[I] = true; // ustawimy, że już mamy do niego drogę
                dist[I] = dist[s] + 1; // dystans do niego to dystans do nas + 1
            }
        }
    }
}
```
