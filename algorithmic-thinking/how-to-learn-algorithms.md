# The Framework Thinking for Learning Data Structures and Algorithms

<p align='center'>
<a href="https://github.com/labuladong/fucking-algorithm" target="view_window"><img alt="GitHub" src="https://img.shields.io/github/stars/labuladong/fucking-algorithm?label=Stars&style=flat-square&logo=GitHub"></a>
<a href="https://labuladong.online/algo/" target="_blank"><img class="my_header_icon" src="https://img.shields.io/static/v1?label=Courses&message=View&color=pink&style=flat"></a>
<a href="https://www.zhihu.com/people/labuladong"><img src="https://img.shields.io/badge/Zhihu-@labuladong-000000.svg?style=flat-square&logo=Zhihu"></a>
<a href="https://space.bilibili.com/14089380"><img src="https://img.shields.io/badge/Bilibili-@labuladong-000000.svg?style=flat-square&logo=Bilibili"></a>
</p>

![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: The price of the [website membership](https://labuladong.online/algo/intro/site-vip/) will increase soon; existing users can now renew~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



**-----------**

> tip: This article has a video version: [The Framework Thinking for Learning Data Structures and Algorithms](https://www.bilibili.com/video/BV1EN4y1M79p/). I recommend following my Bilibili account, where I walk you through the slightly harder algorithm techniques on video.



This is a revised version of an article from long ago, [The Framework Thinking for Learning Data Structures and Algorithms](https://mp.weixin.qq.com/s/gE-5KMi4bBvJovdsQXIKgw). That article was widely praised. It doesn't matter if you haven't read it: this one covers everything in it and gives many code examples to teach you how to use framework thinking. 

First of all, everything here is about ordinary data structures. We're not doing competitive programming; our goal is to improve our algorithm skills quickly and develop algorithmic thinking, so there is really no need to work on overly obscure or weird problems. Also, what follows is a summary of my personal experience, and no algorithm book will write about these things. So please try to understand my perspective and don't get hung up on details, because this article is meant to help you build a framework-level understanding of data structures and algorithms.

Framework thinking, which goes from the whole to the details, top-down, from the abstract to the concrete, is universal. It is efficient not only for learning data structures and algorithms but also for learning any other kind of knowledge.

### 1. How Data Structures Are Stored

**There are only two ways to store data structures: arrays (sequential storage) and linked lists (linked storage)**.

How should we understand this? Aren't there all kinds of other data structures, such as hash tables, stacks, queues, heaps, trees and graphs?

When analyzing problems, we must think recursively: top-down, from the abstract to the concrete. All the structures you just listed belong to the "superstructure", while arrays and linked lists are the "structural foundation". Because all those diverse data structures, traced to their source, are just special operations on linked lists or arrays with different APIs.

For example, the two data structures "queue" and "stack" can be implemented with either linked lists or arrays. If you use an array, you have to deal with expanding and shrinking; if you use a linked list, you don't have this problem, but you need more memory to store the node pointers.

Of the two representations of a "graph", the adjacency list is a linked list, and the adjacency matrix is a two-dimensional array. The adjacency matrix checks connectivity quickly and allows matrix operations to solve some problems, but it wastes a lot of space if the graph is sparse. The adjacency list saves space, but many of its operations are certainly less efficient than those of the adjacency matrix.

A "hash table" uses a hash function to map keys into a large array. As for resolving hash collisions, the chaining method needs the properties of linked lists: it is simple to operate but needs extra space to store pointers. The linear probing method needs the properties of arrays for contiguous addressing: it needs no space for pointers, but the operations are slightly more complicated.

A "tree" implemented with an array is a "heap", because a "heap" is a complete binary tree. Storing it in an array requires no node pointers, and the operations are fairly simple. Implemented with linked lists, it is the very common kind of "tree"; since it is not necessarily a complete binary tree, it is not suitable for array storage. For this reason, on top of this linked "tree" structure, various clever designs have been derived, such as binary search trees, AVL trees, red-black trees, interval trees and B-trees, to deal with different problems.

Friends who know the Redis database may also know that Redis provides several commonly used data structures such as lists, strings and sets, but each data structure has at least two underlying storage methods, so that a suitable one can be chosen according to the actual data being stored.

In summary, there are many kinds of data structures, and you can even invent your own, but the underlying storage is nothing more than arrays or linked lists. **Their pros and cons are as follows**:

**Arrays** are stored compactly and contiguously, so they support random access, letting you find an element quickly by index, and they are relatively space-efficient. But precisely because of contiguous storage, the memory must be allocated all at once. So if an array needs to expand, a larger space has to be allocated and all the data copied over, with O(N) time complexity. And if you want to insert or delete in the middle of an array, you must move all the data after that position each time to keep it contiguous, also with O(N) time complexity.

**Linked lists** have elements that are not contiguous; pointers point to the position of the next element, so there is no array-like expansion problem. If you know the predecessor and successor of an element, you can delete that element or insert a new one by manipulating pointers, with O(1) time complexity. But because the storage is not contiguous, you cannot calculate the address of an element from an index, so random access is not possible. And since each element must store pointers to the positions of the previous and next elements, linked lists consume relatively more storage space.

### 2. Basic Operations of Data Structures

For any data structure, the basic operations are nothing more than traversal + access, or more specifically: add, delete, search and update.

**There are many kinds of data structures, but they all exist to add, delete, search and update as efficiently as possible in different scenarios**. Isn't that the very mission of data structures?

How do we traverse + access? Let's again look from the highest level. Traversal + access of all data structures takes only two forms: linear and nonlinear.

Linear is represented by for/while iteration, and nonlinear is represented by recursion. Going one step more concrete, there are only the following frameworks:

The array traversal framework, a typical linear iterative structure:

<!-- muliti_language -->
```java
void traverse(int[] arr) {
    for (int i = 0; i < arr.length; i++) {
        // iteratively access arr[i]
    }
}
```

The linked list traversal framework, which has both iterative and recursive structures:

<!-- muliti_language -->
```java
/* basic singly linked list node */
class ListNode {
    int val;
    ListNode next;
}

void traverse(ListNode head) {
    for (ListNode p = head; p != null; p = p.next) {
        // iteratively access p.val
    }
}

void traverse(ListNode head) {
    // recursively access head.val
    traverse(head.next);
}
```

The binary tree traversal framework, a typical nonlinear recursive traversal structure:

<!-- muliti_language -->
```java
/* basic binary tree node */
class TreeNode {
    int val;
    TreeNode left, right;
}

void traverse(TreeNode root) {
    traverse(root.left);
    traverse(root.right);
}
```

Look at the recursive traversal of a binary tree and the recursive traversal of a linked list. Similar, right? Now look at the structure of a binary tree and that of a singly linked list. Similar, right? If there are a few more branches, can you traverse an N-ary tree?

The binary tree framework can be extended to the traversal framework for N-ary trees:

<!-- muliti_language -->
```java
/* basic N-ary tree node */
class TreeNode {
    int val;
    TreeNode[] children;
}

void traverse(TreeNode root) {
    for (TreeNode child : root.children)
        traverse(child);
}
```

The traversal of an `N`-ary tree can in turn be extended to the traversal of a graph, because a graph is a combination of several `N`-ary trees. You say a graph may contain cycles? That's easy to handle: just use a boolean array `visited` for marking. I won't write the code here.

**A framework is simply a pattern. Whether you add, delete, search or update, this code is a structure you can never get away from**. You can use this structure as an outline and add code to the framework according to the specific problem. Concrete examples follow.

### 3. A Guide to Practicing Algorithm Problems

First, let's be clear that data structures are tools, and algorithms are methods of solving specific problems with suitable tools. In other words, before learning algorithms, you should at least know the commonly used data structures and understand their characteristics and shortcomings.

So the order of practice I suggest is:

**1. First learn the common algorithms for basic data structures like arrays and linked lists**, such as reversing a singly linked list, prefix sum arrays, and binary search.

These algorithms are the kind that is easy once you know how and hard if you don't. They are not very difficult, and learning them won't take too much time. Besides, these small but beautiful algorithms often make you marvel at how clever they are, which effectively builds your interest in algorithms.

**2. After learning the basic algorithms, don't rush into topics often tested in written exams, like backtracking and dynamic programming. Instead, practice binary trees first, practice binary trees first, practice binary trees first**. Important things must be said three times.

::: tip Tip

LeetCode has a dedicated category for binary tree problems:

[https://leetcode.cn/tag/binary-tree/](https://leetcode.cn/tag/binary-tree/)

:::

This comes from my personal experience of many years of practice. The picture below is a screenshot of my submissions from when I had just started learning algorithms:

![](https://labuladong.online/algo/images/others/leetcode.jpeg)

According to the reading statistics of my WeChat account, most people are not interested in algorithm articles about data structures and care more about techniques like dynamic programming, backtracking and divide and conquer. Why should you practice binary trees first? **Because binary trees are the easiest way to develop framework thinking, and all recursive algorithm techniques are essentially tree traversal problems**.

No idea how to start when you see a binary tree problem? Judging from many readers' questions, it's not really that you have no ideas; you just haven't understood what the "framework" we talk about is.

**Don't look down on these few lousy lines of code. Almost all binary tree problems can be solved by applying this framework**:

<!-- muliti_language -->
```java
void traverse(TreeNode root) {
    // preorder position
    traverse(root.left);
    // inorder position
    traverse(root.right);
    // postorder position
}
```

For example, I'll just grab the solutions to a few problems. Don't worry about the specific code logic; just see how the framework plays its role in them.

LeetCode problem 124, rated hard, asks you to find the maximum path sum in a binary tree. The main code is as follows:

<!-- muliti_language -->
```java
int res = Integer.MIN_VALUE;
int oneSideMax(TreeNode root) {
    if (root == null) return 0;
    int left = max(0, oneSideMax(root.left));
    int right = max(0, oneSideMax(root.right));
    // postorder position
    res = Math.max(res, left + right + root.val);
    return Math.max(left, right) + root.val;
}
```

Pay attention to the position of the recursive function calls. This is just a postorder traversal, with the `traverse` function renamed to `oneSideMax`.

LeetCode problem 105, rated medium, asks you to rebuild a binary tree from the results of its preorder and inorder traversals. It's a classic problem, and the main code is as follows:

<!-- muliti_language -->
```java
TreeNode build(int[] preorder, int preStart, int preEnd, 
               int[] inorder, int inStart, int inEnd) {
    // preorder position, find the indices of the left and right subtrees
    if (preStart > preEnd) {
        return null;
    }
    int rootVal = preorder[preStart];
    int index = 0;
    for (int i = inStart; i <= inEnd; i++) {
        if (inorder[i] == rootVal) {
            index = i;
            break;
        }
    }
    int leftSize = index - inStart;
    TreeNode root = new TreeNode(rootVal);

    // recursively construct the left and right subtrees
    root.left = build(preorder, preStart + 1, preStart + leftSize,
                      inorder, inStart, index - 1);
    root.right = build(preorder, preStart + leftSize + 1, preEnd,
                       inorder, index + 1, inEnd);
    return root;
}
```

Don't be put off by the many parameters of this function; they are only there to control the array indices. Note where the recursive function `build` is called. Essentially, this algorithm is just a preorder traversal, because it adds a chunk of logic at the preorder position.

LeetCode problem 230, rated medium, asks you to find the `k`-th smallest element in a binary search tree. The main code is as follows:

<!-- muliti_language -->
```java
int res = 0;
int rank = 0;
void traverse(TreeNode root, int k) {
    if (root == null) {
        return;
    }
    traverse(root.left, k);
    /* inorder position */
    rank++;
    if (k == rank) {
        res = root.val;
        return;
    }
    /*****************/
    traverse(root.right, k);
}
```

Isn't this just an inorder traversal? I don't think I need to explain what an inorder traversal means for a BST.

You see, binary tree problems are nothing more than this. Just write out the framework and then add code at the right positions. Isn't that the way to think about it?

For someone who understands binary trees, a binary tree problem doesn't take long. So if you don't know where to start with problems or feel intimidated, why not start with binary trees? The first 10 may be a bit painful; do another 20 with the framework in mind, and you may have some understanding of your own; finish the whole topic and then move on to backtracking, dynamic programming, and divide and conquer, and **you'll find that any problem involving recursion is a tree problem**.

::: tip

The [binary tree practice chapter](https://labuladong.online/algo/problem-set/binary-tree-traverse-i/) on this site explains 150 binary tree problems using fixed formulas and thinking modes. It can walk you step by step through the binary tree category and help you quickly master recursive thinking.

:::

Let me give more examples, with a few problems from articles I wrote earlier.

[Dynamic Programming Explained](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/) discussed the coin change problem, whose brute-force solution is to traverse an N-ary tree:

![](https://labuladong.online/algo/images/dynamic-programming/5.jpg)

<!-- muliti_language -->
```java
int dp(int[] coins, int amount) {
    // base case
    if (amount == 0) return 0;
    if (amount < 0) return -1;

    int res = Integer.MAX_VALUE;
    for (int coin : coins) {
        int subProblem = dp(coins, amount - coin);
        // skip if the subproblem has no solution
        if (subProblem == -1) continue;
        // choose the optimal solution among the subproblems, then add one
        res = Math.min(res, subProblem + 1);
    }
    return res == Integer.MAX_VALUE ? -1 : res;
}
```

What if you can't understand this much code? Just extract the framework and you can see the core idea:

<!-- muliti_language -->
```python
# this is just an N-ary tree traversal problem
int dp(int amount) {
    for (int coin : coins) {
        dp(amount - coin);
    }
}
```

In fact, many dynamic programming problems are just traversing a tree. If you know tree traversal by heart, you at least know how to turn ideas into code and how to extract the core ideas from other people's solutions.

Now look at backtracking. The earlier article [Backtracking Algorithm Explained](https://labuladong.online/algo/essential-technique/backtrack-framework/) simply says outright that backtracking is a preorder and postorder traversal problem on an N-ary tree, with no exceptions.

Take the permutation problem, for example. Finding all permutations is essentially traversing the tree below, where each path to a leaf node is a permutation:

![](https://labuladong.online/algo/images/backtracking/1.jpg)

The main code of the permutation algorithm is as follows:

<!-- muliti_language -->
```java
void backtrack(int[] nums, LinkedList<Integer> track) {
    if (track.size() == nums.length) {
        res.add(new LinkedList(track));
        return;
    }
    
    for (int i = 0; i < nums.length; i++) {
        if (track.contains(nums[i]))
            continue;
        track.add(nums[i]);
        // go to the next level of the decision tree
        backtrack(nums, track);
        track.removeLast();
    }
}
```

Don't understand it? No problem, just extract the recursive part:

<!-- muliti_language -->
```java
/* extract the N-ary tree traversal framework */
void backtrack(int[] nums, LinkedList<Integer> track) {
    for (int i = 0; i < nums.length; i++) {
        backtrack(nums, track);
}
```

You've found the N-ary tree traversal framework, right? So tell me, is the tree structure important or not?

**In summary, if you are afraid of algorithms, you can start with tree-related problems, try to look at problems from the framework, and don't get hung up on details**.

Getting hung up on details means, for example, worrying about whether `i` should go up to `n` or `n - 1`, or whether the size of this array should be `n` or `n + 1`.

Looking at problems from the framework means extracting and extending based on the framework as we do here. It lets you quickly understand the core logic when reading other people's solutions, and it also helps you find the direction when writing your own.

Of course, if the details are wrong, you won't get the correct answer. But as long as you have the framework, you can't go too far wrong, because your direction is right.

But if you have no framework in mind, you simply can't solve the problem. Even if you are given the answer, you won't realize that it is just a tree traversal problem.

This way of thinking is very important. With the steps for finding the state transition equation summarized in [Dynamic Programming Explained](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/), sometimes you write a solution by following the procedure and may not even know why it's right, but it just is...

**That is the power of the framework. It ensures that you can still write a correct program when you're about to fall asleep, and even if you know nothing, you are still one level above others**.

To end this article, let me summarize:

The basic storage methods of data structures are just two: linked and sequential. The basic operations are add, delete, search and update, and the traversal methods are nothing more than iteration and recursion.

After learning the basic algorithms, I suggest starting with the "binary tree" series of problems. Combine them with framework thinking and understand the tree structure thoroughly, and then move on to algorithm topics such as backtracking, dynamic programming, and divide and conquer. Your understanding of the ideas will be much deeper.





<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Dijkstra Algorithm Template and Applications](https://labuladong.online/algo/data-structure/dijkstra/)
 - [Solve All Island Problems in One Article](https://labuladong.online/algo/frequency-interview/island-dfs-summary/)
 - [Binary Tree in Action (Serialization)](https://labuladong.online/algo/data-structure/serialize-and-deserialize-binary-tree/)
 - [Binary Tree Algorithms (Core Principles)](https://labuladong.online/algo/essential-technique/binary-tree-summary/)
 - [Bipartite Graph Detection Algorithm](https://labuladong.online/algo/data-structure/bipartite-graph/)
 - [Basic Principles of Binary Heaps](https://labuladong.online/algo/data-structure-basic/binary-heap-basic/)
 - [Solve Five Algorithm Problems with the Trie Template](https://labuladong.online/algo/data-structure-basic/trie-map-basic/)
 - [Backtracking Algorithm for All Permutation/Combination/Subset Problems](https://labuladong.online/algo/essential-technique/permutation-combination-subset-all-in-one/)
 - [Backtracking Algorithm Framework](https://labuladong.online/algo/essential-technique/backtrack-framework/)
 - [Graph Theory Basics and Traversal Algorithms](https://labuladong.online/algo/data-structure-basic/graph-basic/)
 - [How to Reverse a Linked List in Groups of K](../interview-questions/reverse-nodes-in-k-group.md)
 - [How to Check for a Palindrome Linked List](https://labuladong.online/algo/data-structure/palindrome-linked-list/)
 - [Merge Sort Explained, with Applications](https://labuladong.online/algo/practice-in-action/merge-sort/)
 - [My Takeaways from Problem Solving: The Essence of Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/)
 - [Basic Principles of Arrays (Sequential Storage)](https://labuladong.online/algo/data-structure-basic/array-basic/)
 - [On Storage Systems: Design Principles of LSM Trees](https://labuladong.online/algo/other-skills/lsm-tree/)
 - [Cycle Detection and Topological Sort Algorithms](https://labuladong.online/algo/data-structure/topological-sort/)
 - [Iterative Binary Tree Traversal by Simulating Recursion with a Stack](https://labuladong.online/algo/data-structure/iterative-traversal-binary-tree/)
 - [Implement Queues/Stacks with Linked Lists](https://labuladong.online/algo/data-structure-basic/linked-queue-stack/)
 - [The Target Sum Problem: A Knapsack Variation](https://labuladong.online/algo/dynamic-programming/target-sum/)
 - [A Practical Guide to Time and Space Complexity Analysis](https://labuladong.online/algo/essential-technique/complexity-analysis/)
 - [Doing Exactly What the Problem Tells Me Not to Do](https://labuladong.online/algo/data-structure/flatten-nested-list-iterator/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN |
| :----: | :----: |
| [341. Flatten Nested List Iterator](https://leetcode.com/problems/flatten-nested-list-iterator/?show=1) | [341. Flatten Nested List Iterator](https://leetcode.cn/problems/flatten-nested-list-iterator/?show=1) |
| [589. N-ary Tree Preorder Traversal](https://leetcode.com/problems/n-ary-tree-preorder-traversal/?show=1) | [589. N-ary Tree Preorder Traversal](https://leetcode.cn/problems/n-ary-tree-preorder-traversal/?show=1) |
| [590. N-ary Tree Postorder Traversal](https://leetcode.com/problems/n-ary-tree-postorder-traversal/?show=1) | [590. N-ary Tree Postorder Traversal](https://leetcode.cn/problems/n-ary-tree-postorder-traversal/?show=1) |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**

***labuladong's Algorithm Notes* has been published. Follow the WeChat account for details, and reply "toolkit" (全家桶) there to download the companion PDF and the problem-solving toolkit**:

![](https://labuladong.online/algo/images/souyisou2.png)

====== Code in other languages ======