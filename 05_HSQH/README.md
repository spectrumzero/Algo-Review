# HashTable, Stack, Queue and Heap

[https://leetcode.cn/problem-list/bUHOd1ns/](https://leetcode.cn/problem-list/bUHOd1ns/)

# 哈希

## 两数之和-1

一个整数数组，一个目标。找到和为目标的**两个**元素，返回其下标。一个元素不能使用两次。

> 使用哈希表存储已经遍历过的元素及其索引。对于当前元素 `num`，计算补数 `target - num`。如果补数存在于哈希表中，说明找到了这两个数，直接返回；否则将当前元素和索引存入表，继续寻找。
> 可以一次遍历而不是先遍历一次→初始化哈希表→再遍历一次的原因，是我们不一定要求一个数立即找到它的另一半，而是可以等到它的另外一半出现，再回头找到这个数。最后再添加元素到 map 中，有效地避免了一个元素使用两次。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    public int[] twoSum(int[] nums, int target) {
        Map<Integer, Integer> map = new HashMap<>();
        int len = nums.length;
        for(int i = 0; i < len; i++) { // 这里，一次遍历，一边放一边找
            int complement = target - nums[i];
            if(map.containsKey(complement)){ // map的接口
                return new int[]{i, map.get(complement)};
            }
            map.put(nums[i], i);
        }
        return new int[]{}; // 数组实例
    }
}
```

## 字母异位词分组-49

给你一个字符串数组，根据同一异位词进行分组，并返回分组的结果。

> 异位词的特征是所含字符及数量相同。
> 即，如果两个词是异位词，那么对它们每一位的字符都从大到小排序后得到的结果一定是一样的。可以以排序后的结果为key，这个key所对应的value就是我们要的组。
>
> Time: $O(n \cdot k \log k)$, Space: $O(n \cdot k)$

```java
class Solution {
    public List<List<String>> groupAnagrams(String[] strs) {
        // 排序后的字符串-排序后为同一结果的字符串集（就是一组字母异位词）
        Map<String, List<String>> map = new HashMap<>();
        for (String s : strs) { // 增强for，方便直接对元素进行处理
            char[] chars = s.toCharArray();
            Arrays.sort(chars);
            String sortedS = new String(chars);
            if (!map.containsKey(sortedS)) {
                map.put(sortedS, new ArrayList<>());
            }
            map.get(sortedS).add(s); // 把原字符串放到该组里
        }
        return new ArrayList<>(map.values()); // 将集合视图转变为列表

    }
}
```

## 最长连续序列-128

给一个没有排序的数组，返回由数组元素组成的最长的连续序列（如1,2,3）的长度。时间复杂度要降低到 `O(n)`。

```
输入：nums = [100,4,200,1,3,2]
输出：4
解释：最长数字连续序列是 [1, 2, 3, 4]。它的长度为 4。
```

> 利用 HashSet 去重并支持 $O(1)$ 查找。遍历 Set 集合中的每个数 `num`，如果 `num-1` 存在，说明 `num` 不是序列的起点，跳过。如果 `num-1` 不存在，说明 `num` 是起点，开始向后循环查找 `num+1, num+2...`，统计长度。
> 
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    public int longestConsecutive(int[] nums) {
        Set<Integer> set = new HashSet<>();
        int maxLen = 0;
        // 建表并去重
        for (int num : nums) {
            set.add(num);
        }

        for (int num : set) { // 这里要去重避免超时，因为有可能数组中会出现很多同样的“第一个数”
            // 当前元素是否为某序列的第一个数
            if (!set.contains(num - 1)) {
                // 是，则有统计的必要
                int curNum = num; // 建议用一个临时变量，不要修改循环变量 num
                int curLen = 1;
                while (set.contains(curNum + 1)) { // 往后统计这个序列的长度，判断后面自然连续的数是否存在于数组中
                    curLen++;
                    curNum++;
                }
                maxLen = Math.max(maxLen, curLen);
            }
        }
        return maxLen;
    }
}
```

## 两个数字的交集-349

给你两个整数数组，返回它们的交集。不考虑输出结果的顺序。

```
输入：nums1 = [4,9,5], nums2 = [9,4,9,8,4]
输出：[9,4]
解释：[4,9] 也是可通过的
```

> 使用 HashSet 存储第一个数组的元素。遍历第二个数组，检查元素是否存在于 Set 中，若存在则加入结果 Set（去重）。
>
> Time: $O(m+n)$, Space: $O(m)$

```java
class Solution {
    public int[] intersection(int[] nums1, int[] nums2) {
        Set<Integer> set1 = new HashSet<>();
        Set<Integer> set2 = new HashSet<>();
        for (int num : nums1) {
            set1.add(num);
        }
        for (int num : nums2) {
            if (set1.contains(num)) {
                set2.add(num);
            }
        }
        int len = set2.size();
        int[] res = new int[len];
        int i = 0;
        for (int dupNum : set2) {
            res[i] = dupNum;
            i++;
        }
        return res;

    }
}
```

# 栈与队列

## 有效的括号-20

给你一个只由 `[` , `{` 和 `(` 组成的字符串，判断这个字符串是不是有效的括号字符串。

```
**输入：**s = "([])"
**输出：**true
```

> 经典的栈应用。遇到左括号入栈，遇到右括号时，检查栈顶元素是否匹配。若匹配则弹出栈顶，否则无效。最后检查栈是否为空。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    public boolean isValid(String s) {
        Deque<Character> stack = new ArrayDeque<>();
        for (char c : s.toCharArray()){
            if(c == '[' || c == '{' || c == '('){
                stack.push(c); // 左括号入栈
            } else { // 右括号判断并出栈

                // 特殊情况一，闭合括号已经消耗完，但此时还有新的右括号
                if(stack.isEmpty()){ // 防止 pop 抛出异常
                    return false;
                }

                char top = stack.pop(); // 拿到并出栈最后的闭合括号，因为它必须先得到消耗
                if(c == ']' && top!= '[') return false;
                if(c == '}' && top!= '{') return false;
                if(c == ')' && top!= '(') return false;
            }
        }
        return stack.isEmpty(); // 特殊情况二，闭合括号没有消耗完

        
    }
}
```

## 用栈实现队列-232

用两个栈实现队列。摊还时间为 `O(1)` 。单次最坏时间为 `O(n)` 。

> 使用双栈：输入栈 `inStack` 和 输出栈 `outStack`。
> `push`：直接压入 `inStack`。
> `pop/peek`：检查 `outStack`，若为空，则将 `inStack` 所有元素逐一弹出并压入 `outStack`（倒序操作），然后操作 `outStack` 栈顶。若不为空，直接操作 `outStack`。
>
> Time: Amortized $O(1)$, Space: $O(n)$

```java
class MyQueue {
    Deque<Integer> inStack; // 输入
    Deque<Integer> outStack; // 输出

    public MyQueue() {
        inStack = new ArrayDeque<>();
        outStack = new ArrayDeque<>();
    }

    public void inToOut(){
        while(!inStack.isEmpty()){
            outStack.push(inStack.pop()); // 把已经倒序过的元素再倒序一次，就是原队列的顺序
        }
    }
    
    public void push(int x) {
        inStack.push(x);
    }
    
    public int pop() {
        if(outStack.isEmpty()){ // 只有在老的排好序了的元素都走完了，才允许新的元素倒进来
            inToOut();
        }
        return outStack.pop();
    }
    
    public int peek() {
        if(outStack.isEmpty()){ // 同理
            inToOut();
        }
        return outStack.peek();
        
    }
    
    public boolean empty() {
        if(inStack.isEmpty() && outStack.isEmpty()){
            return true;
        } else {
            return false;
        }
    }
}
```

## 用队列实现栈-225

用一个队列实现栈。

> 使用一个队列。`push` 时，先将元素入队，然后将队列前面的 `size-1` 个元素依次出队并重新入队，从而将新元素移动到队头（模拟栈顶）。
>
> Time: $O(n)$ for push, $O(1)$ for pop, Space: $O(n)$

```java
class MyStack {
    Deque<Integer> deque;

    public MyStack() {
        deque = new ArrayDeque<>();
    }
    
    public void push(int x) {
        deque.offer(x); // 先添加进去，下面再把之前的所有元素依次取出，再依次放进。很栈了。
        for(int i = 0; i < deque.size() - 1; i++){ // 一个队列就够了
            deque.offer(deque.poll());
        }
    }
    
    public int pop() {
        return deque.poll();
    }
    
    public int top() {
        return deque.peek();
    }
    
    public boolean empty() {
        return deque.isEmpty();
    }
}
```

## 最小栈-155

实现一个栈，而且这个栈能够在常数时间内检索到最小元素。

> 使用辅助栈 `minStack` 维护历史最小值。
> `push`：主栈正常压入。若入栈元素小于等于 `minStack` 栈顶，则也压入 `minStack`。
> `pop`：主栈弹出。若弹出元素等于 `minStack` 栈顶，`minStack` 也弹出。
> `getMin`：直接返回 `minStack` 栈顶。
>
> Time: $O(1)$, Space: $O(n)$

```java
class MinStack {
    Deque<Integer> stack;
    Deque<Integer> minStack; // 维护历史最小栈

    public MinStack() {
        stack = new ArrayDeque<>();
        minStack = new ArrayDeque<>();
    }

    public void push(int val) {
        stack.push(val);
        if (minStack.isEmpty()) {
            minStack.push(val);
        } else {
            if (val <= minStack.peek()) { // 如果当前入栈元素比之前入栈元素的最小值更大，根据先进后出原则，当它在栈中时，这个最小值一定也在，不论它入栈出栈不会对最小栈造成任何影响。我们只需要更新当前更小或等于历史最小的元素到最小栈里。
                minStack.push(val);
            }
        }
    }

    public void pop() {
        int num = stack.pop();
        if (num == minStack.peek()) { // 出栈元素刚好是当前最小元素，就需要同步在最小栈里弹出
            minStack.pop();
        }
    }

    public int top() {
        return stack.peek();
    }

    public int getMin() {
        return minStack.peek();
    }
}
```

## 字符串解码-394

给你一个经过编码的字符串，返回它解码后的字符串。在 `[]` 中只能是字母，括号的左边一定接着一个正整数。当然，这个字符串也可能没有任何 `[]` ，前面也就没有数字跟着。

```
输入：s = "3[a]2[bc]"
输出："aaabcbc"
```

> 栈的应用。遍历字符串：
> 1. 遇到非 `]` 字符，压入栈。
> 2. 遇到 `]`，开始出栈：先弹出字符串直到 `[`，再弹出 `[`，再继续弹出数字（可能多位）。
> 3. 根据数字重复拼接字符串，将结果重新压入栈。
> 最后将栈中剩余元素拼接即为结果。
>
> Time: $O(S)$ (S is decoded length), Space: $O(S)$

```java
class Solution {
    public String decodeString(String s) {
        Stack<String> stack = new Stack<>(); // 便于最后的收集
        for (char c : s.toCharArray()) {
            if (c != ']') {
                // 直接先压入栈，直到需要处理的时候
                stack.push(String.valueOf(c)); // char没有toString方法
            } else { // 遇到"]"，开始处理
                StringBuilder sbStr = new StringBuilder();
                while (!stack.peek().equals("[")) {
                    sbStr.insert(0, stack.pop()); // 是往前面插
                }
                String str = sbStr.toString(); // 字符串
                stack.pop(); // 弹出“[”

                StringBuilder sbCount = new StringBuilder();
                while (!stack.isEmpty() && Character.isDigit(stack.peek().charAt(0))) {
                    sbCount.insert(0, stack.pop()); // 也是往前面，因为Stack是后进先出的
                }
                int count = Integer.parseInt(sbCount.toString()); // 计数

                StringBuilder res = new StringBuilder();
                for (int i = 0; i < count; i++) {
                    res.append(str); // 拼接 count 次
                }
                stack.push(res.toString()); // 将结果压入栈顶，然后继续往后遍历字符串
            }
        }
        // 遍历完字符串，比如现在栈中的结果是["d", "bcbc", "a"]，需要将它们反转后按顺序拼接起来，结果应为"abcbcd"
        StringBuilder ans = new StringBuilder();
        for (String ss : stack) { // 不用 ArrayDeque 的原因也在这里——它的遍历是从开头（栈顶）到末尾（栈底）的，不符合我们的要求，我们需要从末尾（栈底）到开头（栈顶）。
            ans.append(ss);
        }
        return ans.toString();

    }
}
```

## 每日温度-739

给你一个表示每天温度的数组，返回一个新的数组，记录了对于当前日子，下一个温度更高的日子出现在第几天后。如果气温在当前天后不会升高，则用0替代。

```
输入: temperatures = [73,74,75,71,69,72,76,73]
输出: [1,1,4,2,1,1,0,0]
```

> 单调栈（递减）。栈存储索引。遍历温度数组：
> 1. 如果当前温度大于栈顶索引对应的温度，说明找到了栈顶元素的“下一个更高温度”。
> 2. 弹出栈顶，计算距离（`i - index`）存入结果数组。
> 3. 重复直到栈空或当前温度不大于栈顶。
> 4. 当前索引入栈。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    public int[] dailyTemperatures(int[] temperatures) {
        int n = temperatures.length;
        int[] ans = new int[n];
        Deque<Integer> stack = new ArrayDeque<>();
        for(int i = 0; i < n; i++){
            while(!stack.isEmpty() && temperatures[i] > temperatures[stack.peek()]){
                int index = stack.pop(); // 此时栈顶索引有了最近的更高温度，弹出并收集结果
                ans[index] = i - index;
                // 继续迭代，看看前面还有没有可以收集的
            }
            stack.push(i);  // 这样当前元素入栈，有一种单调栈的效果，因为比当前元素小的元素全部都有了结果并被弹走了，当前元素就是最小元素
        }
        
        return ans;
        
    }
}
```

## 柱状图中最大的矩形-84

给你一个宽度为1的柱子的高度数组，返回这个柱状图所能勾勒出的最大矩形面积。

![image.png](../Assets/HashTable,%20Stack,%20Queue%20and%20Heap/image.png)

> 单调栈（递增）。
> 核心思路：对于每一根柱子，找到其左右两边第一个比它矮的柱子，这两个边界决定了以当前柱子高度为矩形高度的最大宽度。栈存储索引。当遇到比栈顶矮的元素时，说明确定了栈顶元素的右边界（当前元素索引）和左边界（新栈顶索引），此时弹出栈顶并计算面积。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    public int largestRectangleArea(int[] heights) {
        int n = heights.length;
        // 数组中的元素是，对应的下标的左边最近的更矮柱子的索引
        int[] left = new int[n];
        // 初始化为 -1 便于计算
        Arrays.fill(left, -1);
        // 数组中的元素是，对应的下标的右边最近的更矮柱子的索引
        int[] right = new int[n];
        // 同样便于计算，初始化为n
        Arrays.fill(right, n);
        // 事实上将维护一个单调递增的栈
        Deque<Integer> stack = new ArrayDeque<>();
        // 遍历高度数组，求得每一个元素的可以扩展到的左右边界，即为left和right数组赋值
        // 对于每一个新的元素，我们可以确定它的左边界而无法确定它的右边界（因为这要从它开始向后看）；但可能可以通过它来确定以前元素的右边界。
        for (int i = 0; i < n; i++) {
            // 对于当前元素，我们无法直接知道它的左边更矮的，因为栈顶此时不一定比当前元素矮
            // 但如果当前元素更矮（即栈顶元素更高的情况），我们就能确定栈顶的右边界
            while (!stack.isEmpty() && heights[i] < heights[stack.peek()]) { // 如果当前元素比过去的栈中元素大，我们是无法对过去的元素收集结果的，需要继续进栈观察；只有比以前的元素小，我们才到了可以持续收集过去的结果的时候
                int index = stack.pop(); // 我们要处理的过去的元素，弹出以便看前面还能否继续收集
                right[index] = i; // 确定了最近的右边界
            }
            // 所以当我们执行上面这个确定了过去元素的右边界的循环后，那些比当前元素高的左边的栈元素才全部被弹出了，留下的栈顶就是最近的最矮的元素，我们由此确定当前元素的左边界。（当前元素入栈时确定左边界，出栈时确定右边界）
            if (!stack.isEmpty()) {
                left[i] = stack.peek();
            }
            stack.push(i);
        }
        int ans = 0;
        for (int i = 0; i < n; i++) {
            ans = Math.max(ans, (right[i] - left[i] - 1) * heights[i]); // 一个矩形的边界是 [right - left + 1 - 2]，因为是两个开区间（left, right）。
        }
        return ans;

    }
}
```

## 逆波兰表达式求值-150

给你一个从左到右（加减乘除没有优先级，挨个算）、后缀运算（还原为中缀运算时，操作符从其左边最近的操作数的后面移动到前面）的表达式字符串，返回其结果。除法总是向零截断。

```
输入：tokens = ["2","1","+","3","*"]
输出：9
解释：该算式转化为常见的中缀算术表达式为：((2 + 1) * 3) = 9
```

> 栈的应用。遍历 tokens：
> 1. 遇到数字，压入栈。
> 2. 遇到运算符，从栈中弹出两个数字（先弹出的是右操作数，后弹出的是左操作数），执行运算，将结果压回栈。
> 最后栈顶即为结果。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    public int evalRPN(String[] tokens) {
        Deque<Integer> stack = new ArrayDeque<>();
        for (String token : tokens) {
            // 数字直接入栈
            if (!token.equals("+") && !token.equals("-") && !token.equals("*") && !token.equals("/")) {
                stack.push(Integer.parseInt(token));
            } else {
                // 非数组就意味着前面有两个数可以进行运算操作了。后缀运算，运算符放在 op1 的前面即可。严格从左到右，安心用栈。
                int op1 = stack.pop();
                int op2 = stack.pop();
                switch (token) {
                    case "+":
                        stack.push(op2 + op1);
                        break;
                    case "-":
                        stack.push(op2 - op1);
                        break;
                    case "*":
                        stack.push(op2 * op1);
                        break;
                    case "/":
                        stack.push(op2 / op1);
                        break;
                    default:
                }
            }
        }
        return stack.peek();

    }
}
```

# 堆（优先队列）

## 前 K 个高频元素-347

给你一个数组，要求返回一个新的数组，新数组中的元素是原数组中出现频率最高的 K 个元素。题目数据保证答案唯一。

```
**输入：**nums = [1,1,1,2,2,3], k = 2
**输出：**[1,2]
```

解法一：堆排序。

> 使用 HashMap 统计频率。维护一个大小为 $k$ 的小顶堆。遍历 Map，将元素加入堆。如果堆大小超过 $k$，弹出堆顶（最小频率元素）。最终堆中保留的就是频率最高的 $k$ 个元素。
>
> Time: $O(n \log k)$, Space: $O(n)$

```java
class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        // 元素-出现频率
        HashMap<Integer, Integer> hashMap = new HashMap<>();
        for (int num : nums) {
            hashMap.put(num, hashMap.getOrDefault(num, 0) + 1);
        }
        // 堆中存放的是元素，但是按照外部哈希统计好的频率排序，小的会浮在堆顶
        PriorityQueue<Integer> heap = new PriorityQueue<>((a, b) -> hashMap.get(a) - hashMap.get(b));
        // 遍历hash，并维护堆的大小为k
        for (Integer key : hashMap.keySet()) { // 无法直接通过索引拿到key，所以对哈希要采取这种方式
            if (heap.size() < k) {
                heap.offer(key);
            } else {
                heap.offer(key);
                heap.poll(); // 多了一个弹出的步骤，小顶堆弹出的总是最小的元素。即更大的元素会进来，更小的元素会出去。我们只要频率最大的k个元素。
            }
        }
        // 结果
        int[] res = new int[k];
        for (int i = 0; i < k; i++) {
            res[i] = heap.poll();
        }
        return res;
    }
}
```

解法二：桶排序

> 使用 HashMap 统计频率。创建一个数组作为桶，索引代表频率，值为该频率对应的元素列表。从后往前（高频到低频）遍历桶，收集元素直到凑齐 $k$ 个。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        Map<Integer, Integer> hashMap = new HashMap<>();
        for (int num : nums) {
            hashMap.put(num, hashMap.getOrDefault(num, 0) + 1);
        }
        // 任意一个元素的频率最高不过数组长度。将桶的索引作为频率，桶的元素是该频率下的元素列表
        List<Integer>[] bucket = new List[nums.length + 1]; // 注意可以声明，但不要创建泛型数组
        for (Integer key : hashMap.keySet()) {
            int fre = hashMap.get(key);
            if (bucket[fre] == null) {
                bucket[fre] = new ArrayList<Integer>();
            }
            bucket[fre].add(key); // 输入是唯一的，所以可以这样放
        }
        // 结果
        int[] res = new int[k];
        int index = 0;
        for (int i = bucket.length - 1; i >= 0; i--) {
            if (bucket[i] != null) {
                for (int ele : bucket[i]) { // 动态数组也可以这样迭代
                    res[index] = ele;
                    index++;

                    if (index == k) { // 输入的答案是唯一的，拿到了k个数就直接返回，同时避免边界溢出
                        return res;
                    }
                }
            }
        }
        return res;

    }
}
```

## 数据流的中位数-295

实现一个类，实现其构造方法、添加元素方法，以及找到**当前已有元素在有序排列后**的中位数的方法。元素为偶数时，中位数是两个中间数的平均值。

> 双堆法。使用一个大顶堆 `maxHeap` 存储较小的一半数据，一个小顶堆 `minHeap` 存储较大的一半数据。保持平衡：`maxHeap` 的堆顶 $\le$ `minHeap` 的堆顶，且 `maxHeap` 的大小等于 `minHeap` 或多 1。
> 添加数字时，先入一堆，再弹出堆顶入另一堆，通过这种“过滤”保证有序性。
>
> Time: $O(\log n)$ for add, $O(1)$ for find, Space: $O(n)$

```java
class MedianFinder {
    // 左边，大顶堆，大顶堆的最大元素都要比小顶堆的最小元素小，以此确保**有序**
    PriorityQueue<Integer> maxHeap;
    // 右边，小顶堆
    PriorityQueue<Integer> minHeap;
    // 我们**约定**：左边的优先队列最多比右边的多一个（奇数序列），或者相等（偶数）

    public MedianFinder() {
        maxHeap = new PriorityQueue<>((a, b) -> b - a);
        minHeap = new PriorityQueue<>(); // 默认就是小顶堆
    }

    public void addNum(int num) {
        maxHeap.offer(num); // 先添加到左边，触发堆排序
        minHeap.offer(maxHeap.poll()); // 然后把左边的堆顶无条件移动到右边（所以一开始真正添加的地方是右堆，左堆只是排一个序）
        // 约定左边的堆要与右边的堆相等或多一个
        if (maxHeap.size() < minHeap.size()) {
            // 还回来 
            maxHeap.offer(minHeap.poll());
        }

    }

    public double findMedian() {
        int size = minHeap.size() + maxHeap.size();
        if (size % 2 == 0) { // 偶数个元素，返回大小顶堆之顶的一半
            return (minHeap.peek() + maxHeap.peek()) / 2.0;
        } else { // 奇数，则返回大顶堆（左堆）的堆顶
            return maxHeap.peek();
        }

    }
}
```

## 数组中的第 K 个最大元素-215

给你一个数组，要求返回这个数组中第 `k` 大的元素。不去重。比如对于 `[1, 1, 2, 3, 3]`，我们认为第 2 大的元素是下标为 3 的 `3`，而不能转变为 `[1, 2, 3]` 后认为是 `2` 。

解法一：小顶堆

> 维护一个大小为 $k$ 的小顶堆。遍历数组，将元素加入堆中。如果堆大小超过 $k$，弹出堆顶（当前 $k+1$ 个元素中的最小值）。最终堆顶即为第 $k$ 大元素。
>
> Time: $O(n \log k)$, Space: $O(k)$

```java
class Solution {
    public int findKthLargest(int[] nums, int k) {
        PriorityQueue<Integer> minHeap = new PriorityQueue<>(k); // 初始容量，可以自动扩容
        for (int num : nums) {
            minHeap.offer(num);
            // 堆不会自动去重，它只负责移出更小的元素。所以堆中可能有下标不同而值相同的元素，它们在堆的眼中是两个不同的元素。
            if (minHeap.size() > k) { // 触发比较，移出最小的元素，只保留最大的k个元素
                minHeap.poll();
            }
        }
        return minHeap.peek(); // 堆顶就是这最大的k个元素中最小的，即第k大的元素

    }
}
```

解法二：快速选择（快速排序）

> 利用快速排序的 Partition 思想。随机选择一个 pivot，将数组分为 `< pivot` 和 `> pivot` 两部分。判断 pivot 最终的索引位置：
> - 若等于 `target` (n-k)，则找到。
> - 若大于 `target`，在左半部分递归。
> - 若小于 `target`，在右半部分递归。
> 期望时间复杂度为线性。
>
> Time: Average $O(n)$, Worst $O(n^2)$, Space: $O(1)$ (iterative)

```java
class Solution {
    public int findKthLargest(int[] nums, int k) {
        int targetIndex = nums.length - k; // 目标索引。符合题目不去重的要求。
        int left = 0;
        int right = nums.length - 1;
        while (true) { // 每一次迭代都是一次尝试，直到找到为止
            int index = partition(nums, left, right); // 某个随机元素在排序后的实际索引
            if (index == targetIndex) { // 索引对上，这个随机元素就是我们的元素
                return nums[index];
            } else if (index > targetIndex) { // 否则我们获得的元素歪了，目标在更左边，所以可以基于此来二分操作，收敛右边界
                right = index - 1;
            } else { // 同样，歪了，目标在更右边，收敛左边界
                left = index + 1;
            }
        }

    }

    public int partition(int[] nums, int left, int right) {
        Random random = new Random();
        // 获得一个随机的合法的偏移量后要记得加到左边界上，这样才是实际的索引
        // 生成的随机数的范围是 [0, right - left + 1)
        int pivotIndex = random.nextInt(right - left + 1) + left;
        // 这次我们（二分后）随机到的元素
        int pivot = nums[pivotIndex];
        // 放到最左边便于后续的双指针扫描，也是保护 pivot
        swap(nums, pivotIndex, left);
        // 两个指针，头指针跳过 pivot，从第二个元素开始扫描
        int l = left + 1;
        int r = right;
        while (true) {
            while (l <= r && nums[l] < pivot) { // l:一旦遇到相同（避免极端用例下的过度移动）或大于这次确定的元素的元素，就停下，等待交换
                l++;
            }

            while (l <= r && nums[r] > pivot) { // r: 一旦遇到相同（避免极端用例下的过度移动）或小于这次确定的元素的元素，就停下，等待交换
                r--;
            }

            // 多说一句：对于上面的两个条件，都是要求一旦相同就停下。这是考虑到了很多重复元素的场景，比如全是重复元素。
            // 如果l不停下，那么l一定会移动到最右边，r也被压制在了最右边；如果r不停下，那么r一定会移动到最左边。
            // 第一种情况和第二种情况本质都是一样的：最终确定的r的位置都不是一个合适于二分的、靠中间的位置，而是处于边缘区域
            // 这样返回给主函数的，就不是一个有效的可以支持高效二分的点——每次只能排除一个元素
            // 所以需要在遇到与pivot相同的元素时停下，交换，进行一种类似于分摊的操作，把相同的元素也平均地分摊给两边，而不是只给某一边。可以说 pivot 在一个全是重复元素中的位置可以是任何一个，但只有以分摊的方式进行的扫描，才会得到更好的实际索引点服务于主函数的二分。

            if (l >= r) {
                break;
            }

            // 此时左指针遇到了大值，右指针遇到了小值，交换。这样确保左边是小，右边是大
            swap(nums, l, r);
            // 继续遍历
            l++;
            r--;
        }

        // break掉，r指针就在左区间的最后一个索引位置上，而这个位置就是我们最终实际确定的 pivot 的位置
        // 将 pivot 换回来，完成最后的组装
        swap(nums, r, left);
        // 返回 pivot 的实际位置
        return r;

    }

    public void swap(int[] nums, int index1, int index2) {
        int tmp = nums[index1];
        nums[index1] = nums[index2];
        nums[index2] = tmp;
    }

}
```