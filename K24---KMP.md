# Funkcja prefikso-sufiksowa #

Szukanie wzorca w tekście

```c++
void f(const string &s, const string &w) {
    //S jest postaci $wzorzec#tekst
    P[1] = P[0] = 0;
    for(int i = 2;i < s.length();++i) {
        int t = P[i-1];
        while(t > 0 && s[t+1] != s[i])
            t = P[t];
        if(s[t+1] == s[i])
            t++;
        P[i] = t;
        if(P[i] == w.length()) {
            cout << "Mamy wzorzec, start w " << i-w.length()-w.length() << endl;
        }
    }
}
f("$aba#abacabacdabadcaadabacaba", "aba");
```