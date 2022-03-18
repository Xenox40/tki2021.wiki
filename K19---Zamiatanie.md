# Przykladowa implementacja techniki zamiatania - tu punkty w prostokatach #

```c++
#include <bits/stdc++.h>

using namespace std;

const int N = 1e6;

struct Point {
    int x, y;
};


struct Event {
    int type; //0 - rectangle starts, 1 - point, 2 - rectangle ends
    Point st, en;

    bool operator<(const Event &p) {
        if(st.x == p.st.x) {
            if(type == p.type)
                return st.y < p.st.y;
            return type < p.type;
        }
        return st.x < p.st.x;
    }
};

const int M = 1 << 20;
int t[2*M];

int query(int a) {
    a += M;
    int res = 0;
    while(a != 0) {
        res += t[a];
        a /= 2; // a >>= 1;
    }
    return res;
}

void insert(int a, int b, int v) {
    a += M;
    b += M;

    t[a] += v;
    if(a != b)
        t[b] += v;

    while(a/2 != b/2) {
        if(a%2 == 0) t[a+1] += v; //if((a&1) == 0)
        if(b%2 == 1) t[b-1] += v;
        a /= 2;
        b /= 2;
    }
}


int main()
{
    int n, m, x1, x2, y1, y2;
    cin >> n >> m;

    vector<Event> events(n+n+m);

    for(int i = 0;i < n;++i) {
        cin >> x1 >> y1 >> x2 >> y2;

        events[2*i].type = 0;
        events[2*i].st = {x1, y1};
        events[2*i].en = {x1, y2};

        events[2*i+1].type = 2;
        events[2*i+1].st = {x2, y1};
        events[2*i+1].en = {x2, y2};

    }

    for(int i = 0;i < m;++i) {
        cin >> x1 >> y1;

        events[n+n+i].type = 1;
        events[n+n+i].st = {x1, y1};
    }

    sort(events.begin(), events.end());

    int res = 0;

    for(Event e : events) {
        cout << e.type << " " << e.st.y << " " << e.en.y << endl;
        if(e.type == 0) {
            insert(e.st.y, e.en.y, 1);
        }
        else if(e.type == 1) {
            res += query(e.st.y);
            cout << query(e.st.y) << endl;
        }
        else {
            insert(e.st.y, e.en.y, -1);
        }
    }

    cout << res << endl;

    return 0;
}
```