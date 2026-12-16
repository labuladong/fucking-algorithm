# Classic Dynamic Programming: 0-1 Knapsack Problem



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/)

> tip: this article has a video version: [0-1 Knapsack Problem Explained](https://www.bilibili.com/video/BV15B4y1P7X7/). I suggest following my Bilibili account, where I use videos to walk you through the algorithm techniques that are a bit harder.



Every day people message me asking about the knapsack problem. This problem is actually not hard. With the thinking framework of dynamic programming, it is still just states + choices, nothing special. So today let's talk about the knapsack problem, specifically the most common one, the 0-1 knapsack problem. Description:

You are given a knapsack that can carry weight `W` and `N` items, each with two attributes, weight and value. The weight of the `i`th item is `wt[i]` and its value is `val[i]`. Now you use this knapsack to pack items, and each item can be used only once. Without exceeding the capacity of the knapsack, what is the maximum value you can pack?

![](https://labuladong.online/algo/images/knapsack/1.png)

A simple example, with the following input:

```py
N = 3, W = 4
wt = [2, 1, 3]
val = [4, 2, 3]
```

The algorithm returns 6. Choose the first two items to put in the knapsack. Their total weight 3 is less than `W`, and you get the maximum value 6.

The problem is that simple, a typical dynamic programming problem. The items in this problem can't be divided. You either put an item in the knapsack or you don't. You can't cut it into two pieces and pack half. This is where the name 0-1 knapsack comes from.

There is no clever method like sorting for solving this problem. You can only enumerate all the possibilities. Following the pattern in [Dynamic Programming Explained](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/), just go through the process.







## Standard Dynamic Programming Pattern

It looks like every dynamic programming article has to repeat the pattern. The dynamic programming problems in past articles all follow the pattern below.

**The first step is to clarify two things, the "states" and the "choices"**.

Let's start with the states. How do you describe a problem situation? Given a few items and the capacity limit of a knapsack, you have a knapsack problem. **So there are two states, the "capacity of the knapsack" and the "items available to choose from"**.

Now the choices, which are also easy to think of. For each item, what can you choose? **The choices are "put it in the knapsack" or "don't put it in the knapsack"**.

Once you understand the states and choices, the dynamic programming problem is basically solved. For the bottom-up way of thinking, the general code framework is this:

```python
for state1 in all values of state1:
    for state2 in all values of state2:
        for ...
            dp[state1][state2][...] = best(choice1, choice2...)
```

**The second step is to clarify the definition of the `dp` array**.

First look at the "states" we just found. There are two, which means we need a two-dimensional `dp` array.

`dp[i][w]` is defined as follows: for the first `i` items, with the current knapsack capacity `w`, the maximum value that can be packed in this case is `dp[i][w]`.

For example, `dp[3][5] = 6` means: for a given series of items, if you choose only among the first 3 items, then when the knapsack capacity is 5, the maximum value that can be packed is 6.







> [!NOTE]
> Why define it this way? Because this lets us find the state transition relation. Or you could say this is the special way of defining knapsack problems. Just memorize it as a pattern, and when you meet dynamic programming problems in the future, you can try defining them this way.

By this definition, the final answer we want is `dp[N][W]`. The base case is `dp[0][..] = dp[..][0] = 0`, because when there are no items or the knapsack has no space, the maximum value that can be packed is 0.

Refining the framework above:

```python
int[][] dp[N+1][W+1]
dp[0][..] = 0
dp[..][0] = 0

for i in [1..N]:
    for w in [1..W]:
        dp[i][w] = max(
            put item i in the knapsack,
            don't put item i in the knapsack
        )
return dp[N][W]
```

**The third step is to think about the state transition logic based on the "choices"**.

Simply put, how do we express "put item `i` in the knapsack" and "don't put item `i` in the knapsack" from the pseudocode above in code?

For this we need to go back to the definition of the `dp` array and see how these two choices affect the state:







Let me restate the definition of our `dp` array:

`dp[i][w]` means: for the first `i` items (counting from 1), when the current knapsack capacity is `w`, the maximum value that can be packed in this case is `dp[i][w]`.

**If you did not put the `i`th item in the knapsack**, then clearly the maximum value `dp[i][w]` should equal `dp[i-1][w]`, inheriting the previous result.

**If you put the `i`th item in the knapsack**, then `dp[i][w]` should equal `val[i-1] + dp[i-1][w - wt[i-1]]`.

First, since array indices start from 0 while `i` in our definition counts from 1, `val[i-1]` and `wt[i-1]` represent the value and weight of the `i`th item.

If you choose to put the `i`th item in the knapsack, then you definitely have the value `val[i-1]` of the `i`th item in hand. Next, under the limit of the remaining capacity `w - wt[i-1]`, you choose from the first `i - 1` items to get the maximum value, which is `dp[i-1][w - wt[i-1]]`.

These are the two choices, and we have analyzed both, which means we have written the state transition equation. We can refine the code further:

```python
for i in [1..N]:
    for w in [1..W]:
        dp[i][w] = max(
            dp[i-1][w],
            dp[i-1][w - wt[i-1]] + val[i-1]
        )
return dp[N][W]
```

**The last step is to translate the pseudocode into code and handle some edge cases**.

I wrote the code in Java, fully translating the idea above, and handled the issue that `w - wt[i-1]` may be less than 0 and cause the array index to go out of bounds:

```java
int knapsack(int W, int N, int[] wt, int[] val) {
    assert N == wt.length;
    // base case already initialized
    int[][] dp = new int[N + 1][W + 1];
    for (int i = 1; i <= N; i++) {
        for (int w = 1; w <= W; w++) {
            if (w - wt[i - 1] < 0) {
                // in this case, can only choose not to put it in the knapsack
                dp[i][w] = dp[i - 1][w];
            } else {
                // put it in the knapsack or not, pick the better one
                dp[i][w] = Math.max(
                    dp[i - 1][w - wt[i-1]] + val[i-1], 
                    dp[i - 1][w]
                );
            }
        }
    }
    
    return dp[N][W];
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/tutorial/mydata-knapsack/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>👾 Code Visualization 👾</strong>
</summary>
</details>
</a>
<hr/>



> [!NOTE]
> Actually, the number of items `N` in the function signature is just the length of the `wt` array, so the parameter `N` is really redundant. But to present the 0-1 knapsack problem in its original form, I kept the parameter `N`. You can omit it when you write it yourself.

With this, the knapsack problem is solved. In comparison, I think this is a fairly simple dynamic programming problem, because the derivation of the state transition is quite natural. Basically, once you are clear about the definition of the `dp` array, the state transition follows as a matter of course.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Sweep Line Technique: Arranging Meeting Rooms](https://labuladong.online/algo/frequency-interview/scan-line-technique/)
 - [Classic Dynamic Programming: Subset Knapsack Problem](https://labuladong.online/algo/dynamic-programming/knapsack2/)
 - [Classic Dynamic Programming: Unbounded Knapsack Problem](https://labuladong.online/algo/dynamic-programming/knapsack3/)
 - [A Knapsack Variation: Target Sum](https://labuladong.online/algo/dynamic-programming/target-sum/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [1235. Maximum Profit in Job Scheduling](https://leetcode.com/problems/maximum-profit-in-job-scheduling/?show=1) | [1235. Maximum Profit in Job Scheduling](https://leetcode.cn/problems/maximum-profit-in-job-scheduling/?show=1) | 🔴 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)