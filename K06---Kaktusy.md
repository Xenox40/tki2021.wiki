# Zadanie Kaktusy - kod z zajęć #

```c++ 
#include <bits/stdc++.h>

using namespace std;

typedef long long LL;

const int M = 1 << 20;

struct MinTree {
    vector<LL> tab;

    MinTree() {
        tab.resize(2 * M, 1e18);
    }

    LL query(int a, int b) {
        a += M;
        b += M;
        LL res = tab[a];

        if(a != b)
            res = min(res, tab[b]);

        while(a / 2 != b / 2) {
            if(a % 2 == 0)
                res = min(res, tab[a + 1]);
            if(b % 2 == 1)
                res = min(res, tab[b - 1]);
            a /= 2;
            b /= 2;
        }

        return res;
    }

    void update(int x, LL v) {
        x += M;
        tab[x] = v;

        while(x != 1) {
            x /= 2;
            tab[x] = min(tab[2 * x], tab[2 * x + 1]);
        }
    }

};

int main() {
    ios::sync_with_stdio(0);

    MinTree tree;
    int n, k;
    cin >> n >> k;

    vector<LL> wyn(n + 2);
    vector<LL> tab(n + 2);

    for(int i = 1;i <= n;++i)
        cin >> tab[i];

    for(int i = 1;i <= k;++i) {
        wyn[i] = tab[i];
        tree.update(i, wyn[i]);
    }

    for(int i = k + 1;i <= n + 1;++i) {
        wyn[i] = tree.query(i - k, i - 1) + tab[i];
        tree.update(i, wyn[i]);
    }

    cout << wyn[n + 1] << "\n";

    return 0;
}
```