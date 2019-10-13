```
// return the first equal or less
static int binary_search_l(int val, int l, int r) {
        if (r == l) {
            return l;
        }
        int cur = (r - l) / 2 + l;

        if (val <= numbers[cur]) {
            return binary_search_l(val, l, cur);
        }
        return binary_search_l(val, cur + 1, r);
}
```

```
//return the first greater than val
static int binary_search_r(int val, int l, int r) {
        if (r == l) {
            return l;
        }
        int cur = (r - l) / 2 + l;

        if (val < numbers[cur]) {
            return binary_search_r(val, l, cur);
        }
        return binary_search_r(val, cur + 1, r);
    }

//be careful with corner cases, you can add something from the right side, to eliminate them
```