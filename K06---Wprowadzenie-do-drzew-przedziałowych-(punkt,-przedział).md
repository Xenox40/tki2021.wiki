# Aktualizacją wartości w indeksie i zapytania o sumę #

```c++
#include <bits/stdc++.h>

using namespace std;

typedef long long LL;

const int M = 1 << 20;

struct SumTree {
    vector<LL> tab;

    SumTree() {
        tab.resize(2 * M);
    }

    LL query(int a, int b) {
        a += M;
        b += M;
        LL res = tab[a];

        if(a != b)
            res += tab[b];

        while(a / 2 != b / 2) {
            if(a % 2 == 0)
                res += tab[a + 1];
            if(b % 2 == 1)
                res += tab[b - 1];
            a /= 2;
            b /= 2;
        }

        return res;
    }

    void update(int x, int v) {
        x += M;
        tab[x] = v;

        while(x != 1) {
            x /= 2;
            tab[x] = tab[2 * x] + tab[2 * x + 1];
        }
    }

};

int main() {
    ios::sync_with_stdio(0);

    SumTree tree;
    int n, q, t, a, b;
    cin >> n >> q;

    for(int i = 0;i < n;++i) {
        cin >> a;
        tree.update(i, a);
    }

    while(q --> 0) {
        cin >> t >> a >> b;

        if(t == 1) {
            tree.update(a - 1, b);
        }
        else {
            if(b < a)
                cout << 0 << "\n";
            else
                cout << tree.query(a - 1, b - 1) << "\n";
        }
    }

    return 0;
}
```