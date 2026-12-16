# BFS Algorithm Framework



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [752. Open the Lock](https://leetcode.com/problems/open-the-lock/) | [752. Open the Lock](https://leetcode.cn/problems/open-the-lock/) | 🟠 |
| [773. Sliding Puzzle](https://leetcode.com/problems/sliding-puzzle/) | [773. Sliding Puzzle](https://leetcode.cn/problems/sliding-puzzle/) | 🔴 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Recursive/Level-Order Traversal of Binary Trees](https://labuladong.online/algo/data-structure-basic/binary-tree-traverse-basic/)
> - [Recursive/Level-Order Traversal of N-ary Trees](https://labuladong.online/algo/data-structure-basic/n-ary-tree-traverse-basic/)
> - [DFS/BFS Traversal of Graphs](https://labuladong.online/algo/data-structure-basic/graph-traverse-basic/)

I have stressed many times that algorithms like DFS/backtracking/BFS essentially abstract a concrete problem into a tree structure and then traverse that tree for brute-force enumeration. So the code of these enumeration algorithms is essentially tree traversal code.

Let's sort out the cause and effect here:

The essence of DFS/backtracking is recursively traversing an enumeration tree (an N-ary tree), and the recursive traversal of an N-ary tree is in turn derived from the recursive traversal of a binary tree. That's why I say the essence of DFS/backtracking is the recursive traversal of a binary tree.

The essence of BFS is traversing a graph. As you will see below, the BFS framework is just the algorithm code for traversing graph nodes in [DFS/BFS Traversal of Graphs](https://labuladong.online/algo/data-structure-basic/graph-traverse-basic/).

And the graph traversal algorithm is really just the N-ary tree traversal algorithm plus a `visited` array to prevent infinite loops; the N-ary tree traversal algorithm is in turn derived from the binary tree traversal algorithm. That's why I say the essence of BFS is the level-order traversal of a binary tree.

Why is BFS often used to solve shortest path problems? I explained this in detail in [Recursive/Level-Order Traversal of Binary Trees](https://labuladong.online/algo/data-structure-basic/binary-tree-traverse-basic/), using the minimum depth of a binary tree as the example.

In fact, any so-called shortest path can be compared to the minimum depth of a binary tree (finding the leaf node closest to the root). Recursive traversal has to visit every node of the tree to find the target node, while level-order traversal can get it done without visiting all the nodes, so level-order traversal is a good fit for this kind of shortest path problem.

That should be clear enough, right?

So before reading this article, make sure you have studied the earlier [Recursive/Level-Order Traversal of Binary Trees](https://labuladong.online/algo/data-structure-basic/binary-tree-traverse-basic/), [Recursive/Level-Order Traversal of N-ary Trees](https://labuladong.online/algo/data-structure-basic/n-ary-tree-traverse-basic/) and [DFS/BFS Traversal of Graphs](https://labuladong.online/algo/data-structure-basic/graph-traverse-basic/). Once you have mastered the traversal algorithms of these basic data structures, the other algorithms will all be easy to understand.

**The focus of this article is to teach you how to abstract and transform concrete algorithm problems, and then apply the BFS framework to solve them**.

In real interviews and written tests, you are usually not asked to directly traverse a standard data structure like a tree/graph. Instead, you are given a concrete scenario, and you need to abstract it into a standard graph/tree structure, then use BFS to enumerate and get the answer.

For example, you are given a maze game and asked to compute the minimum number of steps to reach the exit. If the maze also contains portals that can instantly teleport you to another position, what is the minimum number of steps then?

Another example: given two words, you are asked to turn one into the other through certain replacements. Each time you can replace/delete/insert one character. What is the minimum number of operations?

Another example is the tile-matching game Lianliankan. The condition for eliminating two tiles is not only that their patterns are the same, but also that the shortest line connecting them has no more than two turns. When you play and click two coordinates, how does the game determine how many turns their shortest connecting line has?

Looking at these examples, don't they seem to have nothing at all to do with the tree/graph structures we learned earlier? But in fact, with just a little abstraction, they are simply tree/graph traversals, really too simple and boring.

Below I will use a few example problems to explain the BFS framework, so that you never find this kind of problem hard again.







## 1. Algorithm Framework

The BFS framework is really the code for BFS traversal of a graph given in [DFS/BFS Traversal of Graphs](https://labuladong.online/algo/data-structure-basic/graph-traverse-basic/), which comes in three versions.

For actual BFS problems, the first version is the simplest, but it is too limited and not commonly used; the second version is the most common, and basically all medium-difficulty BFS problems can be solved with it; the third version is slightly more complex but the most flexible, and may be needed in some harder BFS problems. In the [BFS exercise section](https://labuladong.online/algo/problem-set/bfs/) of the next chapter, there will be some harder problems that use the third version, and you can try them yourself then.

The example problems in this article are all of medium difficulty, so the solutions given here all follow the second version:

```java
// BFS traverse all nodes of the graph starting from s, and record the number of steps
// when the target node is reached, return the number of steps
int bfs(int s, int target) {
    boolean[] visited = new boolean[graph.size()];
    Queue<Integer> q = new LinkedList<>();
    q.offer(s);
    visited[s] = true;
    // record the number of steps from s to the current node
    int step = 0;
    while (!q.isEmpty()) {
        int sz = q.size();
        for (int i = 0; i < sz; i++) {
            int cur = q.poll();
            System.out.println("visit " + cur + " at step " + step);
            // check whether the destination is reached
            if (cur == target) {
                return step;
            }
            // add the neighbor nodes to the queue, spreading the search outward
            for (int to : neighborsOf(cur)) {
                if (!visited[to]) {
                    q.offer(to);
                    visited[to] = true;
                }
            }
        }
        step++;
    }
    // if we get here, the target node was not found in the graph
    return -1;
}
```

The code framework above is almost copied from [DFS/BFS Traversal of Graphs](https://labuladong.online/algo/data-structure-basic/graph-traverse-basic/), only with an added `target` parameter: when `target` is reached for the first time, the algorithm ends immediately and returns the number of steps taken.

Now let's use a few concrete example problems to see how to apply this framework.

## 2. 773. Sliding Puzzle

LeetCode problem 773 "Sliding Puzzle" is a problem that can be solved with the BFS framework. The requirements are as follows:

You are given a 2x3 sliding puzzle, represented by a 2x3 array `board`. The puzzle contains the six numbers 0~5, where **the number 0 represents the empty cell**. You can move the numbers, and when `board` becomes `[[1,2,3],[4,5,0]]`, you win the game.

Please write an algorithm to compute the minimum number of moves needed to win the game. If the game cannot be won, return -1.

For example, given the input 2D array `board = [[4,1,2],[5,0,3]]`, the algorithm should return 5:

![](https://labuladong.online/algo/images/sliding_puzzle/5.jpeg)

If the input is `board = [[1,2,3],[5,4,0]]`, the algorithm returns -1, because in this position there is no way to win the game.

I find this problem quite interesting. I played similar puzzle games as a kid, such as *Huarong Dao* (Klotski):

![](https://labuladong.online/algo/images/sliding_puzzle/2.jpeg)

You need to move these blocks and find a way to get Cao Cao from his initial position to the exit at the bottom.

*Huarong Dao* should be harder than this problem, because in this LeetCode problem all the blocks can be considered the same size, while in *Huarong Dao* the blocks have different sizes.

Back to this problem: how do we abstract it into a tree/graph structure so that we can solve it with the BFS framework?

Actually, the initial state of the board can be seen as the starting point:





```
[[2,4,1],
 [5,0,3]]
```



Our final target state is to turn the board into this:





```
[[1,2,3],
 [4,5,0]]
```



So this can be seen as the destination.

Now hasn't this become a graph problem? What the problem asks is really just the length of the shortest path from the starting point to the destination.

Who are the neighbors of the starting point? Swap the number 0 with the numbers above, below, left and right of it, and those are the four neighbors of the starting point (since the board in this problem is 2x3, the actual number of neighbors within the index bounds will be less than four):

![](https://labuladong.online/algo/images/sliding_puzzle/3.jpeg)

By analogy, these four neighbors each have their own four neighbors. Isn't that just a graph structure?

So I use BFS to traverse this graph from the starting point, and when I reach the destination for the first time, the number of steps taken is the answer.

The pseudocode is as follows:





```java
int bfs(int[][] board, int[][] target) {
    Queue<int[][]> q = new LinkedList<>();
    HashSet visited = new HashSet<>();

    // add the starting point to the queue
    q.offer(board);
    visited.add(board);

    int step = 0;
    while (!q.isEmpty()) {
        int sz = q.size();
        for (int i = 0; i < sz; i++) {
            int[][] cur = q.poll();
            // check whether the destination is reached
            if (cur == target) {
                return step;
            }
            // add the neighbors of the current node to the queue
            for (int[][] neighbor : getNeighbors(cur)) {
                if (!visited.contains(neighbor)) {
                    q.offer(neighbor);
                    visited.add(neighbor);
                }
            }
        }
        step++;
    }
    return -1;
}

List<int[][]> getNeighbors(int[][] board) {
    // swap the number 0 in board with the numbers above, below, left and right to get 4 neighbors
}
```



For this problem, the graph structure we abstracted also contains cycles, so we need a `visited` array to record the nodes already visited and avoid infinite loops caused by cycles.

For example, if I start from node `[[2,4,1],[5,0,3]]`, moving the number 0 to the right gives the new node `[[2,4,1],[5,3,0]]`, but the 0 in this new node can also move left, which goes back to `[[2,4,1],[5,0,3]]`. This is a cycle. So we also need a `visited` hash set to record the nodes already visited, to prevent infinite loops caused by cycles.

There is another issue. In this problem `board` is a 2D array, and as we explained in [Core Principles of Hash Tables/Hash Sets](https://labuladong.online/algo/data-structure-basic/hashmap-basic/), a mutable data structure like a 2D array cannot be added directly to a hash set.

So we need one more trick: find a way to convert the 2D array into an immutable type so that it can be stored in a hash set. The common solution is to serialize the 2D array into a string, which can then be stored directly in a hash set.

**The trickier part is this: a 2D array has the concept of "up, down, left, right". After it is compressed into a 1D string, how do we still swap the number 0 with the numbers above, below, left and right of it**?

For this problem, the input arrays are all of size 2 x 3, so we can simply write out the mapping by hand:

```java
// record the adjacent indexes of the one-dimensional string
int[][] neighbor = new int[][]{
    {1, 3},
    {0, 4, 2},
    {1, 5},
    {0, 4},
    {3, 1, 5},
    {4, 2}
};
```

**The meaning of this mapping is that, in the 1D string, the element at index `i` has the adjacent indexes `neighbor[i]` in the 2D array**:

![](https://labuladong.online/algo/images/sliding_puzzle/4.jpeg)

:::: details What if it is an `m x n` 2D array?

For an `m x n` 2D array, writing its 1D index mapping by hand is certainly not realistic, so we need to generate the mapping with code.

Looking at the figure above, you can see that if an element `e` of the 2D array has index `i` in the 1D array, then the left and right neighbors of `e` have indexes `i - 1` and `i + 1` in the 1D array, and the upper and lower neighbors of `e` have indexes `i - n` and `i + n` in the 1D array, where `n` is the number of columns of the 2D array.

So for an `m x n` 2D array, we can write a function to generate its `neighbor` index mapping:

```java
int[][] generateNeighborMapping(int m, int n) {
    int[][] neighbor = new int[m * n][];
    for (int i = 0; i < m * n; i++) {
        List<Integer> neighbors = new ArrayList<>();

        // if not the first column, there is a left neighbor
        if (i % n != 0) neighbors.add(i - 1);
        
        // if not the last column, there is a right neighbor
        if (i % n != n - 1) neighbors.add(i + 1);
        
        // if not the first row, there is an upper neighbor
        if (i - n >= 0) neighbors.add(i - n);
        
        // if not the last row, there is a lower neighbor
        if (i + n < m * n) neighbors.add(i + n);

        // Java language feature: convert the List type to an int[] array
        neighbor[i] = neighbors.stream().mapToInt(Integer::intValue).toArray();
    }
    return neighbor;
}
```

::::



This way, no matter where the number 0 is, we can use this index mapping to get its adjacent indexes and swap. Here is the complete code:

```java
class Solution {
    public int slidingPuzzle(int[][] board) {
        String target = "123450";
        // convert the 2x3 array to a string as the starting point of BFS
        String start = "";
        for (int i = 0; i < board.length; i++) {
            for (int j = 0; j < board[0].length; j++) {
                start = start + board[i][j];
            }
        }

        // ****** BFS framework starts ******
        Queue<String> q = new LinkedList<>();
        HashSet<String> visited = new HashSet<>();
        // start the BFS search from the starting point
        q.offer(start);
        visited.add(start);

        int step = 0;
        while (!q.isEmpty()) {
            int sz = q.size();
            for (int i = 0; i < sz; i++) {
                String cur = q.poll();
                // check whether the target state is reached
                if (target.equals(cur)) {
                    return step;
                }
                // swap the digit 0 with the adjacent digit
                for (String neighborBoard : getNeighbors(cur)) {
                    // prevent going back
                    if (!visited.contains(neighborBoard)) {
                        q.offer(neighborBoard);
                        visited.add(neighborBoard);
                    }
                }
            }
            step++;
        }
        // ****** BFS framework ends ******
        return -1;
    }

    private List<String> getNeighbors(String board) {
        // record the adjacent indexes of the one-dimensional string
        int[][] mapping = new int[][]{
                {1, 3},
                {0, 4, 2},
                {1, 5},
                {0, 4},
                {3, 1, 5},
                {4, 2}
        };

        int idx = board.indexOf('0');
        List<String> neighbors = new ArrayList<>();
        for (int adj : mapping[idx]) {
            String new_board = swap(board.toCharArray(), adj, idx);
            neighbors.add(new_board);
        }
        return neighbors;
    }

    private String swap(char[] chars, int i, int j) {
        char temp = chars[i];
        chars[i] = chars[j];
        chars[j] = temp;
        return new String(chars);
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/sliding-puzzle/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌈 Code Visualization 🌈</strong>
</summary>
</details>
</a>
<hr/>



This problem is solved. You will find that the BFS code itself is always a fixed pattern. The real difficulty of this problem lies in transforming it into a BFS enumeration model, and then converting the multidimensional array into a string in a reasonable way so that a hash set can record the visited nodes.

Now let's look at another real scenario problem.

## 3. Minimum Number of Turns to Open a Combination Lock

Let's look at LeetCode problem 752 "Open the Lock", which is quite interesting:

<Problem slug="open-the-lock" />

The function signature is as follows:

```java
int openLock(String[] deadends, String target)
```

The problem describes the kind of combination lock we often see in daily life. Without any constraints, the minimum number of turns is easy to calculate. For example, to get to `"1234"`, just turn the digits one by one, and the minimum number of turns is `1 + 2 + 3 + 4 = 10`.

But the difficulty here is that `deadends` must not appear while turning the lock, which makes it somewhat harder. If you run into `deadends`, how should you handle them so that the total number of turns is minimal?

Whatever you do, don't get bogged down in details and try to think through every specific case. Remember that the essence of algorithms is enumeration. We simply start from `"0000"` and brute-force enumerate all possible turns. Would we still worry about not finding the minimum number of turns?

**Step one: we ignore all the constraints, ignore `deadends` and `target`, and think about just one question: if you were asked to design an algorithm to enumerate all possible password combinations, how would you do it**?

Just start from `"0000"`. If you turn the lock only once, how many possibilities are there? There are 4 positions in total, and each position can be turned up or down, so you can enumerate `"1000", "9000", "0100", "0900"...`, 8 passwords in total.

Then, using these 8 passwords as the base, each of them can be turned once to derive 8 more passwords, and so on...

Can you picture the recursion tree in your mind? It should be an 8-ary tree, where each node has 8 child nodes, branching downward.

The pseudocode below describes this idea, using level-order traversal on an 8-ary tree:

```java
// turn s[j] up once
String plusOne(String s, int j) {
    char[] ch = s.toCharArray();
    if (ch[j] == '9')
        ch[j] = '0';
    else
        ch[j] += 1;
    return new String(ch);
}
// turn s[i] down once
String minusOne(String s, int j) {
    char[] ch = s.toCharArray();
    if (ch[j] == '0')
        ch[j] = '9';
    else
        ch[j] -= 1;
    return new String(ch);
}

// BFS framework, find the minimum number of turns
void BFS(String target) {
    Queue<String> q = new LinkedList<>();
    q.offer("0000");

    int step = 0;

    while (!q.isEmpty()) {
        int sz = q.size();
        // spread all nodes in the current queue outward
        for (int i = 0; i < sz; i++) {
            String cur = q.poll();
            // check whether the destination is reached
            if (cur.equals(target)) {
                return step;
            }

            // one password can derive 8 adjacent passwords
            for (String neighbor : getNeighbors(cur)) {
                q.offer(neighbor);
            }
        }
        // increment the step count here
        step++;
    }
}
// turn each digit of s up once or down once, 8 adjacent passwords
List<String> getNeighbors(String s) {
    List<String> neighbors = new ArrayList<>();
    for (int i = 0; i < 4; i++) {
        neighbors.add(plusOne(s, i));
        neighbors.add(minusOne(s, i));
    }
    return neighbors;
}
```

This code can already enumerate all possible password combinations, but there are still some issues to solve.

1. It goes backwards. We can turn from `"0000"` to `"1000"`, but when `"1000"` is taken out of the queue, it will also be turned to `"0000"`, which would cause an infinite loop.

This issue is easy to solve. It is really just a cycle, so we use a `visited` set to record the passwords already enumerated, and when we encounter them again, we just don't add them to the queue.

2. `deadends` is not handled. By rights, these "dead passwords" must not appear.

This issue is also easy to handle: use an extra `deadends` set to record these dead passwords, and whenever we encounter them, don't add them to the queue.

Or it can be even simpler: directly use the dead passwords in `deadends` as the initial elements of the `visited` set, which achieves the same goal.

Here is the complete code:

```java
class Solution {
    public int openLock(String[] deadends, String target) {
        // record the dead passwords that must be skipped
        Set<String> deads = new HashSet<>();
        for (String s : deadends) deads.add(s);
        if (deads.contains("0000")) return -1;

        // record the passwords already enumerated to avoid going backwards
        Set<String> visited = new HashSet<>();
        Queue<String> q = new LinkedList<>();
        // start the breadth-first search from the starting point
        int step = 0;
        q.offer("0000");
        visited.add("0000");
        
        while (!q.isEmpty()) {
            int sz = q.size();
            // spread all nodes in the current queue outward
            for (int i = 0; i < sz; i++) {
                String cur = q.poll();
                
                // check whether the destination is reached
                if (cur.equals(target))
                    return step;
                
                // add the valid adjacent nodes of a node to the queue
                for (String neighbor : getNeighbors(cur)) {
                    if (!visited.contains(neighbor) && !deads.contains(neighbor)) {
                        q.offer(neighbor);
                        visited.add(neighbor);
                    }
                }
            }
            // increment the step count here
            step++;
        }
        // if the target password is not found after enumerating everything, it cannot be found
        return -1;
    }

    // turn s[j] up once
    String plusOne(String s, int j) {
        char[] ch = s.toCharArray();
        if (ch[j] == '9')
            ch[j] = '0';
        else
            ch[j] += 1;
        return new String(ch);
    }

    // turn s[i] down once
    String minusOne(String s, int j) {
        char[] ch = s.toCharArray();
        if (ch[j] == '0')
            ch[j] = '9';
        else
            ch[j] -= 1;
        return new String(ch);
    }

    // turn each digit of s up once or down once, 8 adjacent passwords
    List<String> getNeighbors(String s) {
        List<String> neighbors = new ArrayList<>();
        for (int i = 0; i < 4; i++) {
            neighbors.add(plusOne(s, i));
            neighbors.add(minusOne(s, i));
        }
        return neighbors;
    }
}
```

## 4. Bidirectional BFS Optimization

Next I will introduce an optimization idea for BFS: **bidirectional BFS**, which can improve the efficiency of BFS search.

Just treat this technique as extended reading. In ordinary interviews and written tests, regular BFS is enough. If you hit a time limit, or the interviewer asks follow-up questions, you can consider whether the solution needs the bidirectional BFS optimization.

Bidirectional BFS is derived from the standard BFS algorithm:

**The traditional BFS framework spreads outward from the starting point and stops when it meets the destination; bidirectional BFS spreads from the starting point and the destination at the same time, and stops when the two sides intersect**.

Why does this improve efficiency?

Imagine two people, A and B. Traditional BFS is like A setting out to find B while B stays put; bidirectional BFS is like A and B setting out together and running toward each other. Of course A and B will meet faster in the second case.

![](https://labuladong.online/algo/images/bfs/1.jpeg)

![](https://labuladong.online/algo/images/bfs/2.jpeg)

For the tree structure in the figure, if the destination is at the very bottom, the traditional BFS strategy will search all the nodes of the whole tree before finally finding `target`; while bidirectional BFS only traverses half of the tree before an intersection appears, which means the shortest distance has been found.

Of course, if you analyze the complexity with Big O notation, both kinds of BFS may traverse all the nodes in the worst case, so their theoretical time complexity is $O(N)$ for both, but in actual runs bidirectional BFS is indeed faster.

::: info Limitations of bidirectional BFS

**You must know where the destination is in order to use the bidirectional BFS optimization**.

For BFS, we certainly know the starting point, but we may not know at the beginning what exactly the destination is.

For example, the combination lock problem and the sliding puzzle problem above both clearly give the destination, so both can be optimized with bidirectional BFS.

But take the minimum height of a binary tree that we discussed in [DFS/BFS Traversal of Binary Trees](https://labuladong.online/algo/data-structure-basic/binary-tree-traverse-basic/): the starting point is the root node, and the destination is the leaf node closest to the root. You don't know where exactly the destination is when the algorithm starts, so there is no way to optimize it with bidirectional BFS.

:::

Now let's take the combination lock problem as an example and see how to optimize the regular BFS algorithm into a bidirectional BFS algorithm. Let's go straight to the code:

```java
class Solution {
    public int openLock(String[] deadends, String target) {
        Set<String> deads = new HashSet<>();
        for (String s : deadends) deads.add(s);
        // base case
        if (deads.contains("0000")) return -1;
        if (target.equals("0000")) return 0;

        // use sets instead of queues, so we can quickly check whether an element exists
        Set<String> q1 = new HashSet<>();
        Set<String> q2 = new HashSet<>();
        Set<String> visited = new HashSet<>();
        
        int step = 0;
        q1.add("0000");
        visited.add("0000");
        q2.add(target);
        visited.add(target);

        while (!q1.isEmpty() && !q2.isEmpty()) {
            // increment the step count here
            step++;

            // a hash set cannot be modified while it is being traversed, so use newQ1 to store the neighbors
            Set<String> newQ1 = new HashSet<>();

            // get the neighbors of all nodes in q1
            for (String cur : q1) {
                // add the unvisited adjacent nodes of a node to the set
                for (String neighbor : getNeighbors(cur)) {
                    // check whether the destination is reached
                    if (q2.contains(neighbor)) {
                        return step;
                    }
                    if (!visited.contains(neighbor) && !deads.contains(neighbor)) {
                        newQ1.add(neighbor);
                        visited.add(neighbor);
                    }
                }
            }
            // newQ1 stores the neighbors of q1
            q1 = newQ1;
            // since each BFS round spreads q1, use the set with fewer elements as q1
            if (q1.size() > q2.size()) {
                Set<String> temp = q1;
                q1 = q2;
                q2 = temp;
            }
        }
        return -1;
    }

    // turn s[j] up once
    String plusOne(String s, int j) {
        char[] ch = s.toCharArray();
        if (ch[j] == '9')
            ch[j] = '0';
        else
            ch[j] += 1;
        return new String(ch);
    }

    // turn s[i] down once
    String minusOne(String s, int j) {
        char[] ch = s.toCharArray();
        if (ch[j] == '0')
            ch[j] = '9';
        else
            ch[j] -= 1;
        return new String(ch);
    }

    List<String> getNeighbors(String s) {
        List<String> neighbors = new ArrayList<>();
        for (int i = 0; i < 4; i++) {
            neighbors.add(plusOne(s, i));
            neighbors.add(minusOne(s, i));
        }
        return neighbors;
    }
}
```

Bidirectional BFS still follows the BFS framework, but there are a few differences in the details:

1. It no longer uses a queue to store elements, but uses a [hash set](https://labuladong.online/algo/data-structure-basic/hash-set/) instead, which makes it easy to quickly check whether two sets intersect.

2. The position of return step is adjusted. Because bidirectional BFS no longer simply checks whether the destination is reached, but checks whether the two sets intersect, the check must be done when the neighbors are computed.

3. There is one more optimization: always keep `q1` as the set with fewer elements, which can reduce the number of searches to some extent.

Because by the logic of BFS, the more elements in the queue (set), the more elements there will be in the new queue (set) after spreading to the neighbors. In bidirectional BFS, if we always choose the smaller set to spread, the space used will grow more slowly and the efficiency will be higher.

That said, **whether it is traditional BFS or bidirectional BFS, optimized or not, the time complexity is the same by the Big O standard**. We can only say that bidirectional BFS is an advanced technique that makes the algorithm run relatively faster, and it doesn't really matter whether you master it or not.

The most important thing is still to memorize the general BFS framework and be able to apply it fluently. Later there is a [BFS exercise section](https://labuladong.online/algo/problem-set/bfs/); please try to use the techniques from this article to solve the problems in it.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Prim's Minimum Spanning Tree Algorithm](https://labuladong.online/algo/data-structure/prim/)
 - [[Practice] Classic BFS Exercises I](https://labuladong.online/algo/problem-set/bfs/)
 - [[Practice] Classic BFS Exercises II](https://labuladong.online/algo/problem-set/bfs-ii/)
 - [[Practice] Classic Backtracking Exercises II](https://labuladong.online/algo/problem-set/backtrack-ii/)
 - [[Practice] Classic Union-Find Exercises](https://labuladong.online/algo/problem-set/union-find/)
 - [[Practice] Solve Problems with Level-Order Traversal I](https://labuladong.online/algo/problem-set/binary-tree-level-i/)
 - [[Practice] Solve Problems with Level-Order Traversal II](https://labuladong.online/algo/problem-set/binary-tree-level-ii/)
 - [Bipartite Graph Detection Algorithm](https://labuladong.online/algo/data-structure/bipartite-graph/)
 - [Binary Tree Basics and Common Types](https://labuladong.online/algo/data-structure-basic/binary-tree-basic/)
 - [Recursive/Level-Order Traversal of Binary Trees](https://labuladong.online/algo/data-structure-basic/binary-tree-traverse-basic/)
 - [Core Principles of Binary Tree Algorithms](https://labuladong.online/algo/essential-technique/binary-tree-summary/)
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
| [1091. Shortest Path in Binary Matrix](https://leetcode.com/problems/shortest-path-in-binary-matrix/?show=1) | [1091. Shortest Path in Binary Matrix](https://leetcode.cn/problems/shortest-path-in-binary-matrix/?show=1) | 🟠 |
| [111. Minimum Depth of Binary Tree](https://leetcode.com/problems/minimum-depth-of-binary-tree/?show=1) | [111. Minimum Depth of Binary Tree](https://leetcode.cn/problems/minimum-depth-of-binary-tree/?show=1) | 🟢 |
| [117. Populating Next Right Pointers in Each Node II](https://leetcode.com/problems/populating-next-right-pointers-in-each-node-ii/?show=1) | [117. Populating Next Right Pointers in Each Node II](https://leetcode.cn/problems/populating-next-right-pointers-in-each-node-ii/?show=1) | 🟠 |
| [127. Word Ladder](https://leetcode.com/problems/word-ladder/?show=1) | [127. Word Ladder](https://leetcode.cn/problems/word-ladder/?show=1) | 🔴 |
| [1926. Nearest Exit from Entrance in Maze](https://leetcode.com/problems/nearest-exit-from-entrance-in-maze/?show=1) | [1926. Nearest Exit from Entrance in Maze](https://leetcode.cn/problems/nearest-exit-from-entrance-in-maze/?show=1) | 🟠 |
| [2850. Minimum Moves to Spread Stones Over Grid](https://leetcode.com/problems/minimum-moves-to-spread-stones-over-grid/?show=1) | [2850. Minimum Moves to Spread Stones Over Grid](https://leetcode.cn/problems/minimum-moves-to-spread-stones-over-grid/?show=1) | 🟠 |
| [286. Walls and Gates](https://leetcode.com/problems/walls-and-gates/?show=1)🔒 | [286. Walls and Gates](https://leetcode.cn/problems/walls-and-gates/?show=1)🔒 | 🟠 |
| [310. Minimum Height Trees](https://leetcode.com/problems/minimum-height-trees/?show=1) | [310. Minimum Height Trees](https://leetcode.cn/problems/minimum-height-trees/?show=1) | 🟠 |
| [329. Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/?show=1) | [329. Longest Increasing Path in a Matrix](https://leetcode.cn/problems/longest-increasing-path-in-a-matrix/?show=1) | 🔴 |
| [365. Water and Jug Problem](https://leetcode.com/problems/water-and-jug-problem/?show=1) | [365. Water and Jug Problem](https://leetcode.cn/problems/water-and-jug-problem/?show=1) | 🟠 |
| [431. Encode N-ary Tree to Binary Tree](https://leetcode.com/problems/encode-n-ary-tree-to-binary-tree/?show=1)🔒 | [431. Encode N-ary Tree to Binary Tree](https://leetcode.cn/problems/encode-n-ary-tree-to-binary-tree/?show=1)🔒 | 🔴 |
| [433. Minimum Genetic Mutation](https://leetcode.com/problems/minimum-genetic-mutation/?show=1) | [433. Minimum Genetic Mutation](https://leetcode.cn/problems/minimum-genetic-mutation/?show=1) | 🟠 |
| [490. The Maze](https://leetcode.com/problems/the-maze/?show=1)🔒 | [490. The Maze](https://leetcode.cn/problems/the-maze/?show=1)🔒 | 🟠 |
| [505. The Maze II](https://leetcode.com/problems/the-maze-ii/?show=1)🔒 | [505. The Maze II](https://leetcode.cn/problems/the-maze-ii/?show=1)🔒 | 🟠 |
| [542. 01 Matrix](https://leetcode.com/problems/01-matrix/?show=1) | [542. 01 Matrix](https://leetcode.cn/problems/01-matrix/?show=1) | 🟠 |
| [547. Number of Provinces](https://leetcode.com/problems/number-of-provinces/?show=1) | [547. Number of Provinces](https://leetcode.cn/problems/number-of-provinces/?show=1) | 🟠 |
| [863. All Nodes Distance K in Binary Tree](https://leetcode.com/problems/all-nodes-distance-k-in-binary-tree/?show=1) | [863. All Nodes Distance K in Binary Tree](https://leetcode.cn/problems/all-nodes-distance-k-in-binary-tree/?show=1) | 🟠 |
| [994. Rotting Oranges](https://leetcode.com/problems/rotting-oranges/?show=1) | [994. Rotting Oranges](https://leetcode.cn/problems/rotting-oranges/?show=1) | 🟠 |
| - | [Sword Offer II 109. Open the Lock](https://leetcode.cn/problems/zlDJc7/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)