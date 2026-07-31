# 🔢 NumPy — Core Array Fundamentals

A from-scratch walkthrough of NumPy's core mechanics — the foundation Pandas itself is built on.

## What's inside
- **Array creation & attributes:** `shape`, `ndim`, `size`, `dtype`
- **Indexing & slicing:** 1D/2D access, comma-based multi-dimensional indexing
- **Boolean indexing (filtering):** combining conditions with `&`, `|`, `~`
- **Reshaping:** `reshape()`, `flatten()`, transpose (`.T`)
- **Vectorized arithmetic:** element-wise operations, no loops needed
- **Ufuncs:** `sqrt`, `exp`, `log`, `abs`, `round`
- **Aggregations:** `sum`, `mean`, `std`, `var`, `min`/`max`, `argmin`/`argmax`, and the `axis=0` vs `axis=1` distinction
- **Sorting:** `sort()` vs `argsort()`
- **Combining & splitting:** `concatenate`, `stack`, `vstack`, `hstack`, `split`
- **Missing values:** `isnan()`, `nanmean()`, `nansum()`
- **Randomness & reproducibility:** `np.random.seed()`, `rand`, `randn`, `randint`, `choice`, `shuffle`
- **References vs copies:** why `b = a` shares memory with `a`, and why `.copy()` doesn't
- **Comparison:** `np.array_equal()` vs `np.allclose()` for floating-point safety
- **Conditional logic without loops:** `np.where()`

## Key takeaway
NumPy's speed comes from vectorization — operations apply to whole arrays at once instead of looping element by element. Understanding `axis` and memory-sharing (view vs copy) here directly explains a lot of "confusing" Pandas behavior later.

## Tools
Python, NumPy
