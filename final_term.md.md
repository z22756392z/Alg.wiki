## 題目

出處: [[[Minimum Time to Make Rope Colorful - LeetCode](https://leetcode.com/problems/minimum-time-to-make-rope-colorful/description/)](https://leetcode.com/problems/trapping-rain-water/)](https://leetcode.com/problems/trapping-rain-water/)

Alice has `n` balloons arranged on a rope. You are given a **0-indexed** string `colors` where `colors[i]` is the color of the `ith` balloon.

Alice wants the rope to be **colorful**. She does not want **two consecutive balloons** to be of the same color, so she asks Bob for help. Bob can remove some balloons from the rope to make it **colorful**. You are given a **0-indexed** integer array `neededTime` where `neededTime[i]` is the time (in seconds) that Bob needs to remove the `ith` balloon from the rope.

Return *the **minimum time** Bob needs to make the rope **colorful***.

 

**Example 1:**

![img](https://assets.leetcode.com/uploads/2021/12/13/ballon1.jpg)

```
Input: colors = "abaac", neededTime = [1,2,3,4,5]
Output: 3
Explanation: In the above image, 'a' is blue, 'b' is red, and 'c' is green.
Bob can remove the blue balloon at index 2. This takes 3 seconds.
There are no longer two consecutive balloons of the same color. Total time = 3.
```

**Example 2:**

![img](https://assets.leetcode.com/uploads/2021/12/13/balloon2.jpg)

```
Input: colors = "abc", neededTime = [1,2,3]
Output: 0
Explanation: The rope is already colorful. Bob does not need to remove any balloons from the rope.
```

**Example 3:**

![img](https://assets.leetcode.com/uploads/2021/12/13/balloon3.jpg)

```
Input: colors = "aabaa", neededTime = [1,2,3,4,1]
Output: 2
Explanation: Bob will remove the ballons at indices 0 and 4. Each ballon takes 1 second to remove.
There are no longer two consecutive balloons of the same color. Total time = 1 + 1 = 2.
```

 

**Constraints:**

- `n == colors.length == neededTime.length`
- `1 <= n <= 105`
- `1 <= neededTime[i] <= 104`
- `colors` contains only lowercase English letters.

## 解題

#### Two pointer:

​	首先有兩個指標方分別指向第一個氣球位置和第二個氣球，

​	如果指標指向的兩個氣球顏色不一樣，就代表他們合格，同時把他們向前位移一格，

​	如果指標指向的兩個氣球顏色一樣， 代表其中一個氣球需要被拿掉 ， 且拿掉的氣球是成本小的

​		如果被拿掉的是第二個指標的氣球，只需要把第二個指標向前，代表那個氣球已經被拿掉了，繼續檢查這兩個指標的氣球顏色符不符合

​		如果被拿掉的是第一個指標的氣球，那個要把第二個指標一到第二個指標(代表上一個氣球被拿掉了)並向第二指標前一格

```c++
int minCost(string colors, vector<int>& neededTime) {
        int n = colors.size(), minTime = INT_MAX;
        bool isPass = true;
        int time = 0,ptr1 = 1,ptr2 = 0;
        while(ptr1 < n){
            if(colors[ptr2] != colors[ptr1]){
                ptr2 = ptr1;
                ptr1++;
                continue;
            }
            if(neededTime[ptr1] < neededTime[ptr2]){
                time += neededTime[ptr1];
                ptr1++;
            }else{
                time += neededTime[ptr2];
                ptr2 = ptr1;
                ptr1++;
            } 
        }
        return time;
    }
```

出處:[[Java/C++/Python\] Straight Forward - Minimum Time to Make Rope Colorful - LeetCode](https://leetcode.com/problems/minimum-time-to-make-rope-colorful/solutions/831588/java-c-python-straight-forward/?orderBy=most_votes)

他一次把重複顏色的氣球當作一組組的看待，再把每組成本最貴的氣球挑出來，就是最後的氣球組合

所以沒有被挑到的是需要被花成本拿掉的

```
    int minCost(string s, vector<int>& cost) {
        int res = 0, max_cost = 0, sum_cost = 0, n = s.size();
        for (int i = 0; i < n; ++i) {
            if (i > 0 && s[i] != s[i - 1]) {
                res += sum_cost - max_cost;
                sum_cost = max_cost = 0;
            }
            sum_cost += cost[i];
            max_cost = max(max_cost, cost[i]);
        }
        res += sum_cost - max_cost;
        return res;
    }
```