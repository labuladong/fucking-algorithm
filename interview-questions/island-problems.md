# Solve All Island Problems in One Article



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [1020. Number of Enclaves](https://leetcode.com/problems/number-of-enclaves/) | [1020. Number of Enclaves](https://leetcode.cn/problems/number-of-enclaves/) | 🟠 |
| [1254. Number of Closed Islands](https://leetcode.com/problems/number-of-closed-islands/) | [1254. Number of Closed Islands](https://leetcode.cn/problems/number-of-closed-islands/) | 🟠 |
| [1905. Count Sub Islands](https://leetcode.com/problems/count-sub-islands/) | [1905. Count Sub Islands](https://leetcode.cn/problems/count-sub-islands/) | 🟠 |
| [200. Number of Islands](https://leetcode.com/problems/number-of-islands/) | [200. Number of Islands](https://leetcode.cn/problems/number-of-islands/) | 🟠 |
| [694. Number of Distinct Islands](https://leetcode.com/problems/number-of-distinct-islands/)🔒 | [694. Number of Distinct Islands](https://leetcode.cn/problems/number-of-distinct-islands/)🔒 | 🟠 |
| [695. Max Area of Island](https://leetcode.com/problems/max-area-of-island/) | [695. Max Area of Island](https://leetcode.cn/problems/max-area-of-island/) | 🟠 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Binary Tree Algorithms (Core Principles)](https://labuladong.online/algo/essential-technique/binary-tree-summary/)
> - [Backtracking Algorithm Framework](https://labuladong.online/algo/essential-technique/backtrack-framework/)
> - [Answers to Some Questions about Backtracking/DFS Algorithms](https://labuladong.online/algo/essential-technique/backtrack-vs-dfs/)

Island problems are classic, high-frequency interview questions. The basic problem isn't hard, but this kind of problem has some interesting extensions, such as counting sub-islands or counting islands with distinct shapes. This article takes care of all of them in one go.

**The core of the island problems is traversing a two-dimensional array with DFS/BFS**.

This article mainly explains how to solve the island problems with DFS, but the core idea with BFS is exactly the same; it's just a matter of rewriting DFS as BFS.

So how do you use DFS in a two-dimensional matrix? If you treat every position in the matrix as a node, and the four positions above, below, left and right of it as its adjacent nodes, then the whole matrix can be abstracted as a mesh-like "graph" structure.

According to [The Framework Thinking for Learning Data Structures and Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/), we can adapt the binary tree traversal framework into a DFS code framework for a two-dimensional matrix:

```java
// binary tree traversal framework
void traverse(TreeNode root) {
    traverse(root.left);
    traverse(root.right);
}

// two-dimensional matrix traversal framework
void dfs(int[][] grid, int i, int j, boolean[][] visited) {
    int m = grid.length, n = grid[0].length;
    if (i < 0 || j < 0 || i >= m || j >= n) {
        // out of index bounds
        return;
    }
    if (visited[i][j]) {
        // (i, j) has already been visited
        return;
    }

    // enter the current node (i, j)
    visited[i][j] = true;

    // enter the adjacent nodes (quadtree)
    // up
    dfs(grid, i - 1, j, visited);
    // down
    dfs(grid, i + 1, j, visited);
    // left
    dfs(grid, i, j - 1, visited);
    // right
    dfs(grid, i, j + 1, visited);
}
```

Because a two-dimensional matrix is essentially a "graph", the traversal needs a boolean `visited` array to avoid going back. If you can understand the code above, all the island problems are easy to handle.

Here's another common trick for two-dimensional arrays. You will sometimes see a "direction array" used to handle the traversal up, down, left and right. It's very similar to the code in the earlier article [Union-Find Algorithm](https://labuladong.online/algo/data-structure/union-find/):

```java
// direction array, representing up, down, left and right respectively
int[][] dirs = new int[][]{{-1,0}, {1,0}, {0,-1}, {0,1}};

void dfs(int[][] grid, int i, int j, boolean[][] visited) {
    int m = grid.length, n = grid[0].length;
    if (i < 0 || j < 0 || i >= m || j >= n) {
        // out of index bounds
        return;
    }
    if (visited[i][j]) {
        // (i, j) has already been visited
        return;
    }

    // enter node (i, j)
    visited[i][j] = true;
    // recursively traverse the nodes above, below, left and right
    for (int[] d : dirs) {
        int next_i = i + d[0];
        int next_j = j + d[1];
        dfs(grid, next_i, next_j, visited);
    }
    // leave node (i, j)
}
```

This style simply uses a for loop to handle the traversal up, down, left and right. Choose whichever style you like. Below we'll solve problems with the framework above, combined with the visualization panel.







## Number of Islands

This is LeetCode problem 200, "Number of Islands", the simplest and most classic one. The input is a two-dimensional array `grid` that contains only `0` or `1`, where `0` is sea water and `1` is land, and the matrix is assumed to be surrounded by sea water on all four sides.

Connected land forms an island. Please write an algorithm that counts the islands in the matrix `grid`. The function signature is as follows:

```java
int numIslands(char[][] grid);
```

For example, the `grid` below has four islands, so the algorithm should return 4:

![](https://labuladong.online/algo/images/island/1.jpg)

The idea is simple. The key is how to find and mark the "islands", which is where DFS comes into play. Let's go straight to the solution code:

```java
class Solution {
    // main function, count the islands
    int numIslands(char[][] grid) {
        int res = 0;
        int m = grid.length, n = grid[0].length;
        // traverse grid
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == '1') {
                    // each time an island is found, add one to the island count
                    res++;
                    // then flood the island with DFS
                    dfs(grid, i, j);
                }
            }
        }
        return res;
    }

    // starting from (i, j), turn all the adjacent land into sea water
    void dfs(char[][] grid, int i, int j) {
        int m = grid.length, n = grid[0].length;
        if (i < 0 || j < 0 || i >= m || j >= n) {
            // out of index bounds
            return;
        }
        if (grid[i][j] == '0') {
            // already sea water
            return;
        }
        // turn (i, j) into sea water
        grid[i][j] = '0';
        // flood the land above, below, left and right
        dfs(grid, i + 1, j);
        dfs(grid, i, j + 1);
        dfs(grid, i - 1, j);
        dfs(grid, i, j - 1);
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/number-of-islands/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌟 Code Visualization 🌟</strong>
</summary>
</details>
</a>
<hr/>



**Why do we "flood" the island with DFS each time we meet one? Mainly to save trouble and avoid maintaining a `visited` array**.

Because the `dfs` function returns immediately when it reaches a position with the value `0`, setting every position we pass to `0` is enough to avoid going back.

> [!TIP]
> This kind of DFS algorithm has another name, the FloodFill algorithm. Doesn't the name FloodFill seem quite fitting now~

That's it for this most basic problem. Let's see what twists the later problems have.

## Number of Closed Islands

In the previous problem, the four sides of the matrix can be considered surrounded by sea water too, so land along the edges also counts as an island.

LeetCode problem 1254, "Number of Closed Islands", differs from the previous problem in two ways:

1. `0` represents land and `1` represents sea water.

2. You are asked to count the "closed islands". A "closed island" is a group of `0`s completely surrounded by `1`s above, below, left and right, which means that **land along the edges does not count as a "closed island"**.

The function signature is as follows:

```java
int closedIsland(int[][] grid)
```

For example, given the following two-dimensional matrix as input:

![](https://labuladong.online/algo/images/island/2.png)

The algorithm returns 2. Only the `0`s in the gray parts of the figure are "closed islands" surrounded by sea water on all sides.

**So how do we identify a "closed island"? It's actually simple: take the previous problem and rule out the islands along the edges, and aren't the remaining ones the "closed islands"**?

With this idea, we can go straight to the code. Note that in this problem `0` represents land and `1` represents sea water:

```java
class Solution {
    // main function: count the closed islands
    public int closedIsland(int[][] grid) {
        int m = grid.length, n = grid[0].length;
        for (int j = 0; j < n; j++) {
            // flood the islands along the top edge
            dfs(grid, 0, j);
            // flood the islands along the bottom edge
            dfs(grid, m - 1, j);
        }
        for (int i = 0; i < m; i++) {
            // flood the islands along the left edge
            dfs(grid, i, 0);
            // flood the islands along the right edge
            dfs(grid, i, n - 1);
        }
        // traverse grid, the remaining islands are all closed islands
        int res = 0;
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == 0) {
                    res++;
                    dfs(grid, i, j);
                }
            }
        }
        return res;
    }

    // starting from (i, j), turn all the adjacent land into sea water
    void dfs(int[][] grid, int i, int j) {
        int m = grid.length, n = grid[0].length;
        if (i < 0 || j < 0 || i >= m || j >= n) {
            return;
        }
        if (grid[i][j] == 1) {
            // already sea water
            return;
        }
        // turn (i, j) into sea water
        grid[i][j] = 1;
        // flood the land above, below, left and right
        dfs(grid, i + 1, j);
        dfs(grid, i, j + 1);
        dfs(grid, i - 1, j);
        dfs(grid, i, j - 1);
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/number-of-closed-islands/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🥳 Code Visualization 🥳</strong>
</summary>
</details>
</a>
<hr/>



As long as you flood the land along the edges in advance, what you count afterward is the closed islands.

> [!TIP]
> Besides DFS/BFS, Union-Find is also an option for this kind of island problem. The earlier article [Union-Find Algorithm](https://labuladong.online/algo/data-structure/union-find/) used Union-Find to solve a similar problem.

With a slight change, the solution to this island problem can solve LeetCode problem 1020, "Number of Enclaves". That problem doesn't ask for the number of closed islands, but for the total area of the closed islands.

The idea is the same: first flood the land along the edges, then count the remaining land. Very simple. But note that in problem 1020, `1` represents land and `0` represents sea water.

Space is limited, so I won't write out the code. Let's move on to the other island problems.

## Max Area of Island

This is LeetCode problem 695, "Max Area of Island". `0` represents sea water and `1` represents land. Now you're not asked to count the islands, but to compute the area of the largest one. The function signature is as follows:

```java
int maxAreaOfIsland(int[][] grid)
```

For example, given the following two-dimensional matrix as input:

![](https://labuladong.online/algo/images/island/3.jpg)

The largest island is the orange-red one, and the algorithm returns its area, 6.

**The general idea of this problem is exactly the same as before, except that while the `dfs` function floods an island, it should also find a way to record the island's area**.

We can give the `dfs` function a return value that records the number of land cells flooded each time. Let's go straight to the solution:

```java
class Solution {
    public int maxAreaOfIsland(int[][] grid) {
        // record the maximum area of the islands
        int res = 0;
        int m = grid.length, n = grid[0].length;
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == 1) {
                    // flood the island and update the maximum island area
                    res = Math.max(res, dfs(grid, i, j));
                }
            }
        }
        return res;
    }

    // flood the land adjacent to (i, j) and return the area of the flooded land
    int dfs(int[][] grid, int i, int j) {
        int m = grid.length, n = grid[0].length;
        if (i < 0 || j < 0 || i >= m || j >= n) {
            // out of index bounds
            return 0;
        }
        if (grid[i][j] == 0) {
            // already sea water
            return 0;
        }
        // turn (i, j) into sea water
        grid[i][j] = 0;

        return dfs(grid, i + 1, j)
            + dfs(grid, i, j + 1)
            + dfs(grid, i - 1, j)
            + dfs(grid, i, j - 1) + 1;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/max-area-of-island/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌈 Code Visualization 🌈</strong>
</summary>
</details>
</a>
<hr/>



The solution is much the same as before, so I won't say more. The next two island problems take more skill, so let's focus on them.

## Number of Sub-Islands

If the previous problems are all template problems, then LeetCode problem 1905, "Count Sub Islands", may take some thought:

<Problem slug="count-sub-islands" />

**The key to this problem is how to quickly identify a sub-island**. You can certainly do it with [Union-Find Algorithm](https://labuladong.online/algo/data-structure/union-find/), but this article focuses on DFS, so I won't go into Union-Find.

When is an island `B` in `grid2` a sub-island of an island `A` in `grid1`?

When all the land in island `B` is also land in island `A`, island `B` is a sub-island of island `A`.

**Conversely, if island `B` contains a piece of land whose corresponding position in island `A` is sea water, then island `B` is not a sub-island of island `A`**.

So we just need to traverse all the islands in `grid2` and rule out those that can't be sub-islands. The rest are the sub-islands.

Following this idea, we can write the code directly:

```java
class Solution {
    public int countSubIslands(int[][] grid1, int[][] grid2) {
        int m = grid1.length, n = grid1[0].length;
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (grid1[i][j] == 0 && grid2[i][j] == 1) {
                    // this island is definitely not a sub-island, flood it
                    dfs(grid2, i, j);
                }
            }
        }
        // now the remaining islands in grid2 are all sub-islands, count them
        int res = 0;
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (grid2[i][j] == 1) {
                    res++;
                    dfs(grid2, i, j);
                }
            }
        }
        return res;
    }

    // starting from (i, j), turn all the adjacent land into sea water
    void dfs(int[][] grid, int i, int j) {
        int m = grid.length, n = grid[0].length;
        if (i < 0 || j < 0 || i >= m || j >= n) {
            return;
        }
        if (grid[i][j] == 0) {
            return;
        }

        grid[i][j] = 0;
        dfs(grid, i + 1, j);
        dfs(grid, i, j + 1);
        dfs(grid, i - 1, j);
        dfs(grid, i, j - 1);
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/count-sub-islands/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🎃 Code Visualization 🎃</strong>
</summary>
</details>
</a>
<hr/>



The idea of this problem is somewhat similar to counting "closed islands", except that the latter rules out the islands along the edges, while the former rules out the islands that can't be sub-islands.

## Number of Distinct Islands

This is the last island problem in this article. As the grand finale, it is of course the most interesting one.

LeetCode problem 694, "Number of Distinct Islands", again takes a two-dimensional matrix as input, where `0` represents sea water and `1` represents land. This time you are asked to count the **distinct** islands. The function signature is as follows:

```java
int numDistinctIslands(int[][] grid)
```

For example, given the following two-dimensional matrix as input:

![](https://labuladong.online/algo/images/island/5.jpg)

There are four islands, but the ones in the bottom left and the top right have the same shape, so there are three distinct islands, and the algorithm returns 3.

Clearly we have to find a way to convert the "islands" in the two-dimensional matrix into something like a string, then remove duplicates with a data structure like a HashSet, and finally get the number of distinct islands.

Turning an island into a string is, put plainly, serialization, and serialization is, put plainly, traversal. The earlier article [Binary Tree in Action (Serialization)](https://labuladong.online/algo/data-structure/serialize-and-deserialize-binary-tree/) covered converting between binary trees and strings, and it's similar here.

**First, for islands with the same shape, if we start from the same starting point, the `dfs` function must traverse them in the same order**.

That's because the traversal order is hard-coded in your recursive function and doesn't change dynamically:

```java
void dfs(int[][] grid, int i, int j) {
    // recursion order:
    // up
    dfs(grid, i - 1, j);
    // down
    dfs(grid, i + 1, j);
    // left
    dfs(grid, i, j - 1);
    // right
    dfs(grid, i, j + 1);
}
```

So in a sense, the traversal order can be used to describe the shape of an island. Take the two islands in the figure below:

![](https://labuladong.online/algo/images/island/6.png)

Suppose their traversal order is:

```
down, right, up, undo up, undo right, undo down
```

If I use `1, 2, 3, 4` to represent up, down, left and right respectively, and `-1, -2, -3, -4` to represent undoing up, down, left and right, then their traversal order can be represented like this:

```
2, 4, 1, -1, -4, -2
```

**You see, this is equivalent to the serialized result of the island. As long as we generate this string of numbers each time we traverse an island with `dfs` and compare them, we can count how many distinct islands there are**.

::: info Do we have to record the "undo" operations?

A careful reader asked: why does the traversal order need the "undo" operations to be represented uniquely? Wouldn't it also work without recording them? No, the undo operations really must be recorded.

For example, "down, right, undo right, undo down" and "down, undo down, right, undo right" are obviously two different traversal orders. But if the undo operations aren't recorded, both of them are "down, right" and become the same traversal order, which is obviously wrong.

:::

So we need to modify the `dfs` function slightly and add some parameters to record the traversal order:

```java
void dfs(int[][] grid, int i, int j, StringBuilder sb, int dir) {
    int m = grid.length, n = grid[0].length;
    if (i < 0 || j < 0 || i >= m || j >= n 
        || grid[i][j] == 0) {
        return;
    }
    // preorder position: enter (i, j)
    grid[i][j] = 0;
    sb.append(dir).append(',');
    
    // up
    dfs(grid, i - 1, j, sb, 1);
    // down
    dfs(grid, i + 1, j, sb, 2);
    // left
    dfs(grid, i, j - 1, sb, 3);
    // right
    dfs(grid, i, j + 1, sb, 4);
    
    // postorder position: leave (i, j)
    sb.append(-dir).append(',');
}
```

> [!NOTE]
> Look at this code carefully: it makes a choice before the recursion and undoes the choice after it. Doesn't it look like the [Backtracking Algorithm Framework](https://labuladong.online/algo/essential-technique/backtrack-framework/)? In fact it is a backtracking algorithm, because it focuses on the "branches" (the traversal order of the island), not the "nodes" (each cell of the island).
> 
> You can perfectly well rewrite this function in the standard form of a backtracking algorithm.

`dir` records the direction, and after the `dfs` recursion ends, `sb` holds the whole traversal order. With this `dfs` function, the rest is easy, and we can write the final solution code directly:

```java
class Solution {
    public int numDistinctIslands(int[][] grid) {
        int m = grid.length, n = grid[0].length;
        // record the serialized results of all the islands
        HashSet<String> islands = new HashSet<>();
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == 1) {
                    // flood this island and store its serialized result
                    StringBuilder sb = new StringBuilder();
                    // the initial direction can be anything, it doesn't affect correctness
                    dfs(grid, i, j, sb, 666);
                    islands.add(sb.toString());
                }
            }
        }
        // number of distinct islands
        return islands.size();
    }

    private void dfs(int[][] grid, int i, int j, StringBuilder sb, int dir) {
        // see above
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/number-of-distinct-islands/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🥳 Code Visualization 🥳</strong>
</summary>
</details>
</a>
<hr/>



And with that the problem is solved. As for why the `dir` argument can be anything in the initial call to `dfs`: this `dfs` function is actually a backtracking algorithm, and it focuses on the "branches" rather than the "nodes". The earlier article [Graph Structure Basics and Generic Implementation](https://labuladong.online/algo/data-structure-basic/graph-basic/) explains the specific difference, so I won't repeat it here.

That's the thinking behind all the island problems. Most people can probably solve the earlier ones, but the last two are rather clever. I hope this article helps you. 







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [[Practice] Classic BFS Exercises II](https://labuladong.online/algo/problem-set/bfs-ii/)
 - [[Practice] Classic Backtracking Exercises I](https://labuladong.online/algo/problem-set/backtrack-i/)
 - [[Practice] Classic Backtracking Exercises II](https://labuladong.online/algo/problem-set/backtrack-ii/)
 - [[Practice] Classic Union-Find Exercises](https://labuladong.online/algo/problem-set/union-find/)
 - [Core Principles of Binary Tree Algorithms](https://labuladong.online/algo/essential-technique/binary-tree-summary/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [1219. Path with Maximum Gold](https://leetcode.com/problems/path-with-maximum-gold/?show=1) | [1219. Path with Maximum Gold](https://leetcode.cn/problems/path-with-maximum-gold/?show=1) | 🟠 |
| [547. Number of Provinces](https://leetcode.com/problems/number-of-provinces/?show=1) | [547. Number of Provinces](https://leetcode.cn/problems/number-of-provinces/?show=1) | 🟠 |
| [79. Word Search](https://leetcode.com/problems/word-search/?show=1) | [79. Word Search](https://leetcode.cn/problems/word-search/?show=1) | 🟠 |
| [924. Minimize Malware Spread](https://leetcode.com/problems/minimize-malware-spread/?show=1) | [924. Minimize Malware Spread](https://leetcode.cn/problems/minimize-malware-spread/?show=1) | 🔴 |
| - | [Interview Question 13. Range of Motion of a Robot](https://leetcode.cn/problems/ji-qi-ren-de-yun-dong-fan-wei-lcof/?show=1) | 🟠 |
| - | [Sword Offer II 105. Max Area of Island](https://leetcode.cn/problems/ZL6zAn/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)