# LCA - Lowest Common Ancestor #

Wyliczenie najniższego wspólnego przodka pozawala nam na przykład obliczyć odległość między 2 punktami w drzewie:

```c++
#include <bits/stdc++.h>

using namespace std;

const int N = 3e4 + 5;
const int K = 15;

vector<vector<int>> g(N);
vector<vector<int>> ancestor(N, vector<int> (K + 1));
vector<int> dep(N);

void dfs(int s, int p) {
    ancestor[s][0] = p;
    dep[s] = dep[p] + 1;
    for(int v : g[s]) {
        if(v != p) {
            dfs(v, s);
        }
    }
}

void make_ancestors() {
    for(int k = 1;k <= K;++k) {
        for(int i = 1;i < N;++i) {
            ancestor[i][k] = ancestor[ancestor[i][k - 1]][k - 1];
        }
    }
}

int lca(int a, int b) {
    if(dep[a] < dep[b])
        swap(a, b);

    for(int k = K;k >= 0 && dep[a] > dep[b];--k) {
        if(dep[ancestor[a][k]] >= dep[b])
            a = ancestor[a][k];
    }

    if(a == b)
        return a;


    for(int k = K;k >= 0;--k) {
        if(ancestor[a][k] != ancestor[b][k]) {
            a = ancestor[a][k];
            b = ancestor[b][k];
        }
    }

    return ancestor[a][0];
}

int main() {
    ios::sync_with_stdio(0);

    int n, q, a, b, res = 0;
    cin >> n;

    for(int i = 0;i < n - 1;++i) {
        cin >> a >> b;
        g[a].push_back(b);
        g[b].push_back(a);
    }

    dep[0] = -1;
    dfs(1, 0);
    make_ancestors();

    cin >> q;

    cin >> b;
    while(q --> 1) {
        cin >> a;
        res += dep[a] + dep[b] - 2 * dep[lca(a, b)];
        b = a;
    }

    cout << res << "\n";

    return 0;
}
```