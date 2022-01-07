# Drzewo przedział-przedział (lazy propagation) #

```c++
const int M = 1 << 20;
vector<int> lazy(2*M);
vector<LL> sumT(2*M);
vector<int> minT(2*M);

void push(int pos, LL siz) {
    lazy[2 * pos] += lazy[pos];
    sumT[2 * pos] += lazy[pos] * (siz / 2);
    minT[2 * pos] += lazy[pos];

    lazy[2 * pos + 1] += lazy[pos];
    sumT[2 * pos + 1] += lazy[pos] * (siz /2);
    minT[2 * pos + 1] += lazy[pos];

    lazy[pos] = 0;
}

void update(int pos, int beg, int en, int a, int b, LL v) {
    if(a <= beg && b >= en) {
        lazy[pos] += v;
        sumT[pos] += v * (en - beg + 1);
        minT[pos] += v;
        return;
    }

    push(pos, en - beg + 1);

    int mid = (beg + en) / 2;
    if(a <= mid)
        update(2 * pos, beg, mid, a, b, v);
    if(b > mid)
        update(2 * pos + 1, mid + 1, en, a, b, v);
    sumT[pos] = sumT[2 * pos] + sumT[2 * pos + 1] ;
    minT[pos] = min(minT[2 * pos], minT[2 * pos + 1]);
}

LL queryS(int pos, int beg, int en, int a, int b) {
    if(a <= beg && b >= en) {
        return sumT[pos];
    }

    push(pos, en - beg + 1);

    int mid = (beg + en) / 2;
    LL res = 0;
    if(a <= mid)
        res += queryS(2 * pos, beg, mid, a, b);
    if(b > mid)
        res += queryS(2 * pos + 1, mid + 1, en, a, b);
    return res;
}

int queryM(int pos, int beg, int en, int a, int b) {
    if(a <= beg && b >= en) {
        return minT[pos];
    }

    push(pos, en - beg + 1);

    int mid = (beg + en) / 2, res = 2e9;
    if(a <= mid)
        res = min(res, queryM(2 * pos, beg, mid, a, b));
    if(b > mid)
        res = min(res, queryM(2 * pos + 1, mid + 1, en, a, b));
    return res;
}
```