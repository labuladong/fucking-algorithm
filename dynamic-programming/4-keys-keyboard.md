# Dynamic Programming: 4 Keys Keyboard

<p align='center'>
<a href="https://github.com/labuladong/fucking-algorithm" target="view_window"><img alt="GitHub" src="https://img.shields.io/github/stars/labuladong/fucking-algorithm?label=Stars&style=flat-square&logo=GitHub"></a>
<a href="https://labuladong.online/algo/" target="_blank"><img class="my_header_icon" src="https://img.shields.io/static/v1?label=Courses&message=View&color=pink&style=flat"></a>
<a href="https://www.zhihu.com/people/labuladong"><img src="https://img.shields.io/badge/Zhihu-@labuladong-000000.svg?style=flat-square&logo=Zhihu"></a>
<a href="https://space.bilibili.com/14089380"><img src="https://img.shields.io/badge/Bilibili-@labuladong-000000.svg?style=flat-square&logo=Bilibili"></a>
</p>

![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: The price of the [website membership](https://labuladong.online/algo/intro/site-vip/) will increase soon; existing users can now renew~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [651. 4 Keys Keyboard](https://leetcode.com/problems/4-keys-keyboard/)🔒 | [651. 4 Keys Keyboard](https://leetcode.cn/problems/4-keys-keyboard/)🔒 | 🟠

**-----------**

LeetCode 651 "4 Keys Keyboard" is very interesting, and it clearly shows that different definitions of the `dp` array require completely different logic, resulting in completely different solutions.

First, let's look at the problem:

Suppose you have a special keyboard with only four keys:

1. The `A` key: prints an `A` on the screen.

2. The `Ctrl-A` key: selects the whole screen.

3. The `Ctrl-C` key: copies the selected area to the buffer.

4. The `Ctrl-V` key: inputs the content of the buffer onto the screen where the cursor is.

Isn't this exactly the same as the select all, copy and paste we use every day? It's just that the problem treats a `Ctrl` key combination as a single key. Now you can only perform `N` operations. Compute the maximum number of `A`s that can be displayed on the screen.

The function signature is as follows:

<!-- muliti_language -->
```java
int maxA(int N);
```

For example, given `N = 3`, the algorithm returns 3, because pressing the `A` key 3 times in a row is the optimal plan.

If the input is `N = 7`, the algorithm returns 9. The optimal sequence of operations is:

`A`, `A`, `A`, `Ctrl-A`, `Ctrl-C`, `Ctrl-V`, `Ctrl-V`

which gives 9 `A`s.

How do we get the most `A`s after `N` key presses? Enumerate, of course. For each key press, we can enumerate four possibilities, so this is clearly a dynamic programming problem.

### First Approach

This approach is easy to understand but not very efficient. Let's go straight through the routine: **for a dynamic programming problem, first figure out what the "states" are and what the "choices" are**.

For this problem, the "choices" for each key press are obvious: there are 4, namely the four keys mentioned in the problem: `A`, `C-A`, `C-C` and `C-V` (`Ctrl` is abbreviated as `C`).

Next, think about what "states" this problem has. **Or in other words, what information do we need to know in order to break the original problem down into smaller subproblems**?

How about defining three states like this: the first state is the number of key presses remaining, denoted by `n`; the second is the number of characters A currently on the screen, denoted by `a_num`; the third is the number of characters A in the clipboard, denoted by `copy`.

With the "states" defined this way, we know the base case: when the remaining count `n` is 0, `a_num` is the answer we want.

Combined with the 4 "choices" just mentioned, we can express these choices through state transitions:

```python
dp(n - 1, a_num + 1, copy),    # A
Explanation: press the A key, adding one character to the screen
and consuming 1 operation

dp(n - 1, a_num + copy, copy), # C-V
Explanation: press C-V to paste, adding the characters in the clipboard to the screen
and consuming 1 operation

dp(n - 2, a_num, a_num)        # C-A C-C
Explanation: select all and copy are always used together,
the number of A in the clipboard becomes the number of A on the screen
and 2 operations are consumed
```

We can see that the problem size `n` keeps decreasing and will definitely reach the base case `n = 0`, so this approach is correct:

<!-- muliti_language -->
```python
def maxA(N: int) -> int:

    # for the state (n, a_num, copy),
    # the screen can end up with at most dp(n, a_num, copy) A's
    def dp(n, a_num, copy):
        # base case
        if n <= 0: return a_num;
        # try all the choices and pick the largest result
        return max(
                dp(n - 1, a_num + 1, copy),    # A
                dp(n - 1, a_num + copy, copy), # C-V
                dp(n - 2, a_num, a_num)        # C-A C-C
            )

    # we can press keys N times, with no A on the screen or in the clipboard yet
    return dp(N, 0, 0)
```

This solution should be easy to understand, because its semantics are clear. Let's continue the routine and use a memo to eliminate the overlapping subproblems:

<!-- muliti_language -->
```python
def maxA(N: int) -> int:
    # memo
    memo = dict()
    def dp(n, a_num, copy):
        if n <= 0: return a_num;
        # avoid computing overlapping subproblems
        if (n, a_num, copy) in memo:
            return memo[(n, a_num, copy)]

        memo[(n, a_num, copy)] = max(
                # the choices are still the same
            )
        return memo[(n, a_num, copy)]

    return dp(N, 0, 0)
```

After optimizing the code like this, there are no more repeated subproblems, but there are still a lot of them, and the submission will time out on LeetCode.

If we try to analyze the time complexity of this algorithm, we find that it's not easy. We can write this dp function as a dp array:

```python
dp[n][a_num][copy]
# the total number of states (time and space complexity) is the volume of this three-dimensional array
```

We know that the variable `n` is at most `N`, but it's hard to calculate the maximum of `a_num` and `copy`. The complexity is at least O(N^3), I guess. So this algorithm isn't good: its complexity is too high, and it can't be optimized any further.

This shows that defining the "states" this way isn't great. Let's switch to another way of defining dp.

### Second Approach

This approach is a bit more complicated but efficient. Continuing the routine, the "choices" are still those 4, but this time we define only one "state", the number of remaining key presses `n`.

This algorithm is based on the following fact: **the optimal key sequence must be one of only two cases**:

Either keep pressing `A`: A,A,...A (when N is relatively small).

Or it has this form: A,A,...C-A,C-C,C-V,C-V,...C-V (when N is relatively large).

When there are few characters (N is relatively small), the cost of the `C-A C-C C-V` combo is relatively high and may not beat pressing `A` one by one. When N is relatively large, the gain from `C-V` later on is certainly huge. In this case, the whole operation sequence looks roughly like this: **press `A` several times at the start, then the `C-A C-C` combo followed by several `C-V`, then `C-A C-C` again followed by several `C-V`, and so on in a loop**.

In other words, the last key press is either `A` or `C-V`. With this clear, we can design the algorithm around these two cases:

```java
int[] dp = new int[N + 1];
// definition: dp[i] is the maximum number of A that can be displayed after i operations
for (int i = 0; i <= N; i++) 
    dp[i] = max(
            press the A key this time,
            press C-V this time
        )
```

For the "press the `A` key" case, we're just adding one A to the screen of state `i - 1`, so the result is easy to get:

```java
// pressing the A key just gives one more A than last time
dp[i] = dp[i - 1] + 1;
```
But if we're going to press `C-V`, we also have to consider where `C-A C-C` was pressed earlier.

**As just mentioned, the optimal operation sequence must be `C-A C-C` followed by several `C-V`, so we use a variable `j` as the starting point of the several `C-V`**. Then the 2 operations before `j` should be `C-A C-C`:

<!-- muliti_language -->
```java
public int maxA(int N) {
    int[] dp = new int[N + 1];
    dp[0] = 0;
    for (int i = 1; i <= N; i++) {
        // press the A key
        dp[i] = dp[i - 1] + 1;
        for (int j = 2; j < i; j++) {
            // select all & copy dp[j-2], then paste i - j times in a row
            // dp[j - 2] * (i - j + 1) A's on the screen in total
            dp[i] = Math.max(dp[i], dp[j - 2] * (i - j + 1));
        }
    }
    // what is the maximum number of A after N key presses?
    return dp[N];
}
```

Here, subtracting 2 from the variable `j` leaves operations for `C-A C-C`. A picture makes it clear:

![](https://labuladong.online/algo/images/4keyboard/1.jpg)

With that, the algorithm is complete. The time complexity is O(N^2) and the space complexity is O(N), so this solution should be fairly efficient.

### Summary

The hard part of dynamic programming is finding the state transition. Different definitions can produce different state transition logic, and although they all give the correct result in the end, their efficiency may differ enormously.

Looking back at the first solution, the overlapping subproblems have been eliminated, but the efficiency is still low. Where exactly is it low? Let's abstract the recursive framework:

```python
def dp(n, a_num, copy):
    dp(n - 1, a_num + 1, copy),    # A
    dp(n - 1, a_num + copy, copy), # C-V
    dp(n - 2, a_num, a_num)        # C-A C-C
```

Looking at this enumeration logic, operation sequences like `C-A C-C, C-A C-C...` or `C-V,C-V,...` are possible. Such sequences don't give optimal results, but we did nothing to avoid them, which added a lot of unnecessary subproblem computation.

Looking back at the second solution, with a little thought we can see that the optimal sequence should have this form: `A,A..C-A,C-C,C-V,C-V..C-A,C-C,C-V..`.

Based on this fact, we redefined the state and looked for a new state transition, logically reducing the number of useless subproblems and thereby improving the efficiency of the algorithm.



<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [One Method to Solve All LeetCode House Robber Problems](https://labuladong.online/algo/dynamic-programming/house-robber/)
 - [Optimal Substructure and the dp Array Traversal Direction](https://labuladong.online/algo/dynamic-programming/faq-summary/)

</details><hr>





**＿＿＿＿＿＿＿＿＿＿＿＿＿**

***labuladong's Algorithm Notes* has been published. Follow the WeChat account for details, and reply "toolkit" (全家桶) there to download the companion PDF and the problem-solving toolkit**:

![](https://labuladong.online/algo/images/souyisou2.png)

====== Code in other languages ======

### javascript

[651. 4 Keys Keyboard](https://leetcode-cn.com/problems/4-keys-keyboard)

**1. First Approach**

```js
let maxA = function (N) {
    // memo
    let memo = {}

    let dp = function (n, a_num, copy) {
        if (n <= 0) {
            return a_num;
        }

        let key = n + ',' + a_num + ',' + copy
        // avoid computing overlapping subproblems
        if (memo[key] !== undefined) {
            return memo[key]
        }

        memo[key] = Math.max(
            dp(n - 1, a_num + 1, copy),    // A
            dp(n - 1, a_num + copy, copy), // C-V
            dp(n - 2, a_num, a_num)        // C-A C-C
        )

        return memo[key]
    }

    return dp(N, 0, 0)
}
```

**2. Second Approach**

```js
var maxA = function (N) {
    let dp = new Array(N + 1);
    dp[0] = 0;
    for (let i = 1; i <= N; i++) {
        // press the A key
        dp[i] = dp[i - 1] + 1;
        for (let j = 2; j < i; j++) {
            // select all & copy dp[j-2], then paste i - j times in a row
            // dp[j - 2] * (i - j + 1) A's on the screen in total
            dp[i] = Math.max(dp[i], dp[j - 2] * (i - (j - 2) - 1));
        }
    }
    // what is the maximum number of A after N key presses?
    return dp[N];
}
```

