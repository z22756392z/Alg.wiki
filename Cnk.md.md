作業:[[習題 2：請列舉所有的組合 C(n,k) 種 · Issue #9 · ccccourse/alg111a (github.com)](https://github.com/ccccourse/alg111a/issues/9)](https://github.com/ccccourse/alg111a/issues/9)

```python
def C(n,k,ret):
    if len(n) == k:
        print(n,ret)
        return 0
    if k == 0:
        print(ret)
        return 0
    tmp1 = ret.copy()
    tmp2 = ret.copy()
    tmp2.append(n[-1])
    return C(n[:len(n)-1],k,tmp1) + C(n[:len(n)-1],k-1,tmp2)

ret = []
C([1,2,3,4,5],2,ret)
```