# Backtracking

[https://leetcode.cn/problem-list/q456F39p/](https://leetcode.cn/problem-list/q456F39p/)

## 组合-77

求[1,n]，大小为k的所有组合。[1,n] 已经排好序。不可以重复。返回所有组合。所有的元素只能使用一次。

> 将问题抽象为树形结构，树的宽度为 $n$，深度为 $k$。使用回溯法，通过维护一个 `startIndex` 来控制每一层递归的搜索起点，确保生成的组合不包含重复（如 `[1,2]` 和 `[2,1]` 视为同一个）。当剩余可选元素不足以凑齐 $k$ 个时，直接剪枝停止搜索。
>
> Time: $O(k \cdot C(n, k))$, Space: $O(k)$

```java
class Solution {
    private List<Integer> path = new ArrayList<>();
    private List<List<Integer>> res = new ArrayList<>();

    public List<List<Integer>> combine(int n, int k) {
        backtracking(n, k, 1);
        return res;
    }

    public void backtracking(int n, int k, int startIndex) {
        if (path.size() == k) { // 大小到了k
            res.add(new ArrayList<>(path));
            return;
        }

        for (int i = startIndex; n - i + 1 >= k - path.size(); i++) { // 剪枝是这样减
            path.add(i);
            backtracking(n, k, i + 1); // 所有的元素只能使用一次
            path.remove(path.size() - 1);
        }
    }
}
```

## 组合总和III-216

只使用数字1~9，每个数只能用一次。求相加之和为n的k个数的所有组合。

> 在组合问题的基础上增加了数值和的约束。同样使用 `startIndex` 避免重复。在递归过程中实时维护当前的路径和 `sum`。剪枝条件升级：若 `sum` 超过目标值，或路径长度加上剩余数字不足 $k$ 个，则停止搜索。
>
> Time: $O(k \cdot C(9, k))$, Space: $O(k)$

```java
class Solution {
    private List<Integer> path = new ArrayList<>();
    private List<List<Integer>> res = new ArrayList<>();

    public List<List<Integer>> combinationSum3(int k, int n) {
        backtracking(k, n, 0, 1);
        return res;

    }

    public void backtracking(int k, int target, int sum, int startIndex) {
        if (path.size() == k) { // 有了k个数，进行判断
            if (sum == target) {
                res.add(new ArrayList<>(path));
            }
        }

        for (int i = startIndex; 9 - i + 1 >= k - path.size() && sum + i <= target; i++) { // 剪枝的逻辑也是类似77的，第一个选项是startIndex，从它开始合法不意味着随着i的更新，同一层后面所有的选项也合法，因为数可能会不够用。所以是动态的i参与运算。以及这里更不是i = 1开始。
            path.add(i);
            backtracking(k, target, sum + i, i + 1); // i才是实际的选项，以之为基础传参，作为下一层的startIndex
            path.remove(path.size() - 1);
        }
    }
}
```

## 组合总和-39

给你一个没有重复元素的数组，返回总和等于目标的所有组合，每个元素可以选多次。

> 这是一个允许元素重复使用的组合问题。先对数组进行排序以便剪枝。递归时，下一层的 `startIndex` 保持为当前索引 `i`（而非 `i+1`），表示当前元素可被重复选择。如果当前累加和加上当前元素已超过目标值，则后续更大的元素均无需尝试，直接剪枝。
>
> Time: $O(S)$ (S为所有可行解的长度之和), Space: $O(target/min(candidates))$

```java
class Solution {
    public List<Integer> path = new ArrayList<>();
    public List<List<Integer>> res = new ArrayList<>();

    public List<List<Integer>> combinationSum(int[] candidates, int target) {
        Arrays.sort(candidates);
        backtracking(candidates, target, 0, 0);
        return res;
    }

    public void backtracking(int[] candidates, int target, int sum, int startIndex) {
        if (sum == target) {
            res.add(new ArrayList<>(path));
            return;
        }

        for (int i = startIndex; i < candidates.length && sum + candidates[i] <= target; i++) {
            path.add(candidates[i]);
            backtracking(candidates, target, sum + candidates[i], i); // 下一层继续传入i，既不是i+1，也不是startIndex。既保证每个元素可以使用多次，又保证了最终没有重复的组合（挨个挨个来）
            path.remove(path.size() - 1);
        }

    }
}
```

## 组合总和II-82

与39不同的地方：给定的数组可能有重复数字；每一个数字在每个组合中只能使用一次。（最后的组合中可以有相同的数字，但它们的数组中的索引是不同的）

> 关键在于处理数组中的重复元素以避免生成重复的组合。首先对数组排序，将相同的元素相邻排列。在回溯搜索时，若当前元素与前一个元素相同，且前一个元素未在当前路径（树枝）中使用（即 `i > startIndex`），则说明是同一树层的重复尝试，应直接跳过。
>
> Time: $O(n \cdot 2^n)$, Space: $O(n)$

```java
class Solution {
    private List<Integer> path = new ArrayList<>();
    private List<List<Integer>> res = new ArrayList<>();

    public List<List<Integer>> combinationSum2(int[] candidates, int target) {
        Arrays.sort(candidates);
        backtracking(candidates, target, 0, 0);
        return res;
    }

    public void backtracking(int[] candidates, int target, int sum, int startIndex) {
        if (sum == target) {
            res.add(new ArrayList<>(path));
            return;
        }

        for (int i = startIndex; i < candidates.length && sum + candidates[i] <= target; i++) {
            if (i > startIndex && candidates[i] == candidates[i - 1]) {
                continue;
            } // 不同的地方之一，此选项无效，continue换一个入口
            path.add(candidates[i]);
            backtracking(candidates, target, sum + candidates[i], i + 1); // 不同的地方之二，每一个元素只能用一次
            path.remove(path.size() - 1);
        }
    }
}
```

## 电话号码的字母组合-17

2-9的电话号码按键，给你一个按键的组合，比如“23”，返回可能的所有结果。返回的结果为`List<String>`。

> 将问题看作在不同的集合之间进行组合。每一个数字代表递归树的一层，该数字对应的字母集合即为该层的所有分支。递归向下时，索引 `index` 指向下一个数字。遍历当前数字对应的所有字母，依次拼接到路径中进入下一层。
> 
> Time: $O(4^n \cdot n)$, Space: $O(n)$

```java
class Solution {
    private String[] mapping = { "", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz" }; // 字面量
    private List<String> res = new ArrayList<>();

    public List<String> letterCombinations(String digits) {
        backtracking(digits, 0, new StringBuilder()); // StringBuilder用于将字符贴在字符串后面
        return res;

    }

    public void backtracking(String digits, int index, StringBuilder stringBuilder) {
        if (index == digits.length()) {
            res.add(stringBuilder.toString()); // 将stringbuilder转变为正规字符串
            return;
        }

        char digitChar = digits.charAt(index);
        int mappingIndex = digitChar - '0';
        String choices = mapping[mappingIndex];
        for (int i = 0; i < choices.length(); i++) {
            char choice = choices.charAt(i);
            stringBuilder.append(choice); // append字符
            backtracking(digits, index + 1, stringBuilder);
            stringBuilder.deleteCharAt(stringBuilder.length() - 1); // 方法
        }
    }

}
```

## 分割回文串-131

给你一个字符串，将它分割为一系列的回文字串，返回所有可能的分割方案。比如s为`“aab”`，所有可能的结果为`[["aa", "b"], ["a", "a", "b"]]` 。

> 将切割问题抽象为组合问题。切割线就是组合的边界。每一层递归尝试在当前字符串的 `startIndex` 到 `i` 之间切一刀。如果切出来的子串是回文串，则将其加入路径，并对剩余的子串继续递归切割；否则直接跳过，尝试下一个切割位置。
>
> Time: $O(n \cdot 2^n)$, Space: $O(n)$

```java
class Solution {
    public List<List<String>> result = new ArrayList<>();
    public List<String> path = new ArrayList<>();

    public List<List<String>> partition(String s) {
        backtracking(s, 0);
        return result;
    }

    public void backtracking(String s, int startindex) {
        // 如果这条路径顺利通过检查到达末端，则添加并返回
        if (startindex == s.length()) {
            result.add(new ArrayList<>(path));
            return;
        }

        // 没有触发终止条件，写单层逻辑，收敛
        // 这里的选项变成了切割的可能性
        for (int i = startindex; i < s.length(); i++) {
            String sub = s.substring(startindex, i + 1);
            if (isPalindrome(sub)) {
                path.add(sub);
                backtracking(s, i+1);
                path.remove(path.size() - 1);
            }
        }

    }

    public Boolean isPalindrome(String s) {
        int left = 0;
        int right = s.length() - 1;
        while (left < right) {
            if (s.charAt(left) != s.charAt(right)) {
                return false;
            }
            left++;
            right--;
        }
        return true;

    }
}
```

## 复原IP地址-93

给你一个数字字符串，返回所有可能的ip地址的集合。比如s为`"25525511135"`，则返回`["255.255.11.135","255.255.111.35"]` 。

> 属于有限制的切割问题。递归树的深度固定为 4（IP地址有4段）。每一段的长度可以是 1 到 3。对每一段进行合法性校验：不能有前导 0（除非是数字0本身），且数值必须在 0 到 255 之间。只有当成功切分出 4 段且字符串刚好用完时，才记录结果。
>
> Time: $O(3^4)$, Space: $O(1)$ (recursion depth is fixed at 4)

```java
class Solution {
    public List<String> result = new ArrayList<>();
    // 使用数组来构建路径，数组中存放的是4个有效字段
    String[] path = new String[4];

    public List<String> restoreIpAddresses(String s) {
        if (s == null || s.length() < 4 || s.length() > 12) {
            return result;
        }
        backtracking(s, 0, 0);
        return result;
    }

    public void backtracking(String s, int startIndex, int segmentId) {
        // 成功收集到四段地址，进行验证
        if (segmentId == 4) {
            if (startIndex == s.length()) {
                // 数组方法
                result.add(String.join(".", path));
                return;
            }
            return;
        }
        // 还没有收集到四段，在当前层处理，继续收敛
        // 每一层只有三个选择
        for (int i = startIndex; i < startIndex + 3; i++) {
            // 预防边界溢出的情况。索引超过有效范围，从这里开始是无效选择，直接break整个树层
            if (i > s.length() - 1) {
                break;
            }
            String sub = s.substring(startIndex, i + 1);
            if (isValid(sub)) {
                // 把有效子串放进数组
                path[segmentId] = sub;
                // 递归
                backtracking(s, i + 1, segmentId + 1);
                // 隐式撤销，下一次循环（当前层的不同探测路径）会覆盖掉path[segmentId]的值
            }

        }
    }

    // helper
    public Boolean isValid(String sub) {
        if (sub.length() == 1) {
            return true;
        }

        if (sub.charAt(0) == '0') {
            return false;
        }

        int num = Integer.parseInt(sub);
        if (num > 0 && num <= 255) {
            return true;
        }

        return false;
    }
}
```

## 子集-78

给你一个没有重复元素的数组，返回该数组所有可能的**子集**。子集和子集不能重复。比如nums为`[1,2,3]` ，那么所有可能的子集就是`[[],[1],[2],[1,2],[3],[1,3],[2,3],[1,2,3]]`。

> 这是一个遍历整棵回溯树的过程。与组合问题不同，子集问题需要收集树上的每一个节点，而不仅仅是叶子节点。递归时使用 `startIndex` 控制选择范围。每次进入递归函数，都将当前路径上的元素作为一个新的子集加入结果集。
>
> Time: $O(n \cdot 2^n)$, Space: $O(n)$

```java
class Solution {
    List<List<Integer>> result = new ArrayList<>();
    List<Integer> path = new ArrayList<>();

    public List<List<Integer>> subsets(int[] nums) {
        // 处理特殊情况，简化后续逻辑
        result.add(new ArrayList<>(path));
        backtracking(nums, 0);
        return result;
    }

    // 子集问题，在每一个节点收集结果，而不是在叶子节点收集结果
    public void backtracking(int[] nums, int startIndex) {
        if (startIndex == nums.length) {
            return;
        }

        // 单层逻辑
        for (int i = startIndex; i < nums.length; i++) {
            path.add(nums[i]);
            // 立即收集结果（这一步不需要回溯）
            result.add(new ArrayList<>(path));
            backtracking(nums, i + 1);
            path.remove(path.size() - 1);
        }

    }

}
```

## 子集II-90

和子集的要求一样，但这一次集合可能有相同的元素。比如nums为`[1,2,2]` ，所有可能的子集为`[[],[1],[1,2],[1,2,2],[2],[2,2]]` 。

> 结合了“子集”和“去重”的逻辑。首先对数组排序。在回溯过程中，沿途收集所有节点。利用 `if (i > startIndex && nums[i] == nums[i-1])` 逻辑进行树层去重，确保同一层级不会选择相同的元素作为分支起点，从而避免重复子集。
>
> Time: $O(n \cdot 2^n)$, Space: $O(n)$

```java
class Solution {
    List<List<Integer>> result = new ArrayList<>();
    List<Integer> path = new ArrayList<>();

    public List<List<Integer>> subsetsWithDup(int[] nums) {
        // in place
        Arrays.sort(nums);
        result.add(new ArrayList<>(path));
        backtracking(nums, 0);
        return result;
    }

    public void backtracking(int[] nums, int startIndex) {
        if (startIndex == nums.length) {
            return;
        }

        // 树层去重的逻辑
        for (int i = startIndex; i < nums.length; i++) {
            if (i == startIndex || nums[i] != nums[i - 1]) {
                path.add(nums[i]);
                // 立即收集结果
                result.add(new ArrayList<>(path));
                backtracking(nums, i + 1);
                path.remove(path.size() - 1);
            }
        }
    }
}
```

## 全排列-46

给你一个不含有重复元素的数组，返回所有的全排列。比如nums为`[1,2,3]` ，那么结果为`[[1,2,3],[1,3,2],[2,1,3],[2,3,1],[3,1,2],[3,2,1]]`。

> 排列问题关注顺序，每次递归都从头遍历数组。利用一个布尔数组 `used` 记录当前路径中已经使用的元素，跳过已选元素。当路径长度等于数组长度时，说明找到了一个全排列。
>
> Time: $O(n \cdot n!)$, Space: $O(n)$

```java
class Solution {
    private List<List<Integer>> result = new ArrayList<>();
    private List<Integer> path = new ArrayList<>();
    // 在更新路径的同时维护这条路径已经使用过的元素（故在路径撤销的的时候，这个记录仪也要撤销）
    boolean[] used;

    public List<List<Integer>> permute(int[] nums) {
        used = new boolean[nums.length];
        backtracking(nums);
        return result;
    }

    public void backtracking(int[] nums) {
        // 确定终止条件
        if (path.size() == nums.length) {
            result.add(new ArrayList<>(path));
            return;
        }

        // 选择-递归-回溯三部曲
        // 排列问题不像组合问题需要startIndex来更新索引，而是
        // 需要对每一个元素判断它有没有被使用过，如果没有被使用过，那么就可以被添加到路径中，
        // 否则选择无效不需要被处理
        for (int i = 0; i < nums.length; i++) {
            if (used[i]) {
                continue;
            }
            // 连同记录一起维护路径
            used[i] = true;
            path.add(nums[i]);
            backtracking(nums);
            used[i] = false;
            path.remove(path.size() - 1);
        }

    }
}
```

## 全排列II-47

给你一个可能有重复元素的数组，返回所有的全排列。

> 在全排列的基础上增加了去重逻辑。首先对数组排序。使用 `used` 数组记录使用情况。对于重复元素 `nums[i] == nums[i-1]`，如果 `!used[i-1]` 为真，说明前一个相同元素在当前层已经被回溯重置了，此时若再选 `nums[i]` 会产生重复排列，因此必须跳过。
>
> Time: $O(n \cdot n!)$, Space: $O(n)$

```java
class Solution {
    List<List<Integer>> result = new ArrayList<>();
    List<Integer> path = new ArrayList<>();
    boolean[] used;

    public List<List<Integer>> permuteUnique(int[] nums) {
        // 创建路径记录仪
        used = new boolean[nums.length];
        // 升序
        Arrays.sort(nums);
        backtracking(nums);
        return result;
    }

    public void backtracking(int[] nums) {
        if (path.size() == nums.length) {
            result.add(new ArrayList<>(path));
            return;
        }

        for (int i = 0; i < nums.length; i++) {
            if (used[i]) {
                continue;
            }

            // 在排序后，当当前元素等于前一个元素，就要根据前一个元素的状态推断出路径的状态，根据路径的状态来
            // 去重（树层）/不去重（树枝）
            // 考虑最简单的[1,1,2]的情况
            // 当used[i-1]为true时，表示在路径的深度构建中，上一层的used[i] = true的状态成功传到了下一层。这个时候是
            // 可以且应该对当前元素进行操作的；
            // 当used[i-1]为false时，表示此时不处在路径的构建途中，而是索引为i-1的入口已经被探测完、被回溯为false，
            // 即探索者从深度的探索中回来了，回到做选择的地方，这个时候就不应该操作当前元素，这是进行树层去重
            if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) {
                continue;
            }

            used[i] = true;
            path.add(nums[i]);
            backtracking(nums);
            used[i] = false;
            path.remove(path.size() - 1);
        }

    }
}
```

## 括号生成-22

n为有效括号的对数，生成所有有效括号的组合。比如n为3，结果为`["((()))","(()())","(())()","()(())","()()()"]` 。

> 将生成过程看作二叉树，每次选择添加左括号或右括号。为了保证有效性，只有在左括号数量小于 $n$ 时才能添加左括号；只有在右括号数量小于左括号数量时才能添加右括号。
>
> Time: $O(\frac{4^n}{\sqrt{n}})$ (Catalan number), Space: $O(n)$

```java
class Solution {
    private List<String> res = new ArrayList<>();
    private StringBuilder path = new StringBuilder();

    public List<String> generateParenthesis(int n) {
        backtracking(n, 0, 0);
        return res;
    }

    public void backtracking(int n, int close, int open) {
        if (close == n && open == n) {
            res.add(path.toString());
            return;
        }

        if (close < n) { // 选择一：还可以添加新的潜在括号，只要不超过允许的括号对数
            path.append('(');
            backtracking(n, close + 1, open);
            path.deleteCharAt(path.length() - 1); // 撤销选择一，不影响选择二
        }

        if (open < close) { // 选择二：还可以根据既有的'('来创造完整的括号
            path.append(')');
            backtracking(n, close, open + 1);
            path.deleteCharAt(path.length() - 1); // 同样撤销这个选择的影响，不影响将来的决策
        }
    }
}
```

## N皇后-51

在n*n的棋盘上，有多少种放置皇后的方式，使它们不相互攻击。

> 使用回溯法逐行放置皇后。每到达一行，尝试在 0 到 $n-1$ 列中放置皇后。放置前检查：当前列、左上对角线、右上对角线是否已有皇后。若合法则放置并进入下一行，否则回溯。
>
> Time: $O(n!)$, Space: $O(n)$

```java
class Solution {
    List<List<String>> result = new ArrayList<>();
    // 按照题目要求构建棋盘
    char[][] chessboard;

    public List<List<String>> solveNQueens(int n) {
        chessboard = new char[n][n];
        // 初始化棋盘
        for (char[] col : chessboard) {
            // 使用Arrays快速填充一维数组
            Arrays.fill(col, '.');
        }
        backtracking(n, 0);
        return result;
    }

    public void backtracking(int n, int row) {
        if (row == n) {
            // 需要将棋盘的状态转变为“路径”
            result.add(chessboardToPath());
            return;
        }

        for (int col = 0; col < n; col++) {
            if (isValid(n, row, col)) {
                chessboard[row][col] = 'Q';
                // 回溯
                backtracking(n, row + 1);
                chessboard[row][col] = '.';
            }
        }

    }

    // 将当前棋盘的布局转变为能够被添加进结果集合的路径变量
    public List<String> chessboardToPath() {
        List<String> path = new ArrayList<>();
        for (char[] col : chessboard) {
            // String的该方法将一个字符数组 char[] 转换成一个字符串 String
            path.add(String.copyValueOf(col));
        }
        return path;
    }

    public boolean isValid(int n, int row, int col) {
        // 检查正上方是否有攻击
        for (int i = 0; i < row; i++) {
            if (chessboard[i][col] == 'Q') {
                return false;
            }
        }

        // 检查左上方是否有攻击
        for (int i = row - 1, j = col - 1; i >= 0 && j >= 0; i--, j--) {
            if (chessboard[i][j] == 'Q') {
                return false;
            }
        }

        // 检查右上方是否有攻击
        for (int i = row - 1, j = col + 1; i >= 0 && j <= n - 1; i--, j++) {
            if (chessboard[i][j] == 'Q') {
                return false;
            }
        }

        return true;

    }
}
```

## 解数独-37

给定一个预先填满了`.`和`1~9`字符的数独棋盘，该数独只有一个解，返回这个解。

![image.png](../Assets/Backtracking/image.png)

> 使用二维回溯法。寻找棋盘上的下一个空位（`.`），尝试填入 1-9 的数字。填入前检查行、列、九宫格内是否冲突。如果合法则递归填充下一个空位。若所有尝试均失败，则回溯。一旦找到一个可行解，立即返回 `true` 停止搜索。
>
> Time: $O(9^m)$ (m为空白格数), Space: $O(m)$

```java
class Solution {
    public void solveSudoku(char[][] board) {
        backtracking(board);
    }

    public boolean backtracking(char[][] board) {
        // 遍历矩阵中的每一个元素
        for (int row = 0; row < 9; row++) {
            for (int col = 0; col < 9; col++) {
                // 找格子/入口，只在需要填数的地方填数
                if (board[row][col] == '.') {
                    // 尝试数字1-9，注意这里是字符（字符1到9是连贯的）
                    for (char c = '1'; c <= '9'; c++) {
                        // 检查当前数字是否合法
                        if (isValid(row, col, c, board)) {
                            // 做出选择/填入数字
                            board[row][col] = c;
                            // 由于只需要一个结果，收集到之后立即返回即可,不需要继续向下探究新的解
                            if (backtracking(board)) {
                                return true;
                            } else {
                                // 回溯
                                board[row][col] = '.';
                            }
                        }
                    }
                    // 如果所有的尝试都不合法，则回溯到上一层，重掷上一层的选择；
                    // 对于无解的情况也是成立的，最终回溯到第一个选项后发现1-9都无效，直接返回false了。
                    return false;
                }
            }
        }
        //（每次递归都是重新传入更新后的整个数独盘，遍历所有位置）
        // 之前所有的尝试都合法，同时最后所有的位置都填满了，就一路返回true
        return true;

    }

    public boolean isValid(int row, int col, char c, char[][] board) {
        // 技巧：绘制九宫格起点
        int startRow = (row / 3) * 3;
        int startCol = (col / 3) * 3;

        // 检查同一行中有没有相同数字
        for (int i = 0; i < 9; i++) {
            if (board[row][i] == c) {
                return false;
            }
        }

        // 检查同一列中有没有相同数字
        for (int i = 0; i < 9; i++) {
            if (board[i][col] == c) {
                return false;
            }
        }

        // 检查对应九宫格中有没有相同数字
        for (int i = startRow; i < startRow + 3; i++) {
            for (int j = startCol; j < startCol + 3; j++) {
                if (board[i][j] == c) {
                    return false;
                }
            }
        }

        return true;

    }
}
```

## 单词搜索-79

给你一个字符棋盘和一个单词字符串，判断是否能在这个棋盘中找到这个单词。单词的字符在棋盘中要是相邻的，不能重复使用同一个单元格。

![image.png](../Assets/Backtracking/image%201.png)

> 遍历棋盘的每个位置作为起点进行 DFS。在 DFS 中，检查边界越界、字符匹配以及当前格子是否已访问。如果当前字符匹配，标记该格子为已访问，并递归尝试上下左右四个方向。如果四个方向都不可行，则回溯（撤销访问标记）并返回 false。
>
> Time: $O(M \cdot N \cdot 3^L)$, Space: $O(L)$

```java
class Solution {
    public boolean exist(char[][] board, String word) {
        int row = board.length;
        int col = board[0].length;
        boolean[][] visited = new boolean[row][col];
        for(int i = 0; i < row; i++){ // 每一个元素都可能是最初路口
            for(int j = 0; j < col; j++){
                if(backtracking(board, i, j, word, 0, visited)){
                    return true;
                }
            }
        }
        return false;

    }

    public boolean backtracking(char[][] board, int row, int col, String word, int index, boolean[][] visited) {
        if (row < 0 || row > board.length - 1 || col < 0 || col > board[0].length - 1
                || board[row][col] != word.charAt(index) || visited[row][col] == true) {
            return false;
        }

        if (index == word.length() - 1) {
            return true;
        }
        
        visited[row][col] = true;
        boolean res = backtracking(board, row - 1, col, word, index + 1, visited)
                || backtracking(board, row, col - 1, word, index + 1, visited)
                || backtracking(board, row + 1, col, word, index + 1, visited)
                || backtracking(board, row, col + 1, word, index + 1, visited);
        visited[row][col] = false; // 回溯
        return res;
    }
}
```