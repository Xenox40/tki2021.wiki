# Struktura #

Ze struktury skorzystamy, gdy chcemy trzymać kilka danych o podstawowych typach na raz, np. punkt

```c++
struct Point {
    int x;
    int y;
};
```

### Metody ###

Struktury mogą posiadać swoje wewnętrzne funkcje - mające dostęp do danych zmiennej, która ją odpala. 

```c++
struct Point {
    int x;
    int y;
    
    void set(int _x, int _y) {
        x = _x;
        y = _y;
    }
};
```

### Operatory ###

Można też przeciążyć (zaimplementować) operatory, np potrzebny dla sortowania `operator<`:

```c++
struct Point {
    int x;
    int y;
    
    // sortowanie najpierw po x, potem po y
    bool operator<(const Point& other) {
        if(x == other.x)
            return y < other.y;

        return x < other.x;
    }
};
```

Inny sposobem na sortowanie struktury jest napisanie funkcji (comparator), która przyjmuje jako argument 2 zmienne typu struktury i zwraca true jeśli pierwszy jest `mniejszy w sensie kolejności posortowanej` niż 2.

```c++
bool cmp(const Point& a, const Point& b) {
    if(a.x == b.x) // jestesmy poza struktura i mamy 2 obce wartosci
        return a.y < b.y;

    return a.x < b.x;
}

// gdzies nizej sortujemy
sort(vec.begin(), vec.end(), cmp);
```

### Konstruktor ###

Możemy zdefiniować jak nasza struktura ma być budowana, np podajemy jej wartości x i y na start:

```c++
struct Point {
    int x;
    int y;

    Point(const int& _x, const int& _y) {
        x = _x;
        y = _y;
    }
};
```


***

# Sortowanie #

Czasami musimy napisać własne sortowanie, np do policzenia ilości inwersji. Wtedy przydaje się algorytm `mergesort`:

```c++

vector<int> tmp(2e5 + 5); // potrzeba dodatkowa pamiec dla mergesort
long long res = 0; // ilsc inwersji

void _merge(vector<int>& arr, int beg, int mid, int end) {
    int i = beg, j = mid + 1, k = 0;

    while(i <= mid && j <= end) {
        if(arr[j] < arr[i]) {
            tmp[k++] = arr[j++];
            res += (mid - i + 1);
        }
        else {
            tmp[k++] = arr[i++];
        }
    }

    while(i <= mid) {
        tmp[k++] = arr[i++];
    }
    while(j <= end) {
        tmp[k++] = arr[j++];
    }

    for(i = 0;i < k;++i) {
        arr[beg + i] = tmp[i];
    }
}

void mergeSort(vector<int>& arr, int beg, int end) {
    if(end <= beg)
        return;

    int mid = (beg + end) / 2;
    mergeSort(arr, beg, mid);
    mergeSort(arr, mid + 1, end);
    _merge(arr, beg, mid, end);
}
```

***

# Vector #

Przykładowa implementacja dynamicznie alokowanej tablicy, która sama się rozszerza i zwęża przy zamortyzowanym koszcie O(1) czasu:

```c++
#include <bits/stdc++.h>

using namespace std;

struct VectorI {
    int* data;
    int size, capacity;

    VectorI() {
        capacity = 4;
        size = 0;
        data = new int[capacity]();
    }

    VectorI(int n) {
        capacity = 2 * n;
        size = n;
        data = new int[capacity]();
    }

    void reserve(int _cap) {
        int* tmp = new int[_cap]();

        for(int i = 0;i < size;i++) {
            tmp[i] = data[i];
        }

        capacity = _cap;

        delete[] data;
        data = tmp;
    }

    void push(int v) {
        if(size == capacity) {
            reserve(2 * capacity);
        }

        data[size++] = v;
    }

    void pop() {
        size--;

        if(size < capacity / 4) {
            reserve(max(4, capacity / 2));
        }
    }

    int back() {
        return data[size - 1];
    }

    ~VectorI() {
        delete[] data;
    }
};

int main() {
    VectorI arr;

    arr.push(1);
    arr.push(2);
    arr.push(3);
    arr.push(4);

    cout << arr.back() << endl;

    arr.push(5);

    cout << arr.back() << endl;

    arr.pop();
    arr.pop();
    arr.pop();
    arr.pop();

    cout << arr.back() << endl;

    return 0;
}
```