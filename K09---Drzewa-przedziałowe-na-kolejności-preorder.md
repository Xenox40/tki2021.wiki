# Zadanie Megalopolis - kod z zajęć #

```c++
#include <bits/stdc++.h>

using namespace std;

typedef long long LL;

const int M = 1 << 20;
const int N = 3e5;


vector<vector<int>> g(N);
vector<pair<int, int>> nr(N);
vector<int> dep(N);
int tim = -1;

struct SumTree {
    vector<int> tab;

    SumTree() {
        tab.resize(2 * M);
    }

    void update(int a, int b, int v) {
        a += M;
        b += M;

        tab[a] += v;
        if(a != b)
            tab[b] += v;

        while(a / 2 != b / 2) {
            if(a % 2 == 0)
                tab[a + 1] += v;
            if(b % 2 == 1)
                tab[b - 1] += v;
            a /= 2;
            b /= 2;
        }
    }

    int query(int x) {
        x += M;
        int res = tab[x];

        while(x != 1) {
            x /= 2;
            res += tab[x];
        }

        return res;
    }

};

void dfs(int s, int p) {
    nr[s].first = ++tim;

    for(int v : g[s]) {
        if(v != p) {
            dep[v] = dep[s] + 1;
            dfs(v, s);
        }
    }

    nr[s].second = tim;
}

int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);

    SumTree tree;
    int n, q, a, b;
    char t;
    cin >> n;

    for(int i = 0;i < n - 1;++i) {
        cin >> a >> b;
        g[a].push_back(b);
        g[b].push_back(a);
    }

    dfs(1, 0);

    cin >> q;
    while(q > 0) {
        cin >> t >> a;

        if(t == 'W') {
            cout << dep[a] - tree.query(nr[a].first) << "\n";
            q--;
        }
        else {
            cin >> b;
            if(dep[a] > dep[b])
                swap(a, b);

            tree.update(nr[b].first, nr[b].second, 1);
        }
    }

    return 0;
}
```