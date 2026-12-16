# Dynamic Programming Design: Longest Increasing Subsequence



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [300. Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) | [300. Longest Increasing Subsequence](https://leetcode.cn/problems/longest-increasing-subsequence/) | 🟠 |
| [354. Russian Doll Envelopes](https://leetcode.com/problems/russian-doll-envelopes/) | [354. Russian Doll Envelopes](https://leetcode.cn/problems/russian-doll-envelopes/) | 🔴 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/)


Some readers may have read the earlier article [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/) and learned the dynamic programming pattern: find the "states" of the problem, clarify the meaning of the `dp` array/function, and define the base case. But they don't know how to determine the "choices", that is, they can't find the state transition relation, and still can't write a dynamic programming solution. What to do?

Don't worry. The difficulty of dynamic programming lies precisely in finding the correct state transition equation. This article uses the classic "longest increasing subsequence problem" to talk about a general technique for designing dynamic programming: **the idea of mathematical induction**.

The Longest Increasing Subsequence (LIS for short) is a very classic algorithm problem. The solution that comes to mind more easily is dynamic programming, with time complexity O(N^2). We will use this problem to explain, from simple to deep, how to find the state transition equation and how to write a dynamic programming solution. The solution that is harder to think of uses binary search, with time complexity O(NlogN). We will use a simple card game to help understand this clever solution.

LeetCode problem 300 "Longest Increasing Subsequence" is exactly this problem:





<Problem slug="longest-increasing-subsequence"/>

```java
// function signature
int lengthOfLIS(int[] nums);
```

For example, given the input `nums=[10,9,2,5,3,7,101,18]`, the longest increasing subsequence is `[2,3,7,101]`, so the output of the algorithm should be 4.

Note the difference between the terms "subsequence" and "substring": a substring must be contiguous, while a subsequence need not be. Now let's first design a dynamic programming algorithm to solve this problem.

## 1. Dynamic Programming Solution

The core design idea of dynamic programming is mathematical induction.

I believe everyone is familiar with mathematical induction. We learned it in high school, and the idea is very simple. For example, if we want to prove a mathematical conclusion, then **we first assume that the conclusion holds for `k < n`, and then based on this assumption, find a way to derive and prove that it also holds for `k = n`**. If we can prove it, then the conclusion holds for `k` equal to any number.

Similarly, when we design a dynamic programming algorithm, don't we need a dp array? We can assume that `dp[0...i-1]` have all been computed, and then ask ourselves: how do we compute `dp[i]` from these results?

You will understand once we take the longest increasing subsequence problem as an example. But first, we need to clearly define the meaning of the dp array, that is, what exactly does the value of `dp[i]` represent?

**Our definition is this: `dp[i]` is the length of the longest increasing subsequence ending with the number `nums[i]`**.

> [!NOTE]
> Why define it this way? This is a pattern for solving subsequence problems, and the later article [Dynamic Programming Template for Subsequence Problems](https://labuladong.online/algo/dynamic-programming/subsequence-problem/) summarizes several common patterns. After reading all the dynamic programming problems in this chapter, you will find that there are only a few ways to define the `dp` array.

From this definition, we can derive the base case: the initial value of `dp[i]` is 1, because the longest increasing subsequence ending with `nums[i]` must at least include itself.

Two examples:

![](https://labuladong.online/algo/images/lis/8.jpeg)

This GIF shows how the algorithm progresses:

![](https://labuladong.online/algo/images/lis/gif1.gif)

According to this definition, our final result (the maximum length of the subsequence) should be the maximum value in the dp array.





```java
int res = 0;
for (int i = 0; i < dp.length; i++) {
    res = Math.max(res, dp[i]);
}
return res;
```



Readers may ask: in the process above, each `dp[i]` was worked out by eye. How should we design the algorithm logic to correctly compute each `dp[i]`?

This is the main event of dynamic programming: how do we design the logic of the state transition so that it works correctly? Here we need to use the idea of mathematical induction:

**Suppose we already know all the results of `dp[0..4]`. How do we derive `dp[5]` from these known results**?

![](https://labuladong.online/algo/images/lis/6.jpeg)

According to our definition of the `dp` array, finding the value of `dp[5]` means finding the longest increasing subsequence ending with `nums[5]`.

**`nums[5] = 3`. Since we want an increasing subsequence, we only need to find the earlier subsequences that end with a number smaller than 3, and append 3 to the end of them. This forms a new increasing subsequence whose length is one more**.

Which elements before `nums[5]` are smaller than `nums[5]`? That's easy to compute: compare them with a for loop and you'll find these elements.

What is the length of the longest increasing subsequence ending with each of these elements? Recall our definition of the `dp` array: it records exactly the length of the longest increasing subsequence ending with each element.

In our example, `nums[0]` and `nums[4]` are both smaller than `nums[5]`. Then we compare the values of `dp[0]` and `dp[4]`, let `nums[5]` join the longer increasing subsequence, and get `dp[5] = 3`:





![](https://labuladong.online/algo/images/lis/7.jpeg)

```java
for (int j = 0; j < i; j++) {
    if (nums[i] > nums[j]) {
        dp[i] = Math.max(dp[i], dp[j] + 1);
    }
}
```



When `i = 5`, the logic of this code can compute `dp[5]`. In fact, at this point we have basically finished this algorithm problem.

Readers may ask: we only computed `dp[5]` just now, so how do we compute `dp[4]`, `dp[3]` and so on? Similar to mathematical induction, since you can already compute `dp[5]`, all the others can be computed too:





```java
for (int i = 0; i < nums.length; i++) {
    for (int j = 0; j < i; j++) {
        // find the elements in nums[0..i-1] that are smaller than nums[i]
        if (nums[i] > nums[j]) {
            // append nums[i] to the end, which forms an increasing subsequence of length dp[j] + 1
            // that ends with nums[i]
            dp[i] = Math.max(dp[i], dp[j] + 1);
        }
    }
}
```



Combined with the base case we just mentioned, let's look at the complete code:

```java
class Solution {
    public int lengthOfLIS(int[] nums) {
        // definition: dp[i] is the length of the longest increasing subsequence ending with the number nums[i]
        int[] dp = new int[nums.length];
        // base case: initialize the whole dp array to 1
        Arrays.fill(dp, 1);
        for (int i = 0; i < nums.length; i++) {
            for (int j = 0; j < i; j++) {
                if (nums[i] > nums[j]) {
                    dp[i] = Math.max(dp[i], dp[j] + 1);
                }
            }
        }
        
        int res = 0;
        for (int i = 0; i < dp.length; i++) {
            res = Math.max(res, dp[i]);
        }
        return res;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/longest-increasing-subsequence/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🎃 Code Visualization 🎃</strong>
</summary>
</details>
</a>
<hr/>



At this point, the problem is solved, with time complexity $O(N^2)$. Let's summarize how to find the state transition relation of dynamic programming:

1. Clarify the definition of the `dp` array. This step is important for any dynamic programming problem. If the definition is inappropriate or not clear enough, it will hinder the later steps.

2. Based on the definition of the `dp` array, use the idea of mathematical induction: assume `dp[0...i-1]` are all known, and find a way to compute `dp[i]`. Once this step is done, the whole problem is basically solved.

But if you can't complete this step, it's likely that the definition of the `dp` array is not appropriate and the meaning of the `dp` array needs to be redefined; or perhaps the information stored in the `dp` array is not enough to derive the next answer, and the `dp` array needs to be expanded to a 2D or even 3D array.

The current solution is standard dynamic programming, but for the longest increasing subsequence problem it is not optimal, and may not pass all the test cases. Now let's talk about a more efficient solution.







## 2. Binary Search Solution

The time complexity of this solution is $O(NlogN)$, but to be honest, normal people would hardly think of it (maybe people who have played certain card games could). So just get to know it. Normally, being able to give the dynamic programming solution is already very good.

From the problem statement, I can hardly imagine that this problem has anything to do with binary search. In fact, the longest increasing subsequence is related to a card game called patience game, and there is even a sorting method called patience sorting.

For simplicity, I will skip all the mathematical proofs below and use a simplified example to understand the idea of the algorithm.

First, you are given a row of playing cards. We process these cards one by one from left to right, like traversing an array, and in the end we need to divide them into several piles.

![](https://labuladong.online/algo/images/lis/poker1.jpeg)







**Processing these cards must follow these rules**:

A card can only be placed on top of a card with a larger value; if the current card's value is too large and there is no pile to place it on, create a new pile and put the card there; if the current card has multiple piles to choose from, place it on the leftmost one.

For example, the cards above will eventually be divided into these 5 piles (we consider card A to have the largest value and card 2 the smallest).

![](https://labuladong.online/algo/images/lis/poker2.jpeg)

Why place the card on the leftmost pile when there are multiple choices? Because this keeps the top cards of the piles in order (2, 4, 7, 8, Q). Proof omitted.

![](https://labuladong.online/algo/images/lis/poker3.jpeg)

By following the rules above, we can compute the longest increasing subsequence: the number of piles is the length of the longest increasing subsequence. Proof omitted.

![](https://labuladong.online/algo/images/lis/poker4.jpeg)

We just need to write code for the process of handling the cards. Each time we process a card, don't we need to find a suitable pile top to put it on? And aren't the top cards of the piles **sorted**? So binary search can be used here: use binary search to find the position where the current card should be placed.

> [!TIP]
> The earlier article [Binary Search Explained](https://labuladong.online/algo/essential-technique/binary-search-framework/) describes the details and variants of binary search in depth, and here it is applied perfectly. If you haven't read it, I strongly recommend doing so.

```java
class Solution {
    public int lengthOfLIS(int[] nums) {
        int[] top = new int[nums.length];
        // initialize the number of piles to 0
        int piles = 0;
        for (int i = 0; i < nums.length; i++) {
            // the card to be processed
            int poker = nums[i];

            // ***** binary search for the left boundary *****
            int left = 0, right = piles;
            while (left < right) {
                int mid = (left + right) / 2;
                if (top[mid] > poker) {
                    right = mid;
                } else if (top[mid] < poker) {
                    left = mid + 1;
                } else {
                    right = mid;
                }
            }
            // *********************************
            
            // no suitable pile found, create a new pile
            if (left == piles) piles++;
            // put this card on top of the pile
            top[left] = poker;
        }
        // the number of piles is the length of the LIS
        return piles;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/tutorial/mydata-lis/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🍭 Code Visualization 🍭</strong>
</summary>
</details>
</a>
<hr/>



That's it for the binary search solution.

This solution is indeed hard to think of. First, it involves mathematical proof. Who would think that following these rules gives the longest increasing subsequence? Second, it uses binary search. If you are not clear about the details of binary search, it's hard to write it correctly even when given the idea.

So just treat this method as an extension of your thinking. But you should fully understand the design method of dynamic programming: assume the previous answers are known, use the idea of mathematical induction to correctly derive and transition the states, and finally get the answer.







## 3. Extending to Two Dimensions

Let's look at an interesting problem that often appears in daily life, LeetCode problem 354 "Russian Doll Envelopes". First, the problem:

<Problem slug="russian-doll-envelopes" />

**This problem is actually a variant of the longest increasing subsequence. Because each valid nesting puts a smaller envelope inside a larger one, it's equivalent to finding a longest increasing subsequence in a 2D plane, whose length is the maximum number of envelopes that can be nested**.

The standard LIS algorithm described earlier can only find the longest subsequence in a 1D array, while our envelopes are represented by 2D pairs like `(w, h)`. How do we apply the LIS algorithm here?

![](https://labuladong.online/algo/images/nest-envelope/0.jpg)

Readers may think of computing the area with `w × h`, and then running the standard LIS algorithm on the areas. But with a little thought you will find that this doesn't work. For example, `1 × 10` is greater than `3 × 3`, but obviously these two envelopes cannot be nested in each other.







The solution to this problem is quite clever:

**First sort by width `w` in ascending order, and if `w` is the same, sort by height `h` in descending order; then take all the `h` values as an array, and the length of the LIS computed on this array is the answer**.

Let's draw a figure to understand it. First sort these pairs:

![](https://labuladong.online/algo/images/nest-envelope/1.jpg)

Then find the longest increasing subsequence on `h`. This subsequence is the optimal nesting scheme:

![](https://labuladong.online/algo/images/nest-envelope/2.jpg)

**So why can we find a sequence of mutually nestable envelopes this way**? A little thought makes it clear:

First, sorting the width `w` from small to large ensures that the `w` dimension can be nested, so we only need to focus on making the height `h` dimension nestable.

Second, two envelopes with the same `w` cannot contain each other. So for envelopes with the same width `w`, sorting the height `h` in descending order ensures that the 2D LIS does not contain multiple envelopes with the same `w` (because the problem says envelopes with the same width or height cannot be nested either).

Now the solution code:

```java
class Solution {
    // envelopes = [[w, h], [w, h]...]
    public int maxEnvelopes(int[][] envelopes) {
        int n = envelopes.length;
        // sort by width in ascending order; if the widths are the same, sort by height in descending order
        Arrays.sort(envelopes, (int[] a, int[] b) -> {
            return a[0] == b[0] ? 
                b[1] - a[1] : a[0] - b[0];
        });
        // find the LIS on the height array
        int[] height = new int[n];
        for (int i = 0; i < n; i++)
            height[i] = envelopes[i][1];

        return lengthOfLIS(height);
    }

    int lengthOfLIS(int[] nums) {
        // see above
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/russian-doll-envelopes/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌟 Code Visualization 🌟</strong>
</summary>
</details>
</a>
<hr/>



To reuse the earlier function, I split the code into two functions. You can also merge the code to save the space of the `height` array.

Because more test cases have been added, you must use the binary search version of the `lengthOfLIS` function here to pass all the test cases. The time complexity of the algorithm is then $O(NlogN)$, because sorting and computing the LIS each take $O(NlogN)$ time, which still adds up to $O(NlogN)$; the space complexity is $O(N)$, because the function computing the LIS needs a `top` array.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [[Practice] Generic Implementation of the Monotonic Queue and Classic Exercises](https://labuladong.online/algo/problem-set/monotonic-queue/)
 - [Dynamic Programming Template for Subsequence Problems](https://labuladong.online/algo/dynamic-programming/subsequence-problem/)
 - [Two Perspectives on Dynamic Programming Enumeration](https://labuladong.online/algo/dynamic-programming/two-views-of-dp/)
 - [Dynamic Programming Design: Maximum Subarray](https://labuladong.online/algo/dynamic-programming/maximum-subarray/)
 - [The Framework Thinking for Learning Data Structures and Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/)
 - [Optimal Substructure and the dp Array Traversal Direction](https://labuladong.online/algo/dynamic-programming/faq-summary/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [1425. Constrained Subsequence Sum](https://leetcode.com/problems/constrained-subsequence-sum/?show=1) | [1425. Constrained Subsequence Sum](https://leetcode.cn/problems/constrained-subsequence-sum/?show=1) | 🔴 |
| [256. Paint House](https://leetcode.com/problems/paint-house/?show=1)🔒 | [256. Paint House](https://leetcode.cn/problems/paint-house/?show=1)🔒 | 🟠 |
| [368. Largest Divisible Subset](https://leetcode.com/problems/largest-divisible-subset/?show=1) | [368. Largest Divisible Subset](https://leetcode.cn/problems/largest-divisible-subset/?show=1) | 🟠 |
| - | [Sword Offer II 091. Paint House](https://leetcode.cn/problems/JEj789/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)