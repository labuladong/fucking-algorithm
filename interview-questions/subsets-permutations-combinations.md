# Backtracking Algorithm for All Permutation/Combination/Subset Problems



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [216. Combination Sum III](https://leetcode.com/problems/combination-sum-iii/) | [216. Combination Sum III](https://leetcode.cn/problems/combination-sum-iii/) | 🟠 |
| [39. Combination Sum](https://leetcode.com/problems/combination-sum/) | [39. Combination Sum](https://leetcode.cn/problems/combination-sum/) | 🟠 |
| [40. Combination Sum II](https://leetcode.com/problems/combination-sum-ii/) | [40. Combination Sum II](https://leetcode.cn/problems/combination-sum-ii/) | 🟠 |
| [46. Permutations](https://leetcode.com/problems/permutations/) | [46. Permutations](https://leetcode.cn/problems/permutations/) | 🟠 |
| [47. Permutations II](https://leetcode.com/problems/permutations-ii/) | [47. Permutations II](https://leetcode.cn/problems/permutations-ii/) | 🟠 |
| [77. Combinations](https://leetcode.com/problems/combinations/) | [77. Combinations](https://leetcode.cn/problems/combinations/) | 🟠 |
| [78. Subsets](https://leetcode.com/problems/subsets/) | [78. Subsets](https://leetcode.cn/problems/subsets/) | 🟠 |
| [90. Subsets II](https://leetcode.com/problems/subsets-ii/) | [90. Subsets II](https://leetcode.cn/problems/subsets-ii/) | 🟠 |
| - | [Sword Offer II 082. Combinations with Duplicate Elements](https://leetcode.cn/problems/4sjJUc/) | 🟠 |
| - | [Sword Offer II 084. Permutations with Duplicate Elements](https://leetcode.cn/problems/7p8L0Z/) | 🟠 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Binary Tree Algorithms (Core Principles)](https://labuladong.online/algo/essential-technique/binary-tree-summary/)
> - [Backtracking Algorithm Framework](https://labuladong.online/algo/essential-technique/backtrack-framework/)

> tip: This article has a video version: [Backtracking Algorithm for All Permutation/Combination/Subset Problems](https://www.bilibili.com/video/BV1Yt4y1t7dK/). I suggest following my Bilibili account, where I walk you through slightly harder algorithm techniques on video.



Although we all learned about permutations, combinations, and subsets in high school, writing algorithms to solve them is still a real test of computational thinking. This article explains the core ideas for solving these problems with code, so that whatever variant you meet later, you can handle it with ease using the same approach.

Whether it is a permutation, combination, or subset problem, simply put, you are asked to pick some elements from a sequence `nums` according to given rules. There are mainly the following variants:

**Form 1: Elements are unique and cannot be reused, that is, all elements in `nums` are unique and each can be used at most once. This is the most basic form**.

Taking combinations as an example, if the input is `nums = [2,3,6,7]`, the only combination that sums to 7 is `[7]`.

**Form 2: Elements may be duplicated but cannot be reused, that is, `nums` may contain duplicate elements and each element can be used at most once**.

Taking combinations as an example, if the input is `nums = [2,5,2,1,2]`, there are two combinations that sum to 7: `[2,2,2,1]` and `[5,2]`.

**Form 3: Elements are unique and can be reused, that is, all elements in `nums` are unique and each can be used any number of times**.

Taking combinations as an example, if the input is `nums = [2,3,6,7]`, there are two combinations that sum to 7: `[2,2,3]` and `[7]`.

Of course, you could say there is a fourth form, where elements may be duplicated and can be reused. But if elements can be reused, why have duplicates at all? After removing duplicates it is the same as Form 3, so we don't need to consider this case.

The examples above use combination problems, but permutation, combination, and subset problems can each take these three basic forms, so there are 9 variations in total.







Besides that, a problem can add all kinds of constraints, such as asking for combinations that sum to `target` and have exactly `k` elements, which gives rise to yet another pile of variants. No wonder permutations and combinations are such a common basic topic in interviews and written tests.

**But no matter how the form changes, the essence is to enumerate all solutions, and these solutions form a tree structure. So with proper use of the backtracking framework, you can handle all of these problems with small changes to the code**.

Specifically, you need to first read and understand the earlier article [Backtracking Algorithm Framework](https://labuladong.online/algo/essential-technique/backtrack-framework/), and then remember the following backtracking trees for the subset problem and the permutation problem. With them you can solve every problem related to permutations, combinations, and subsets:

![](https://labuladong.online/algo/images/permutation/1.jpeg)

![](https://labuladong.online/algo/images/permutation/2.jpeg)

Why is remembering these two tree structures enough to solve all the related problems?

**First, combination problems and subset problems are actually equivalent, as I will explain later. As for the three variations mentioned above, they simply cut off or add some branches on these two trees**.

So next, let's start enumerating: we will go through all 9 forms of permutation/combination/subset problems and learn how to take them all down with backtracking.

> [!NOTE]
> Also, some readers may have seen solution code for permutations/subsets/combinations that differs from the code in this article. That is because there are two enumeration perspectives in backtracking, which I will explain step by step in a later article, [The Ball-and-Box Model: Two Perspectives on Backtracking Enumeration](https://labuladong.online/algo/practice-in-action/two-views-of-backtrack/). It is too early to go into those solutions now, so just follow my line of thought here.







## Subsets (Unique Elements, No Reuse)

LeetCode problem 78 "Subsets" is exactly this problem:

You are given an array `nums` with no duplicate elements, where each element can be used at most once. Return all subsets of `nums`.

The function signature is as follows:

```java
List<List<Integer>> subsets(int[] nums)
```

For example, given `nums = [1,2,3]`, the algorithm should return the following subsets:

```java
[ [],[1],[2],[3],[1,2],[1,3],[2,3],[1,2,3] ]
```

OK, let's not think about the code for now. First recall what we learned in high school: how do you derive all the subsets by hand?

First, generate the subset with 0 elements, i.e. the empty set `[]`. For convenience, I call it `S_0`.

Then, based on `S_0`, generate all subsets with 1 element, which I call `S_1`:

![](https://labuladong.online/algo/images/permutation/3.jpeg)

Next, based on `S_1`, we can derive `S_2`, i.e. all subsets with 2 elements:

![](https://labuladong.online/algo/images/permutation/4.jpeg)

Why does the set `[2]` only need to add `3`, and not the earlier `1`?

Because the order of elements in a set does not matter. In `[1,2,3]`, only `3` comes after `2`. If you added the earlier `1`, then `[2,1]` would duplicate the subset `[1,2]` generated before.

**In other words, we prevent duplicate subsets by keeping the relative order of elements unchanged**.

Then we can derive `S_3` from `S_2`. In fact, `S_3` contains only one set, `[1,2,3]`, which is derived from `[1,2]`.

The whole derivation process is a tree like this:

![](https://labuladong.online/algo/images/permutation/5.jpeg)

Note the property of this tree:

**If we treat the root node as level 0, and treat the elements on the branches between the root node and each node as that node's value, then all the nodes on level `n` are exactly all the subsets of size `n`**.

For example, the subsets of size 2 are the values of the nodes on this level:

![](https://labuladong.online/algo/images/permutation/6.jpeg)

> [!NOTE]
> **Note: from here on, "the value of a node" in this article always means the elements on the branches between the node and the root node, and the root node is considered level 0**.

Going one step further, if we want to compute all subsets, don't we just need to traverse this N-ary tree and collect the values of all nodes?

Let's go straight to the code:

```java
class Solution {

    List<List<Integer>> res = new LinkedList<>();
    // record the recursive path of the backtracking algorithm
    LinkedList<Integer> track = new LinkedList<>();

    // main function
    public List<List<Integer>> subsets(int[] nums) {
        backtrack(nums, 0);
        return res;
    }

    // core function of the backtracking algorithm, traverses the backtracking tree of the subset problem
    void backtrack(int[] nums, int start) {

        // preorder position, the value of every node is a subset
        res.add(new LinkedList<>(track));
        
        // standard backtracking framework
        for (int i = start; i < nums.length; i++) {
            // make a choice
            track.addLast(nums[i]);
            // use the start parameter to control branch traversal and avoid duplicate subsets
            backtrack(nums, i + 1);
            // undo the choice
            track.removeLast();
        }
    }
}
```

Readers who have read the earlier article [Backtracking Algorithm Framework](https://labuladong.online/algo/essential-technique/backtrack-framework/) should find this code easy to understand. We use the `start` parameter to control the growth of branches and avoid duplicate subsets, use `track` to record the values along the path from the root node to each node, and collect each node's path value at the preorder position. Once the backtracking tree has been traversed, all subsets have been collected:

![](https://labuladong.online/algo/images/permutation/5.jpeg)

Finally, the `backtrack` function doesn't seem to have a base case at the start. Will it fall into infinite recursion?

Actually, it won't. When `start == nums.length`, the value of the leaf node is added to `res`, but the for loop does not execute, so the recursion ends.






<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/subsets/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🍭 Code Visualization 🍭</strong>
</summary>
</details>
</a>
<hr/>



## Combinations (Unique Elements, No Reuse)

If you can generate all the subsets without duplicates, then with a small change to the code you can generate all the combinations without duplicates.

For example, if you are asked to take 2 elements from `nums = [1,2,3]` to form all the combinations, how would you do it?

Think about it for a moment and you will see that all combinations of size 2 are just all subsets of size 2.

**That's why I say combinations and subsets are the same: a combination of size `k` is a subset of size `k`**.

For example, LeetCode problem 77 "Combinations":

Given two integers `n` and `k`, return all possible combinations of `k` numbers in the range `[1, n]`.

The function signature is as follows:

```java
List<List<Integer>> combine(int n, int k)
```

For example, the return value of `combine(3, 2)` should be:

```java
[ [1,2],[1,3],[2,3] ]
```

This is a standard combination problem, but let me rephrase it and it becomes a subset problem:

**Given an array `nums = [1,2..,n]` and a positive integer `k`, generate all subsets of size `k`**.

Let's again take `nums = [1,2,3]` as an example. Earlier you were asked for all subsets, so you collected the values of all nodes. **Now you only need to collect the nodes on level 2 (with the root node as level 0), and those are all the combinations of size 2**:

![](https://labuladong.online/algo/images/permutation/6.jpeg)

In the code, we only need to slightly change the base case so that the algorithm collects only the values of the nodes on level `k`:

```java
class Solution {

    List<List<Integer>> res = new LinkedList<>();
    // record the recursive path of the backtracking algorithm
    LinkedList<Integer> track = new LinkedList<>();

    // main function
    public List<List<Integer>> combine(int n, int k) {
        backtrack(1, n, k);
        return res;
    }

    void backtrack(int start, int n, int k) {
        // base case
        if (k == track.size()) {
            // reached level k, collect the value of the current node
            res.add(new LinkedList<>(track));
            return;
        }
        
        // standard backtracking framework
        for (int i = start; i <= n; i++) {
            // make a choice
            track.addLast(i);
            // use the start parameter to control branch traversal and avoid duplicate subsets
            backtrack(i + 1, n, k);
            // undo the choice
            track.removeLast();
        }
    }
}
```

With that, the standard combination problem is solved too.


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/combinations/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌈 Code Visualization 🌈</strong>
</summary>
</details>
</a>
<hr/>

## Permutations (Unique Elements, No Reuse)

The permutation problem was covered in the earlier article [Backtracking Algorithm Framework](https://labuladong.online/algo/essential-technique/backtrack-framework/), so I'll just go over it briefly here.

LeetCode problem 46 "Permutations" is the standard permutation problem:

Given an array `nums` **with no duplicate numbers**, return all of its possible **permutations**.

The function signature is as follows:

```java
List<List<Integer>> permute(int[] nums)
```

For example, given `nums = [1,2,3]`, the function should return:

```java
[
    [1,2,3],[1,3,2],
    [2,1,3],[2,3,1],
    [3,1,2],[3,2,1]
]
```



The combination/subset problems we just covered use the `start` variable to make sure that only elements in `nums[start+1..]` can appear after `nums[start]`. Fixing the relative positions of the elements guarantees that no duplicate subsets appear.

**But the permutation problem itself asks you to enumerate the positions of the elements, and elements to the left of `nums[i]` can also appear after `nums[i]`. So the previous approach no longer works, and we need an extra `used` array to mark which elements can still be chosen**.

The standard permutation problem can be abstracted into the following N-ary tree:

![](https://labuladong.online/algo/images/permutation/7.jpeg)

We use the `used` array to mark elements already on the path to avoid choosing them again, and then collect the values at all leaf nodes, which are all the permutations:

```java
class Solution {

    List<List<Integer>> res = new LinkedList<>();
    // record the recursive path of the backtracking algorithm
    LinkedList<Integer> track = new LinkedList<>();
    // elements in track are marked as true
    boolean[] used;

    // main function, input a set of non-repeating numbers and return all their permutations
    public List<List<Integer>> permute(int[] nums) {
        used = new boolean[nums.length];
        backtrack(nums);
        return res;
    }

    // core function of the backtracking algorithm
    void backtrack(int[] nums) {
        // base case, reached a leaf node
        if (track.size() == nums.length) {
            // collect the value at the leaf node
            res.add(new LinkedList(track));
            return;
        }

        // standard backtracking framework
        for (int i = 0; i < nums.length; i++) {
            // element already in track, cannot be chosen again
            if (used[i]) {
                continue;
            }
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
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/permutations/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🎃 Code Visualization 🎃</strong>
</summary>
</details>
</a>
<hr/>



With that, the permutation problem is solved.

But what if the problem doesn't ask for full permutations, but for permutations with `k` elements?

That's also simple: change the base case of the `backtrack` function to collect only the values of the nodes on level `k`:

```java
// core function of the backtracking algorithm
void backtrack(int[] nums, int k) {
    // base case, reached level k, collect the value of the node
    if (track.size() == k) {
        // the value of a node on level k is a permutation of size k
        res.add(new LinkedList(track));
        return;
    }

    // standard backtracking framework
    for (int i = 0; i < nums.length; i++) {
        // ...
        backtrack(nums, k);
        // ...
    }
}
```

## Subsets/Combinations (Duplicate Elements, No Reuse)

In the standard subset problem we just covered, the input `nums` has no duplicate elements. But what if there are duplicates?

LeetCode problem 90 "Subsets II" is exactly such a problem:

Given an integer array `nums` that may contain duplicate elements, return all possible subsets of the array.

The function signature is as follows:

```java
List<List<Integer>> subsetsWithDup(int[] nums)
```

For example, given `nums = [1,2,2]`, you should output:

```java
[ [],[1],[2],[1,2],[2,2],[1,2,2] ]
```

Of course, strictly speaking a "set" should not contain duplicate elements, but since the problem puts it this way, let's ignore this detail. Thinking carefully about how to solve the problem is what matters.

Take `nums = [1,2,2]` as an example. To show that the two `2`s are different elements, from now on we write it as `nums = [1,2,2']`.

Drawing the tree structure of the subsets following the previous approach, it is clear that two adjacent branches with the same value produce duplicates:

![](https://labuladong.online/algo/images/permutation/8.jpeg)

```text
[ 
    [],
    [1],[2],[2'],
    [1,2],[1,2'],[2,2'],
    [1,2,2']
]
```

You can see that the two results `[2]` and `[1,2]` are duplicated, so we need pruning. If a node has several adjacent branches with the same value, we traverse only the first one and cut off the rest without traversing them:

![](https://labuladong.online/algo/images/permutation/9.jpeg)

**In the code, we need to sort first so that equal elements are next to each other. If we find `nums[i] == nums[i-1]`, we skip**:

```java
class Solution {

    List<List<Integer>> res = new LinkedList<>();
    LinkedList<Integer> track = new LinkedList<>();

    public List<List<Integer>> subsetsWithDup(int[] nums) {
        // sort first so that equal elements are next to each other
        Arrays.sort(nums);
        backtrack(nums, 0);
        return res;
    }

    void backtrack(int[] nums, int start) {
        // preorder position, the value of every node is a subset
        res.add(new LinkedList<>(track));
        
        for (int i = start; i < nums.length; i++) {
            // pruning logic: among adjacent branches with the same value, traverse only the first
            if (i > start && nums[i] == nums[i - 1]) {
                continue;
            }
            track.addLast(nums[i]);
            backtrack(nums, i + 1);
            track.removeLast();
        }
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/subsets-ii/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌈 Code Visualization 🌈</strong>
</summary>
</details>
</a>
<hr/>



This code is almost the same as the code for the standard subset problem; it just adds the sorting and pruning logic.

As for why we prune this way, it should be easy to understand with the earlier diagram. With that, the subset problem with duplicate elements is also solved.

**We said that combination problems and subset problems are equivalent**, so let's look directly at a combination problem, LeetCode problem 40 "Combination Sum II":

Given `candidates` and a target sum `target`, find all combinations in `candidates` that sum to `target`.

`candidates` may contain duplicate elements, and each number in it can be used at most once.

This is called a combination problem, but asked another way it becomes a subset problem: compute all the subsets of `candidates` that sum to `target`.

So how do we solve it?

Compared with the solution to the subset problem, we only need an extra `trackSum` variable to record the sum of the elements on the backtracking path, and then adjust the base case:

```java
class Solution {

    List<List<Integer>> res = new LinkedList<>();
    // record the backtracking path
    LinkedList<Integer> track = new LinkedList<>();
    // record the sum of the elements in track
    int trackSum = 0;

    public List<List<Integer>> combinationSum2(int[] candidates, int target) {
        if (candidates.length == 0) {
            return res;
        }
        // sort first so that equal elements are next to each other
        Arrays.sort(candidates);
        backtrack(candidates, 0, target);
        return res;
    }

    // main function of the backtracking algorithm
    void backtrack(int[] nums, int start, int target) {
        // base case, reached the target sum, found a valid combination
        if (trackSum == target) {
            res.add(new LinkedList<>(track));
            return;
        }
        // base case, exceeded the target sum, stop right away
        if (trackSum > target) {
            return;
        }

        // standard backtracking framework
        for (int i = start; i < nums.length; i++) {
            // pruning logic: among branches with the same value, traverse only the first
            if (i > start && nums[i] == nums[i - 1]) {
                continue;
            }
            // make a choice
            track.add(nums[i]);
            trackSum += nums[i];
            // recursively traverse the next level of the backtracking tree
            backtrack(nums, i + 1, target);
            // undo the choice
            track.removeLast();
            trackSum -= nums[i];
        }
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/combination-sum-ii/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🎃 Code Visualization 🎃</strong>
</summary>
</details>
</a>
<hr/>



## Permutations (Duplicate Elements, No Reuse)

If the input of a permutation problem contains duplicates, it is slightly more complex than the subset/combination problem. Let's look at LeetCode problem 47 "Permutations II":

Given a sequence `nums` that may contain duplicate numbers, write an algorithm that returns all possible permutations. The function signature is as follows:

```java
List<List<Integer>> permuteUnique(int[] nums)
```

For example, given `nums = [1,2,2]`, the function returns:

```java
[ [1,2,2],[2,1,2],[2,2,1] ]
```

Let's look at the solution code first:

```java
class Solution {

    List<List<Integer>> res = new LinkedList<>();
    LinkedList<Integer> track = new LinkedList<>();
    boolean[] used;

    public List<List<Integer>> permuteUnique(int[] nums) {
        // sort first so that equal elements are next to each other
        Arrays.sort(nums);
        used = new boolean[nums.length];
        backtrack(nums);
        return res;
    }

    void backtrack(int[] nums) {
        if (track.size() == nums.length) {
            res.add(new LinkedList(track));
            return;
        }

        for (int i = 0; i < nums.length; i++) {
            if (used[i]) {
                continue;
            }
            // newly added pruning logic, fixes the relative positions of equal elements in the permutation
            if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) {
                continue;
            }
            track.add(nums[i]);
            used[i] = true;
            backtrack(nums);
            track.removeLast();
            used[i] = false;
        }
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/permutations-ii/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🎃 Code Visualization 🎃</strong>
</summary>
</details>
</a>
<hr/>



Compare this with the earlier solution code for standard permutations, and you'll find only two differences:

1. `nums` is sorted.

2. An extra line of pruning logic is added.

By analogy with the subset/combination problems whose input contains duplicates, you can probably tell that this is done to prevent duplicate results.

But note that the pruning logic for permutation problems is slightly different from that for subset/combination problems: there is an additional check, `!used[i - 1]`.

This part takes a bit of skill to understand, so let me explain it slowly. To make it easier to study, we still mark equal elements with a superscript `'` to tell them apart.

Suppose the input is `nums = [1,2,2']`. The standard permutation algorithm gives the following answer:





```
[
    [1,2,2'],[1,2',2],
    [2,1,2'],[2,2',1],
    [2',1,2],[2',2,1]
]
```



Obviously, this result contains duplicates. For example, `[1,2,2']` and `[1,2',2]` should count as the same permutation, but they are counted as two different ones.

So the key now is: how do we design the pruning logic to remove such duplicates?

**The answer is to keep the relative positions of equal elements unchanged in the permutation**.

For example, with `nums = [1,2,2']`, I keep `2` always in front of `2'` in the permutation.

This way, only 3 of the 6 permutations above satisfy the condition:

```
[ [1,2,2'],[2,1,2'],[2,2',1] ]
```

And this is the correct answer.

Going further, if `nums = [1,2,2',2'']`, I only need to fix the relative positions of the duplicate element `2`, say `2 -> 2' -> 2''`, and I can also get all the permutations without duplicates.

If you think about it carefully, the principle should be easy to understand:

**The standard permutation algorithm produces duplicates because it treats the sequences formed by arranging equal elements as different sequences, when in fact they should be the same. If we fix the order of the sequence formed by equal elements, duplicates are naturally avoided**.

Now look at how this pruning logic is reflected in the code:





```java
// newly added pruning logic, fixes the relative positions of equal elements in the permutation
if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) {
    // if the previous adjacent equal element has not been used, skip
    continue;
}
// choose nums[i]
```



**When there are duplicate elements, for example with the input `nums = [1,2,2',2'']`, `2'` is chosen only if `2` has already been used, and likewise `2''` is chosen only if `2'` has already been used. This guarantees that the relative positions of equal elements in the permutation are fixed**.

Let me expand on this a little. If you change `!used[i - 1]` to `used[i - 1]` in the pruning logic above, you can still pass all the test cases, but the efficiency drops. Why is that?

This change doesn't cause errors because it is equivalent to maintaining the relative order `2'' -> 2' -> 2`, which also removes duplicates in the end.

But why does writing it this way lower the efficiency? Because it doesn't cut off enough branches.

For example, given `nums = [2,2',2'']`, the resulting backtracking tree is as follows:

![](https://labuladong.online/algo/images/permutation/12.jpeg)

If green branches represent the paths traversed by the `backtrack` function and red branches represent where the pruning logic is triggered, then the backtracking tree you get with the `!used[i - 1]` pruning logic looks like this:

![](https://labuladong.online/algo/images/permutation/13.jpeg)

And the backtracking tree you get with the `used[i - 1]` pruning logic is as follows:

![](https://labuladong.online/algo/images/permutation/14.jpeg)

As you can see, the `!used[i - 1]` pruning logic cuts cleanly, while the `used[i - 1]` pruning logic, although it also gives results without duplicates, cuts off fewer branches and does more wasted computation, so it is less efficient.

You can use the "Edit" button on the visualization panel to modify the code and verify this yourself. See how the backtracking trees produced by the two versions differ:


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/permutations-ii/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>👾 Code Visualization 👾</strong>
</summary>
</details>
</a>
<hr/>

Of course, some readers have also proposed other pruning ideas for removing duplicate permutations:

```java
void backtrack(int[] nums, LinkedList<Integer> track) {
    if (track.size() == nums.length) {
        res.add(new LinkedList(track));
        return;
    }

    // record the value of the element on the previous branch
    // the problem says -10 <= nums[i] <= 10, so initialize to a special value
    int prevNum = -666;
    for (int i = 0; i < nums.length; i++) {
        // exclude invalid choices
        if (used[i]) {
            continue;
        }
        if (nums[i] == prevNum) {
            continue;
        }

        track.add(nums[i]);
        used[i] = true;
        // record the value on this branch
        prevNum = nums[i];

        backtrack(nums, track);

        track.removeLast();
        used[i] = false;
    }
}
```

This idea is also correct. Imagine that a node has identical branches:

![](https://labuladong.online/algo/images/permutation/11.jpeg)

If nothing is done, the subtrees under these identical branches will look exactly the same, so duplicate permutations will appear.

Because all equal elements are next to each other after sorting, we only need `prevNum` to record the value of the previous branch. Then we can avoid traversing branches with the same value, which avoids producing identical subtrees and, in the end, avoids duplicate permutations.

OK, with that, the permutation problem with duplicate input is also solved.

## Subsets/Combinations (Unique Elements, Reuse Allowed)

We've finally reached the last type: the input array has no duplicate elements, but each element can be used an unlimited number of times.

Let's look directly at LeetCode problem 39 "Combination Sum":

Given an integer array `candidates` with no duplicate elements and a target sum `target`, find all combinations in `candidates` whose numbers sum to the target `target`. Each number in `candidates` can be chosen an unlimited number of times.

The function signature is as follows:

```java
List<List<Integer>> combinationSum(int[] candidates, int target)
```

For example, given `candidates = [1,2,3], target = 3`, the algorithm should return:

```
[ [1,1,1],[1,2],[3] ]
```

This is called a combination problem, but it is actually also a subset problem: which subsets of `candidates` sum to `target`?

To solve this type of problem, we also have to go back to the backtracking tree. **Let's first think about this: how does the standard subset/combination problem make sure that elements are not reused**?

The answer lies in the `start` parameter passed in when `backtrack` recurses:

```java
// backtracking framework for combinations without reuse
void backtrack(int[] nums, int start) {
    for (int i = start; i < nums.length; i++) {
        // ...
        // recursively traverse the next level of the backtracking tree, note the parameters
        backtrack(nums, i + 1);
        // ...
    }
}
```

This `i` starts from `start`, so the next level of the backtracking tree starts from `start + 1`, which guarantees that the element `nums[start]` is not reused:

![](https://labuladong.online/algo/images/permutation/1.jpeg)

Conversely, if I want each element to be reusable, I just need to change `i + 1` to `i`:

```java
// backtracking framework for combinations with reuse
void backtrack(int[] nums, int start) {
    for (int i = start; i < nums.length; i++) {
        // ...
        // recursively traverse the next level of the backtracking tree, note the parameters
        backtrack(nums, i);
        // ...
    }
}
```

This is like adding a branch to the previous backtracking tree. While traversing this tree, an element can be used an unlimited number of times:

![](https://labuladong.online/algo/images/permutation/10.jpeg)

Of course, this way the backtracking tree will keep growing forever, so our recursive function needs a suitable base case to end the algorithm: once the path sum is greater than `target`, there is no need to traverse further.

The solution code for this problem is as follows:

```java
class Solution {

    List<List<Integer>> res = new LinkedList<>();
    // record the backtracking path
    LinkedList<Integer> track = new LinkedList<>();
    // record the path sum in track
    int trackSum = 0;

    public List<List<Integer>> combinationSum(int[] candidates, int target) {
        if (candidates.length == 0) {
            return res;
        }
        backtrack(candidates, 0, target);
        return res;
    }

    // main function of the backtracking algorithm
    void backtrack(int[] nums, int start, int target) {
        // base case, found the target sum, record the result
        if (trackSum == target) {
            res.add(new LinkedList<>(track));
            return;
        }
        // base case, exceeded the target sum, stop traversing down
        if (trackSum > target) {
            return;
        }
        // standard backtracking framework
        for (int i = start; i < nums.length; i++) {
            // choose nums[i]
            trackSum += nums[i];
            track.add(nums[i]);
            // recursively traverse the next level of the backtracking tree
            backtrack(nums, i, target);
            // the same element can be reused, note the parameters
            // undo the choice nums[i]
            trackSum -= nums[i];
            track.removeLast();
        }
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/combination-sum/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🍭 Code Visualization 🍭</strong>
</summary>
</details>
</a>
<hr/>



## Permutations (Unique Elements, Reuse Allowed)

No problem on LeetCode tests this scenario directly. Let's first think about it: if the elements in the `nums` array have no duplicates and can be reused, what permutations are there?

For example, given `nums = [1,2,3]`, there are 3^3 = 27 permutations under this condition:

```java
[
  [1,1,1],[1,1,2],[1,1,3],[1,2,1],[1,2,2],[1,2,3],[1,3,1],[1,3,2],[1,3,3],
  [2,1,1],[2,1,2],[2,1,3],[2,2,1],[2,2,2],[2,2,3],[2,3,1],[2,3,2],[2,3,3],
  [3,1,1],[3,1,2],[3,1,3],[3,2,1],[3,2,2],[3,2,3],[3,3,1],[3,3,2],[3,3,3]
]
```

**The standard permutation algorithm uses the `used` array for pruning to avoid using the same element twice. If elements are allowed to be reused, just let yourself go and remove all the pruning logic based on the `used` array**.

Then this problem is simple. The code is as follows:

```java
class Solution {

    List<List<Integer>> res = new LinkedList<>();
    LinkedList<Integer> track = new LinkedList<>();

    public List<List<Integer>> permuteRepeat(int[] nums) {
        backtrack(nums);
        return res;
    }

    // core function of the backtracking algorithm
    void backtrack(int[] nums) {
        // base case, reached a leaf node
        if (track.size() == nums.length) {
            // collect the value at the leaf node
            res.add(new LinkedList(track));
            return;
        }

        // standard backtracking framework
        for (int i = 0; i < nums.length; i++) {
            // make a choice
            track.add(nums[i]);
            // go to the next level of the backtracking tree
            backtrack(nums);
            // undo the choice
            track.removeLast();
        }
    }
}
```

At this point, we have covered all nine variations of permutation/combination/subset problems.

## Summary

Let's review how the three forms of permutation/combination/subset problems differ in code.

Since subset problems and combination problems are essentially the same, with only some differences in the base case, we'll look at the two together.

**Form 1: Elements are unique and cannot be reused, that is, all elements in `nums` are unique and each can be used at most once**. The core `backtrack` code is as follows:

```java
// backtracking framework for combination/subset problems
void backtrack(int[] nums, int start) {
    // standard backtracking framework
    for (int i = start; i < nums.length; i++) {
        // make a choice
        track.addLast(nums[i]);
        // note the parameters
        backtrack(nums, i + 1);
        // undo the choice
        track.removeLast();
    }
}

// backtracking framework for permutation problems
void backtrack(int[] nums) {
    for (int i = 0; i < nums.length; i++) {
        // pruning logic
        if (used[i]) {
            continue;
        }
        // make a choice
        used[i] = true;
        track.addLast(nums[i]);

        backtrack(nums);
        // undo the choice
        track.removeLast();
        used[i] = false;
    }
}
```

**Form 2: Elements may be duplicated but cannot be reused, that is, `nums` may contain duplicate elements and each element can be used at most once**. The key is sorting and pruning. The core `backtrack` code is as follows:

```java
Arrays.sort(nums);
// backtracking framework for combination/subset problems
void backtrack(int[] nums, int start) {
    // standard backtracking framework
    for (int i = start; i < nums.length; i++) {
        // pruning logic, skip adjacent branches with the same value
        if (i > start && nums[i] == nums[i - 1]) {
            continue;
        }
        // make a choice
        track.addLast(nums[i]);
        // note the parameters
        backtrack(nums, i + 1);
        // undo the choice
        track.removeLast();
    }
}


Arrays.sort(nums);
// backtracking framework for permutation problems
void backtrack(int[] nums) {
    for (int i = 0; i < nums.length; i++) {
        // pruning logic
        if (used[i]) {
            continue;
        }
        // pruning logic, fix the relative positions of equal elements in the permutation
        if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) {
            continue;
        }
        // make a choice
        used[i] = true;
        track.addLast(nums[i]);

        backtrack(nums);
        // undo the choice
        track.removeLast();
        used[i] = false;
    }
}
```

**Form 3: Elements are unique and can be reused, that is, all elements in `nums` are unique and each can be used any number of times**. Just remove the deduplication logic. The core `backtrack` code is as follows:

```java
// backtracking framework for combination/subset problems
void backtrack(int[] nums, int start) {
    // standard backtracking framework
    for (int i = start; i < nums.length; i++) {
        // make a choice
        track.addLast(nums[i]);
        // note the parameters
        backtrack(nums, i);
        // undo the choice
        track.removeLast();
    }
}

// backtracking framework for permutation problems
void backtrack(int[] nums) {
    for (int i = 0; i < nums.length; i++) {
        // make a choice
        track.addLast(nums[i]);
        backtrack(nums);
        // undo the choice
        track.removeLast();
    }
}
```

As long as you think from the perspective of trees, these problems look complex and varied but can actually be solved by tweaking the base case. This is also why I stress the importance of tree problems in [The Framework Thinking for Learning Data Structures and Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/) and [Core Principles of Binary Tree Algorithms](https://labuladong.online/algo/essential-technique/binary-tree-summary/).

If you've made it this far, you really deserve a round of applause. I believe that when you run into all kinds of messy algorithm problems in the future, you'll be able to see through to their essence at a glance and handle them all with the same approach. Also, to keep the length under control, this article doesn't analyze the complexity of these algorithms. You can use the complexity analysis methods I covered in [A Practical Guide to Time and Space Complexity Analysis](https://labuladong.online/algo/essential-technique/complexity-analysis/) to try analyzing it yourself.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [[Practice] Classic Backtracking Exercises I](https://labuladong.online/algo/problem-set/backtrack-i/)
 - [[Practice] Classic Backtracking Exercises II](https://labuladong.online/algo/problem-set/backtrack-ii/)
 - [[Practice] Classic Backtracking Exercises III](https://labuladong.online/algo/problem-set/backtrack-iii/)
 - [Core Principles of Binary Tree Algorithms](https://labuladong.online/algo/essential-technique/binary-tree-summary/)
 - [Shifting Between Dynamic Programming and Backtracking Thinking](https://labuladong.online/algo/dynamic-programming/word-break/)
 - [Backtracking Algorithm Framework](https://labuladong.online/algo/essential-technique/backtrack-framework/)
 - [The Framework Thinking for Learning Data Structures and Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/)
 - [The Ball-and-Box Model: Two Perspectives on Backtracking Enumeration](https://labuladong.online/algo/practice-in-action/two-views-of-backtrack/)
 - [A Practical Guide to Time and Space Complexity Analysis](https://labuladong.online/algo/essential-technique/complexity-analysis/)
 - [Answers to Some Questions about Backtracking/DFS Algorithms](https://labuladong.online/algo/essential-technique/backtrack-vs-dfs/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [1079. Letter Tile Possibilities](https://leetcode.com/problems/letter-tile-possibilities/?show=1) | [1079. Letter Tile Possibilities](https://leetcode.cn/problems/letter-tile-possibilities/?show=1) | 🟠 |
| [131. Palindrome Partitioning](https://leetcode.com/problems/palindrome-partitioning/?show=1) | [131. Palindrome Partitioning](https://leetcode.cn/problems/palindrome-partitioning/?show=1) | 🟠 |
| [17. Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/?show=1) | [17. Letter Combinations of a Phone Number](https://leetcode.cn/problems/letter-combinations-of-a-phone-number/?show=1) | 🟠 |
| [254. Factor Combinations](https://leetcode.com/problems/factor-combinations/?show=1)🔒 | [254. Factor Combinations](https://leetcode.cn/problems/factor-combinations/?show=1)🔒 | 🟠 |
| [267. Palindrome Permutation II](https://leetcode.com/problems/palindrome-permutation-ii/?show=1)🔒 | [267. Palindrome Permutation II](https://leetcode.cn/problems/palindrome-permutation-ii/?show=1)🔒 | 🟠 |
| [368. Largest Divisible Subset](https://leetcode.com/problems/largest-divisible-subset/?show=1) | [368. Largest Divisible Subset](https://leetcode.cn/problems/largest-divisible-subset/?show=1) | 🟠 |
| [491. Non-decreasing Subsequences](https://leetcode.com/problems/non-decreasing-subsequences/?show=1) | [491. Non-decreasing Subsequences](https://leetcode.cn/problems/non-decreasing-subsequences/?show=1) | 🟠 |
| [638. Shopping Offers](https://leetcode.com/problems/shopping-offers/?show=1) | [638. Shopping Offers](https://leetcode.cn/problems/shopping-offers/?show=1) | 🟠 |
| [967. Numbers With Same Consecutive Differences](https://leetcode.com/problems/numbers-with-same-consecutive-differences/?show=1) | [967. Numbers With Same Consecutive Differences](https://leetcode.cn/problems/numbers-with-same-consecutive-differences/?show=1) | 🟠 |
| [996. Number of Squareful Arrays](https://leetcode.com/problems/number-of-squareful-arrays/?show=1) | [996. Number of Squareful Arrays](https://leetcode.cn/problems/number-of-squareful-arrays/?show=1) | 🔴 |
| - | [Sword Offer 38. Permutations of a String](https://leetcode.cn/problems/zi-fu-chuan-de-pai-lie-lcof/?show=1) | 🟠 |
| - | [Sword Offer II 079. All Subsets](https://leetcode.cn/problems/TVdhkn/?show=1) | 🟠 |
| - | [Sword Offer II 080. Combinations with k Elements](https://leetcode.cn/problems/uUsW3B/?show=1) | 🟠 |
| - | [Sword Offer II 081. Combinations Allowing Repeated Selection of Elements](https://leetcode.cn/problems/Ygoe9J/?show=1) | 🟠 |
| - | [Sword Offer II 083. Permutations of a Set with No Duplicate Elements](https://leetcode.cn/problems/VvJkup/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)