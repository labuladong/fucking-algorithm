# Binary Search Tree in Action (Basic Operations)



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [450. Delete Node in a BST](https://leetcode.com/problems/delete-node-in-a-bst/) | [450. Delete Node in a BST](https://leetcode.cn/problems/delete-node-in-a-bst/) | 🟠 |
| [700. Search in a Binary Search Tree](https://leetcode.com/problems/search-in-a-binary-search-tree/) | [700. Search in a Binary Search Tree](https://leetcode.cn/problems/search-in-a-binary-search-tree/) | 🟢 |
| [701. Insert into a Binary Search Tree](https://leetcode.com/problems/insert-into-a-binary-search-tree/) | [701. Insert into a Binary Search Tree](https://leetcode.cn/problems/insert-into-a-binary-search-tree/) | 🟠 |
| [98. Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/) | [98. Validate Binary Search Tree](https://leetcode.cn/problems/validate-binary-search-tree/) | 🟠 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Binary Tree Basics](https://labuladong.online/algo/data-structure-basic/binary-tree-basic/)
> - [DFS/BFS Traversal of Binary Trees](https://labuladong.online/algo/data-structure-basic/binary-tree-traverse-basic/)

The earlier article [Binary Search Tree in Action (Properties)](https://labuladong.online/algo/data-structure/bst-part1/) introduced the basic properties of BST, and used the property that "the inorder traversal of a binary search tree is sorted" to solve several problems. This article implements the basic operations of BST: checking the validity of a BST, insertion, deletion and search. Among them, "deletion" and "checking validity" are slightly more complex.

The basic operations of BST mainly rely on the "left smaller, right larger" property, which lets us do something like binary search in a binary tree, so finding an element is very efficient. For example, below is a valid binary tree:

![](https://labuladong.online/algo/images/bst/0.png)

For BST problems, you may often see code logic like this:

```java
void BST(TreeNode root, int target) {
    if (root.val == target)
        // target found, do something
    if (root.val < target) 
        BST(root.right, target);
    if (root.val > target)
        BST(root.left, target);
}
```

This code framework is actually much like the binary tree traversal framework. It simply makes use of the "left smaller, right larger" property of BST. Next let's see how the basic operations of the BST structure are implemented.

## 1. Check the Validity of a BST

LeetCode problem 98 "Validate Binary Search Tree" asks you to determine whether the input BST is valid:

<Problem slug="validate-binary-search-tree" />

Careful, there is a pitfall here. By the "left smaller, right larger" property of BST, to determine whether it is a valid BST node, doesn't each node just need to compare itself with its left and right children? It seems the code should be written like this:

```java
boolean isValidBST(TreeNode root) {
    if (root == null) return true;
    // the left of root should be smaller
    if (root.left != null && root.left.val >= root.val)
        return false;
    // the right of root should be larger
    if (root.right != null && root.right.val <= root.val)
        return false;

    return isValidBST(root.left)
        && isValidBST(root.right);
}
```

But this algorithm is wrong. Each node of a BST should be smaller than **all** the nodes in its right subtree. The binary tree below is obviously not a BST, because there is a node 6 in the right subtree of node 10, but our algorithm would judge it to be a valid BST:

![](https://labuladong.online/algo/images/bst/假BST.png)

**The reason for the error is that, for each node `root`, the code only checks whether its left and right child nodes follow the "left smaller, right larger" rule; but according to the definition of BST, the entire left subtree of `root` must be smaller than `root.val`, and the entire right subtree must be larger than `root.val`**.

The problem is that a node `root` can only take care of its own left and right child nodes, so how do we pass the constraint of `root` on to the left and right subtrees? See the correct code:

```java
class Solution {
    public boolean isValidBST(TreeNode root) {
        return _isValidBST(root, null, null);
    }

    // definition: this function returns whether all nodes of the subtree rooted at root satisfy max.val > root.val > min.val
    public boolean _isValidBST(TreeNode root, TreeNode min, TreeNode max) {
        // base case
        if (root == null) return true;
        // if root.val does not meet the limits of max and min, it is not a valid BST
        if (min != null && root.val <= min.val) return false;
        if (max != null && root.val >= max.val) return false;
        // by definition, limit the maximum value of the left subtree to root.val, and the minimum value of the right subtree to root.val
        return _isValidBST(root.left, min, root) 
            && _isValidBST(root.right, root, max);
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/validate-binary-search-tree/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🎃 Code Visualization 🎃</strong>
</summary>
</details>
</a>
<hr/>



By using a helper function, we extend the function's parameter list and carry extra information in the parameters, passing this constraint on to all the nodes of the subtrees. This is also a little trick in binary tree algorithms.

## Search for an Element in a BST

LeetCode problem 700 "Search in a Binary Search Tree" asks you to search for the node with value `target` in a BST. The function signature is as follows:

```java
TreeNode searchBST(TreeNode root, int target);
```

If you are searching in an ordinary binary tree, you can write the code like this:

```java
TreeNode searchBST(TreeNode root, int target) {
    if (root == null) return null;
    if (root.val == target) return root;
    // if the current node is not the target, recursively search the left and right subtrees
    TreeNode left = searchBST(root.left, target);
    TreeNode right = searchBST(root.right, target);

    return left != null ? left : right;
}
```

This is completely correct, but this code is equivalent to enumerating all the nodes and applies to any binary tree. So how do we make full use of the special nature of BST and the "left smaller, right larger" property?

It's simple. We actually don't need to recursively search both sides. Similar to the idea of binary search, by comparing `target` with `root.val`, we can rule out one side. Let's slightly modify the idea above:

```java
TreeNode searchBST(TreeNode root, int target) {
    if (root == null) {
        return null;
    }
    // search in the left subtree
    if (root.val > target) {
        return searchBST(root.left, target);
    }
    // search in the right subtree
    if (root.val < target) {
        return searchBST(root.right, target);
    }
    // the current node is the target value
    return root;
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/search-in-a-binary-search-tree/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>👾 Code Visualization 👾</strong>
</summary>
</details>
</a>
<hr/>



## Insert a Number into a BST

Operations on data structures are nothing more than traversal + access. Traversal is "finding", and access is "modifying". For this specific problem, inserting a number means first finding the insertion position and then performing the insertion.

Because a BST generally has no nodes with duplicate values, we generally don't insert a value that already exists into a BST. **The code below all assumes that no existing value will be inserted into the BST**.

In the previous problem, we summarized the traversal framework for BST, which solves the "finding" part. Just apply the framework and add the "modifying" operation.

**Once "modifying" is involved, it is similar to the binary tree construction problem: the function must return the `TreeNode` type, and the return values of the recursive calls must be received**.

LeetCode problem 701 "Insert into a Binary Search Tree" is exactly this problem:

<Problem slug="insert-into-a-binary-search-tree" />

Let's go straight to the solution code. You can use the comments and the visualization panel to help you understand it:

```java
class Solution {
    public TreeNode insertIntoBST(TreeNode root, int val) {
        if (root == null) {
            // found an empty position, insert the new node
            return new TreeNode(val);
        }

        // find the insertion position in the right subtree
        if (root.val < val) {
            root.right = insertIntoBST(root.right, val);
        }
        // find the insertion position in the left subtree
        if (root.val > val) {
            root.left = insertIntoBST(root.left, val);
        }
        // return root; the upper recursion will receive the return value as a child node
        return root;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/insert-into-a-binary-search-tree/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌈 Code Visualization 🌈</strong>
</summary>
</details>
</a>
<hr/>



## 3. Delete a Number from a BST

LeetCode problem 450 "Delete Node in a BST" asks you to delete a node with value `key` from a BST:

<Problem slug="delete-node-in-a-bst" />

This problem is slightly more complex. Similar to insertion, first "find" and then "modify". Let's write the framework first:

```java
TreeNode deleteNode(TreeNode root, int key) {
    if (root.val == key) {
        // found it, delete
    } else if (root.val > key) {
        // search in the left subtree
        root.left = deleteNode(root.left, key);
    } else if (root.val < key) {
        // search in the right subtree
        root.right = deleteNode(root.right, key);
    }
    return root;
}
```

Once the target node is found, say node `A`, how to delete it is the difficult part, because we can't break the properties of the BST while deleting the node. There are three cases, illustrated with figures.

**Case 1**: `A` happens to be a leaf node, with both child nodes empty, so it can drop dead on the spot.





![](https://labuladong.online/algo/images/bst/bst_deletion_case_1.png)

```java
if (root.left == null && root.right == null)
    return null;
```



**Case 2**: `A` has only one non-empty child node, so it needs to let this child take its place.





![](https://labuladong.online/algo/images/bst/bst_deletion_case_2.png)

```java
// after ruling out case 1
if (root.left == null) return root.right;
if (root.right == null) return root.left;
```



**Case 3**: `A` has two child nodes, which is troublesome. To avoid breaking the properties of the BST, `A` must find the largest node in the left subtree or the smallest node in the right subtree to take its place. We will explain using the second way.





![](https://labuladong.online/algo/images/bst/bst_deletion_case_3.png)

```java
if (root.left != null && root.right != null) {
    // find the smallest node in the right subtree
    TreeNode minNode = getMin(root.right);
    // change root to minNode
    root.val = minNode.val;
    // then go delete minNode
    root.right = deleteNode(root.right, minNode.val);
}
```



All three cases have been analyzed. Fill them into the framework and simplify the code:

```java
class Solution {
    public TreeNode deleteNode(TreeNode root, int key) {
        if (root == null) return null;
        if (root.val == key) {
            // these two ifs handle both case 1 and case 2 correctly
            if (root.left == null) return root.right;
            if (root.right == null) return root.left;
            // handle case 3
            // get the smallest node in the right subtree
            TreeNode minNode = getMin(root.right);
            // delete the smallest node in the right subtree
            root.right = deleteNode(root.right, minNode.val);
            // replace the root node with the smallest node in the right subtree
            minNode.left = root.left;
            minNode.right = root.right;
            root = minNode;
        } else if (root.val > key) {
            root.left = deleteNode(root.left, key);
        } else if (root.val < key) {
            root.right = deleteNode(root.right, key);
        }
        return root;
    }

    TreeNode getMin(TreeNode node) {
        // the leftmost node of a BST is the smallest
        while (node.left != null) node = node.left;
        return node;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/delete-node-in-a-bst/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🥳 Code Visualization 🥳</strong>
</summary>
</details>
</a>
<hr/>



This completes the deletion operation. Note that when handling case 3, the code above swaps the two nodes `root` and `minNode` through a series of slightly complex linked-list-like operations:





```java
// handle case 3
// get the smallest node in the right subtree
TreeNode minNode = getMin(root.right);
// delete the smallest node in the right subtree
root.right = deleteNode(root.right, minNode.val);
// replace the root node with the smallest node in the right subtree
minNode.left = root.left;
minNode.right = root.right;
root = minNode;
```



Some readers may wonder: why is replacing the `root` node so troublesome? Can't we just change the `val` field? It also looks simpler and easier to understand:





```java
// handle case 3
// get the smallest node in the right subtree
TreeNode minNode = getMin(root.right);
// delete the smallest node in the right subtree
root.right = deleteNode(root.right, minNode.val);
// replace the root node with the smallest node in the right subtree
root.val = minNode.val;
```



For this algorithm problem alone, that's fine, but doing so is not perfect. We generally don't swap nodes by modifying the values inside them. Because in real applications, the data field inside a BST node is user-defined and can be very complex, while the BST as a data structure (a mere tool) should have its operations decoupled from the data field stored inside. So we prefer to use pointer operations to swap nodes, with no need to care about the internal data at all.

Finally, a brief summary. Through this article, we have summarized the following techniques:

1. If the current node has an overall effect on the child nodes below it, you can extend the parameter list through a helper function and pass information via the parameters.

2. Master the insert, delete, search and update methods of BST.

3. When modifying a data structure recursively, you need to receive the return values of the recursive calls and return the modified node.

That's all for this article. For more classic binary tree exercises and training in recursive thinking, see the [Recursion Practice](https://labuladong.online/algo/problem-set/bst1/) in the binary tree chapter.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Trie/Dictionary Tree/Prefix Tree Code Implementation](https://labuladong.online/algo/data-structure/trie-implement/)
 - [[Practice] Classic Binary Search Tree Examples II](https://labuladong.online/algo/problem-set/bst2/)
 - [Binary Search Tree in Action (Postorder)](https://labuladong.online/algo/data-structure/bst-part4/)
 - [Binary Search Tree in Action (Construction)](https://labuladong.online/algo/data-structure/bst-part3/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| - | [Sword Offer 33. Verify Postorder Traversal Sequence of a Binary Search Tree](https://leetcode.cn/problems/er-cha-sou-suo-shu-de-hou-xu-bian-li-xu-lie-lcof/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)