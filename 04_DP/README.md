# Dynamic Programming

[https://leetcode.cn/problem-list/QgJC6U0g/](https://leetcode.cn/problem-list/QgJC6U0g/)

## 斐波那契数列-509

斐波那契数列由 `0` 和 `1` 开始，后面的每一项数字都是前面两项数字的和。计算 `F(n)` 。

> 这是一个最基础的线性动态规划问题。定义 `dp[i]` 为第 $i$ 个斐波那契数。递推公式：$dp[i] = dp[i - 1] + dp[i - 2]$。
> 优化思路：观察到当前状态仅依赖于前两个状态，因此可以使用两个变量（滚动数组）代替整个数组，交替更新即可。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public int fib(int n) {
        if (n <= 1) {
            return n;
        }
        int[] dp = new int[n+1];
        dp[0] = 0;
        dp[1] = 1;
        for (int i = 2; i <= n; i++) {
            dp[i] = dp[i - 1] + dp[i - 2];
        }
        return dp[n];
    }
}
```

## 爬楼梯-70

从平地开始爬楼梯，你每次可以选择爬一阶或两阶，问到达第 n 阶（n ≥ 1）楼梯，有多少种方法。返回方案的数量。

> 问题等价于斐波那契数列。到达第 $i$ 阶的方案数等于到达第 $i-1$ 阶（再爬1阶）与到达第 $i-2$ 阶（再爬2阶）方案数之和。递推公式：$dp[i] = dp[i - 1] + dp[i - 2]$。
> 优化思路：同样利用滚动变量，仅保留前两阶的状态来计算当前阶的状态。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public int climbStairs(int n) {
        if (n <= 2) {
            return n;
        }

        // 初始化dp数组，用于存储子问题的解，dp[i]是第i个状态的解
        int[] dp = new int[n + 1];
        // 初始状态：预设最小子问题的解
        dp[1] = 1;
        dp[2] = 2;
        // 状态转移：从较小的子问题逐步求解较大子问题
        for (int i = 3; i <= n; i++) {
            // 状态转移方程
            dp[i] = dp[i - 1] + dp[i - 2];
        }
        return dp[n];

    }
}
```

**空间优化：**

```java
class Solution {
    public int climbStairs(int n) {
        if (n <= 2) {
            return n;
        }

        // 滚动变量，节约内存
        int a = 1;
        int b = 2;

        // 状态转移：从较小的子问题逐步求解较大子问题
        for (int i = 3; i <= n; i++) {
            // 状态转移
            int tmp = b;
            b = a+b;
            a = tmp;
        }
        return b;

    }
}
```

## 用最小花费爬楼梯-746

`cost[i]` 表示从第 i 个阶梯向上爬所需要支付的费用，每次爬可以选择爬一个或两个阶梯，问如何以最小的花费到达楼顶？（注：这题最好将第 0 个阶梯也理解为阶梯而非平地；你的起始位置可以是第 0 个阶梯也可以是第 1 个阶梯；楼顶不收费，即在 `cost[i]`中没有特殊的表示）

> 定义 `dp[i]` 为到达第 $i$ 个台阶所需的最小花费。递推公式：$dp[i] = \min(dp[i - 1] + cost[i - 1], dp[i - 2] + cost[i - 2])$。
> 注意楼顶位于索引 $n$，且不产生额外费用。此题同样支持滚动变量优化。
>
> Time: $O(n)$, Space: $O(n)$ (可优化至 $O(1)$)

```java
class Solution {
    public int minCostClimbingStairs(int[] cost) {
        int len = cost.length;
        // dp[i]表示要到达当前台阶的总花费
        int[] dp = new int[len + 1];
        dp[0] = 0;
        dp[1] = 0;
        for (int i = 2; i <= dp.length-1; i++) {
            dp[i] = Math.min(dp[i - 1] + cost[i - 1], dp[i - 2] + cost[i - 2]);
        }
        return dp[dp.length-1];
    }
}
```

## 分割等和子集-416

给你一个只包含正整数的数组，判断是否可以将这个数组分成两个部分，使得两个部分的和相同。

```
输入：nums = [1,5,11,5]
输出：true
解释：数组可以分割成 [1, 5, 5] 和 [11] 。
```

> 转化为 0/1 背包判定问题。目标是检查能否从数组中选出子集，其和恰好为 `sum / 2`。定义 `dp[j]` 为是否能凑出和为 $j$。递推公式：$dp[j] = dp[j] \lor dp[j - nums[i]]$。
> 优化思路：将二维 DP 压缩为一维。由于 `dp[i][j]` 依赖于上一行 `dp[i-1]` 的结果，为了避免使用当前行已更新的值（即避免一个物品被重复使用），内层循环必须**从大到小（倒序）遍历**背包容量。
>
> Time: $O(n \cdot target)$, Space: $O(target)$

```java
class Solution {
    public boolean canPartition(int[] nums) {
        // 预处理和初步判断，sum为奇数则直接返回false
        int sum = 0;
        for (int num : nums) {
            sum += num;
        }
        if (sum % 2 == 1) {
            return false;
        }
        // 问题被转变为类似01背包问题，从第一个物品开始，前n个物品是否能刚好等于背包的容量
        int target = sum / 2;
        int n = nums.length;

        // 定义dp数组，dp[n][target]就是题目的解
        boolean[][] dp = new boolean[n + 1][target + 1];

        // 初始化dp数组
        // dp[0][j] = false，0个物品无法凑出正数的数量
        // dp[i][0] = true，不装任何物品即可，dp[0][0]也是true
        // 其实这个也可以理解为，没有什么要凑了的，已经凑够了
        for (int i = 0; i <= n; i++) {
            dp[i][0] = true;
        }

        // 从初始状态后开始状态转移，一行一行地填充矩阵
        for (int i = 1; i <= n; i++) {
            // 更新背包容量
            for (int j = 1; j <= target; j++) {
                if (j < nums[i - 1]) {
                    // 无法选择当前物品，当前状态取决于上一个状态
                    dp[i][j] = dp[i - 1][j];
                } else {
                    // 可以选择，也可以不选择。如果选择，则“可选的物品变少+背包容量变小”，只需要判断在这种状态下能否凑出
                    // 这也是状态转移的意义，将当前要求的解转变为已知解
                    dp[i][j] = dp[i - 1][j] || dp[i - 1][j - nums[i - 1]];
                }
            }
        }

        return dp[n][target];

    }
}
```

**空间优化：**

```java
class Solution {
    public boolean canPartition(int[] nums) {
        // 预处理和初步判断，sum为奇数则直接返回false
        int sum = 0;
        for (int num : nums) {
            sum += num;
        }
        if (sum % 2 == 1) {
            return false;
        }
        // 问题被转变为类似01背包问题，从第一个物品开始，前n个物品是否能刚好等于背包的容量
        int target = sum / 2;

        // 定义一维dp数组，表示的意思和二维本质也是一样的，只不过这里的行数是滚动更新的
        boolean[] dp = new boolean[target + 1];

        // 初始化，什么也不放，不管在哪一行都是一样true，在第零行也是。
        dp[0] = true;

        // 状态转移，从第一行开始，这里直接使用了增强for
        for (int num : nums) {
            // 必须是倒序，如果是正序，则我们需要的前一个状态dp[j-num]可能会被覆盖
            for (int j = target; j >= num; j--) {
                // 选与不选
                dp[j] = dp[j] || dp[j - num];
            }
        }

        return dp[target];

    }
}
```

## 目标和-494

给你一个非负数组，和一个目标。对于数组中的每一个元素，你都可以在前面加上 “+” 或 “-” 号，从而构造不同的表达式。求所有最终计算结果为 `target` 的表达式的数量。

> 转化为 0/1 背包求组合数问题。问题等价于将数组分为正数集 $P$ 和负数集 $N$，使得 $\sum P - \sum N = target$。推导可得 $\sum P = (\text{sum} + \text{target}) / 2$。定义 `dp[j]` 为填满容量 $j$ 的方法数。递推公式：$dp[j] = dp[j] + dp[j - nums[i]]$。
> 由于每个数字只能用一次，使用一维数组优化时，同样需要**倒序遍历**容量。
>
> Time: $O(n \cdot target)$, Space: $O(target)$

```java
class Solution {
    public int findTargetSumWays(int[] nums, int target) {
        // 1. 预处理，计算我们最终需要的背包容量：
        // 这个计算其实是一个转化，将用来 "+" 的部分称作 S(P)，用来 "-" 的部分称作 S(N)，
        // 得到 S(P) + S(N) = sum; S(P) - S(N) = target. 
        // 得到限制：S(P) 必须满足 S(P) = (sum + target) / 2，我们便将它作为背包容量。
        int sum = 0;
        for (int num : nums) {
            sum += num;
        }
        
        // 背包的容量必须是整数
        if ((target + sum) % 2 == 1) {
            return 0;
        }
        
				// 根据公式得到我们想要的 "cap"。最终是一个01背包问题。
        int cap = (target + sum) / 2;

        // 背包容量必须是非负数
        if (cap < 0) {
            return 0;
        }

        // 一共n个物品
        int n = nums.length;

        // 2. 定义dp数组，dp[i][j] 表示：从前 i 个物品中选取，恰好能装满容量为 j 的背包的方案总数。
        int dp[][] = new int[n + 1][cap + 1];

        // 3. 初始化dp数组，对于01背包问题，初始化的范围是第一行，除了第一行的开头，其他的保持默认值即可
        dp[0][0] = 1;

        // 4. 状态转移
        for (int i = 1; i <= n; i++) {
            // 当前考虑的物品的大小
            int cur = nums[i-1];
            // 从容量为0开始遍历
            for (int j = 0; j <= cap; j++) {
                // 如果不考虑当前物品
                dp[i][j] = dp[i - 1][j];
                if (j >= cur) {
                    // 如果可以选择当前物品（选择后剩余容量缩小），则加上选择后的方案数
                    dp[i][j] += dp[i - 1][j - cur];
                }
            }
        }

        // 返回结果
        return dp[n][cap];

    }
}
```

## 零钱兑换-322

给你一个表示硬币面额的数组，`coins[i]` 的范围为 `[1, 2^31 - 1]` ，求刚好凑成总金额 `amount` 所需要的最少的硬币个数。无法凑成则返回 -1。每一个硬币你都可以用无数次。

> 这是一个完全背包求最小值问题。定义 `dp[j]` 为凑成金额 $j$ 所需的最小硬币数。递推公式：$dp[j] = \min(dp[j], dp[j - coin] + 1)$。
> 优化思路：压缩为一维数组。由于硬币可以重复使用，计算当前容量 $j$ 时需要利用当前物品更新后的较小容量的值（即 $j - coin$ 在同一层已被更新）。因此，内层循环必须**正序遍历**。
>
> Time: $O(n \cdot amount)$, Space: $O(amount)$

```java
class Solution {
    public int coinChange(int[] coins, int amount) {
        int n = coins.length;
        // 标记无效值
        int MAX = amount + 1;

        // 定义dp数组，dp[i][j]表示用前i个物品（硬币）凑出amount所需要的最小的硬币数量
        int dp[][] = new int[n + 1][amount + 1];

        // 初始化dp数组，第一行和第一列。第一列dp[i][0]都设置为0。
        for (int j = 1; j <= amount; j++) {
            // 无效值，方便最后的过滤
            dp[0][j] = MAX;
        }

        // 状态转移
        for (int i = 1; i <= n; i++) {
            // 当前面值
            int cur = coins[i - 1];
            for (int j = 1; j <= amount; j++) {
                // 不选
                dp[i][j] = dp[i - 1][j];
                // 如果可以选，完全背包
                if (j >= cur) {
                    dp[i][j] = Math.min(dp[i - 1][j], dp[i][j - cur] + 1);
                }
            }
        }
				
				// 如果最后dp的解为 MAX，说明最初无效的状态一直传递了下来，无法凑出硬币
        return dp[n][amount] != MAX ? dp[n][amount] : -1;

    }
}
```

**内存优化：**

```java
class Solution {
    public int coinChange(int[] coins, int amount) {
        int n = coins.length;
        int MAX = amount + 1;
        int[] dp = new int[amount + 1];
        // 第零行，0个物品那一行
        Arrays.fill(dp, MAX);
        dp[0] = 0;
        // 状态转移，从第一行开始
        for (int i = 1; i <= n; i++) {
            // 当前面值
            int cur = coins[i - 1];
            // 在可以选择当前行的硬币的情况下，如果选择了，硬币+1，
            // 而且在这种情况下，当前的状态由左边的值转移而来，我们需要的是本轮更新后的新值，而不是像01背包那样的旧值。
            // 所以应该是正序遍历
            for (int j = 1; j <= amount; j++) {
                // 不选，则直接继承上一行的结果
                // 如果可以选：
                if (j >= cur) {
                    dp[j] = Math.min(dp[j], dp[j - cur] + 1);
                }
            }
        }
        return dp[amount] != MAX ? dp[amount] : -1;

    }
}
```

## 零钱兑换II-518

同零钱兑换I，要求返回所有的组合数。

> 这是一个完全背包求组合数问题。定义 `dp[j]` 为凑成金额 $j$ 的组合方案数。递推公式：$dp[j] = dp[j] + dp[j - coin]$。
> 优化思路：同零钱兑换 I，使用一维数组并**正序遍历**金额，因为硬币可复用。注意：为了求的是组合数（顺序无关）而非排列数，必须**先遍历物品（硬币），再遍历背包（金额）**。
>
> Time: $O(n \cdot amount)$, Space: $O(amount)$

```java
class Solution {
    public int change(int amount, int[] coins) {
        int n = coins.length;
        // 定义dp数组，dp[i][j]表示用前i个物品凑出总金额的组合总数
        // dp[i][j] = dp[i-1][j] + dp[i][j-coins[i]]
        int dp[][] = new int[n + 1][amount + 1];
        // 初始化
        for (int i = 0; i <= n; i++) {
            dp[i][0] = 1;
        }
        for (int j = 1; j <= amount; j++) {
            dp[0][j] = 0;
        }
        // 状态转移
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= amount; j++) {
                dp[i][j] = dp[i - 1][j];
                if (j >= coins[i - 1]) {
                    dp[i][j] += dp[i][j - coins[i - 1]];
                }
            }
        }
        return dp[n][amount];
    }
}
```

**内存优化：**

```java
class Solution {
    public int change(int amount, int[] coins) {
        int n = coins.length;
        // 定义dp数组，dp[j]存放的就是解
        // dp[j] = dp[j] + dp[j-coins[i-1]]
        int dp[] = new int[amount + 1];
        // 初始化，第一行（和第一列）
        dp[0] = 1;
        // 状态转移
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= amount; j++) {
                dp[j] = dp[j];
                if (j >= coins[i - 1]) {
                    dp[j] += dp[j - coins[i - 1]];
                }
            }
        }
        return dp[amount];
    }
}
```

## 完全平方数-279

给你一个数字 `n`，求和刚好为 `n` 所需要用到的完全平方数的最小数量，这些完全平方数可以重复使用。完全平方数是这样的数：`1, 4, 9, 16……`

> 转化为完全背包求最小值问题。物品是所有小于等于 $n$ 的完全平方数，背包容量是 $n$。递推公式：$dp[j] = \min(dp[j], dp[j - i^2] + 1)$。
> 由于完全平方数可无限次使用，遍历顺序为**正序**。
>
> Time: $O(n \sqrt{n})$, Space: $O(n)$

```java
class Solution {
    public int numSquares(int n) {
        ArrayList<Integer> nums = new ArrayList<>();
        for (int i = 1; i * i <= n; i++) {
            // 加入所有范围内的完全平方数
            nums.add(i * i);
        }
        int[] dp = new int[n + 1];
        // 初始化，除了dp[0]，其它都用无效值填充
        Arrays.fill(dp, n + 1);
        dp[0] = 0;
        // 状态转移，开始遍历物品，物品实际上是从数字 1 开始，所以保底不会出现无解的状况
        for (int num : nums) {
            // 能装则考虑装，不能装则直接继承
            for (int j = num; j <= n; j++) {
                dp[j] = Math.min(dp[j], dp[j - num] + 1);
            }
        }

        return dp[n];

    }
}
```

## 单词拆分-139

给你一个字典列表 `wordDict`，如果能用里面的单词直接拼接出字符串 `s` ，则返回 true。

```
输入: s = "leetcode", wordDict = ["leet", "code"]
输出: true
解释: 返回 true 因为 "leetcode" 可以由 "leet" 和 "code" 拼接成。
```

> 类似完全背包问题（排列）。定义 `dp[i]` 为字符串前 $i$ 个字符能否被字典中的单词拼接而成。递推公式：$dp[i] = dp[j] \land \text{wordSet.contains}(s[j \dots i])$，其中 $0 \le j < i$。
> 外层遍历背包（字符串长度），内层遍历切割点（物品），因为单词出现的顺序对结果有影响，这相当于在求排列。
>
> Time: $O(n^2)$, Space: $O(n)$

```java
class Solution {
    public boolean wordBreak(String s, List<String> wordDict) {
        // 优化后续的查询
        Set<String> wordSet = new HashSet(wordDict);
  
        // 定义dp数组，dp[i]表示前 i 个字符组成的字符串是否能被成功拆分，最终dp[n]就是我们的解
        int n = s.length();
        boolean[] dp = new boolean[n + 1];

        // 初始化，dp[0]，没有字符串需要被拆分，设置为true
        dp[0] = true;
        
        // 先遍历背包，再尝试所有的分割点
        // 内层总是从不不需要分割开始，并检查剩下的整个字符串；之后内层会一步一步切割，剩下的整个字符串也会越来越小。当然这整个字符串结束的地方是由外层确定的。
        // 左半部分在dp中找，右半部分在字典中找。如果内层的 i 划到等于 j，就没有要到字典里面找的东西了，而且问题也没有收敛，且逻辑显得有点冗余的。
        for (int j = 1; j <= n; j++) {
            // 0必须作为一个分割点去考虑，表示不分割，相当于直接在字典中查有没有整个单词
            for (int i = 0; i < j; i++) {
                // 考虑当前容量下（当前字符串下）的每一种切割的可能性，只要有一种为true，
                // 表示有一种方法可以成功分割当前字符串，则达成目标，立即终止遍历
                if (dp[i] && wordSet.contains(s.substring(i, j))) {
                    dp[j] = true;
		                // 立即终止
                    break;
                }
            }
        }
        return dp[n];
    }
}
```

## 杨辉三角-118

生成杨辉三角的前 `numRows` 行，`numRows` ≥ 1。

![image.png](../Assets/Dynamic%20Programming/image.png)

> 模拟或基础动态规划。递推公式：$dp[i][j] = dp[i-1][j-1] + dp[i-1][j]$。
> 每一行的首尾元素恒为 1，中间元素由上一行肩上两个元素相加得到。
>
> Time: $O(numRows^2)$, Space: $O(1)$ (不计返回空间)

```java
class Solution {
    public List<List<Integer>> generate(int numRows) {
        // 动态dp
        List<List<Integer>> ret = new ArrayList<>();
        for (int i = 0; i < numRows; i++) {
            // 处理每一行
            List<Integer> cur = new ArrayList<>();
            for (int j = 0; j <= i; j++) {
                if (j == 0 || j == i) {
                    // 类似初始化的过程
                    cur.add(1);
                } else {
                    // 状态转移
                    cur.add(ret.get(i - 1).get(j - 1) + ret.get(i - 1).get(j));
                }
            }
            // 当前行遍历完成，添加到结果中
            ret.add(cur);
        }

        return ret;

    }
}
```

## 打家劫舍-198

`nums` 是每一个房间能盗窃的金额数组，你不能连续盗取两个房间，因为邻居会发现并报警。问你在这个金额数组中最多能盗取多少金额。

```
输入：[1,2,3,1]
输出：4
解释：偷窃 1 号房屋 (金额 = 1) ，然后偷窃 3 号房屋 (金额 = 3)。
     偷窃到的最高金额 = 1 + 3 = 4 。
```

> 经典的线性动态规划。定义 `dp[i]` 为考虑前 $i$ 个房子能获得的最大金额。递推公式：$dp[i] = \max(dp[i-1], dp[i-2] + nums[i])$。决策：不偷第 $i$ 家（保持前一家的最大值）或偷第 $i$ 家（加上前两家的最大值）。
> 优化思路：使用两个变量记录 $dp[i-1]$ and $dp[i-2]$ 即可，空间复杂度降为 $O(1)$。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public int rob(int[] nums) {
        // 详见笔记
        int n = nums.length;
        if (n == 1) {
            return nums[0];
        }
        int[] dp = new int[n];
        dp[0] = nums[0];
        dp[1] = Math.max(nums[0], nums[1]);
        for (int i = 2; i < n; i++) {
            dp[i] = Math.max(dp[i - 1], nums[i] + dp[i - 2]);
        }
        return dp[n - 1];

    }
}
```

**空间优化：**

```java
class Solution {
    public int rob(int[] nums) {
        // 详见笔记
        int n = nums.length;
        if (n <= 1) {
            return nums[0];
        }
        // 在整个推导的过程中，我们只需要前两个数就可以得出当前的状态
        int first = nums[0];
        int second = Math.max(nums[0], nums[1]);
        for (int i = 2; i < n; i++) {
            // 接下来的迭代会不断地往前更新，原来的second会变为first，所以需要防止原second丢失
            int tmp = second;
            // 新second
            second = Math.max(second, first + nums[i]);
            // 新first
            first = tmp;
        }
        return second;

    }
}
```

## 打家劫舍II-213

同打家劫舍I，但这个时候第一家和最后一家是相邻的，也就是说，你不能同时偷这第一家和最后一家，返回所能偷取的最大金额数。

> 环形数组的处理技巧。问题分解为两种线性的情况：
> 1.  不偷最后一家：考虑范围 `0` 到 `n-2`。
> 2.  不偷第一家：考虑范围 `1` 到 `n-1`。
> 对这两个子问题分别应用“打家劫舍I”的逻辑（包括空间优化），最后取最大值。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public int rob(int[] nums) {
        int len = nums.length;
        // 处理边界条件，避免helper数组边界溢出
        if (len == 1) {
            return nums[0];
        } else if (len == 2) {
            return Math.max(nums[0], nums[1]);
        }

        int max_1 = helper(nums, 0, len - 2);
        int max_2 = helper(nums, 1, len - 1);

        return Math.max(max_1, max_2);

    }

    public int helper(int[] nums, int start, int end) {
        int first = nums[start];
        int second = Math.max(first, nums[start + 1]);
        for (int i = start + 2; i <= end; i++) {
            int tmp = second;
            second = Math.max(second, first + nums[i]);
            first = tmp;
        }

        return second;
    }
}
```

## 最长递增子序列-300

给你一个未排序的数字数组，返回它的最长的递增的子序列的长度。子序列不是子串，你可以按照顺序跳过一部分元素。（待补充最优解，时间复杂\][\p

度为 `O(n2)`，没有达到 `O(nlogn)`）

```
输入：nums = [10,9,2,5,3,7,101,18]
输出：4
解释：最长递增子序列是 [2,3,7,101]，因此长度为 4 。
```

> 定义 `dp[i]` 为以 `nums[i]` **结尾**的最长递增子序列长度。递推公式：$dp[i] = \max(dp[j]) + 1$，其中 $0 \le j < i$ 且 `nums[j] < nums[i]`。最终答案为 `dp` 数组中的最大值。（注：存在 $O(n \log n)$ 的贪心+二分查找解法，但此题解使用 $O(n^2)$ 的 DP）。
>
> Time: $O(n^2)$, Space: $O(n)$

```java
class Solution {
    public int lengthOfLIS(int[] nums) {
        int len = nums.length;
        // dp[i]为以i**结尾**的递增子序列的长度
        int[] dp = new int[len];
        // 根据定义，初始化，每一个元素至少都可以作为一个长度为1的递增子序列
        Arrays.fill(dp, 1);
        // 开始遍历数组，状态转移，dp[i] = Max(1+dp[j])（前提是nums[i]要大于nums[j]）
        // 记得在遍历的时候就要保存结果，因为最长的子序列不一定是以最后一个元素结尾
        int max = 1;
        for (int i = 1; i < len; i++) {
            for (int j = 0; j < i; j++) {
                if (nums[i] > nums[j]) {
		                // dp[i] 应该接在最大的 dp[j] 的后面，所以这个也是要比较历史最大的（本质上是比较 dp[j] )
                    dp[i] = Math.max(dp[i], 1 + dp[j]);
                }
            }
						// 最后比较 dp[i] 的历史最大
            max = Math.max(max, dp[i]);
        }

        return max;
    }
}
```

## 最长公共子序列-1143

给你两个字符串，求这两个字符串的最长的公共子序列的长度。

```
输入：text1 = "abcde", text2 = "ace"
输出：3
解释：最长公共子序列是 "ace" ，它的长度为 3 。
```

> 定义 `dp[i][j]` 为 `text1` 前 $i$ 个字符和 `text2` 前 $j$ 个字符的最长公共子序列长度。
> 递推公式：
> - 若 `text1[i-1] == text2[j-1]`，则 $dp[i][j] = dp[i-1][j-1] + 1$。
> - 否则，$dp[i][j] = \max(dp[i-1][j], dp[i][j-1])$。
> 优化思路：将二维压缩为一维。在内层循环遍历时，`dp[j]` 存储的是上一行的值（相当于 $dp[i-1][j]$），更新后的 `dp[j]` 是当前行的值。唯一丢失的是“左上角”的值（$dp[i-1][j-1]$），因此需要使用一个临时变量 `pre` 或 `leftUp` 在更新前暂存它。
>
> Time: $O(m \cdot n)$, Space: $O(\min(m, n))$

```java
class Solution {
    public int longestCommonSubsequence(String text1, String text2) {
        int m = text1.length();
        int n = text2.length();
        // dp[i][j]为text1[0,i-1]和text2[0,j-1]的最长公共子序列的长度
        int[][] dp = new int[m + 1][n + 1];
        // 初始化dp[0][0] = 0; dp[0][j] = 0; dp[i][0] = 0
        // 根据递推公式，知道dp[i][j]需要知道左边，上边，左上方的解，所以遍历顺序也是从左到右，从上到下
        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (text1.charAt(i - 1) == text2.charAt(j - 1)) {
                    // 二者的尾部相等，算数，加上1，然后比较剩下的字符
                    dp[i][j] = dp[i - 1][j - 1] + 1;
                } else {
                    // 或者去掉text1的尾部，或者去掉text2的尾部，取最大的作为长度
                    dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
                }
            }
        }
        return dp[m][n];

    }
}
```

**内存优化：**

```java
class Solution {
    public int longestCommonSubsequence(String text1, String text2) {
        int m = text1.length();
        int n = text2.length();
        // 进一步节约内存空间，创建尽可能小的一维数组
        if (m < n) {
            return longestCommonSubsequence(text2, text1);
        }

        // dp[j]为解
        int[] dp = new int[n + 1];
        // 初始化dp[0] = 0

        // 从第一行开始遍历，逐步转移行
        for (int i = 1; i <= m; i++) {
            // 设置左上角的初始值
            int pre = 0;
            for (int j = 1; j <= n; j++) {
                // tmp：上一行，当前列
                // 内循环只有列会变，行总是由外循环控制，一行一行下去
                int tmp = dp[j];
                if (text1.charAt(i - 1) == text2.charAt(j - 1)) {
                    // 左上角+1，然后比较剩下的字符
                    dp[j] = pre + 1;
                } else {
                    // 不考虑text1的尾部，相当于继承左边的结果，仅使用左边已经更新了的当前行的数据（因为是左往右遍历的）
                    // 不考虑text2的尾部，相当于继承上一行的结果，直接使用dp[j]
                    dp[j] = Math.max(dp[j-1], dp[j]);
                }
                // 将上一行的当前列赋值给pre,一旦进入下次内循环的迭代，pre自然而然地成为了左上角的值
                pre = tmp;
            }
        }
        return dp[n];

    }
}
```

## 最大子数组和-53

给你一个整数数组，返回它的所有元素相加之和最大的子数组。

```
输入：nums = [-2,1,-3,4,-1,2,1,-5,4]
输出：6
解释：连续子数组 [4,-1,2,1] 的和最大，为 6 。
```

> Kadane 算法。定义 `dp[i]` 为以 `nums[i]` **结尾**的最大子数组和。递推公式：$dp[i] = \max(nums[i], dp[i-1] + nums[i])$。
> 优化思路：因为当前状态只依赖于前一个状态，可以使用一个变量 `localMax` 来维护。如果前一个累加和为负，则丢弃，从当前数字重新开始计算。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public int maxSubArray(int[] nums) {
        int localMax = nums[0];
        int globalMax = nums[0];
        for (int i = 1; i < nums.length; i++) {
            // 状态转移
            localMax = Math.max(localMax + nums[i], nums[i]);
            globalMax = Math.max(localMax, globalMax);
        }

        return globalMax;

    }
}
```

## 乘积最大子数组-152

类似上面的，返回乘积最大的那个子数组。

> 由于负数乘负数变正数的特性，需要同时维护两个状态：以 $i$ 结尾的**最大乘积** `maxDP[i]` 和**最小乘积** `minDP[i]`。
> 递推公式：
> $maxDP[i] = \max(nums[i], maxDP[i-1] \cdot nums[i], minDP[i-1] \cdot nums[i])$
> $minDP[i] = \min(nums[i], maxDP[i-1] \cdot nums[i], minDP[i-1] \cdot nums[i])$
> 优化思路：同样可以使用变量来代替数组，空间优化至 $O(1)$。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public int maxProduct(int[] nums) {
        int localMax = nums[0];
        int localMin = nums[0];
        int globalMax = nums[0];
        for (int i = 1; i < nums.length; i++) {
            // 防止原localMax的值在更新后丢失
            int preMax = localMax;
            // 为了保证状态的顺利转移，不仅仅需要极大的值，还需要极小的值，因为当前值可能是正，也可能是负
            localMax = Math.max(Math.max(preMax * nums[i], localMin * nums[i]), nums[i]);
            localMin = Math.min(Math.min(preMax * nums[i], localMin * nums[i]), nums[i]);
            // 当然最后我们只需要最大值
            globalMax = Math.max(localMax, globalMax);
        }
        return globalMax;

    }
}
```

## 最长有效括号-32

给你一个只包含左右圆括号的字符串，返回其最长的有效括号子串。

> 定义 `dp[i]` 为以索引 $i$ 结尾的最长有效括号长度。只有当 `s[i] == ')'` 时，`dp[i]` 才可能有效。
> 递推公式：
> - 若 `s[i-1] == '('` (形如 `...()`)，$dp[i] = dp[i-2] + 2$。
> - 若 `s[i-1] == ')'` (形如 `...))`)，且 $s[i - dp[i-1] - 1] == '('$，则 $dp[i] = dp[i-1] + 2 + dp[i - dp[i-1] - 2]$。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    public int longestValidParentheses(String s) {
        int n = s.length();
        int[] dp = new int[n];
        int res = 0;
        for (int i = 1; i < n; i++) {
            // 凡是以'('结尾的，都不有效，所以都是0，所以只需要考虑')'
            if (s.charAt(i) == ')') {
                // 根据上一个字符，又分两种情况来递推:
                // 与上一个字符刚好组成一个有效的括号对
                if (s.charAt(i - 1) == '(') {
                    dp[i] = i - 2 >= 0 ? 2 + dp[i - 2] : 2;
                }

                // 不与上一个字符构成一个有效的括号对，可能与更前面的字符构成有效的括号对
                if (s.charAt(i - 1) == ')') {
                    int match = i - dp[i - 1] - 1;
                    // 检查匹配到的字符是不是'('，且match大于零
                    // 只有在同时满足这两个条件后，才允许更新长度
                    if (match >= 0 && s.charAt(match) == '(') {
                        int cur = dp[i - 1] + 2;
                        // 如果在match之前还有元素，则也要考虑进去
                        if (match - 1 >= 0) {
                            cur += dp[match - 1];
                        }
                        // 完成最终的赋值
                        dp[i] = cur;
                    }
                }
                // 比较
                res = Math.max(res, dp[i]);
            }
        }
        return res;

    }
}
```

## **不同路径-62**

一个 m 行 n 列的格子。机器人站在左上角，每次只能向下或向右移动一步，问一共有多少种方式可以到达最右下角。

![image.png](../Assets/Dynamic%20Programming/image%201.png)

> 二维网格 DP。定义 `dp[i][j]` 为到达 $(i, j)$ 的路径数。递推公式：$dp[i][j] = dp[i-1][j] + dp[i][j-1]$。
> 优化思路：空间压缩。因为当前行只依赖于上一行和当前行的前一个元素，可以使用一维数组滚动更新。`dp[j] = dp[j] + dp[j-1]`（等式右边的 `dp[j]` 代表来自上方，`dp[j-1]` 代表来自左方）。
>
> Time: $O(m \cdot n)$, Space: $O(n)$

```java
class Solution {
    public int uniquePaths(int m, int n) {
        // 定义二维dp数组，最终的解是dp[m-1][n-1]
        int[][] dp = new int[m][n];
        // 初始化dp数组（状态转移方程的右边的初始值）
        for (int i = 0; i < m; i++) {
            dp[i][0] = 1;
        }
        for (int j = 0; j < n; j++) {
            dp[0][j] = 1;
        }
        // 利用状态转移方程遍历棋盘（类似填充，上面两步是填充了首行和首列）
        for (int i = 1; i < m; i++) {
            for (int j = 1; j < n; j++) {
                dp[i][j] = dp[i - 1][j] + dp[i][j - 1];
            }
        }
        
        return dp[m-1][n-1];
    }
}
```

**空间优化：**

```java
class Solution {
    public int uniquePaths(int m, int n) {
        // 由于我们本质上只需要**同列上一行的数据**和**同一行刚刚更新的一列的数据**，
        // 所以可以进行空间优化，使用滚动数组
        int[] dp = new int[n];
        // 第一行（同时其实也设置好了第一列，下面还是从j = 1开始遍历，确保第一列始终是我们想要的1）
        Arrays.fill(dp, 1);
        // 同样遍历，对每一行的每一列数据赋值
        for (int i = 1; i < m; i++) {
            for (int j = 1; j < n; j++) {
                dp[j] = dp[j] + dp[j - 1]; // 同列上一行 + 同行刚刚更新的列
            }
        }
        return dp[n - 1];

    }

}
```

## 不同路径II-63

给你一个有障碍的棋盘，有障碍的格子用 1 表示，没有障碍的格子用 0 表示。机器人在左上角，同样每次都只能向右或向下移动。问一共有多少种方式到达右下角。

> 在路径规划中加入障碍物检查。
> 递推公式：若 `grid[i][j]` 有障碍，则 $dp[i][j] = 0$；否则 $dp[i][j] = dp[i-1][j] + dp[i][j-1]$。
> 优化思路：同“不同路径”，使用一维滚动数组。注意：在遍历到有障碍物的格子时，需显式地将 `dp[j]` 置为 0。
>
> Time: $O(m \cdot n)$, Space: $O(n)$

```java
class Solution {
    public int uniquePathsWithObstacles(int[][] obstacleGrid) {
        int m = obstacleGrid.length;
        int n = obstacleGrid[0].length;
        int dp[][] = new int[m][n];
        // 初始状态
        for (int i = 0; i < m && obstacleGrid[i][0] == 0; i++) {
            dp[i][0] = 1;
        }
        for (int j = 0; j < n && obstacleGrid[0][j] == 0; j++) {
            dp[0][j] = 1;
        }
        // 状态转移，遍历
        for (int i = 1; i < m; i++) {
            for (int j = 1; j < n; j++) {
                // 注意还要判断当前格子有没有障碍物
                dp[i][j] = (obstacleGrid[i][j] == 0) ? dp[i - 1][j] + dp[i][j - 1] : 0;
            }
        }

        return dp[m - 1][n - 1];

    }
}
```

**空间优化：**

```java
class Solution {
    public int uniquePathsWithObstacles(int[][] obstacleGrid) {
        int m = obstacleGrid.length;
        int n = obstacleGrid[0].length;
        int dp[] = new int[n];
        // 初始状态，空间优化，处理第一行的各列的情况（没有顺便处理第一列的情况）
        for (int j = 0; j < n && obstacleGrid[0][j] == 0; j++) {
            dp[j] = 1;
        }

        // 状态转移，遍历，第二行开始，
        for (int i = 1; i < m; i++) {
            // 上面的处理是不完整的，因为我们还需要处理第一列剩下的格子，逐行处理即可
            // 如果当前行的第一个格子是障碍，那么直接设置为0，否则自动继承上一个格子的值——注意不能设置为1，
            // 因为如果上一个格子已经是障碍，那么路径其实已经被切断，只能继承0的结果
            if (obstacleGrid[i][0] == 1) {
                dp[0] = 0;
            }
            for (int j = 1; j < n; j++) {
                // dp[j-1]存放的是左边的刚刚更新过的值，dp[j]放的是上一行的数据
                dp[j] = (obstacleGrid[i][j] == 0) ? dp[j - 1] + dp[j] : 0;
            }
        }

        return dp[n - 1];

    }
}
```

## 最小路径和-64

给你一个仅仅包含非负整数的网格，求从左下角到右下角的路径中，和最小的那一个，返回这个路径和。（同样，每次只能向下或向右移动一步）

> 定义 `dp[i][j]` 为到达 $(i, j)$ 的最小路径和。递推公式：$dp[i][j] = grid[i][j] + \min(dp[i-1][j], dp[i][j-1])$。
> 优化思路：使用一维滚动数组。$dp[j] = grid[i][j] + \min(dp[j], dp[j-1])$（其中 `dp[j]` 代表上方值，`dp[j-1]` 代表左方值）。
>
> Time: $O(m \cdot n)$, Space: $O(n)$

```java
class Solution {
    public int minPathSum(int[][] grid) {
        int m = grid.length;
        int n = grid[0].length;
        // 状态定义：dp[i][j]为从（0，0）到位置（i,j）的最小路径和
        int[][] dp = new int[m][n];
        
        // 初始化：
        // 起点
        dp[0][0] = grid[0][0];
        // 第一列
        for (int i = 1; i < m; i++) {
            dp[i][0] = dp[i - 1][0] + grid[i][0];
        }
        // 第一行
        for (int j = 1; j < n; j++) {
            dp[0][j] = dp[0][j - 1] + grid[0][j];
        }

        // 状态转移，遍历其他格子
        for (int i = 1; i < m; i++) {
            for (int j = 1; j < n; j++) {
                dp[i][j] = grid[i][j] + Math.min(dp[i - 1][j], dp[i][j - 1]);
            }
        }
        
        // 返回结果
        return dp[m - 1][n - 1];

    }
}
```

**空间优化：**

```java
class Solution {
    public int minPathSum(int[][] grid) {
        int m = grid.length;
        int n = grid[0].length;
        // 定义一维dp
        int dp[] = new int[n];
        // 初始化一维dp，第一行的各列
        dp[0] = grid[0][0];
        for (int j = 1; j < n; j++) {
            dp[j] = dp[j - 1] + grid[0][j];
        }
        // 从第二行开始遍历各列
        for (int i = 1; i < m; i++) {
            // 全局变量
            dp[0] += grid[i][0];
            for (int j = 1; j < n; j++) {
                dp[j] = Math.min(dp[j - 1], dp[j]) + grid[i][j];
            }
        }

        return dp[n - 1];

    }
}
```

## 编辑距离-72

给你两个单词 `word1` 和 `word2`， 请返回将 `word1` 转换成 `word2` 所使用的最少操作数。你可以对 `word1` 进行插入、删除和替换一个字符的操作。

> 定义 `dp[i][j]` 为将 `word1` 前 $i$ 个字符转换为 `word2` 前 $j$ 个字符所需的最少操作数。
> 递推公式：
> - 若 `word1[i-1] == word2[j-1]`，则 $dp[i][j] = dp[i-1][j-1]$。
> - 否则，$dp[i][j] = \min(\text{删除}, \text{插入}, \text{替换}) + 1 = \min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1]) + 1$。
> 优化思路：类似 LCS，使用一维数组压缩空间。需要使用 `leftUp` 变量暂存左上角的值（即 $dp[i-1][j-1]$）。
>
> Time: $O(m \cdot n)$, Space: $O(n)$

```java
class Solution {
    public int minDistance(String word1, String word2) {
        int m = word1.length();
        int n = word2.length();
        // dp[i][j]为将word1[i]转变为word2[j]所需要的最少操作数
        int[][] dp = new int[m + 1][n + 1];
        // 初始化
        dp[0][0] = 0;
        // word1有长度而word2没有长度
        for (int i = 1; i <= m; i++) {
            // 删除i次
            dp[i][0] = i;
        }
        // word2有长度而word1没有长度
        for (int j = 1; j <= n; j++) {
            // 添加j次
            dp[0][j] = j;
        }
        // 状态转移
        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
		            // 比较两个字符串的尾部字符
                if (word1.charAt(i - 1) == word2.charAt(j - 1)) {
                    dp[i][j] = dp[i - 1][j - 1];
                } else {
                    // 在word1的后面添加；删除word1的字符;替换word1的字符
                    dp[i][j] = Math.min(Math.min(dp[i][j - 1], dp[i - 1][j]), dp[i - 1][j - 1]) + 1;
                }
            }
        }
        return dp[m][n];

    }
}
```

**空间优化：**

```java
class Solution {
    public int minDistance(String word1, String word2) {
        int m = word1.length();
        int n = word2.length();
        int dp[] = new int[n + 1];
        // 初始化第一行，有word2而无word1
        for (int j = 0; j <= n; j++) {
            // 添加j次
            dp[j] = j;
        }

        // 状态转移，第二行开始遍历
        for (int i = 1; i <= m; i++) {
            // 需要先储存左上角的值，初始设置为dp[0]，这是对上一行进行滚动的起点
            int leftup = dp[0];

            // 有word1而无word2的情况，删除i次
            dp[0] = i;
            for (int j = 1; j <= n; j++) {
		            // 上一行的值会逐步丢失，这里记录它是为了保存左上角的值，下一个内循环继续用
                int tmp = dp[j];
                if (word1.charAt(i - 1) == word2.charAt(j - 1)) {
                    dp[j] = leftup;
                } else {
                    // 插入、删除、替换
                    // 类似完全背包
                    dp[j] = 1 + Math.min(Math.min(dp[j - 1], dp[j]), leftup);
                }
                // dp[j]已更新，但我们进入下一列的遍历是需要用到它的。
                // 在进入下一列的遍历之前把tmp赋值给leftup，leftup自然而然地成为下一个dp[j]的左上角
                leftup = tmp; 
            }
        }

        return dp[n];

    }
}
```

## 最长回文子串-5

给你一个字符串，返回这个字符串中最长的回文子串。返回一个满足题意的子串即可。

> 定义 `dp[i][j]` 为子串 $s[i \dots j]$ 是否为回文串。
> 递推公式：$dp[i][j] = (s[i] == s[j]) \land (j - i + 1 < 3 \lor dp[i+1][j-1])$。
> 遍历顺序：为了保证计算 `dp[i][j]` 时 `dp[i+1][j-1]`（左下角）已知，必须**从下往上**遍历 $i$，**从左往右**遍历 $j$。
>
> Time: $O(n^2)$, Space: $O(n^2)$

```java
class Solution {
    public String longestPalindrome(String s) {
        int n = s.length();
        // dp[i][j]，索引从i到j的子串是不是回文子串
        // dp[i][j] = (s[i] == s[j] ) && ((j-i+1<3) || dp[i+1][j-1]))
        boolean[][] dp = new boolean[n][n];

        // 初始化，所有长度为1的子串都是回文子串
        for (int i = 0; i < n; i++) {
            dp[i][i] = true;
        }

        // 收集结果用
        int largest = 0;
        int start = 0;

        // 状态转移，注意遍历的顺序
        // 必须是从下到上，从左到右，因为我们需要左下方的值来得到当前的值
        for (int i = n - 1; i >= 0; i--) {
            // j必须大于等于i
            for (int j = i; j < n; j++) {
                // 条件一：头尾字符相等
                // 条件二：包含头尾当前子串的长度为1或2；或去掉头尾后剩下的子串为回文子串
                if (s.charAt(i) == s.charAt(j) && (j - i + 1 <= 2 || dp[i + 1][j - 1])) {
                    dp[i][j] = true;
                    // 找到了一个新的回文子串，马上收集结果
                    int len = j - i + 1;
                    if (len > largest) {
                        largest = len;
                        start = i;
                    }
                }
            }
        }

        // 返回结果
        return s.substring(start, start + largest);
    }
}
```

## 最大正方形-221

在一个由 `'0'` 和 `'1'` 组成的二维矩阵内，找到只包含 `'1'` 的最大正方形，并返回其面积。

> 定义 `dp[i][j]` 为以 $(i, j)$ 为右下角的最大正方形的边长。
> 递推公式：若 $matrix[i][j] == '1'$，则 $dp[i][j] = \min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1]) + 1$。
> 解释：当前格子能否构成更大的正方形，受限于其上方、左方、左上方三个方向中最小的那个正方形边长（短板效应）。
>
> Time: $O(m \cdot n)$, Space: $O(m \cdot n)$

```java
class Solution {
    public int maximalSquare(char[][] matrix) {
        int n = matrix.length;
        int m = matrix[0].length;
        // dp[i][j]为以索引(i,j)为右下角的最大正方形的边长
        int[][] dp = new int[n][m];
        // 注意最终是返回所有的dp[i][j]中最大的那个，所以是需要记录的
        int largest = 0;

        // 状态转移
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                if (matrix[i][j] == '1') {
                    if (i == 0 || j == 0) {
                        // 加一个if条件判断来处理边界情况（初始化）即可，保持代码的简洁性
                        dp[i][j] = 1;
                    } else {
                        // 只有上方、左方和左上方都有正方形，才能保证当前这一个格子能够合法向外面扩展
                        // 扩展的程度由上方、左方、左上方的“交集“决定，类似于水桶效应，故应为min
                        dp[i][j] = 1 + Math.min(Math.min(dp[i - 1][j], dp[i][j - 1]), dp[i - 1][j - 1]);
                    }
                    // 更新记录
                    largest = Math.max(dp[i][j], largest);
                }
            }
        }

        return largest * largest;
    }
}
```