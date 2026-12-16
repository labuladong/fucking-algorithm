# Cycle Detection and Topological Sort Algorithms



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [207. Course Schedule](https://leetcode.com/problems/course-schedule/) | [207. Course Schedule](https://leetcode.cn/problems/course-schedule/) | 🟠 |
| [210. Course Schedule II](https://leetcode.com/problems/course-schedule-ii/) | [210. Course Schedule II](https://leetcode.cn/problems/course-schedule-ii/) | 🟠 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Graph Structure Basics and Generic Implementation](https://labuladong.online/algo/data-structure-basic/graph-basic/)
> - [DFS/BFS Traversal of Graphs](https://labuladong.online/algo/data-structure-basic/graph-traverse-basic/)

> [!IMPORTANT]
> Before doing a topological sort, first make sure the graph has no cycle.
> 
> The "reverse postorder traversal" order of a graph is the result of its topological sort.

The graph data structure has some rather special algorithms, such as bipartite graph detection, checking whether a graph has cycles, topological sort, the most classic minimum spanning tree and single-source shortest path problems, and harder ones like network flow.

For now though, if you are not doing competitive programming and don't have the time, there's no need to learn things like network flow. As for [minimum spanning trees](https://labuladong.online/algo/data-structure/prim/) and [shortest path problems](https://labuladong.online/algo/data-structure/dijkstra/), you won't meet them often when practicing problems, but they are classic algorithms, so you can learn them if you have energy to spare. Things like [bipartite graph detection](https://labuladong.online/algo/data-structure/bipartite-graph/) and topological sort are essentially graph traversal. They are fairly basic algorithms and you should master them.

**So in this article, we'll use concrete algorithm problems to talk about two graph algorithms: cycle detection in directed graphs and topological sort**.

Both algorithms can be solved with either DFS or BFS. Relatively speaking, the BFS solution is a bit more concise in code, but the DFS solution helps you further understand the essence of recursively traversing data structures. So in this article I'll cover the DFS approach first, and then the BFS approach.

## Cycle Detection Algorithm (DFS Version)

Let's first look at LeetCode problem 207, "Course Schedule":





<Problem slug="course-schedule" />

```java
// The function signature is as follows
boolean canFinish(int numCourses, int[][] prerequisites);
```

The problem shouldn't be hard to understand. When is it impossible to finish all the courses? When there is a circular dependency.

This kind of scenario is actually very common in real life. For example, importing packages when we write code: you must design the code directory structure properly, otherwise circular dependencies will appear and the compiler will report an error. So the compiler actually uses a similar algorithm to decide whether your code can be compiled successfully.

**When you see a dependency problem, the first thing to think of is converting it into the "directed graph" data structure. As long as there is a cycle in the graph, there is a circular dependency**.

Specifically, we can first treat the courses as nodes in a "directed graph", numbered `0, 1, ..., numCourses-1`, and treat the dependencies between courses as directed edges between nodes.

For example, if you must finish course `1` before taking course `3`, then there is a directed edge from node `1` to `3`.

So we can generate a graph like this from the input array `prerequisites`:

![](https://labuladong.online/algo/images/topological-sort/1.jpeg)

**If we find a cycle in this directed graph, there is a circular dependency between the courses, and it's definitely impossible to finish them all. Conversely, if there is no cycle, all the courses can definitely be finished**.

OK, so to solve this problem, we first need to convert the input into a directed graph, and then determine whether the graph contains a cycle.

How do we convert it into a graph? My earlier article [Storing a Graph Structure](https://labuladong.online/algo/data-structure-basic/graph-basic/) covered the two ways to store a graph: adjacency matrix and adjacency list.

Here I'll use an adjacency list to store the graph. First, we can write a function to build the graph:

```java
List<Integer>[] buildGraph(int numCourses, int[][] prerequisites) {
    // there are numCourses nodes in the graph
    List<Integer>[] graph = new LinkedList[numCourses];
    for (int i = 0; i < numCourses; i++) {
        graph[i] = new LinkedList<>();
    }
    for (int[] edge : prerequisites) {
        int from = edge[1], to = edge[0];
        // add a directed edge from node from to node to
        // the edge direction means "is depended on by", i.e. course from must be finished before course to
        graph[from].add(to);
    }
    return graph;
}
```

The graph is built. Now how do we determine whether it contains a cycle?

Simple: this is just testing whether you know how to traverse all the paths in a graph. If I can traverse all the paths, isn't it easy to work out whether a path forms a cycle?

[DFS/BFS Traversal Basics of Graphs](https://labuladong.online/algo/data-structure-basic/graph-traverse-basic/) explains how to traverse all paths of a graph with DFS. If you have forgotten, please go back and review it, because we need it below.

Here I'll directly apply the DFS code template for traversing all paths, and use a `hasCycle` variable to record whether a cycle exists. **When we reach a node that is already in `onPath`, we have run into a cycle, so set `hasCycle = true`**.

Based on this idea, let's look at the first version of the code (it will exceed the time limit):

```java
class Solution {
    // record the nodes in the recursion stack
    boolean[] onPath;
    // record whether there is a cycle in the graph
    boolean hasCycle = false;

    public boolean canFinish(int numCourses, int[][] prerequisites) {
        List<Integer>[] graph = buildGraph(numCourses, prerequisites);
        
        onPath = new boolean[numCourses];
        
        for (int i = 0; i < numCourses; i++) {
            // traverse all nodes in the graph
            traverse(graph, i);
        }
        // as long as there is no circular dependency, all courses can be finished
        return !hasCycle;
    }

    // graph traversal function, traverses all paths
    void traverse(List<Integer>[] graph, int s) {
        if (hasCycle) {
            // if a cycle has been found, there is no need to keep traversing
            return;
        }

        if (onPath[s]) {
            // s is already on the recursion path, so there is a cycle
            hasCycle = true;
            return;
        }
        
        // preorder position
        onPath[s] = true;
        for (int t : graph[s]) {
            traverse(graph, t);
        }
        // postorder position
        onPath[s] = false;
    }

    List<Integer>[] buildGraph(int numCourses, int[][] prerequisites) {
        // see the code above
    }
}
```

Note that not all nodes in the graph are connected, so we need a for loop that calls the DFS algorithm once with every node as the starting point.

In fact, this solution is already correct, because it traverses all paths and can certainly determine whether there is a cycle. But it can't pass all the test cases; it will exceed the time limit. You can surely guess the reason: **there is redundant computation**.

Where is the redundant computation? Let me give an example and you'll understand.

Suppose you start from node `2` and traverse all reachable paths, and in the end find no cycle.

Suppose another node `5` has an edge pointing to `2`. When you start from `5` and traverse all reachable paths, you will surely reach `2` again. So, do you still need to continue traversing all the reachable paths of `2` at this point?

The answer is no, because if you didn't find a cycle the first time, you can't find one this time either. Do you see the redundant computation here? If you think there is a counterexample, you can draw it yourself; in fact, there is none.

So we just need the right remedy: if we find that a node has been traversed before, we can skip it and not traverse it again.

The optimized code is as follows:

```java
class Solution {
    // record the nodes in the current recursion stack
    boolean[] onPath;
    // record whether a node has been visited
    boolean[] visited;
    // record whether there is a cycle in the graph
    boolean hasCycle = false;

    public boolean canFinish(int numCourses, int[][] prerequisites) {
        List<Integer>[] graph = buildGraph(numCourses, prerequisites);
        
        onPath = new boolean[numCourses];
        visited = new boolean[numCourses];
        
        for (int i = 0; i < numCourses; i++) {
            // traverse all nodes in the graph
            traverse(graph, i);
        }
        // as long as there is no circular dependency, all courses can be finished
        return !hasCycle;
    }

    // graph traversal function, traverses all paths
    void traverse(List<Integer>[] graph, int s) {
        if (hasCycle) {
            // if a cycle has been found, there is no need to keep traversing
            return;
        }

        if (onPath[s]) {
            // s is already on the recursion path, so there is a cycle
            hasCycle = true;
            return;
        }
        
        if (visited[s]) {
            // no need to traverse nodes that have already been visited
            return;
        }

        // preorder position
        visited[s] = true;
        onPath[s] = true;
        for (int t : graph[s]) {
            traverse(graph, t);
        }
        // postorder position
        onPath[s] = false;
    }


    List<Integer>[] buildGraph(int numCourses, int[][] prerequisites) {
        // see the code above
    }
}
```

<visual slug='course-schedule'>

Nodes whose `visited` is true are green, and nodes whose `onPath` is true are orange.

You can open the visualization panel and click <code type="click">if (onPath[s])</code> multiple times to see how DFS traverses the graph.

</visual>



That solves the problem. The core is determining whether a directed graph contains a cycle.

But what if the interviewer keeps asking, and wants you not only to determine whether a cycle exists, but also to return exactly which nodes make up the cycle?

You might say: aren't the indexes that are true in `onPath` just the numbers of the nodes that form the cycle?

No. Suppose we start traversing from node `0`. The green nodes in the figure below are the recursion path, and their values in `onPath` are all true, but obviously only some of them form the cycle:

![](https://labuladong.online/algo/images/topological-sort/4.jpeg)

You can think about this problem yourself first. There are surely many ways; I'll only give one common solution.

> [!NOTE]
> The simplest and most direct solution is to use, on top of the `boolean[] onPath` array, a `Stack<Integer> path` stack that also saves the order of the nodes passed during the traversal.
> 
> For example, following the green traversal order in the figure above, the elements of `path` from the bottom of the stack to the top are `[0,4,5,9,8,7,6]`. At this point we meet node `5` again, so we know that the part `[5,9,8,7,6]` is the cycle.

Next, let's talk about another classic graph algorithm: topological sort.

## Topological Sort Algorithm (DFS Version)

Take a look at LeetCode problem 210, "Course Schedule II":

<Problem slug="course-schedule-ii" />

This problem is an advanced version of the previous one. Instead of only asking you to determine whether all courses can be finished, it goes further and asks you to return a valid order of taking them, ensuring that when you start each course, all of its prerequisites have been finished.

The function signature is as follows:

```java
int[] findOrder(int numCourses, int[][] prerequisites);
```

Let me first explain the term topological sorting. The definitions you find online are very mathematical, so I'll just use a picture from Baidu Baike to give you an intuitive feel:

![](https://labuladong.online/algo/images/topological-sort/top.jpg)

**Intuitively, it asks you to "flatten" a graph so that in the "flattened" graph, all the arrows point in the same direction**. For example, all the arrows in the figure above point to the right.

Clearly, if a directed graph contains a cycle, topological sorting is impossible, because you can't make all the arrows point in the same direction. Conversely, if a graph is a "directed acyclic graph", it can always be topologically sorted.

But what does our problem have to do with topological sorting?

**It's not hard to see: if we abstract courses as nodes and the dependencies between courses as directed edges, then the topological sort of this graph is the order in which to take the courses**.

First, we determine whether the course dependencies in the input form a cycle. If they do, topological sorting is impossible, so we can reuse the main function from the previous problem:

```java
public int[] findOrder(int numCourses, int[][] prerequisites) {
    if (!canFinish(numCourses, prerequisites)) {
        // it is impossible to finish all courses
        return new int[]{};
    }
    // ...
}
```

Now the key question: how do we do a topological sort? Do we have to show off some fancy technique again?

**It's actually very simple: reverse the result of the postorder traversal of the graph, and you get the topological sort**.

::: note Do we need to reverse?

Some readers mentioned that the topological sort algorithms they saw online are just the postorder traversal result, with no need to reverse it. Why is that?

You can indeed find such solutions. The reason is that they define edges differently from me when building the graph. In the graph I build, the arrow direction means "is depended on by". For example, node `1` pointing to `2` means node `1` is depended on by node `2`, i.e. you must finish `1` before doing `2`, because this better matches our intuition.

If you do the opposite and define a directed edge as "depends on", then all the edges in the graph are reversed, and you don't need to reverse the postorder traversal result. Specifically, just change `graph[from].add(to);` in my solution code to `graph[to].add(from);` and no reversal is needed.

:::

Let's go straight to the solution code. On top of the cycle detection code from the previous problem, it adds the logic for recording the postorder traversal result:

```java
class Solution {
    // record the postorder traversal result
    List<Integer> postorder = new ArrayList<>();
    // record whether there is a cycle
    boolean hasCycle = false;
    boolean[] visited, onPath;

    // main function
    public int[] findOrder(int numCourses, int[][] prerequisites) {
        List<Integer>[] graph = buildGraph(numCourses, prerequisites);
        visited = new boolean[numCourses];
        onPath = new boolean[numCourses];
        // traverse the graph
        for (int i = 0; i < numCourses; i++) {
            traverse(graph, i);
        }
        // a graph with a cycle cannot be topologically sorted
        if (hasCycle) {
            return new int[]{};
        }
        // the reverse postorder traversal result is the topological sort result
        Collections.reverse(postorder);
        int[] res = new int[numCourses];
        for (int i = 0; i < numCourses; i++) {
            res[i] = postorder.get(i);
        }
        return res;
    }

    // graph traversal function
    void traverse(List<Integer>[] graph, int s) {
        if (onPath[s]) {
            // found a cycle
            hasCycle = true;
        }
        if (visited[s] || hasCycle) {
            return;
        }
        // preorder position
        onPath[s] = true;
        visited[s] = true;
        for (int t : graph[s]) {
            traverse(graph, t);
        }
        // postorder position
        postorder.add(s);
        onPath[s] = false;
    }

    // function to build the graph
    List<Integer>[] buildGraph(int numCourses, int[][] prerequisites) {
        // see the code above
    }
}
```

<visual slug='course-schedule-ii'>

Nodes whose `visited` is true are green, and nodes whose `onPath` is true are orange.

You can open the visualization panel and click <code type="click">if (onPath[s])</code> multiple times to see how DFS traverses the graph.

</visual>



Although the code looks long, the logic should be clear. As long as there is no cycle in the graph, we call the `traverse` function to do a DFS traversal of the graph and record the postorder traversal result, and finally reverse it to get the final answer.

**So why is the reversed postorder traversal result the topological sort**?

I'll avoid mathematical proofs here too and explain it with an intuitive example. Let's take the binary tree. This is the binary tree traversal framework we have talked about many times:

```java
void traverse(TreeNode root) {
    // preorder position
    traverse(root.left)
    // inorder position
    traverse(root.right)
    // postorder position
}
```

When does the postorder traversal of a binary tree happen? The code at the postorder position runs only after the left and right subtrees have been traversed. In other words, the root node is put into the result list only after all the nodes of the left and right subtrees have been put in.

**This property of postorder traversal is important. Topological sort is based on postorder traversal because a task can only start after all the tasks it depends on are completed**.

If you think of a binary tree as a directed graph whose edges point from parent nodes to child nodes, it looks like this:

![](https://labuladong.online/algo/images/topological-sort/2.jpeg)

In the standard postorder traversal result, the root node appears last. Just reverse the traversal result and you get the topological sort:

![](https://labuladong.online/algo/images/topological-sort/3.jpeg)

I know some readers will ask: what is the relationship between the reversed postorder traversal result and the preorder traversal result?

For a binary tree, they may seem related, but in fact there is no relationship between them at all. Never assume that the reversed postorder traversal result is the same as the preorder traversal result.

The key difference between them was already covered in [Binary Tree Algorithms (Core Principles)](https://labuladong.online/algo/essential-technique/binary-tree-summary/): the code at the postorder position runs only after both the left and right subtrees have been traversed. Only it can express the "dependency" relationship; no other traversal order can.








## Cycle Detection Algorithm (BFS Version)

We just covered using DFS with the `onPath` array to determine whether a cycle exists, and using DFS with reverse postorder traversal to do a topological sort.

In fact, BFS can also implement both algorithms with the help of an `indegree` array that records the "indegree" of each node. Readers who are not familiar with BFS can read the earlier article [BFS Algorithm Framework](https://labuladong.online/algo/essential-technique/bfs-framework/).

"Outdegree" and "indegree" are concepts in a "directed graph", and they are very intuitive: if a node `x` has `a` edges pointing to other nodes and is pointed to by `b` edges, then the outdegree of node `x` is `a` and its indegree is `b`.

Let's start with the cycle detection algorithm and look directly at the BFS solution code:

```java
class Solution {
    public boolean canFinish(int numCourses, int[][] prerequisites) {
        // build the graph; directed edges represent the "is depended on by" relationship
        List<Integer>[] graph = buildGraph(numCourses, prerequisites);
        // build the indegree array
        int[] indegree = new int[numCourses];
        for (int[] edge : prerequisites) {
            int from = edge[1], to = edge[0];
            // increase the indegree of node to by one
            indegree[to]++;
        }

        // initialize the nodes in the queue according to indegree
        Queue<Integer> q = new LinkedList<>();
        for (int i = 0; i < numCourses; i++) {
            if (indegree[i] == 0) {
                // node i has no indegree, i.e. it depends on no other node
                // it can be a starting point of the topological sort, so add it to the queue
                q.offer(i);
            }
        }

        // record the number of visited nodes
        int count = 0;
        // start the BFS loop
        while (!q.isEmpty()) {
            // pop node cur and decrease the indegree of the nodes it points to by one
            int cur = q.poll();
            count++;
            for (int next : graph[cur]) {
                indegree[next]--;
                if (indegree[next] == 0) {
                    // if the indegree becomes 0, all the nodes that next depends on have been visited
                    q.offer(next);
                }
            }
        }

        // if all nodes have been visited, there is no cycle
        return count == numCourses;
    }

    // function to build the graph
    List<Integer>[] buildGraph(int n, int[][] edges) {
        // see above
    }
}
```

Let me first summarize the idea of this BFS algorithm:

1. Build the adjacency list. As before, the edge direction represents the "is depended on by" relationship.

2. Build an `indegree` array to record the indegree of each node, i.e. `indegree[i]` records the indegree of node `i`.

3. Initialize the BFS queue by first putting the nodes with indegree 0 into it.

**4. Start the BFS loop: keep popping nodes from the queue, decrease the indegree of their adjacent nodes, and add the nodes whose indegree becomes 0 to the queue**.

**5. If all nodes have been visited in the end (`count` equals the number of nodes), there is no cycle; otherwise, there is a cycle**.

A picture will make this easy to understand. For example, in the graph below, the number in each node is its indegree:

![](https://labuladong.online/algo/images/topological-sort/5.jpeg)

After the queue is initialized, the nodes with indegree 0 are added to the queue first:

![](https://labuladong.online/algo/images/topological-sort/6.jpeg)

Start the BFS loop: pop a node from the queue, decrease the indegree of its adjacent nodes, and add the nodes whose indegree newly becomes 0 to the queue:

![](https://labuladong.online/algo/images/topological-sort/7.jpeg)

Continue to pop a node from the queue and decrease the indegree of its adjacent nodes. This time no new node with indegree 0 appears:

![](https://labuladong.online/algo/images/topological-sort/8.jpeg)

Continue to pop a node from the queue, decrease the indegree of its adjacent nodes, and add the nodes whose indegree newly becomes 0 to the queue:

![](https://labuladong.online/algo/images/topological-sort/9.jpeg)

Keep popping nodes until the queue is empty:

![](https://labuladong.online/algo/images/topological-sort/10.jpeg)

At this point, all nodes have been visited once, which means there is no cycle in the graph.

Conversely, if some node is not visited when BFS runs with the above logic, there is a cycle.

For example, in the situation below, the queue initially contains only one node with indegree 0:

![](https://labuladong.online/algo/images/topological-sort/11.jpeg)

After popping this node and decreasing the indegree of its adjacent nodes, the queue is empty, but no new node with indegree 0 has been added to the queue, so the BFS algorithm terminates:

![](https://labuladong.online/algo/images/topological-sort/12.jpeg)

As you can see, if some nodes have not been visited, there is a cycle in the graph. Now if you go back to the BFS code, its logic should be easy to understand.







## Topological Sort Algorithm (BFS Version)

**If you understand the BFS version of the cycle detection algorithm, it's easy to get the BFS version of topological sort, because the order in which the nodes are visited is the topological sort result**.

For example, take the first example above. The value in each node of the figure below is the order in which it enters the queue:

![](https://labuladong.online/algo/images/topological-sort/13.jpeg)

Clearly, this order is a valid topological sort.

So we only need to slightly modify the BFS version of the cycle detection algorithm and record the order in which the nodes are visited to get the topological sort:

```java
class Solution {

    public int[] findOrder(int numCourses, int[][] prerequisites) {
        // build the graph, same as the cycle detection algorithm
        List<Integer>[] graph = buildGraph(numCourses, prerequisites);
        // compute the indegrees, same as the cycle detection algorithm
        int[] indegree = new int[numCourses];
        for (int[] edge : prerequisites) {
            int from = edge[1], to = edge[0];
            indegree[to]++;
        }

        // initialize the nodes in the queue according to indegree, same as the cycle detection algorithm
        Queue<Integer> q = new LinkedList<>();
        for (int i = 0; i < numCourses; i++) {
            if (indegree[i] == 0) {
                q.offer(i);
            }
        }

        // record the topological sort result
        int[] res = new int[numCourses];
        // record the order (index) of visited nodes
        int count = 0;
        // start the BFS algorithm
        while (!q.isEmpty()) {
            int cur = q.poll();
            // the order in which nodes are popped is the topological sort result
            res[count] = cur;
            count++;
            for (int next : graph[cur]) {
                indegree[next]--;
                if (indegree[next] == 0) {
                    q.offer(next);
                }
            }
        }

        if (count != numCourses) {
            // there is a cycle, so no topological sort exists
            return new int[]{};
        }
        
        return res;
    }

    // function to build the graph
    List<Integer>[] buildGraph(int n, int[][] edges) {
        // see above
    }
}
```

Normally, [graph traversal](https://labuladong.online/algo/data-structure-basic/graph-basic/) needs a `visited` array to avoid going back over the same path. Here, the BFS algorithm actually uses the `indegree` array to play the role of the `visited` array: only nodes with indegree 0 can enter the queue, which guarantees there will be no infinite loop.

OK, that covers the BFS implementations of cycle detection and topological sort. Let me leave you one more question to think about:

For the BFS cycle detection algorithm, if you were asked exactly which nodes form the cycle, how would you implement it?







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Kruskal's Minimum Spanning Tree Algorithm](https://labuladong.online/algo/data-structure/kruskal/)
 - [[Practice] Classic BFS Exercises I](https://labuladong.online/algo/problem-set/bfs/)
 - [Graph Structure Basics and Generic Code Implementation](https://labuladong.online/algo/data-structure-basic/graph-basic/)
 - [DFS/BFS Traversal of Graphs](https://labuladong.online/algo/data-structure-basic/graph-traverse-basic/)
 - [The Framework Thinking for Learning Data Structures and Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [310. Minimum Height Trees](https://leetcode.com/problems/minimum-height-trees/?show=1) | [310. Minimum Height Trees](https://leetcode.cn/problems/minimum-height-trees/?show=1) | 🟠 |
| - | [Sword Offer II 113. Course Order](https://leetcode.cn/problems/QA2IGt/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)