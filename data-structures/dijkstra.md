# Dijkstra's Algorithm Template and Applications



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Graph Structure Basics and Generic Implementation](https://labuladong.online/algo/data-structure-basic/graph-basic/)
> - [DFS/BFS Traversal of Binary Trees](https://labuladong.online/algo/data-structure-basic/binary-tree-traverse-basic/)
> - [DFS/BFS Traversal of Graphs](https://labuladong.online/algo/data-structure-basic/graph-traverse-basic/)

> [!IMPORTANT]
> Dijkstra's algorithm computes single-source shortest paths in a graph. In essence, it is a specially modified BFS algorithm, with two modifications:
> 
> 1. It uses a [priority queue](https://labuladong.online/algo/data-structure-basic/binary-heap-implement/) for BFS instead of an ordinary queue.
> 
> 2. It adds a memo that records the shortest path weight sum from the start node to each reachable node.

Before learning Dijkstra's shortest path algorithm, you need to know [Graph Structure Basics and Generic Code Implementation](https://labuladong.online/algo/data-structure-basic/graph-basic/). In the explanation below, I will use the generic API of the graph structure `Graph`.

In addition, you must understand the basic principles of BFS traversal in [DFS/BFS Traversal of Binary Trees](https://labuladong.online/algo/data-structure-basic/binary-tree-traverse-basic/) and [DFS/BFS Traversal of Graphs](https://labuladong.online/algo/data-structure-basic/graph-traverse-basic/), because Dijkstra's algorithm is essentially a specially modified BFS algorithm.

When explaining the BFS traversal algorithm for binary trees and graphs, I gave three ways to write BFS. If you have forgotten them, you can go back and review.

The third way is relatively more complex, but it is the most flexible, because it creates a `State` class that lets each node maintain some extra information independently.

The code is as follows:

```java
// level-order traversal of an N-ary tree
// each node maintains its own State class, recording the depth and other information
class State {
    Node node;
    int depth;

    public State(Node node, int depth) {
        this.node = node;
        this.depth = depth;
    }
}

void levelOrderTraverse(Node root) {
    if (root == null) {
        return;
    }
    Queue<State> q = new LinkedList<>();
    // record the current level (the root node is level 1)
    q.offer(new State(root, 1));

    while (!q.isEmpty()) {
        State state = q.poll();
        Node cur = state.node;
        int depth = state.depth;
        // visit the cur node, and know which level it is on
        System.out.println("depth = " + depth + ", val = " + cur.val);

        for (Node child : cur.children) {
            q.offer(new State(child, depth + 1));
        }
    }
}


// BFS traversal of a graph, starting from node s and recording the weight sum of the path
// each node maintains its own State class, recording the weight sum of the path from s
class State {
    // current node ID
    int node;
    // weight sum of the path from the start node s to the current node
    int weight;

    public State(int node, int weight) {
        this.node = node;
        this.weight = weight;
    }
}


void bfs(Graph graph, int s) {
    boolean[] visited = new boolean[graph.size()];
    Queue<State> q = new LinkedList<>();

    q.offer(new State(s, 0));
    visited[s] = true;

    while (!q.isEmpty()) {
        State state = q.poll();
        int cur = state.node;
        int weight = state.weight;
        System.out.println("visit " + cur + " with path weight " + weight);
        for (Edge e : graph.neighbors(cur)) {
            if (!visited[e.to]) {
                q.offer(new State(e.to, weight + e.weight));
                visited[e.to] = true;
            }
        }
    }
}
```

This way of writing is a bit redundant for trees, but it is very useful for weighted graphs.

<visual slug="graph-node-bfs-traverse3" >

In this visualization panel, I created a weighted graph. You can click the line <code type="click">console.log</code> several times and watch the command line output. This way of writing lets you know the path sum from the start node to the current node while traversing the nodes:

</visual>

The Dijkstra's algorithm we are about to implement is an improvement on this algorithm. Each node needs to record the shortest path weight sum from the start node to itself. Combined with the [priority queue](https://labuladong.online/algo/data-structure-basic/binary-heap-implement/), a data structure that can sort dynamically, the shortest path can be computed efficiently.

Now let's look at the generic code implementation of Dijkstra's algorithm in detail.







## Dijkstra Function Signature

First, we can write a generic function signature for Dijkstra's algorithm:

```java
// given a graph and a start node start, compute the shortest distance from start to every other node
int[] dijkstra(int start, Graph graph);
```

The input is a graph `graph` and a start node `start`, and the return value is an array recording the shortest path weights, as in the following example:





```java
int[] distTo = dijkstra(3, graph);
```



The `distTo` array stores the minimum path sums from node `3`, as the start node, to the other nodes. For example, the shortest path weight sum from the start node `3` to node `6` is `distTo[6]`.

Since it is essentially BFS, the standard Dijkstra's algorithm starts traversing from the start node `start` and computes the shortest paths to all other reachable nodes.

Of course, if you only need the shortest path from the start node `start` to some end node `end`, a slight modification to the standard Dijkstra's algorithm can do this more efficiently. We'll talk about this later.

## The `State` Class

We also need a `State` class to help run the BFS algorithm. For clarity, we use the variable `id` to record the current node ID and the variable `distFromStart` to record the distance from the start node to the current node.

```java
class State {
    // id of the graph node
    int id;
    // distance from the start node to the current node
    int distFromStart;

    State(int id, int distFromStart) {
        this.id = id;
        this.distFromStart = distFromStart;
    }
}
```

## `distTo` Records the Shortest Paths

Dijkstra's algorithm on a weighted graph differs from ordinary BFS on an unweighted graph. In Dijkstra's algorithm, the path weight the first time you pass through a node is not necessarily the smallest, so we may pass through the same node several times, and `distFromStart` may be different each time. For example, in the figure below:

![](https://labuladong.online/algo/images/dijkstra/3.jpeg)

I pass through node `5` three times, with a different `distFromStart` value each time. If I take the time when `distFromStart` is smallest, isn't that the shortest path weight from the start node `start` to node `5`?

So we need a `distTo` array to record the shortest path weight sum from the start node `start` to each node, serving as a memo.

When we reach the same node again, we can compare the current `distFromStart` with the value in `distTo`. If the current one is smaller, we update `distTo`; otherwise, there is no need to keep traversing from there.

## Code Implementation

The pseudo-code logic of Dijkstra is as follows:

```java
// given a graph and a start node start, compute the shortest distance from start to every other node
int[] dijkstra(int start, Graph graph) {
    // number of nodes in the graph
    int V = graph.size();
    // records the weights of the shortest paths, you can think of it as a dp table
    // definition: distTo[i] is the shortest path weight from node start to node i
    int[] distTo = new int[V];
    // we want the minimum, so initialize the dp table to positive infinity
    Arrays.fill(distTo, Integer.MAX_VALUE);
    // base case, the shortest distance from start to start is 0
    distTo[start] = 0;

    // priority queue, smaller distFromStart comes first
    Queue<State> pq = new PriorityQueue<>((a, b) -> {
        return a.distFromStart - b.distFromStart;
    });

    // start BFS from the start node start
    pq.offer(new State(start, 0));

    while (!pq.isEmpty()) {
        State curState = pq.poll();
        int curNodeID = curState.id;
        int curDistFromStart = curState.distFromStart;

        if (curDistFromStart > distTo[curNodeID]) {
            // there is already a shorter path to the curNode node
            continue;
        }
        // add the neighbors of curNode to the queue
        for (int nextNodeID : graph.neighbors(curNodeID)) {
            // check whether the distance to nextNode via curNode is shorter
            int distToNextNode = distTo[curNodeID] + graph.weight(curNodeID, nextNodeID);
            if (distTo[nextNodeID] > distToNextNode) {
                // update the dp table
                distTo[nextNodeID] = distToNextNode;
                // put this node and its distance into the queue
                pq.offer(new State(nextNodeID, distToNextNode));
            }
        }
    }
    return distTo;
}
```

Compared with the ordinary BFS algorithm, you may have the following questions:

**1. There is no `visited` set to record visited nodes, so a node can be visited several times and added to the queue several times. Won't that keep the queue from ever being empty and cause an infinite loop**?

**2. Why use the priority queue `PriorityQueue` instead of an ordinary queue implemented with `LinkedList`? Why sort by the value of `distFromStart`**?

**3. If I only want the shortest path from the start node `start` to some end node `end`, can I modify the algorithm to improve its efficiency**?

Let's answer the first question first: why this algorithm doesn't loop forever even without a `visited` set.

For this kind of question, let me teach you a way to think about it:

The loop ends when the queue is empty, so you need to look at when elements are put into the queue (calls to the `offer` method), and then at when elements are taken out of the queue (calls to the `poll` method).

Each time the `while` loop runs, it takes out one element. But putting an element into the queue is heavily restricted, and the following condition must be satisfied:

```java
// check whether the distance to nextNode via curNode is shorter
if (distTo[nextNodeID] > distToNextNode) {
    // update the dp table
    distTo[nextNodeID] = distToNextNode;
    pq.offer(new State(nextNodeID, distToNextNode));
}
```

This is also why I say the `distTo` array can be understood as our familiar dp table, because the logic of this algorithm is to keep minimizing the elements in the `distTo` array:

If you can make the distance to `nextNodeID` shorter, then the value of `distTo[nextNodeID]` is updated and you are allowed into the queue. Otherwise, sorry, you can't enter the queue.

**Because the shortest distance (path weight) between two nodes is a definite value and cannot keep decreasing forever, the queue is bound to become empty. Once it is empty, what the `distTo` array records is the "shortest distance" from `start` to the other nodes**.

Now for the second question: why use `PriorityQueue` instead of an ordinary queue implemented with `LinkedList`?

If you insist on using an ordinary queue, that's actually fine. You can simply change `PriorityQueue` to `LinkedList` and still get the correct answer, but it will be much less efficient.

**Dijkstra's algorithm uses a priority queue mainly to optimize efficiency, with an idea similar to a greedy algorithm**.

Why do I call it a greedy idea? Take the following situation, where you want to compute the shortest path weight from the start node `start` to the end node `end`:





![](https://labuladong.online/algo/images/dijkstra/4.jpeg)



Suppose you have traversed only these few nodes in the graph so far. Which node would you traverse next? Any of these three paths could become part of the shortest path, **but which one do you think has more "potential" to become part of it**?

Judging from the current situation, the orange path is obviously more likely, so we want node `2` to be near the front of the queue, so that it is taken out first and traversed onward.

So we use `PriorityQueue` as the queue and let nodes with smaller `distFromStart` values come first. This is similar to the greedy idea we discussed in [Greedy Algorithm](https://labuladong.online/algo/essential-technique/greedy/), and it can greatly improve the efficiency of the algorithm.

You have probably heard of the Bellman-Ford algorithm. It is a more general shortest path algorithm, because it can handle graphs with negative weight edges. Its logic is very similar to Dijkstra's algorithm, and it uses an ordinary queue. I'll just mention it here and write about it in detail when I have time.

Now for the third question: if we only care about the shortest path from the start node `start` to some end node `end`, can we modify the code to make the algorithm more efficient?

Definitely. The standard Dijkstra's algorithm computes the shortest paths from `start` to all other nodes. If you only want the shortest path to `end`, that means less computation, so of course the efficiency can be improved.

The changes needed in the code are very small: just change the function signature and add an if check:

```java
// given a start node start and an end node end, compute the shortest distance from start to end
int dijkstra(int start, int end, List<Integer>[] graph) {

    // ...

    while (!pq.isEmpty()) {
        State curState = pq.poll();
        int curNodeID = curState.id;
        int curDistFromStart = curState.distFromStart;

        // just add a check here, no other code needs to change
        if (curNodeID == end) {
            return curDistFromStart;
        }

        if (curDistFromStart > distTo[curNodeID]) {
            continue;
        }

        // ...
    }

    // reaching here means end cannot be reached from start
    return Integer.MAX_VALUE;
}
```

Because the priority queue sorts automatically, the element taken out of the queue **each time** is the one with the smallest `distFromStart`. So the **first time** you take the end node `end` out of the queue, the corresponding `distFromStart` is the shortest distance from `start` to `end`.

This algorithm returns earlier than the previous implementation, so it is somewhat more efficient.

This is the visualization panel for Dijkstra's algorithm. You can click on the code in it to see how the algorithm runs:


<hr/>
<a href="https://labuladong.online/algo-visualize/tutorial/dijkstra-example/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌟 Code Visualization 🌟</strong>
</summary>
</details>
</a>
<hr/>

## Time Complexity Analysis

What is the time complexity of Dijkstra's algorithm? If you look it up online, you may be told it is $O(ElogV)$, where `E` is the number of edges in the graph and `V` is the number of nodes.

This is because ideally the priority queue holds at most `V` nodes, and the number of operations on the priority queue is proportional to `E`, so the overall time complexity is $O(ElogV)$.

But this is the ideal case. There are many versions of the code for Dijkstra's algorithm, and different programming languages or data structure APIs can change the time complexity somewhat.

For example, the Dijkstra's algorithm in this article uses Java's `PriorityQueue`. This container class is implemented with a binary heap underneath, but it provides no API for operating on elements in the queue by index, so there will be duplicate nodes in the queue, and there may be up to `E` nodes in it.

So the complexity of the Dijkstra's algorithm implemented in this article is not the ideal $O(ElogV)$ but $O(ElogE)$, which may be slightly larger, because the number of edges in a graph is generally greater than the number of nodes.

But for a logarithmic function, even if the argument is larger, the result isn't much larger, so this implementation is still very efficient in practice. The above is only a theoretical analysis of the time complexity, for your reference.

In the next section, [Dijkstra Exercises](https://labuladong.online/algo/problem-set/dijkstra/), we will use Dijkstra's algorithm to solve some concrete algorithm problems.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Kruskal's Minimum Spanning Tree Algorithm](https://labuladong.online/algo/data-structure/kruskal/)
 - [Prim's Minimum Spanning Tree Algorithm](https://labuladong.online/algo/data-structure/prim/)
 - [[Practice] Classic BFS Exercises II](https://labuladong.online/algo/problem-set/bfs-ii/)
 - [[Practice] Classic Dijkstra Exercises](https://labuladong.online/algo/problem-set/dijkstra/)
 - [Bipartite Graph Detection Algorithm](https://labuladong.online/algo/data-structure/bipartite-graph/)
 - [Recursive/Level-Order Traversal of Binary Trees](https://labuladong.online/algo/data-structure-basic/binary-tree-traverse-basic/)
 - [Core Principles of Binary Tree Algorithms](https://labuladong.online/algo/essential-technique/binary-tree-summary/)
 - [Graph Structure Basics and Generic Code Implementation](https://labuladong.online/algo/data-structure-basic/graph-basic/)
 - [DFS/BFS Traversal of Graphs](https://labuladong.online/algo/data-structure-basic/graph-traverse-basic/)
 - [The Framework Thinking for Learning Data Structures and Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/)
 - [How to Save Money on Travel: Weighted Shortest Path](https://labuladong.online/algo/dynamic-programming/cheap-travel/)
 - [Cycle Detection and Topological Sort Algorithms](https://labuladong.online/algo/data-structure/topological-sort/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [1514. Path with Maximum Probability](https://leetcode.com/problems/path-with-maximum-probability/?show=1) | [1514. Path with Maximum Probability](https://leetcode.cn/problems/path-with-maximum-probability/?show=1) | 🟠 |
| [1631. Path With Minimum Effort](https://leetcode.com/problems/path-with-minimum-effort/?show=1) | [1631. Path With Minimum Effort](https://leetcode.cn/problems/path-with-minimum-effort/?show=1) | 🟠 |
| [286. Walls and Gates](https://leetcode.com/problems/walls-and-gates/?show=1)🔒 | [286. Walls and Gates](https://leetcode.cn/problems/walls-and-gates/?show=1)🔒 | 🟠 |
| [310. Minimum Height Trees](https://leetcode.com/problems/minimum-height-trees/?show=1) | [310. Minimum Height Trees](https://leetcode.cn/problems/minimum-height-trees/?show=1) | 🟠 |
| [329. Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/?show=1) | [329. Longest Increasing Path in a Matrix](https://leetcode.cn/problems/longest-increasing-path-in-a-matrix/?show=1) | 🔴 |
| [505. The Maze II](https://leetcode.com/problems/the-maze-ii/?show=1)🔒 | [505. The Maze II](https://leetcode.cn/problems/the-maze-ii/?show=1)🔒 | 🟠 |
| [542. 01 Matrix](https://leetcode.com/problems/01-matrix/?show=1) | [542. 01 Matrix](https://leetcode.cn/problems/01-matrix/?show=1) | 🟠 |
| [743. Network Delay Time](https://leetcode.com/problems/network-delay-time/?show=1) | [743. Network Delay Time](https://leetcode.cn/problems/network-delay-time/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)