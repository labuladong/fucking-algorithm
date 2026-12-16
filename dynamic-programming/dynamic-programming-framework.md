# Dynamic Programming Framework



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [322. Coin Change](https://leetcode.com/problems/coin-change/) | [322. Coin Change](https://leetcode.cn/problems/coin-change/) | 🟠 |
| [509. Fibonacci Number](https://leetcode.com/problems/fibonacci-number/) | [509. Fibonacci Number](https://leetcode.cn/problems/fibonacci-number/) | 🟢 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Binary Tree Traversal Framework](https://labuladong.online/algo/data-structure-basic/binary-tree-traverse-basic/)
> - [N-ary Tree Structure and Traversal Framework](https://labuladong.online/algo/data-structure-basic/n-ary-tree-traverse-basic/)

> tip: there is a video version of this article: [Dynamic Programming Framework Explained in Detail](https://www.bilibili.com/video/BV1XV411Y7oE). I suggest following my Bilibili account, where I use videos to walk you through algorithm techniques that are a bit difficult.



This article is the advanced version of [Dynamic Programming Explained in Detail](https://mp.weixin.qq.com/s/1V3aHVonWBEXlNUvK3S28w), an article I wrote many years ago that got more than 200 tips from readers. I have added a lot more substantial content, and I hope this article becomes a "guiding principle" for solving dynamic programming.

Dynamic programming problems are probably a headache for many readers, but they are also the most skillful and the most interesting. This book devotes an entire chapter to this algorithm, which shows how important dynamic programming is.

This article answers several questions:

What is dynamic programming? What techniques are there for solving dynamic programming problems? How should you learn dynamic programming?

Once you have solved enough problems, you will find that algorithm techniques come down to just a few patterns. All of our later dynamic programming chapters use the problem-solving framework from this article, so things will be much easier if you have it in mind. That is why this article is placed in the first chapter, and I hope it can be a guiding principle for solving dynamic programming problems. Let's get to the substance.

First, **the general form of a dynamic programming problem is finding an optimal value**. Dynamic programming is actually an optimization method from operations research. It is just used a lot in computer science problems, for example, finding the longest increasing subsequence, the minimum edit distance, and so on.

Since we are asked for an optimal value, what is the core issue? **The core of solving dynamic programming is brute-force enumeration**. Because we want the optimal value, we surely have to enumerate all feasible answers and then find the optimal one among them.

Is dynamic programming really that simple, just enumerate and you're done? The dynamic programming problems I have seen are all very hard!







First, although the core idea of dynamic programming is to enumerate and find the optimal value, problems can vary endlessly, and enumerating all feasible solutions is actually not easy. You need to be proficient in recursive thinking, and only by writing out the **correct "state transition equation"** can you enumerate correctly. Moreover, you need to judge whether the problem **has "optimal substructure"**, that is, whether the optimal value of the original problem can be obtained from the optimal values of its subproblems. In addition, dynamic programming problems **have "overlapping subproblems"**. Plain brute-force enumeration would be very inefficient, so you need to use a "memo" or a "DP table" to optimize the enumeration and avoid unnecessary calculation.

The overlapping subproblems, optimal substructure, and state transition equation mentioned above are the three elements of dynamic programming. I will explain what they mean in detail with examples in a moment. In actual algorithm problems, writing the state transition equation is the hardest part, and this is why many people find dynamic programming problems difficult. Here is a thinking framework I have summarized to help you work out the state transition equation:

**Identify the "state" -> identify the "choices" -> define the meaning of the `dp` array/function**.

If you follow the pattern above, the final solution code will look like the following framework:







```python
# top-down recursive dynamic programming
def dp(state1, state2, ...):
    for choice in all possible choices:
        # the state has now changed because a choice was made
        result = best(result, dp(state1, state2, ...))
    return result

# bottom-up iterative dynamic programming
# initialize the base case
dp[0][0][...] = base case
# perform the state transition
for state1 in all values of state1:
    for state2 in all values of state2:
        for ...
            dp[state1][state2][...] = best(choice1, choice2, ...)
```

Below I will explain the basic principles of dynamic programming in detail through the Fibonacci sequence problem and the coin change problem. The former is mainly to show you what overlapping subproblems are (the Fibonacci sequence doesn't ask for an optimal value, so strictly speaking it is not a dynamic programming problem), and the latter focuses on how to write the state transition equation.

## 1. The Fibonacci Sequence

LeetCode problem 509 "Fibonacci Number" is exactly this problem. Please don't dismiss this example for being simple. **Only simple examples let you focus fully on the general ideas and techniques behind an algorithm, without being baffled by obscure details**. If you want hard examples, there are plenty in the dynamic programming series that follows.

### Brute-Force Recursion

The mathematical form of the Fibonacci sequence is recursive. Written as code, it looks like this:

```java
int fib(int N) {
    if (N == 1 || N == 2) return 1;
    return fib(N - 1) + fib(N - 2);
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/tutorial/mydata-fib/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌈 Code Visualization 🌈</strong>
</summary>
</details>
</a>
<hr/>



Not much needs to be said about this. It seems that teachers at school always use this example when explaining recursion. We also know that although code written this way is concise and easy to understand, it is very inefficient. Where is the inefficiency? Suppose n = 20, and draw the recursion tree:

![](https://labuladong.online/algo/images/dynamic-programming/1.jpg)

> [!TIP]
> Whenever you meet a problem that needs recursion, it is best to draw the recursion tree. It is a huge help for analyzing the complexity of the algorithm and finding the cause of its inefficiency.

How do we read this recursion tree? To calculate the original problem `f(20)`, I have to first calculate the subproblems `f(19)` and `f(18)`. Then to calculate `f(19)`, I have to first calculate the subproblems `f(18)` and `f(17)`, and so on. Finally, when we reach `f(1)` or `f(2)`, the result is known and can be returned directly, and the recursion tree stops growing downward.

**How do you calculate the time complexity of a recursive algorithm? Multiply the number of subproblems by the time needed to solve one subproblem**.

First, calculate the number of subproblems, which is the total number of nodes in the recursion tree. Obviously, the total number of nodes in the binary tree is exponential, so the number of subproblems is O(2^n).

Then calculate the time to solve one subproblem. In this algorithm there is no loop, only one addition `f(n - 1) + f(n - 2)`, so the time is O(1).

So the time complexity of this algorithm is the product of the two, O(2^n). Exponential, it blows up.

Looking at the recursion tree, the cause of the inefficiency is obvious: there is a lot of repeated calculation. For example, `f(18)` is calculated twice, and you can see that the recursion tree rooted at `f(18)` is huge, so calculating it one extra time costs an enormous amount of time. What's more, `f(18)` is not the only node that is calculated repeatedly, so this algorithm is extremely inefficient.

This is the first property of dynamic programming problems: **overlapping subproblems**. Next, let's find a way to solve this problem.







### Recursive Solution with a Memo

Once the problem is clear, it is already half solved. Since the cause of the slowness is repeated calculation, we can create a "memo". Each time we get the answer to a subproblem, don't rush to return it; write it in the "memo" first and then return. Each time we meet a subproblem, look it up in the "memo" first. If we find that it has been solved before, just take the answer and use it, instead of spending time calculating it again.

Generally an array is used as this "memo". Of course, you can also use a hash table (dictionary); the idea is the same.

```java
int fib(int N) {
    // initialize the whole memo to 0
    int[] memo = new int[N + 1];
    // run the recursion with the memo
    return dp(memo, N);
}

// recurse with the memo
int dp(int[] memo, int n) {
    // base case
    if (n == 0 || n == 1) return n;
    // already calculated, no need to calculate again
    if (memo[n] != 0) return memo[n];
    memo[n] = dp(memo, n - 1) + dp(memo, n - 2);
    return memo[n];
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/tutorial/mydata-fib2/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌈 Code Visualization 🌈</strong>
</summary>
</details>
</a>
<hr/>



Now draw the recursion tree, and you will see what the "memo" actually does.

![](https://labuladong.online/algo/images/dynamic-programming/2.jpg)

In fact, the recursive algorithm with a "memo" takes a recursion tree with massive redundancy and, through "pruning", turns it into a recursion graph with no redundancy, greatly reducing the number of subproblems (the nodes in the recursion graph).

![](https://labuladong.online/algo/images/dynamic-programming/3.jpg)

**How do you calculate the time complexity of a recursive algorithm? Multiply the number of subproblems by the time needed to solve one subproblem**.

The number of subproblems is the total number of nodes in the graph. Since this algorithm has no redundant calculation, the subproblems are just `f(1)`, `f(2)`, `f(3)` ... `f(20)`. Their number is proportional to the input size n = 20, so the number of subproblems is O(n).

The time to solve one subproblem is the same as above. There is no loop, so the time is O(1).

So the time complexity of this algorithm is O(n). Compared with the brute-force algorithm, it is on a whole different level.







At this point, the recursive solution with a memo is already as efficient as the iterative dynamic programming solution. In fact, this solution is already nearly the same as the common dynamic programming solution. It is just that this solution works "top-down" by "recursion", while the more common dynamic programming code works "bottom-up" by "iteration".

What does "top-down" mean? Notice that the recursion tree (or graph) we just drew extends from top to bottom. It starts from a larger original problem such as `f(20)` and gradually breaks it down into smaller ones until it reaches the two base cases `f(1)` and `f(2)`, then returns the answers layer by layer. This is called "top-down".

What does "bottom-up" mean? Conversely, we start directly from the bottom, from the simplest, smallest problems with known results, `f(1)` and `f(2)` (the base cases), and push upward until we reach the answer we want, `f(20)`. This is the "iterative derivation" approach, and it is also why dynamic programming generally leaves recursion behind and completes the calculation with loops.

### Iterative Solution with a `dp` Array

Inspired by the "memo" in the previous step, we can separate this "memo" out into its own table, usually called a DP table. Wouldn't it be nice to do the "bottom-up" calculation on this table!

```java
int fib(int N) {
    if (N == 0) return 0;
    int[] dp = new int[N + 1];
    // base case
    dp[0] = 0; dp[1] = 1;
    // state transition
    for (int i = 2; i <= N; i++) {
        dp[i] = dp[i - 1] + dp[i - 2];
    }

    return dp[N];
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/tutorial/mydata-fib3/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌟 Code Visualization 🌟</strong>
</summary>
</details>
</a>
<hr/>



A picture makes it easy to understand. You will also find that this DP table looks a lot like the result after "pruning" from before, just calculated in reverse:

![](https://labuladong.online/algo/images/dynamic-programming/4.jpg)

In fact, the "memo" array `memo` in the recursive solution, once it is finally filled in, is the `dp` array in this solution. Compare how the two algorithms execute in the visualization panel and you can see the connection between them more intuitively.

So the top-down and bottom-up solutions are essentially much the same, and in most cases their efficiency is basically the same too.







### Further Extensions

Here I introduce the term "state transition equation", which is really just the mathematical form describing the structure of the problem:

![](https://labuladong.online/algo/images/dynamic-programming/fib.png)

Why is it called a "state transition equation"? Really, just to sound high-end.

The function argument of `f(n)` keeps changing, so you can think of the argument `n` as a state. This state `n` is obtained from the states `n - 1` and `n - 2` by a transition (addition). This is called a state transition, and that's all there is to it.

You will find that all the operations in the solutions above, such as `return f(n - 1) + f(n - 2)`, `dp[i] = dp[i - 1] + dp[i - 2]`, and the initialization of the memo or DP table, are just different expressions of this equation.

This shows the importance of writing the "state transition equation". It is the core of solving the problem, and it is easy to see that the state transition equation directly represents the brute-force solution.

**Never look down on the brute-force solution. The hardest part of a dynamic programming problem is writing this brute-force solution, that is, the state transition equation**.

As long as you can write the brute-force solution, the optimization is nothing more than using a memo or a DP table. There is no other mystery to it.

To finish this example, let's talk about a detailed optimization.

Careful readers will notice that, according to the state transition equation of the Fibonacci sequence, the current state `n` depends only on the two previous states `n-1, n-2`. So we don't need such a long DP table to store all the states. We only need to find a way to store the previous two states.

So we can optimize further and reduce the space complexity to O(1). This is the most common algorithm we see for calculating Fibonacci numbers:

```java
int fib(int n) {
    if (n == 0 || n == 1) {
        // base case
        return n;
    }
    // represent dp[i - 1] and dp[i - 2] respectively
    int dp_i_1 = 1, dp_i_2 = 0;
    for (int i = 2; i <= n; i++) {
        // dp[i] = dp[i - 1] + dp[i - 2];
        int dp_i = dp_i_1 + dp_i_2;
        // rolling update
        dp_i_2 = dp_i_1;
        dp_i_1 = dp_i;
    }
    return dp_i_1;
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/fibonacci-number/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌟 Code Visualization 🌟</strong>
</summary>
</details>
</a>
<hr/>



This is generally the last optimization step for a dynamic programming problem. If we find that each state transition needs only part of the DP table, we can try to shrink the DP table and record only the necessary data, thereby reducing the space complexity.

The example above is equivalent to shrinking the DP table from size `n` to 2, lowering the space complexity by an order of magnitude. I will explain this space compression technique further in the later article [Space Compression for Dynamic Programming](https://labuladong.online/algo/dynamic-programming/space-optimization/). It is generally used to compress a two-dimensional DP table into one dimension, that is, to compress the space complexity from O(n^2) to O(n).

Some will ask, why hasn't "optimal substructure", the other important property of dynamic programming, come up? It will below. Strictly speaking, the Fibonacci example does not count as dynamic programming, because it does not involve finding an optimal value. The above is meant to show how to eliminate overlapping subproblems and to demonstrate the process of refining step by step to the optimal solution. Now let's look at the second example, the coin change problem.

## 2. The Coin Change Problem

This is LeetCode problem 322 "Coin Change":

You are given coins of `k` denominations, with values `c1, c2 ... ck`, and an unlimited number of each kind of coin. You are also given a total amount `amount`. What is the **minimum** number of coins needed to make up this amount? If it is impossible to make it up, the algorithm returns -1. The function signature is as follows:

```java
// coins holds the available coin denominations, amount is the target amount
int coinChange(int[] coins, int amount);
```

For example, with `k = 3`, denominations 1, 2, 5, and a total amount `amount = 11`, at least 3 coins are needed, that is, 11 = 5 + 5 + 1.

How do you think a computer should solve this problem? Obviously, enumerate all possible ways of combining the coins, then find the minimum number of coins needed.

### Brute-Force Recursion

First, this is a dynamic programming problem, because it has "optimal substructure". **To have "optimal substructure", the subproblems must be independent of each other**. What does independent mean? You surely don't want to read a mathematical proof, so I will explain with an intuitive example.

For example, suppose you are taking exams, and the score of each subject is independent of the others. Your original problem is to get the highest total score, so your subproblems are to get the highest score in Chinese, the highest score in math... To get the highest score in each subject, you need to get the highest score on that subject's multiple-choice questions, the highest score on the fill-in-the-blank questions... In the end, of course, you get full marks in every subject, and that is the highest total score.

We got the correct result: the highest total score is the full total. This is because the process has optimal substructure: the subproblems "get the highest score in each subject" are independent and don't interfere with each other.

But suppose we add a condition: your Chinese score and math score constrain each other and can't both reach full marks. When the math score is high, the Chinese score drops, and vice versa.

In that case, the highest total score you can get obviously can't reach the full total, and following the same approach gives a wrong result. The subproblems "get the highest score in each subject" are not independent. The Chinese and math scores affect each other and can't both be optimal at the same time, so the optimal substructure is broken.

Back to the coin change problem. Why do we say it has optimal substructure? Suppose you have coins with denominations `1, 2, 5` and you want the minimum number of coins for `amount = 11` (the original problem). If you know the minimum number of coins for `amount = 10, 9, 6` (the subproblems), you only need to add one to the answers of the subproblems (choose one more coin of denomination `1, 2, 5`) and take the minimum, and that is the answer to the original problem. Because the number of coins is unlimited, the subproblems don't constrain each other and are independent.







> [!TIP]
> As for optimal substructure, the later article [Dynamic Programming FAQ](https://labuladong.online/algo/dynamic-programming/faq-summary/) will explore it further with more examples.

Now that we know this is a dynamic programming problem, we need to think about how to write the correct state transition equation.

**1. Determine the "state", which is the variable that changes in the original problem and the subproblems**. Since the number of coins is unlimited and the denominations are given by the problem, only the target amount keeps moving toward the base case, so the only "state" is the target amount `amount`.

**2. Determine the "choices", which are the actions that cause the "state" to change**. Why does the target amount change? Because you are choosing coins, and each coin you choose reduces the target amount. So the denominations of all the coins are your "choices".

**3. Define the `dp` function/array clearly**. Here we are covering the top-down solution, so there will be a recursive `dp` function. Generally, the function's parameters are the quantities that change during state transitions, that is, the "state" mentioned above, and the function's return value is the quantity the problem asks us to calculate. For this problem there is only one state, the "target amount", and the problem asks for the minimum number of coins needed to make up the target amount.

**So we can define the `dp` function like this: `dp(n)` takes a target amount `n` and returns the minimum number of coins needed to make up the target amount `n`**.

According to this definition, our final answer is the return value of `dp(amount)`.

With these key points clear, we can write the pseudo-code of the solution:

```java
// pseudo-code framework
int coinChange(int[] coins, int amount) {
    // the final result the problem asks for is dp(amount)
    return dp(coins, amount);
}

// definition: to make up amount n, at least dp(coins, n) coins are needed
int dp(int[] coins, int n) {
    // make a choice, pick the result that needs the fewest coins
    for (int coin : coins) {
        res = min(res, 1 + dp(coins, n - coin));
    }
    return res;
}
```

Based on the pseudo-code, we add the base cases to get the final answer. Obviously, when the target amount is 0, the number of coins needed is 0. When the target amount is less than 0, there is no solution, so return -1:

```java
class Solution {
    public int coinChange(int[] coins, int amount) {
        // the final result the problem asks for is dp(amount)
        return dp(coins, amount);
    }

    // definition: to make up amount n, at least dp(coins, n) coins are needed
    int dp(int[] coins, int amount) {
        // base case
        if (amount == 0) return 0;
        if (amount < 0) return -1;

        int res = Integer.MAX_VALUE;
        for (int coin : coins) {
            // calculate the result of the subproblem
            int subProblem = dp(coins, amount - coin);
            // skip if the subproblem has no solution
            if (subProblem == -1) continue;
            // choose the optimal solution among the subproblems, then add one
            res = Math.min(res, subProblem + 1);
        }

        return res == Integer.MAX_VALUE ? -1 : res;
    }
}
```

> [!NOTE]
> Here the signatures of `coinChange` and the `dp` function are exactly the same, so in theory there is no need to write a separate `dp` function. But to make the later explanation easier, I still write a separate `dp` function to implement the main logic.
> 
> Also, I often see readers leave comments asking why we add 1 to the subproblem's result (`subProblem + 1`) instead of adding the coin's value or something like that. Here is one answer for everyone: the key to a dynamic programming problem is the definition of the `dp` function/array. What does the return value of your function represent? Go back and figure this out, and then you will know why we add 1 to the return value of the subproblem.


<hr/>
<a href="https://labuladong.online/algo-visualize/tutorial/coin-change-brute-force/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🎃 Code Visualization 🎃</strong>
</summary>
</details>
</a>
<hr/>

At this point, the state transition equation is actually complete. The algorithm above is already the brute-force solution, and the mathematical form of the code above is the state transition equation:

![](https://labuladong.online/algo/images/dynamic-programming/coin.png)

At this point, the problem is actually solved, except that we need to eliminate the overlapping subproblems. For example, let's draw the recursion tree for `amount = 11, coins = {1,2,5}`:

![](https://labuladong.online/algo/images/dynamic-programming/5.jpg)

**Time complexity analysis of a recursive algorithm: total number of subproblems x time needed to solve each subproblem**.

The total number of subproblems is the number of nodes in the recursion tree. But the algorithm does pruning, and when it prunes depends on the specific coin denominations given by the problem. So you can imagine that this tree grows irregularly, and it is difficult to calculate exactly how many nodes it has. In this situation, the general practice is to estimate an upper bound on the time complexity based on the worst case.

Suppose the target amount is `n` and the number of given coins is `k`. Then in the worst case the height of the recursion tree is `n` (using only coins of denomination 1). Then suppose this is a full `k`-ary tree, and the total number of nodes is on the order of `k^n`.

Next, look at the complexity of each subproblem. Since each recursive call contains a for loop, the complexity is $O(k)$. Multiplying them gives a total time complexity of $O(k^n)$, which is exponential.

### Recursion with a Memo

As in the earlier Fibonacci example, we only need a slight change to eliminate the overlapping subproblems with a memo:

```java
class Solution {
    int[] memo;

    public int coinChange(int[] coins, int amount) {
        memo = new int[amount + 1];
        // initialize the memo to a special value that will never be taken, meaning not yet calculated
        Arrays.fill(memo, -666);

        return dp(coins, amount);
    }

    int dp(int[] coins, int amount) {
        if (amount == 0) return 0;
        if (amount < 0) return -1;
        // check the memo to avoid repeated calculation
        if (memo[amount] != -666)
            return memo[amount];

        int res = Integer.MAX_VALUE;
        for (int coin : coins) {
            // calculate the result of the subproblem
            int subProblem = dp(coins, amount - coin);
            // skip if the subproblem has no solution
            if (subProblem == -1) continue;
            // choose the optimal solution among the subproblems, then add one
            res = Math.min(res, subProblem + 1);
        }
        // store the result in the memo
        memo[amount] = (res == Integer.MAX_VALUE) ? -1 : res;
        return memo[amount];
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/coin-change/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🥳 Code Visualization 🥳</strong>
</summary>
</details>
</a>
<hr/>



I won't draw a picture. Obviously, the "memo" greatly reduces the number of subproblems and completely eliminates their redundancy, so the total number of subproblems will not exceed the amount `n`, that is, the number of subproblems is $O(n)$. The time to handle one subproblem is unchanged, still $O(k)$, so the total time complexity is $O(kn)$.

### Iterative Solution with a dp Array

Of course, we can also use a dp table bottom-up to eliminate overlapping subproblems. The "state", "choices", and base case are no different from before. The definition of the `dp` array is similar to that of the `dp` function just now, also taking the "state", that is, the target amount, as the variable. The difference is that in the `dp` function the state appears as the function parameter, while in the `dp` array it appears as the array index:

**Definition of the `dp` array: when the target amount is `i`, at least `dp[i]` coins are needed to make it up**.

Following the dynamic programming code framework given at the beginning of the article, we can write the following solution:

```java
class Solution {
    public int coinChange(int[] coins, int amount) {
        int[] dp = new int[amount + 1];
        // the array size is amount + 1, and the initial value is also amount + 1
        Arrays.fill(dp, amount + 1);

        // base case
        dp[0] = 0;
        // the outer for loop traverses all values of all states
        for (int i = 0; i < dp.length; i++) {
            // the inner for loop finds the minimum over all choices
            for (int coin : coins) {
                // the subproblem has no solution, skip
                if (i - coin < 0) {
                    continue;
                }
                dp[i] = Math.min(dp[i], 1 + dp[i - coin]);
            }
        }
        return (dp[amount] == amount + 1) ? -1 : dp[amount];
    }
}
```

> [!NOTE]
> Why are all the values in the `dp` array initialized to `amount + 1`? Because the number of coins that make up `amount` can be at most `amount` (using only coins of denomination 1), so initializing to `amount + 1` is equivalent to initializing to positive infinity, which makes it easy to take the minimum later. Why not initialize directly to the maximum int value `Integer.MAX_VALUE`? Because there is `dp[i - coin] + 1` later, which would cause integer overflow.

![](https://labuladong.online/algo/images/dynamic-programming/6.jpg)

## 3. Summary

The first problem, the Fibonacci sequence, explained how to optimize the recursion tree with a "memo" or a "dp table", and made it clear that the two methods are essentially the same, differing only in being top-down or bottom-up.

The second problem, coin change, showed how to determine the "state transition equation" step by step. Once you write the brute-force recursive solution from the state transition equation, all that is left is to optimize the recursion tree and eliminate the overlapping subproblems.

If you didn't know much about dynamic programming and still made it this far, you really deserve a round of applause. I believe you have already mastered the design technique of this algorithm.

**Computers really don't have any special trick for solving problems. Their only approach is brute-force enumeration**, enumerating all possibilities. Algorithm design is nothing more than first thinking about "how to enumerate", and then pursuing "how to enumerate smartly".

Writing the state transition equation is solving the problem of "how to enumerate". It is said to be difficult because, first, many enumerations need to be implemented recursively, and second, the solution space of some problems is itself complex and not so easy to enumerate completely.

The memo and the DP table are the pursuit of "how to enumerate smartly". Trading space for time is the one sure way to reduce time complexity. Other than that, let me ask, what other fancy tricks could there be?

Later we will have a chapter devoted to dynamic programming problems. If you have any questions, you can come back and reread this article at any time. I hope that when reading each problem and solution, you try to relate it to the "state" and the "choices". Only then can you develop your own understanding of this framework and use it freely.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [How to Set the Base Case and Initial Memo Values?](https://labuladong.online/algo/dynamic-programming/memo-fundamental/)
 - [[Practice] Classic BFS Exercises II](https://labuladong.online/algo/problem-set/bfs-ii/)
 - [[Practice] Classic Binary Search Exercises](https://labuladong.online/algo/problem-set/binary-search/)
 - [[Practice] Generic Implementation of the Monotonic Queue and Classic Exercises](https://labuladong.online/algo/problem-set/monotonic-queue/)
 - [[Practice] Solve Problems with Both Thinking Modes](https://labuladong.online/algo/problem-set/binary-tree-combine-two-view/)
 - [[Practice] Math Technique Exercises](https://labuladong.online/algo/problem-set/math-tricks/)
 - [One Method to Solve All LeetCode House Robber Problems](https://labuladong.online/algo/dynamic-programming/house-robber/)
 - [One Method to Solve All LeetCode Stock Trading Problems](https://labuladong.online/algo/dynamic-programming/stock-problem-summary/)
 - [Binary Tree Basics and Common Types](https://labuladong.online/algo/data-structure-basic/binary-tree-basic/)
 - [Core Principles of Binary Tree Algorithms](https://labuladong.online/algo/essential-technique/binary-tree-summary/)
 - [Divide and Conquer Algorithm Framework](https://labuladong.online/algo/essential-technique/divide-and-conquer/)
 - [Dynamic Programming Template for Subsequence Problems](https://labuladong.online/algo/dynamic-programming/subsequence-problem/)
 - [Dynamic Programming: Minimum Path Sum](https://labuladong.online/algo/dynamic-programming/minimum-path-sum/)
 - [Shifting Between Dynamic Programming and Backtracking Thinking](https://labuladong.online/algo/dynamic-programming/word-break/)
 - [Dynamic Programming Helped Me Beat *Fallout 4*](https://labuladong.online/algo/dynamic-programming/freedom-trail/)
 - [Dynamic Programming Helped Me Beat *Magic Tower*](https://labuladong.online/algo/dynamic-programming/magic-tower/)
 - [Two Perspectives on Dynamic Programming Enumeration](https://labuladong.online/algo/dynamic-programming/two-views-of-dp/)
 - [Dynamic Programming Design: Maximum Subarray](https://labuladong.online/algo/dynamic-programming/maximum-subarray/)
 - [Dynamic Programming Design: Longest Increasing Subsequence](https://labuladong.online/algo/dynamic-programming/longest-increasing-subsequence/)
 - [The Framework Thinking for Learning Data Structures and Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/)
 - [Space Compression for Dynamic Programming](https://labuladong.online/algo/dynamic-programming/space-optimization/)
 - [Extension: Merge Sort Explained, with Applications](https://labuladong.online/algo/practice-in-action/merge-sort/)
 - [How to Save Money on Travel: Weighted Shortest Path](https://labuladong.online/algo/dynamic-programming/cheap-travel/)
 - [Optimal Substructure and the dp Array Traversal Direction](https://labuladong.online/algo/dynamic-programming/faq-summary/)
 - [A Practical Guide to Time and Space Complexity Analysis](https://labuladong.online/algo/essential-technique/complexity-analysis/)
 - [Tricks for Scoring Points in Algorithm Tests](../tech/problem-solving-tips.md)
 - [Classic Dynamic Programming: 0-1 Knapsack Problem](https://labuladong.online/algo/dynamic-programming/knapsack1/)
 - [Classic Dynamic Programming: Game Theory Problems](https://labuladong.online/algo/dynamic-programming/game-theory/)
 - [Classic Dynamic Programming: Subset Knapsack Problem](https://labuladong.online/algo/dynamic-programming/knapsack2/)
 - [Classic Dynamic Programming: Unbounded Knapsack Problem](https://labuladong.online/algo/dynamic-programming/knapsack3/)
 - [Classic Dynamic Programming: Burst Balloons](https://labuladong.online/algo/dynamic-programming/burst-balloons/)
 - [Classic Dynamic Programming: Longest Common Subsequence](https://labuladong.online/algo/dynamic-programming/longest-common-subsequence/)
 - [Classic Dynamic Programming: Regular Expressions](https://labuladong.online/algo/dynamic-programming/regular-expression-matching/)
 - [Classic Dynamic Programming: Edit Distance](https://labuladong.online/algo/dynamic-programming/edit-distance/)
 - [Classic Dynamic Programming: Egg Drop](https://labuladong.online/algo/dynamic-programming/egg-drop/)
 - [The Veteran Driver's Gas Station Algorithm](https://labuladong.online/algo/frequency-interview/gas-station-greedy/)
 - [A Knapsack Variation: Target Sum](https://labuladong.online/algo/dynamic-programming/target-sum/)
 - [Greedy Algorithm Framework](https://labuladong.online/algo/essential-technique/greedy/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [111. Minimum Depth of Binary Tree](https://leetcode.com/problems/minimum-depth-of-binary-tree/?show=1) | [111. Minimum Depth of Binary Tree](https://leetcode.cn/problems/minimum-depth-of-binary-tree/?show=1) | 🟢 |
| [112. Path Sum](https://leetcode.com/problems/path-sum/?show=1) | [112. Path Sum](https://leetcode.cn/problems/path-sum/?show=1) | 🟢 |
| [115. Distinct Subsequences](https://leetcode.com/problems/distinct-subsequences/?show=1) | [115. Distinct Subsequences](https://leetcode.cn/problems/distinct-subsequences/?show=1) | 🔴 |
| [139. Word Break](https://leetcode.com/problems/word-break/?show=1) | [139. Word Break](https://leetcode.cn/problems/word-break/?show=1) | 🟠 |
| [1696. Jump Game VI](https://leetcode.com/problems/jump-game-vi/?show=1) | [1696. Jump Game VI](https://leetcode.cn/problems/jump-game-vi/?show=1) | 🟠 |
| [221. Maximal Square](https://leetcode.com/problems/maximal-square/?show=1) | [221. Maximal Square](https://leetcode.cn/problems/maximal-square/?show=1) | 🟠 |
| [240. Search a 2D Matrix II](https://leetcode.com/problems/search-a-2d-matrix-ii/?show=1) | [240. Search a 2D Matrix II](https://leetcode.cn/problems/search-a-2d-matrix-ii/?show=1) | 🟠 |
| [256. Paint House](https://leetcode.com/problems/paint-house/?show=1)🔒 | [256. Paint House](https://leetcode.cn/problems/paint-house/?show=1)🔒 | 🟠 |
| [279. Perfect Squares](https://leetcode.com/problems/perfect-squares/?show=1) | [279. Perfect Squares](https://leetcode.cn/problems/perfect-squares/?show=1) | 🟠 |
| [343. Integer Break](https://leetcode.com/problems/integer-break/?show=1) | [343. Integer Break](https://leetcode.cn/problems/integer-break/?show=1) | 🟠 |
| [365. Water and Jug Problem](https://leetcode.com/problems/water-and-jug-problem/?show=1) | [365. Water and Jug Problem](https://leetcode.cn/problems/water-and-jug-problem/?show=1) | 🟠 |
| [542. 01 Matrix](https://leetcode.com/problems/01-matrix/?show=1) | [542. 01 Matrix](https://leetcode.cn/problems/01-matrix/?show=1) | 🟠 |
| [576. Out of Boundary Paths](https://leetcode.com/problems/out-of-boundary-paths/?show=1) | [576. Out of Boundary Paths](https://leetcode.cn/problems/out-of-boundary-paths/?show=1) | 🟠 |
| [62. Unique Paths](https://leetcode.com/problems/unique-paths/?show=1) | [62. Unique Paths](https://leetcode.cn/problems/unique-paths/?show=1) | 🟠 |
| [63. Unique Paths II](https://leetcode.com/problems/unique-paths-ii/?show=1) | [63. Unique Paths II](https://leetcode.cn/problems/unique-paths-ii/?show=1) | 🟠 |
| [70. Climbing Stairs](https://leetcode.com/problems/climbing-stairs/?show=1) | [70. Climbing Stairs](https://leetcode.cn/problems/climbing-stairs/?show=1) | 🟢 |
| [91. Decode Ways](https://leetcode.com/problems/decode-ways/?show=1) | [91. Decode Ways](https://leetcode.cn/problems/decode-ways/?show=1) | 🟠 |
| - | [Sword Offer 04. Search in a 2D Array](https://leetcode.cn/problems/er-wei-shu-zu-zhong-de-cha-zhao-lcof/?show=1) | 🟠 |
| - | [Sword Offer 10- I. Fibonacci Sequence](https://leetcode.cn/problems/fei-bo-na-qi-shu-lie-lcof/?show=1) | 🟢 |
| - | [Sword Offer 10- II. Frog Jumping Stairs Problem](https://leetcode.cn/problems/qing-wa-tiao-tai-jie-wen-ti-lcof/?show=1) | 🟢 |
| - | [Sword Offer 14- I. Cutting Rope](https://leetcode.cn/problems/jian-sheng-zi-lcof/?show=1) | 🟠 |
| - | [Sword Offer 46. Translate Numbers into Strings](https://leetcode.cn/problems/ba-shu-zi-fan-yi-cheng-zi-fu-chuan-lcof/?show=1) | 🟠 |
| - | [Sword Offer II 091. Paint House](https://leetcode.cn/problems/JEj789/?show=1) | 🟠 |
| - | [Sword Offer II 097. Number of Subsequences](https://leetcode.cn/problems/21dk04/?show=1) | 🔴 |
| - | [Sword Offer II 098. Number of Paths](https://leetcode.cn/problems/2AoeFn/?show=1) | 🟠 |
| - | [Sword Offer II 103. Minimum Number of Coins](https://leetcode.cn/problems/gaM7Ch/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)