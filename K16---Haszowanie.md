# Przykładowa implementacja haszowania #

```c++
#include <bits/stdc++.h>

using namespace std;

typedef long long LL;
typedef pair<int, int> PII;
const int N = 1e6;

const LL BASE = 27;
const LL MOD = 1e9 + 696969;

LL sHash[N];
LL pow27[N];

LL calcHash(string s) {
    LL hash = 0;

    for(char I : s) {
        hash *= BASE;
        hash += I-'a'+1;
        hash %= MOD;
    }

    return hash;
}

LL SubstringHash(int a, int b) {
	return sufHash[a]-sufHash[b+1]*pwr27[b+1-a];
}

int main() {
    string w, s;
    cin >> w >> s;

    pow27[0] = 1;
    for(int i = 1;i < N;++i) {
        pow27[i] = pow27[i-1]*BASE % MOD;
    }

    LL res = 0;

    sHash[0] = calcHash(s.substr(0, w.length()));

    for(unsigned int i = 1;i <= s.length()-w.length();++i) {
        sHash[i] = sHash[i-1] - ((s[i-1]-'a'+1) * pow27[w.length()-1]) + MOD % MOD;
        sHash[i] *= BASE;
        sHash[i] += s[i+w.length()-1] - 'a' + 1;
        sHash[i] %= MOD;
    }

    vector<int> per(w.length());
    for(int i = 0;i < w.length();++i)
        per[i] = i;

    do {
        string w2 = w;

        for(int i = 0;i < w.length();++i) {
            w2[i] = w[per[i]];
        }
        cout << w2 << endl;

        LL wHash = calcHash(w2);
        for(int i = 0;i <= s.length()-w.length();++i)
            if(wHash == sHash[i])
                res++;

    } while(next_permutation(per.begin(), per.end()));

    cout << res << "\n";

    return 0;
}
```