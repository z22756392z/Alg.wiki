期中作業([[期中專案與報告 · Issue #6 · ccccourse/alg111a (github.com)](https://github.com/ccccourse/alg111a/issues/6)](https://github.com/ccccourse/alg111a/issues/6))

3.其他：自行尋找問題 （例如 Leetcode 或 CPE 上的問題），請註明問題來源。

[[Maximum Length of a Concatenated String with Unique Characters - LeetCode](https://leetcode.com/problems/maximum-length-of-a-concatenated-string-with-unique-characters/submissions/829256826/)](https://leetcode.com/problems/maximum-length-of-a-concatenated-string-with-unique-characters/submissions/829256826/)

## 參考

[[08a-enumerate/04-combination/allCombination.py · master · cccnqu111 / 陳鍾誠的《演算法》課程 -- 111 學年上學期 · GitLab](https://gitlab.com/cccnqu111/alg/-/blob/master/08a-enumerate/04-combination/allCombination.py)](https://gitlab.com/cccnqu111/alg/-/blob/master/08a-enumerate/04-combination/allCombination.py)

[[Maximum Length of a Concatenated String with Unique Characters - LeetCode](https://leetcode.com/problems/maximum-length-of-a-concatenated-string-with-unique-characters/solutions/414172/python-c-java-set-solution/?orderBy=most_votes)](https://leetcode.com/problems/maximum-length-of-a-concatenated-string-with-unique-characters/solutions/414172/python-c-java-set-solution/?orderBy=most_votes)

## 題目

You are given an array of strings `arr`. A string `s` is formed by the **concatenation** of a **subsequence** of `arr` that has **unique characters**.

Return *the **maximum** possible length* of `s`.

A **subsequence** is an array that can be derived from another array by deleting some or no elements without changing the order of the remaining elements.

你得到一個字符串數組`arr`。 字符串 `s` 由具有**唯一字符**的`arr`的**子序列**的**連接**形成。 返回 `s` 的**最大**可能長度*。 **subsequence** 是一個數組，可以通過刪除某些元素或不刪除元素而不改變剩餘元素的順序從另一個數組派生。

**Example 1:**

```
Input: arr = ["un","iq","ue"]
Output: 4
Explanation: All the valid concatenations are:
- ""
- "un"
- "iq"
- "ue"
- "uniq" ("un" + "iq")
- "ique" ("iq" + "ue")
Maximum length is 4.
```

**Example 2:**

```
Input: arr = ["cha","r","act","ers"]
Output: 6
Explanation: Possible longest valid concatenations are "chaers" ("cha" + "ers") and "acters" ("act" + "ers").
```

**Example 3:**

```
Input: arr = ["abcdefghijklmnopqrstuvwxyz"]
Output: 26
Explanation: The only string in arr has all 26 characters.
```

 

**Constraints:**

- `1 <= arr.length <= 16`
- `1 <= arr[i].length <= 26`
- `arr[i]` contains only lowercase English letters.



## 解題

#### 方法一: 暴力法

參考:[[08a-enumerate/04-combination/allCombination.py · master · cccnqu111 / 陳鍾誠的《演算法》課程 -- 111 學年上學期 · GitLab](https://gitlab.com/cccnqu111/alg/-/blob/master/08a-enumerate/04-combination/allCombination.py)](https://gitlab.com/cccnqu111/alg/-/blob/master/08a-enumerate/04-combination/allCombination.py)

將字符串數組`arr` 每個組合嘗試過，在把不符合(有重複字元的字串)的組合過濾

依照**Example 1**的側資

`un`，`iq`，`ue`  每個字串都有選擇與不選擇的兩個選項， `un` 選擇 加入 `choice`中 ，`un`不選擇 直接到下個字串， 選擇過 `un`的 又有選擇`iq` 加入 與不加入 `choice` 的選擇.....。

![image-20221024210730949](https://github.com/z22756392z/Alg/blob/main/brute_force.png)

時間複雜度: O(2^n)

```c++
	int maxLength(vector<string>& arr) {
        vector<string> choice;
        return combination(arr.size()-1, arr, choice);
    }

    int combination(int n, vector<string>& arr, vector<string>& choice){
        set<char> s;
        int cunt = 0;
        for(int i = 0 ; i < choice.size() ; i++){
            for(int j = 0 ; j < choice[i].size(); j++){
                //cout << choice[i][j];
                if(s.count(choice[i][j]) > 0){
                    return 0;
                }
                s.emplace(choice[i][j]);
                cunt++;
            }
            
        }
        //cout << endl;
        if(n < 0){
            return cunt;
        }
        int n1 = combination(n-1,arr,choice);

        choice.push_back(arr[n]);
        int n2 = combination(n-1,arr,choice);
        choice.pop_back();

        return max(cunt,max(n1,n2));
    }
```

#### 方法二: 動態規劃

參考:[[Maximum Length of a Concatenated String with Unique Characters - LeetCode](https://leetcode.com/problems/maximum-length-of-a-concatenated-string-with-unique-characters/solutions/414172/python-c-java-set-solution/?orderBy=most_votes)](https://leetcode.com/problems/maximum-length-of-a-concatenated-string-with-unique-characters/solutions/414172/python-c-java-set-solution/?orderBy=most_votes)

利用bitset的特性 把每個bit的位置當作 小寫英文字母的各個位置 例如 a 是 位置0 z是位置25

透過 運算符號 `&` 可以找出兩個bitset是否有重複的字母



先迭代輸入字串`A`， 利用bitset 紀錄出現過的字母 如果最後出現的字母總數小於bitset中紀律過的 代表字母有重複。 就可以直接跳過。

然後對於每個字符串， 檢查它是否與我們找到的組合相衝突。 如果他們有與其他字符的交集(`if ((c & a).any()) continue;`)，跳過它。 如果不是，將這個新組合(之後這個新加入的組合會繼續與下一個組合 組合產生新的組合)附加到dp中 並紀律最大長度。 

返回所有組合的最大長度。

```c++
int maxLength(vector<string>& A) {
        vector<bitset<26>> dp = {bitset<26>()};
        int res = 0;
        for (auto& s : A) {
            bitset<26> a;
            for (char c : s)
                a.set(c - 'a');
            int n = a.count();
            if (n < s.size()) continue;

            for (int i = dp.size() - 1; i >= 0; --i) {
                bitset c = dp[i];
                if ((c & a).any()) continue;
                dp.push_back(c | a);
                res = max(res, (int)c.count() + n);
            }
        }
        return res;
    }
```