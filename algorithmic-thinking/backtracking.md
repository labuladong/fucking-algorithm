# Backtracking Algorithm Framework



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [46. Permutations](https://leetcode.com/problems/permutations/) | [46. Permutations](https://leetcode.cn/problems/permutations/) | 🟠 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Binary Tree Basics](https://labuladong.online/algo/data-structure-basic/binary-tree-basic/)
> - [Binary Tree Traversal Framework](https://labuladong.online/algo/data-structure-basic/binary-tree-traverse-basic/)
> - [N-ary Tree Structure and Traversal Framework](https://labuladong.online/algo/data-structure-basic/n-ary-tree-traverse-basic/)

> tip: there is a video version of this article: [Backtracking Algorithm Framework Explained in Detail](https://www.bilibili.com/video/BV1P5411N7Xc/). I suggest following my Bilibili account, where I use videos to walk you through algorithm techniques that are a bit difficult.



This article is the advanced version of [Backtracking Explained in Detail](https://mp.weixin.qq.com/s/trILKSiN9EoS58pXmvUtUQ), which I wrote a long time ago. Once I explain the framework clearly, you will find that backtracking problems all follow one pattern.

This article answers several questions:

What is backtracking? What techniques are there for solving backtracking problems? How should you learn backtracking? Is there a regular pattern to backtracking code?

Actually, backtracking and the DFS algorithm we often talk about can basically be considered the same algorithm. I explain their subtle differences in detail in [Some Questions about DFS and Backtracking](https://labuladong.online/algo/essential-technique/backtrack-vs-dfs/). This article focuses on backtracking and won't go into them.

**In abstract terms, solving a backtracking problem is really the process of traversing a decision tree, where each leaf node of the tree holds a valid answer. Traverse the whole tree once, collect all the answers at the leaf nodes, and you get all the valid answers**.

Standing at a node of the backtracking tree, you only need to think about 3 questions:

1. Path: the choices you have already made.

2. Choice list: the choices you can currently make.

3. End condition: the condition under which you reach the bottom of the decision tree and can make no more choices.

If you don't understand the explanations of these three terms, that's fine. Later we will use the classic backtracking problem "permutations" to help you understand what these terms mean. For now, just keep them in mind.

In terms of code, the framework of backtracking is:

```python
result = []
def backtrack(path, choice_list):
    if end condition is met:
        result.add(path)
        return
    
    for choice in choice_list:
        make a choice
        backtrack(path, choice_list)
        undo the choice
```







**The core is the recursion inside the for loop: "make a choice" before the recursive call, and "undo the choice" after the recursive call**. It is very simple.

What does it mean to make a choice and undo a choice? What is the underlying principle of this framework? Next, let's use the "permutations" problem to clear up these doubts and explore in detail what is behind it!

## Analysis of the Permutations Problem

LeetCode problem 46 "Permutations" gives you an array `nums` and asks you to return all permutations of these numbers.

> [!NOTE]
> **The permutations problem we discuss this time does not include duplicate numbers. I explain the extended scenario with duplicate numbers in the later article [Backtracking Algorithm for All Permutation/Combination/Subset Problems](https://labuladong.online/algo/essential-technique/permutation-combination-subset-all-in-one/)**.
> 
> Also, the permutation code some readers have seen before may be the kind that uses `swap` to exchange elements, which is different from the code in this article. These are two enumeration approaches in backtracking, and I will make them clear in the later article [The Ball-and-Box Model: Two Perspectives on Backtracking Enumeration](https://labuladong.online/algo/practice-in-action/two-views-of-backtrack/). It is not yet the right time to explain that solution to you, so just follow my line of thought.

We all did math problems on permutations and combinations in high school, and we know that `n` distinct numbers have `n!` permutations in total. So how did we enumerate the permutations back then?

For example, given three numbers `[1,2,3]`, you surely wouldn't enumerate them at random without any order. Usually it goes like this:

First fix the first position as 1. Then the second position can be 2, so the third can only be 3. Then you can change the second position to 3, and the third can only be 2. Then you can only change the first position to 2, and enumerate the last two positions again...

This is actually backtracking. We could use it in high school without being taught, and some students would directly draw a backtracking tree like this:

![](https://labuladong.online/algo/images/backtracking/1.jpg)

Just traverse this tree from the root and record the numbers along the paths, and you have all the permutations. **Let's call this tree the "decision tree" of the backtracking algorithm**.

**Why call it a decision tree? Because at every node you are actually making a decision**. For example, suppose you are standing at the red node in the figure below:

![](https://labuladong.online/algo/images/backtracking/2.jpg)

You are making a decision now: you can choose the branch 1, or the branch 3. Why can you only choose between 1 and 3? Because the branch 2 is behind you. You have already made that choice, and permutations don't allow using a number repeatedly.

**Now we can explain the terms from the beginning: `[2]` is the "path", which records the choices you have already made; `[1,3]` is the "choice list", which represents the choices you can currently make; the "end condition" is reaching a leaf node at the bottom of the tree, which here is when the choice list is empty**.

If you understand these terms, you can treat the "path" and the "choice list" as attributes of each node in the decision tree. For example, the figure below lists the attributes of several blue nodes:

![](https://labuladong.online/algo/images/backtracking/3.jpg)

**The `backtrack` function we define is actually like a pointer walking on this tree, while correctly maintaining the attributes of each node. Whenever it reaches a leaf node at the bottom of the tree, its "path" is a permutation**.

Going a step further, how do you traverse a tree? That shouldn't be hard. Recall what I wrote earlier in [The Framework Thinking for Learning Data Structures](https://labuladong.online/algo/essential-technique/algorithm-summary/): all kinds of search problems are actually tree traversal problems, and the traversal framework of an N-ary tree is:

```java
void traverse(TreeNode root) {
    for (TreeNode child : root.childern) {
        // operations needed at the preorder position
        traverse(child);
        // operations needed at the postorder position
    }
}
```

> [!NOTE]
> Careful readers will surely wonder: the preorder and postorder positions in the DFS traversal framework of an N-ary tree should be outside the for loop, not inside it, right? Why are they inside the for loop in backtracking?
> 
> Yes, the preorder and postorder positions of the DFS algorithm should be outside the for loop, but backtracking is slightly different from DFS. [Answers to Some Questions about Backtracking/DFS Algorithms](https://labuladong.online/algo/essential-technique/backtrack-vs-dfs/) will explain this in detail, so you can ignore this question for now.

The so-called preorder traversal and postorder traversal are just two very useful points in time. Let me draw a picture and you will understand:

![](https://labuladong.online/algo/images/backtracking/4.jpg)

**Preorder code runs at the point in time before entering a node, and postorder code runs at the point in time after leaving a node**.

Recall what we just said: the "path" and the "choices" are attributes of each node, and the function must handle node attributes correctly while walking on the tree. So we have to do something at these two special points in time:

![](https://labuladong.online/algo/images/backtracking/5.jpg)

Now, do you understand this core framework of backtracking?

```python
for choice in choice_list:
    # make a choice
    remove this choice from the choice list
    path.add(choice)
    backtrack(path, choice_list)
    # undo the choice
    path.remove(choice)
    add this choice back to the choice list
```

**As long as we make a choice before the recursion and undo that choice after the recursion**, we can correctly get the choice list and path of each node.

Now let's look directly at the permutation code:

```java
class Solution {
    List<List<Integer>> res = new LinkedList<>();

    // main function, input a set of non-repeating numbers and return all their permutations
    List<List<Integer>> permute(int[] nums) {
        // record the "path"
        LinkedList<Integer> track = new LinkedList<>();
        // elements in the "path" are marked as true to avoid reuse
        boolean[] used = new boolean[nums.length];
        
        backtrack(nums, track, used);
        return res;
    }

    // path: recorded in track
    // choice list: the elements in nums that are not in track (used[i] is false)
    // end condition: all elements in nums appear in track
    void backtrack(int[] nums, LinkedList<Integer> track, boolean[] used) {
        // trigger the end condition
        if (track.size() == nums.length) {
            res.add(new LinkedList(track));
            return;
        }
        
        for (int i = 0; i < nums.length; i++) {
            // exclude invalid choices
            if (used[i]) {
                // nums[i] is already in track, skip it
                continue;
            }
            // make a choice
            track.add(nums[i]);
            used[i] = true;
            // go to the next level of the decision tree
            backtrack(nums, track, used);
            // undo the choice
            track.removeLast();
            used[i] = false;
        }
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/permutations/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌈 Code Visualization 🌈</strong>
</summary>
</details>
</a>
<hr/>



Here we did something slightly different. We don't explicitly record the "choice list". Instead, we use the `used` array to rule out the elements already in `track`, and thereby derive the current choice list:

![](https://labuladong.online/algo/images/backtracking/6.jpg)

With this, we have explained the underlying principle of backtracking in detail through the permutations problem. Of course, this is not the most efficient algorithm for permutations. You may see solutions that don't even use the `used` array and achieve the goal by swapping elements. But that kind of solution is slightly harder to understand, and I will introduce it in [The Ball-and-Box Model: Two Perspectives on Backtracking Enumeration](https://labuladong.online/algo/practice-in-action/two-views-of-backtrack/).

But it must be said that no matter how you optimize, it still fits the backtracking framework, and the time complexity can't be lower than O(N!), because enumerating the entire decision tree is unavoidable. In the end you certainly have to enumerate N! permutations.

**This is also a characteristic of backtracking. Unlike dynamic programming, which has overlapping subproblems to optimize, backtracking is pure brute-force enumeration, and its complexity is generally very high**.

## Summary

Backtracking is just an N-ary tree traversal problem. The key is to do some operations at the preorder and postorder positions. The algorithm framework is as follows:

```python
def backtrack(...):
    for choice in choice_list:
        make a choice
        backtrack(...)
        undo the choice
```

**When writing the `backtrack` function, you need to maintain the "path" already taken and the "choice list" currently available. When the "end condition" is triggered, record the "path" in the result set**.

Come to think of it, isn't backtracking a bit like dynamic programming? In the dynamic programming series I have stressed many times that the three points to make clear in dynamic programming are the "state", the "choices", and the "base case". Don't they correspond to the "path" already taken, the current "choice list", and the "end condition"?

Under the hood, both dynamic programming and backtracking abstract the problem into a tree structure, but the two algorithms are completely different in approach. In [Core Principles of Binary Tree Algorithms](https://labuladong.online/algo/essential-technique/binary-tree-summary/) you will see the deeper differences and connections between dynamic programming and backtracking.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Trie/Dictionary Tree/Prefix Tree Code Implementation](https://labuladong.online/algo/data-structure/trie-implement/)
 - [How to Set the Base Case and Initial Memo Values?](https://labuladong.online/algo/dynamic-programming/memo-fundamental/)
 - [[Practice] Solve Problems with Both Thinking Modes](https://labuladong.online/algo/problem-set/binary-tree-combine-two-view/)
 - [[Practice] Classic Backtracking Exercises I](https://labuladong.online/algo/problem-set/backtrack-i/)
 - [[Practice] Classic Backtracking Exercises II](https://labuladong.online/algo/problem-set/backtrack-ii/)
 - [[Practice] Classic Backtracking Exercises III](https://labuladong.online/algo/problem-set/backtrack-iii/)
 - [Solve All Island Problems in One Article](https://labuladong.online/algo/frequency-interview/island-dfs-summary/)
 - [Binary Tree Basics and Common Types](https://labuladong.online/algo/data-structure-basic/binary-tree-basic/)
 - [Core Principles of Binary Tree Algorithms](https://labuladong.online/algo/essential-technique/binary-tree-summary/)
 - [Divide and Conquer Algorithm Framework](https://labuladong.online/algo/essential-technique/divide-and-conquer/)
 - [Shifting Between Dynamic Programming and Backtracking Thinking](https://labuladong.online/algo/dynamic-programming/word-break/)
 - [Backtracking in Practice: Generating Parentheses](https://labuladong.online/algo/practice-in-action/generate-parentheses/)
 - [Backtracking in Practice: Sudoku and N-Queens](https://labuladong.online/algo/practice-in-action/sudoku-nqueue/)
 - [Backtracking in Practice: Partitioning a Set](https://labuladong.online/algo/practice-in-action/partition-to-k-equal-sum-subsets/)
 - [Backtracking Algorithm for All Permutation/Combination/Subset Problems](https://labuladong.online/algo/essential-technique/permutation-combination-subset-all-in-one/)
 - [The Framework Thinking for Learning Data Structures and Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/)
 - [The Ball-and-Box Model: Two Perspectives on Backtracking Enumeration](https://labuladong.online/algo/practice-in-action/two-views-of-backtrack/)
 - [A Practical Guide to Time and Space Complexity Analysis](https://labuladong.online/algo/essential-technique/complexity-analysis/)
 - [Tricks for Scoring Points in Algorithm Tests](../tech/problem-solving-tips.md)
 - [Classic Dynamic Programming: Burst Balloons](https://labuladong.online/algo/dynamic-programming/burst-balloons/)
 - [A Knapsack Variation: Target Sum](https://labuladong.online/algo/dynamic-programming/target-sum/)
 - [Answers to Some Questions about Backtracking/DFS Algorithms](https://labuladong.online/algo/essential-technique/backtrack-vs-dfs/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [111. Minimum Depth of Binary Tree](https://leetcode.com/problems/minimum-depth-of-binary-tree/?show=1) | [111. Minimum Depth of Binary Tree](https://leetcode.cn/problems/minimum-depth-of-binary-tree/?show=1) | 🟢 |
| [112. Path Sum](https://leetcode.com/problems/path-sum/?show=1) | [112. Path Sum](https://leetcode.cn/problems/path-sum/?show=1) | 🟢 |
| [113. Path Sum II](https://leetcode.com/problems/path-sum-ii/?show=1) | [113. Path Sum II](https://leetcode.cn/problems/path-sum-ii/?show=1) | 🟠 |
| [131. Palindrome Partitioning](https://leetcode.com/problems/palindrome-partitioning/?show=1) | [131. Palindrome Partitioning](https://leetcode.cn/problems/palindrome-partitioning/?show=1) | 🟠 |
| [140. Word Break II](https://leetcode.com/problems/word-break-ii/?show=1) | [140. Word Break II](https://leetcode.cn/problems/word-break-ii/?show=1) | 🔴 |
| [1593. Split a String Into the Max Number of Unique Substrings](https://leetcode.com/problems/split-a-string-into-the-max-number-of-unique-substrings/?show=1) | [1593. Split a String Into the Max Number of Unique Substrings](https://leetcode.cn/problems/split-a-string-into-the-max-number-of-unique-substrings/?show=1) | 🟠 |
| [17. Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/?show=1) | [17. Letter Combinations of a Phone Number](https://leetcode.cn/problems/letter-combinations-of-a-phone-number/?show=1) | 🟠 |
| [22. Generate Parentheses](https://leetcode.com/problems/generate-parentheses/?show=1) | [22. Generate Parentheses](https://leetcode.cn/problems/generate-parentheses/?show=1) | 🟠 |
| [301. Remove Invalid Parentheses](https://leetcode.com/problems/remove-invalid-parentheses/?show=1) | [301. Remove Invalid Parentheses](https://leetcode.cn/problems/remove-invalid-parentheses/?show=1) | 🔴 |
| [332. Reconstruct Itinerary](https://leetcode.com/problems/reconstruct-itinerary/?show=1) | [332. Reconstruct Itinerary](https://leetcode.cn/problems/reconstruct-itinerary/?show=1) | 🔴 |
| [39. Combination Sum](https://leetcode.com/problems/combination-sum/?show=1) | [39. Combination Sum](https://leetcode.cn/problems/combination-sum/?show=1) | 🟠 |
| [51. N-Queens](https://leetcode.com/problems/n-queens/?show=1) | [51. N-Queens](https://leetcode.cn/problems/n-queens/?show=1) | 🔴 |
| [638. Shopping Offers](https://leetcode.com/problems/shopping-offers/?show=1) | [638. Shopping Offers](https://leetcode.cn/problems/shopping-offers/?show=1) | 🟠 |
| [698. Partition to K Equal Sum Subsets](https://leetcode.com/problems/partition-to-k-equal-sum-subsets/?show=1) | [698. Partition to K Equal Sum Subsets](https://leetcode.cn/problems/partition-to-k-equal-sum-subsets/?show=1) | 🟠 |
| [77. Combinations](https://leetcode.com/problems/combinations/?show=1) | [77. Combinations](https://leetcode.cn/problems/combinations/?show=1) | 🟠 |
| [78. Subsets](https://leetcode.com/problems/subsets/?show=1) | [78. Subsets](https://leetcode.cn/problems/subsets/?show=1) | 🟠 |
| [784. Letter Case Permutation](https://leetcode.com/problems/letter-case-permutation/?show=1) | [784. Letter Case Permutation](https://leetcode.cn/problems/letter-case-permutation/?show=1) | 🟠 |
| [89. Gray Code](https://leetcode.com/problems/gray-code/?show=1) | [89. Gray Code](https://leetcode.cn/problems/gray-code/?show=1) | 🟠 |
| [93. Restore IP Addresses](https://leetcode.com/problems/restore-ip-addresses/?show=1) | [93. Restore IP Addresses](https://leetcode.cn/problems/restore-ip-addresses/?show=1) | 🟠 |
| - | [Sword Offer 34. Paths in a Binary Tree with a Given Sum](https://leetcode.cn/problems/er-cha-shu-zhong-he-wei-mou-yi-zhi-de-lu-jing-lcof/?show=1) | 🟠 |
| - | [Sword Offer II 079. All Subsets](https://leetcode.cn/problems/TVdhkn/?show=1) | 🟠 |
| - | [Sword Offer II 080. Combinations with k Elements](https://leetcode.cn/problems/uUsW3B/?show=1) | 🟠 |
| - | [Sword Offer II 081. Combinations Allowing Repeated Selection of Elements](https://leetcode.cn/problems/Ygoe9J/?show=1) | 🟠 |
| - | [Sword Offer II 083. Permutations of a Set with No Duplicate Elements](https://leetcode.cn/problems/VvJkup/?show=1) | 🟠 |
| - | [Sword Offer II 085. Generate Matching Parentheses](https://leetcode.cn/problems/IDBivT/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)