# Greedy

[https://leetcode.cn/problem-list/gqZQ092n/](https://leetcode.cn/problem-list/gqZQ092n/)

## 分发饼干-455

一个胃口数组，一个饼干数组。用这个饼干数组满足最多的孩子。

> 典型的贪心算法。策略是：将最小的饼干分给胃口最小的孩子。如果当前饼干满足不了当前孩子，就尝试下一块更大的饼干；如果满足了，则继续考虑下一个胃口稍大的孩子。需要先对两个数组排序。
>
> Time: $O(n \log n + m \log m)$, Space: $O(1)$ (ignoring sort space)

```java
class Solution {
    public int findContentChildren(int[] g, int[] s) {
        // 给孩子的胃口和饼干的尺寸排序
        Arrays.sort(g);
        Arrays.sort(s);
        // 管理两个用于迭代的指针
        int childIndex = 0;
        int cookieIndex = 0;
        // 用迭代法去遍历，当所有的孩子都被满足或饼干用完了，则退出遍历
        while (childIndex < g.length && cookieIndex < s.length) {
            // 判断当前回合的饼干大小是否满足孩子胃口
            if (s[cookieIndex] >= g[childIndex]) {
                // 被满足，更新孩子索引，同时也是更新被满足的孩子的个数
                childIndex++;
            }
            // 不论是否被满足，当前饼干都已经被消耗（被吃掉，或因为不能满足已经是胃口最小的小孩而被扔掉（因为已经被排序））
            cookieIndex++;
        }

        return childIndex;

    }
}
```

## 摆动序列-376

给你一个数组，返回里面最长的摆动的子序列的长度。在摆动的序列中，连续数字之间的**差**在正和负之间交替，例如`[1, 7, 4, 9, 2, 5]`，就是“增-减-增-减-增”。

> 贪心策略。我们只需要统计数组中的“峰”和“谷”的数量。如果当前数字与前一个数字的差值 `curDiff` 与之前的趋势 `preDiff` 符号相反（或者 `preDiff` 为 0），说明出现了一个拐点，序列长度加 1。中间平滑过渡的数字可以直接忽略。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public int wiggleMaxLength(int[] nums) {
        // 处理特殊边界情况
        if (nums.length < 2) {
            return nums.length;
        }
        // 将开端点始终作为一个合法拐点
        int res = 1;
        // 处理为0是为了便于处理第二个节点的情况
        int prediff = 0;

        // 从第二个元素开始遍历
        for (int i = 1; i < nums.length; i++) {
            int curdiff = nums[i] - nums[i - 1];
            // 判断当前元素和前两个元素一起是否构成了波谷（V）或波峰(^)
            // 简单点说，判断当前节点是否构成了拐点
            if ((prediff <= 0 && curdiff > 0) || (prediff >= 0 && curdiff < 0)) {
                // 从第三个节点开始，prediff（第三个节点与第二个节点的差）是不可能为0的，初始设置为0就仅仅是为了处理第一个和第二个节点，只要第二个节点与第一个节点不一样，就应该把第二个节点算进最终的序列
                prediff = curdiff;
                res++; // 当前点为拐点
            }
        }

        return res;

    }
}
```

## 单调递增的数字-738

给你一个整数，返回“小于等于这个整数的、较低位的数都大于等于较高位的数”的整数。比如对于1234，期望返回1234，对于329，期望返回299。

> 从后向前遍历。如果发现当前位 `digits[i]` 小于前一位 `digits[i-1]`，则违反了递增规则。此时贪心地将前一位 `digits[i-1]` 减 1，并将当前位及其后面所有位都置为 9，以保证数值最大。需要记录最靠左的修改位置 `flag`，因为前面的修改可能导致后面的数字即使原本符合规则现在也不符合了（例如 332 -> 329, 3变成2后, 需要确保后面的都是9）。
>
> Time: $O(n)$ (number of digits), Space: $O(n)$

```java
class Solution {
    public int monotoneIncreasingDigits(int n) {
        // 字符数组的转化
        char[] digits = String.valueOf(n).toCharArray();
        // 从后向前，寻找坏索引点
        int flag = digits.length - 1;
        for (int i = digits.length - 1; i >= 1; i--) {
            // 前一位必须要小于等于后一位，否则前一位就需要被定位出来处理
            if (digits[i - 1] > digits[i]) {
                // 借位，i-1就是那个坏索引点，从i-1后面的所有的位都设置为9即可（借了之后才能设置为9吧哈哈，小学数学）
                digits[i - 1]--;
                flag = i - 1; // 特殊处理
            }
            // 继续遍历，找到最靠前的坏索引点，终极的坏索引点
        }

        // 得到最终的flag,flag之后的所有设置为9
        for (int i = digits.length - 1; i > flag; i--) {
            digits[i] = '9';
        }

        // 将数组转化为字符串，然后把字符串转变为整数返回
        return Integer.parseInt(new String(digits));

    }
}
```

## 跳跃游戏-55

给你一个数组，`nums[i]`表示在`i`位置你能跳跃的最大的步数。判断你是否能跳到最后一个位置。

> 贪心计算最大覆盖范围。遍历数组，对于每一个位置 $i$，如果它在当前可达覆盖范围 `cover` 内，就更新最大的覆盖范围 `cover = max(cover, i + nums[i])`。如果最终 `cover` 大于等于最后一个下标，说明可达。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public boolean canJump(int[] nums) {
        int cover = 0;

        // 注意边界线是会得到更新的cover，而不是length
        for (int i = 0; i <= cover; i++) {
            // 当前可以到达的索引所能cover的范围
            cover = Math.max(cover, i + nums[i]);
            if (cover >= nums.length - 1) {
                return true;
            }
        }

        return false;

    }
}
```

## 跳跃游戏II-45

同样给你一个数组，但确定你可以跳到最后一个位置，要求返回跳到最后一个位置所需要的最小的步数。

> 贪心策略。维护当前步数能到达的最远边界 `legal`。遍历数组，在到达边界之前，不断计算**下一步**可能到达的最远距离 `furthest`。当正好遍历到当前边界 `legal` 时，说明必须跳一步了，步数加 1，并将边界更新为 `furthest`。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public int jump(int[] nums) {
        // 目前最远可到达的合法边界，更新边界需要消耗一次跳跃
        int legal = 0;
        // 一次跳跃所带来的覆盖范围所能提供的最远距离，即这次跳跃**之后**的下一次跳跃所能提供的最远合法边界
        // 这里的0没有特殊含义，只是为了方便
        int furthest = 0;
        // 已经消耗的步数
        int jumps = 0;
        // 开始跳，直到最后一个跳跃点
        for (int i = 0; i <= nums.length - 2; i++) {
            // 检查在每个点跳跃的情况/性能，以此更新下一次跳跃所能抵达的最远距离/最远的合法边界
            furthest = Math.max(furthest,i+nums[i]);
            // 检查点，是否有必要增加步数：
            // 在给定的步数下我已经到了合法的边界，必须要合法更新边界才能继续向前
            // 根据之前预计的所能抵达的最远距离来更新边界——增加步数
            if(i == legal){
                legal = furthest;
                jumps++;
            }
        }

        return jumps;
    }
}
```

## 划分字母区间-763

**尽可能多**地拆分一个字符串，同一个字母最多出现在一个片段中，返回每一个片段的长度。比如对于`s = "ababcbacadefegdehijhklij"`，最多可以拆分为3段，`"ababcbaca"、"defegde"、"hijhklij"` ，返回的结果为`[9,7,8]` 。

> 贪心策略。一个片段必须包含其中所有字符的所有出现位置。首先预处理，记录每个字符最后出现的位置。然后遍历字符串，维护当前片段的结束位置 `end`。对于片段中的每个字符，`end` 必须至少是该字符的最后出现位置（即 `end = max(end, last_pos[c])`）。当遍历下标等于 `end` 时，说明找到了一个合法的切割点。
>
> Time: $O(n)$, Space: $O(1)$ (char set size is 26)

```java
class Solution {
    public List<Integer> partitionLabels(String s) {
        // 预处理，获得字符串中每一个字符出现的最远位置，方便后续确定每一次区间的边界
        char[] chars = s.toCharArray();
        int[] last_occcurence = new int[26];
        for (int i = 0; i < chars.length; i++) {
            // a-z 就是 0-25
            last_occcurence[chars[i] - 'a'] = i;
        }
        // 遍历数组确定边界
        int start = 0;
        int end = 0;
        ArrayList<Integer> res = new ArrayList<>();
        for (int i = 0; i < chars.length; i++) {
            // 边界由目前遍历到的字符的最远位置决定，随着囊括的字符越来越多，边界可能往后推，
            // 所以需要持续更新，直到全部囊括为止
            end = Math.max(end, last_occcurence[chars[i] - 'a']);
            if (i == end) {
                res.add(end - start + 1);
                // 更新下一个片段的起始位置
                start = end+1;
            }
        }
        return res;

    }
}
```

## 无重叠区间-435

给你一个区间的集合，返回需要移除的区间的最小**数量**，使得剩下的区间没有重叠的区间（只在一点上接触不算重叠）。比如，对于`[[1,2],[2,3],[3,4],[1,3]]`，只需移除一个区间，即移除`[1,3]` 。

> 贪心策略：为了保留更多的区间，应该优先保留**结束时间更早**的区间，这样留给后面的空间就更大。
> 解法：按区间起点排序（或终点排序）。如果发现当前区间与上一个区间重叠（`start < prev_end`），必须移除一个。贪心地移除结束时间更晚的那个（即更新 `end = min(current_end, prev_end)`），并增加移除计数。如果不重叠，则直接更新 `end`。
>
> Time: $O(n \log n)$, Space: $O(\log n)$ (sort stack)

```java
class Solution {
    public int eraseOverlapIntervals(int[][] intervals) {
        // 左区间升序排序
        Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));
        int count = 0;
        int end = intervals[0][1];
        for (int i = 1; i < intervals.length; i++) {
            if (intervals[i][0] < end) { // 发生了重叠
                count++;
                end = Math.min(end, intervals[i][1]); // 保留终点更靠前的那个区间，为后面创造更大的机会
            } else { // 没有发生重叠，移动到下一个区间
                end = intervals[i][1];
            }
        }
        return count;

    }
}
```

## 合并区间-56

给你一个若干区间的集合，要求合并所有的重叠区间（与“435”不同，这题的区间**在一点上接触也算重叠。**`[1,2],[2,3]`这两个区间在435中不算重叠，但是在这一题中算，所以是需要合并的），并返回合并后的结果。比如对于`[[1,3],[2,6],[8,10],[15,18]]`，应该**返回且仅返回**`[[1,6],[8,10],[15,18]]`，而不是`[[1,18]]` 。

解法一：区间移动

> 按起点排序。遍历区间，判断当前区间是否与上一个合并后的区间（维护 `start` 和 `end`）重叠。若重叠，则更新 `end` 为两者终点的最大值；若不重叠，说明上一个区间已断开，将其加入结果，并重置 `start` 和 `end` 为当前区间。
>
> Time: $O(n \log n)$, Space: $O(\log n)$

```java
class Solution {
    public int[][] merge(int[][] intervals) {
        ArrayList<int[]> res = new ArrayList<>();
        Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));
        int start = intervals[0][0];
        int end = intervals[0][1];
        for (int i = 1; i < intervals.length; i++) {
            if (intervals[i][0] <= end) { // 发生重叠
                // 需要合并，更新最远边界
                end = Math.max(end, intervals[i][1]);
            } else {
                // 无需合并，直接返回**上一个**有效区间
                res.add(new int[] { start, end });
                // 直接在这里更新start和end，即记录新的起点的信息
                start = intervals[i][0];
                end = intervals[i][1];
            }
        }
        // 处理最后一个区间(最终的左右边界已经确定了，只是没有添加，因为循环那个时候已经结束了)
        res.add(new int[] { start, end });

        return res.toArray(new int[res.size()][]);

    }
}
```

解法二：使用 List 数据结构

> 逻辑相同，但利用 `List` 的 `getLast` 方法直接操作结果集的最后一个元素，避免手动维护 `start` 和 `end` 变量，代码逻辑更直观。
>
> Time: $O(n \log n)$, Space: $O(n)$

```java
class Solution {
    public int[][] merge(int[][] intervals) {
        Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));
        ArrayList<int[]> res = new ArrayList<>();
        // 先添加进数组，后续直接通过动态数组方法来取左右边界
        res.add(intervals[0]);
        for (int i = 1; i < intervals.length; i++) {
            // 直接从列表中取
            int start = res.getLast()[0];
            int end = res.getLast()[1];
            if (intervals[i][0] <= end) {
                // 需要合并，则合并后存
                res.removeLast();
                end = Math.max(end, intervals[i][1]);
                res.add(new int[] { start, end });
            } else {
                // 不需要合并，则直接存
                res.add(intervals[i]);
            }
        }

        return res.toArray(new int[res.size()][]);

    }
}
```

## 买卖股票的最佳时机-121

 `prices[i]` 表示某股票第 `i` 天的价格，你可以在某一天买入，然后在未来的不同的一天卖出。求你可以从这笔交易中所获得的最大利润。如果不能获利则返回 0。

> 贪心思想（或一次遍历）。维护两个变量：到目前为止的最低价格 `min_price` 和 最大利润 `max_profit`。在每一天，如果当前价格比 `min_price` 低，就更新最低价；否则，计算当前卖出的利润并更新最大利润。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public int maxProfit(int[] prices) {
        int min_price = prices[0];
        int max_profit = 0;

        for (int i = 1; i < prices.length; i++) {
            // 一次迭代就是一次短视的选择，而我只关注短期/目前的利润的最大化，而不考虑未来的情况
            // 当前股价
            int current_price = prices[i];
            if (current_price < min_price) {
                // 买，更新历史最低股价
                min_price = current_price;
            } else {
                // 出，并更新历史最大利润
                int profit = current_price - min_price;
                if (profit > max_profit) {
                    max_profit = profit;
                }
            }
        }

        return max_profit;

    }
}
```

**补充DP解法：**

## 买卖股票的最佳时机II-122

你可以多次买卖股票，但任何时候你最多都只能有一股股票。

> 贪心策略。因为不限制交易次数，只要今天的价格比昨天高，就可以进行一次“买入-卖出”操作赚取差价。收集所有正向的利润差即为最大利润。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public int maxProfit(int[] prices) {
        int total = 0;

        for (int i = 1; i <= prices.length - 1; i++) {
            // 捕捉任何的上涨区间
            // 只要第二天价格比第一天的高，我就卖出
            if (prices[i] > prices[i - 1]) {
                total += prices[i] - prices[i - 1];
            }
        }

        return total;

    }
}
```