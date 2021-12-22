# Zadanie Strajki - kod z zajęć #

```c++
#include <bits/stdc++.h>

using namespace std;

const int N = 5e5 + 5;

vector<vector<int>> g(N);
vector<int> parent(N);
vector<int> sizes(N);
vector<bool> isBlocked(N);

void dfs(int s, int p) {
    parent[s] = p;
    for(int v : g[s]) {
        if(v != p) {
            dfs(v, s);
            ++sizes[s];
        }
    }
}

int main() {
    ios::sync_with_stdio(0);

    int n, q, a, b, res = 1;
    cin >> n;

    for(int i = 0;i < n - 1;++i) {
        cin >> a >> b;
        g[a].push_back(b);
        g[b].push_back(a);
    }

    dfs(1, 0);
    isBlocked[0] = true;

    cin >> q;

    while(q --> 0) {
        cin >> a;
        if(a > 0) {
            res += sizes[a];
            isBlocked[a] = true;
            sizes[parent[a]]--;
            if(isBlocked[parent[a]])
                --res;
        }
        else {
            a = -a;
            res -= sizes[a];
            isBlocked[a] = false;
            sizes[parent[a]]++;
            if(isBlocked[parent[a]])
                ++res;
        }

        cout << res << "\n";
    }

    return 0;
}
```