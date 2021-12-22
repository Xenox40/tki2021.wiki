# Zadanie Spacer - kod z zajęć #
```c++
#include <bits/stdc++.h>

using namespace std;

typedef long long LL;
typedef pair<int, int> PII;

const int N = 5e5 + 5;
const int K = 19;

vector<vector<PII>> g(N);
vector<vector<int>> ancestor(N, vector<int> (K + 1));
vector<vector<int>> mins(N, vector<int> (K + 1, 2e9));
vector<int> dep(N);

void dfs(int s, int p) {
    ancestor[s][0] = p;
    dep[s] = dep[p] + 1;
    for(PII I : g[s]) {
        int v = I.first;
        int c = I.second;
        if(v != p) {
            dfs(v, s);
            mins[v][0] = c;
        }
    }
}

void make_ancestors() {
    for(int k = 1;k <= K;++k) {
        for(int i = 1;i < N;++i) {
            ancestor[i][k] = ancestor[ancestor[i][k - 1]][k - 1];
            mins[i][k] = min(mins[i][k - 1], mins[ancestor[i][k - 1]][k - 1]);
        }
    }
}

int lca(int a, int b) {
    int res = 2e9;
    if(dep[a] < dep[b])
        swap(a, b);

    for(int k = K;k >= 0 && dep[a] > dep[b];--k) {
        if(dep[ancestor[a][k]] >= dep[b]) {
            res = min(res, mins[a][k]);
            a = ancestor[a][k];
        }
    }

    if(a == b)
        return res;

    for(int k = K;k >= 0;--k) {
        if(ancestor[a][k] != ancestor[b][k]) {
            res = min(res, mins[a][k]);
            res = min(res, mins[b][k]);

            a = ancestor[a][k];
            b = ancestor[b][k];
        }
    }

    res = min(res, mins[a][0]);
    res = min(res, mins[b][0]);

    return res;
}

int main() {
    ios::sync_with_stdio(0);

    int n, q, a, b, c;
    cin >> n >> q;

    for(int i = 0;i < n - 1;++i) {
        cin >> a >> b >> c;
        g[a].push_back({b, c});
        g[b].push_back({a, c});
    }

    dep[0] = -1;
    dfs(1, 0);
    make_ancestors();

    while(q --> 0) {
        cin >> a >> b;
        cout << lca(a, b) << "\n";
    }


    return 0;
}
```