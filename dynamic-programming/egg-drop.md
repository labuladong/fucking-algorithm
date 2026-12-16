# Classic Dynamic Programming: Egg Drop



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [887. Super Egg Drop](https://leetcode.com/problems/super-egg-drop/) | [887. Super Egg Drop](https://leetcode.cn/problems/super-egg-drop/) | 🔴 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/)

This article is about a very classic algorithm problem: given some floors and some eggs, compute the minimum number of attempts needed to find the floor from which an egg just barely doesn't break. The big tech companies in China, as well as Google and Facebook, often ask it in interviews. It's just that they think dropping eggs is too wasteful, so they change it to dropping cups, broken bowls and so on.

We'll get to the specific problem in a moment. There are many techniques for solving it: dynamic programming alone has several approaches with different efficiency, and at the end there is an extremely efficient mathematical solution. In keeping with the usual style of this book, we refuse overly weird tricks, because you can't generalize from them, so learning them isn't worth it.

Let's study this problem with the general dynamic programming approach that we keep emphasizing.







## 1. Understanding the problem

This is LeetCode problem 887, "Super Egg Drop". Let me describe it:

In front of you is a building with `N` floors, numbered from 1 to `N`, and you are given `K` eggs (`K` is at least 1). It is certain that this building has a floor `0 <= F <= N` such that an egg dropped from it **just barely doesn't break** (eggs break from any floor higher than `F`, and don't break from any floor lower than `F`; if an egg doesn't break, you can pick it up and drop it again). The question is: in the **worst** case, how many times do you **at least** need to drop an egg to **determine** this floor `F`?

In other words, you need to find the highest floor `F` from which an egg doesn't break. But what does "at least" how many drops in the "worst case" mean? An example for each will make it clear.

Say **we ignore the limit on the number of eggs for now** and there are 7 floors. How do you find the floor where the egg just breaks?

The most primitive way is a linear scan: I drop an egg from floor 1, it doesn't break; I go to floor 2 and drop it, it doesn't break; I go to floor 3...

With this strategy, the **worst** case is that the egg still hasn't broken when I reach floor 7 (`F = 7`), which means I dropped the egg 7 times.

Now you should understand what "worst case" means: **the egg breaks only when the search interval is exhausted**. It's not that the egg breaks on your first drop from floor 1; that's good luck, not the worst case.

Now let's understand what "at least" how many drops means. Still ignoring the limit on the number of eggs, and with the same 7 floors, we can optimize the strategy.

The best strategy is to use the idea of binary search. I first go to floor `(1 + 7) / 2 = 4` and drop an egg:

If it breaks, `F` is less than 4, so I go to floor `(1 + 3) / 2 = 2` and try...

If it doesn't break, `F` is greater than or equal to 4, so I go to floor `(5 + 7) / 2 = 6` and try...

With this strategy, the **worst** case is that the egg still hasn't broken when you reach floor 7 (`F = 7`), or that the eggs keep breaking all the way down to floor 1 (`F = 0`). But whichever worst case it is, you only need `log7` rounded up, i.e. 3 attempts, which is fewer than the 7 attempts just now. This is what **at least** how many drops means.







In fact, if the number of eggs is unlimited, the binary search idea obviously gives the minimum number of attempts. But the problem is that **you now have a limit `K` on the number of eggs, so using binary search directly doesn't work**.

For example, if you are given only 1 egg and there are 7 floors, do you dare use binary search? You go straight to floor 4 and drop it. If the egg doesn't break, fine, you can pick it up and try higher floors. But if it breaks, you have no eggs left to keep testing with, and you can't determine the floor `F` from which the egg just doesn't break.

In this case you can only use a linear scan, trying floor by floor from the bottom up. So in the worst case you need 7 drops, and the algorithm should return 7.

Some readers may have this idea: binary search is undoubtedly the fastest way to rule out floors, so why not use binary search first, and switch to a linear scan when only 1 egg is left? Wouldn't that give the minimum number of drops?

Unfortunately, no. For example, make the building taller, 100 floors, and take 2 eggs. You drop one from floor 50 and it breaks. Then you can only scan floors 1 to 49 linearly, and in the worst case you need 50 drops.

If instead of "dividing by two" you "divide by five" or "divide by ten", the number of attempts in the worst case drops sharply. Say you drop the first egg every ten floors, and wherever it breaks, you scan linearly one floor at a time with the second egg. In total that's no more than 20 drops. The optimal answer is actually 14. There are a great many optimal strategies, and there's no real regularity to them.

I've said all this just to make sure that everyone understands what the problem means, and realizes that it really is complex: it's not easy even to work out by hand, so how do we solve it with an algorithm?







## 2. Analyzing the approach

For a dynamic programming problem, just apply the framework we have emphasized many times: what are the "states" of this problem, what are the "choices", and then enumerate.

**The "states" are obvious: the number of eggs you currently have, `K`, and the number of floors you need to test, `N`**. As the testing goes on, the number of eggs may decrease and the search range of floors shrinks. That is how the states change.

**The "choice" is simply choosing which floor to drop the egg from**. Looking back at the linear scan and the binary search idea, binary search drops the egg from the middle of the floor interval each time, while the linear scan tests upward floor by floor. Different choices cause different state transitions.

Now that the "states" and the "choice" are clear, **the basic dynamic programming idea takes shape**: it must be a two-dimensional `dp` array, or a `dp` function with two state parameters, that represents the state transition; plus a for loop that goes through all the choices and updates the state with the best one:





```java
// definition: the current state is K eggs, facing N floors
// returns the minimum number of egg drops in this state
int dp(int K, int N) {
    int res;
    for (int i = 1; i <= N; i++) {
        res = Math.min(res, drop an egg from floor i this time);
    }
    return res;
}
```



This pseudo-code doesn't show the recursion and the state transition yet, but the rough algorithm framework is already done.

After we choose to drop an egg from floor `i`, two things can happen: the egg breaks, or the egg doesn't break. **Note that this is where the state transition comes in**:

**If the egg breaks**, the number of eggs `K` should decrease by one, and the floor interval to search should change from `[1..N]` to `[1..i-1]`, `i-1` floors in total;

**If the egg doesn't break**, the number of eggs `K` stays the same, and the floor interval to search should change from `[1..N]` to `[i+1..N]`, `N-i` floors in total.

![](https://labuladong.online/algo/images/drop-egg/1.jpg)

> [!NOTE]
> Careful readers may ask: if the egg dropped from floor `i` doesn't break, and the search interval shrinks to the floors above, shouldn't it include floor `i`? No need, because it's already included. As I said at the beginning, `F` can be equal to 0. After recursing upward, floor `i` is effectively floor 0 and can be reached, so there is no mistake.

Because we want the number of egg drops in the **worst case**, whether the egg breaks on floor `i` depends on which case gives the **larger** result:





```java
int dp(int K, int N):
    for 1 <= i <= N:
        // minimum number of egg drops in the worst case
        res = min(res, max(
                // broken
                dp(K - 1, i - 1),
                // not broken
                dp(K, N - i),
            ) + 1
            // one drop was made from floor i, so add one
        )
    return res
```

The base case of the recursion is easy to understand: when the number of floors `N` is 0, obviously no drops are needed; when the number of eggs `K` is 1, obviously we can only scan all the floors linearly:

```java
int dp(int K, int N) {
    // base case
    if (K == 1) return N;
    if (N == 0) return 0;
    // ...
}
```



At this point the problem is actually solved! Just add a memo to eliminate the overlapping subproblems:

```java
class Solution {
    // memo
    int[][] memo;

    public int superEggDrop(int K, int N) {
        // m never exceeds N (linear scan)
        memo = new int[K + 1][N + 1];
        for (int[] row : memo) {
            Arrays.fill(row, -666);
        }
        return dp(K, N);
    }

    // definition: with K eggs in hand, facing N floors, the minimum number of egg drops is dp(K, N)
    int dp(int K, int N) {
        // base case
        if (K == 1) return N;
        if (N == 0) return 0;

        // check the memo to avoid redundant computation
        if (memo[K][N] != -666) {
            return memo[K][N];
        }
        // state transition equation
        int res = Integer.MAX_VALUE;
        for (int i = 1; i <= N; i++) {
            // try every floor and take the minimum number of egg drops
            res = Math.min(
                res,
                // take the worst case of broken and not broken
                Math.max(dp(K, N - i), dp(K - 1, i - 1)) + 1
            );
        }
        // store the result in the memo
        memo[K][N] = res;
        return res;
    }
}
```

What is the time complexity of this algorithm? **The time complexity of a dynamic programming algorithm is the number of subproblems × the complexity of the function itself**.

The complexity of the function itself is its complexity without the recursive part. Here the `dp` function has one for loop, so the complexity of the function itself is O(N).

The number of subproblems is the total number of state combinations, obviously the product of the two states, which is O(KN). So the total time complexity of the algorithm is O(K*N^2), and the space complexity is O(KN).

This problem is complex, yet the code is very concise. That's the nature of dynamic programming: enumeration plus memo/DP table optimization. There's really nothing new.

Some readers may not understand why the code uses a for loop to go through the floors `[1..N]`, and may confuse this logic with the linear scan discussed earlier. They're not the same: **this is just making one "choice"**.

Say you have 2 eggs and face 10 floors. Which floor do you choose to drop from **this time**? You don't know, so try all 10 floors. How to choose next time is not your concern: with a correct state transition, the recursive algorithm computes the cost of every choice, and the best one we take is the optimal solution.

Besides, there are better solutions to this problem. For example, changing the for loop in the code to a binary search lowers the time complexity to O(K\*N\*logN); improving the dynamic programming solution further lowers it to O(KN); and solving it with math gets the optimal time complexity O(K*logN), with space complexity O(1).

The binary search solution is also a bit misleading. You may well think it has something to do with the binary search idea for dropping eggs that we discussed earlier, but in fact they have nothing at all to do with each other. Binary search works here because the graph of the function in the state transition equation is monotonic, so the extreme value can be found quickly.

Next, let's see how to optimize.







## 3. Binary search optimization

The core of the binary search optimization is the monotonicity of the state transition equation. First, a brief recap of the original dynamic programming idea:

1. Brute-force: try dropping an egg from every floor `1 <= i <= N`, and each time choose the floor with the **fewest** attempts;

2. Each drop has two possible outcomes: the egg breaks or it doesn't;

3. If the egg breaks, `F` should be below floor `i`; otherwise, `F` should be above floor `i`;

4. Whether the egg breaks or not depends on which case needs **more** attempts, because we want the result in the worst case.

The core state transition code is this part:





```java
// the current state is K eggs, facing N floors
// returns the optimal result in this state
int dp(int K, int N):
    for 1 <= i <= N:
        // minimum number of egg drops in the worst case
        res = min(res, max(
                    // broken
                    dp(K - 1, i - 1),
                    // not broken
                    dp(K, N - i),
                ) + 1
                // one drop was made from floor i, so add one
            )
    return res
```



This for loop is the concrete code implementation of the following state transition equation:

![](https://labuladong.online/algo/images/drop-egg/formula1.png)

If you can understand this state transition equation, the binary search optimization is easy to understand.

First, from the definition of the `dp(K, N)` array (with `K` eggs facing `N` floors, the minimum number of drops needed), **it's easy to see that when `K` is fixed, this function must be monotonically increasing as `N` increases**. However clever your strategy is, more floors must mean more tests.

Now look at the two functions `dp(K - 1, i - 1)` and `dp(K, N - i)`, where `i` increases from 1 to `N`. If we fix `K` and `N` and **treat these two as functions of `i`, the former should be monotonically increasing as `i` increases, and the latter should be monotonically decreasing as `i` increases**:

![](https://labuladong.online/algo/images/drop-egg/2.jpg)

Taking the larger of the two, and then the minimum of these maximums, is really just finding the intersection of the two lines, that is, the lowest point of the red polyline.

As I said in the earlier article [A Thinking Framework for Applying Binary Search in Practice](https://labuladong.online/algo/frequency-interview/binary-search-in-action/), binary search is widely applicable: whenever you can find a monotonic function relationship, you can very likely use binary search to optimize the complexity of a linear search. Looking back at the curves of these two `dp` functions, the lowest point we want is exactly this situation:

```java
for (int i = 1; i <= N; i++) {
    if (dp(K - 1, i - 1) == dp(K, N - i))
        return dp(K, N - i);
}
```

If you're familiar with binary search, you surely noticed right away: isn't this equivalent to finding the Valley value? Binary search can find this point quickly. Let's go straight to the code, which turns the linear search in the `dp` function into a binary search and speeds up the search:

```java
class Solution {
    // memo
    int[][] memo;

    public int superEggDrop(int K, int N) {
        // m never exceeds N (linear scan)
        memo = new int[K + 1][N + 1];
        for (int[] row : memo) {
            Arrays.fill(row, -666);
        }
        return dp(K, N);
    }

    // definition: with K eggs in hand, facing N floors, the minimum number of egg drops is dp(K, N)
    int dp(int K, int N) {
        // base case
        if (K == 1) return N;
        if (N == 0) return 0;

        // check the memo to avoid redundant computation
        if (memo[K][N] != -666) {
            return memo[K][N];
        }

        // for (int i = 1; i <= N; i++) {
        //     res = Math.min(
        //         res,
        //         Math.max(dp(K, N - i), dp(K - 1, i - 1)) + 1
        //     );
        // }

        // use binary search instead of linear search
        int res = Integer.MAX_VALUE;
        int lo = 1, hi = N;
        while (lo <= hi) {
            int mid = lo + (hi - lo) / 2;
            // the two cases where the egg breaks or doesn't break on floor mid
            int broken = dp(K - 1, mid - 1);
            int not_broken = dp(K, N - mid);
            // res = min(max(broken, not broken) + 1)
            if (broken > not_broken) {
                hi = mid - 1;
                res = Math.min(res, broken + 1);
            } else {
                lo = mid + 1;
                res = Math.min(res, not_broken + 1);
            }
        }
        memo[K][N] = res;
        return res;
    }
}
```

What is the time complexity of this algorithm? **The time complexity of a dynamic programming algorithm is the number of subproblems × the complexity of the function itself**.

The complexity of the function itself is its complexity without the recursive part. Here the `dp` function uses one binary search, so the complexity of the function itself is O(logN).

The number of subproblems is the total number of state combinations, obviously the product of the two states, which is O(KN).

So the total time complexity of the algorithm is O(KNlogN), and the space complexity is O(KN). This is somewhat more efficient than the previous O(KN^2) algorithm.

## 4. Redefining the state transition

Finding the state transition in dynamic programming is a matter of opinion and a bit of a dark art. Different state definitions lead to different solutions, and those solutions and their complexity may differ enormously. This problem is a very good example.

Let's review the meaning of the `dp` array we defined earlier:





```java
int dp(int k, int n)
// the current state is k eggs, facing n floors
// returns the minimum number of egg drops in this state
```

It's the same if expressed with a `dp` array:

```java
dp[k][n] = m
// the current state is k eggs, facing n floors
// the minimum number of egg drops in this state is m
```



By this definition, **once the current number of eggs and the number of floors are determined, we know the minimum number of egg drops**. The final answer we want is the result of `dp(K, N)`.

With this idea, we definitely have to enumerate all possible ways of dropping. The binary search optimization is just "pruning" that reduces the search space; the essential idea hasn't changed, and it's still enumeration.

Now we slightly modify the definition of the `dp` array: **once the current number of eggs and the maximum number of drops allowed are determined, we know the highest number of floors for which `F` can be determined**. Specifically, it means this:





```java
dp[k][m] = n
// currently there are k eggs, and m drops can be attempted
// in this state, in the worst case, a building of at most n floors can be tested exactly

// for example, dp[1][7] = 7 means:
// you now have 1 egg and are allowed to drop it 7 times;
// in this state you can be given at most 7 floors
// such that you can determine the floor F from which the egg just doesn't break
// (a linear probe, floor by floor)
```



This is really a "reversed" version of our original idea. Let's not worry about how to write its state transition yet, and first think about this: under this definition, what is the final answer we want?

What we ultimately want is the number of drops `m`, but now `m` is among the states rather than the result of the `dp` array. We can handle it like this:

```java
int superEggDrop(int K, int N) {

    int m = 0;
    while (dp[K][m] < N) {
        m++;
        // state transition...
    }
    return m;
}
```

Doesn't the problem **give you `K` eggs and `N` floors, and ask for the minimum number of tests `m` in the worst case**? The `while` loop ends when `dp[K][m] == N`, which means **given `K` eggs and `m` tests, at most `N` floors can be tested in the worst case**.

Look carefully at these two descriptions: they are exactly the same! So organizing the code this way is correct. The key is how to find the state transition equation, and for that we have to start from our original idea. The earlier solution came with this diagram to help you understand the state transition:

![](https://labuladong.online/algo/images/drop-egg/1.jpg)

This diagram describes only one particular floor `i`; the original solution still has to scan all the floors, linearly or by binary search, to find the maximum and minimum. But with the present `dp` definition none of this is needed, based on the following two facts:

**1. Whichever floor you drop the egg from, the egg can only break or not break. If it breaks, test the floors below; if it doesn't, test the floors above**.

**2. Whether you go up or down, total number of floors = number of floors above + number of floors below + 1 (the current floor)**.

Based on this, we can write the following state transition equation:

```python
dp[k][m] = dp[k][m - 1] + dp[k - 1][m - 1] + 1
```

**`dp[k][m - 1]` is the number of floors above**, because the number of eggs `k` is unchanged, meaning the egg didn't break, and the number of drops `m` decreases by one;

**`dp[k - 1][m - 1]` is the number of floors below**, because the number of eggs `k` decreases by one, meaning the egg broke, and the number of drops `m` also decreases by one.

> [!NOTE]
> Why does `m` decrease by one rather than increase by one? The definition above is very clear: `m` is an upper bound on the number of drops allowed, not the number of drops made.

![](https://labuladong.online/algo/images/drop-egg/3.jpg)

At this point the whole idea is complete. Just fill the state transition equation into the framework:

```java
class Solution {
    public int superEggDrop(int K, int N) {
        // m never exceeds N (linear scan)
        int[][] dp = new int[K + 1][N + 1];
        // base case:
        // dp[0][..] = 0
        // dp[..][0] = 0
        // Java initializes arrays to 0 by default
        int m = 0;
        while (dp[K][m] < N) {
            m++;
            for (int k = 1; k <= K; k++)
                dp[k][m] = dp[k][m - 1] + dp[k - 1][m - 1] + 1;
        }
        return m;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/super-egg-drop/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>👾 Code Visualization 👾</strong>
</summary>
</details>
</a>
<hr/>



If you still find this code a bit hard to understand, it's actually equivalent to writing this:

```java
for (int m = 1; dp[K][m] < N; m++)
    for (int k = 1; k <= K; k++)
        dp[k][m] = dp[k][m - 1] + dp[k - 1][m - 1] + 1;
```

This form of code looks much more familiar, right? Because what we want is not a value in the `dp` array but an index `m` that meets a condition, we use a `while` loop to find this `m`, that's all.

What is the time complexity of this algorithm? Clearly it's the complexity of two nested loops, O(KN).

Also note that the transition of `dp[m][k]` depends only on the two states to the left and upper left, so it can be optimized to a one-dimensional `dp` array according to the earlier article [Space Compression in Dynamic Programming](https://labuladong.online/algo/dynamic-programming/space-optimization/). I won't write it here.

## 5. It can be optimized even further

We could keep optimizing from here. I won't go into the details, just briefly mention the idea.

Building on the idea above, **note that the function `dp(m, k)` increases monotonically with `m`, because when the number of eggs `k` is unchanged, the more tests are allowed, the more floors can be tested**.

Here we can again use binary search to quickly approach the termination condition `dp[K][m] == N`, and the time complexity drops further to O(KlogN). But I think being able to write the O(K\*N\*logN) binary search optimization is enough. As for these later solutions, I don't think it's very necessary to master them. Only by keeping your desires within the limits of your abilities can you be happy!

What's certain, though, is that if binary search replaces the linear scan over the values of `m`, the rough framework of the code must involve changing the while loop that enumerates `m`:

```java
// change the linear search to a binary search
// for (int m = 1; dp[K][m] < N; m++)
int lo = 1, hi = N;
while (lo < hi) {
    int mid = (lo + hi) / 2;
    if (... < N) {
        lo = ...
    } else {
        hi = ...
    }
    
    for (int k = 1; k <= K; k++) {
        // state transition equation
    }
}
```

A brief summary: the first binary search optimization uses the monotonicity of the `dp` function to search for the answer quickly with binary search. The second optimization cleverly modifies the state transition equation, which simplifies the solving process, but correspondingly the logic is harder to come up with. You could further optimize the second solution with some math and binary search, but that isn't really worth mastering.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [A Thinking Framework for Applying Binary Search in Practice](https://labuladong.online/algo/frequency-interview/binary-search-in-action/)
 - [Optimal Substructure and the dp Array Traversal Direction](https://labuladong.online/algo/dynamic-programming/faq-summary/)
 - [Classic Dynamic Programming: Burst Balloons](https://labuladong.online/algo/dynamic-programming/burst-balloons/)

</details><hr>





**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)