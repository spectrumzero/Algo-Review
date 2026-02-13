# Trick

[https://leetcode.cn/problem-list/1buJty4H/](https://leetcode.cn/problem-list/1buJty4H/)

## 只出现一次的数字-136

给你一个非空整数数组 `nums` ，除了某个元素只出现一次以外，其余每个元素均出现两次。找出那个只出现了一次的元素。

> 位运算技巧。利用异或运算（XOR）的性质：
> 1. $a \oplus a = 0$
> 2. $a \oplus 0 = a$
> 3. 满足交换律和结合律。
> 将数组中所有元素进行异或，成对的元素会抵消为 0，最终剩下的结果就是只出现一次的那个数。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public int singleNumber(int[] nums) {
        // 异或运算，相同为零，不同为1;与 0 异或得到自身；满足交换律
        int res = 0;
        for(int num: nums){
            res ^= num;
        }
        return res;
        
    }
}
```

## 多数元素-169

给你一个非空整数数组 `nums` ，找出那个出现次数大于 `n/2`  次的元素。

> 摩尔投票法（Boyer-Moore Voting Algorithm）。
> 维护一个 `candidate` 和一个计数器 `count`。遍历数组：
> - 如果 `count == 0`，将当前元素设为 `candidate`。
> - 如果当前元素等于 `candidate`，`count++`。
> - 否则 `count--`。
> 多数元素因为出现次数超过一半，最终一定会留下来。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public int majorityElement(int[] nums) {
        int candidate = nums[0];
        int count = 1;
        for (int i = 1; i < nums.length; i++) {
            if (nums[i] == candidate) {
		            // 加一条命
                count++;
            } else {
                // 不相等，就要相互抵消
                // 但如果此时 count 已经为 0，则当前的数就是要登基的数了
                if (count == 0) {
                    candidate = nums[i];
                } else {
                    // 不为0,表示还可以继续抵消
                    count--;
                }
            }
        }
        return candidate;

    }
}
```

## 颜色分类-75

原地对一个乱序数组中的 0, 1, 2 排序。乱序数组中只有 0, 1, 2。

> 荷兰国旗问题（三路快排 Partition）。
> 维护三个指针：`left`（0 的右边界）、`right`（2 的左边界）、`cur`（当前遍历指针）。
> - 若 `nums[cur] == 0`：交换 `nums[cur]` 和 `nums[left]`，`left++`, `cur++`。
> - 若 `nums[cur] == 1`：`cur++`。
> - 若 `nums[cur] == 2`：交换 `nums[cur]` 和 `nums[right]`，`right--`（此时不移动 `cur`，因为换过来的数还没检查）。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public void sortColors(int[] nums) {
        // left的左边（不含left）已经被处理好了，都是1；right的右边（不含right）也都已经被处理好了，都是2
        // [left, right]是需要被处理的，边界不要随便动，选择使用一个 cur 指针
        int left = 0, right = nums.length - 1;
        int cur = 0;
        while (cur <= right) {
            // 如果为1,没有任何要动的元素，cur继续往前
            // 这样事实上让 [left,cur) 这个区间的元素始终为 1
            if (nums[cur] == 1) {
                cur++;
            }
            // 如果为0，则放到left的左边，即交换。注意 left 的位置上肯定为 1，交换过来后便无需检查，只更新 cur 即可
            else if(nums[cur] == 0){
                swap(nums, cur, left);
                // 左边界更新
                left++;
                // 交换过来的数字肯定为 1，也更新 cur，以此来检查下一个位置
                // 必须更新不能放在下一轮，一方面因为我们模型的定义就是这样，cur 探路怎么能探到后面去了？另一方面不遵循这种定义就会发生实际的问题
                cur++;
            }
            // 如果为 2，放到右边 
            else {
                swap(nums, cur, right);
                // 右边界更新,下一轮确认交换过来的元素后才能根据条件更新 cur 的索引
                right--;
            }
        }

    }

    public void swap(int[] nums, int i, int j) {
        int tmp = nums[i];
        nums[i] = nums[j];
        nums[j] = tmp;
    }
}
```

## 下一个排列-31

原地修改，将当前数组排列修改为它的下一个字典序升序排列。如果不存在更大的排列，则排为最小的排列。

**示例 1：**

```
输入：nums = [1,2,3]
输出：[1,3,2]
```

**示例 2：**

```
输入：nums = [3,2,1]
输出：[1,2,3]
```

> 两遍扫描法。
> 1. 从后往前找第一个相邻升序对 `(i, i+1)`，满足 `nums[i] < nums[i+1]`。`i` 即为需要替换的小数位置。
> 2. 如果找不到，说明全是降序，直接反转数组即可。
> 3. 从后往前找第一个大于 `nums[i]` 的数 `nums[j]`（大数）。
> 4. 交换 `nums[i]` 和 `nums[j]`。
> 5. 反转 `i` 之后的所有元素（使其变为升序，从而获得最小的后缀）。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public void nextPermutation(int[] nums) {
        // 上升前的转折点
        int pivot = -1;
        int n = nums.length - 1;
        // 寻找最靠右边的转折点
        for (int i = n; i >= 1; i--) {
            if (nums[i - 1] < nums[i]) {
                pivot = i - 1;
                break;
            }
        }
        // 没有上升的转折点，整个数组都是降序，就是最大排列，反转重排即可
        if (pivot == -1) {
            reverse(nums, 0, n);
            return;
        }

        // 找到了，则找到这个转折点后面略比它大一点的元素（这个时候，转折点的后面一定至少存在一个这样的元素；另外转折点后面也是一个最大排列，即降序排列）
        for (int i = n; i > pivot; i--) {
            if (nums[i] > nums[pivot]) {
                // 交换
                swap(nums, pivot, i);
                // 反转这个降序的排列为升序，这样整个数组就是最小的比上一个排列更大的排列
                reverse(nums, pivot + 1, n);
                return;
            }
        }
    }

    public void swap(int[] nums, int i, int j) {
        int tmp = nums[i];
        nums[i] = nums[j];
        nums[j] = tmp;
    }

    public void reverse(int[] nums, int start, int end) {
        // 双指针反转数组
        int left = start, right = end;
        while (left < right) {
            swap(nums, left, right);
            left++;
            right--;
        }

    }
}
```

## 字符串相加-415

给定两个字符串形式的非负整数 `num1` 和 `num2` ，计算它们的和并同样以字符串形式返回。

> 模拟竖式加法。从字符串尾部（个位）开始，逐位相加。维护一个 `carry`（进位）。
> `sum = x + y + carry`，当前位为 `sum % 10`，进位为 `sum / 10`。
> 最后若有进位需补上，并将结果反转。
>
> Time: $O(\max(N, M))$, Space: $O(1)$ (ignoring result)

```java
class Solution {
    public String addStrings(String num1, String num2) {
        StringBuilder builder = new StringBuilder();
        int i = num1.length() - 1, j = num2.length() - 1, carry = 0;
        while (i >= 0 || j >= 0 || carry > 0) {
            int op1 = i >= 0 ? num1.charAt(i) - '0' : 0;
            int op2 = j >= 0 ? num2.charAt(j) - '0' : 0;
            int sum = op1 + op2 + carry;
            builder.append(sum % 10);
            carry = sum / 10;
            i--;
            j--;
        }
        // 个十百千万 -> 万千百十个
        return builder.reverse().toString();

    }
}
```

## 缺失的第一个正数-41

给你一个未排序的整数数组 `nums` ，找出其中没有出现的最小正整数。时间复杂度限制为 O(n) 并且只使用常数级别额外空间。

```
输入：nums = [3,4,-1,1]
输出：2
解释：1 在数组中，但 2 没有。
```

> 原地哈希。将数组视为哈希表，规则是：数值 `x` 应该放在索引 `x-1` 的位置上。
> 遍历数组，将范围在 `[1, n]` 且未在正确位置上的数交换到正确位置。
> 再次遍历，第一个满足 `nums[i] != i + 1` 的位置 `i`，其对应的缺失正数即为 `i + 1`。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public int firstMissingPositive(int[] nums) {
        int n = nums.length;
        // 第一次遍历，全部归位
        for (int i = 0; i < n; i++) {
            // 应该正确归位的：[1, n]的正整数——其索引应该在这个数减1的位置，且目标位置上尚未存在正确的数
            while (nums[i] > 0 && nums[i] <= n && nums[nums[i] - 1] != nums[i]) {
		            // 将当前元素放到目标位置上
                swap(nums, nums[i] - 1, i);
                // 对于交换回来的 nums[i] 也要继续检查
            }
            // 退出 while 循环后，当前的 i 才安全处理完了，继续迭代
        }

        // 第二次遍历，检查每一个位置，比如，[1,-1,2,3]
        for (int i = 0; i < n; i++) {
            // 当前的元素不是索引位置 + 1，则说明这正是缺失的正数
            if (nums[i] != i + 1) {
                return i + 1;
            }
        }

        // 为例外情况 [1,2,3,4] 兜底
        return n + 1;

    }

    public void swap(int[] nums, int index1, int index2) {
        int tmp = nums[index1];
        nums[index1] = nums[index2];
        nums[index2] = tmp;
    }
}
```

## 字符串相乘-43-Night

## 字符串转换整数-8-Night

## 比较版本号-165-Night

## 最长公共前缀-14-Night

## 和为 k 的子数组-560-Night

## pow(x, n)-50-Night

## 排序-912-Night

## 多线程打印-Night