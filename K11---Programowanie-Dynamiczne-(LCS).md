# Longest Common Subsequence #

Przykładowa implementacja znajdywania i odtwarzania najdłuższego wspólnego podciągu:

```c++
#include <bits/stdc++.h>

using namespace std;

int main() {
    ios::sync_with_stdio(0);

    string s1, s2;
    cin >> s1 >> s2;

    int n = s1.size(), m = s2.size();
    vector<vector<int>> dp(n + 1, vector<int> (m + 1));

    for(int i = 0;i < n;++i) {
        for(int j = 0;j < m;++j) {
            // przepisujemy jakis poprzedni wynik
            dp[i + 1][j + 1] = max(dp[i + 1][j], dp[i][j + 1]);
            // jak sa takie same literki to bierzemy wynik bez nich i dodajemy 1
            if(s1[i] == s2[j])
                dp[i + 1][j + 1] = dp[i][j] + 1;
        }
    }

    cout << dp[n][m] << "\n";

    string res;
    while(n && m) {
        if(s1[n - 1] == s2[m - 1]) {
            res += s1[n - 1];
            --n;--m;
        }
        else if(dp[n][m - 1] > dp[n - 1][m]) {
            --m;
        }
        else
            --n;
    }

    reverse(res.begin(), res.end());
    cout << res << "\n";
    return 0;
}
```