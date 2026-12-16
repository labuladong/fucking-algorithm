# Binary Tree in Action (Ideas)



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [114. Flatten Binary Tree to Linked List](https://leetcode.com/problems/flatten-binary-tree-to-linked-list/) | [114. Flatten Binary Tree to Linked List](https://leetcode.cn/problems/flatten-binary-tree-to-linked-list/) | 🟠 |
| [116. Populating Next Right Pointers in Each Node](https://leetcode.com/problems/populating-next-right-pointers-in-each-node/) | [116. Populating Next Right Pointers in Each Node](https://leetcode.cn/problems/populating-next-right-pointers-in-each-node/) | 🟠 |
| [226. Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/) | [226. Invert Binary Tree](https://leetcode.cn/problems/invert-binary-tree/) | 🟢 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Binary Tree Basics](https://labuladong.online/algo/data-structure-basic/binary-tree-basic/)
> - [DFS/BFS Traversal of Binary Trees](https://labuladong.online/algo/data-structure-basic/binary-tree-traverse-basic/)
> - [Binary Tree Algorithms (Core Principles)](https://labuladong.online/algo/essential-technique/binary-tree-summary/)

> tip: this article has a video version: [Framework Thinking for Binary Trees/Recursion (Core Principles)](https://www.bilibili.com/video/BV1nG411x77H/). I suggest following my Bilibili account, where I walk you through these slightly difficult algorithm techniques in videos.



This article follows [Binary Tree in Action (Core Principles)](https://labuladong.online/algo/essential-technique/binary-tree-summary/). Let me first restate the general principles for solving binary tree problems summarized in that article:

> [!NOTE]
> There are two thinking modes for solving binary tree problems:
> 
> **1. Can you get the answer by traversing the binary tree once?** If so, use a `traverse` function together with external variables. This is the "traversal" thinking mode.
> 
> **2. Can you define a recursive function that derives the answer to the original problem from the answers to its subproblems (subtrees)?** If so, write out the definition of this recursive function and make full use of its return value. This is the "divide and conquer" thinking mode.
> 
> Whichever thinking mode you use, you need to consider:
> 
> **For a single binary tree node, what does it need to do, and when does it need to do it (preorder/inorder/postorder position)?** You don't need to worry about the other nodes. The recursive function will perform the same operation on all of them.

This article uses a few fairly simple problems as examples to help you practice applying these principles, and to understand the differences and connections between the "traversal" and the "divide and conquer" thinking modes.







## Problem 1. Invert Binary Tree

Let's start with a simple one. LeetCode problem 226 "Invert Binary Tree" gives you the root node `root` of a binary tree and asks you to mirror the whole tree. For example, the input binary tree is as follows:

```
     4
   /   \
  2     7
 / \   / \
1   3 6   9
```

The algorithm inverts the binary tree in place, so that the tree rooted at `root` becomes:

```
     4
   /   \
  7     2
 / \   / \
9   6 3   1
```

It's not hard to see that if we swap the left and right child nodes of every node in the binary tree, the final result is the completely inverted binary tree.

So now start silently reciting the general principles for solving binary tree problems:

**1. Can this problem be solved with the "traversal" thinking mode**?

Yes. I write a `traverse` function to traverse every node, and swap the left and right child nodes of each node.

If you single out one node, what does it need to do? It needs to swap its own left and right child nodes.

When does it need to do it? It seems that the preorder, inorder and postorder positions all work.

Putting it together, we can write the following solution code:

```java
class Solution {
    // main function
    public TreeNode invertTree(TreeNode root) {
        // traverse the binary tree and swap the child nodes of each node
        traverse(root);
        return root;
    }

    // binary tree traversal function
    void traverse(TreeNode root) {
        if (root == null) {
            return;
        }

        // *** preorder position ***
        // what each node needs to do is swap its left and right child nodes
        TreeNode tmp = root.left;
        root.left = root.right;
        root.right = tmp;

        // traversal framework: traverse the nodes of the left and right subtrees
        traverse(root.left);
        traverse(root.right);
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/tutorial/mydata-invert-tree/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌟 Code Visualization 🌟</strong>
</summary>
</details>
</a>
<hr/>



You can also move the preorder position code to the postorder position, but moving it directly to the inorder position won't work and needs slight modification. This should be easy to see, so I won't go into it.

By rights, this problem is already solved, but for comparison, let's keep thinking.

**2. Can this problem be solved with the "divide and conquer" thinking mode**?

Let's try to give the `invertTree` function a definition:

```java
// definition: invert the binary tree rooted at root and return the root node of the inverted binary tree
TreeNode invertTree(TreeNode root);
```

Then think: for a binary tree node `x`, when you execute `invertTree(x)`, what can you do with the definition of this recursive function?

I can first use `invertTree(x.left)` to invert the left subtree of `x`, then use `invertTree(x.right)` to invert the right subtree of `x`, and finally swap the left and right subtrees of `x`. This exactly completes the inversion of the whole binary tree rooted at `x`, that is, it fulfills the definition of `invertTree(x)`.

Here is the solution code directly:

```java
class Solution {
    // definition: invert the binary tree rooted at root and return the root node of the inverted binary tree
    public TreeNode invertTree(TreeNode root) {
        if (root == null) {
            return null;
        }
        // use the function definition to invert the left and right subtrees first
        TreeNode left = invertTree(root.left);
        TreeNode right = invertTree(root.right);

        // then swap the left and right child nodes
        root.left = right;
        root.right = left;

        // consistent with the definition: the binary tree rooted at root has been inverted, return root
        return root;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/tutorial/mydata-invert-tree2/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌈 Code Visualization 🌈</strong>
</summary>
</details>
</a>
<hr/>



The core of this "divide and conquer" idea is that you need to give the recursive function a suitable definition, and then use that definition to explain your code; if your logic is self-consistent, then your algorithm is correct.

OK, that's it for this problem. Both the "traversal" and the "divide and conquer" ideas can solve it. Let's look at the next problem.

## Problem 2. Populate the Right Pointers of Nodes

This is LeetCode problem 116 "Populating Next Right Pointers in Each Node". Let's look at the problem:





<Problem slug="populating-next-right-pointers-in-each-node" />

```java
// function signature
Node connect(Node root);
```

The problem asks you to connect all the nodes on each level of the binary tree with the `next` pointer:

![](https://labuladong.online/algo/images/binary-tree-i/1.png)

The problem also says that the input is a "perfect binary tree". Figuratively speaking, the whole binary tree is an equilateral triangle: except for the rightmost nodes, whose `next` pointers point to `null`, every other node has an adjacent node on its right.

How do we solve this problem? Let's silently recite the general principles for solving binary tree problems:

**1. Can this problem be solved with the "traversal" thinking mode**?

Obviously, yes.

What each node needs to do is also simple: just point its own `next` pointer to the node on its right.

Maybe you would imitate the previous problem and directly write the following code:

```java
// binary tree traversal function
void traverse(Node root) {
    if (root == null || root.left == null) {
        return;
    }
    // point the next pointer of the left child to the right child
    root.left.next = root.right;

    traverse(root.left);
    traverse(root.right);
}
```

However, this code actually has a big problem, because it can only connect two nodes with the same parent. Look at this figure again:

![](https://labuladong.online/algo/images/binary-tree-i/1.png)

Node 5 and node 6 do not belong to the same parent, so by the logic of this code they can't be connected, which doesn't meet the requirement. But where is the problem?

**The traditional `traverse` function traverses all the nodes of the binary tree, but what we want to traverse now is actually the "gaps" between two adjacent nodes**.

So we can abstract on top of the binary tree, and treat each box in the figure as a node:

![](https://labuladong.online/algo/images/binary-tree-i/3.png)

**This way, a binary tree is abstracted into a ternary tree, where each node of the ternary tree is two adjacent nodes of the original binary tree**.

Now we only need to implement a `traverse` function to traverse this ternary tree. What each "ternary tree node" needs to do is connect the two binary tree nodes inside it:

```java
class Solution {
    // main function
    public Node connect(Node root) {
        if (root == null) return null;
        // traverse the "ternary tree", connecting adjacent nodes
        traverse(root.left, root.right);
        return root;
    }

    // ternary tree traversal framework
    void traverse(Node node1, Node node2) {
        if (node1 == null || node2 == null) {
            return;
        }
        // *** preorder position ***
        // connect the two nodes passed in
        node1.next = node2;
        
        // connect two child nodes with the same parent
        traverse(node1.left, node1.right);
        traverse(node2.left, node2.right);
        // connect two child nodes across different parents
        traverse(node1.right, node2.left);
    }
}
```

This way, the `traverse` function traverses the whole "ternary tree" and connects all the adjacent binary tree nodes, which avoids the problem we had before and solves this problem perfectly.

**2. Can this problem be solved with the "divide and conquer" thinking mode**?

Hmm, there doesn't seem to be any particularly good idea, so this problem can't be solved with the "divide and conquer" thinking mode.

## Problem 3. Flatten a Binary Tree to a Linked List

This is LeetCode problem 114 "Flatten Binary Tree to Linked List". Let's look at the problem:





<Problem slug="flatten-binary-tree-to-linked-list" />

```java
// The function signature is as follows
void flatten(TreeNode root);
```

**1. Can this problem be solved with the "traversal" thinking mode**?

At first glance it seems possible: do a preorder traversal of the whole tree, and build a "linked list" while traversing:

```java
// dummy head node, dummy.right is the result
TreeNode dummy = new TreeNode(-1);
// pointer used to build the linked list
TreeNode p = dummy;

void traverse(TreeNode root) {
    if (root == null) {
        return;
    }
    // preorder position
    p.right = new TreeNode(root.val);
    p = p.right;

    traverse(root.left);
    traverse(root.right);
}
```

But note the signature of the `flatten` function: its return type is `void`, which means the problem wants us to flatten the binary tree into a linked list in place.

In that case, this problem can't be solved by simple binary tree traversal.

**2. Can this problem be solved with the "divide and conquer" thinking mode**?

Let's try to give the definition of the `flatten` function:

```java
// definition: given the node root, the binary tree rooted at root will be flattened into a linked list
void flatten(TreeNode root);
```

With this function definition, how do we flatten a tree into a linked list as the problem requires?

For a node `x`, we can perform the following steps:

1. First use `flatten(x.left)` and `flatten(x.right)` to flatten the left and right subtrees of `x`.

2. Attach the right subtree of `x` below the left subtree, then make the whole left subtree the right subtree.

![](https://labuladong.online/algo/images/binary-tree-i/2.jpeg)

This way, the whole binary tree rooted at `x` is flattened, which exactly fulfills the definition of `flatten(x)`.

Let's go straight to the code:

```java
class Solution {
    // definition: flatten the tree rooted at root into a linked list
    public void flatten(TreeNode root) {
        // base case
        if (root == null) return;
        
        // use the definition to flatten the left and right subtrees
        flatten(root.left);
        flatten(root.right);

        // *** postorder position ***
        // 1. the left and right subtrees have been flattened into a linked list
        TreeNode left = root.left;
        TreeNode right = root.right;
        
        // 2. make the left subtree the right subtree
        root.left = null;
        root.right = left;

        // 3. attach the original right subtree to the end of the current right subtree
        TreeNode p = root;
        while (p.right != null) {
            p = p.right;
        }
        p.right = right;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/flatten-binary-tree-to-linked-list/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🎃 Code Visualization 🎃</strong>
</summary>
</details>
</a>
<hr/>



You see, this is the charm of recursion. How does the `flatten` function flatten the left and right subtrees?

It's not easy to explain clearly, but as long as you know that this is the definition of `flatten` and use this definition to let each node do what it should do, the `flatten` function will work according to its definition.

At this point, this problem is solved too. The recursive idea in my earlier article [Reverse Nodes in k-Group](https://labuladong.online/algo/data-structure/reverse-linked-list-recursion/) is also somewhat similar to this problem.

Finally, to come full circle, let's write out the general principles for solving binary tree problems from memory once more.

There are two thinking modes for solving binary tree problems:

**1. Can you get the answer by traversing the binary tree once?** If so, use a `traverse` function together with external variables. This is the "traversal" thinking mode.

**2. Can you define a recursive function that derives the answer to the original problem from the answers to its subproblems (subtrees)?** If so, write out the definition of this recursive function and make full use of its return value. This is the "divide and conquer" thinking mode.

Whichever thinking mode you use, you need to consider:

**For a single binary tree node, what does it need to do, and when does it need to do it (preorder/inorder/postorder position)?** You don't need to worry about the other nodes. The recursive function will perform the same operation on all of them.

I hope you can think them over carefully and apply them to all binary tree problems.

That's all for this article. For more classic binary tree exercises and training in recursive thinking, see the [Recursion Practice](https://labuladong.online/algo/intro/binary-tree-practice/) in the binary tree chapter.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [[Practice] Solve Problems with Both Thinking Modes](https://labuladong.online/algo/problem-set/binary-tree-combine-two-view/)
 - [[Practice] Solve Problems with "Traversal" Thinking I](https://labuladong.online/algo/problem-set/binary-tree-traverse-i/)
 - [[Practice] Solve Problems with "Traversal" Thinking II](https://labuladong.online/algo/problem-set/binary-tree-traverse-ii/)
 - [[Practice] Solve Problems with "Traversal" Thinking III](https://labuladong.online/algo/problem-set/binary-tree-traverse-iii/)
 - [Binary Search Tree in Action (Construction)](https://labuladong.online/algo/data-structure/bst-part3/)
 - [Binary Search Tree in Action (Properties)](https://labuladong.online/algo/data-structure/bst-part1/)
 - [Binary Tree in Action (Construction)](https://labuladong.online/algo/data-structure/binary-tree-part2/)
 - [Divide and Conquer Algorithm Framework](https://labuladong.online/algo/essential-technique/divide-and-conquer/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| - | [Sword Offer 26. Substructure of a Tree](https://leetcode.cn/problems/shu-de-zi-jie-gou-lcof/?show=1) | 🟠 |
| - | [Sword Offer 27. Mirror of a Binary Tree](https://leetcode.cn/problems/er-cha-shu-de-jing-xiang-lcof/?show=1) | 🟢 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)