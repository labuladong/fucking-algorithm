# One Method to Solve All LeetCode Stock Trading Problems



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [121. Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) | [121. Best Time to Buy and Sell Stock](https://leetcode.cn/problems/best-time-to-buy-and-sell-stock/) | 🟢 |
| [122. Best Time to Buy and Sell Stock II](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/) | [122. Best Time to Buy and Sell Stock II](https://leetcode.cn/problems/best-time-to-buy-and-sell-stock-ii/) | 🟠 |
| [123. Best Time to Buy and Sell Stock III](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/) | [123. Best Time to Buy and Sell Stock III](https://leetcode.cn/problems/best-time-to-buy-and-sell-stock-iii/) | 🔴 |
| [188. Best Time to Buy and Sell Stock IV](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iv/) | [188. Best Time to Buy and Sell Stock IV](https://leetcode.cn/problems/best-time-to-buy-and-sell-stock-iv/) | 🔴 |
| [309. Best Time to Buy and Sell Stock with Cooldown](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/) | [309. Best Time to Buy and Sell Stock with Cooldown](https://leetcode.cn/problems/best-time-to-buy-and-sell-stock-with-cooldown/) | 🟠 |
| [714. Best Time to Buy and Sell Stock with Transaction Fee](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-transaction-fee/) | [714. Best Time to Buy and Sell Stock with Transaction Fee](https://leetcode.cn/problems/best-time-to-buy-and-sell-stock-with-transaction-fee/) | 🟠 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/)

Many readers complain that there are too many solutions to the stock series on LeetCode. If you really run into this kind of problem in an interview, you are unlikely to come up with those clever tricks. So what can you do? **That's why this article skips the overly clever ideas and takes the steady route: one general method that solves all of the problems, meeting every change with the same approach**.

This article draws on the idea in [a highly upvoted English solution](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-transaction-fee/discuss/108870/Most-consistent-ways-of-dealing-with-the-series-of-stock-problems) and uses the state machine technique. All of the code can be submitted and accepted. Don't be intimidated by the term; it's just a fancy word. In reality it is simply a DP table, and you'll get it at a glance.

Let's pick a random problem first and look at someone else's solution:





```java
int maxProfit(int[] prices) {
    if(prices.empty()) return 0;
    int s1 = -prices[0], s2 = INT_MIN, s3 = INT_MIN, s4 = INT_MIN;

    for(int i = 1; i < prices.size(); ++i) {            
        s1 = max(s1, -prices[i]);
        s2 = max(s2, s1 + prices[i]);
        s3 = max(s3, s2 - prices[i]);
        s4 = max(s4, s3 + prices[i]);
    }
    return max(0, s4);
}
```



Can you read it? Do you know how to solve it now? Impossible. You don't understand it, and that's normal. Even if you barely manage to understand it, you still won't be able to solve the next problem. Why can other people write such weird yet efficient solutions? Because this kind of problem has a framework, but they won't tell you that. Once they tell you, you'd learn it in five minutes, and the problem would lose its mystery and become a pushover.

This article will tell you that framework, then take you through the problems one by one. It uses the state machine technique, and all of the code can be submitted and accepted. Don't be intimidated by the term; it's just a fancy word. In reality it is simply a DP table, and you'll get it at a glance.

These 6 problems have something in common. We only need to pull out LeetCode 188 "Best Time to Buy and Sell Stock IV" and study it, because it is the most general form and the other problems are all simplifications of it. Here is the problem:

<Problem slug="best-time-to-buy-and-sell-stock-iv" />

The first problem allows only one transaction, which is equivalent to `k = 1`. The second has no limit on the number of transactions, which is equivalent to `k = +infinity`. The third allows only 2 transactions, which is equivalent to `k = 2`. The remaining two also have no limit on the number of transactions, but add the extra conditions of a "cooldown" and a "transaction fee". They are really variants of the second problem and are easy to handle.

Now let's get down to business and start solving.







## 1. The Enumeration Framework

First, the same old question: how do we enumerate?

As [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/) says, a dynamic programming algorithm is essentially enumerating the "states" and then picking the optimal result among the "choices".

So for this problem, let's look at each individual day, see how many possible "states" there are in total, and then find the "choices" for each "state". We want to enumerate all the "states", and the purpose of enumerating is to update the states according to the corresponding "choices". It sounds abstract, but just remember the two words "state" and "choice". Once we put it into practice below, it will be easy to understand.

```python
for state1 in all values of state1:
    for state2 in all values of state2:
        for ...
            dp[state1][state2][...] = best(choice1, choice2...)
```

For this problem, **there are three "choices" every day**: buy, sell, or do nothing. We use `buy`, `sell`, `rest` to represent these three choices.

The catch is that you can't freely pick any of the three choices every day, because `sell` must come after `buy`, and `buy` must come after `sell`. So the `rest` operation should also be split into two states: `rest` after `buy` (holding stock) and `rest` after `sell` (not holding stock). And don't forget that we also have the limit `k` on the number of transactions, which means you can only `buy` when `k > 0`.

> [!NOTE]
> Note that I'll use the word "transaction" frequently in this article. **We define one buy plus one sell as one "transaction"**.







Complicated, right? Don't be afraid. Our goal right now is only to enumerate. No matter how many states you have, all I have to do is list every one of them in one go.

**This problem has three "states"**: the first is the day, the second is the maximum number of transactions allowed, and the third is the current holding state (the `rest` state mentioned earlier; let's use 1 for holding and 0 for not holding). A three-dimensional array can then hold all combinations of these states:

```python
dp[i][k][0 or 1]
0 <= i <= n - 1, 1 <= k <= K
n is the number of days, capital K is the upper limit on transactions, 0 and 1 represent whether we hold the stock.
This problem has n × K × 2 states in total; enumerate them all and we're done.

for 0 <= i < n:
    for 1 <= k <= K:
        for s in {0, 1}:
            dp[i][k][s] = max(buy, sell, rest)
```

We can also describe the meaning of each state in natural language. For example, `dp[3][2][1]` means: today is the third day, I am holding the stock now, and I have made at most 2 transactions so far. Another example, `dp[2][3][0]` means: today is the second day, I am not holding the stock now, and I have made at most 3 transactions so far. Easy to understand, right?

The final answer we want is `dp[n - 1][K][0]`, that is, the maximum profit on the last day with at most `K` transactions allowed.

Readers may ask why it isn't `dp[n - 1][K][1]`. Because `dp[n - 1][K][1]` means we still hold the stock on the last day, while `dp[n - 1][K][0]` means the stock has been sold by the last day. Obviously, the profit of the latter must be greater than that of the former. 

Remember how to interpret the "states". Whenever something feels hard to understand, translate it into natural language and it becomes easy.







## 2. The State Transition Framework

Now that we've enumerated the "states", let's think about what "choices" each "state" has and how to update the "state".

Looking only at the "holding state", we can draw a state transition diagram:

![](https://labuladong.online/algo/images/stock/1.png)

This diagram shows clearly how each state (0 and 1) is transitioned to. Based on it, let's write the state transition equations:

```python
dp[i][k][0] = max(dp[i-1][k][0], dp[i-1][k][1] + prices[i])
              max( choose rest today,    choose sell today       )
```

Explanation: I don't hold the stock today. There are two possibilities, and I take the maximum profit of the two:

1. I didn't hold the stock yesterday, and the maximum transaction limit as of yesterday was `k`. Today I choose `rest`, so I still don't hold it today, and the maximum transaction limit is still `k`.

2. I held the stock yesterday, and the maximum transaction limit as of yesterday was `k`. But today I `sell`, so I no longer hold the stock today, and the maximum transaction limit is still `k`.

```python
dp[i][k][1] = max(dp[i-1][k][1], dp[i-1][k-1][0] - prices[i])
              max( choose rest today,     choose buy today        )
```

Explanation: I hold the stock today, and the maximum transaction limit is `k`. As for yesterday, there are two possibilities, and I take the maximum profit of the two:

1. I already held the stock yesterday, and the maximum transaction limit as of yesterday was `k`. Today I choose `rest`, so I still hold the stock today, and the maximum transaction limit is still `k`.

2. I didn't hold the stock yesterday, and the maximum transaction limit as of yesterday was `k - 1`. But today I choose `buy`, so now I hold the stock today, and the maximum transaction limit is `k`.

> [!NOTE]
> An important reminder here: **always keep the definition of the "state" in mind**. The state `k` is not defined as "the number of transactions already made", but as "the upper limit on the maximum number of transactions". If you are sure to make one transaction today, and you must guarantee that the maximum transaction limit as of today is `k`, then yesterday's maximum transaction limit must be `k - 1`. Here's a concrete example: suppose your bank card is required to have at least 100 yuan today, and you are sure you can earn 10 yuan today. Then you have to make sure that at least 90 yuan was left on the card yesterday.

This explanation should be clear enough. If we `buy`, we subtract `prices[i]` from the profit; if we `sell`, we add `prices[i]` to the profit. Today's maximum profit is the larger of these two possible choices.

Pay attention to the limit `k`. Choosing `buy` is equivalent to opening a transaction, so for yesterday, the upper limit `k` on the number of transactions should decrease by 1.

> [!NOTE]
> Let me add a correction here. I used to think that decreasing `k` by 1 on `sell` was equivalent to decreasing `k` by 1 on `buy`, but careful readers questioned this. After thinking it through, I found that the former is indeed wrong, because a transaction starts with `buy`. If choosing `buy` doesn't change the transaction count `k`, the number of transactions can end up exceeding the limit.







Now we've completed the hardest step in dynamic programming: the state transition equation. **If you understood everything so far, you can already solve all of the problems just by applying this framework**. There's only one last bit left, which is to define the base case, that is, the simplest situation. 

```python
dp[-1][...][0] = 0
Explanation: i starts from 0, so i = -1 means we haven't started yet, and the profit is of course 0.

dp[-1][...][1] = -infinity
Explanation: before we start, it's impossible to hold the stock.
Since our algorithm looks for a maximum, the initial value is set to a minimum so that taking the max is convenient.

dp[...][0][0] = 0
Explanation: k starts from 1, so k = 0 means no transactions are allowed at all, and the profit is of course 0.

dp[...][0][1] = -infinity
Explanation: when no transactions are allowed, it's impossible to hold the stock.
Since our algorithm looks for a maximum, the initial value is set to a minimum so that taking the max is convenient.
```

Let's summarize the state transition equations above:

```python
base case:
dp[-1][...][0] = dp[...][0][0] = 0
dp[-1][...][1] = dp[...][0][1] = -infinity

state transition equations:
dp[i][k][0] = max(dp[i-1][k][0], dp[i-1][k][1] + prices[i])
dp[i][k][1] = max(dp[i-1][k][1], dp[i-1][k-1][0] - prices[i])
```

Readers may ask: how do you express an array index of -1 in code, and how do you represent negative infinity? These are details, and there are many ways to implement them. The full framework is now complete, so let's make it concrete.







## 3. Solving the Problems

### 121. Best Time to Buy and Sell Stock

**First problem: LeetCode 121 "Best Time to Buy and Sell Stock", which corresponds to the case `k = 1`**:

<Problem slug="best-time-to-buy-and-sell-stock" />

Apply the state transition equations directly. Based on the base case, we can simplify a bit:

```python
dp[i][1][0] = max(dp[i-1][1][0], dp[i-1][1][1] + prices[i])
dp[i][1][1] = max(dp[i-1][1][1], dp[i-1][0][0] - prices[i]) 
            = max(dp[i-1][1][1], -prices[i])
Explanation: the base case for k = 0, so dp[i-1][0][0] = 0.

Now we find that k is always 1 and never changes, i.e., k no longer affects the state transition.
We can simplify further by removing every k:
dp[i][0] = max(dp[i-1][0], dp[i-1][1] + prices[i])
dp[i][1] = max(dp[i-1][1], -prices[i])
```

Write the code directly:

```java
int n = prices.length;
int[][] dp = new int[n][2];
for (int i = 0; i < n; i++) {
    dp[i][0] = Math.max(dp[i-1][0], dp[i-1][1] + prices[i]);
    dp[i][1] = Math.max(dp[i-1][1], -prices[i]);
}
return dp[n - 1][0];
```

Obviously, when `i = 0`, `i - 1` is an invalid index, because we haven't handled the base case of `i`. We can special-case it like this:





```java
if (i - 1 == -1) {
    dp[i][0] = 0;
    // from the state transition equation we get:
    //   dp[i][0] 
    // = max(dp[-1][0], dp[-1][1] + prices[i])
    // = max(0, -infinity + prices[i]) = 0
    // = max(dp[-1][0], dp[-1][1] + prices[i])
    // = max(0, -infinity + prices[i]) = 0

    dp[i][1] = -prices[i];
    // from the state transition equation we get:
    //   dp[i][1] 
    // = max(dp[-1][1], dp[-1][0] - prices[i])
    // = max(-infinity, 0 - prices[i]) 
    // = -prices[i]
    // = max(dp[-1][1], dp[-1][0] - prices[i])
    // = max(-infinity, 0 - prices[i]) 
    // = -prices[i]
    continue;
}
```



The first problem is solved, but handling the base case this way is cumbersome. Also, notice that in the state transition equation the new state depends only on one adjacent state, so we can use the technique from the earlier article [Space Compression for Dynamic Programming](https://labuladong.online/algo/dynamic-programming/space-optimization/). There's no need for the whole `dp` array; a single variable storing the adjacent state is enough, which brings the space complexity down to O(1):

```java
// original version
int maxProfit_k_1(int[] prices) {
    int n = prices.length;
    int[][] dp = new int[n][2];
    for (int i = 0; i < n; i++) {
        if (i - 1 == -1) {
            // base case
            dp[i][0] = 0;
            dp[i][1] = -prices[i];
            continue;
        }
        dp[i][0] = Math.max(dp[i-1][0], dp[i-1][1] + prices[i]);
        dp[i][1] = Math.max(dp[i-1][1], -prices[i]);
    }
    return dp[n - 1][0];
}

// space-optimized version
int maxProfit_k_1(int[] prices) {
    int n = prices.length;
    // base case: dp[-1][0] = 0, dp[-1][1] = -infinity
    int dp_i_0 = 0, dp_i_1 = Integer.MIN_VALUE;
    for (int i = 0; i < n; i++) {
        // dp[i][0] = max(dp[i-1][0], dp[i-1][1] + prices[i])
        dp_i_0 = Math.max(dp_i_0, dp_i_1 + prices[i]);
        // dp[i][1] = max(dp[i-1][1], -prices[i])
        dp_i_1 = Math.max(dp_i_1, -prices[i]);
    }
    return dp_i_0;
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/best-time-to-buy-and-sell-stock/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🍭 Code Visualization 🍭</strong>
</summary>
</details>
</a>
<hr/>

Both ways are equivalent, but this style of code is much more concise. Without the guidance of the state transition equation above, though, you definitely wouldn't understand it. For the problems that follow, you can compare the two to see how the space of the `dp` array is optimized away.

### 122. Best Time to Buy and Sell Stock II

**Second problem: LeetCode 122 "Best Time to Buy and Sell Stock II", which is the case where `k` is positive infinity**:

<Problem slug="best-time-to-buy-and-sell-stock-ii" />

The problem specifically emphasizes that you can sell on the same day, but I think this condition is completely redundant. If you buy and sell on the same day, the profit is of course 0, which is the same as making no transaction at all, isn't it? The key feature of this problem is that it gives no limit on the total number of transactions `k`, which is equivalent to `k` being positive infinity.

If `k` is positive infinity, then we can consider `k` and `k - 1` to be the same. The framework can be rewritten like this:

```python
dp[i][k][0] = max(dp[i-1][k][0], dp[i-1][k][1] + prices[i])
dp[i][k][1] = max(dp[i-1][k][1], dp[i-1][k-1][0] - prices[i])
            = max(dp[i-1][k][1], dp[i-1][k][0] - prices[i])

We find that k in the array no longer changes, so there is no need to record the state k:
dp[i][0] = max(dp[i-1][0], dp[i-1][1] + prices[i])
dp[i][1] = max(dp[i-1][1], dp[i-1][0] - prices[i])
```

Translate it directly into code:

```java
// original version
int maxProfit_k_inf(int[] prices) {
    int n = prices.length;
    int[][] dp = new int[n][2];
    for (int i = 0; i < n; i++) {
        if (i - 1 == -1) {
            // base case
            dp[i][0] = 0;
            dp[i][1] = -prices[i];
            continue;
        }
        dp[i][0] = Math.max(dp[i-1][0], dp[i-1][1] + prices[i]);
        dp[i][1] = Math.max(dp[i-1][1], dp[i-1][0] - prices[i]);
    }
    return dp[n - 1][0];
}

// space-optimized version
int maxProfit_k_inf(int[] prices) {
    int n = prices.length;
    int dp_i_0 = 0, dp_i_1 = Integer.MIN_VALUE;
    for (int i = 0; i < n; i++) {
        int temp = dp_i_0;
        dp_i_0 = Math.max(dp_i_0, dp_i_1 + prices[i]);
        dp_i_1 = Math.max(dp_i_1, temp - prices[i]);
    }
    return dp_i_0;
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/best-time-to-buy-and-sell-stock-ii/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌟 Code Visualization 🌟</strong>
</summary>
</details>
</a>
<hr/>

### 309. Best Time to Buy and Sell Stock with Cooldown

**Third problem: LeetCode 309 "Best Time to Buy and Sell Stock with Cooldown", where `k` is positive infinity but there is a cooldown between transactions**:

<Problem slug="best-time-to-buy-and-sell-stock-with-cooldown" />

It's the same as the previous problem, except that after each `sell` you have to wait one day before trading again. Just work this feature into the state transition equation of the previous problem:

```python
dp[i][0] = max(dp[i-1][0], dp[i-1][1] + prices[i])
dp[i][1] = max(dp[i-1][1], dp[i-2][0] - prices[i])
Explanation: when choosing to buy on day i, transition from the state of i-2, not i-1.
```

Translate it into code:

```java
// original version
int maxProfit_with_cool(int[] prices) {
    int n = prices.length;
    int[][] dp = new int[n][2];
    for (int i = 0; i < n; i++) {
        if (i - 1 == -1) {
            // base case 1
            dp[i][0] = 0;
            dp[i][1] = -prices[i];
            continue;
        }
        if (i - 2 == -1) {
            // base case 2
            dp[i][0] = Math.max(dp[i-1][0], dp[i-1][1] + prices[i]);
            // when i - 2 is less than 0, derive the corresponding base case from the state transition equation
            dp[i][1] = Math.max(dp[i-1][1], -prices[i]);
            //   dp[i][1] 
            // = max(dp[i-1][1], dp[-1][0] - prices[i])
            // = max(dp[i-1][1], 0 - prices[i])
            // = max(dp[i-1][1], -prices[i])
            continue;
        }
        dp[i][0] = Math.max(dp[i-1][0], dp[i-1][1] + prices[i]);
        dp[i][1] = Math.max(dp[i-1][1], dp[i-2][0] - prices[i]);
    }
    return dp[n - 1][0];
}

// space-optimized version
int maxProfit_with_cool(int[] prices) {
    int n = prices.length;
    int dp_i_0 = 0, dp_i_1 = Integer.MIN_VALUE;
    // represents dp[i-2][0]
    int dp_pre_0 = 0;
    for (int i = 0; i < n; i++) {
        int temp = dp_i_0;
        dp_i_0 = Math.max(dp_i_0, dp_i_1 + prices[i]);
        dp_i_1 = Math.max(dp_i_1, dp_pre_0 - prices[i]);
        dp_pre_0 = temp;
    }
    return dp_i_0;
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/best-time-to-buy-and-sell-stock-with-cooldown/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌈 Code Visualization 🌈</strong>
</summary>
</details>
</a>
<hr/>

### 714. Best Time to Buy and Sell Stock with Transaction Fee



**Fourth problem: LeetCode 714 "Best Time to Buy and Sell Stock with Transaction Fee", where `k` is positive infinity and transaction fees are taken into account**:

<Problem slug="best-time-to-buy-and-sell-stock-with-transaction-fee" />

Every transaction costs a fee, so just subtract the fee from the profit. Rewrite the equations:

```python
dp[i][0] = max(dp[i-1][0], dp[i-1][1] + prices[i])
dp[i][1] = max(dp[i-1][1], dp[i-1][0] - prices[i] - fee)
Explanation: it's as if the price of buying the stock went up.
Subtracting it in the first equation works too; it's as if the price of selling the stock went down.
```

> [!NOTE]
> If you subtract `fee` in the first equation directly, some test cases will fail. The cause is integer overflow, not a problem with the approach. One fix is to change every `int` in the code to `long` to avoid the `int` overflow.

Translate it directly into code. Note that after the state transition equation changes, the base case has to change accordingly:

```java
// original version
int maxProfit_with_fee(int[] prices, int fee) {
    int n = prices.length;
    int[][] dp = new int[n][2];
    for (int i = 0; i < n; i++) {
        if (i - 1 == -1) {
            // base case
            dp[i][0] = 0;
            dp[i][1] = -prices[i] - fee;
            //   dp[i][1]
            // = max(dp[i - 1][1], dp[i - 1][0] - prices[i] - fee)
            // = max(dp[-1][1], dp[-1][0] - prices[i] - fee)
            // = max(-inf, 0 - prices[i] - fee)
            // = -prices[i] - fee
            continue;
        }
        dp[i][0] = Math.max(dp[i - 1][0], dp[i - 1][1] + prices[i]);
        dp[i][1] = Math.max(dp[i - 1][1], dp[i - 1][0] - prices[i] - fee);
    }
    return dp[n - 1][0];
}

// space-optimized version
int maxProfit_with_fee(int[] prices, int fee) {
    int n = prices.length;
    int dp_i_0 = 0, dp_i_1 = Integer.MIN_VALUE;
    for (int i = 0; i < n; i++) {
        int temp = dp_i_0;
        dp_i_0 = Math.max(dp_i_0, dp_i_1 + prices[i]);
        dp_i_1 = Math.max(dp_i_1, temp - prices[i] - fee);
    }
    return dp_i_0;
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/best-time-to-buy-and-sell-stock-with-transaction-fee/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌈 Code Visualization 🌈</strong>
</summary>
</details>
</a>
<hr/>



### 123. Best Time to Buy and Sell Stock III

**Fifth problem: LeetCode 123 "Best Time to Buy and Sell Stock III", which is the case `k = 2`**:

<Problem slug="best-time-to-buy-and-sell-stock-iii" />

`k = 2` is slightly different from the previous problems, because those cases didn't have much to do with `k`: either `k` is positive infinity and the state transition has nothing to do with `k`, or `k = 1`, which is right next to the base case `k = 0` and ends up with no presence either.

In this problem with `k = 2`, and in the case covered later where `k` is any positive integer, the handling of `k` comes to the fore. Let's write the code directly and analyze the reasons as we go.

```java
The original state transition equations, with nothing to simplify
dp[i][k][0] = max(dp[i-1][k][0], dp[i-1][k][1] + prices[i])
dp[i][k][1] = max(dp[i-1][k][1], dp[i-1][k-1][0] - prices[i])
```

Following the earlier code, we might take it for granted and write this (wrong):

```java
int k = 2;
int[][][] dp = new int[n][k + 1][2];
for (int i = 0; i < n; i++) {
    if (i - 1 == -1) {
        // handle the base case
        dp[i][k][0] = 0;
        dp[i][k][1] = -prices[i];
        continue;
    }
    dp[i][k][0] = Math.max(dp[i-1][k][0], dp[i-1][k][1] + prices[i]);
    dp[i][k][1] = Math.max(dp[i-1][k][1], dp[i-1][k-1][0] - prices[i]);
}
return dp[n - 1][k][0];
```

Why is it wrong? Didn't I write it according to the state transition equations?

Remember the "enumeration framework" we summarized earlier? It says we must enumerate all states. In fact, all of our previous solutions do enumerate all states; it's just that `k` was simplified away in those problems.

For example, the code framework for the first problem, with `k = 1`:

```java
int n = prices.length;
int[][] dp = new int[n][2];
for (int i = 0; i < n; i++) {
    dp[i][0] = Math.max(dp[i-1][0], dp[i-1][1] + prices[i]);
    dp[i][1] = Math.max(dp[i-1][1], -prices[i]);
}
return dp[n - 1][0];
```

But when `k = 2`, the effect of `k` hasn't been eliminated, so we must enumerate `k`:

```java
// original version
int maxProfit_k_2(int[] prices) {
    int max_k = 2, n = prices.length;
    int[][][] dp = new int[n][max_k + 1][2];
    for (int i = 0; i < n; i++) {
        for (int k = max_k; k >= 1; k--) {
            if (i - 1 == -1) {
                // handle the base case
                dp[i][k][0] = 0;
                dp[i][k][1] = -prices[i];
                continue;
            }
            dp[i][k][0] = Math.max(dp[i-1][k][0], dp[i-1][k][1] + prices[i]);
            dp[i][k][1] = Math.max(dp[i-1][k][1], dp[i-1][k-1][0] - prices[i]);
        }
    }
    // enumerated n × max_k × 2 states, correct.
    return dp[n - 1][max_k][0];
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/best-time-to-buy-and-sell-stock-iii/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🍭 Code Visualization 🍭</strong>
</summary>
</details>
</a>
<hr/>



> [!NOTE]
> **Some readers will surely wonder here: the base case of `k` is 0, so shouldn't we enumerate the state `k` with `k = 1, k++`? And if you really do traverse `k` from small to large like this, you'll find the submission is accepted too**.

This is a fair question. Our earlier article [Dynamic Programming FAQ](https://labuladong.online/algo/dynamic-programming/faq-summary/) explained how the traversal order of the `dp` array is determined: it mainly depends on the base case, starting from the base case and moving step by step toward the result.

But why does my traversal of `k` from large to small also pass? Look closely: `dp[i][k][..]` doesn't depend on `dp[i][k - 1][..]`, but on `dp[i - 1][k - 1][..]`, and `dp[i - 1][..][..]` has all been computed already. So whether you use `k = max_k, k--` or `k = 1, k++`, you get the correct answer.

Then why do I use `k = max_k, k--`? Because it matches the semantics:

When you buy stocks, what is the initial "state"? It should start from day 0, with no buying or selling done yet, so the maximum transaction limit `k` should be `max_k`. As the "state" advances, you make transactions, and the transaction limit `k` should keep decreasing. Seen this way, `k = max_k, k--` fits the real scenario better.

Of course, the range of `k` is small here, so you can also drop the for loop and simply list all the cases for k = 1 and 2:

```java
// state transition equations:
// dp[i][2][0] = max(dp[i-1][2][0], dp[i-1][2][1] + prices[i])
// dp[i][2][1] = max(dp[i-1][2][1], dp[i-1][1][0] - prices[i])
// dp[i][1][0] = max(dp[i-1][1][0], dp[i-1][1][1] + prices[i])
// dp[i][1][1] = max(dp[i-1][1][1], -prices[i])

// space-optimized version
int maxProfit_k_2(int[] prices) {
    // base case
    int dp_i10 = 0, dp_i11 = Integer.MIN_VALUE;
    int dp_i20 = 0, dp_i21 = Integer.MIN_VALUE;
    for (int price : prices) {
        dp_i20 = Math.max(dp_i20, dp_i21 + price);
        dp_i21 = Math.max(dp_i21, dp_i10 - price);
        dp_i10 = Math.max(dp_i10, dp_i11 + price);
        dp_i11 = Math.max(dp_i11, -price);
    }
    return dp_i20;
}
```

With the state transition equations and clearly named variables as a guide, I'm sure you can understand it easily. In fact, we could be deliberately mysterious and rename the four variables above to `a, b, c, d`. Then whoever sees your code will be astonished and regard you with deep respect.

### 188. Best Time to Buy and Sell Stock IV

Sixth problem: LeetCode 188 "Best Time to Buy and Sell Stock IV", where `k` can be any number given by the problem:

<Problem slug="best-time-to-buy-and-sell-stock-iv" />

With the groundwork of `k = 2` from the previous problem, this one should be no different from the first solution of the previous problem. Just replace `k = 2` with the input `k`.

But if you try it, you get a memory limit exceeded error. It turns out the `k` passed in can be very large, which makes the `dp` array too big. So think about it: how large can the number of transactions `k` be at most?

A transaction consists of a buy and a sell, so it takes at least two days. Therefore, an effective limit `k` should not exceed `n/2`. Beyond that, it no longer constrains anything, which is equivalent to `k` being unlimited, and we've already solved that case.

So we can simply reuse the earlier code:

```java
int maxProfit_k_any(int max_k, int[] prices) {
    int n = prices.length;
    if (n <= 0) {
        return 0;
    }
    if (max_k > n / 2) {
        // reuse the earlier case where the number of transactions k is unlimited
        return maxProfit_k_inf(prices);
    }

    // base case:
    // dp[-1][...][0] = dp[...][0][0] = 0
    // dp[-1][...][1] = dp[...][0][1] = -infinity
    int[][][] dp = new int[n][max_k + 1][2];
    // base case when k = 0
    for (int i = 0; i < n; i++) {
        dp[i][0][1] = Integer.MIN_VALUE;
        dp[i][0][0] = 0;
    }

    for (int i = 0; i < n; i++) 
        for (int k = max_k; k >= 1; k--) {
            if (i - 1 == -1) {
                // handle the base case when i = -1
                dp[i][k][0] = 0;
                dp[i][k][1] = -prices[i];
                continue;
            }
            dp[i][k][0] = Math.max(dp[i-1][k][0], dp[i-1][k][1] + prices[i]);
            dp[i][k][1] = Math.max(dp[i-1][k][1], dp[i-1][k-1][0] - prices[i]);     
        }
    return dp[n - 1][max_k][0];
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/best-time-to-buy-and-sell-stock-iv/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌟 Code Visualization 🌟</strong>
</summary>
</details>
</a>
<hr/>



At this point, all 6 problems have been solved with one state transition equation.

## All Methods in One

If you've made it this far, you deserve a round of applause. Understanding such a complex dynamic programming problem for the first time must have cost you quite a few brain cells, but it's worth it. The stock series is already among the harder dynamic programming problems. If you can figure all of these out, what do those other small fry amount to?

**You've now been through the first eighty of the eighty-one trials. Finally, I'm going to give you one more challenge: please implement the following function**:

```java
int maxProfit_all_in_one(int max_k, int[] prices, int cooldown, int fee);
```

Given an array of stock prices `prices`, you can make at most `max_k` transactions. Each transaction costs an extra `fee`, and after each transaction you must go through a cooldown of `cooldown` days before making the next one. Compute and return the maximum profit you can get.

Well, did that scare you? If you threw a problem like this at someone out of the blue, they'd probably cough up blood on the spot. But since we've worked up to it step by step, you should easily see that this problem is just a combination of the cases we discussed earlier.

So we just need to mix together the pieces of code we implemented before, and **add the `cooldown` and `fee` constraints to both the base case and the state transition equations**:

```java
// consider the transaction limit, the cooldown and the transaction fee all together
int maxProfit_all_in_one(int max_k, int[] prices, int cooldown, int fee) {
    int n = prices.length;
    if (n <= 0) {
        return 0;
    }
    if (max_k > n / 2) {
        // the case where the number of transactions k is unlimited
        return maxProfit_k_inf(prices, cooldown, fee);
    }

    int[][][] dp = new int[n][max_k + 1][2];
    // base case when k = 0
    for (int i = 0; i < n; i++) {
        dp[i][0][1] = Integer.MIN_VALUE;
        dp[i][0][0] = 0;
    }

    for (int i = 0; i < n; i++) 
        for (int k = max_k; k >= 1; k--) {
            if (i - 1 == -1) {
                // base case 1
                dp[i][k][0] = 0;
                dp[i][k][1] = -prices[i] - fee;
                continue;
            }

            // base case with cooldown
            if (i - cooldown - 1 < 0) {
                // base case 2
                dp[i][k][0] = Math.max(dp[i-1][k][0], dp[i-1][k][1] + prices[i]);
                // don't forget to subtract fee
                dp[i][k][1] = Math.max(dp[i-1][k][1], -prices[i] - fee);
                continue;
            }
            dp[i][k][0] = Math.max(dp[i-1][k][0], dp[i-1][k][1] + prices[i]);
            // consider both cooldown and fee
            dp[i][k][1] = Math.max(dp[i-1][k][1], dp[i-cooldown-1][k-1][0] - prices[i] - fee);     
        }
    return dp[n - 1][max_k][0];
}

// unlimited k, with transaction fee and cooldown
int maxProfit_k_inf(int[] prices, int cooldown, int fee) {
    int n = prices.length;
    int[][] dp = new int[n][2];
    for (int i = 0; i < n; i++) {
        if (i - 1 == -1) {
            // base case 1
            dp[i][0] = 0;
            dp[i][1] = -prices[i] - fee;
            continue;
        }

        // base case with cooldown
        if (i - cooldown - 1 < 0) {
            // base case 2
            dp[i][0] = Math.max(dp[i-1][0], dp[i-1][1] + prices[i]);
            // don't forget to subtract fee
            dp[i][1] = Math.max(dp[i-1][1], -prices[i] - fee);
            continue;
        }
        dp[i][0] = Math.max(dp[i - 1][0], dp[i - 1][1] + prices[i]);
        // consider both cooldown and fee
        dp[i][1] = Math.max(dp[i - 1][1], dp[i - cooldown - 1][0] - prices[i] - fee);
    }
    return dp[n - 1][0];
}
```

You can use this `maxProfit_all_in_one` function to solve the 6 problems above. Since we can't optimize the `dp` array, its efficiency isn't optimal, but its correctness is certainly fine.

Let's wrap up. This article showed how to solve complex problems through state transitions, and used one state transition equation to solve 6 stock trading problems. Looking back now, it wasn't that scary, was it?

The key is to list all possible "states" and then think about how to enumerate and update these "states". We usually use a multidimensional `dp` array to store the states, start from the base case and push forward, and when we reach the final state, that's the answer we want. Thinking about this process, do you get a better feel for what the term "dynamic programming" means?

For the stock trading problems specifically, we found three states and used a three-dimensional array. It's still nothing more than enumerate + update, but we can make it sound fancier and call it "3D DP". Doesn't that sound impressive?







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Optimal Substructure and the dp Array Traversal Direction](https://labuladong.online/algo/dynamic-programming/faq-summary/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| - | [Sword Offer 63. Maximum Profit of Stocks](https://leetcode.cn/problems/gu-piao-de-zui-da-li-run-lcof/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)