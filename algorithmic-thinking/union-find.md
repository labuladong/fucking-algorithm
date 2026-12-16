# Union-Find Algorithm



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [130. Surrounded Regions](https://leetcode.com/problems/surrounded-regions/) | [130. Surrounded Regions](https://leetcode.cn/problems/surrounded-regions/) | 🟠 |
| [323. Number of Connected Components in an Undirected Graph](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/)🔒 | [323. Number of Connected Components in an Undirected Graph](https://leetcode.cn/problems/number-of-connected-components-in-an-undirected-graph/)🔒 | 🟠 |
| [684. Redundant Connection](https://leetcode.com/problems/redundant-connection/) | [684. Redundant Connection](https://leetcode.cn/problems/redundant-connection/) | 🟠 |
| [990. Satisfiability of Equality Equations](https://leetcode.com/problems/satisfiability-of-equality-equations/) | [990. Satisfiability of Equality Equations](https://leetcode.cn/problems/satisfiability-of-equality-equations/) | 🟠 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [N-ary Tree Structure and Traversal Framework](https://labuladong.online/algo/data-structure-basic/n-ary-tree-traverse-basic/)
> - [Graph Structure Basics and Generic Implementation](https://labuladong.online/algo/data-structure-basic/graph-basic/)

Union-Find is an algorithm designed specifically for "dynamic connectivity". I have written about it twice before. Because it is tested frequently, and because it is also a prerequisite for minimum spanning tree algorithms, I combined those posts into this article and will try to explain the algorithm clearly in one go.

First, let's start with what dynamic connectivity in a graph is.

## 1. Dynamic connectivity

Simply put, dynamic connectivity can be abstracted as drawing lines between the nodes of a graph. For example, the graph below has 10 nodes in total, not connected to each other, labeled 0~9:

![](https://labuladong.online/algo/images/unionfind/1.jpg)

Our Union-Find algorithm mainly needs to implement these APIs:

```java
class UF {
    // connect p and q
    public void union(int p, int q);
    // determine whether p and q are connected
    public boolean connected(int p, int q);
    // return how many connected components there are in the graph
    public int count();
}
```

"Connected" here is an equivalence relation, which means it has the following three properties:

1. Reflexivity: node `p` is connected to `p`.

2. Symmetry: if node `p` is connected to `q`, then `q` is also connected to `p`.

3. Transitivity: if node `p` is connected to `q`, and `q` is connected to `r`, then `p` is also connected to `r`.

For example, in the graph above, any two **different** points from 0 to 9 are not connected, calling `connected` returns false for all of them, and there are 10 connected components.

If we now call `union(0, 1)`, then 0 and 1 become connected, and the number of connected components drops to 9.

If we then call `union(1, 2)`, then 0, 1 and 2 are all connected, calling `connected(0, 2)` also returns true, and the number of connected components becomes 8.

![](https://labuladong.online/algo/images/unionfind/2.jpg)

Determining this kind of "equivalence relation" is very practical. For example, compilers use it to determine different references to the same variable, and social networks use it to compute circles of friends.

By now you should have a rough idea of what dynamic connectivity is. The key to the Union-Find algorithm is the efficiency of the `union` and `connected` functions. So what model should we use to represent the connectivity of this graph? And what data structure should we use to implement the code?







## 2. Basic idea

Notice that I just mentioned the "model" and the concrete "data structure" separately. There's a reason for that: we use a forest (several trees) to represent the dynamic connectivity of the graph, and an array to actually implement this forest.

How do we use a forest to represent connectivity? We specify that each node of a tree has a pointer to its parent node, and if it is the root node, the pointer points to itself. Take the graph with 10 nodes from just now. At the beginning nothing is connected, so it looks like this:

![](https://labuladong.online/algo/images/unionfind/3.jpg)

```java
class UF {
    // record the number of connected components
    private int count;
    // the parent of node x is parent[x]
    private int[] parent;

    // constructor, n is the total number of nodes in the graph
    public UF(int n) {
        // at the beginning nothing is connected
        this.count = n;
        // each parent pointer initially points to the node itself
        parent = new int[n];
        for (int i = 0; i < n; i++)
            parent[i] = i;
    }

    // other functions
}
```

**If two nodes are connected, attach the root node of (either) one of them to the root node of the other**:





![](https://labuladong.online/algo/images/unionfind/4.jpg)

```java
class UF {
    // to save space, the code given above is omitted...

    public void union(int p, int q) {
        int rootP = find(p);
        int rootQ = find(q);
        if (rootP == rootQ)
            return;
        // merge the two trees into one
        parent[rootP] = rootQ;
        // parent[rootQ] = rootP works too

        // the two components become one
        count--;
    }

    // return the root node of a node x
    private int find(int x) {
        // the root node satisfies parent[x] == x
        while (parent[x] != x)
            x = parent[x];
        return x;
    }

    // return the current number of connected components
    public int count() { 
        return count;
    }
}
```

**This way, if nodes `p` and `q` are connected, they must have the same root node**:





![](https://labuladong.online/algo/images/unionfind/5.jpg)

```java
class UF {
    // to save space, the code given above is omitted...

    public boolean connected(int p, int q) {
        int rootP = find(p);
        int rootQ = find(q);
        return rootP == rootQ;
    }
}
```

At this point, the Union-Find algorithm is basically complete. Amazing, isn't it? You can actually use an array like this to simulate a forest and solve this fairly complex problem so cleverly!

So what is the complexity of this algorithm? We find that the complexity of the main APIs `connected` and `union` comes entirely from the `find` function, so their complexity is the same as that of `find`.

The main job of `find` is to traverse upward from a node to the root of the tree, so its time complexity is the height of the tree. We may habitually assume that the height of a tree is `logN`, but that isn't necessarily so. A height of `logN` only holds for balanced binary trees. A general tree can be extremely unbalanced, so that the "tree" almost degenerates into a "linked list", and in the worst case its height can become `N`.

![](https://labuladong.online/algo/images/unionfind/6.jpg)

So with the solution above, the time complexity of `find`, `union` and `connected` is O(N). This complexity is far from ideal. Think about it: graph theory deals with problems of huge data size, like social networks, where `union` and `connected` are called very frequently, and linear time for each call is completely unacceptable.

**The key question is how to avoid unbalanced trees**. A small trick is all it takes.

## 3. Balance optimization

We need to know when imbalance can appear. The key is the `union` process:

```java
class UF {
    // to save space, the code given above is omitted...

    public void union(int p, int q) {
        int rootP = find(p);
        int rootQ = find(q);
        if (rootP == rootQ)
            return;
        // merge the two trees into one
        parent[rootP] = rootQ;
        // parent[rootQ] = rootP also works
        count--;
    }
}
```

From the start we have simply and crudely attached the tree containing `p` under the root node of the tree containing `q`, so a "top-heavy" imbalance can appear here, like the situation below:

![](https://labuladong.online/algo/images/unionfind/7.jpg)

Over time, the trees may grow very unbalanced. **What we really want is to attach the smaller tree under the larger tree, which avoids being top-heavy and keeps things more balanced**. The solution is to use an additional `size` array that records the number of nodes in each tree. Let's call it the "weight":

```java
class UF {
    private int count;
    private int[] parent;
    // add an array to record the "weight" of each tree
    private int[] size;

    public UF(int n) {
        this.count = n;
        parent = new int[n];
        // at first each tree has only one node
        // the weight should be initialized to 1
        size = new int[n];
        for (int i = 0; i < n; i++) {
            parent[i] = i;
            size[i] = 1;
        }
    }
    // other functions
}
```

For example, `size[3] = 5` means that the tree rooted at node `3` has `5` nodes in total. Now we can modify the `union` method:

```java
class UF {
    // to save space, the code given above is omitted...

    public void union(int p, int q) {
        int rootP = find(p);
        int rootQ = find(q);
        if (rootP == rootQ)
            return;
        
        // attach the smaller tree under the larger tree for better balance
        if (size[rootP] > size[rootQ]) {
            parent[rootQ] = rootP;
            size[rootP] += size[rootQ];
        } else {
            parent[rootP] = rootQ;
            size[rootQ] += size[rootP];
        }
        count--;
    }
}
```

This way, by comparing the weights of the trees, we can keep their growth relatively balanced, with the height roughly on the order of `logN`, which greatly improves execution efficiency.

Now the time complexity of `find`, `union` and `connected` all drops to O(logN). Even with a data size in the hundreds of millions, very little time is needed.

## 4. Path compression

The code for this optimization is simple, but the principle is very clever.

**In fact, we don't care what the structure of each tree looks like. We only care about the root node**.

Whatever the tree looks like, the root node of every node in the tree is the same. So can we compress the height of each tree further, so that it always stays constant?

![](https://labuladong.online/algo/images/unionfind/8.jpg)

Then the parent of each node is the root node of the whole tree, and `find` can find the root node of any node in O(1) time. Correspondingly, the complexity of `connected` and `union` also drops to O(1).

To do this, we mainly need to modify the logic of the `find` function. It's very simple, but you may come across two different ways of writing it.

The first adds one line of code to `find`:

```java
class UF {
    // to save space, the code given above is omitted...

    private int find(int x) {
        while (parent[x] != x) {
            // this line performs path compression
            parent[x] = parent[parent[x]];
            x = parent[x];
        }
        return x;
    }
}
```

This operation is a bit baffling, but a GIF makes its effect clear (for clarity, this tree is rather extreme):

![](https://labuladong.online/algo/images/unionfind/9.gif)

In words, each iteration of the while loop moves some of the child nodes upward, so every time `find` is called to traverse toward the root, it shortens the tree along the way.

The second way of writing path compression is this:

```java
class UF {
    // to save space, the code given above is omitted...
    
    // the find method with the second kind of path compression
    public int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]);
        }
        return parent[x];
    }
}
```

I once thought that this recursive version did the same thing as the first, iterative version, but I was careless. A reader pointed out that this version compresses paths more efficiently than the previous one.

This recursive process is a little hard to understand, so you can draw it out by hand. I translated what this function does into iterative form, to help you understand how it performs path compression:

```java
// this iterative code helps you understand what the recursive code does
public int find(int x) {
    // first find the root node
    int root = x;
    while (parent[root] != root) {
        root = parent[root];
    }
    // then attach all the nodes between x and the root node directly under the root node
    int old_parent = parent[x];
    while (x != root) {
        parent[x] = root;
        x = old_parent;
        old_parent = parent[old_parent];
    }
    return root;
}
```

The effect of this path compression is as follows:

![](https://labuladong.online/algo/images/unionfind/10.jpeg)

Compared with the first kind of path compression, this one obviously compresses more thoroughly. It flattens a whole branch directly, with no surprises at all. Even if a fairly tall tree appears in some extreme cases, a single path compression greatly reduces its height. From the perspective of [amortized analysis](https://labuladong.online/algo/essential-technique/complexity-analysis/), the average time complexity of all operations is still O(1), so in terms of efficiency, I recommend this path compression algorithm.

**In addition, if you use the path compression technique, the balance optimization with the `size` array is no longer necessary**. So the Union Find algorithm you usually see should be implemented as follows:

```java
class UF {
    // number of connected components
    private int count;
    // store the parent node of each node
    private int[] parent;

    // n is the number of nodes in the graph
    public UF(int n) {
        this.count = n;
        parent = new int[n];
        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }
    }
    
    // connect node p and node q
    public void union(int p, int q) {
        int rootP = find(p);
        int rootQ = find(q);
        
        if (rootP == rootQ)
            return;
        
        parent[rootQ] = rootP;
        // merge two connected components into one
        count--;
    }

    // determine whether node p and node q are connected
    public boolean connected(int p, int q) {
        int rootP = find(p);
        int rootQ = find(q);
        return rootP == rootQ;
    }

    public int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]);
        }
        return parent[x];
    }

    // return the number of connected components in the graph
    public int count() {
        return count;
    }
}
```

The complexity of the Union-Find algorithm can be analyzed like this: the constructor needs O(N) time and space to initialize the data structure; connecting two nodes with `union`, checking the connectivity of two nodes with `connected`, and counting the connected components with `count` all take O(1) time.

By now, I believe you have mastered the core logic of the Union-Find algorithm. Let's summarize how we optimized it:

1. Use the `parent` array to record the parent of each node, equivalent to a pointer to the parent node, so the `parent` array actually stores a forest (several N-ary trees).

2. Use the `size` array to record the weight of each tree, so that the trees remain balanced after `union`. This guarantees O(logN) time complexity for each API, instead of degenerating into a linked list and hurting efficiency.

3. Perform path compression in the `find` function, so that the height of any tree stays constant and the time complexity of each API is O(1). After using path compression, you can skip the balance optimization with the `size` array.

> [!TIP]
> Most written tests allow you to code in your own IDE, so you can write this `UF` class in advance in the language you're familiar with, and use it directly when a test calls for it. It's a bit long, so there's no need to write it from scratch on the spot.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Kruskal's Minimum Spanning Tree Algorithm](https://labuladong.online/algo/data-structure/kruskal/)
 - [Prim's Minimum Spanning Tree Algorithm](https://labuladong.online/algo/data-structure/prim/)
 - [Union Find Principles](https://labuladong.online/algo/data-structure-basic/union-find-basic/)
 - [[Practice] Classic BFS Exercises II](https://labuladong.online/algo/problem-set/bfs-ii/)
 - [[Practice] Classic Union-Find Exercises](https://labuladong.online/algo/problem-set/union-find/)
 - [[Practice] Solve Problems with Level-Order Traversal II](https://labuladong.online/algo/problem-set/binary-tree-level-ii/)
 - [Solve All Island Problems in One Article](https://labuladong.online/algo/frequency-interview/island-dfs-summary/)
 - [Binary Tree Basics and Common Types](https://labuladong.online/algo/data-structure-basic/binary-tree-basic/)
 - [The Framework Thinking for Learning Data Structures and Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [1361. Validate Binary Tree Nodes](https://leetcode.com/problems/validate-binary-tree-nodes/?show=1) | [1361. Validate Binary Tree Nodes](https://leetcode.cn/problems/validate-binary-tree-nodes/?show=1) | 🟠 |
| [200. Number of Islands](https://leetcode.com/problems/number-of-islands/?show=1) | [200. Number of Islands](https://leetcode.cn/problems/number-of-islands/?show=1) | 🟠 |
| [261. Graph Valid Tree](https://leetcode.com/problems/graph-valid-tree/?show=1)🔒 | [261. Graph Valid Tree](https://leetcode.cn/problems/graph-valid-tree/?show=1)🔒 | 🟠 |
| [310. Minimum Height Trees](https://leetcode.com/problems/minimum-height-trees/?show=1) | [310. Minimum Height Trees](https://leetcode.cn/problems/minimum-height-trees/?show=1) | 🟠 |
| [368. Largest Divisible Subset](https://leetcode.com/problems/largest-divisible-subset/?show=1) | [368. Largest Divisible Subset](https://leetcode.cn/problems/largest-divisible-subset/?show=1) | 🟠 |
| [547. Number of Provinces](https://leetcode.com/problems/number-of-provinces/?show=1) | [547. Number of Provinces](https://leetcode.cn/problems/number-of-provinces/?show=1) | 🟠 |
| [582. Kill Process](https://leetcode.com/problems/kill-process/?show=1)🔒 | [582. Kill Process](https://leetcode.cn/problems/kill-process/?show=1)🔒 | 🟠 |
| [737. Sentence Similarity II](https://leetcode.com/problems/sentence-similarity-ii/?show=1)🔒 | [737. Sentence Similarity II](https://leetcode.cn/problems/sentence-similarity-ii/?show=1)🔒 | 🟠 |
| [765. Couples Holding Hands](https://leetcode.com/problems/couples-holding-hands/?show=1) | [765. Couples Holding Hands](https://leetcode.cn/problems/couples-holding-hands/?show=1) | 🔴 |
| [924. Minimize Malware Spread](https://leetcode.com/problems/minimize-malware-spread/?show=1) | [924. Minimize Malware Spread](https://leetcode.cn/problems/minimize-malware-spread/?show=1) | 🔴 |
| [947. Most Stones Removed with Same Row or Column](https://leetcode.com/problems/most-stones-removed-with-same-row-or-column/?show=1) | [947. Most Stones Removed with Same Row or Column](https://leetcode.cn/problems/most-stones-removed-with-same-row-or-column/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)