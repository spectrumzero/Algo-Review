# Two Pointers & Sliding Window & Binary Search

[https://leetcode.cn/problem-list/9GnmHvX9/](https://leetcode.cn/problem-list/9GnmHvX9/)

# 双指针

## 移动零-283

把一个整数数组中所有值为零的元素放到最后，不要改变非零元素的顺序，就地返回。

> 双指针（快慢指针）。`j` 指针记录非零序列的尾部（即下一个非零元素应该放置的位置），`i` 指针遍历数组。当 `nums[i]` 非零时，将其赋值给 `nums[j]`，然后 `j++`。遍历结束后，`j` 之后的所有位置补零。
> 即，分两步，先移动非零，再把剩余的位置补零：用一个指针遍历，找所有非零的元素；用另外一个指针作为锚点，确定这些非零元素应该放在哪里。最后剩余的位置全部赋值为 0 就可以了。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public void moveZeroes(int[] nums) {
        int j = 0; // 标记非零序列应该存放的位置
        for (int i = 0; i < nums.length; i++) { // 找到所有非零序列，并移动到前面的位置
            if (nums[i] != 0) {
                nums[j] = nums[i];
                j++;
            }
        }
        while (j < nums.length) { // 非零序列的后面就是0序列
            nums[j] = 0;
            j++;
        }

    }
}
```

## 盛最多水的容器-11

看图比较好，数组的元素为高度。

![image.png](../Assets/Two%20Pointers%20&%20Sliding%20Window%20&%20Binary%20Search/image.png)

> 双指针（对撞指针）。`left` 指向头，`right` 指向尾。面积 = `(right - left) * min(height[left], height[right])`。
> 关键策略：每次移动**高度较小**的那根柱子。因为宽度一定会减小，只有保留较高的柱子并尝试替换较矮的柱子，才有可能找到更高的柱子从而增加面积。
> 这题其实很“贪心”：不能同时收两个指针，这会损失更多的宽度，所以每次都应该只移动一个指针。若移动长板指针：宽度变小了，但长度还是受制于短板指针，**结果只会更坏**；若移动短板指针：宽度变小了，**但短板可能会增长**，从而可能有更好的结果。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public int maxArea(int[] height) {
        int len = height.length;
        int left = 0;
        int right = len - 1;
        int max = 0;
        while (left < right) {
            int width = right - left;
            int h = Math.min(height[left], height[right]);
            max = Math.max(max, width * h);
            if (height[left] < height[right]) { // 关键：移动短板才可能有更好的结果；移动长板的结果只可能比当前差，因为它最大还是受制于短板。
                left++;
            } else {
                right--;
            }
        }
        return max;
    }
}
```

## 接雨水-42

给你一个高度数组表示每一个柱子的高度，判断按顺序排列的柱子所组成的容器最多能接多少雨水。宽度为1。

![image.png](../Assets/Two%20Pointers%20&%20Sliding%20Window%20&%20Binary%20Search/image%201.png)

解法一：DP

> 每个位置能接的水 = `min(左边最高, 右边最高) - 当前高度`。
> 预处理两个数组：`leftMax[i]` 记录 $i$ 左边（含 $i$）的最大高度，`rightMax[i]` 记录 $i$ 右边（含 $i$）的最大高度。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    public int trap(int[] height) {
        int n = height.length;
        int res = 0;
        // 分别记录每一个元素左边/右边的最大的木板高度，包括它自身
        int[] leftMax = new int[n];
        int[] rightMax = new int[n];
        leftMax[0] = height[0];
        for (int i = 1; i < n; i++) {
            leftMax[i] = Math.max(height[i], leftMax[i - 1]);
        }
        rightMax[n - 1] = height[n - 1];
        for (int i = n - 2; i >= 0; i--) {
            rightMax[i] = Math.max(height[i], rightMax[i + 1]);
        }
        for (int i = 0; i < n; i++) {
            int water = Math.min(leftMax[i], rightMax[i]) - height[i];
            res += water;
        }
        return res;

    }
}
```

解法二：双指针

> 空间优化版 DP。维护 `left` 和 `right` 指针，以及 `leftMax` 和 `rightMax`。如果 `leftMax < rightMax`，说明 `left` 位置的接水量由 `leftMax` 决定（右边必然有更高的挡板），处理 `left` 并右移。反之处理 `right` 并左移。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public int trap(int[] height) {
        int left = 0, right = height.length - 1;
        int leftMax = 0, rightMax = 0;
        int res = 0;

        while (left < right) { // 相遇在peak
            leftMax = Math.max(height[left], leftMax); // 关键是把当前的位置也算进挡板，这会简化很多考虑
            rightMax = Math.max(height[right], rightMax);

            if (leftMax < rightMax) {
                res += leftMax - height[left]; // 接雨水的量必然>=0
                left++;
            } else {
                res += rightMax - height[right];
                right--;
            }
        }
        return res;
    }
}
```

## 三数之和-15

给你一个数组，要求返回所有和为0的、不重复的三元组，三元组中的每一个元素的下标是不同的，也就是说，元素是唯一的。

> 排序 + 双指针。先排序数组。遍历数组，固定一个数 `nums[i]`，问题转化为在 `i` 之后寻找两数之和等于 `-nums[i]`。使用双指针 `left` 和 `right` 进行搜索。
> 注意去重：
> 1. `nums[i]` 与 `nums[i-1]` 相同则跳过。
> 2. 找到答案后，`left` 和 `right` 都要跳过重复元素。
>
> Time: $O(n^2)$, Space: $O(1)$ (ignoring sort/res)

```java
class Solution {
    public List<List<Integer>> threeSum(int[] nums) {
        List<List<Integer>> res = new ArrayList<>();
        Arrays.sort(nums);
        for (int i = 0; i < nums.length; i++) {
            if (nums[i] > 0) { // nums[i]作为三元组的第一个元素
                return res;
            }
            if (i > 0 && nums[i] == nums[i - 1]) { // 去重，当前元素为前面已经被求解过的元素（剩下要求的目标和就会是一样的），那么它得到的集合最多是一个子集，且会产生重复
                continue; // skip
            }
            int target = 0 - nums[i];
            int left = i + 1; // 第二个元素
            int right = nums.length - 1; // 第三个元素
            while (left < right) { // 开始移动，寻找满足目标和的第二个元素和第三个元素
                if (nums[left] + nums[right] == target) {
                    List<Integer> path = new ArrayList<>();
                    path.add(nums[i]);
                    path.add(nums[left]);
                    path.add(nums[right]);
                    res.add(path);
                    while (left < right && nums[left] == nums[left + 1])
                        left++; // 去重
                    while (left < right && nums[right] == nums[right - 1])
                        right--; // 去重
                    left++; // 移动到下一个不重复的元素上
                    right--; // 移动到下一个不重复的元素上
                } else if (nums[left] + nums[right] < target) {
                    left++;
                } else {
                    right--;
                }
            }
        }
        return res;
    }
}
```

## 验证回文串-125-Night

## 翻转字符串里的单词-151-Night

# 滑动窗口

## 无重复字符的最长子串-3

给你一个字符串，要求返回最长的无重复字符的子串的长度。比如对于`"abcabcbb"` ，最长的子串可能是`"abc"`，所以是3。

> 滑动窗口 + Set。`right` 主动扩张，将字符加入窗口（Set）。如果遇到重复字符（Set 中已存在），`left` 被动收缩，不断移除左边字符，直到重复字符被移出。每次移动后更新最大长度。
>
> Time: $O(n)$, Space: $O(1)$ (char set is limited)

```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        Set<Character> occ = new HashSet<>(); // 对无重复字符子串的映射
        int res = 0;
        for (int left = 0, right = 0; right < s.length(); right++) { // 右扩张，左收缩
            while (occ.contains(s.charAt(right))) { // 检查
                occ.remove(s.charAt(left)); // 左收缩，一直移除，直到与当前元素重复的元素被移除出窗口
                // 注意，occ是无序的，这里直接指定了要移除的元素。这里不是直接移除的字符串s,而是间接地将移除的效果反映在了occ上。
                left++;
            }
            occ.add(s.charAt(right)); // 右扩张，将当前元素添加进去
            int currentSize = occ.size();
            res = Math.max(currentSize, res);
        }
        return res;

    }
}
```

## 找到字符串中所有字母异位词-438

给你两个字符串，找到 `s` 中 `p` 的所有字母异位字符串，返回所有异位字符串开头在 `s` 中的索引。如：

```
s = "cbaebabacd", p = "abc"
输出:[0,6]
```

解法：

> 固定大小的滑动窗口。维护两个计数数组（或 Map），分别记录 $p$ 的字符频率和当前窗口的字符频率。窗口右移入字，左移出字。如果当前窗口的计数数组与 $p$ 的一致，则记录起始索引。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public List<Integer> findAnagrams(String s, String p) {
        List<Integer> res = new ArrayList<>();
        int plen = p.length();
        if(plen > s.length()){
            return res;
        }

        int[] pCount = new int[26];
        int[] windowCount = new int[26];
        char[] pc = p.toCharArray();
        for (char c : pc) {
            pCount[c - 'a']++;
        }

        for (int left = 0, right = 0; right < s.length(); right++) {
            // 进窗口，扩张
            windowCount[s.charAt(right) - 'a']++;

            // 判断是否需要出窗口，超过了 p 字符串的长度就要出
            if (right - left + 1 > plen) {
                windowCount[s.charAt(left) - 'a']--; // 收缩
                left++; // 收缩
            }

            if (right - left + 1 == plen) { // 对符合长度的字符串进行判断
                if (Arrays.equals(windowCount, pCount)) { // 可以下面优化的点
                    res.add(left);
                }
            }
        }
        
        return res;
    }
}

```

优化：

> 优化比较过程。维护一个 `diff` 变量，表示当前窗口与 $p$ 之间不同字符的数量（不平衡点的个数）。窗口滑动时，针对“离开”和“进入”的两个字符更新计数，并动态调整 `diff`。当 `diff == 0` 时，说明是异位词。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public List<Integer> findAnagrams(String s, String p) {

        List<Integer> res = new ArrayList<>();
        int plen = p.length(), slen = s.length();
        
        if (p.length() > s.length()) {
            return res;
        }

        int[] count = new int[26]; // 测量是否平衡的数组
        for (int i = 0; i < p.length(); i++) { // 第一个区间，用来初始化可以滑动的窗口
            count[p.charAt(i) - 'a']--;
            count[s.charAt(i) - 'a']++; // 供给
        }
        int diff = 0;
        for (int i = 0; i < 26; i++) {
            if (count[i] != 0) { // 找到所有不平衡的点
                diff++;
            }
        }
        
        if (diff == 0) { // 判断第一个区间是否需要添加进最后的结果
            res.add(0);
        }

        for (int i = 0; i + plen < slen; i++) { // 从第二个区间开始滑动
            // 滑动
            // 出去，供给变少
            char out = s.charAt(i);
            if (count[out - 'a'] == 0) { // 一个平衡点被打破
                diff++;
            } else if (count[out - 'a'] == 1) { // 一个平衡点被矫正
                diff--;
            } // 其它情况就是保持原样，出去不会带来任何影响
            count[out - 'a']--; // 出去

            // 进来，供给增多
            char in = s.charAt(i + plen);
            if (count[in - 'a'] == 0) {
                diff++;
            } else if (count[in - 'a'] == -1) {
                diff--;
            }
            count[in - 'a']++; // 进来

            // 这次滑动的结果，判断diff是否最终到了0
            if (diff == 0) {
                res.add(i + 1);
            }

        }
        return res;

    }
}
```

## 最小覆盖子串-76

给你两个字符串，要求返回 `s` 中的一个最短子串，这个子串要涵盖了 `t` 中的所有字符。

```
输入：s = "ADOBECODEBANC", t = "ABC"
输出："BANC"
解释：最小覆盖子串 "BANC" 包含来自字符串 t 的 'A'、'B' 和 'C'。

```

> 滑动窗口。维护一个 `diff`（还需要匹配的字符种类数）。`right` 扩张，直到覆盖了 `t` 中所有字符（`diff == 0`）。此时开始收缩 `left`，并不断更新最小长度，直到窗口不再覆盖 `t`，然后继续扩张 `right`。
>
> Time: $O(n)$, Space: $O(1)$ (char set size)

```java
class Solution {
    public String minWindow(String s, String t) {
        int sLen = s.length(), tLen = t.length();
        if (sLen < tLen) {
            return "";
        }

        int[] tcount = new int[128];
        int diff = t.length(); // 任何一个字符都构成差异点
        for (char c : t.toCharArray()) { // 映射
            tcount[c]++;
        }

        int left = 0, start = 0;
        int minLen = Integer.MAX_VALUE;
        for (int i = 0; i < sLen; i++) { // i 为向外扩张的右边界
            char c = s.charAt(i);
            if (tcount[c] > 0) { // 任何一个字符都构成差异点
                diff--;
            }
            tcount[c]--; // s这边要是有多的供给会让它成为负数

            while (diff == 0) { // 构成了一个完整的答案，左边尝试收缩；每一次移动都要触发迭代检查
                int currentLen = i - left + 1;
                if (currentLen < minLen) {
                    start = left; // 先记录
                    minLen = currentLen;
                }
                char d = s.charAt(left);
                if (tcount[d] == 0) { // 如果小于0，说明供给里还有多余的d，不会打破平衡
                    diff++;
                }
                tcount[d]++;
                left++; // 最后移动左边界
            }
        }

        return minLen == Integer.MAX_VALUE ? "" : s.substring(start, start + minLen); // 要考虑到其它没有解的情况

    }
}
```

## 滑动窗口最大值-239

给你一个整数数组，和一个大小为 `k` 的窗口，要求返回这个窗口在数组中滑动时，产生的所有最大值的数组。

```
输入：nums = [1,3,-1,-3,5,3,6,7], k = 3
输出：[3,3,5,5,6,7]
解释：
滑动窗口的位置                最大值
---------------               -----
[1  3  -1] -3  5  3  6  7       3
 1 [3  -1  -3] 5  3  6  7       3
 1  3 [-1  -3  5] 3  6  7       5
 1  3  -1 [-3  5  3] 6  7       5
 1  3  -1  -3 [5  3  6] 7       6
 1  3  -1  -3  5 [3  6  7]      7

```

> 单调队列（双端队列）。维护一个单调递减的队列，存放下标。
> 1. 入队：若队尾元素小于当前元素，弹出队尾（因为它不可能再成为最大值了），直到保持递减，然后入队。
> 2. 出队：检查队头元素是否已滑出窗口（`index <= i - k`），若是则弹出。
> 3. 结果：队头始终是当前窗口的最大值。
>
> Time: $O(n)$, Space: $O(k)$

```java
class Solution {
    public int[] maxSlidingWindow(int[] nums, int k) {
        int[] res = new int[nums.length - k + 1]; // 窗口越大，解就越少，因为滑不动了（再想象k=1的情况）
        // 用来维护每一个窗口的最大值（的对应索引）在最前面。这里的dq是以双端队列的方式使用的。
        Deque<Integer> dq = new ArrayDeque<>(); 
        // 第一个窗口
        for (int i = 0; i < k; i++) {
            while (!dq.isEmpty() && nums[dq.peekLast()] <= nums[i]) {
                dq.pollLast();
            }

            dq.offerLast(i); // 确保单调递减后方可插入，dq可能很长，也可能很短，但它一定是单调递减的，第一个元素就是当前窗口的最大值
        }

        res[0] = nums[dq.peekFirst()]; // 第一个窗口的最大值

        // 剩余窗口
        for (int i = k; i < nums.length; i++) { // i 表示扩张的右边界
            // 先排除要滑出的元素（新窗口的左边界是 i - k + 1，所以待滑出的元素的索引也就是i - k了）
            // 按照滑动的顺序，i - k是最先进入队列的，如果它最大，它才会一直在队列中；
            // 如果它较小，那么就会被上一个窗口里后面的元素挤走，就不会在队列中了（已经滑出）。只有前一种情况会干扰到队列的状态
            if (dq.peekFirst() == i - k) { // 判断是否刚好就是它以至于需要主动滑出
                dq.pollFirst(); // 从队列中把依旧存在其中的上一个窗口的最大值（同时也是新窗口在数组中靠左的最近元素）移走
            }
						
						// 添加新元素，保持单调递减
            while (!dq.isEmpty() && nums[dq.peekLast()] <= nums[i]) {
                dq.pollLast();
            }
            dq.offerLast(i);

            res[i - k + 1] = nums[dq.peekFirst()]; // 持续更新的左边界也对应着结果数组索引
        }

        return res;

    }
}
```

# 二分查找

## 搜索插入位置-35

给定一个排序数组和一个目标值，在数组中找到目标值，并返回其索引。如果目标值不存在于数组中，返回它将会被按顺序插入的位置。时间复杂度限制在 `O(logn)` 。

> 标准二分查找。如果找到，返回 `mid`。如果循环结束未找到，`left` 指针的位置即为第一个大于 `target` 的元素位置，也就是插入位置。
>
> Time: $O(\log n)$, Space: $O(1)$

```java
class Solution {
    public int searchInsert(int[] nums, int target) {
        int left = 0, right = nums.length - 1;
        while (left <= right) { // 只写一个"<"号会漏掉检查一个元素（left 和 right 都指向它）
            int mid = (left + right) / 2;
            if(target == nums[mid]){
                return mid;
            } else if (target > nums[mid]){
                // 说明 target 在右边
                left = mid + 1;
            } else {
                // 说明 target 在左边
                right = mid - 1;
            }
        }
        // 如果循环通过 left > right 而结束，说明 target 并不存在，那么就需要把 target 插入原数组中离它最近的、但又比它小的位置的后面，这个位置恰好是最后越过了 right 的 left。（其实考虑只有一个元素的情况就很清晰了）
        return left;
        
    }
}
```

## x 的平方根-69

给你一个非负整数 `x` ，计算并返回 `x` 的 **算术平方根** 。如果平方根为小数，那么向下取整。

> 二分查找。在 `[1, x]` 范围内二分查找 `mid`，使得 `mid * mid <= x` 且 `(mid+1) * (mid+1) > x`。注意乘法可能溢出，需使用 `long`。
>
> Time: $O(\log x)$, Space: $O(1)$

```java
class Solution {
    public int mySqrt(int x) {
        long left = 1, right = x;
        while (left <= right) {
            long mid = left + (right - left) / 2;
            if (mid * mid == x) {
                return (int) mid;
            } else if (mid * mid > x) { // 就是这里不可控，可能会溢出
                right = mid - 1;
            } else {
                left = mid + 1;
            }
        }
        // 循环结束时，right 指向的是最后一个满足 mid*mid <= x 的数
        return (int) right;

    }
}
```

## 搜索二维矩阵-74

给你一个满足下述两条属性的整数矩阵：

- 每行中的整数从左到右按非严格递增顺序排列。
- 每行的第一个整数大于前一行的最后一个整数。

给你一个整数 `target` ，如果 `target` 在矩阵中，返回 `true` ；否则，返回 `false` 。

![image.png](../Assets/Two%20Pointers%20&%20Sliding%20Window%20&%20Binary%20Search/image%202.png)

> 虚拟一维数组。由于矩阵特性，可以将其视为一个展开的有序一维数组。对索引 `0` 到 `m*n-1` 进行二分查找，通过 `matrix[mid / n][mid % n]` 还原二维坐标。
>
> Time: $O(\log(mn))$, Space: $O(1)$

```java
class Solution {
    public boolean searchMatrix(int[][] matrix, int target) {
        int m = matrix.length, n = matrix[0].length;
        // 连续处理，一次遍历
        int low = 0, high = m * n - 1;
        while (low <= high) {
            int mid = low + (high - low) / 2;
            // 行列转换，行整除，列取余
            int num = matrix[mid / n][mid % n];
            if (target == num) {
                return true;
            } else if (target < num) {
                high = mid - 1;
            } else {
                low = mid + 1;
            }
        }
        return false;

    }
}
```

## 搜索二维矩阵II-240

给你一个满足下述两条属性的整数矩阵：

- 每行的元素从左到右升序排列。
- 每列的元素从上到下升序排列。

给你一个整数 `target` ，如果 `target` 在矩阵中，返回 `true` ；否则，返回 `false` 。

![image.png](../Assets/Two%20Pointers%20&%20Sliding%20Window%20&%20Binary%20Search/image%203.png)

> 从右上角出发：若当前值大于 `target`，只能向左移动（排除当前列）；若当前值小于 `target`，只能向下移动（排除当前行）。类似二叉搜索树。
>
> Time: $O(m+n)$, Space: $O(1)$

```java
class Solution {
    public boolean searchMatrix(int[][] matrix, int target) {
        // 从右上角开始找
        int row = 0, col = matrix[0].length - 1;
        while (row <= matrix.length - 1 && col >= 0) {
            int num = matrix[row][col];
            if (target == num) {
                return true;
            } else if (target > num) {
                // 这一整行都可以排除了，下一行
                row++;
            } else {
                // 这一整列都可以排除了，上一列
                col--;
            }
        }
        return false;

    }
}
```

## 在排序数组中查找元素的第一个和最后一个位置-34

给你一个按照非递减顺序排列的整数数组 `nums`，和一个目标值 `target`。请你找出 `target` 在数组中的开始位置和结束位置。如果数组中不存在目标值 `target`，返回 `[-1, -1]`。时间复杂度控制在 `O(log n)` 。

> 两次二分查找。第一次查找第一个等于 `target` 的位置（找到 `target` 后收缩右边界 `right = mid - 1`）。第二次查找最后一个等于 `target` 的位置（找到后收缩左边界 `left = mid + 1`）。
>
> Time: $O(\log n)$, Space: $O(1)$

```java
class Solution {
    public int[] searchRange(int[] nums, int target) {
        // （不能同时指定数组的大小和初始化，因为编译器会自动推断的
        // 也可以写成 int[] res = {-1, -1}; 这是一种简便的写法。
        int[] res = new int[] { -1, -1 };
        int leftbound = binarySearch(nums, target, true);
        if (leftbound == -1) {
            // 说明一个都没有找到
            return res;
        }
        int rightbound = binarySearch(nums, target, false);
        res[0] = leftbound;
        res[1] = rightbound;
        return res;

    }

    public int binarySearch(int[] nums, int target, boolean isFirst) {
        int left = 0, right = nums.length - 1;
        int ans = -1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            // 找到一个目标
            if (nums[mid] == target) {
                ans = mid;
                // 根据这个目标继续向左边找，找到最左的边界
                if (isFirst == true) {
                    right = mid - 1;
                } else { // 否则根据这个目标继续向右边找，找到右边界
                    left = mid + 1;
                }
            } else if (nums[mid] > target) {
                right = mid - 1;
            } else {
                left = mid + 1;
            }
        }

        return ans;

    }
}
```

## 搜索旋转排序数组-33

原数组为一个严格的升序数组，之后它从某一个下标开始到最后一个元素，整体地被搬运到最前面，例如， `[0,1,2,4,5,6,7]` 下标 `3` 上向左旋转后变为 `[4,5,6,7,0,1,2]` 。同样以 `O(logn)` 的时间复杂度找到 `target` ，找不到返回 -1。

> 旋转数组二分。将数组一分为二，其中一半一定是有序的。
> 1. 判断哪半边有序（通过 `nums[left] <= nums[mid]`）。
> 2. 判断 `target` 是否在有序的那半边范围内。
> 3. 收缩边界。
>
> Time: $O(\log n)$, Space: $O(1)$

```java
class Solution {
    public int search(int[] nums, int target) {
        int left = 0, right = nums.length - 1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            // 是否相等，相等了直接返回
            if (nums[mid] == target) {
                return mid;
            }
            // 否则，就要先判断哪一边是有序的——根据题意，从任何一个点切开，一定有一边有序有一边部分有序
            // 左边有序
            if (nums[left] <= nums[mid]) {
                if (nums[left] <= target && target < nums[mid]) {
                    // 就在左边
                    right = mid - 1;
                } else {
                    // 否则其实在部分有序的右边
                    left = mid + 1;
                }
            }
            // 右边有序
            else {
                if (nums[mid] < target && target <= nums[right]) {
                    // 就在右边
                    left = mid + 1;
                } else {
                    // 其实在左边
                    right = mid - 1;
                }
            }
        }
        return -1;

    }
}
```

## 寻找旋转排序数组中的最小值-153

一模一样的情况，这次找到最小值。

> 二分查找。如果 `nums[mid] > nums[right]`，说明最小值在右半边（`mid` 处于左侧较大段），`left = mid + 1`。否则，最小值在左半边（含 `mid`），`right = mid`。注意这里比较的是 `mid` 和 `right`。
>
> Time: $O(\log n)$, Space: $O(1)$

```java
class Solution {
    public int findMin(int[] nums) {
        int left = 0, right = nums.length - 1;
        int res = Integer.MAX_VALUE;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            // 左边有序
            if (nums[left] <= nums[mid]) {
                // 考虑左边的最小值，左边就处理完了
                res = Math.min(res, nums[left]);
                // 这个时候右边部分有序，需要继续考察右边
                left = mid + 1;
            }
            // 若左边不有序，则说明右边有序
            else {
                // 右边处理结束
                res = Math.min(res, nums[mid]);
                // 同理继续考虑部分有序的左边
                right = mid - 1;
            }
        }
        return res;

    }
}
```

## 寻找两个正序数组的中位数-4-Night