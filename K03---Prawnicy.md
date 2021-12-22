# Zadanie Prawnicy - implementacja z zajęć #

```c++
#include <bits/stdc++.h>

using namespace std;

typedef pair<pair<int, int>, int> PII;

int main() {
    ios::sync_with_stdio(0);
    int n, k;
    cin >> n >> k;

    vector<PII> praw(n);

    for(int i = 0;i < n;++i) {
        cin >> praw[i].first.first >> praw[i].first.second;
        praw[i].second = i;
    }

    sort(praw.begin(), praw.end());

    priority_queue<int, vector<int>, greater<int>> q;
    int res = 0, resId;

    for(int i = 0;i < n;++i) {
        q.push(praw[i].first.second);
        if(q.size() > k) q.pop();

        while(!q.empty() && q.top() < praw[i].first.first)
            q.pop();

        if(q.size() == k && res < q.top() - praw[i].first.first) {
            res = q.top() - praw[i].first.first;
            resId = i;
        }
    }

    cout << res << "\n";

    vector<int> ids;

    int beg = praw[resId].first.first, end = praw[resId].first.first + res;
    for(int i = 0;i < n && k > 0;++i) {
        if(praw[i].first.first <= beg && praw[i].first.second >= end) {
            ids.push_back(praw[i].second + 1);
            k--;
        }
    }

    sort(ids.begin(), ids.end());

    for(int id : ids)
        cout << id << " ";

    cout << '\n';

    return 0;
}
```