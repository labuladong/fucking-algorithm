# Binary Tree in Action (Construction)



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [105. Construct Binary Tree from Preorder and Inorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) | [105. Construct Binary Tree from Preorder and Inorder Traversal](https://leetcode.cn/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) | 🟠 |
| [106. Construct Binary Tree from Inorder and Postorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-inorder-and-postorder-traversal/) | [106. Construct Binary Tree from Inorder and Postorder Traversal](https://leetcode.cn/problems/construct-binary-tree-from-inorder-and-postorder-traversal/) | 🟠 |
| [654. Maximum Binary Tree](https://leetcode.com/problems/maximum-binary-tree/) | [654. Maximum Binary Tree](https://leetcode.cn/problems/maximum-binary-tree/) | 🟠 |
| [889. Construct Binary Tree from Preorder and Postorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-postorder-traversal/) | [889. Construct Binary Tree from Preorder and Postorder Traversal](https://leetcode.cn/problems/construct-binary-tree-from-preorder-and-postorder-traversal/) | 🟠 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Binary Tree Basics](https://labuladong.online/algo/data-structure-basic/binary-tree-basic/)
> - [DFS/BFS Traversal of Binary Trees](https://labuladong.online/algo/data-structure-basic/binary-tree-traverse-basic/)
> - [Binary Tree Algorithms (Core Principles)](https://labuladong.online/algo/essential-technique/binary-tree-summary/)

This article is the second one following [Binary Tree Algorithms (Core Principles)](https://labuladong.online/algo/essential-technique/binary-tree-summary/). Let me first restate the general guideline for solving binary tree problems summarized in that earlier article:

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

The first article [Binary Tree in Action (Ideas)](https://labuladong.online/algo/data-structure/binary-tree-part1/) covered the two ways of thinking, "traversal" and "divide and conquer". This article covers binary tree construction problems.

**Binary tree construction problems generally use the "divide and conquer" idea: construct the whole tree = root node + construct the left subtree + construct the right subtree**.

Let's go straight to the problems.

## Construct the Maximum Binary Tree

Let's start with a simple one. This is LeetCode problem 654, "Maximum Binary Tree":





<Problem slug="maximum-binary-tree" />

```java
// The function signature is as follows
TreeNode constructMaximumBinaryTree(int[] nums);
```

Every binary tree node can be regarded as the root of a subtree. For the root node, the first thing to do is of course to find a way to construct itself, and then find a way to construct its left and right subtrees.

So we need to traverse the array to find the maximum value `maxVal`, and thus create the root node `root`. Then we recursively build from the array to the left of `maxVal` and the array to its right, as the left and right subtrees of `root`.

Following the example given in the problem, the input array is `[3,2,1,6,0,5]`. For the root node of the whole tree, this is actually what it does:

```java
TreeNode constructMaximumBinaryTree([3,2,1,6,0,5]) {
    // find the maximum value in the array
    TreeNode root = new TreeNode(6);
    // recursively construct the left and right subtrees
    root.left = constructMaximumBinaryTree([3,2,1]);
    root.right = constructMaximumBinaryTree([0,5]);
    return root;
}

// the maximum value in the current nums is the root node; then recursively call on the left and right parts of the array by index to construct the left and right subtrees
// in more detail, it is the following pseudocode
TreeNode constructMaximumBinaryTree(int[] nums) {
    if (nums is empty) return null;
    // find the maximum value in the array
    int maxVal = Integer.MIN_VALUE;
    int index = 0;
    for (int i = 0; i < nums.length; i++) {
        if (nums[i] > maxVal) {
            maxVal = nums[i];
            index = i;
        }
    }

    TreeNode root = new TreeNode(maxVal);
    // recursively construct the left and right subtrees
    root.left = constructMaximumBinaryTree(nums[0..index-1]);
    root.right = constructMaximumBinaryTree(nums[index+1..nums.length-1]);
    return root;
}
```

**The maximum value in the current `nums` is the root node; then we recursively call on the left and right parts of the array by index to construct the left and right subtrees**.

With the idea clear, we can write a helper function `build` to control the indexes of `nums`:

```java
class Solution {

    public TreeNode constructMaximumBinaryTree(int[] nums) {
        return build(nums, 0, nums.length - 1);
    }

    // definition: construct nums[lo..hi] into a tree that meets the conditions, and return the root node
    TreeNode build(int[] nums, int lo, int hi) {
        // base case
        if (lo > hi) {
            return null;
        }

        // find the maximum value in the array and its index
        int index = -1, maxVal = Integer.MIN_VALUE;
        for (int i = lo; i <= hi; i++) {
            if (maxVal < nums[i]) {
                index = i;
                maxVal = nums[i];
            }
        }

        // construct the root node first
        TreeNode root = new TreeNode(maxVal);
        // recursively construct the left and right subtrees
        root.left = build(nums, lo, index - 1);
        root.right = build(nums, index + 1, hi);
        
        return root;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/maximum-binary-tree/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>👾 Code Visualization 👾</strong>
</summary>
</details>
</a>
<hr/>



With that, this problem is done. Pretty simple, right? Next, let's look at two harder ones.

## Construct a Binary Tree from Preorder and Inorder Traversal Results

LeetCode problem 105, "Construct Binary Tree from Preorder and Inorder Traversal", is this classic problem, often tested in interviews and written exams:





<Problem slug="construct-binary-tree-from-preorder-and-inorder-traversal" />

```java
// The function signature is as follows
TreeNode buildTree(int[] preorder, int[] inorder);
```

Enough talk, let's go straight to the idea. First think about what the root node should do.

**Similar to the previous problem, we must find a way to determine the value of the root node, create the root node, and then recursively construct the left and right subtrees**.

Let's first review: what are the characteristics of the results of preorder and inorder traversal?

```java
void traverse(TreeNode root) {
    // preorder traversal
    preorder.add(root.val);
    traverse(root.left);
    traverse(root.right);
}

void traverse(TreeNode root) {
    traverse(root.left);
    // inorder traversal
    inorder.add(root.val);
    traverse(root.right);
}
```

As I wrote in the earlier article [Binary Trees Come Down to a Few Frameworks](https://labuladong.online/algo/data-structure/flatten-nested-list-iterator/), this difference in traversal order gives the elements in the `preorder` and `inorder` arrays the following distribution:

![](https://labuladong.online/algo/images/binary-tree-ii/1.jpeg)

Finding the root node is easy: the first value of the preorder traversal, `preorder[0]`, is the value of the root node.

The key is how to use the value of the root node to split the `preorder` and `inorder` arrays into two halves and construct the left and right subtrees of the root node.

In other words, what should be filled in for the `?` parts of the following code:

```java
TreeNode buildTree(int[] preorder, int[] inorder) {
    // according to the function definition, use preorder and inorder to construct the binary tree
    return build(preorder, 0, preorder.length - 1,
                inorder, 0, inorder.length - 1);
}

// definition of the build function:
// if the preorder traversal array is preorder[preStart..preEnd],
// and the inorder traversal array is inorder[inStart..inEnd],
// construct the binary tree and return its root node
TreeNode build(int[] preorder, int preStart, int preEnd, 
            int[] inorder, int inStart, int inEnd) {
    // the value of the root node is the first element of the preorder traversal array
    int rootVal = preorder[preStart];
    // index of rootVal in the inorder traversal array
    int index = 0;
    for (int i = inStart; i <= inEnd; i++) {
        if (inorder[i] == rootVal) {
            index = i;
            break;
        }
    }

    TreeNode root = new TreeNode(rootVal);
    // recursively construct the left and right subtrees
    root.left = build(preorder, ?, ?,
                    inorder, ?, ?);

    root.right = build(preorder, ?, ?,
                    inorder, ?, ?);
    return root;
}
```

The variables `rootVal` and `index` in the code correspond to the situation in the figure below:

![](https://labuladong.online/algo/images/binary-tree-ii/2.jpeg)

In addition, some readers noticed that determining `index` by traversing with a for loop is not very efficient and can be optimized further.

Since the problem says the values of the binary tree nodes have no duplicates, we can use a HashMap to store the mapping from elements to indexes. Then we can look up the `index` of `rootVal` directly through the HashMap:

```java
// store the mapping from values to indexes in inorder
HashMap<Integer, Integer> valToIndex = new HashMap<>();

public TreeNode buildTree(int[] preorder, int[] inorder) {
    for (int i = 0; i < inorder.length; i++) {
        valToIndex.put(inorder[i], i);
    }
    return build(preorder, 0, preorder.length - 1,
                 inorder, 0, inorder.length - 1);
}

TreeNode build(int[] preorder, int preStart, int preEnd, 
               int[] inorder, int inStart, int inEnd) {
    int rootVal = preorder[preStart];
    // avoid a for loop to find rootVal
    int index = valToIndex.get(rootVal);
    // ...
}
```

Now let's look at the figure and fill in the blanks. What should go in the question marks below:

```java
root.left = build(preorder, ?, ?,
                  inorder, ?, ?);

root.right = build(preorder, ?, ?,
                   inorder, ?, ?);
```

The start and end indexes of the `inorder` array for the left and right subtrees are fairly easy to determine:

![](https://labuladong.online/algo/images/binary-tree-ii/3.jpeg)

```java
root.left = build(preorder, ?, ?,
                  inorder, inStart, index - 1);

root.right = build(preorder, ?, ?,
                   inorder, index + 1, inEnd);
```

What about the `preorder` array? How do we determine the start and end indexes for the left and right arrays?

This can be derived from the number of nodes in the left subtree. Suppose the number of nodes in the left subtree is `leftSize`, then the indexes on the `preorder` array look like this:

![](https://labuladong.online/algo/images/binary-tree-ii/4.jpeg)

Looking at this figure, we can write in the corresponding indexes of `preorder`:

```java
int leftSize = index - inStart;

root.left = build(preorder, preStart + 1, preStart + leftSize,
                  inorder, inStart, index - 1);

root.right = build(preorder, preStart + leftSize + 1, preEnd,
                   inorder, index + 1, inEnd);
```

At this point, the whole idea of the algorithm is complete. Adding the base case gives us the solution code:

```java
class Solution {
    // store the mapping from values to indexes in inorder
    HashMap<Integer, Integer> valToIndex = new HashMap<>();

    public TreeNode buildTree(int[] preorder, int[] inorder) {
        for (int i = 0; i < inorder.length; i++) {
            valToIndex.put(inorder[i], i);
        }
        return build(preorder, 0, preorder.length - 1,
                    inorder, 0, inorder.length - 1);
    }

    // definition of the build function:
    // if the preorder traversal array is preorder[preStart..preEnd],
    // and the inorder traversal array is inorder[inStart..inEnd],
    // construct the binary tree and return its root node
    TreeNode build(int[] preorder, int preStart, int preEnd, 
               int[] inorder, int inStart, int inEnd) {

        if (preStart > preEnd) {
            return null;
        }

        // the value of the root node is the first element of the preorder traversal array
        int rootVal = preorder[preStart];
        // index of rootVal in the inorder traversal array
        int index = valToIndex.get(rootVal);

        int leftSize = index - inStart;

        // construct the current root node first
        TreeNode root = new TreeNode(rootVal);
        // recursively construct the left and right subtrees
        root.left = build(preorder, preStart + 1, preStart + leftSize,
                        inorder, inStart, index - 1);

        root.right = build(preorder, preStart + leftSize + 1, preEnd,
                        inorder, index + 1, inEnd);
        return root;
    }
}
```

Our main function only needs to call the `build` function. With so many function parameters and so much solution code, it may look much harder than the problem above and rather intimidating. But in fact, these parameters just control the start and end positions of the arrays, and drawing a picture settles it.

## Construct a Binary Tree from Postorder and Inorder Traversal Results

Similar to the previous problem, this time we use the result arrays of **postorder** and **inorder** traversal to restore the binary tree. This is LeetCode problem 106, "Construct Binary Tree from Inorder and Postorder Traversal":





<Problem slug="construct-binary-tree-from-inorder-and-postorder-traversal" />

```java
// The function signature is as follows
TreeNode buildTree(int[] inorder, int[] postorder);
```

Similarly, let's look at the characteristics of postorder and inorder traversal:

```java
void traverse(TreeNode root) {
    traverse(root.left);
    traverse(root.right);
    // postorder traversal
    postorder.add(root.val);
}

void traverse(TreeNode root) {
    traverse(root.left);
    // inorder traversal
    inorder.add(root.val);
    traverse(root.right);
}
```

This difference in traversal order gives the elements in the `postorder` and `inorder` arrays the following distribution:

![](https://labuladong.online/algo/images/binary-tree-ii/5.jpeg)

The key difference between this problem and the previous one is that postorder traversal is the opposite of preorder traversal: the value of the root node is the last element of `postorder`.

The overall algorithm framework is very similar to the previous problem. We still write a helper function `build`:

```java
class Solution {
    // store the mapping from values to indexes in inorder
    HashMap<Integer, Integer> valToIndex = new HashMap<>();

    public TreeNode buildTree(int[] inorder, int[] postorder) {
        for (int i = 0; i < inorder.length; i++) {
            valToIndex.put(inorder[i], i);
        }
        return build(inorder, 0, inorder.length - 1,
                    postorder, 0, postorder.length - 1);
    }

    // definition of the build function:
    // the postorder traversal array is postorder[postStart..postEnd],
    // and the inorder traversal array is inorder[inStart..inEnd],
    // construct the binary tree and return its root node 
    TreeNode build(int[] inorder, int inStart, int inEnd,
                int[] postorder, int postStart, int postEnd) {
        // the value of the root node is the last element of the postorder traversal array
        int rootVal = postorder[postEnd];
        // index of rootVal in the inorder traversal array
        int index = valToIndex.get(rootVal);

        TreeNode root = new TreeNode(rootVal);
        // recursively construct the left and right subtrees
        root.left = build(inorder, ?, ?,
                        postorder, ?, ?);

        root.right = build(inorder, ?, ?,
                        postorder, ?, ?);
        return root;
    }
}
```

Now the states of `postorder` and `inorder` are as follows:

![](https://labuladong.online/algo/images/binary-tree-ii/6.jpeg)

Following the figure above, we can fill in the correct indexes at the question marks:

```java
int leftSize = index - inStart;

root.left = build(inorder, inStart, index - 1,
                  postorder, postStart, postStart + leftSize - 1);

root.right = build(inorder, index + 1, inEnd,
                   postorder, postStart + leftSize, postEnd - 1);
```

Putting it all together, we can write the complete solution code:

```java
class Solution {
    // store the mapping from values to indexes in inorder
    HashMap<Integer, Integer> valToIndex = new HashMap<>();

    public TreeNode buildTree(int[] inorder, int[] postorder) {
        for (int i = 0; i < inorder.length; i++) {
            valToIndex.put(inorder[i], i);
        }
        return build(inorder, 0, inorder.length - 1,
                    postorder, 0, postorder.length - 1);
    }

    // definition of the build function:
    // the postorder traversal array is postorder[postStart..postEnd],
    // and the inorder traversal array is inorder[inStart..inEnd],
    // construct the binary tree and return its root node 
    TreeNode build(int[] inorder, int inStart, int inEnd,
                int[] postorder, int postStart, int postEnd) {

        if (inStart > inEnd) {
            return null;
        }
        // the value of the root node is the last element of the postorder traversal array
        int rootVal = postorder[postEnd];
        // index of rootVal in the inorder traversal array
        int index = valToIndex.get(rootVal);
        // number of nodes in the left subtree
        int leftSize = index - inStart;
        TreeNode root = new TreeNode(rootVal);
        // recursively construct the left and right subtrees
        root.left = build(inorder, inStart, index - 1,
                            postorder, postStart, postStart + leftSize - 1);
        
        root.right = build(inorder, index + 1, inEnd,
                            postorder, postStart + leftSize, postEnd - 1);
        return root;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/construct-binary-tree-from-inorder-and-postorder-traversal/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🍭 Code Visualization 🍭</strong>
</summary>
</details>
</a>
<hr/>



With the previous problem as groundwork, this one is solved quickly. It's just that `rootVal` becomes the last element, and the parameters of the recursive function change a bit. As long as you understand the properties of binary trees, it isn't hard to write.

## Construct a Binary Tree from Postorder and Preorder Traversal Results

This is LeetCode problem 889, "Construct Binary Tree from Preorder and Postorder Traversal". It gives you the preorder and postorder traversal results of a binary tree and asks you to restore its structure.

The function signature is as follows:

```java
TreeNode constructFromPrePost(int[] preorder, int[] postorder);
```

This problem has an essential difference from the previous two:

**From the preorder and inorder results, or the postorder and inorder results, you can determine one unique original binary tree. But from the preorder and postorder results, you cannot determine a unique original binary tree**.

The problem also says that if there are multiple possible restored results, you can return any one of them.

Why is that? As we said, the pattern for constructing a binary tree is simple: first find the root node, then find and recursively construct the left and right subtrees.

In the previous two problems, we can find the root node through the preorder or postorder traversal result, and then determine the left and right subtrees from the inorder traversal result (the problem says no two nodes in the tree have the same `val`).

In this problem, you can determine the root node, but you can't know exactly which nodes the left and right subtrees have.

For example, given this input:

```
preorder = [1,2,3], postorder = [3,2,1]
```

Both of the trees below satisfy the conditions, but clearly their structures are different:

![](https://labuladong.online/algo/images/binary-tree-ii/7.png)

That said, the solution for restoring a binary tree from its postorder and preorder traversal results is logically not much different from the previous two problems. It also builds the tree by controlling the indexes of the left and right subtrees:

**1. First, take the first element of the preorder result or the last element of the postorder result as the value of the root node**.

**2. Then take the second element of the preorder result as the value of the root node of the left subtree**.

**3. Find the value of the left subtree's root node in the postorder result, which determines the index boundaries of the left subtree, and in turn those of the right subtree. Then recursively construct the left and right subtrees**.

![](https://labuladong.online/algo/images/binary-tree-ii/8.jpeg)

See the code for details.

```java
class Solution {
    // store the mapping from values to indexes in postorder
    HashMap<Integer, Integer> valToIndex = new HashMap<>();

    public TreeNode constructFromPrePost(int[] preorder, int[] postorder) {
        for (int i = 0; i < postorder.length; i++) {
            valToIndex.put(postorder[i], i);
        }
        return build(preorder, 0, preorder.length - 1,
                    postorder, 0, postorder.length - 1);
    }

    // definition: given preorder[preStart..preEnd] and postorder[postStart..postEnd],
    // construct the binary tree and return the root node.
    TreeNode build(int[] preorder, int preStart, int preEnd,
                   int[] postorder, int postStart, int postEnd) {
        if (preStart > preEnd) {
            return null;
        }
        if (preStart == preEnd) {
            return new TreeNode(preorder[preStart]);
        }

        // the value of the root node is the first element of the preorder traversal array
        int rootVal = preorder[preStart];
        // the value of root.left is the second element of the preorder traversal
        // the key to constructing a binary tree from preorder and postorder traversal is to use the root node of the left subtree
        // to determine the element ranges of the left and right subtrees in preorder and postorder
        int leftRootVal = preorder[preStart + 1];
        // index of leftRootVal in the postorder traversal array
        int index = valToIndex.get(leftRootVal);
        // number of elements in the left subtree
        int leftSize = index - postStart + 1;

        // construct the current root node first
        TreeNode root = new TreeNode(rootVal);
        // recursively construct the left and right subtrees
        // derive the index boundaries of the left and right subtrees from the index of the left subtree's root node and the number of elements
        root.left = build(preorder, preStart + 1, preStart + leftSize,
                postorder, postStart, index);
        root.right = build(preorder, preStart + leftSize + 1, preEnd,
                postorder, index + 1, postEnd - 1);

        return root;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/construct-binary-tree-from-preorder-and-postorder-traversal/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>👾 Code Visualization 👾</strong>
</summary>
</details>
</a>
<hr/>



The code is very similar to the previous two problems. Looking at the code, we can think about this: why might the binary tree restored from the preorder and postorder results not be unique?

The key is this line:

```java
int leftRootVal = preorder[preStart + 1];
```

We assume that the second element of the preorder traversal is the root of the left subtree, but in fact the left subtree may be a null pointer, in which case this element should be the root of the right subtree. Since we can't tell for sure here, the final answer is not unique.

With that, the problem of restoring a binary tree from its preorder and postorder traversal results is also solved.

Finally, to echo what we said earlier, **binary tree construction problems generally use the "divide and conquer" idea: construct the whole tree = root node + construct the left subtree + construct the right subtree**. First find the root node, then find the elements of the left and right subtrees based on the value of the root node, and then recursively build the left and right subtrees.

Now do you see the beauty in it?







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [[Practice] Classic Binary Search Tree Examples I](https://labuladong.online/algo/problem-set/bst1/)
 - [[Practice] Solve Problems with "Divide and Conquer" Thinking I](https://labuladong.online/algo/problem-set/binary-tree-divide-i/)
 - [[Practice] Solve Problems with "Divide and Conquer" Thinking II](https://labuladong.online/algo/problem-set/binary-tree-divide-ii/)
 - [Binary Search Tree in Action (Properties)](https://labuladong.online/algo/data-structure/bst-part1/)
 - [Binary Tree in Action (Serialization)](https://labuladong.online/algo/data-structure/serialize-and-deserialize-binary-tree/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [1008. Construct Binary Search Tree from Preorder Traversal](https://leetcode.com/problems/construct-binary-search-tree-from-preorder-traversal/?show=1) | [1008. Construct Binary Search Tree from Preorder Traversal](https://leetcode.cn/problems/construct-binary-search-tree-from-preorder-traversal/?show=1) | 🟠 |
| - | [Sword Offer 07. Rebuild Binary Tree](https://leetcode.cn/problems/zhong-jian-er-cha-shu-lcof/?show=1) | 🟠 |
| - | [Sword Offer 33. Verify Postorder Traversal Sequence of a Binary Search Tree](https://leetcode.cn/problems/er-cha-sou-suo-shu-de-hou-xu-bian-li-xu-lie-lcof/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)