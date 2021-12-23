# Przykład programowania dynamicznego na drzewie - zadanie Pokrycie wierzchołkowe: #

```c++
#include <bits/stdc++.h>

using namespace std;

typedef long long LL;
const int N = 5e5 + 5;

vector<vector<int>> g;
vector<LL> cost;
vector<vector<LL>> dp;
string res;

void dfs(int s, int p) {
    for(int v : g[s]) {
        if(v != p) {
            dfs(v, s);
            dp[s][0] += dp[v][1];
            dp[s][1] += min(dp[v][0], dp[v][1]);
        }
    }

    dp[s][1] += cost[s];
}

void dfs2(int s, int p, int type = 2) {
    if(type == 2 && min(dp[s][0], dp[s][1]) == dp[s][1])
        type = 1;
    if(type == 1)
        res[s - 1] = '1';

    for(int v : g[s]) {
        if(v != p) {
            if(type == 1)
                dfs2(v, s, 2);
            else
                dfs2(v, s, 1);
        }
    }
}

int main() {
    ios::sync_with_stdio(0);
    int n, a, b;
    cin >> n;

    cost.resize(n + 1);
    g.resize(n + 1);
    dp.resize(n + 1, vector<LL> (2));
    res.resize(n, '0');

    for(int i = 0;i < n;++i) {
        cin >> cost[i + 1];
    }

    for(int i = 0;i < n - 1;i++) {
        cin >> a >> b;
        g[a].push_back(b);
        g[b].push_back(a);
    }

    dfs(1, 0);
    dfs2(1, 0);

    cout << min(dp[1][0], dp[1][1]) << "\n" << res << "\n";

    return 0;
}
```