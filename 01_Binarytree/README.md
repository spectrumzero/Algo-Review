# Binary Tree

[https://leetcode.cn/problem-list/hveNymj5/](https://leetcode.cn/problem-list/hveNymj5/)

## 二叉树的前序遍历-144

按照根→左→右的顺序遍历二叉树的节点，并返回节点列表。

> 经典的二叉树递归遍历。前序遍历的顺序是：**根节点 -> 左子树 -> 右子树**。递归函数直接按照此顺序访问节点即可。
>
> Time: $O(n)$, Space: $O(n)$ (recursion stack)

```java
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    private List<Integer> list = new ArrayList<>();

    public List<Integer> preorderTraversal(TreeNode root) {
        preorder(root);
        return list;
    }

    public void preorder(TreeNode root) {
        if (root == null) {
            return;
        }
        list.add(root.val);
        preorder(root.left);
        preorder(root.right);
    }
}
```

## 二叉树的中序遍历-94

按照左→根→右的顺序遍历二叉树的节点并返回节点列表。

> 经典的二叉树递归遍历。中序遍历的顺序是：**左子树 -> 根节点 -> 右子树**。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    private List<Integer> ans = new ArrayList<>();

    public List<Integer> inorderTraversal(TreeNode root) {
        dfs(root);
        return ans;
    }

    private void dfs(TreeNode root) {
        if (root == null) {
            return;
        }
        dfs(root.left);
        ans.add(root.val);
        dfs(root.right);
    }
}
```

## 二叉树的后序遍历-145

按照左→右→根的顺序遍历节点并返回节点列表。

> 经典的二叉树递归遍历。后序遍历的顺序是：**左子树 -> 右子树 -> 根节点**。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    private List<Integer> ans = new ArrayList<>();

    public List<Integer> postorderTraversal(TreeNode root) {
        dfs(root);
        return ans;
    }

    public void dfs(TreeNode root) {
        if (root == null) {
            return;
        }
        dfs(root.left);
        dfs(root.right);
        ans.add(root.val);
    }
}
```

## 二叉树的锯齿形层序遍历-103-Night

## 岛屿的最大面积-695-Night

## 求根到叶子节点数字之和-129-Night

## 对称二叉树-101

判断一个二叉树是否对称：

![image.png](../Assets/Binary%20Tree/image.png)

> 判断对称性即判断两棵子树（左子树 $L$ 和右子树 $R$）是否互为镜像。递归比较：
> 1. 根节点值相等。
> 2. $L$ 的左子节点 与 $R$ 的右子节点对称。
> 3. $L$ 的右子节点 与 $R$ 的左子节点对称。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    public boolean isSymmetric(TreeNode root) {
        return root == null || recur(root.left, root.right);
    }

    // 对称比较
    boolean recur(TreeNode L, TreeNode R) {
        // 同时越过则返回true
        if (L == null && R == null)
            return true;
        // 如果不同时越过，或当前对比的两个点不相等时，返回false
        if (L == null || R == null || L.val != R.val)
            return false;
        // 将左树的左子节点与右树的右子节点比较，将左树的右子节点与右树的左子节点比较，利用 && 来传递结果
        return recur(L.left, R.right) && recur(L.right, R.left);
    }
}
```

## 平衡二叉树-110

判断一棵树是否平衡——即所有节点的左右子树的高度差不超过1。（可能需要优化时间复杂度）

> 自顶向下的递归判断。对于每个节点，分别计算其左子树和右子树的高度，判断高度差是否小于等于 1，并递归检查左右子树是否平衡。
> （注：此解法会重复计算子树高度，时间复杂度较高。更优解法是自底向上，在计算高度的同时返回是否平衡）。
>
> Time: $O(n^2)$ (worst case for skewed tree), Space: $O(n)$

```java
class Solution {
    public boolean isBalanced(TreeNode root) {
        if (root == null) {
            return true;
        }
        // 先计算左子树的高度
        int lh = getHeight(root.left);
        // 右子树的高度
        int rh = getHeight(root.right);
        // 当前层检查，收敛
        if (Math.abs(lh - rh) > 1) {
            return false;
        }
        // 以同样的方式检查剩余所有子树
        return isBalanced(root.left) && isBalanced(root.right);
    }

    // 计算一棵树的高度（leecode104最大深度）
    public int getHeight(TreeNode root) {
        if (root == null) {
            return 0;
        }
        return Math.max(getHeight(root.left), getHeight(root.right)) + 1;
    }
}
```

## 路径总和-112

判断所有从根节点到叶子节点的路径中，有没有一条路径的和为 `targetSum` 。节点的值可以为负数。

> 递归（DFS）。每向下经过一个节点，将 `targetSum` 减去当前节点值。如果是叶子节点（左右子节点均为空）且剩余 `targetSum` 为 0，则找到路径。否则，递归检查左子树或右子树。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    public boolean hasPathSum(TreeNode root, int targetSum) {
        // 递归条件一，没有路了
        if (root == null) {
            return false;
        }
        // 递归条件二，到达一条完整路径的终点，进行检查
        if (root.left == null && root.right == null){
            return root.val == targetSum;
        }
        // 否则，当前节点为中间节点，收敛后继续往下走，按照一样的方式处理
        int rest = targetSum - root.val;
        return hasPathSum(root.left, rest) || hasPathSum(root.right, rest);
    }
}
```

## 路径总和II-113

找到所有从根节点到叶子节点的总和为 `targetSum`的路径并返回。

> 结合了 DFS 和回溯法。维护一个当前路径列表 `path`。
> 1. 选择：将当前节点值加入 `path`，更新剩余目标值。
> 2. 判断：若是叶子节点且目标值为 0，保存当前路径的副本。
> 3. 递归：对左右子树进行搜索。
> 4. 回溯：从 `path` 中移除当前节点，退回上一层。
>
> Time: $O(n^2)$, Space: $O(n)$

```java
class Solution {
    public List<List<Integer>> paths = new ArrayList<>();
    public List<Integer> path = new ArrayList<>();

    public List<List<Integer>> pathSum(TreeNode root, int targetSum) {
        dfs(root, targetSum);
        return paths;
    }

    public void dfs(TreeNode root, int targetSum) {
        // 递归的终止条件
        if (root == null) {
            return;
        }
        // 做出选择
        path.add(root.val);
        //（值传递，无需担心）
        targetSum -= root.val;
        // 如果是叶子节点
        if (root.left == null && root.right == null && targetSum == 0) {
            paths.add(new ArrayList<>(path));
        }
        // 问题缩小，收敛，继续探索，穷尽所有选项，对于二叉树就两种可能
        dfs(root.left, targetSum);
        dfs(root.right, targetSum);
        // 回溯
        path.remove(path.size() - 1);
    }
}
```

## 翻转二叉树-226

翻转一棵二叉树后返回，翻转就是把一颗树下的左右子树进行翻转。

![image.png](../Assets/Binary%20Tree/image%201.png)

> 递归遍历二叉树。对于当前节点，交换其左子节点和右子节点（指针交换）。然后递归地对原左子树和原右子树进行翻转。前序或后序遍历均可实现。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    public TreeNode invertTree(TreeNode root) {
        helper(root);
        return root;
    }

    public void helper(TreeNode root) {
        if (root == null) {
            return;
        }
        // 交换当前层
        TreeNode t1 = root.left;
        TreeNode t2 = root.right;
        root.left = t2;
        root.right = t1;
        // 以同样的方式处理下一层
        helper(t1);
        helper(t2);
    }
}
```

## 从前序与中序遍历序列构造二叉树-105

根据前序遍历的结果和中序遍历的结果来构造二叉树并返回。

![image.png](../Assets/Binary%20Tree/image%202.png)

> 利用遍历性质构造。
> 1. **前序**的第一个元素一定是根节点。
> 2. 在**中序**中找到该根节点的位置，将数组分为左子树和右子树两部分。
> 3. 根据中序中确定的左子树长度，在前序中也能划分出左子树和右子树的区间。
> 4. 递归构造左右子树。
> 使用 HashMap 存储中序元素到索引的映射，可将查找根节点的时间优化到 $O(1)$。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    private HashMap<Integer, Integer> inorderMap = new HashMap<>();

    public TreeNode buildTree(int[] preorder, int[] inorder) {
        int len = inorder.length;
        // 方便后续获取对应节点的索引
        for (int i = 0; i < len; i++) {
            inorderMap.put(inorder[i], i);
        }

        TreeNode root = dfs(preorder, inorder, 0, len - 1, 0, len - 1);
        return root;
    }

    public TreeNode dfs(int[] preorder, int[] inorder, int preStart, int preEnd, int inStart, int inEnd) {
        // 终止条件别忘记了，子数组范围无效（数组溢出）
        if (preStart > preEnd || inStart > inEnd) {
            return null;
        }

        // 拿到根节点并构建根节点
        int rootVal = preorder[preStart];
        TreeNode root = new TreeNode(rootVal);
        // 利用根节点的值获取根节点在中序遍历的序列中的索引，完成左右分隔
        int sliceIndex = inorderMap.get(rootVal);
        // 左右子树的长度，这里的计算都是以中序遍历的数组为基准的
        int leftSubLen = sliceIndex - inStart;
        int rightSubLen = inEnd - sliceIndex;
        // 这样确定了左右子树的两种遍历的序列，递归构建即可
        // 对于左子树，前序遍历的区间为[prestart+1, preStart+leftSublen]，中序为[inStart, sliceIndex-1]
        root.left = dfs(preorder, inorder, preStart + 1, preStart + leftSubLen, inStart, sliceIndex - 1);
        // 对于右子树，前序遍历的区间为[preStart+leftSublen+1, preEnd]，中序为[sliceIndex+1, inEnd]
        root.right = dfs(preorder, inorder, preStart + leftSubLen + 1, preEnd, sliceIndex + 1, inEnd);
        return root;
    }
}
```

## 从后序与中序遍历序列构造二叉树-106

根据后续和中序遍历的结果来构造二叉树并返回。

![image.png](../Assets/Binary%20Tree/image%203.png)

> 逻辑同上。区别在于**后序**遍历的**最后**一个元素是根节点。同样通过中序确定左右子树的长度，然后在后序数组中划分对应区间。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    private HashMap<Integer, Integer> inorderMap = new HashMap<>();

    public TreeNode buildTree(int[] inorder, int[] postorder) {
        int len = inorder.length;
        for (int i = 0; i < len; i++) {
            inorderMap.put(inorder[i], i);
        }

        TreeNode root = dfs(inorder, postorder, 0, len - 1, 0, len - 1);
        return root;
    }

    public TreeNode dfs(int[] inorder, int[] postorder, int inStart, int inEnd, int postStart, int postEnd) {
        if (inStart > inEnd || postStart > postEnd) {
            return null;
        }
        int rootVal = postorder[postEnd];
        TreeNode root = new TreeNode(rootVal);
        int slice = inorderMap.get(rootVal);
        int leftSize = slice - inStart;
        int rightSize = inEnd - slice;
        // 左子树
        root.left = dfs(inorder, postorder, inStart, slice - 1, postStart, postStart + leftSize - 1);
        // 右子树
        root.right = dfs(inorder, postorder, slice + 1, inEnd, postStart + leftSize,
                postEnd - 1);

        return root;

    }
}
```

## 验证二叉搜索树-98

验证一棵树是否为严格的二叉搜索树。

> 利用二叉搜索树（BST）的性质：**中序遍历**的结果必须是严格递增的序列。维护一个 `prev` 变量记录前一个访问的节点值。在递归进行中序遍历（左-根-右）时，检查当前节点值是否严格大于 `prev`。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    // 用一个 long 类型的变量来存储前一个节点的值，
    // 初始化为 Long.MIN_VALUE 来处理第一个节点（根节点或最左节点）的情况。
    // 因为节点可能是 int 型的最小值，所以不存在、不会影响后面判断的前一个节点必须要比这个最小值还要小。
    // 避免出错直接使用 Long.MIN_VALUE
    private long prev = Long.MIN_VALUE;

    public boolean isValidBST(TreeNode root) {
        // 如果是空树，是有效的BST
        if (root == null) {
            return true;
        }

        // 1. 递归遍历左子树
        if (!isValidBST(root.left)) {
            return false;
        }

        // 2. 访问当前节点 (根)
        // 如果当前节点的值小于或等于前一个节点的值，则不是BST
        if (root.val <= prev) {
            return false;
        }
        // 更新 prev 为当前节点的值
        prev = root.val;

        // 3. 递归遍历右子树
        return isValidBST(root.right);
    }
}
```

## 二叉树展开为链表-114

将一个二叉树展开为链表，链表最后的顺序为原二叉树前序遍历的顺序。

![image.png](../Assets/Binary%20Tree/image%204.png)

> 使用后序遍历（递归）的思想。
> 1. 先递归展开左子树，再递归展开右子树。
> 2. 将左子树挂到根节点的右边。
> 3. 将原右子树挂到新右子树（原左子树）的最末端。
> 这样在回溯过程中逐步将树“拉直”。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    public void flatten(TreeNode root) {
        if (root == null) {
            return;
        }
        // 原问题分解，展开左子树。我们期望这个函数的作用就是展开。
        flatten(root.left);
        // 同理
        flatten(root.right);
        // 执行普遍的交换逻辑
        // 拿到受到了影响后（即展开后的）左右子树
        TreeNode left = root.left;
        TreeNode right = root.right;
        // 把展开后的左子树连接到根节点的右边，并把根节点的左子树设置为空
        root.right = left;
        root.left = null;
        // 从根节点开始（不会有NullPointerException错误），找到最后一个节点，以此来连接右子树
        TreeNode cur = root;
        while (cur.right != null) {
            cur = cur.right;
        }
        cur.right = right;
    }
}
```

## 二叉树的最近公共祖先-236

找到二叉树中两个给定节点的最近的公共祖先，注意该祖先可以是其中的一个节点本身。

**递归法：**

> 后序遍历（自底向上）。在左右子树中寻找 `p` 和 `q`。
> 1. 若当前节点为 `null`、`p` 或 `q`，直接返回当前节点。
> 2. 如果左右子树返回的都不为空，说明 `p` 和 `q` 分居两侧，当前节点即为 LCA。
> 3. 如果只有一边不为空，说明 `p` 和 `q` 都在那一侧，返回那个非空结果。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
        if (root == null || root == p || root == q) {
            return root;
        }
        // 在左子树中寻找两个指定节点的最近公共祖先
        TreeNode left = lowestCommonAncestor(root.left, p, q);
        // 在右子树中寻找两个指定节点的最近公共祖先
        TreeNode right = lowestCommonAncestor(root.right, p, q);
        // 对两个结果进行分析，有两种情况：
        // 分列两边，当前节点就是最近公共祖先
        if (left != null && right != null) {
            return root;
        }
        // 否则，两个节点要么处在当前节点的左子树，要么处在当前节点的右子树上，故当前节点不是最近公共祖先
        // 应该返回的是以左子树（或右子树）为根节点的结果，也就是上面拿到的结果
        if (left == null) {
            return right;
        }
        if (right == null) {
            return left;
        }
        
        return null;
    }
}
```

**使用哈希：**

> 记录父节点指针。先遍历整棵树，用 HashMap 存储每个节点的父节点。然后从 `p` 开始向上追溯并记录访问路径，再从 `q` 开始向上追溯，第一个在 `p` 的访问路径中出现的节点即为 LCA。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    // key为节点，value为该节点的父节点
    private Map<TreeNode, TreeNode> parentMap = new HashMap<>();
    // 存储已经访问过的节点
    private Set<TreeNode> visited = new HashSet<>();

    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
        // 构造
        dfs(root);
        // 记得加上根节点的父节点——这个逻辑是可以省略的
        // map.put(root, null);
        // 从p开始，找到所有的父节点路径，包括p
        while (p != null) {
            // 记录她已经被访问了
            visited.add(p);
            // 继续向上找到父节点
            p = parentMap.get(p);
        }

        // 再次遍历，判断在之前的visited路径上是否存在q或q的父节点，如果存在，则返回这个最先被访问到的重复节点
        while (q != null) {
            if (visited.contains(q)) {
                return q;
            }
            // 同样继续向上
            q = parentMap.get(q);
        }

        return null;

    }

    // 遍历整棵树，将所有的节点和它对应的根节点放进map
    public void dfs(TreeNode root) {
        // 终止条件
        if (root == null) {
            return;
        }
        if (root.left != null) {
            parentMap.put(root.left, root);
        }
        if (root.right != null) {
            parentMap.put(root.right, root);
        }
        dfs(root.left);
        dfs(root.right);
    }
}
```

## 二叉搜索树的最近公共祖先-235

使用了二叉搜索树的性质。

> 利用 BST 的性质（左 < 根 < 右）。从根节点开始遍历：
> 1. 如果 `p` 和 `q` 的值都小于当前节点，说明 LCA 在左子树，向左移动。
> 2. 如果 `p` 和 `q` 的值都大于当前节点，说明 LCA 在右子树，向右移动。
> 3. 否则，说明 `p` 和 `q` 分居当前节点两侧（或者其中一个是当前节点），当前节点即为 LCA。
>
> Time: $O(n)$, Space: $O(1)$

```java
class Solution {
    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
        while (root!=null){
            if(p.val < root.val && q.val < root.val){
                // 两个节点在左子树，左边去找
                root = root.left;
            } else if (p.val > root.val && q.val > root.val){
                // 两个节点在右子树，右边去找
                root = root.right;
            } else {
                // 否则，当前这个父节点就是要返回的最近公共祖先（对于p或q本身就是这个父节点的情况也成立）
                break;
            }
        }
        return root;
        
    }
}
```

## 将有序数组转化为二叉搜索树-108

给你一个已经严格升序排列数组，根据它来构造一个（平衡的）二叉搜索树。

> 分治法。为了保持平衡，总是选择有序数组的**中间位置**元素作为根节点。然后递归地将左半部分数组构造为左子树，右半部分数组构造为右子树。
>
> Time: $O(n)$, Space: $O(\log n)$ (recursion)

```java
class Solution {
    public TreeNode sortedArrayToBST(int[] nums) {
        return builder(nums, 0, nums.length - 1);
    }

    public TreeNode builder(int[] nums, int left, int right) {
        // Base Case: 左边界超过了右边界，区间为空，返回 null
        if (left > right) {
            return null;
        }
        // 构造当前树的根节点
        int mid = left + (right - left) / 2;
        TreeNode root = new TreeNode(nums[mid]);
        // 构造当前树的左子树
        root.left = builder(nums, left, mid - 1);
        // 构造当前树的右子树
        root.right = builder(nums, mid + 1, right);
        // 返回根节点
        return root;
    }
}
```

## 二叉树的层序遍历-102

从左往右，逐层地遍历二叉树的节点并返回遍历列表。

> 使用队列（Queue）进行 BFS。关键在于每一轮循环开始时，队列中的节点数量正好等于当前层的节点总数。一次性取出该数量的节点进行处理，并将它们的子节点加入队列，从而实现分层逻辑。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    private List<List<Integer>> ans = new ArrayList<>();

    public List<List<Integer>> levelOrder(TreeNode root) {
        if (root == null) {
            return ans;
        }

        // 使用队列实现层序遍历
        Queue<TreeNode> queue = new ArrayDeque<>();
        // 根节点作为第一层完成初始化
        queue.add(root);
        while (!queue.isEmpty()) {
            // 用来存放当前层的结果
            List<Integer> currentLevel = new ArrayList<>();
            // 获取当前层的节点数，控制for循环的迭代次数
            int currentLevelSize = queue.size();
            // 利用队列先进先出的特性进行层序遍历，取出这一层的所有节点
            for (int i = 0; i < currentLevelSize; i++) {
                TreeNode node = queue.poll();
                currentLevel.add(node.val);
                // 将下一层的节点添加到队列中，由于队列的特性，这不会影响到当前层节点的取出
                if (node.left != null) {
                    queue.add(node.left);
                }
                if (node.right != null) {
                    queue.add(node.right);
                }
            }
            // 将这一层的结果添加到总结果中，然后进入下一次迭代
            ans.add(currentLevel);
        }

        return ans;
    }
}
```

### 二叉树的右视图-199

返回二叉树的层序遍历的每一层的最后一个数的集合。

**BFS：**

> 标准的层序遍历。在遍历每一层时，只将该层的**最后一个节点**加入结果集。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    public List<Integer> res = new ArrayList<>();

    public List<Integer> rightSideView(TreeNode root) {
        if (root == null) {
            return res;
        }
        Queue<TreeNode> queue = new ArrayDeque<>();
        queue.add(root);
        while (!queue.isEmpty()) {
            int currentLevelSize = queue.size();
            for (int i = 0; i < currentLevelSize; i++) {
                TreeNode node = queue.poll();
                if (i == currentLevelSize - 1) { // 检查点，当前层的最后一个元素
                    res.add(node.val);
                }
                if (node.left != null) {
                    queue.add(node.left);
                }
                if (node.right != null) {
                    queue.add(node.right);
                }
            }
        }
        return res;

    }
}
```

**DFS：**

> 按照 **根 -> 右 -> 左** 的顺序进行 DFS。维护一个 `depth` 变量。当第一次到达某个深度时（即 `depth == res.size()`），说明访问到了该层最右侧的节点，将其加入结果。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    private List<Integer> res = new ArrayList<>();

    public List<Integer> rightSideView(TreeNode root) {
        if (root == null) {
            return res;
        }

        dfs(root, 0); // 初始传入
        return res;
    }

    public void dfs(TreeNode root, int depth) {
        if (root == null) {
            return;
        }
        // 从上到下
        if (depth == res.size()) { // 相等则表示第一次到达当前层
            res.add(root.val); 
        }
        dfs(root.right, depth + 1); // 右视图
        dfs(root.left, depth + 1);
    }
}
```

## 二叉树的最大深度-104

求从根节点到离它最远的叶子节点的路径上，一共有多少个节点。

> 后序遍历（自底向上）。当前树的深度 = $\max(\text{左子树深度}, \text{右子树深度}) + 1$。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    public int maxDepth(TreeNode root) {
        if (root == null) {
            return 0;
        }

        int lDepth = maxDepth(root.left);
        int rDepth = maxDepth(root.right);
        return Math.max(lDepth, rDepth) + 1;

    }
}
```

### 二叉树的最小深度-111

求从根节点到离它最近的叶子节点的路径上，一共有多少个节点。

> 基本和求二叉树的最大深度相同，但需要注意对特殊情况的处理，即如果父节点只有一个子树，则返回该子树的最小深度即可，当然记得加上 1（当前节点）。特殊情况举例，如 [2,null,3,null,4,null,5,null,6]，应该返回 5 而不是 1，因为 1 不是叶子节点。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    public int minDepth(TreeNode root) {
        if(root == null){
            return 0;
        }
        if(root.left == null){ // 处理特殊情况
            return minDepth(root.right) + 1;
        }
        if(root.right == null){ // 处理特殊情况
            return minDepth(root.left) + 1;
        }

        int lDepth = minDepth(root.left);
        int rDepth = minDepth(root.right);
        return Math.min(lDepth, rDepth) + 1; // Math.min()
        
    }
}
```

### 二叉树的直径-543

二叉树的直径是指的是，两个相隔最远的节点之间的边的数量。**从操作上来看，实际上可以转化为，所有节点中，其左子树的最大深度+右子树的最大深度的最大值**。这题很巧妙地使用了最大深度的副作用。

> 直径可能不经过根节点。可以将其转化为：对每个节点，计算“经过该节点的最长路径长度”（即左子树深度 + 右子树深度）。
> 在后序遍历计算深度的过程中，顺便更新全局最大直径变量 `res`。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    private int res; // 多出来的部分

    public int diameterOfBinaryTree(TreeNode root) {
        maxDepth(root); // 只需要副作用
        return res;
    }

    public int maxDepth(TreeNode root) { // 二叉树的（最大）深度
        if (root == null) {
            return 0;
        }
        int ldepth = maxDepth(root.left);
        int rdepth = maxDepth(root.right);

        res = Math.max(res, ldepth + rdepth); // 顺便求得当前节点为根节点的树的直径，并与历史最大直径作比较，获得历史最大作为副作用。归的过程更新结果。
        
        return Math.max(ldepth, rdepth) + 1; // 返回值为当前节点为根节点的树的最大深度

    }
}
```

## 二叉树中的最大路径和-124

求二叉树的所有路径（自然包括不经过根节点的路径）里总和最大的那一条，返回最大的总和。

> 类似二叉树直径，在后序遍历计算“单边最大贡献”时更新全局最大路径和。
> 递归函数返回：以当前节点为起点，向下延伸的最大路径和（若贡献为负则取 0）。
> 状态更新：`res = max(res, leftGain + rightGain + node.val)`。
>
> Time: $O(n)$, Space: $O(n)$

```java
class Solution {
    private int res = Integer.MIN_VALUE;

    public int maxPathSum(TreeNode root) {
        dfs(root); // 获取副作用
        return res;
    }

    public int dfs(TreeNode root) {
        if (root == null) {
            return 0; // 增长为0
        }

        int lmax = Math.max(0, dfs(root.left)); // 0表示最多不选，而不至于选一个负数
        int rmax = Math.max(0, dfs(root.right));
        res = Math.max(res, lmax + rmax + root.val); // 更新最大路径，最开始的路径是以叶子节点为根节点的路径
        return root.val + Math.max(lmax, rmax); // 返回这一层收益最多的路径给上一层，不能同时选l和r（否则对于要返回的上一层来说，路径在非根节点的地方发生了分叉，是非法的）

    }
}
```

## 实现 Trie-208

实现一个前缀树：

- `Trie()` 初始化树对象。
- `void insert(String word)` 向树中插入字符串。
- `boolean search(String word)` 如果该字符串在树中，返回 `true`；否则，返回 `false` 。
- `boolean startsWith(String prefix)` 如果树中有字符串的前缀为 `perfix`，返回 `true` ；否则，返回 `false` 。

> 使用多叉树结构（通常为数组 `TreeNode[26]`）表示字典树。每个节点代表一个字符。
> `insert`：从根开始，若子节点不存在则创建，最后标记单词结束 `isEnd = true`。
> `search`：按字符路径查找，若路径中断则返回 false，最后检查 `isEnd` 是否为 true。
> `startsWith`：按字符路径查找，只要路径存在即返回 true。
>
> Time: $O(L)$ per op, Space: $O(N \cdot L)$ (N words, L length)

```java
class Trie {
    // 定义一个内部类，节点
    class TreeNode {
        // 节点属性一：26个引用的数组的引用（即可以通过这个属性获取到26个子节点的引用（这不意味着26个节点都已经开辟了内存——它们可能还是null））
        private TreeNode[] children = new TreeNode[26];
        // 节点属性二：当前节点是否可以作为某一个单词的终点
        private boolean isEnd = false;
    }

    // 该内部类是字典树的唯一属性
    private TreeNode root;

    public Trie() {
        root = new TreeNode();
    }

    public void insert(String word) {
        // 从根节点开始
        TreeNode cur = root;
        for (char c : word.toCharArray()) {
            // 数组的下标就代表字母本身，如果该下标的数组元素为null，就代表这个字母之前是没有来过而没有放在字典树上的
            int char2Index = c - 'a';
            // 当前字符是否已经作为一个开辟了内存的节点而存在于字典树上
            if (cur.children[char2Index] == null) {
                // 没有，则开辟，有，则复用
                cur.children[char2Index] = new TreeNode();
            }
            // 转移到这个开辟了的节点上
            cur = cur.children[char2Index];
        }
        // 对最后一个节点进行标识，表示它作为插入单词的结尾
        cur.isEnd = true;
    }

    // 精准搜索
    public boolean search(String word) {
        TreeNode cur = root;
        for (char c : word.toCharArray()) {
            int char2Index = c - 'a';
            if (cur.children[char2Index] == null) {
                return false;
            }
            cur = cur.children[char2Index];
        }
        return cur.isEnd == true;
    }

    // 前缀搜索
    public boolean startsWith(String prefix) {
        TreeNode cur = root;
        for (char c : prefix.toCharArray()) {
            int char2Index = c - 'a';
            if (cur.children[char2Index] == null) {
                return false;
            }
            cur = cur.children[char2Index];
        }
        return true;

    }
}
```