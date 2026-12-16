# Backtracking in Practice: Partitioning a Set



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [698. Partition to K Equal Sum Subsets](https://leetcode.com/problems/partition-to-k-equal-sum-subsets/) | [698. Partition to K Equal Sum Subsets](https://leetcode.cn/problems/partition-to-k-equal-sum-subsets/) | 🟠 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [N-ary Tree Structure and Traversal Framework](https://labuladong.online/algo/data-structure-basic/n-ary-tree-traverse-basic/)
> - [Binary Tree Algorithms (Core Principles)](https://labuladong.online/algo/essential-technique/binary-tree-summary/)
> - [Backtracking Algorithm Framework](https://labuladong.online/algo/essential-technique/backtrack-framework/)
> - [The Ball-and-Box Model: Two Perspectives on Backtracking Enumeration](https://labuladong.online/algo/practice-in-action/two-views-of-backtrack/)


I have said before that backtracking is the most useful algorithm in written tests. Whenever you have no idea, just solve it by brute force with backtracking. Even if it can't pass all the test cases, it will pass at least some. The technique of backtracking is not difficult either: it is the process of enumerating a decision tree. You just need to "make a choice" before the recursion and "undo the choice" after the recursion.

**However, even with brute-force enumeration, some approaches are better than others**. In this article, we look at a very classic backtracking problem, LeetCode problem 698 "Partition to K Equal Sum Subsets". This problem can help you understand the backtracking way of thinking more deeply and write backtracking functions with ease.

The problem is very simple:

You are given an array `nums` and a positive integer `k`. Determine whether `nums` can be divided into `k` subsets with equal element sums.

The function signature is as follows:

```java
boolean canPartitionKSubsets(int[] nums, int k);
```

> [!NOTE]
> We covered a subset partition problem before in [Knapsack Problem: Subset Partition](https://labuladong.online/algo/dynamic-programming/knapsack2/), but that problem only asks us to split the set into two equal subsets, so it can be converted into a knapsack problem and solved with dynamic programming techniques.
> 
> Why can splitting into two equal subsets be converted into a knapsack problem and solved with dynamic programming, while splitting into `k` equal subsets can't be converted into a knapsack problem and can only be solved by brute-force enumeration with backtracking? Please try to think about it yourself first.

> [!NOTE]
> Why can splitting into two equal subsets be converted into a knapsack problem?
> 
> In the scenario of [Knapsack Problem: Subset Partition](https://labuladong.online/algo/dynamic-programming/knapsack2/), there is one knapsack and several items, and each item has **two choices**: "put into the knapsack" or "not put into the knapsack". When splitting the original set `S` into two equal subsets `S_1, S_2`, each element in `S` also has **two choices**: "put into `S_1`" or "not put into `S_1` (put into `S_2`)". In this case the enumeration approach is actually the same as in the knapsack problem.
> 
> But if you want to split `S` into `k` equal subsets, each element in `S` has **`k` choices**. This is fundamentally different from the standard knapsack scenario, so the knapsack approach can't be applied.







## Approach to the Problem

Back to the main topic. This problem asks for a subset partition. Subset problems differ from permutation and combination problems, but we can borrow the abstraction of the "ball-and-box model" and solve this subset partition problem from two different perspectives.

To split an array `nums` of `n` numbers into `k` sets with the same sum, you can imagine distributing `n` numbers into `k` "buckets", such that the sums of the numbers in these `k` "buckets" are the same in the end.

The earlier article [Understanding Backtracking with the Ball-and-Box Model](https://labuladong.online/algo/practice-in-action/two-views-of-backtrack/) discussed this: what is the key to backtracking?

The key is knowing how to "make choices", so that you can enumerate with a recursive function.

Then, imitating how we derived the permutation formula, we can also take two perspectives when distributing `n` numbers into `k` buckets:

**Perspective one: if we take the perspective of the `n` numbers, each number has to choose one of the `k` buckets to enter**.

![](https://labuladong.online/algo/images/set-split/5.jpeg)

**Perspective two: if we take the perspective of the `k` buckets, each bucket has to traverse the `n` numbers in `nums` and choose whether to put the current number into itself**.

![](https://labuladong.online/algo/images/set-split/6.jpeg)

You may ask, what is the difference between these two perspectives?

As with the permutations and subsets discussed before, enumerating from different perspectives gives the same result, but the logic of the solution code differs, the concrete implementation differs, and the time and space complexity may differ too. We need to choose the solution with lower complexity.

## From the Perspective of the Numbers

Everyone surely knows how to traverse the `nums` array with a for loop:





```java
for (int index = 0; index < nums.length; index++) {
    print(nums[index]);
}
```



Do you know how to traverse an array recursively? It is actually simple too:





```java
void traverse(int[] nums, int index) {
    if (index == nums.length) {
        return;
    }
    print(nums[index]);
    traverse(nums, index + 1);
}
```



Just call `traverse(nums, 0)`, and the effect is exactly the same as the for loop.

Back to this problem. From the perspective of the numbers, choosing among `k` buckets, the for loop version looks like this:

```java
// k buckets (sets), recording the sum of the numbers in each bucket
int[] bucket = new int[k];

// enumerate each number in nums
for (int index = 0; index < nums.length; index++) {
    // enumerate each bucket
    for (int i = 0; i < k; i++) {
        // nums[index] chooses whether to enter the i-th bucket
        // ...
    }
}
```

If we change it to a recursive form, it is the following code logic:

```java
// k buckets (sets), recording the sum of the numbers in each bucket
int[] bucket = new int[k];

// enumerate each number in nums
void backtrack(int[] nums, int index) {
    // base case
    if (index == nums.length) {
        return;
    }
    // enumerate each bucket
    for (int i = 0; i < bucket.length; i++) {
        // choose to put it into the i-th bucket
        bucket[i] += nums[index];
        // recursively enumerate the choices of the next number
        backtrack(nums, index + 1);
        // undo the choice
        bucket[i] -= nums[index];
    }
}
```

Although the code above is only the enumeration logic and can't solve our problem yet, it just needs a little improvement:

```java
class Solution {
    public boolean canPartitionKSubsets(int[] nums, int k) {
        // rule out some basic cases
        if (k > nums.length) return false;
        int sum = 0;
        for (int v : nums) sum += v;
        if (sum % k != 0) return false;

        // k buckets (sets), recording the sum of the numbers in each bucket
        int[] bucket = new int[k];
        // the sum each bucket (set) should have in theory
        int target = sum / k;
        // enumerate to see whether nums can be split into k subsets with sum target
        return backtrack(nums, 0, bucket, target);
    }

    // recursively enumerate each number in nums
    boolean backtrack(
        int[] nums, int index, int[] bucket, int target) {

        if (index == nums.length) {
            // check whether the sum of every bucket is target
            for (int i = 0; i < bucket.length; i++) {
                if (bucket[i] != target) {
                    return false;
                }
            }
            // nums is successfully split into k subsets
            return true;
        }
        
        // enumerate the buckets nums[index] may go into
        for (int i = 0; i < bucket.length; i++) {
            // pruning, the bucket is full
            if (bucket[i] + nums[index] > target) {
                continue;
            }
            // put nums[index] into bucket[i]
            bucket[i] += nums[index];
            // recursively enumerate the choices of the next number
            if (backtrack(nums, index + 1, bucket, target)) {
                return true;
            }
            // undo the choice
            bucket[i] -= nums[index];
        }

        // nums[index] can't go into any bucket
        return false;
    }
}
```

With the groundwork above, I believe this code is fairly easy to understand. Actually, we can make one more optimization.

Look mainly at the recursive part of the `backtrack` function:

```java
for (int i = 0; i < bucket.length; i++) {
    // pruning
    if (bucket[i] + nums[index] > target) {
        continue;
    }

    if (backtrack(nums, index + 1, bucket, target)) {
        return true;
    }
}
```

**If we make as many cases as possible hit the pruning if branch, we can reduce the number of recursive calls and lower the running time to some extent**.

How can we hit this if branch as often as possible? Remember that our `index` parameter increases from 0, that is, we recursively traverse the `nums` array starting from 0.

If we sort the `nums` array in advance and put the large numbers first, the large numbers will be assigned to `bucket` first. Then for the later numbers, `bucket[i] + nums[index]` will be larger and more likely to trigger the pruning if condition.

So we can add some code to the previous code:

```java
boolean canPartitionKSubsets(int[] nums, int k) {
    // other code unchanged
    // ...
    // sort the nums array in descending order
    Arrays.sort(nums);
    // reverse the array to get a descending array
    for (i = 0, j = nums.length - 1; i < j; i++, j--) {
        int temp = nums[i];
        nums[i] = nums[j];
        nums[j] = temp;
    }
    // *****************
    return backtrack(nums, 0, bucket, target);
}
```

This solution can get the correct answer, but it takes a lot of time and can no longer pass all the test cases. Next, let's look at the solution from the other perspective.

## From the Perspective of the Buckets

As mentioned at the beginning of the article, **when enumerating from the perspective of the buckets, each bucket needs to traverse all the numbers in `nums` and decide whether to put the current number into the bucket. After one bucket is full, the next bucket has to be filled, until all the buckets are full**.

This approach can be expressed with the following code:

```java
// until all buckets are full
while (k > 0) {
    // record the sum of the numbers in the current bucket
    int bucket = 0;
    for (int i = 0; i < nums.length; i++) {
        // decide whether to put nums[i] into the current bucket
        if (canAdd(bucket, num[i])) {
            bucket += nums[i];
        }
        if (bucket == target) {
            // one bucket is full, fill the next bucket
            k--;
            break;
        }
    }
}
```

We can also rewrite this while loop as a recursive function, though it is slightly more complex than before. First, write a recursive `backtrack` function:

```java
boolean backtrack(int k, int bucket, int[] nums, int start, boolean[] used, int target);
```

Don't be scared by so many parameters, I will explain them one by one. If you have thoroughly understood the earlier article [Understanding Backtracking with the Ball-and-Box Model](https://labuladong.online/algo/practice-in-action/two-views-of-backtrack/), you can also write a backtracking function like this with ease.

The parameters of this `backtrack` function can be explained like this:

Bucket number `k` is now considering whether it should take in the element `nums[start]`; the sum of the numbers already in bucket number `k` is `bucket`; `used` marks whether an element has already been put into a bucket; `target` is the target sum each bucket needs to reach.

According to this function definition, we can call the `backtrack` function like this:

```java
class Solution {
    public boolean canPartitionKSubsets(int[] nums, int k) {
        // rule out some basic cases
        if (k > nums.length) return false;
        int sum = 0;
        for (int v : nums) sum += v;
        if (sum % k != 0) return false;
        
        boolean[] used = new boolean[nums.length];
        int target = sum / k;
        // bucket number k is empty at first, start making choices from nums[0]
        return backtrack(k, 0, nums, 0, used, target);
    }
}
```

Before implementing the logic of the `backtrack` function, let me repeat, from the perspective of the buckets:

1. We need to traverse all the numbers in `nums` and decide which numbers go into the current bucket.

2. If the current bucket is full (the sum of its numbers reaches `target`), let the next bucket start performing step 1.

The following code implements this logic:

```java
class Solution {
    public boolean canPartitionKSubsets(int[] nums, int k) {
        // see above
    }

    boolean backtrack(int k, int bucket, 
        int[] nums, int start, boolean[] used, int target) {
        // base case
        if (k == 0) {
            // all buckets are full, and all of nums must have been used
            // because target == sum / k
            return true;
        }
        if (bucket == target) {
            // the current bucket is full, recursively enumerate the choices of the next bucket
            // let the next bucket choose numbers starting from nums[0]
            return backtrack(k - 1, 0 ,nums, 0, used, target);
        }

        // look from start onward for a valid nums[i] to put into the current bucket
        for (int i = start; i < nums.length; i++) {
            // pruning
            if (used[i]) {
                // nums[i] has already been put into another bucket
                continue;
            }
            if (nums[i] + bucket > target) {
                // the current bucket can't hold nums[i]
                continue;
            }
            // make a choice, put nums[i] into the current bucket
            used[i] = true;
            bucket += nums[i];
            // recursively enumerate whether to put the next number into the current bucket
            if (backtrack(k, bucket, nums, i + 1, used, target)) {
                return true;
            }
            // undo the choice
            used[i] = false;
            bucket -= nums[i];
        }
        // all numbers have been enumerated and none can fill the current bucket
        return false;
    }
}
```

**This code can get the correct answer, but it is very inefficient. Let's think about whether there is still room for optimization**.

First, in this solution all buckets can be considered identical, but our backtracking algorithm treats them differently, and this causes repeated calculation.

What does that mean? Our backtracking algorithm, in the end, enumerates all possible combinations and then sees whether it can find `k` buckets (subsets) with sum `target`.

For example, in the following case with `target = 5`, the algorithm puts `1, 4` into the first bucket:

![](https://labuladong.online/algo/images/set-split/1.jpeg)

Now the first bucket is full, so it starts filling the second bucket, and the algorithm puts in `2, 3`:

![](https://labuladong.online/algo/images/set-split/2.jpeg)

And so on. It enumerates the remaining elements to make up several buckets (subsets) with sum 5.

But the question is, if it turns out in the end that `k` subsets with sum `target` can't be made, what will the algorithm do?

The backtracking algorithm will backtrack to the first bucket and start enumerating again. Now it knows that putting `1, 4` in the first bucket doesn't work, so it tries putting `2, 3` into the first bucket:

![](https://labuladong.online/algo/images/set-split/3.jpeg)

Now the first bucket is full, so it starts filling the second bucket, and the algorithm puts in `1, 4`:

![](https://labuladong.online/algo/images/set-split/4.jpeg)

OK, by now you should see the problem. This case is actually the same as the previous one. In other words, at this point you already know there is no need to continue enumerating, because `k` subsets with sum `target` certainly can't be made.

But our algorithm will still foolishly continue enumerating, because in its view, the elements in the first bucket and the second bucket are different, so these are two different cases.

So how do we make the algorithm smarter, so that it recognizes this situation and avoids redundant calculation?

Note that the `used` array must look the same in these two cases, so the `used` array can be considered the "state" in the backtracking process.

**So we can use a `memo` to record the current state of `used` whenever a bucket is full. If the current state of `used` has appeared before, there is no need to continue enumerating, which prunes the search and avoids redundant calculation**.

Some readers will surely ask, `used` is a boolean array, so how can it be stored as a key? This is really a small problem. For example, we can convert the array into a string, and then it can be stored as a key in a hash table.

Let's look at the implementation. We only need to modify the `backtrack` function slightly:

```java
class Solution {

    // memo, stores the states of the used array
    HashMap<String, Boolean> memo = new HashMap<>();

    public boolean canPartitionKSubsets(int[] nums, int k) {
        // see above
    }

    boolean backtrack(int k, int bucket, int[] nums, int start, boolean[] used, int target) {        
        // base case
        if (k == 0) {
            return true;
        }
        // convert the state of used into a string like [true, false, ...]
        // so that it can be stored in the HashMap
        String state = Arrays.toString(used);

        if (bucket == target) {
            // the current bucket is full, recursively enumerate the choices of the next bucket
            boolean res = backtrack(k - 1, 0, nums, 0, used, target);
            // store the current state and result in the memo
            memo.put(state, res);
            return res;
        }
        
        if (memo.containsKey(state)) {
            // if the current state has been calculated before, return directly, no more recursive enumeration
            return memo.get(state);
        }

        // other logic unchanged...
    }
}
```

If we submit this solution, we find that it still runs rather slowly. This time it is not because of redundant calculation in the algorithm's logic, but because of a problem in the code implementation.

**Because each recursive call has to convert the `used` array into a string, which is a considerable cost for the programming language, we can optimize further**.

Note the data size given by the problem, `nums.length <= 16`, which means the `used` array never has more than 16 elements. So we can use the "bitmap" technique and replace the `used` array with a `used` variable of type int.

Specifically, we can use the 1/0 of the `i`-th bit of the integer `used` (`(used >> i) & 1`) to represent the true/false of `used[i]`.

This way, we not only save space, but can also store the integer `used` directly in the HashMap as a key, saving the cost of converting an array to a string.

Here is the final solution code:

```java
class Solution {
    public boolean canPartitionKSubsets(int[] nums, int k) {
        // rule out some basic cases
        if (k > nums.length) return false;
        int sum = 0;
        for (int v : nums) sum += v;
        if (sum % k != 0) return false;
        
        // use the bitmap technique
        int used = 0;
        int target = sum / k;
        // bucket number k is empty at first, start making choices from nums[0]
        return backtrack(k, 0, nums, 0, used, target);
    }

    HashMap<Integer, Boolean> memo = new HashMap<>();

    boolean backtrack(int k, int bucket,
                    int[] nums, int start, int used, int target) {        
        // base case
        if (k == 0) {
            // all buckets are full, and all of nums must have been used
            return true;
        }
        if (bucket == target) {
            // the current bucket is full, recursively enumerate the choices of the next bucket
            // let the next bucket choose numbers starting from nums[0]
            boolean res = backtrack(k - 1, 0, nums, 0, used, target);
            // cache the result
            memo.put(used, res);
            return res;
        }
        
        if (memo.containsKey(used)) {
            // avoid redundant computation
            return memo.get(used);
        }

        for (int i = start; i < nums.length; i++) {
            // pruning
            // check whether the i-th bit is 1
            if (((used >> i) & 1) == 1) {
                // nums[i] has already been put into another bucket
                continue;
            }
            if (nums[i] + bucket > target) {
                continue;
            }
            // make a choice
            // set the i-th bit to 1
            used |= 1 << i;
            bucket += nums[i];
            // recursively enumerate whether to put the next number into the current bucket
            if (backtrack(k, bucket, nums, i + 1, used, target)) {
                return true;
            }
            // undo the choice
            // use XOR to restore the i-th bit to 0
            used ^= 1 << i;
            bucket -= nums[i];
        }

        return false;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/partition-to-k-equal-sum-subsets/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌟 Code Visualization 🌟</strong>
</summary>
</details>
</a>
<hr/>



With this, the second approach to this problem is also complete.

## Summary

Both approaches in this article can get the correct answer, but the first solution, even after the sorting optimization, is clearly much slower than the second. Why is that?

Let's analyze the time complexity of the two algorithms. Suppose the number of elements in `nums` is `n`.

First, the first solution, which enumerates from the perspective of the numbers. There are `n` numbers, and each number has `k` buckets to choose from, so the number of resulting combinations is `k^n`, and the time complexity is $O(k^n)$.

In the second solution, each bucket has to traverse `n` numbers, and for each number there are two choices, "put in" or "not put in", so there are `2^n` resulting combinations. We have `k` buckets, so the total time complexity is $O(k*2^n)$.

**Of course, this is a rough estimate of the upper bound of the worst-case complexity. The actual complexity must be much better, since we added so much pruning logic**. Still, the upper bound already shows that the first approach is much slower.

So who says backtracking involves no technique? Although backtracking is brute-force enumeration, there are smart ways and inefficient ways to enumerate. The key is whose "perspective" you enumerate from.

In plain words, we should try to go for "small amounts, many times". That is, it is better to make choices a few more times (a multiplicative relation) than to have a very large choice space (an exponential relation). Doing "choose one of `k`" `n` times and repeating that only once ($O(k^n)$) is much less efficient than doing "choose one of two" `n` times and repeating that `k` times ($O(k*2^n)$).

OK, we have enumerated this problem from two perspectives. Although there seems to be a lot of code, the core logic is similar. I believe this article will help you understand backtracking more deeply.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [[Practice] Classic Backtracking Exercises I](https://labuladong.online/algo/problem-set/backtrack-i/)
 - [Who Knew Dou Dizhu Could Involve Algorithms](https://labuladong.online/algo/practice-in-action/split-array-into-consecutive-subsequences/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [473. Matchsticks to Square](https://leetcode.com/problems/matchsticks-to-square/?show=1) | [473. Matchsticks to Square](https://leetcode.cn/problems/matchsticks-to-square/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)