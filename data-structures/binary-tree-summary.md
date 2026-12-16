# Core Principles of Binary Tree Algorithms



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [104. Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | [104. Maximum Depth of Binary Tree](https://leetcode.cn/problems/maximum-depth-of-binary-tree/) | 🟢 |
| [144. Binary Tree Preorder Traversal](https://leetcode.com/problems/binary-tree-preorder-traversal/) | [144. Binary Tree Preorder Traversal](https://leetcode.cn/problems/binary-tree-preorder-traversal/) | 🟢 |
| [543. Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/) | [543. Diameter of Binary Tree](https://leetcode.cn/problems/diameter-of-binary-tree/) | 🟢 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Binary Tree Basics](https://labuladong.online/algo/data-structure-basic/binary-tree-basic/)
> - [DFS/BFS Traversal of Binary Trees](https://labuladong.online/algo/data-structure-basic/binary-tree-traverse-basic/)

> [!IMPORTANT]
> This article abstracts and summarizes many algorithms, so it contains a large number of links to other articles.
> 
> **If you are reading this article for the first time, don't study it DFS-style. When you run into an algorithm you haven't learned or something you don't understand, just skip it. It is enough to have some impression of the theory summarized here**. As you learn the algorithm techniques later on this site, you will naturally come to understand the essence of this article, and when you come back to reread it, you will get more out of it.

All the articles on this site are organized around the framework proposed in [The Framework Thinking for Learning Data Structures and Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/), which strongly emphasizes the importance of binary tree problems. That is why this article is placed in the must-read series of the first chapter.

After years of solving problems, I have condensed a general outline of binary tree algorithms and put it here. The wording may not be very professional, and no textbook would include these lessons from my experience, but so far no binary tree problem on any problem-solving platform falls outside the framework laid out in this article. If you find a problem that is incompatible with the framework given here, please leave a comment and let me know.

Let me summarize at the start. The thinking modes for solving binary tree problems fall into two categories:

**1. Can you get the answer by traversing the binary tree once?** If so, use a `traverse` function together with external variables. This is the "traversal" thinking mode.

**2. Can you define a recursive function that derives the answer to the original problem from the answers to its subproblems (subtrees)?** If so, write out the definition of this recursive function and make full use of its return value. This is the "divide and conquer" thinking mode.

Whichever thinking mode you use, you need to consider:

**For a single binary tree node, what does it need to do, and when does it need to do it (preorder/inorder/postorder position)?** You don't need to worry about the other nodes. The recursive function will perform the same operation on all of them.

This article uses problems as examples, but they are all the very simplest ones, so don't worry about not being able to follow. I can help you extract what all binary tree problems have in common from the simplest problems, then take the thinking contained in binary trees to a higher level and apply it to [dynamic programming](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/), [backtracking](https://labuladong.online/algo/essential-technique/backtrack-framework/), [divide and conquer](https://labuladong.online/algo/essential-technique/divide-and-conquer/), and [graph algorithms](https://labuladong.online/algo/data-structure-basic/graph-basic/). This is also why I keep emphasizing framework thinking. I hope that after learning these advanced algorithms, you will come back and look at this article again, and you will understand them more deeply.

First, I still want to stress, at the risk of repeating myself, the importance of the binary tree data structure and its related algorithms.







## The Importance of Binary Trees

For example, consider two classic sorting algorithms, [quick sort](https://labuladong.online/algo/practice-in-action/quick-sort/) and [merge sort](https://labuladong.online/algo/practice-in-action/merge-sort/). What is your understanding of them?

**If you tell me that quick sort is just a preorder traversal of a binary tree, and merge sort is just a postorder traversal of a binary tree, then I know you are an algorithm master**.

Why can quick sort and merge sort be related to binary trees? Let's briefly analyze their algorithm ideas and code frameworks:

The logic of quick sort is this: to sort `nums[lo..hi]`, we first find a partition point `p`, and swap elements so that everything in `nums[lo..p-1]` is less than or equal to `nums[p]`, and everything in `nums[p+1..hi]` is greater than `nums[p]`. Then we recursively look for new partition points in `nums[lo..p-1]` and `nums[p+1..hi]`, and in the end the whole array is sorted.

The code framework of quick sort is as follows:

```java
void sort(int[] nums, int lo, int hi) {
    // ****** preorder position ******
    // build the partition point p by swapping elements
    int p = partition(nums, lo, hi);
    // ************************

    sort(nums, lo, p - 1);
    sort(nums, p + 1, hi);
}
```

First build the partition point, then go to the left and right subarrays to build their partition points. Isn't this just the preorder traversal of a binary tree?

Now for the logic of merge sort: to sort `nums[lo..hi]`, we first sort `nums[lo..mid]`, then sort `nums[mid+1..hi]`, and finally merge these two sorted subarrays, and the whole array is sorted.

The code framework of merge sort is as follows:

```java
// definition: sort nums[lo..hi]
void sort(int[] nums, int lo, int hi) {
    int mid = (lo + hi) / 2;
    // sort nums[lo..mid]
    sort(nums, lo, mid);
    // sort nums[mid+1..hi]
    sort(nums, mid + 1, hi);

    // ****** postorder position ******
    // merge nums[lo..mid] and nums[mid+1..hi]
    merge(nums, lo, mid, hi);
    // *********************
}
```

First sort the left and right subarrays, then merge them (similar to the logic of merging sorted linked lists). Isn't this the postorder traversal framework of a binary tree? Also, isn't this the legendary divide and conquer algorithm? Nothing more to it than that.

If you can see through these sorting algorithms at a glance, do you still need to memorize these classic algorithms? No. You can write them effortlessly, by extending the binary tree traversal framework into the algorithm.

All of this is to show that the algorithmic ideas of binary trees are used very widely. You could even say that anything involving recursion can be abstracted into a binary tree problem.

Next, let's start from the preorder, inorder, and postorder of binary trees, so you can deeply understand the charm of this data structure.

## Deep Understanding of Preorder, Inorder, and Postorder

Let me throw a few questions at you first. Please think about them quietly for 30 seconds:

1. What is your understanding of the preorder, inorder, and postorder traversals of a binary tree? Are they just three Lists in different orders?

2. Please analyze: what is special about postorder traversal?

3. Please analyze: why is there no inorder traversal for N-ary trees?

If you can't answer, your understanding of preorder, inorder, and postorder is limited to the textbook. But that's okay, I will use analogies to explain preorder, inorder, and postorder traversal as I see them.

First, let's review the binary tree recursive traversal framework mentioned in [DFS/BFS Traversal of Binary Trees](https://labuladong.online/algo/data-structure-basic/binary-tree-traverse-basic/):

```java
void traverse(TreeNode root) {
    if (root == null) {
        return;
    }
    // preorder position
    traverse(root.left);
    // inorder position
    traverse(root.right);
    // postorder position
}
```

Forget about preorder, inorder, and postorder for now and just look at the `traverse` function. What would you say it is doing?

It is really just a function that can traverse all nodes of a binary tree, and it is essentially no different from traversing an array or a linked list:

```java
// iteratively traverse an array
void traverse(int[] arr) {
    for (int i = 0; i < arr.length; i++) {

    }
}

// recursively traverse an array
void traverse(int[] arr, int i) {
    if (i == arr.length) {
        return;
    }
    // preorder position
    traverse(arr, i + 1);
    // postorder position
}

// iteratively traverse a singly linked list
void traverse(ListNode head) {
    for (ListNode p = head; p != null; p = p.next) {

    }
}

// recursively traverse the singly linked list
void traverse(ListNode head) {
    if (head == null) {
        return;
    }
    // preorder position
    traverse(head.next);
    // postorder position
}
```

Traversal of singly linked lists and arrays can be iterative or recursive. **A binary tree is nothing more than a linked list with two branches**. It can't be simply rewritten as an iterative for loop, so we generally use recursion to traverse binary trees.

You have also noticed that any recursive traversal can have a preorder position and a postorder position, before the recursion and after the recursion respectively.

**The preorder position is the moment when you have just entered a node (element), and the postorder position is the moment when you are about to leave a node (element)**. So, going a step further, if you write code in different positions, it executes at different times:

![](https://labuladong.online/algo/images/binary-tree-summary/1.jpeg)

For example, if you are asked to **print in reverse order** the values of all nodes in a singly linked list, how would you do it?

There are many ways to implement it, of course, but if you understand recursion thoroughly enough, you can use the postorder position:

```java
// recursively traverse the singly linked list, printing its elements in reverse order
void traverse(ListNode head) {
    if (head == null) {
        return;
    }
    traverse(head.next);
    // postorder position
    print(head.val);
}
```

With the picture above, you should know why this code can print a singly linked list in reverse. Essentially, it uses the recursion stack to achieve reverse traversal for you.

Back to binary trees, it is the same, except that there is one more position, the inorder position.

Textbooks only ask you what the results of preorder, inorder, and postorder traversal are. So someone who has only taken a college data structures course probably thinks that the preorder, inorder, and postorder of a binary tree merely correspond to three `List<Integer>` lists in different orders.

But I want to say that **preorder, inorder, and postorder are three special moments for processing each node while traversing a binary tree**, and definitely not just three Lists in different orders:

Code in the preorder position executes when you have just entered a binary tree node;

Code in the postorder position executes when you are about to leave a binary tree node;

Code in the inorder position executes when the left subtree of a binary tree node has been fully traversed and you are about to start traversing the right subtree.

Notice the wording in this article. I always say preorder, inorder, and postorder "positions" to distinguish them from the commonly used preorder, inorder, and postorder "traversals": you can write code in the preorder position that puts elements into a List, and what you get in the end is the preorder traversal result. But that doesn't mean you can't write more complex code to do more complex things.

As a picture, the preorder, inorder, and postorder positions on a binary tree look like this:

![](https://labuladong.online/algo/images/binary-tree-summary/2.jpeg)

**You can see that each node has its own "unique" preorder, inorder, and postorder positions**. That is why I say that preorder, inorder, and postorder traversal are three special moments for processing each node while traversing a binary tree.

Here you can also understand why N-ary trees have no inorder position. Each node of a binary tree switches from the left subtree to the right subtree exactly once, while a node in an N-ary tree may have many children and will switch between subtrees multiple times during traversal. So an N-ary tree node has no "unique" inorder traversal position.

I have covered all these basics to help you build a correct understanding of binary trees. You will then find that:

**All binary tree problems ask you to inject clever code logic into the preorder, inorder, and postorder positions to achieve your goal. You only need to think about what each single node should do. Don't worry about the rest, leave it to the binary tree traversal framework, and recursion will do the same operation on all nodes**.

You can also see that [Graph Algorithm Basics](https://labuladong.online/algo/data-structure-basic/graph-basic/) extends the binary tree traversal framework to graphs and implements various classic graph algorithms on top of traversal. But that is a story for later, so I won't say more about it in this article.







## Two Approaches to Solving Problems

As I wrote in the earlier article [My Experience Learning Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/):

**Recursive solutions to binary tree problems fall into two approaches. The first is to traverse the binary tree once to get the answer. The second is to compute the answer by breaking the problem down. These two approaches correspond to the [Backtracking Algorithm Framework](https://labuladong.online/algo/essential-technique/backtrack-framework/) and the [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/) respectively**.

> [!TIP]
> Let me mention my function naming habits here. When solving a binary tree problem with the traversal approach, the function signature is usually `void traverse(...)`, with no return value, and the result is computed by updating external variables. When using the divide and conquer approach, the function name depends on what the function actually does, and it usually has a return value, which is the result of the subproblem.
> 
> Correspondingly, you will find that the function signature given in the [Backtracking Algorithm Framework](https://labuladong.online/algo/essential-technique/backtrack-framework/) is usually `void backtrack(...)`, also without a return value, while the function signature given in the [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/) is a `dp` function with a return value. This also shows the countless ties between these two and binary trees.
> 
> Although there are no hard requirements for function naming, I still suggest you follow my style. It better highlights the role of the function and the thinking mode of the solution, making it easier for you to understand and apply.

At that time, I used the maximum depth of a binary tree as an example, with the focus on comparing these two approaches with dynamic programming and backtracking. The focus of this article is on analyzing how these two approaches solve binary tree problems.

LeetCode Problem 104 "Maximum Depth of Binary Tree" is the maximum depth problem. The maximum depth is the number of nodes on the longest path from the root node to the "farthest" leaf node. For example, given this binary tree as input, the algorithm should return 3:

![](https://labuladong.online/algo/images/binary-tree-summary/tree.jpg)

What is your approach to this problem? Obviously, you can traverse the binary tree once, use an external variable to record the depth of each node, and take the maximum value to get the maximum depth. **This is the approach of computing the answer by traversing the binary tree**.

The solution code is as follows:

```java
class Solution {
    // record the maximum depth
    int res = 0;

    // record the depth of the node being traversed
    int depth = 0;

    public int maxDepth(TreeNode root) {
        traverse(root);
        return res;
    }

    // binary tree traversal framework
    void traverse(TreeNode root) {
        if (root == null) {
            return;
        }
        // preorder position
        depth++;
        if (root.left == null && root.right == null) {
            // reached a leaf node, update the maximum depth
            res = Math.max(res, depth);
        }
        traverse(root.left);
        traverse(root.right);
        // postorder position
        depth--;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/tutorial/mydata-maxdepth1/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🍭 Code Visualization 🍭</strong>
</summary>
</details>
</a>
<hr/>

This solution should be easy to understand, but why do we need to increase `depth` in the preorder position and decrease `depth` in the postorder position?

Because, as mentioned earlier, the preorder position is when you enter a node, and the postorder position is when you leave a node. `depth` records the depth of the node the recursion has currently reached. If you think of `traverse` as a pointer walking on the binary tree, then of course you need to maintain it this way.

As for the update of `res`, you can put it in the preorder, inorder, or postorder position, as long as it happens after entering the node and before leaving it (that is, after `depth` is incremented and before it is decremented).

Of course, you can also easily see that the maximum depth of a binary tree can be derived from the maximum depths of its subtrees. **This is the approach of computing the answer by breaking the problem down**.

The solution code is as follows:

```java
class Solution {
    // definition: given the root node, return the maximum depth of this binary tree
    public int maxDepth(TreeNode root) {
        if (root == null) {
            return 0;
        }
        // use the definition to calculate the maximum depth of the left and right subtrees
        int leftMax = maxDepth(root.left);
        int rightMax = maxDepth(root.right);
        // the maximum depth of the whole tree equals the larger of the maximum depths of the left and right subtrees,
        // plus one for the root node itself
        int res = Math.max(leftMax, rightMax) + 1;

        return res;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/tutorial/mydata-maxdepth2/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌈 Code Visualization 🌈</strong>
</summary>
</details>
</a>
<hr/>

As long as you are clear about the definition of the recursive function, this solution is not hard to understand either. But why is the main code logic concentrated in the postorder position?

Because the key to the correctness of this approach is that you can indeed derive the depth of the original tree from the maximum depths of its subtrees. So of course you must first use the definition of the recursive function to calculate the maximum depths of the left and right subtrees, and then derive the maximum depth of the original tree. The main logic naturally goes in the postorder position.

If you understand the two approaches to the maximum depth problem, **then let's look back at the most basic preorder, inorder, and postorder traversal of binary trees**. Take LeetCode Problem 144 "Binary Tree Preorder Traversal", which asks you to compute the preorder traversal result.

The solution we are familiar with uses the "traversal" approach, and I don't think there is much to say about it:

```java
class Solution {
    // store the preorder traversal result
    List<Integer> res = new LinkedList<>();

    // return the preorder traversal result
    public List<Integer> preorderTraversal(TreeNode root) {
        traverse(root);
        return res;
    }

    // binary tree traversal function
    void traverse(TreeNode root) {
        if (root == null) {
            return;
        }
        // preorder position
        res.add(root.val);
        traverse(root.left);
        traverse(root.right);
    }
}
```

But can you use the "divide and conquer" approach to compute the preorder traversal result?

In other words, without using a helper function like `traverse` or any external variables, can you solve it recursively using only the given `preorderTraverse` function?

We know the characteristic of preorder traversal: the value of the root node comes first, followed by the preorder traversal result of the left subtree, and finally the preorder traversal result of the right subtree:

![](https://labuladong.online/algo/images/binary-tree-summary/3.jpeg)

So the problem can be broken down, right? **The preorder traversal result of a binary tree = root node + preorder traversal result of the left subtree + preorder traversal result of the right subtree**.

So you can implement the preorder traversal algorithm like this:

```java
class Solution {
    // definition: given the root node of a binary tree, return the preorder traversal result of this tree
    List<Integer> preorderTraversal(TreeNode root) {
        List<Integer> res = new LinkedList<>();
        if (root == null) {
            return res;
        }
        // in the preorder traversal result, root.val comes first
        res.add(root.val);
        // by the function definition, append the preorder traversal result of the left subtree next
        res.addAll(preorderTraversal(root.left));
        // by the function definition, append the preorder traversal result of the right subtree last
        res.addAll(preorderTraversal(root.right));
        return res;
    }
}
```

Inorder and postorder traversal are similar. Just put `add(root.val)` in the corresponding inorder or postorder position.

This solution is short and neat, so why is it not common?

One reason is that **the complexity of this algorithm is hard to control** and depends quite a bit on language features.

In Java, whether it is ArrayList or LinkedList, the complexity of the `addAll` method is O(N), so the overall worst-case time complexity reaches O(N^2), unless you implement an `addAll` method with O(1) complexity yourself. This is possible if the underlying structure is a linked list, because multiple linked lists can be joined with simple pointer operations.

Of course, the main reason is that textbooks have never taught it this way...

The two examples above are simple, but there are quite a few binary tree problems that can be thought about and solved with both approaches. This requires you to practice and think more on your own. Don't settle for only the one approach you are familiar with.

To sum up, the general thought process when you meet a binary tree problem is:

**1. Can you get the answer by traversing the binary tree once**? If so, use a `traverse` function with external variables to implement it.

**2. Can you define a recursive function that derives the answer to the original problem from the answers to its subproblems (subtrees)**? If so, write out the definition of this recursive function and make full use of its return value.

**3. No matter which thinking mode you use, you need to understand what each node of the binary tree needs to do, and when (preorder, inorder, or postorder) to do it**.

The [Binary Tree Recursion Practice](https://labuladong.online/algo/intro/binary-tree-practice/) section on this site lists more than 100 binary tree exercises and walks you through them step by step using exactly the two thinking modes above, helping you fully master recursive thinking and understand advanced algorithms more easily.







## What Is Special About the Postorder Position

Before talking about the postorder position, let me briefly talk about preorder and inorder.

The preorder position itself doesn't have any special properties. The reason many problems seem to have their code in the preorder position is that we are used to putting code that is not sensitive to the preorder, inorder, or postorder position in the preorder position.

The inorder position is mainly used in BST scenarios. You can fully regard the inorder traversal of a BST as traversing a sorted array.

> [!IMPORTANT]
> **If you look carefully, the power of code in the preorder, inorder, and postorder positions increases in that order**.
> 
> Code in the preorder position can only get the data passed from the parent node through function parameters.
> 
> Code in the inorder position can get not only the parameter data, but also the data passed back from the left subtree through the function's return value.
> 
> Code in the postorder position is the most powerful. It can get not only the parameter data, but also the data passed back from both the left and right subtrees through the function's return values.
> 
> So in some cases, moving code to the postorder position is the most efficient, and some things can only be done by code in the postorder position.

Let's use some specific examples to feel the difference in their capabilities. Now I give you a binary tree and ask you two simple questions:

1. If the root node is regarded as level 1, how do you print the level of each node?

2. How do you print the number of nodes in the left and right subtrees of each node?

For the first question, you can write code like this:

```java
// binary tree traversal function
void traverse(TreeNode root, int level) {
    if (root == null) {
        return;
    }
    // preorder position
    printf("Node %s at level %d", root.val, level);
    traverse(root.left, level + 1);
    traverse(root.right, level + 1);
}

// call it like this
traverse(root, 1);
```

For the second question, you can write code like this:

```java
// definition: given a binary tree, return the total number of nodes in it
int count(TreeNode root) {
    if (root == null) {
        return 0;
    }
    int leftCount = count(root.left);
    int rightCount = count(root.right);
    // postorder position
    printf("Node %s has %d nodes in its left subtree and %d nodes in its right subtree",
            root, leftCount, rightCount);

    return leftCount + rightCount + 1;
}
```

> [!NOTE]
> Which level a node is on can be recorded along the way as you traverse from the root node, and can be passed down through the recursive function's parameters. But for how many nodes there are in the whole subtree rooted at a node, you have to finish traversing the subtree before you can count them, and then get the answer through the recursive function's return value.
> 
> With these two simple questions in mind, savor the characteristics of the postorder position: only the postorder position can get information about the subtrees through return values.
> 
> **In other words, once you find that a problem is related to subtrees, you most likely need to give the function a reasonable definition and return value, and write code in the postorder position**.

Next, let's see how the postorder position works in actual problems. Let's briefly talk about LeetCode Problem 543 "Diameter of Binary Tree", which asks you to calculate the length of the longest diameter of a binary tree.

The "diameter" length of a binary tree is the length of the path between any two nodes. The longest "diameter" does not necessarily pass through the root node. For example, in this binary tree:

![](https://labuladong.online/algo/images/binary-tree-summary/tree1.png)

Its longest diameter is 3, which is the length of the "diameters" `[4,2,1,3]`, `[4,2,1,9]`, or `[5,2,1,3]`.

The key to solving this problem is that **the length of each "diameter" of a binary tree is the sum of the maximum depths of a node's left and right subtrees**.

Now you ask me for the longest "diameter" in the whole tree. The straightforward approach is to traverse every node in the tree, calculate the "diameter" of each node from the maximum depths of its left and right subtrees, and finally take the maximum of all the "diameters".

We have just implemented the maximum depth algorithm, so the approach above can be written as the following code:

```java
class Solution {
    // record the length of the maximum diameter
    int maxDiameter = 0;

    public int diameterOfBinaryTree(TreeNode root) {
        // calculate the diameter at each node and find the maximum diameter
        traverse(root);
        return maxDiameter;
    }

    // traverse the binary tree
    void traverse(TreeNode root) {
        if (root == null) {
            return;
        }
        // calculate the diameter at each node
        int leftMax = maxDepth(root.left);
        int rightMax = maxDepth(root.right);
        int myDiameter = leftMax + rightMax;
        // update the global maximum diameter
        maxDiameter = Math.max(maxDiameter, myDiameter);
        
        traverse(root.left);
        traverse(root.right);
    }

    // calculate the maximum depth of the binary tree
    int maxDepth(TreeNode root) {
        if (root == null) {
            return 0;
        }
        int leftMax = maxDepth(root.left);
        int rightMax = maxDepth(root.right);
        return 1 + Math.max(leftMax, rightMax);
    }
}
```

This solution is correct, but it takes a long time to run. The reason is obvious: while `traverse` visits each node, it also calls the recursive function `maxDepth`, and `maxDepth` has to traverse all the nodes of the subtree, so the worst-case time complexity is O(N^2).

This is the situation we just discussed: **the preorder position can't get subtree information, so each node has to call the `maxDepth` function to calculate the depth of its subtrees**.

So how do we optimize it? We should put the logic for calculating the "diameter" in the postorder position, or more precisely, in the postorder position of `maxDepth`, because the postorder position of `maxDepth` knows the maximum depths of the left and right subtrees.

So a slight change to the code logic gives a better solution:

```java
class Solution {
    // record the length of the maximum diameter
    int maxDiameter = 0;

    public int diameterOfBinaryTree(TreeNode root) {
        maxDepth(root);
        return maxDiameter;
    }

    int maxDepth(TreeNode root) {
        if (root == null) {
            return 0;
        }
        int leftMax = maxDepth(root.left);
        int rightMax = maxDepth(root.right);
        // postorder position, calculate the maximum diameter along the way
        int myDiameter = leftMax + rightMax;
        maxDiameter = Math.max(maxDiameter, myDiameter);

        return 1 + Math.max(leftMax, rightMax);
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/tutorial/mydata-diameter-of-binary-tree/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🎃 Code Visualization 🎃</strong>
</summary>
</details>
</a>
<hr/>



Now the time complexity is only the O(N) of the `maxDepth` function.

At this point, let's refer back to what was said earlier: when you meet a subtree problem, the first thing to think of is giving the function a return value, and then working on the postorder position.

> [!NOTE]
> Question to think about: do problems that use postorder traversal use the "traversal" approach or the "divide and conquer" approach?


> [!NOTE]
> Problems that use the postorder position generally use the "divide and conquer" approach. Because the current node receives and uses the information returned by its subtrees, this means you have broken the original problem down into the subproblems of the current node + the left and right subtrees.

Conversely, if you write a recursion-inside-recursion solution like the one at the beginning, you should most likely reflect on whether it can be optimized with postorder traversal.

For more exercises that use the postorder position, see [Binary Tree in Action (Postorder)](https://labuladong.online/algo/data-structure/binary-tree-part3/), [Binary Search Tree in Action (Postorder)](https://labuladong.online/algo/data-structure/bst-part4/), and [[Practice] Solve Problems with the Postorder Position](https://labuladong.online/algo/problem-set/binary-tree-post-order-i/).







## Differences and Connections Between DP/Backtracking/DFS from a Tree Perspective

In earlier articles I said that dynamic programming and backtracking are two different manifestations of binary tree algorithm thinking. I believe readers who have made it this far probably agree with this view. But careful readers often ask: your way of thinking is an eye-opener for me, but you never seem to have talked about the DFS algorithm?

Actually, I used the DFS algorithm in [Solve All Island Problems in One Article](https://labuladong.online/algo/frequency-interview/island-dfs-summary/), but I really haven't written a separate article about DFS, **because the DFS algorithm and the backtracking algorithm are very similar and differ only in the details**.

What is this difference in detail? It is really whether "making a choice" and "undoing a choice" are outside or inside the for loop. In the DFS algorithm they are outside, and in the backtracking algorithm they are inside.

Why is there this difference? Again, we need to understand it with binary trees. In this section, I will use one sentence each to explain the three classic algorithm ideas of backtracking, DFS, and dynamic programming, as well as their connections to and differences from binary tree algorithms:

> [!IMPORTANT]
> DP/DFS/backtracking algorithms can all be seen as extensions of binary tree problems. They just focus on different things:
> 
> - Dynamic programming belongs to the approach of breaking problems down (divide and conquer), and its focus is on whole "subtrees".
> - Backtracking belongs to the traversal approach, and its focus is on the "branches" between nodes.
> - DFS belongs to the traversal approach, and its focus is on individual "nodes".

How should you understand this? I will give three examples and you will get it.

### Example 1: The Idea of Breaking Problems Down

**First example**: given a binary tree, use the divide and conquer approach to write a `count` function that calculates how many nodes the binary tree has. The code is very simple and was already written above:

```java
// definition: given a binary tree, return the total number of nodes in it
int count(TreeNode root) {
    if (root == null) {
        return 0;
    }
    // the current node cares about the total number of nodes in each of its two subtrees
    // because the result of the original problem can be derived from the results of the subproblems
    int leftCount = count(root.left);
    int rightCount = count(root.right);
    // postorder position, the node counts of the left and right subtrees plus itself is the node count of the whole tree
    return leftCount + rightCount + 1;
}
```

**You see, this is the dynamic programming approach of breaking problems down. It always focuses on whole subproblems with the same structure, which corresponds to "subtrees" on a binary tree**.

Now look at a specific dynamic programming problem, such as the Fibonacci example in [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/). Our focus is on the return values of the subtrees:

```java
int fib(int N) {
    if (N == 1 || N == 2) return 1;
    return fib(N - 1) + fib(N - 2);
}
```

![](https://labuladong.online/algo/images/dynamic-programming/2.jpg)



### Example 2: The Idea of Backtracking

**Second example**: given a binary tree, use the traversal approach to write a `traverse` function that prints out the process of traversing this binary tree. Take a look at the code:

```java
void traverse(TreeNode root) {
    if (root == null) return;
    printf("From node %s enter node %s", root, root.left);
    traverse(root.left);
    printf("From node %s return to node %s", root.left, root);

    printf("From node %s enter node %s", root, root.right);
    traverse(root.right);
    printf("From node %s return to node %s", root.right, root);
}
```

Not hard to understand, right? Okay, now let's move up from binary trees to N-ary trees. The code is similar:

```java
// N-ary tree node
class Node {
    int val;
    Node[] children;
}

void traverse(Node root) {
    if (root == null) return;
    for (Node child : root.children) {
        printf("From node %s enter node %s", root, child);
        traverse(child);
        printf("From node %s return to node %s", child, root);
    }
}
```

This N-ary tree traversal framework extends to the backtracking framework in [Backtracking Algorithm Framework](https://labuladong.online/algo/essential-technique/backtrack-framework/):





```java
// backtracking framework
void backtrack(...) {
    // base case
    if (...) return;

    for (int i = 0; i < ...; i++) {
        // make a choice
        ...

        // go to the next level of the decision tree
        backtrack(...);

        // undo the choice just made
        ...
    }
}
```



**You see, this is the traversal approach of backtracking. It always focuses on the process of moving between nodes, which corresponds to "branches" on a binary tree**.

Now look at a specific backtracking problem, such as the permutations discussed in [Backtracking Algorithm for All Permutation/Combination/Subset Problems](https://labuladong.online/algo/essential-technique/permutation-combination-subset-all-in-one/). Our focus is on the individual branches:





```java
// core part of the backtracking code
void backtrack(int[] nums) {
    // backtracking framework
    for (int i = 0; i < nums.length; i++) {
        // make a choice
        used[i] = true;
        track.addLast(nums[i]);

        // go to the next level of the backtracking tree
        backtrack(nums);

        // undo the choice
        track.removeLast();
        used[i] = false;
    }
}
```

![](https://labuladong.online/algo/images/permutation/2.jpeg)



### Example 3: The Idea of DFS

**Third example**: I give you a binary tree, and you write a `traverse` function that adds one to the value of every node in this binary tree. Very simple, right? The code is as follows:

```java
void traverse(TreeNode root) {
    if (root == null) return;
    // add one to the value of each visited node
    root.val++;
    traverse(root.left);
    traverse(root.right);
}
```

**You see, this is the traversal approach of DFS. It always focuses on a single node, which corresponds to processing each "node" on a binary tree**.

Now look at specific DFS problems, such as the first few problems in [Solve All Island Problems in One Article](https://labuladong.online/algo/frequency-interview/island-dfs-summary/). Our focus is on each cell (node) of the `grid` array, and we need to do some processing on the cells we have traversed. That is why I say these problems are solved with the DFS algorithm:





```java
// core logic of the DFS algorithm
void dfs(int[][] grid, int i, int j) {
    int m = grid.length, n = grid[0].length;
    if (i < 0 || j < 0 || i >= m || j >= n) {
        return;
    }
    if (grid[i][j] == 0) {
        return;
    }
    // mark each visited cell as 0
    grid[i][j] = 0;
    dfs(grid, i + 1, j);
    dfs(grid, i, j + 1);
    dfs(grid, i - 1, j);
    dfs(grid, i, j - 1);
}
```

![](https://labuladong.online/algo/images/island/5.jpg)



Okay, please savor the three simple examples above. Isn't it just as I said: dynamic programming focuses on whole "subtrees", backtracking focuses on the "branches" between nodes, and DFS focuses on individual "nodes".

With this groundwork, you can easily understand why the positions of "making a choice" and "undoing a choice" differ in backtracking and DFS code. Look at these two pieces of code:

```java
// DFS puts the logic of "making a choice" and "undoing a choice" outside the for loop
void dfs(Node root) {
    if (root == null) return;
    // make a choice
    print("enter node %s", root);
    for (Node child : root.children) {
        dfs(child);
    }
    // undo the choice
    print("leave node %s", root);
}

// backtracking puts the logic of "making a choice" and "undoing a choice" inside the for loop
void backtrack(Node root) {
    if (root == null) return;
    for (Node child : root.children) {
        // make a choice
        print("I'm on the branch from %s to %s", root, child);
        backtrack(child);
        // undo the choice
        print("I'll leave the branch from %s to %s", child, root);
    }
}
```

See? In backtracking you must put the logic of "making a choice" and "undoing a choice" inside the for loop. Otherwise, how would you get the two endpoints of a "branch"?

## Level-Order Traversal

Binary tree problems are mainly used to develop recursive thinking, while level-order traversal is iterative and relatively simple, so let's just go over the code framework here:

```java
// given the root node of a binary tree, traverse the binary tree in level order
void levelTraverse(TreeNode root) {
    if (root == null) return;
    Queue<TreeNode> q = new LinkedList<>();
    q.offer(root);

    // traverse each level of the binary tree from top to bottom
    while (!q.isEmpty()) {
        int sz = q.size();
        // traverse each node of the level from left to right
        for (int i = 0; i < sz; i++) {
            TreeNode cur = q.poll();
            // put the nodes of the next level into the queue
            if (cur.left != null) {
                q.offer(cur.left);
            }
            if (cur.right != null) {
                q.offer(cur.right);
            }
        }
    }
}
```

Here the while loop and the for loop handle the top-to-bottom and left-to-right traversal respectively:

![](https://labuladong.online/algo/images/dijkstra/1.jpeg)

The earlier article [BFS Algorithm Framework](https://labuladong.online/algo/essential-technique/bfs-framework/) is extended from the level-order traversal of binary trees. It is commonly used for the **shortest path** problem in unweighted graphs.

Of course, this framework can also be modified flexibly. When a problem doesn't need to record the level (number of steps), you can remove the for loop from the framework above. For example, the earlier article [Dijkstra's Algorithm](https://labuladong.online/algo/data-structure/dijkstra/), which computes shortest paths in weighted graphs, discusses the extension of the BFS algorithm in detail.

It is worth mentioning that some binary tree problems that clearly call for level-order traversal can also be solved with recursive traversal. This takes more technique and really tests your command of preorder, inorder, and postorder.

Alright, this article is long enough. Centered on the preorder, inorder, and postorder positions, it has thoroughly explained the various patterns in binary tree problems. How much you can actually apply depends on your own practice and thinking.

I hope you can explore as many solutions as possible. Once you fully grasp the principles of binary trees as a basic data structure, it will be easy to find leverage points on the road to other advanced algorithms, connect the circuits, and form a closed loop (insert doge emoji here).

Finally, [Binary Tree Recursion Practice](https://labuladong.online/algo/intro/binary-tree-practice/) will walk you step by step through applying the techniques described in this article.

## Answering Questions from the Comments

Let me say a few more words at the end about level-order traversal (and the [BFS Algorithm Framework](https://labuladong.online/algo/essential-technique/bfs-framework/) extended from it).

If you are familiar enough with binary trees, you can think of many ways to get the level-order traversal result through recursive functions, such as the following:

```java
class Solution {
    List<List<Integer>> res = new ArrayList<>();

    public List<List<Integer>> levelTraverse(TreeNode root) {
        if (root == null) {
            return res;
        }
        // treat root as level 0
        traverse(root, 0);
        return res;
    }

    void traverse(TreeNode root, int depth) {
        if (root == null) {
            return;
        }
        // preorder position, check whether nodes of level depth have already been stored
        if (res.size() <= depth) {
            // entering level depth for the first time
            res.add(new LinkedList<>());
        }
        // preorder position, add the value of the root node to level depth
        res.get(depth).add(root.val);
        traverse(root.left, depth + 1);
        traverse(root.right, depth + 1);
    }
}
```

Judging by the result, this approach does give the level-order traversal result, but in essence it is still a preorder traversal of the binary tree, that is, DFS thinking, rather than level-order traversal, that is, BFS thinking. This solution relies on the top-down, left-to-right order of preorder traversal to get the correct result.

**To put it abstractly, this solution is more like a left-to-right "column-order traversal" than a top-down "level-order traversal"**. So for scenarios like computing the minimum distance, this solution is completely equivalent to DFS and doesn't have the performance advantage of BFS.

An excellent reader also commented with the following approach to level-order traversal by recursion:

```java
class Solution {

    List<List<Integer>> res = new LinkedList<>();

    public List<List<Integer>> levelTraverse(TreeNode root) {
        if (root == null) {
            return res;
        }
        List<TreeNode> nodes = new LinkedList<>();
        nodes.add(root);
        traverse(nodes);
        return res;
    }

    void traverse(List<TreeNode> curLevelNodes) {
        // base case
        if (curLevelNodes.isEmpty()) {
            return;
        }
        // preorder position, compute the values of the current level and the node list of the next level
        List<Integer> nodeValues = new LinkedList<>();
        List<TreeNode> nextLevelNodes = new LinkedList<>();
        for (TreeNode node : curLevelNodes) {
            nodeValues.add(node.val);
            if (node.left != null) {
                nextLevelNodes.add(node.left);
            }
            if (node.right != null) {
                nextLevelNodes.add(node.right);
            }
        }
        // adding the result in the preorder position gives the top-down level-order traversal
        res.add(nodeValues);
        traverse(nextLevelNodes);
        // adding the result in the postorder position gives the bottom-up level-order traversal result
        // res.add(nodeValues);
    }
}
```

This `traverse` function looks a lot like a function that recursively traverses a singly linked list. It really just treats each level of the binary tree abstractly as a node of a singly linked list and traverses it.

Compared with the previous recursive solution, this one is a top-down "level-order traversal" and closer to the essence of BFS. You can take it as a recursive implementation of BFS to broaden your thinking.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Trie/Dictionary Tree/Prefix Tree Code Implementation](https://labuladong.online/algo/data-structure/trie-implement/)
 - [[Practice] Classic BFS Exercises II](https://labuladong.online/algo/problem-set/bfs-ii/)
 - [[Practice] Classic Binary Search Tree Examples I](https://labuladong.online/algo/problem-set/bst1/)
 - [[Practice] Classic Binary Search Tree Examples II](https://labuladong.online/algo/problem-set/bst2/)
 - [[Practice] Solve Problems with the Postorder Position I](https://labuladong.online/algo/problem-set/binary-tree-post-order-i/)
 - [[Practice] Solve Problems with the Postorder Position II](https://labuladong.online/algo/problem-set/binary-tree-post-order-ii/)
 - [[Practice] Solve Problems with the Postorder Position III](https://labuladong.online/algo/problem-set/binary-tree-post-order-iii/)
 - [[Practice] Solve Problems with Both Thinking Modes](https://labuladong.online/algo/problem-set/binary-tree-combine-two-view/)
 - [[Practice] More Hash Table Exercises](https://labuladong.online/algo/problem-set/hash-table/)
 - [[Practice] Classic Backtracking Exercises II](https://labuladong.online/algo/problem-set/backtrack-ii/)
 - [[Practice] Classic Backtracking Exercises III](https://labuladong.online/algo/problem-set/backtrack-iii/)
 - [[Practice] Solve Problems with "Divide and Conquer" Thinking I](https://labuladong.online/algo/problem-set/binary-tree-divide-i/)
 - [[Practice] Solve Problems with "Divide and Conquer" Thinking II](https://labuladong.online/algo/problem-set/binary-tree-divide-ii/)
 - [[Practice] Solve Problems with "Traversal" Thinking I](https://labuladong.online/algo/problem-set/binary-tree-traverse-i/)
 - [[Practice] Solve Problems with "Traversal" Thinking II](https://labuladong.online/algo/problem-set/binary-tree-traverse-ii/)
 - [[Practice] Solve Problems with "Traversal" Thinking III](https://labuladong.online/algo/problem-set/binary-tree-traverse-iii/)
 - [[Practice] Solve Problems with Level-Order Traversal I](https://labuladong.online/algo/problem-set/binary-tree-level-i/)
 - [[Practice] Solve Problems with Level-Order Traversal II](https://labuladong.online/algo/problem-set/binary-tree-level-ii/)
 - [One Method to Solve All LeetCode House Robber Problems](https://labuladong.online/algo/dynamic-programming/house-robber/)
 - [Solve All Island Problems in One Article](https://labuladong.online/algo/frequency-interview/island-dfs-summary/)
 - [Binary Search Tree in Action (Postorder)](https://labuladong.online/algo/data-structure/bst-part4/)
 - [Binary Tree in Action (Postorder)](https://labuladong.online/algo/data-structure/binary-tree-part3/)
 - [Binary Tree in Action (Serialization)](https://labuladong.online/algo/data-structure/serialize-and-deserialize-binary-tree/)
 - [Binary Tree in Action (Ideas)](https://labuladong.online/algo/data-structure/binary-tree-part1/)
 - [Binary Tree in Action (Construction)](https://labuladong.online/algo/data-structure/binary-tree-part2/)
 - [Recursive/Level-Order Traversal of Binary Trees](https://labuladong.online/algo/data-structure-basic/binary-tree-traverse-basic/)
 - [Divide and Conquer Algorithm Framework](https://labuladong.online/algo/essential-technique/divide-and-conquer/)
 - [Shifting Between Dynamic Programming and Backtracking Thinking](https://labuladong.online/algo/dynamic-programming/word-break/)
 - [Two Perspectives on Dynamic Programming Enumeration](https://labuladong.online/algo/dynamic-programming/two-views-of-dp/)
 - [Backtracking in Practice: Partitioning a Set](https://labuladong.online/algo/practice-in-action/partition-to-k-equal-sum-subsets/)
 - [Backtracking Algorithm for All Permutation/Combination/Subset Problems](https://labuladong.online/algo/essential-technique/permutation-combination-subset-all-in-one/)
 - [Backtracking Algorithm Framework](https://labuladong.online/algo/essential-technique/backtrack-framework/)
 - [The Framework Thinking for Learning Data Structures and Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/)
 - [Extension: Merge Sort Explained, with Applications](https://labuladong.online/algo/practice-in-action/merge-sort/)
 - [Extension: Quick Sort Explained, with Applications](https://labuladong.online/algo/practice-in-action/quick-sort/)
 - [Extension: Framework for Lowest Common Ancestor Problems](https://labuladong.online/algo/practice-in-action/lowest-common-ancestor-summary/)
 - [Extension: Iterative Binary Tree Traversal by Simulating Recursion with a Stack](https://labuladong.online/algo/data-structure/iterative-traversal-binary-tree/)
 - [Cycle Detection and Topological Sort Algorithms](https://labuladong.online/algo/data-structure/topological-sort/)
 - [The Ball-and-Box Model: Two Perspectives on Backtracking Enumeration](https://labuladong.online/algo/practice-in-action/two-views-of-backtrack/)
 - [Classic Dynamic Programming: Edit Distance](https://labuladong.online/algo/dynamic-programming/edit-distance/)
 - [Answers to Some Questions about Backtracking/DFS Algorithms](https://labuladong.online/algo/essential-technique/backtrack-vs-dfs/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [100. Same Tree](https://leetcode.com/problems/same-tree/?show=1) | [100. Same Tree](https://leetcode.cn/problems/same-tree/?show=1) | 🟢 |
| [1008. Construct Binary Search Tree from Preorder Traversal](https://leetcode.com/problems/construct-binary-search-tree-from-preorder-traversal/?show=1) | [1008. Construct Binary Search Tree from Preorder Traversal](https://leetcode.cn/problems/construct-binary-search-tree-from-preorder-traversal/?show=1) | 🟠 |
| [101. Symmetric Tree](https://leetcode.com/problems/symmetric-tree/?show=1) | [101. Symmetric Tree](https://leetcode.cn/problems/symmetric-tree/?show=1) | 🟢 |
| [1022. Sum of Root To Leaf Binary Numbers](https://leetcode.com/problems/sum-of-root-to-leaf-binary-numbers/?show=1) | [1022. Sum of Root To Leaf Binary Numbers](https://leetcode.cn/problems/sum-of-root-to-leaf-binary-numbers/?show=1) | 🟢 |
| [1026. Maximum Difference Between Node and Ancestor](https://leetcode.com/problems/maximum-difference-between-node-and-ancestor/?show=1) | [1026. Maximum Difference Between Node and Ancestor](https://leetcode.cn/problems/maximum-difference-between-node-and-ancestor/?show=1) | 🟠 |
| [108. Convert Sorted Array to Binary Search Tree](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/?show=1) | [108. Convert Sorted Array to Binary Search Tree](https://leetcode.cn/problems/convert-sorted-array-to-binary-search-tree/?show=1) | 🟢 |
| [1080. Insufficient Nodes in Root to Leaf Paths](https://leetcode.com/problems/insufficient-nodes-in-root-to-leaf-paths/?show=1) | [1080. Insufficient Nodes in Root to Leaf Paths](https://leetcode.cn/problems/insufficient-nodes-in-root-to-leaf-paths/?show=1) | 🟠 |
| [110. Balanced Binary Tree](https://leetcode.com/problems/balanced-binary-tree/?show=1) | [110. Balanced Binary Tree](https://leetcode.cn/problems/balanced-binary-tree/?show=1) | 🟢 |
| [111. Minimum Depth of Binary Tree](https://leetcode.com/problems/minimum-depth-of-binary-tree/?show=1) | [111. Minimum Depth of Binary Tree](https://leetcode.cn/problems/minimum-depth-of-binary-tree/?show=1) | 🟢 |
| [1110. Delete Nodes And Return Forest](https://leetcode.com/problems/delete-nodes-and-return-forest/?show=1) | [1110. Delete Nodes And Return Forest](https://leetcode.cn/problems/delete-nodes-and-return-forest/?show=1) | 🟠 |
| [1120. Maximum Average Subtree](https://leetcode.com/problems/maximum-average-subtree/?show=1)🔒 | [1120. Maximum Average Subtree](https://leetcode.cn/problems/maximum-average-subtree/?show=1)🔒 | 🟠 |
| [113. Path Sum II](https://leetcode.com/problems/path-sum-ii/?show=1) | [113. Path Sum II](https://leetcode.cn/problems/path-sum-ii/?show=1) | 🟠 |
| [114. Flatten Binary Tree to Linked List](https://leetcode.com/problems/flatten-binary-tree-to-linked-list/?show=1) | [114. Flatten Binary Tree to Linked List](https://leetcode.cn/problems/flatten-binary-tree-to-linked-list/?show=1) | 🟠 |
| [116. Populating Next Right Pointers in Each Node](https://leetcode.com/problems/populating-next-right-pointers-in-each-node/?show=1) | [116. Populating Next Right Pointers in Each Node](https://leetcode.cn/problems/populating-next-right-pointers-in-each-node/?show=1) | 🟠 |
| [124. Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/?show=1) | [124. Binary Tree Maximum Path Sum](https://leetcode.cn/problems/binary-tree-maximum-path-sum/?show=1) | 🔴 |
| [1245. Tree Diameter](https://leetcode.com/problems/tree-diameter/?show=1)🔒 | [1245. Tree Diameter](https://leetcode.cn/problems/tree-diameter/?show=1)🔒 | 🟠 |
| [1261. Find Elements in a Contaminated Binary Tree](https://leetcode.com/problems/find-elements-in-a-contaminated-binary-tree/?show=1) | [1261. Find Elements in a Contaminated Binary Tree](https://leetcode.cn/problems/find-elements-in-a-contaminated-binary-tree/?show=1) | 🟠 |
| [129. Sum Root to Leaf Numbers](https://leetcode.com/problems/sum-root-to-leaf-numbers/?show=1) | [129. Sum Root to Leaf Numbers](https://leetcode.cn/problems/sum-root-to-leaf-numbers/?show=1) | 🟠 |
| [1315. Sum of Nodes with Even-Valued Grandparent](https://leetcode.com/problems/sum-of-nodes-with-even-valued-grandparent/?show=1) | [1315. Sum of Nodes with Even-Valued Grandparent](https://leetcode.cn/problems/sum-of-nodes-with-even-valued-grandparent/?show=1) | 🟠 |
| [1325. Delete Leaves With a Given Value](https://leetcode.com/problems/delete-leaves-with-a-given-value/?show=1) | [1325. Delete Leaves With a Given Value](https://leetcode.cn/problems/delete-leaves-with-a-given-value/?show=1) | 🟠 |
| [1339. Maximum Product of Splitted Binary Tree](https://leetcode.com/problems/maximum-product-of-splitted-binary-tree/?show=1) | [1339. Maximum Product of Splitted Binary Tree](https://leetcode.cn/problems/maximum-product-of-splitted-binary-tree/?show=1) | 🟠 |
| [1367. Linked List in Binary Tree](https://leetcode.com/problems/linked-list-in-binary-tree/?show=1) | [1367. Linked List in Binary Tree](https://leetcode.cn/problems/linked-list-in-binary-tree/?show=1) | 🟠 |
| [1372. Longest ZigZag Path in a Binary Tree](https://leetcode.com/problems/longest-zigzag-path-in-a-binary-tree/?show=1) | [1372. Longest ZigZag Path in a Binary Tree](https://leetcode.cn/problems/longest-zigzag-path-in-a-binary-tree/?show=1) | 🟠 |
| [1373. Maximum Sum BST in Binary Tree](https://leetcode.com/problems/maximum-sum-bst-in-binary-tree/?show=1) | [1373. Maximum Sum BST in Binary Tree](https://leetcode.cn/problems/maximum-sum-bst-in-binary-tree/?show=1) | 🔴 |
| [1376. Time Needed to Inform All Employees](https://leetcode.com/problems/time-needed-to-inform-all-employees/?show=1) | [1376. Time Needed to Inform All Employees](https://leetcode.cn/problems/time-needed-to-inform-all-employees/?show=1) | 🟠 |
| [1379. Find a Corresponding Node of a Binary Tree in a Clone of That Tree](https://leetcode.com/problems/find-a-corresponding-node-of-a-binary-tree-in-a-clone-of-that-tree/?show=1) | [1379. Find a Corresponding Node of a Binary Tree in a Clone of That Tree](https://leetcode.cn/problems/find-a-corresponding-node-of-a-binary-tree-in-a-clone-of-that-tree/?show=1) | 🟢 |
| [1430. Check If a String Is a Valid Sequence from Root to Leaves Path in a Binary Tree](https://leetcode.com/problems/check-if-a-string-is-a-valid-sequence-from-root-to-leaves-path-in-a-binary-tree/?show=1)🔒 | [1430. Check If a String Is a Valid Sequence from Root to Leaves Path in a Binary Tree](https://leetcode.cn/problems/check-if-a-string-is-a-valid-sequence-from-root-to-leaves-path-in-a-binary-tree/?show=1)🔒 | 🟠 |
| [1443. Minimum Time to Collect All Apples in a Tree](https://leetcode.com/problems/minimum-time-to-collect-all-apples-in-a-tree/?show=1) | [1443. Minimum Time to Collect All Apples in a Tree](https://leetcode.cn/problems/minimum-time-to-collect-all-apples-in-a-tree/?show=1) | 🟠 |
| [1448. Count Good Nodes in Binary Tree](https://leetcode.com/problems/count-good-nodes-in-binary-tree/?show=1) | [1448. Count Good Nodes in Binary Tree](https://leetcode.cn/problems/count-good-nodes-in-binary-tree/?show=1) | 🟠 |
| [145. Binary Tree Postorder Traversal](https://leetcode.com/problems/binary-tree-postorder-traversal/?show=1) | [145. Binary Tree Postorder Traversal](https://leetcode.cn/problems/binary-tree-postorder-traversal/?show=1) | 🟢 |
| [1457. Pseudo-Palindromic Paths in a Binary Tree](https://leetcode.com/problems/pseudo-palindromic-paths-in-a-binary-tree/?show=1) | [1457. Pseudo-Palindromic Paths in a Binary Tree](https://leetcode.cn/problems/pseudo-palindromic-paths-in-a-binary-tree/?show=1) | 🟠 |
| [1469. Find All The Lonely Nodes](https://leetcode.com/problems/find-all-the-lonely-nodes/?show=1)🔒 | [1469. Find All The Lonely Nodes](https://leetcode.cn/problems/find-all-the-lonely-nodes/?show=1)🔒 | 🟢 |
| [1485. Clone Binary Tree With Random Pointer](https://leetcode.com/problems/clone-binary-tree-with-random-pointer/?show=1)🔒 | [1485. Clone Binary Tree With Random Pointer](https://leetcode.cn/problems/clone-binary-tree-with-random-pointer/?show=1)🔒 | 🟠 |
| [1490. Clone N-ary Tree](https://leetcode.com/problems/clone-n-ary-tree/?show=1)🔒 | [1490. Clone N-ary Tree](https://leetcode.cn/problems/clone-n-ary-tree/?show=1)🔒 | 🟠 |
| [1593. Split a String Into the Max Number of Unique Substrings](https://leetcode.com/problems/split-a-string-into-the-max-number-of-unique-substrings/?show=1) | [1593. Split a String Into the Max Number of Unique Substrings](https://leetcode.cn/problems/split-a-string-into-the-max-number-of-unique-substrings/?show=1) | 🟠 |
| [1602. Find Nearest Right Node in Binary Tree](https://leetcode.com/problems/find-nearest-right-node-in-binary-tree/?show=1)🔒 | [1602. Find Nearest Right Node in Binary Tree](https://leetcode.cn/problems/find-nearest-right-node-in-binary-tree/?show=1)🔒 | 🟠 |
| [1612. Check If Two Expression Trees are Equivalent](https://leetcode.com/problems/check-if-two-expression-trees-are-equivalent/?show=1)🔒 | [1612. Check If Two Expression Trees are Equivalent](https://leetcode.cn/problems/check-if-two-expression-trees-are-equivalent/?show=1)🔒 | 🟠 |
| [1740. Find Distance in a Binary Tree](https://leetcode.com/problems/find-distance-in-a-binary-tree/?show=1)🔒 | [1740. Find Distance in a Binary Tree](https://leetcode.cn/problems/find-distance-in-a-binary-tree/?show=1)🔒 | 🟠 |
| [2049. Count Nodes With the Highest Score](https://leetcode.com/problems/count-nodes-with-the-highest-score/?show=1) | [2049. Count Nodes With the Highest Score](https://leetcode.cn/problems/count-nodes-with-the-highest-score/?show=1) | 🟠 |
| [2096. Step-By-Step Directions From a Binary Tree Node to Another](https://leetcode.com/problems/step-by-step-directions-from-a-binary-tree-node-to-another/?show=1) | [2096. Step-By-Step Directions From a Binary Tree Node to Another](https://leetcode.cn/problems/step-by-step-directions-from-a-binary-tree-node-to-another/?show=1) | 🟠 |
| [226. Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/?show=1) | [226. Invert Binary Tree](https://leetcode.cn/problems/invert-binary-tree/?show=1) | 🟢 |
| [250. Count Univalue Subtrees](https://leetcode.com/problems/count-univalue-subtrees/?show=1)🔒 | [250. Count Univalue Subtrees](https://leetcode.cn/problems/count-univalue-subtrees/?show=1)🔒 | 🟠 |
| [254. Factor Combinations](https://leetcode.com/problems/factor-combinations/?show=1)🔒 | [254. Factor Combinations](https://leetcode.cn/problems/factor-combinations/?show=1)🔒 | 🟠 |
| [257. Binary Tree Paths](https://leetcode.com/problems/binary-tree-paths/?show=1) | [257. Binary Tree Paths](https://leetcode.cn/problems/binary-tree-paths/?show=1) | 🟢 |
| [267. Palindrome Permutation II](https://leetcode.com/problems/palindrome-permutation-ii/?show=1)🔒 | [267. Palindrome Permutation II](https://leetcode.cn/problems/palindrome-permutation-ii/?show=1)🔒 | 🟠 |
| [270. Closest Binary Search Tree Value](https://leetcode.com/problems/closest-binary-search-tree-value/?show=1)🔒 | [270. Closest Binary Search Tree Value](https://leetcode.cn/problems/closest-binary-search-tree-value/?show=1)🔒 | 🟢 |
| [294. Flip Game II](https://leetcode.com/problems/flip-game-ii/?show=1)🔒 | [294. Flip Game II](https://leetcode.cn/problems/flip-game-ii/?show=1)🔒 | 🟠 |
| [298. Binary Tree Longest Consecutive Sequence](https://leetcode.com/problems/binary-tree-longest-consecutive-sequence/?show=1)🔒 | [298. Binary Tree Longest Consecutive Sequence](https://leetcode.cn/problems/binary-tree-longest-consecutive-sequence/?show=1)🔒 | 🟠 |
| [332. Reconstruct Itinerary](https://leetcode.com/problems/reconstruct-itinerary/?show=1) | [332. Reconstruct Itinerary](https://leetcode.cn/problems/reconstruct-itinerary/?show=1) | 🔴 |
| [333. Largest BST Subtree](https://leetcode.com/problems/largest-bst-subtree/?show=1)🔒 | [333. Largest BST Subtree](https://leetcode.cn/problems/largest-bst-subtree/?show=1)🔒 | 🟠 |
| [339. Nested List Weight Sum](https://leetcode.com/problems/nested-list-weight-sum/?show=1)🔒 | [339. Nested List Weight Sum](https://leetcode.cn/problems/nested-list-weight-sum/?show=1)🔒 | 🟠 |
| [366. Find Leaves of Binary Tree](https://leetcode.com/problems/find-leaves-of-binary-tree/?show=1)🔒 | [366. Find Leaves of Binary Tree](https://leetcode.cn/problems/find-leaves-of-binary-tree/?show=1)🔒 | 🟠 |
| [386. Lexicographical Numbers](https://leetcode.com/problems/lexicographical-numbers/?show=1) | [386. Lexicographical Numbers](https://leetcode.cn/problems/lexicographical-numbers/?show=1) | 🟠 |
| [404. Sum of Left Leaves](https://leetcode.com/problems/sum-of-left-leaves/?show=1) | [404. Sum of Left Leaves](https://leetcode.cn/problems/sum-of-left-leaves/?show=1) | 🟢 |
| [426. Convert Binary Search Tree to Sorted Doubly Linked List](https://leetcode.com/problems/convert-binary-search-tree-to-sorted-doubly-linked-list/?show=1)🔒 | [426. Convert Binary Search Tree to Sorted Doubly Linked List](https://leetcode.cn/problems/convert-binary-search-tree-to-sorted-doubly-linked-list/?show=1)🔒 | 🟠 |
| [437. Path Sum III](https://leetcode.com/problems/path-sum-iii/?show=1) | [437. Path Sum III](https://leetcode.cn/problems/path-sum-iii/?show=1) | 🟠 |
| [501. Find Mode in Binary Search Tree](https://leetcode.com/problems/find-mode-in-binary-search-tree/?show=1) | [501. Find Mode in Binary Search Tree](https://leetcode.cn/problems/find-mode-in-binary-search-tree/?show=1) | 🟢 |
| [508. Most Frequent Subtree Sum](https://leetcode.com/problems/most-frequent-subtree-sum/?show=1) | [508. Most Frequent Subtree Sum](https://leetcode.cn/problems/most-frequent-subtree-sum/?show=1) | 🟠 |
| [513. Find Bottom Left Tree Value](https://leetcode.com/problems/find-bottom-left-tree-value/?show=1) | [513. Find Bottom Left Tree Value](https://leetcode.cn/problems/find-bottom-left-tree-value/?show=1) | 🟠 |
| [515. Find Largest Value in Each Tree Row](https://leetcode.com/problems/find-largest-value-in-each-tree-row/?show=1) | [515. Find Largest Value in Each Tree Row](https://leetcode.cn/problems/find-largest-value-in-each-tree-row/?show=1) | 🟠 |
| [530. Minimum Absolute Difference in BST](https://leetcode.com/problems/minimum-absolute-difference-in-bst/?show=1) | [530. Minimum Absolute Difference in BST](https://leetcode.cn/problems/minimum-absolute-difference-in-bst/?show=1) | 🟢 |
| [538. Convert BST to Greater Tree](https://leetcode.com/problems/convert-bst-to-greater-tree/?show=1) | [538. Convert BST to Greater Tree](https://leetcode.cn/problems/convert-bst-to-greater-tree/?show=1) | 🟠 |
| [549. Binary Tree Longest Consecutive Sequence II](https://leetcode.com/problems/binary-tree-longest-consecutive-sequence-ii/?show=1)🔒 | [549. Binary Tree Longest Consecutive Sequence II](https://leetcode.cn/problems/binary-tree-longest-consecutive-sequence-ii/?show=1)🔒 | 🟠 |
| [559. Maximum Depth of N-ary Tree](https://leetcode.com/problems/maximum-depth-of-n-ary-tree/?show=1) | [559. Maximum Depth of N-ary Tree](https://leetcode.cn/problems/maximum-depth-of-n-ary-tree/?show=1) | 🟢 |
| [563. Binary Tree Tilt](https://leetcode.com/problems/binary-tree-tilt/?show=1) | [563. Binary Tree Tilt](https://leetcode.cn/problems/binary-tree-tilt/?show=1) | 🟢 |
| [572. Subtree of Another Tree](https://leetcode.com/problems/subtree-of-another-tree/?show=1) | [572. Subtree of Another Tree](https://leetcode.cn/problems/subtree-of-another-tree/?show=1) | 🟢 |
| [582. Kill Process](https://leetcode.com/problems/kill-process/?show=1)🔒 | [582. Kill Process](https://leetcode.cn/problems/kill-process/?show=1)🔒 | 🟠 |
| [606. Construct String from Binary Tree](https://leetcode.com/problems/construct-string-from-binary-tree/?show=1) | [606. Construct String from Binary Tree](https://leetcode.cn/problems/construct-string-from-binary-tree/?show=1) | 🟢 |
| [617. Merge Two Binary Trees](https://leetcode.com/problems/merge-two-binary-trees/?show=1) | [617. Merge Two Binary Trees](https://leetcode.cn/problems/merge-two-binary-trees/?show=1) | 🟢 |
| [623. Add One Row to Tree](https://leetcode.com/problems/add-one-row-to-tree/?show=1) | [623. Add One Row to Tree](https://leetcode.cn/problems/add-one-row-to-tree/?show=1) | 🟠 |
| [654. Maximum Binary Tree](https://leetcode.com/problems/maximum-binary-tree/?show=1) | [654. Maximum Binary Tree](https://leetcode.cn/problems/maximum-binary-tree/?show=1) | 🟠 |
| [663. Equal Tree Partition](https://leetcode.com/problems/equal-tree-partition/?show=1)🔒 | [663. Equal Tree Partition](https://leetcode.cn/problems/equal-tree-partition/?show=1)🔒 | 🟠 |
| [666. Path Sum IV](https://leetcode.com/problems/path-sum-iv/?show=1)🔒 | [666. Path Sum IV](https://leetcode.cn/problems/path-sum-iv/?show=1)🔒 | 🟠 |
| [669. Trim a Binary Search Tree](https://leetcode.com/problems/trim-a-binary-search-tree/?show=1) | [669. Trim a Binary Search Tree](https://leetcode.cn/problems/trim-a-binary-search-tree/?show=1) | 🟠 |
| [671. Second Minimum Node In a Binary Tree](https://leetcode.com/problems/second-minimum-node-in-a-binary-tree/?show=1) | [671. Second Minimum Node In a Binary Tree](https://leetcode.cn/problems/second-minimum-node-in-a-binary-tree/?show=1) | 🟢 |
| [687. Longest Univalue Path](https://leetcode.com/problems/longest-univalue-path/?show=1) | [687. Longest Univalue Path](https://leetcode.cn/problems/longest-univalue-path/?show=1) | 🟠 |
| [776. Split BST](https://leetcode.com/problems/split-bst/?show=1)🔒 | [776. Split BST](https://leetcode.cn/problems/split-bst/?show=1)🔒 | 🟠 |
| [865. Smallest Subtree with all the Deepest Nodes](https://leetcode.com/problems/smallest-subtree-with-all-the-deepest-nodes/?show=1) | [865. Smallest Subtree with all the Deepest Nodes](https://leetcode.cn/problems/smallest-subtree-with-all-the-deepest-nodes/?show=1) | 🟠 |
| [894. All Possible Full Binary Trees](https://leetcode.com/problems/all-possible-full-binary-trees/?show=1) | [894. All Possible Full Binary Trees](https://leetcode.cn/problems/all-possible-full-binary-trees/?show=1) | 🟠 |
| [897. Increasing Order Search Tree](https://leetcode.com/problems/increasing-order-search-tree/?show=1) | [897. Increasing Order Search Tree](https://leetcode.cn/problems/increasing-order-search-tree/?show=1) | 🟢 |
| [938. Range Sum of BST](https://leetcode.com/problems/range-sum-of-bst/?show=1) | [938. Range Sum of BST](https://leetcode.cn/problems/range-sum-of-bst/?show=1) | 🟢 |
| [951. Flip Equivalent Binary Trees](https://leetcode.com/problems/flip-equivalent-binary-trees/?show=1) | [951. Flip Equivalent Binary Trees](https://leetcode.cn/problems/flip-equivalent-binary-trees/?show=1) | 🟠 |
| [965. Univalued Binary Tree](https://leetcode.com/problems/univalued-binary-tree/?show=1) | [965. Univalued Binary Tree](https://leetcode.cn/problems/univalued-binary-tree/?show=1) | 🟢 |
| [968. Binary Tree Cameras](https://leetcode.com/problems/binary-tree-cameras/?show=1) | [968. Binary Tree Cameras](https://leetcode.cn/problems/binary-tree-cameras/?show=1) | 🔴 |
| [971. Flip Binary Tree To Match Preorder Traversal](https://leetcode.com/problems/flip-binary-tree-to-match-preorder-traversal/?show=1) | [971. Flip Binary Tree To Match Preorder Traversal](https://leetcode.cn/problems/flip-binary-tree-to-match-preorder-traversal/?show=1) | 🟠 |
| [979. Distribute Coins in Binary Tree](https://leetcode.com/problems/distribute-coins-in-binary-tree/?show=1) | [979. Distribute Coins in Binary Tree](https://leetcode.cn/problems/distribute-coins-in-binary-tree/?show=1) | 🟠 |
| [987. Vertical Order Traversal of a Binary Tree](https://leetcode.com/problems/vertical-order-traversal-of-a-binary-tree/?show=1) | [987. Vertical Order Traversal of a Binary Tree](https://leetcode.cn/problems/vertical-order-traversal-of-a-binary-tree/?show=1) | 🔴 |
| [988. Smallest String Starting From Leaf](https://leetcode.com/problems/smallest-string-starting-from-leaf/?show=1) | [988. Smallest String Starting From Leaf](https://leetcode.cn/problems/smallest-string-starting-from-leaf/?show=1) | 🟠 |
| [99. Recover Binary Search Tree](https://leetcode.com/problems/recover-binary-search-tree/?show=1) | [99. Recover Binary Search Tree](https://leetcode.cn/problems/recover-binary-search-tree/?show=1) | 🟠 |
| [993. Cousins in Binary Tree](https://leetcode.com/problems/cousins-in-binary-tree/?show=1) | [993. Cousins in Binary Tree](https://leetcode.cn/problems/cousins-in-binary-tree/?show=1) | 🟢 |
| [998. Maximum Binary Tree II](https://leetcode.com/problems/maximum-binary-tree-ii/?show=1) | [998. Maximum Binary Tree II](https://leetcode.cn/problems/maximum-binary-tree-ii/?show=1) | 🟠 |
| - | [Sword Offer 06. Print a Linked List in Reverse Order](https://leetcode.cn/problems/cong-wei-dao-tou-da-yin-lian-biao-lcof/?show=1) | 🟢 |
| - | [Sword Offer 26. Substructure of a Tree](https://leetcode.cn/problems/shu-de-zi-jie-gou-lcof/?show=1) | 🟠 |
| - | [Sword Offer 27. Mirror of a Binary Tree](https://leetcode.cn/problems/er-cha-shu-de-jing-xiang-lcof/?show=1) | 🟢 |
| - | [Sword Offer 28. Symmetric Binary Tree](https://leetcode.cn/problems/dui-cheng-de-er-cha-shu-lcof/?show=1) | 🟢 |
| - | [Sword Offer 33. Verify Postorder Traversal Sequence of a Binary Search Tree](https://leetcode.cn/problems/er-cha-sou-suo-shu-de-hou-xu-bian-li-xu-lie-lcof/?show=1) | 🟠 |
| - | [Sword Offer 34. Paths in a Binary Tree with a Given Sum](https://leetcode.cn/problems/er-cha-shu-zhong-he-wei-mou-yi-zhi-de-lu-jing-lcof/?show=1) | 🟠 |
| - | [Sword Offer 36. Binary Search Tree and Doubly Linked List](https://leetcode.cn/problems/er-cha-sou-suo-shu-yu-shuang-xiang-lian-biao-lcof/?show=1) | 🟠 |
| - | [Sword Offer 55 - I. Depth of a Binary Tree](https://leetcode.cn/problems/er-cha-shu-de-shen-du-lcof/?show=1) | 🟢 |
| - | [Sword Offer 55 - II. Balanced Binary Tree](https://leetcode.cn/problems/ping-heng-er-cha-shu-lcof/?show=1) | 🟢 |
| - | [Sword Offer II 044. Largest Value in Each Level of a Binary Tree](https://leetcode.cn/problems/hPov7L/?show=1) | 🟠 |
| - | [Sword Offer II 045. Bottom Left Value of a Binary Tree](https://leetcode.cn/problems/LwUNpT/?show=1) | 🟠 |
| - | [Sword Offer II 049. Sum of Root to Leaf Path Numbers](https://leetcode.cn/problems/3Etpl5/?show=1) | 🟠 |
| - | [Sword Offer II 050. Sum of Nodes on Downward Paths](https://leetcode.cn/problems/6eUYwP/?show=1) | 🟠 |
| - | [Sword Offer II 051. Path with the Maximum Node Sum](https://leetcode.cn/problems/jC7MId/?show=1) | 🔴 |
| - | [Sword Offer II 052. Flatten a Binary Search Tree](https://leetcode.cn/problems/NYBBNL/?show=1) | 🟢 |
| - | [Sword Offer II 054. Sum of All Values Greater Than or Equal to the Node](https://leetcode.cn/problems/w6cpku/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)