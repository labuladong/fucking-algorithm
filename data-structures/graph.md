# Graph Algorithm Basics

<p align='center'>
<a href="https://github.com/labuladong/fucking-algorithm" target="view_window"><img alt="GitHub" src="https://img.shields.io/github/stars/labuladong/fucking-algorithm?label=Stars&style=flat-square&logo=GitHub"></a>
<a href="https://labuladong.online/algo/" target="_blank"><img class="my_header_icon" src="https://img.shields.io/static/v1?label=Courses&message=View&color=pink&style=flat"></a>
<a href="https://www.zhihu.com/people/labuladong"><img src="https://img.shields.io/badge/Zhihu-@labuladong-000000.svg?style=flat-square&logo=Zhihu"></a>
<a href="https://space.bilibili.com/14089380"><img src="https://img.shields.io/badge/Bilibili-@labuladong-000000.svg?style=flat-square&logo=Bilibili"></a>
</p>

![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: The price of the [website membership](https://labuladong.online/algo/intro/site-vip/) will increase soon; existing users can now renew~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [797. All Paths From Source to Target](https://leetcode.com/problems/all-paths-from-source-to-target/) | [797. All Paths From Source to Target](https://leetcode.cn/problems/all-paths-from-source-to-target/) | 🟠
| - | [Sword Offer II 110. All Paths](https://leetcode.cn/problems/bP4bmD/) | 🟠

**-----------**

> tip: This article has a video version: [Graph Theory Basics and Traversal Algorithms](https://www.bilibili.com/video/BV19G41187cL/). I recommend following my Bilibili account, where I walk you through the slightly harder algorithm techniques on video.



Readers often ask me about the "graph" data structure. In fact, I said in [The Framework Thinking for Learning Data Structures and Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/) that although graphs allow more algorithms and can solve more complex problems, essentially a graph can be considered an extension of an N-ary tree.

Graph problems rarely appear in interviews and written exams. Even when they do, they are mostly simple traversal problems, and you can basically copy the traversal of N-ary trees directly.

So, in keeping with the style of our account, this article covers only the most practical parts of "graphs", the ones closest to us, to give you an intuitive understanding of graphs. At the end I list other classic graph algorithms, which you should be able to handle after understanding this article.

### The Logical Structure and Concrete Implementation of Graphs

A graph consists of **nodes** and **edges**. Its logical structure is as follows:

![](https://labuladong.online/algo/images/graph/0.jpg)

**What does "logical structure" mean? It means that, for ease of study, we abstract the graph into this form**.

Based on this logical structure, we can think of each node as implemented like this:

<!-- muliti_language -->
```java
/* logical structure of a graph node */
class Vertex {
    int id;
    Vertex[] neighbors;
}
```

Doesn't this implementation look familiar? It is almost exactly the same as the N-ary tree node we discussed before:

<!-- muliti_language -->
```java
/* basic N-ary tree node */
class TreeNode {
    int val;
    TreeNode[] children;
}
```

So there is really nothing profound about graphs. Essentially a graph is just a fancier N-ary tree, and the DFS/BFS traversal algorithms that work on trees all work on graphs.

However, the implementation above is a "logical" one. In practice we rarely use this `Vertex` class to implement a graph, but use the well-known **adjacency list and adjacency matrix** instead.

Take the same graph as before:

![](https://labuladong.online/algo/images/graph/0.jpg)

Stored as an adjacency list and an adjacency matrix, it looks like this:

![](https://labuladong.online/algo/images/graph/2.jpeg)

The adjacency list is intuitive: I store all the neighbors of each node `x` in a list and then associate `x` with that list, so that from a node `x` I can find all of its adjacent nodes.

The adjacency matrix is a two-dimensional boolean array, which we'll call `matrix` for now. If nodes `x` and `y` are connected, set `matrix[x][y]` to `true` (the green squares in the picture above represent `true`). To find the neighbors of node `x`, just scan through `matrix[x][..]`.

Expressed in code, the adjacency list and adjacency matrix look roughly like this:

<!-- muliti_language -->
```java
// adjacency list
// graph[x] stores all neighbor nodes of x
List<Integer>[] graph;

// adjacency matrix
// matrix[x][y] records whether there is an edge from x to y
boolean[][] matrix;
```

**So why are there two ways to store a graph? Surely because each has its own pros and cons**.

The advantage of the adjacency list is that it takes up less space.

Look at all those empty positions in the adjacency matrix: it certainly needs more storage space.

However, the adjacency list cannot quickly determine whether two nodes are adjacent.

For example, if I want to check whether node `1` is adjacent to node `3`, I have to look for `3` in the neighbor list of `1` in the adjacency list. With the adjacency matrix it's simple: just look at `matrix[1][3]`, which is very efficient.

So which way to implement a graph depends on the specific situation.

::: tip

In ordinary algorithm problems, the adjacency list is used more often, mainly because it is simpler to work with, but that doesn't mean the adjacency matrix should be taken lightly. The matrix is a powerful mathematical tool, and some hidden properties of graphs can be revealed through ingenious matrix operations. But this article does not intend to bring in mathematics, so interested readers can search and learn on their own.

:::

Finally, let's clarify a concept specific to graph theory, **degree**. In an undirected graph, the "degree" of a node is the number of edges connected to it.

Since the edges of a directed graph have directions, the "degree" of each node in a directed graph is divided into **indegree** and **outdegree**, as in the picture below:

![](https://labuladong.online/algo/images/graph/0.jpg)

Node `3` has an indegree of 3 (three edges point to it) and an outdegree of 1 (it has 1 edge pointing to another node).

OK, for the "graph" data structure, understanding the above is more than enough.

You may then ask: the graph model above is only an "unweighted directed graph"; aren't there also weighted graphs, undirected graphs, and so on...

**In fact, these more complex models are all derived from this simplest graph**.

**How do we implement a weighted directed graph**? Very simple:

With an adjacency list, if we store not only all the neighbor nodes of a node `x` but also the weight from `x` to each neighbor, haven't we implemented a weighted directed graph?

With an adjacency matrix, if `matrix[x][y]` is no longer a boolean but an int, where 0 means no connection and other values represent weights, hasn't it become a weighted directed graph?

Expressed in code, it looks roughly like this:

<!-- muliti_language -->
```java
// adjacency list
// graph[x] stores all neighbor nodes of x and the corresponding weights
List<int[]>[] graph;

// adjacency matrix
// matrix[x][y] records the weight of the edge from x to y, 0 means not adjacent
int[][] matrix;
```

**How do we implement an undirected graph**? Also simple: isn't "undirected" equivalent to "bidirectional"?

![](https://labuladong.online/algo/images/graph/3.jpeg)

To connect nodes `x` and `y` in an undirected graph, just set both `matrix[x][y]` and `matrix[y][x]` to `true`. The adjacency list works similarly: add `y` to the neighbor list of `x`, and also add `x` to the neighbor list of `y`.

Put the techniques above together and you get an undirected weighted graph...

OK, that's it for the basic introduction to graphs. Now, no matter what messy kind of graph comes along, you should know what to do.

Next, let's look at the problem that no data structure can escape: traversal.

### Graph Traversal

**As [The Framework Thinking for Learning Data Structures and Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/) said, all data structures were invented for nothing more than traversal and access, so "traversal" is the foundation of all data structures**.

How do we traverse a graph? Same answer: refer to the N-ary tree. The DFS traversal framework for an N-ary tree is as follows:

<!-- muliti_language -->
```java
/* N-ary tree traversal framework */
void traverse(TreeNode root) {
    if (root == null) return;
    // preorder position
    for (TreeNode child : root.children) {
        traverse(child);
    }
    // postorder position
}
```

The biggest difference between a graph and an N-ary tree is that a graph may contain cycles. If you start traversing from some node in a graph, you may go around in a circle and come back to that node. This never happens in a tree: starting from any node, you always end up at a leaf node and can never return to the node itself.

So if the graph contains cycles, the traversal framework needs the help of a `visited` array:

<!-- muliti_language -->
```java
// record the nodes that have been traversed
boolean[] visited;
// record the path from the start to the current node
boolean[] onPath;

/* graph traversal framework */
void traverse(Graph graph, int s) {
    if (visited[s]) return;
    // passing through node s, mark it as traversed
    visited[s] = true;
    // make a choice: mark node s as on the path
    onPath[s] = true;
    for (int neighbor : graph.neighbors(s)) {
        traverse(graph, neighbor);
    }
    // undo the choice: node s leaves the path
    onPath[s] = false;
}
```

Note the difference between the `visited` array and the `onPath` array. Since a binary tree is a special kind of graph, let's use the traversal of a binary tree to understand the difference between the two:

![](https://labuladong.online/algo/images/iter-binary-tree/1.gif)

**The GIF above shows the process of recursively traversing a binary tree. Nodes marked true in `visited` are shown in gray, and nodes marked true in `onPath` are shown in green**. In terms of the game Snake, `visited` records the cells the snake has passed through, while `onPath` records only the body of the snake. During graph traversal, `onPath` is used to determine whether a cycle is formed, just like the snake biting itself (forming a cycle). Now you can see the difference between the two, right?

If you are asked to deal with path-related problems, this `onPath` variable will definitely be used. For example, it is used in [Topological Sort](https://labuladong.online/algo/data-structure/topological-sort/).

Also, you may have noticed that the operations on the `onPath` array look a lot like "making a choice" and "undoing a choice" in the earlier article [Backtracking Algorithm Framework](https://labuladong.online/algo/essential-technique/backtrack-framework/). The difference is the position: in backtracking, "making a choice" and "undoing a choice" are inside the for loop, while the operations on the `onPath` array are outside the for loop.

Why is there this difference? This is the difference between backtracking and DFS explained in the earlier article [Binary Tree Algorithms (Core Principles)](https://labuladong.online/algo/essential-technique/binary-tree-summary/): backtracking focuses not on nodes but on branches. If you don't remember it, I strongly suggest rereading that article.

For backtracking, we need to make and undo choices on the "branches":

![](https://labuladong.online/algo/images/backtracking/5.jpg)

The difference between them can be reflected in code like this:

<!-- muliti_language -->
```java
// DFS algorithm, focuses on nodes
void traverse(TreeNode root) {
    if (root == null) return;
    printf("enter node %s", root);
    for (TreeNode child : root.children) {
        traverse(child);
    }
    printf("leave node %s", root);
}

// backtracking algorithm, focuses on branches
void backtrack(TreeNode root) {
    if (root == null) return;
    for (TreeNode child : root.children) {
        // make a choice
        printf("from %s to %s", root, child);
        backtrack(child);
        // undo the choice
        printf("from %s to %s", child, root);
    }
}
```

If you run this code, you will find that the root node is missed:

<!-- muliti_language -->
```java
void traverse(TreeNode root) {
    if (root == null) return;
    for (TreeNode child : root.children) {
        printf("enter node %s", child);
        traverse(child);
        printf("leave node %s", child);
    }
}
```

So for the traversal of "graphs" here, we should use the DFS algorithm, that is, put the `onPath` operations outside the for loop. Otherwise we would miss recording the traversal of the starting point.

Having said so much about the `onPath` array, let me say something about the `visited` array. Its purpose is obvious: since a graph may contain cycles, the `visited` array prevents the recursion from traversing the same node repeatedly and falling into an infinite loop.

Of course, if the problem tells you that the graph contains no cycles, you can omit the `visited` array altogether, and it is basically the traversal of an N-ary tree.

### Practice Problem

Now let's look at LeetCode problem 797 "All Paths From Source to Target". The function signature is as follows:

```java
List<List<Integer>> allPathsSourceTarget(int[][] graph);
```

The input is a **directed acyclic graph** containing `n` nodes labeled `0, 1, 2,..., n - 1`. Compute all paths from node `0` to node `n - 1`.

The input `graph` is actually a graph represented as an "adjacency list", where `graph[i]` stores all the neighbor nodes of node `i`.

For example, the input `graph = [[1,2],[3],[3],[]]` represents the following graph:

![](https://labuladong.online/algo/images/graph/1.jpg)

The algorithm should return `[[0,1,3],[0,2,3]]`, i.e. all paths from `0` to `3`.

**The solution is simple: traverse the graph starting from `0`, record the path along the way, and save the path when you reach the end**.

Since the input graph is acyclic, we don't need the help of the `visited` array and can directly apply the graph traversal framework:

<!-- muliti_language -->
```java
class Solution {
    // record all paths
    List<List<Integer>> res = new LinkedList<>();
        
    public List<List<Integer>> allPathsSourceTarget(int[][] graph) {
        // maintain the path traversed during recursion
        LinkedList<Integer> path = new LinkedList<>();
        traverse(graph, 0, path);
        return res;
    }

    /* graph traversal framework */
    void traverse(int[][] graph, int s, LinkedList<Integer> path) {
        // add node s to the path
        path.addLast(s);

        int n = graph.length;
        if (s == n - 1) {
            // reached the destination
            res.add(new LinkedList<>(path));
            // you can return directly here, but you must call removeLast to maintain path correctly
            // path.removeLast();
            // return;
            // not returning is also fine, because the graph has no cycles, so there will be no infinite recursion
        }

        // recurse into each adjacent node
        for (int v : graph[s]) {
            traverse(graph, v, path);
        }
        
        // remove node s from the path
        path.removeLast();
    }
}
```

<visual slug='all-paths-from-source-to-target'/>

And the problem is solved. Pay attention to a Java language feature: Java passes object references as function arguments, so when adding `path` to `res` you need to copy it into a new list; otherwise the lists in the final `res` will all be empty.

Finally, a summary: graphs are mainly stored as adjacency lists and adjacency matrices. No matter how fancy a graph is, it can be stored in these two ways.

In written exams, the most commonly tested algorithm is graph traversal, whose framework is very similar to that of N-ary tree traversal.

Of course, graphs have many other interesting algorithms, such as [bipartite graph detection](https://labuladong.online/algo/data-structure/bipartite-graph/), [cycle detection and topological sort](https://labuladong.online/algo/data-structure/topological-sort/) (a compiler's circular reference detection is a similar algorithm), [minimum spanning tree](https://labuladong.online/algo/data-structure/kruskal/), [Dijkstra's shortest path algorithm](https://labuladong.online/algo/data-structure/dijkstra/), and so on. Interested readers can take a look. That's all for this article.



<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Dijkstra Algorithm Template and Applications](https://labuladong.online/algo/data-structure/dijkstra/)
 - [Prim's Minimum Spanning Tree Algorithm](https://labuladong.online/algo/data-structure/prim/)
 - [[Practice] Solve Problems with the Postorder Position II](https://labuladong.online/algo/problem-set/binary-tree-post-order-ii/)
 - [[Practice] Solve Problems with the Postorder Position III](https://labuladong.online/algo/problem-set/binary-tree-post-order-iii/)
 - [[Practice] Solve Problems with Level-Order Traversal II](https://labuladong.online/algo/problem-set/binary-tree-level-ii/)
 - [Solve All Island Problems in One Article](https://labuladong.online/algo/frequency-interview/island-dfs-summary/)
 - [Binary Tree Algorithms (Core Principles)](https://labuladong.online/algo/essential-technique/binary-tree-summary/)
 - [Bipartite Graph Detection Algorithm](https://labuladong.online/algo/data-structure/bipartite-graph/)
 - [Binary Tree Basics and Common Types](https://labuladong.online/algo/data-structure-basic/binary-tree-basic/)
 - [Searching for Him in the Crowd: The Celebrity Problem](../interview-questions/find-the-celebrity.md)
 - [Solve Five Algorithm Problems with the Trie Template](https://labuladong.online/algo/data-structure-basic/trie-map-basic/)
 - [Dynamic Array Code Implementation](https://labuladong.online/algo/data-structure-basic/array-implement/)
 - [Backtracking Algorithm Framework](https://labuladong.online/algo/essential-technique/backtrack-framework/)
 - [Union-Find Algorithm](https://labuladong.online/algo/data-structure/union-find/)
 - [My Takeaways from Problem Solving: The Essence of Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/)
 - [Cycle Detection and Topological Sort Algorithms](https://labuladong.online/algo/data-structure/topological-sort/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN |
| :----: | :----: |
| [1245. Tree Diameter](https://leetcode.com/problems/tree-diameter/?show=1)🔒 | [1245. Tree Diameter](https://leetcode.cn/problems/tree-diameter/?show=1)🔒 |
| [133. Clone Graph](https://leetcode.com/problems/clone-graph/?show=1) | [133. Clone Graph](https://leetcode.cn/problems/clone-graph/?show=1) |
| [1443. Minimum Time to Collect All Apples in a Tree](https://leetcode.com/problems/minimum-time-to-collect-all-apples-in-a-tree/?show=1) | [1443. Minimum Time to Collect All Apples in a Tree](https://leetcode.cn/problems/minimum-time-to-collect-all-apples-in-a-tree/?show=1) |
| [200. Number of Islands](https://leetcode.com/problems/number-of-islands/?show=1) | [200. Number of Islands](https://leetcode.cn/problems/number-of-islands/?show=1) |
| [2049. Count Nodes With the Highest Score](https://leetcode.com/problems/count-nodes-with-the-highest-score/?show=1) | [2049. Count Nodes With the Highest Score](https://leetcode.cn/problems/count-nodes-with-the-highest-score/?show=1) |
| [310. Minimum Height Trees](https://leetcode.com/problems/minimum-height-trees/?show=1) | [310. Minimum Height Trees](https://leetcode.cn/problems/minimum-height-trees/?show=1) |
| [542. 01 Matrix](https://leetcode.com/problems/01-matrix/?show=1) | [542. 01 Matrix](https://leetcode.cn/problems/01-matrix/?show=1) |
| [582. Kill Process](https://leetcode.com/problems/kill-process/?show=1)🔒 | [582. Kill Process](https://leetcode.cn/problems/kill-process/?show=1)🔒 |
| [79. Word Search](https://leetcode.com/problems/word-search/?show=1) | [79. Word Search](https://leetcode.cn/problems/word-search/?show=1) |
| - | [Sword Offer II 110. All Paths](https://leetcode.cn/problems/bP4bmD/?show=1) |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**

***labuladong's Algorithm Notes* has been published. Follow the WeChat account for details, and reply "toolkit" (全家桶) there to download the companion PDF and the problem-solving toolkit**:

![](https://labuladong.online/algo/images/souyisou2.png)