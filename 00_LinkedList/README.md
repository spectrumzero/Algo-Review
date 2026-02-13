# Linked List

[https://leetcode.cn/problem-list/CDqBOw7e/](https://leetcode.cn/problem-list/CDqBOw7e/)

## 反转链表-206

给你链表的头节点，反转整个链表。

> 经典的迭代法反转。使用三个指针：`pre`（前驱，初始为 `null`）、`cur`（当前）、`next`（后继）。在遍历过程中，暂存 `next`，将 `cur.next` 指向 `pre`，然后 `pre` 和 `cur` 整体后移。
>
> Time: $O(n)$, Space: $O(1)$

```java
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode() {}
 *     ListNode(int val) { this.val = val; }
 *     ListNode(int val, ListNode next) { this.val = val; this.next = next; }
 * }
 */
class Solution {
    public ListNode reverseList(ListNode head) {
        ListNode pre = null;
        ListNode cur = head;
        while (cur != null) {
            // 要记得把next给存起来，避免丢失
            ListNode next = cur.next;
            cur.next = pre;
            pre = cur;
            cur = next;
        }

        return pre;
    }
}
```

## 反转链表II-92-Night

## 两两交换链表中的节点-24

对链表的节点本身进行两两交换：

![image.png](../Assets/Linked%20List/image.png)

**递归法：**

> 交换 `head` 和 `head.next`，然后递归处理剩下的链表，并将其连接到现在的第二个节点（原 `head`）后面。
>
> Time: $O(n)$, Space: $O(n)$ (recursion stack)

```java
class Solution {
    public ListNode swapPairs(ListNode head) {
        if (head == null || head.next == null) {
            return head;
        }

        // 两两交换，将第二个节点作为新头节点
        ListNode newHead = head.next;
        // 以head连接下一个交换后的链表
        head.next = swapPairs(newHead.next);
        // 完成将newhead作为新的头节点的操作
        newHead.next = head;
        return newHead;
    }
}
```

**迭代法：**

> 使用哑节点 `dummy` 简化头部交换逻辑。指针 `tmp` 指向待交换对的前驱。每次交换 `tmp.next` 和 `tmp.next.next`，然后 `tmp` 移动两步。
>
> Time: $O(n)$, Space: $O(1)$

```java
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode() {}
 *     ListNode(int val) { this.val = val; }
 *     ListNode(int val, ListNode next) { this.val = val; this.next = next; }
 * }
 */
class Solution {
    public ListNode swapPairs(ListNode head) {
        // 创建哑节点，简化边界条件的处理
        ListNode dummy = new ListNode(-1);
        dummy.next = head;
        // 且便于返回
        ListNode tmp = dummy;

        // 只有在后面有两个节点时，才进行交换
        while (tmp.next != null && tmp.next.next != null) {
            // 原第一个节点
            ListNode p1 = tmp.next;
            // 原第二个节点
            ListNode p2 = tmp.next.next;
            // 原第二个节点变成了第一个节点
            tmp.next = p2;
            // 原第一个节点现在要与第三个节点相连，而可能存在的三四节点链表，则是在下一次的迭代中更新的
            p1.next = p2.next;
            // 原第二个节点变成了第一个节点
            p2.next = p1;
            // 更新遍历点，极其关键的一步
            tmp = p1;
        }

        // 链表已经修改完毕，返回最初哑节点后的第一个节点即可
        return dummy.next;

    }
}
```

## 删除链表的倒数第 N 个节点-19

删除链表的倒数第 n 个节点后，返回这个链表。

**一次扫描：**

> 双指针法。`first` 指针先走 $n$ 步。然后 `first` 和 `second`（从头开始）同时移动。当 `first` 到达末尾时，`second` 恰好位于倒数第 $n+1$ 个节点（即待删除节点的前驱）。使用哑节点可以处理删除头节点的情况。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public ListNode removeNthFromEnd(ListNode head, int n) {
        ListNode dummy = new ListNode(-1, head);
        ListNode first = head;
        ListNode second = head;
        // 先让first和second拉开记录，从0开始，一直到n-1，一共拉开了n个距离
        // 所以其实first是可能为null的
        for (int i = 0; i < n; i++) {
            first = first.next;
        }

        // 如上，first领先slow n个节点（包括first自身，不包括slow）
        // 如果fisrt和second同步前进，那么当first到达最后一个节点的时候，包括它自己，往前数第n+1个节点才是slow
        // 这个时候迭代还在继续，下一步才退出，所以first会变为null，而slow会在倒数第n个节点的位置，就是我们要删除的节点
        // 而我们想要获得的是待删除节点之前的节点的位置，那么，只需要将slow的起点放在dummy,让它消耗一次移动即可
        second = dummy;
        while (first != null) {
            first = first.next;
            second = second.next; // second是待删除节点之前的节点
        }

        // 待删除的节点一定是存在的，这是输入的规定
        second.next = second.next.next;

        return dummy.next;

    }
}
```

## 相交链表-160

判断两个链表是否有交点，如果有则返回起始交点，没有则返回 `null` 。

![image.png](../Assets/Linked%20List/image%201.png)

> 双指针浪漫相遇。指针 A 走完链表 A 后走链表 B，指针 B 走完链表 B 后走链表 A。这样两个指针走的路径长度都是 $len(A) + len(B)$。如果相交，它们会在交点相遇；如果不相交，它们会同时到达 `null`。
>
> Time: $O(m+n)$, Space: $O(1)$

```java
public class Solution {
    public ListNode getIntersectionNode(ListNode headA, ListNode headB) {
        ListNode cura = headA;
        ListNode curb = headB;
        // 平行则null = null终止；相交则二者都是一个非null节点
        while (cura != curb) {
            cura = (cura == null) ? headB : cura.next;
            curb = (curb == null) ? headA : curb.next;
        }
        return cura;
    }
}
```

## 环形链表-141

给你一个链表，判断里面是否有环。

> 快慢指针。`slow` 走一步，`fast` 走两步。如果链表有环，`fast` 最终会追上 `slow`。如果 `fast` 走到 `null`，说明无环。
>
> Time: $O(n)$, Space: $O(1)$

```java
public class Solution {
    public boolean hasCycle(ListNode head) {
        if (head == null || head.next == null) {
            return false;
        }

        // 快慢指针
        ListNode fast = head;
        ListNode slow = head;

        // 如果能到达null，说明没有环，终止while循环后直接返回false即可
        while (fast != null && fast.next != null) {
            fast = fast.next.next;
            slow = slow.next;
            // 有环，兔子一步一步地追上乌龟
            if (fast == slow) {
                return true;
            }
        }

        return false;

    }
}
```

## 环形链表II-142

给你一个链表，判断这个链表是否有环，如果有则返回链表的入环节点，没有则返回 `null` 。

> 快慢指针进阶。第一步同上判断是否有环。相遇后，将一个指针（如 `fast`）重置回 `head`，另一个指针（`slow`）保持在相遇点。然后两个指针每次都走一步，它们再次相遇的点即为入环节点。
>
> Time: $O(n)$, Space: $O(1)$

```java
public class Solution {
    public ListNode detectCycle(ListNode head) {
        ListNode fast = head;
        ListNode slow = head;
        while (fast != null && fast.next != null) {
            fast = fast.next.next;
            slow = slow.next;
            if (fast == slow) {
                // 立即终止，记录相遇位置
                break;
            }
        }

        // 先判断是否相遇（一般是和上面的while对称的，不用太纠结，穷尽即可）
        if (fast == null || fast.next == null) {
            return null;
        }

        // 如果的确相遇了，把其中一个指针放到起点
        fast = head;
        while (fast != slow) {
            // 同频
            fast = fast.next;
            slow = slow.next;
        }

        return fast;
    }
}
```

## 寻找重复数-287-Night

## 回文链表-234

给你一个链表，判断该链表是否回文。

![image.png](../Assets/Linked%20List/image%202.png)

> 快慢指针找中点 + 反转后半部分。
> 1. 使用快慢指针找到链表中点。
> 2. 反转中点之后的链表。
> 3. 比较前半部分和反转后的后半部分是否一致。
> 4. (可选) 再次反转后半部分，恢复链表结构。
>
> Time: $O(n)$, Space: $O(1)$

```java

class Solution {
    public boolean isPalindrome(ListNode head) {
        // 先处理特殊情况，之后就可以看作链表的节点至少有两个
        if (head == null || head.next == null) {
            return true;
        }

        // 利用快慢指针定位中间节点
        ListNode slow = head;
        ListNode fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        // 定位到中间节点，就是此时的slow
        // 以中间点slow为起点对链表的后半部分进行反转（改变了链表），返回反转后的头
        ListNode secondHalf = reverseHelper(slow);
        // 由于改变了链表，我们之后需要将它恢复，那么其实我们只需要再反转一次后半部分的链表就好
        // 所以我们需要保留这个头，避免它丢失
        ListNode p1 = head;
        ListNode p2 = secondHalf;

        // 因为要恢复链表，所以下面不能立即返回，但可以存储结果
        boolean result = true;

        // 将反转的部分逐一地与原链表比较，直到被反转的部分被遍历完
        while (p2 != null) {
            if (p1.val != p2.val) {
                result = false;
                break;
            }
            p1 = p1.next;
            p2 = p2.next;
        }

        // 结果已经确定，将链表复原，无需接收返回值
        reverseHelper(secondHalf);

        return result;
    }

    public ListNode reverseHelper(ListNode head) {
        ListNode prev = null;
        ListNode cur = head;
        while (cur != null) {
            ListNode next = cur.next;
            cur.next = prev;
            prev = cur;
            cur = next;
        }
        return prev;
    }
}
```

## 合并两个有序链表-21

将两个升序链表合并为一个新的升序链表后返回。

![image.png](../Assets/Linked%20List/image%203.png)

**迭代法：**

> 使用一个哑节点 `dummy`。维护指针 `cur`。比较 `l1` 和 `l2` 的值，将较小的节点接到 `cur` 后面，并移动对应指针。循环结束后，将剩余的链表直接接上。
>
> Time: $O(n+m)$, Space: $O(1)$

```java
class Solution {
    public ListNode mergeTwoLists(ListNode list1, ListNode list2) {
        // 哑结点，便于返回最终结果
        ListNode dummy = new ListNode(-1);
        ListNode cur = dummy;

        // 逐个比较链表一链表二的节点，直到遍历完某一个链表
        while (list1 != null && list2 != null) {
            if (list1.val <= list2.val) {
                // 确定结果链表的下一个节点
                cur.next = list1;
                // 更新结果链表的最后位置
                cur = cur.next;
                // 移动链表一的节点
                list1 = list1.next;
            } else {
                cur.next = list2;
                cur = cur.next;
                list2 = list2.next;
            }
        }

        // 判断是哪个链表率先被遍历完，然后拼接剩下的链表即可
        if (list1 == null) {
            cur.next = list2;
        } else {
            cur.next = list1;
        }

        // 返回结果 
        return dummy.next;

    }
}
```

**递归法：**

> 比较当前两个头节点的值，较小的那个节点作为合并后链表的头，其 `next` 指向“该节点 next 与另一链表”递归合并的结果。
>
> Time: $O(n+m)$, Space: $O(n+m)$ (recursion stack)

```java
class Solution {
    public ListNode mergeTwoLists(ListNode list1, ListNode list2) {
        // 终止条件
        if (list1 == null) {
            return list2;
        }

        if (list2 == null) {
            return list1;
        }

        if (list1.val <= list2.val) {
            // 问题可以被分解为结构完全相同的子问题，那么，逐步缩小问题的规模，直到到达边界情况
            list1.next = mergeTwoLists(list1.next, list2);
            return list1;
        } else {
            list2.next = mergeTwoLists(list2.next, list1);
            return list2;
        }
    }
}
```

## 两数相加-2

给你两个非空链表，每一个链表逆位后都表示一个数字，由此将这两个数字相加，得到的结果是新链表的逆位表示，返回这个新的链表。

![image.png](../Assets/Linked%20List/image%204.png)

> 模拟竖式加法。同时遍历两个链表，逐位相加，并维护一个 `carry`（进位）。`digit = val1 + val2 + carry`。新节点值为 `digit % 10`，新 `carry` 为 `digit / 10`。注意：链表长度可能不同（视为 0），最后可能还有进位需要新建节点。
>
> Time: $O(\max(m, n))$, Space: $O(1)$ (return list not counted)

```java
class Solution {
    public ListNode addTwoNumbers(ListNode l1, ListNode l2) {
        // 一边遍历，一边构建
        ListNode dummy = new ListNode(-1);
        ListNode cur = dummy;
        ListNode p1 = l1;
        ListNode p2 = l2;
        // 处理进位
        int carry = 0;
        // 开始构建
        while (p1 != null || p2 != null) {
            // 考虑特殊情况
            int num1 = (p1 != null) ? p1.val : 0;
            int num2 = (p2 != null) ? p2.val : 0;
            int digit = num1 + num2 + carry;
            // 当前位
            cur.next = new ListNode(digit % 10);
            // 对下一位的进位
            carry = digit / 10;
            if (p1 != null) {
                p1 = p1.next;
            }
            if (p2 != null) {
                p2 = p2.next;
            }
            // 也要移动cur
            cur = cur.next;
        }

        // 处理溢出的情况，比如两个最高位不超过百位的数最后相加到达了千位
        if (carry > 0) {
            cur.next = new ListNode(carry);
        }

        return dummy.next;

    }
}
```

## k 个一组翻转链表-25

给你一个链表，将这个链表 k 个节点一组地反转，然后返回。注意当最后一组的节点不足 k 个，则不需要反转。

![image.png](image%205.png)

> 分组迭代。维护 `pre`（上一组尾部）和 `end`（当前组尾部）。
> 1. 将 `end` 向后移动 $k$ 步，若中途遇到 `null`，说明剩余不足 $k$ 个，直接结束。
> 2. 断开当前组（`start` 到 `end`），记录 `next`。
> 3. 反转当前组。
> 4. 将反转后的组接回 `pre`，并连接 `next`。
> 5. 更新 `pre` 和 `end` 到当前组的尾部（原 `start`），继续下一轮。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public ListNode reverseKGroup(ListNode head, int k) {
        ListNode dummy = new ListNode(-1); 
        dummy.next = head;
        ListNode pre = dummy; // 用于确定start，区间开始的位置，pre.next == start
        ListNode end = dummy; // 用于确定end，区间结束的位置
        // 处理每一个分组，直到再无分组
        while (end.next != null) {
            // 开始分组，k个一组，如果遇到了null则直接断开
            for (int i = 0; i < k && end != null; i++) {
                end = end.next;
            }

            if (end == null) {
                // 包括end在内最多有k个节点，如果end为null，则当前组一定没有k个节点，是最后一组，无需继续更新反转
                break;
            }

            // 否则，end必然在当前组的最后一个节点的位置
            // 当前组的第一个节点
            ListNode start = pre.next;
            // 下面需要断开当前被分组的链表进行反转，需要保留下一组的第一个节点，与反转后的链表进行后相连
            ListNode next = end.next;
            end.next = null;
            // 将[start, end]链表反转，然后接回pre
            pre.next = reverseHelper(start);
            // start已经变成了链表尾部，与next连起来，接链表的后半部分
            start.next = next;
            // 迭代，把pre和end都移动到当前组的新尾部以便正确找到下一个节点
            pre = start;
            end = start;
        }

        return dummy.next;
    }

    public ListNode reverseHelper(ListNode head) {
        ListNode pre = null;
        ListNode cur = head;
        while (cur != null) {
            ListNode next = cur.next;
            cur.next = pre;
            pre = cur;
            cur = next;
        }
        return pre;
    }
}
```

## 随机链表的复制-138

深拷贝一个链表，该链表的每一个节点都含有一个额外的 `random` 节点，指向链表中可能的任意一个节点或空节点。深拷贝意味着，新链表的节点完全由新的节点组成，且 `random` 的关系也是一样的。

> 使用 HashMap 建立 `原节点 -> 新节点` 的映射。
> 第一次遍历：创建所有新节点，并存入 Map。
> 第二次遍历：设置新节点的 `next` 和 `random` 指针。`clone.next = map.get(cur.next)`。
>
> Time: $O(n)$, Space: $O(n)$

```java
/*
// Definition for a Node.
class Node {
    int val;
    Node next;
    Node random;

    public Node(int val) {
        this.val = val;
        this.next = null;
        this.random = null;
    }
}
*/
class Solution {
    public Node copyRandomList(Node head) {
        if (head == null) {
            return null;
        }

        // 原节点为key,克隆的节点为value
        Map<Node, Node> map = new HashMap<>();
        // 第一次遍历，建立原节点与克隆节点的映射
        Node cur = head;
        while (cur != null) {
            Node clone = new Node(cur.val);
            map.put(cur, clone);
            cur = cur.next;
        }
        // 上面的过程确保了所有独立的克隆节点都已经被创造出来（除了null，这会在下面处理），
        // 从而可以确保next和random有所指。
        // 现在再次遍历，根据原节点之间的连接建立克隆节点之间的联系
        //（任何一个原节点都对应着一个准确的克隆节点，这是第一次遍历所做的事情）
        cur = head;
        while (cur != null) {
            Node clone = map.get(cur);
            // 注意：cur.next 可能是 null，而map.get(null) 会返回 null，这正是我们想要的，random同理
            clone.next = map.get(cur.next);
            clone.random = map.get(cur.random);
            cur = cur.next;
        }

        return map.get(head);
    }
}
```

## 排序链表-148

对一个链表按照节点值的大小进行排序，要求时空复杂度分别为 `O(nlogn`) 和 `O(1)`。（下面的解法未满足空间复杂度的要求）

> 归并排序。
> 1. 使用快慢指针找到链表中点，断开链表。
> 2. 递归对左右两部分进行排序。
> 3. 合并两个有序链表（Merge Two Sorted Lists）。
> （注：满足 $O(1)$ 空间需要使用自底向上的迭代归并）
>
> Time: $O(n \log n)$, Space: $O(\log n)$ (recursion)

```java
class Solution {
    public ListNode sortList(ListNode head) {
        // 终止条件
        if (head == null || head.next == null) {
            return head;
        }
        // 收敛，将链表一分为2
        ListNode slow = head;
        ListNode fast = head.next;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        // 第一段的开头
        ListNode first = head;
        // 第二段的开头
        ListNode second = slow.next;
        // 需要断开连接
        slow.next = null;
        // 之后要继续递归，递归的逻辑是，要把以上二分的链表再次二分，并期望它们返回排序后的结果
        first = sortList(first);
        second = sortList(second);

        // 拿到了递归调用返回过来的结果，即已经排序了的两段链表，那么类似合并有序链表那样操作即可
        return merge(first, second);

    }

    public ListNode merge(ListNode list1, ListNode list2) {
        ListNode dummy = new ListNode(-1);
        dummy.next = list1;
        ListNode cur = dummy;
        while (list1 != null && list2 != null) {
            if (list1.val <= list2.val) {
                cur.next = list1;
                list1 = list1.next;
            } else {
                cur.next = list2;
                list2 = list2.next;
            }
            cur = cur.next;
        }

        if (list1 == null) {
            cur.next = list2;
        } else {
            cur.next = list1;
        }

        return dummy.next;
    }
}
```

## 合并 k 个升序链表-23

给你一个升序链表的集合，将所有的链表都合并为一个升序的链表后返回：

**递归法：**

> 分治合并。类似于归并排序，将 $k$ 个链表两两配对合并，直到只剩一个。
> `merge(lists, l, r)` 将范围 `[l, r]` 内的链表合并。
>
> Time: $O(N \log k)$, Space: $O(\log k)$

```java
class Solution {
    public ListNode mergeKLists(ListNode[] lists) {
        if (lists.length == 0) {
            return null;
        }
        return merge(lists, 0, lists.length - 1);
    }

    public ListNode merge(ListNode[] lists, int l, int r) {
        // 无需二分
        if (l == r) {
            return lists[l];
        }
        // 恒定中点
        int mid = (l + r) / 2;
        ListNode left = merge(lists, l, mid);
        ListNode right = merge(lists, mid + 1, r);
        // 左右部分收集完毕，合并返回结果
        return mergeTwoLists(left,right);
    }

    public ListNode mergeTwoLists(ListNode l1, ListNode l2) {
        ListNode dummy = new ListNode(-1);
        dummy.next = l1;
        ListNode curr = dummy;
        while (l1 != null && l2 != null) {
            if (l1.val <= l2.val) {
                curr.next = l1;
                l1 = l1.next;
            } else {
                curr.next = l2;
                l2 = l2.next;
            }
            curr = curr.next;
        }

        if (l1 == null) {
            curr.next = l2;
        } else {
            curr.next = l1;
        }

        return dummy.next;
    }
}
```

**迭代法：**

> 两两合并（自底向上）。每一轮循环步长 `step` 翻倍，将 `lists[i]` 和 `lists[i+step]` 合并。
>
> Time: $O(N \log k)$, Space: $O(1)$

```java
class Solution {
    public ListNode mergeKLists(ListNode[] lists) {
        int len = lists.length;
        if (len == 0) {
            return null;
        }
        // 外层控制步长
        for (int step = 1; step < len; step = 2 * step) {
            // 内层执行合并
            for (int i = 0; i + step < len; i = i + 2 * step) {
                lists[i] = merge(lists[i], lists[i + step]);
            }
        }
        return lists[0];
    }

    public ListNode merge(ListNode l1, ListNode l2) {
        ListNode dummy = new ListNode(-1);
        dummy.next = l1;
        ListNode curr = dummy;
        while (l1 != null && l2 != null) {
            if (l1.val <= l2.val) {
                curr.next = l1;
                l1 = l1.next;
            } else {
                curr.next = l2;
                l2 = l2.next;
            }
            curr = curr.next;
        }

        if (l1 == null) {
            curr.next = l2;
        } else {
            curr.next = l1;
        }

        return dummy.next;
    }
}
```

## LRU 缓存-146

设计一个数据结构，满足：

`LRUCache(int capacity)`：初始化数据结构；

`get(int key)` ：利用 key 以常数时间得到 value；

`put(int key, int value)` ：以常数时间添加或更新节点，且如果容量已满，则删除最久未使用的键值对。

> 哈希表 + 双向链表。Map 存储 `key -> Node`，实现 $O(1)$ 查询。双向链表维护使用顺序，最近使用的在头（或尾），最久未使用的在尾（或头）。
> `get`：通过 Map 找到节点，将其移动到链表头。
> `put`：若 Key 存在，更新值并移到头；若不存在，新建节点插入头。若容量满，删除链表尾部节点及 Map 中对应 Key。
>
> Time: $O(1)$, Space: $O(capacity)$

```java
class LRUCache {
    // 定义一个内部类，双向链表
    private class DListNode {
        // key是有必要的，因为后面删除的逻辑
        int key;
        int val;
        DListNode pre;
        DListNode next;

        // 构造函数
        DListNode(int key, int val) {
            this.key = key;
            this.val = val;
        }
    }

    // 其他成员变量
    private int capacity;
    private int size;
    // 通过哈希表查询要操作的链表节点
    private Map<Integer, DListNode> cache;
    // 简化边界条件判断
    private DListNode dummyhead;
    private DListNode dummytail;

    public LRUCache(int capacity) {
        this.capacity = capacity;
        this.size = 0;
        cache = new HashMap<>();
        dummyhead = new DListNode(-1, -1);
        dummytail = new DListNode(-1, -1);
        // 注意这里要连起来
        dummyhead.next = dummytail;
        dummytail.pre = dummyhead;
    }

    // 通过定位到链表节点而返回节点的数据
    public int get(int key) {
        if (cache.get(key) == null) {
            return -1;
        } else {
            DListNode node = cache.get(key);
            // 在返回前，把当前的节点移动到双向链表的头部
            moveToHead(node);
            return node.val;
        }
    }

    public void put(int key, int value) {
        if (cache.get(key) == null) {
            DListNode newNode = new DListNode(key, value);
            // 直接把新的节点添加到开头
            addToHead(newNode);
            cache.put(key, newNode);
            size++;
            if (size > capacity) {
                // 删除末尾的节点
                int keyToRemove = removeTail();
                // 在哈希表中也要删除，不然以后查找会有错误
                cache.remove(keyToRemove);
                size--;
            }
        } else {
            // 已有节点，直接更新即可
            DListNode node = cache.get(key);
            node.val = value;
            // 移动到开头
            moveToHead(node);
        }
    }

    // ------helpers------
    // moveToHead
    public void moveToHead(DListNode node) {
        // 需要先移除原节点
        removeNode(node);
        // 然后添加到开头
        addToHead(node);
    }

    // addToHead
    public void addToHead(DListNode node) {
        node.pre = dummyhead;
        node.next = dummyhead.next;
        dummyhead.next.pre = node;
        dummyhead.next = node;
    }

    // removeNode
    public void removeNode(DListNode node) {
        // 从前往后
        node.pre.next = node.next;
        // 从后往前
        node.next.pre = node.pre;
    }

    // removeTail
    public int removeTail() {
        DListNode tail = dummytail.pre;
        tail.pre.next = tail.next;
        tail.next.pre = tail.pre;
        return tail.key;
    }
}

/**
 * Your LRUCache object will be instantiated and called as such:
 * LRUCache obj = new LRUCache(capacity);
 * int param_1 = obj.get(key);
 * obj.put(key,value);
 */
```

## 重排链表-143

给你一个链表，将其重排为：`L0 → Ln → L1 → Ln - 1 → L2 → Ln - 2 → …`。

![image.png](image%206.png)

> 组合技。
> 1. 找中点：使用快慢指针找到链表中点。
> 2. 断开：将链表切分为前半部分和后半部分。
> 3. 反转：反转后半部分链表。
> 4. 合并：交替合并前半部分和反转后的后半部分。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public void reorderList(ListNode head) {
        if (head.next == null) {
            return;
        }
        ListNode middle = findmiddle(head);
        ListNode right = middle.next;
        middle.next = null;
        ListNode l1 = head;
        ListNode l2 = reverseList(right);
        merge(l1, l2);
        return;

    }

    public ListNode findmiddle(ListNode head) {
        ListNode slow = head;
        ListNode fast = head.next;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        return slow;
    }

    public ListNode reverseList(ListNode head) {
        ListNode prev = null;
        ListNode cur = head;
        while (cur != null) {
            ListNode next = cur.next;
            cur.next = prev;
            prev = cur;
            cur = next;
        }

        return prev;
    }

    // 注意是交替合并
    public void merge(ListNode l1, ListNode l2){
        ListNode head = l1;
        while(l2!=null){
            ListNode l1_tmp = l1.next;
            ListNode l2_tmp = l2.next;

            // 把l2的节点插入到l1当前节点的后面，并连接到l1的下一个节点
            l1.next = l2;
            l2.next = l1_tmp;

            // 处理下一对
            l1 = l1_tmp;
            l2 = l2_tmp;

        }

        return;
    }
}
```