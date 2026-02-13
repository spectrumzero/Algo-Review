# Matrix and Graph

[https://leetcode.cn/problem-list/n490PICH/](https://leetcode.cn/problem-list/n490PICH/)

# 矩阵

## 螺旋矩阵-54

顺时针地螺旋遍历一个矩阵，返回遍历的结果。

![image.png](../Assets/Matrix%20and%20Graph/image.png)

> 模拟法。维护四个边界：`top`, `bottom`, `left`, `right`。按照 右 -> 下 -> 左 -> 上 的顺序遍历。每遍历完一条边，更新对应的边界（例如遍历完上方，`top++`）。注意在每次更新边界后都要检查是否需要退出循环（`if (top > bottom) break;` 等），防止越界重复访问。
>
> Time: $O(m \cdot n)$, Space: $O(1)$ (res list not counted)

```java
class Solution {
    public List<Integer> spiralOrder(int[][] matrix) {
        List<Integer> res = new ArrayList<>();
        int top = 0, bottom = matrix.length - 1, left = 0, right = matrix[0].length - 1;
        while (true) {
            // 向右
            for (int i = left; i <= right; i++) {
                res.add(matrix[top][i]);
            }
            // 走到尽头后开始向下，而且必须要在这里加上 break 判断，以免间接影响到后面所有涉及 matrix[top][] 的逻辑
            // 有任何一个 break 出现都意味着没有宽度或高度了，自然就遍历完了
            top++;
            if (top > bottom)
                break;
            // 向下
            for (int i = top; i <= bottom; i++) {
                res.add(matrix[i][right]);
            }
            // 走到尽头后开始向左，同理也要加上 break 判断，以免间接影响到后续所有和 matrix[][right] 的逻辑
            right--;
            if (right < left)
                break;
            // 向左
            for (int i = right; i >= left; i--) {
                res.add(matrix[bottom][i]);
            }
            // 向上
            bottom--;
            if (bottom < top)
                break;
            for (int i = bottom; i >= top; i--) {
                res.add(matrix[i][left]);
            }
            // 接着向右
            left++;
            if (left > right)
                break;
        }
        return res;

    }
}
```

## 螺旋矩阵II-59

给你一个正整数 `n` ，生成一个包含 `1` 到 `n2` 所有元素，且元素按顺时针顺序螺旋排列的 `n x n` 正方形矩阵 `matrix` 。

![image.png](../Assets/Matrix%20and%20Graph/image%201.png)

> 逻辑同上。维护四个边界和当前要填入的数字 `num`。
>
> Time: $O(n^2)$, Space: $O(1)$

```java
class Solution {
    public int[][] generateMatrix(int n) {
        int[][] res = new int[n][n];
        int top = 0, bottom = n - 1, left = 0, right = n - 1;
        int num = 1;
        while (true) {
            // 向右
            for (int i = left; i <= right; i++) {
                res[top][i] = num;
                num++;
            }
            // 向下
            top++;
            if (top > bottom) {
                break;
            }
            for (int i = top; i <= bottom; i++) {
                res[i][right] = num;
                num++;
            }
            // 向左
            right--;
            if (right < left) {
                break;
            }
            for (int i = right; i >= left; i--) {
                res[bottom][i] = num;
                num++;
            }
            // 向上
            bottom--;
            if (bottom < top) {
                break;
            }
            for (int i = bottom; i >= top; i--) {
                res[i][left] = num;
                num++;
            }
            // 接着向右
            left++;
            if (left > right) {
                break;
            }
        }
        return res;

    }
}
```

## 旋转图像-48

原地顺时针旋转矩阵 90 度。

> 线性代数技巧。顺时针旋转 90 度 = **先沿主对角线（左上到右下）翻转** + **再沿垂直中轴线（水平）翻转**。
> 注意：沿对角线翻转时，内层循环从 `i+1` 开始。
>
> Time: $O(n^2)$, Space: $O(1)$

```java
class Solution {
    public void rotate(int[][] matrix) {
        // 先沿着主对角线（左上右下）对折交换元素
        int n = matrix.length;
        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                int tmp = matrix[i][j];
                matrix[i][j] = matrix[j][i];
                matrix[j][i] = tmp;
            }
        }
        // 再对每一行反转元素
        for (int i = 0; i < n; i++) {
            int left = 0, right = n - 1;
            while (left < right) {
                int tmp = matrix[i][left];
                matrix[i][left] = matrix[i][right];
                matrix[i][right] = tmp;
                left++;
                right--;
            }
        }
    }
}
```

## 岛屿数量-200

给你一个由 `'1'`（陆地）和 `'0'`（水）组成的的二维网格，请你计算网格中岛屿的数量。一个完整岛屿的上下左右完全被水包围。

**BFS：**

> 遍历网格。遇到 `'1'`（陆地），岛屿数加 1，并触发 BFS。
> BFS 过程：使用队列，将当前陆地加入队列并**置为 '0'**（标记为已访问，避免重复统计）。从队列中取出坐标，检查上下左右四个邻居，若是 `'1'` 则加入队列并置为 `'0'`。
>
> Time: $O(m \cdot n)$, Space: $O(\min(m, n))$

```java
class Solution {
    public int numIslands(char[][] grid) {
        int row = grid.length, col = grid[0].length;
        int res = 0;
        for (int i = 0; i < row; i++) {
            for (int j = 0; j < col; j++) {
                if (grid[i][j] == '1') {
                    // 发现一个岛屿，之后就触发大水
                    res++;
                    // 开始广度优先搜索(大水漫灌周边元素)
                    bfs(grid, i, j);
                    // 返回后，这个岛已经全部被淹没，然后寻找下一个岛，等待下一次 res 触发
                }
            }
        }
        return res;
    }

    public void bfs(char[][] grid, int r, int c) {
        // 存放坐标的队列
        Deque<int[]> queue = new ArrayDeque<>();
        queue.offer(new int[] { r, c });
        grid[r][c] = '0';
        // 上下左右四个方向，行移动使用dir[0]，列移动使用dir[1]
        // 必须是上下左右，而不能仅仅是向下和向右
        int[][] directions = new int[][] { { -1, 0 }, { 1, 0 }, { 0, -1 }, { 0, 1 } };
        while (!queue.isEmpty()) { // 广度优先搜索
            // 取出当前元素
            int[] curLocation = queue.poll();
            int curR = curLocation[0];
            int curC = curLocation[1];
            // 四种方向
            for (int[] dir : directions) {
                int nextR = curR + dir[0];
                int nextC = curC + dir[1];
                if (nextR >= 0 && nextR <= grid.length - 1 && nextC >= 0 && nextC <= grid[0].length - 1
                        && grid[nextR][nextC] == '1') {
                    queue.offer(new int[] { nextR, nextC });
                    grid[nextR][nextC] = '0';
                }
            }
        }

    }
}
```

**DFS：**

> 遍历网格。遇到 `'1'`，岛屿数加 1，并触发 DFS。
> DFS 过程：将当前格子置为 `'0'`，然后递归调用 DFS 访问上下左右四个方向的格子（需检查边界和是否为陆地）。
>
> Time: $O(m \cdot n)$, Space: $O(m \cdot n)$ (recursion stack)

```java
class Solution {
    public int numIslands(char[][] grid) {
        int row = grid.length, col = grid[0].length;
        int res = 0;
        for (int i = 0; i < row; i++) {
            for (int j = 0; j < col; j++) {
                if (grid[i][j] == '1') {
                    // 发现一个岛屿，之后就触发大水
                    res++;
                    // 开始深度优先搜索(大水漫灌周边元素)
                    bfs(grid, i, j);
                    // 返回后，这个岛已经全部被淹没，然后寻找下一个岛，等待下一次 res 触发
                }
            }
        }
        return res;
    }

    public void bfs(char[][] grid, int r, int c) {
        if (r < 0 || r >= grid.length || c < 0 || c >= grid[0].length || grid[r][c] == '0') {
            return;
        }
        grid[r][c] = '0';
        bfs(grid, r - 1, c);
        bfs(grid, r + 1, c);
        bfs(grid, r, c - 1);
        bfs(grid, r, c + 1);

    }
}
```

# 图

## 课程表-207

你这个学期必须修 `numCourses` 门课程，记为 `0` 到 `numCourses - 1` ，但在修某些课程之前需要一些先修课程。 `prerequisites` 为先修课程数组，其中 `prerequisites[i] = [a, b]` ，表示如果要学习课程 `a` 则必须先学习课程  `b` ，即 `b→a`的关系。请你判断是否可能完成所有课程的学习。（`prerequisites[i]` 中的所有课程对互不相同）

> 拓扑排序（Kahn 算法）。
> 1. 构建邻接表和入度数组。
> 2. 将所有入度为 0 的节点（课程）加入队列。
> 3. 当队列不为空时，取出节点，计数加 1，并将其邻接节点的入度减 1。
> 4. 若邻接节点入度减为 0，则加入队列。
> 5. 最后判断计数是否等于课程总数。
>
> Time: $O(V+E)$, Space: $O(V+E)$

```java
class Solution {
    public boolean canFinish(int numCourses, int[][] prerequisites) {
        // 统计每一门课的入度
        int[] indegree = new int[numCourses];
        // 构建图（关系），每一个顶点（这里作为先修课程）后跟着一个关联的（目标）顶点列表
        // 根据题意，课程在入度数组中的索引，和在邻接表中的索引，其实都是按照课程的顺序来排的，即从 0 排到 numCourses - 1，都是契合的。
        List<List<Integer>> graph = new ArrayList<>();
        for (int i = 0; i < numCourses; i++) {
            graph.add(new ArrayList<Integer>());
        }
        for (int[] prerequisite : prerequisites) {
            // 目标课程
            int goal = prerequisite[0];
            // 先修课程
            int pre = prerequisite[1];
            // 更新目标课程的入度
            indegree[goal]++;
            // 更新先修课程的后面关联的目标课程
            graph.get(pre).add(goal);
        }

        // 开始 BFS
        Deque<Integer> queue = new ArrayDeque<>();
        // 把入度为0的课程都放进去以初始化队列
        for (int i = 0; i < numCourses; i++) {
            if (indegree[i] == 0) {
                queue.offer(i);
            }
        }
        int learned = 0;
        while (!queue.isEmpty()) {
            int learnedCourse = queue.poll();
            // 已学习一门课程
            learned++;
            // 引申出关联课程（拓扑排序）
            List<Integer> nextCourseList = graph.get(learnedCourse);
            // 用列表来更新每一门关联课程的（入度）信息，因为有一门先修完成了
            for (Integer nextCourse : nextCourseList) {
                indegree[nextCourse]--;
                // 不再有先修，则下一步可以修了，放进队列
                if (indegree[nextCourse] == 0) {
                    queue.offer(nextCourse);
                }
            }
        }

        // 退出循环后如果最终所修的课等于要求要修的课，则表示修完了（如果小于要求修的课，则说明有环（死锁，不可能修完），循环提前结束）
        return learned == numCourses;

    }
}
```