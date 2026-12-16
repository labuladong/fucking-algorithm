# Binary Search Tree in Action (Properties)



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [1038. Binary Search Tree to Greater Sum Tree](https://leetcode.com/problems/binary-search-tree-to-greater-sum-tree/) | [1038. Binary Search Tree to Greater Sum Tree](https://leetcode.cn/problems/binary-search-tree-to-greater-sum-tree/) | 🟠 |
| [230. Kth Smallest Element in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) | [230. Kth Smallest Element in a BST](https://leetcode.cn/problems/kth-smallest-element-in-a-bst/) | 🟠 |
| [538. Convert BST to Greater Tree](https://leetcode.com/problems/convert-bst-to-greater-tree/) | [538. Convert BST to Greater Tree](https://leetcode.cn/problems/convert-bst-to-greater-tree/) | 🟠 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Binary Tree Basics](https://labuladong.online/algo/data-structure-basic/binary-tree-basic/)
> - [DFS/BFS Traversal of Binary Trees](https://labuladong.online/algo/data-structure-basic/binary-tree-traverse-basic/)

My step-by-step binary tree series already includes the [Thinking](https://labuladong.online/algo/data-structure/binary-tree-part1/), [Construction](https://labuladong.online/algo/data-structure/binary-tree-part2/), [Postorder](https://labuladong.online/algo/data-structure/binary-tree-part3/) and [Serialization](https://labuladong.online/algo/data-structure/serialize-and-deserialize-binary-tree/) articles.

Today we start the series on the Binary Search Tree (BST for short below) and work through BST problems step by step.

First, you should all be familiar with the properties of a BST (see [Binary Tree Basics](https://labuladong.online/algo/data-structure-basic/binary-tree-basic/) in the fundamentals chapter for details):

1. For every node `node` in a BST, the values of the nodes in its left subtree are all smaller than the value of `node`, and the values of the nodes in its right subtree are all larger.

2. For every node `node` in a BST, its left subtree and right subtree are both BSTs.

Binary search trees are not complicated, but I think they can be considered half of the whole field of data structures. Data structures built directly on the BST include AVL trees, red-black trees and so on, which are self-balancing and can add, delete, search and update with logN efficiency. Structures such as B+ trees and segment trees are also designed based on the idea of the BST.

**From the perspective of solving algorithm problems, besides its definition, a BST has another important property: the inorder traversal of a BST is sorted (in ascending order)**.

In other words, given a BST as input, the following code prints the value of every node in the BST in ascending order:

```java
void traverse(TreeNode root) {
    if (root == null) return;
    traverse(root.left);
    // inorder position
    print(root.val);
    traverse(root.right);
}
```

Based on this property, let's work on two algorithm problems.

## Finding the Kth Smallest Element

This is LeetCode problem 230 "Kth Smallest Element in a BST". Let's look at the problem:

<Problem slug="kth-smallest-element-in-a-bst" />

This is a common need. A direct idea is to sort in ascending order and then find the `k`-th element. The inorder traversal of a BST is in fact the result of sorting in ascending order, so finding the `k`-th element is certainly not difficult.

Following this idea, we can write the code directly:

```java
class Solution {
    int kthSmallest(TreeNode root, int k) {
        // use the inorder traversal property of BST
        traverse(root, k);
        return res;
    }

    // record the result
    int res = 0;
    // record the rank of the current element
    int rank = 0;
    void traverse(TreeNode root, int k) {
        if (root == null) {
            return;
        }
        traverse(root.left, k);

        // inorder position
        rank++;
        if (k == rank) {
            // found the k-th smallest element
            res = root.val;
            return;
        }

        traverse(root.right, k);
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/kth-smallest-element-in-a-bst/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🍭 Code Visualization 🍭</strong>
</summary>
</details>
</a>
<hr/>



This problem is done. However, there is a bit more to say, because this solution is not the most efficient one; it just happens to suit this problem.

The earlier article [Efficiently Finding the Median of a Data Stream](https://labuladong.online/algo/practice-in-action/find-median-from-data-stream/) already mentioned today's problem:

> [!NOTE]
> If you were asked to implement a method `select(int k)` that finds the element with a given rank in a binary search tree, how would you design it?

If we follow the method just described and use the property that "the inorder traversal of a BST is the result of sorting in ascending order", every search for the `k`-th smallest element requires an inorder traversal. The worst-case time complexity is $O(N)$, where `N` is the number of nodes in the BST.

Keep in mind that the properties of a BST are really awesome. Improved self-balancing BSTs like red-black trees add, delete, search and update in $O(logN)$. Taking $O(N)$ time just to find the `k`-th smallest element is a bit inefficient.

So the best algorithm for finding the `k`-th smallest element must also have logarithmic complexity, but this depends on how much information the BST nodes record.

Let's think about why BST operations are so efficient. Take searching for an element: the root reason a BST can find it in logarithmic time lies in the definition of a BST, where the left subtree is smaller and the right subtree is larger. So each node can compare its own value to decide whether to search for the target in the left or the right subtree, which avoids traversing the whole tree and achieves logarithmic complexity.

Back to this problem: to find the `k`-th smallest element, or in other words the element with rank `k`, with logarithmic complexity, the key is also that each node must know its own rank.

For example, if you ask me to find the element with rank `k`, and the current node knows that its own rank is `m`, then I can compare `m` and `k`:

1. If `m == k`, we have obviously found the `k`-th element, so just return the current node.

2. If `k < m`, the element with rank `k` is in the left subtree, so we can search for the `k`-th element in the left subtree.

3. If `k > m`, the element with rank `k` is in the right subtree, so we can search for the `k - m - 1`-th element in the right subtree.

This reduces the time complexity to $O(logN)$.

So how do we let each node know its own rank?

As we said before, we need to maintain extra information in the binary tree nodes. **Each node needs to record how many nodes there are in the binary tree rooted at itself**.

In other words, the fields in our `TreeNode` should be as follows:

```java
class TreeNode {
    int val;
    // total number of nodes in the tree rooted at this node
    int size;
    TreeNode left;
    TreeNode right;
}
```

With the `size` field, plus the property that a BST is smaller on the left and larger on the right, for each node `node` we can derive the rank of `node` from `node.left`, which gives the logarithmic algorithm we just mentioned.

Of course, the `size` field must be maintained correctly when elements are added or deleted. The `TreeNode` provided by LeetCode has no `size` field, so for this problem we can only rely on the inorder traversal property of the BST. But the optimization idea above is a common BST operation, and it is still worth understanding.

## Converting a BST to a Greater Tree

LeetCode problems 538 and 1038 are both this problem, exactly the same, so you can do them together. Let's look at the problem:

<Problem slug="convert-bst-to-greater-tree" />

The problem should not be hard to understand. Take node 5 in the picture: when converting to the Greater Tree, the nodes greater than 5 are 6, 7 and 8, and adding 5 itself, the value of this node in the Greater Tree should be 5+6+7+8=26.

We need to convert the BST to a Greater Tree. The function signature is as follows:

```java
TreeNode convertBST(TreeNode root)
```

Following the general approach to binary trees, we need to think about what each node should do, but it's hard to come up with any idea for this problem.

In a BST, every node is smaller on the left and larger on the right, which seems to be useful information. Since the accumulated sum is the sum of all elements greater than or equal to the current value, wouldn't it work if each node computed the sum of its right subtree?

It wouldn't. For a given node, the right subtree does contain elements larger than it, but the problem is that its parent may also be larger than it. There's no way to tell, and we have no pointer to the parent node, so the general approach to binary trees doesn't work here.

**This road is blocked, so let's try another idea, still using the inorder traversal property of the BST**.

We just said that the inorder traversal code of a BST prints the node values in ascending order. What if I want to print the node values in descending order?

Simple. Just change the order of recursion: traverse the right subtree first, then the left subtree:

```java
void traverse(TreeNode root) {
    if (root == null) return;
    // recursively traverse the right subtree first
    traverse(root.right);
    // inorder position
    print(root.val);
    // then recursively traverse the left subtree
    traverse(root.left);
}
```

**This code prints the values of BST nodes in descending order. If we maintain an external accumulator variable `sum` and assign `sum` to every node in the BST, haven't we converted the BST to a Greater Tree**?

The code makes it clear:

```java
class Solution {
    TreeNode convertBST(TreeNode root) {
        traverse(root);
        return root;
    }

    // record the cumulative sum
    int sum = 0;
    void traverse(TreeNode root) {
        if (root == null) {
            return;
        }
        traverse(root.right);
        // maintain the cumulative sum
        sum += root.val;
        // convert the BST into a Greater Tree
        root.val = sum;
        traverse(root.left);
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/convert-bst-to-greater-tree/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🥳 Code Visualization 🥳</strong>
</summary>
</details>
</a>
<hr/>



This problem is solved. The core is still the inorder traversal property of the BST; we just changed the order of recursion to traverse the element values of the BST in descending order, which fits the problem's requirement for a Greater Tree.

To sum up briefly: for BST problems, you either use the smaller-left, larger-right property of the BST to improve efficiency, or use the inorder traversal property to meet the problem's requirements. That's about all there is to it.

That's it for this article. For more classic binary tree exercises and training in recursive thinking, see the [exercises section](https://labuladong.online/algo/problem-set/bst1/) in the binary tree chapter.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [[Practice] Classic Binary Search Tree Examples I](https://labuladong.online/algo/problem-set/bst1/)
 - [Binary Search Tree in Action (Basic Operations)](https://labuladong.online/algo/data-structure/bst-part2/)
 - [Binary Search Tree in Action (Construction)](https://labuladong.online/algo/data-structure/bst-part3/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| - | [Sword Offer II 054. Sum of All Values Greater Than or Equal to the Node](https://leetcode.cn/problems/w6cpku/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)