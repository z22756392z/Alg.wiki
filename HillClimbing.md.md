作業: [[習題一：請用一種以上的方式，解決整數規劃問題 · Issue #5 · ccccourse/alg111a (github.com)](https://github.com/ccccourse/alg111a/issues/5)](https://github.com/ccccourse/alg111a/issues/5)

# 爬山演算法

```python
from ipData import *
import random
# 這是習題，請完成以下程式碼！

def f (xs,coef):
    n = min(len(xs),len(coef))
    sum = 0
    for i in range(n):
        sum += coef[i] * xs[i]
    return sum


#盡量分散
def loss_discreate(xs):
    dis_diff = 0
    dis_index = [0] * 2
    
    for i in range(len(xs)):
        for j in range(i,len(xs)):
            curDiff = xs[i] - xs[j]
            if dis_diff < curDiff: #差距最大
                dis_diff = curDiff
                dis_index = [i,j]
    return [dis_diff,dis_index]


def loss(f,xs,coefs,mxs,is_discrete,weight):
    for i in range(len(xs)):
        if xs[i] < 0:
            return -999
    for i in range(len(coefs)):
        if mxs[i] < f(xs,coefs[i]):
            return -999
    
    loss = 0
    if is_discrete == True:
        loss -= loss_discreate(xs)[0] * weight
    return loss


def HillClimbing(f,cost_fn,coefs,mxs):
    n = len(unknowns)

    offset = []
    for i in range(-1,2,2):
        for j in range(n):
            offset.append([i,j])
    # 嘗試每個組合
    mxVal = 0
    best_xs = []
    for i  in range(len(offset)):
        for j in range(len(offset)):
            curOffset = offset.copy()
            curOffset[i], curOffset[j] = curOffset[j] , curOffset[i]
            
            xs = [0] * n
            ret = 0
            # 爬山
            while(True):
                ret = f(xs,cost_fn)
                isPass = False
                #print(i,ret)
                for k  in range(len(curOffset)):
                    curXs = xs.copy()
                    curXs[curOffset[k][1]] += curOffset[k][0] * random.randint(1,3) # 隨機加-3~3
                    curRet = f(curXs,cost_fn)
                    #print(curXs,curRet)
                    if curRet > ret - loss(f,curXs,coefs,mxs,False, 5):
                        xs[curOffset[k][1]] += curOffset[k][0]
                        isPass = True
                        break
                if isPass == False:
                    break
            print(ret)
            if mxVal <= ret:
                mxVal = ret
                best_xs = xs.copy()
                
    return [best_xs,mxVal]


def main():
    [xs, ret] = HillClimbing(f,cost_fn,coefs,maxs)
    print(xs,ret)


main()
    
```

執行結果

```
C:\Users\z22756392z\Desktop\vscode\CCC\alg\alg\A2-QA\integerProgramming>python ipHillClimbing.py
204
209
211
211
224
219
250
217
238
239
209
197
203
201
216
211
240
215
234
230
206
220
217
204
201
204
242
213
241
239
204
212
214
204
202
220
259
198
235
234
211
211
219
227
201
214
244
231
234
234
212
204
220
208
209
224
237
225
236
234
246
248
246
240
235
240
209
188
213
207
218
198
206
229
223
206
188
216
212
220
241
238
236
235
229
231
202
209
215
216
238
238
239
238
239
238
211
201
209
220
[8, 22, 0, 1, 3] 259 #[xs, max]
```