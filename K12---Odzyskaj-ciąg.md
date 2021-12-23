# Zadanie Odzyskaj ciąg - kod z zajęć #

```c++
#include<bits/stdc++.h>
using namespace std;

void solve() {
    int n, m, a , b;
    cin >> n >> m;

    vector<vector<int>> g(n + 1);
    vector<int> inDeg(n + 1);

    for(int i = 0;i < m;++i) {
        cin >> a >> b;
        --a;--b;
        g[a].push_back(b);
        inDeg[b]++;
    }

    auto bfs = [&] () {
        queue<int> q;
        int ct = 0;
        for(int i = 0;i < n;++i) {
            if(inDeg[i] == 0)
                q.push(i);
        }

        while(!q.empty()) {
            if(q.size() > 1)
                return false;

            int v = q.front();
            q.pop();
            ct++;

            for(int u : g[v]) {
                inDeg[u]--;
                if(inDeg[u] == 0)
                    q.push(u);
            }
        }

        if(ct == n)
            return true;

        return false;
    };

    if(bfs())
        cout << "TAK\n";
    else
        cout << "NIE\n";
}

int32_t main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int q;
    cin >> q;

    while(q --> 0) {
        solve();
    }
}
```