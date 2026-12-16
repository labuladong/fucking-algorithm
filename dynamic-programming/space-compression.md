# Space Compression for Dynamic Programming



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/)

> [!NOTE]
> Space compression isn't difficult. It's mainly used to optimize the space complexity of certain dynamic programming problems. But typical written tests don't have strict space requirements, and you can pass even without this optimization, so I personally think space compression isn't a must-have technique. Interested readers can study it carefully.

Our WeChat account has published a dozen or so dynamic programming articles. The dynamic programming technique brings a very considerable improvement to an algorithm's efficiency, and can generally optimize algorithms with exponential and factorial time complexity to O(N^2). It's the dual-vector foil of the algorithm world, flattening all kinds of monsters into two dimensions.

However, the process of solving with dynamic programming can itself be optimized in stages. If you look carefully at the state transition equations of certain dynamic programming problems, you can further reduce the space complexity of their solutions from O(N^2) to O(N).







> [!NOTE]
> I previously misused the term "state compression" in this article. Some readers pointed out that "state compression" means using binary operations to represent multiple states with a single integer, thereby reducing the dimensions of the `dp` array. The optimization described in this article instead reduces the dimensions of the `dp` array by observing the dependencies in the state transition equation, which is indeed different from "state compression". So to be rigorous, I changed every "state compression" in the original article to "space compression" to avoid misusing the term.

The dynamic programming problems that can use the space compression technique are all two-dimensional `dp` problems. **Look at the state transition equation: if computing the state `dp[i][j]` only needs states adjacent to `dp[i][j]`, then you can use the space compression technique** to turn the two-dimensional `dp` array into a one-dimensional one, reducing the space complexity from O(N^2) to O(N).

What are "states adjacent to `dp[i][j]`"? For example, in the earlier article [Longest Palindromic Subsequence](https://labuladong.online/algo/dynamic-programming/subsequence-problem/), the final code is:

```java
int longestPalindromeSubseq(String s) {
    int n = s.length();
    // initialize the whole dp array to 0
    int[][] dp = new int[n][n];
    // base case
    for (int i = 0; i < n; i++) {
        dp[i][i] = 1;
    }
    // traverse in reverse to ensure correct state transitions
    for (int i = n - 1; i >= 0; i--) {
        for (int j = i + 1; j < n; j++) {
            // state transition equation
            if (s.charAt(i) == s.charAt(j)) {
                dp[i][j] = dp[i + 1][j - 1] + 2;
            } else {
                dp[i][j] = Math.max(dp[i + 1][j], dp[i][j - 1]);
            }
        }
    }
    // length of the longest palindromic substring of the whole s
    return dp[0][n - 1];
}
```

> [!TIP]
> This article doesn't discuss how to derive the state transition equation, only the technique of space compression for two-dimensional DP problems. The technique is general, so if you haven't read the earlier article and don't understand the logic of this code, that's fine. It won't stop you from learning space compression at all.

See, our update of `dp[i][j]` depends only on the three states `dp[i+1][j-1], dp[i][j-1], dp[i+1][j]`:

![](https://labuladong.online/algo/images/space-optimal/1.jpeg)

This is what adjacent to `dp[i][j]` means. Since computing `dp[i][j]` only needs these three adjacent states, we don't really need such a big two-dimensional dp table, right? **The core idea of space compression is to "project" the two-dimensional array onto a one-dimensional array**:

![](https://labuladong.online/algo/images/space-optimal/2.jpeg)

The word "projection" should be fairly vivid. Put plainly, we want the one-dimensional array to play the role of the original two-dimensional array.

The idea is intuitive, but there is an obvious problem. In the figure, the two states `dp[i][j-1]` and `dp[i+1][j-1]` are in the same column, and the one-dimensional array can only hold one of them. When they are projected to one dimension, one will inevitably be overwritten by the other. How can I still compute `dp[i][j]` then?

This is the hard part of space compression. Let's analyze and solve it, still using the "Longest Palindromic Subsequence" problem as the example. The main logic of its state transition equation is this code:





```java
for (int i = n - 2; i >= 0; i--) {
    for (int j = i + 1; j < n; j++) {
        // state transition equation
        if (s.charAt(i) == s.charAt(j)) {
            dp[i][j] = dp[i + 1][j - 1] + 2;
        } else {
            dp[i][j] = Math.max(dp[i + 1][j], dp[i][j - 1]);
        }
    }
}
```



Recall the figure above. "Projection" really means turning multiple rows into one row. So to compress the two-dimensional `dp` array into one dimension, we generally drop the first dimension, i.e., `i`, leaving only the dimension `j`. **The compressed one-dimensional `dp` array is the row `dp[i][..]` of the previous two-dimensional `dp` array**.

Let's modify the code above first by mindlessly dropping the dimension `i`, turning the `dp` array into one dimension:





```java
for (int i = n - 2; i >= 0; i--) {
    for (int j = i + 1; j < n; j++) {
        // what are the numbers in the one-dimensional dp array here?
        if (s.charAt(i) == s.charAt(j)) {
            dp[j] = dp[j - 1] + 2;
        } else {
            dp[j] = Math.max(dp[j], dp[j - 1]);
        }
    }
}
```



The one-dimensional `dp` array in the code above can only represent one row `dp[i][..]` of the two-dimensional `dp` array. But we want to get the necessary values `dp[i+1][j-1], dp[i][j-1], dp[i+1][j]` for the state transition.

So we need to think about two questions first:

1. Before assigning a new value to `dp[j]`, which position in the two-dimensional `dp` array does `dp[j]` correspond to?

2. Which position in the two-dimensional `dp` array does `dp[j-1]` correspond to?

**For question 1, before assigning a new value to `dp[j]`, the value of `dp[j]` is the one computed in the previous iteration of the outer for loop, which corresponds to the position `dp[i+1][j]` in the two-dimensional `dp` array**.

**For question 2, the value of `dp[j-1]` is the one computed in the previous iteration of the inner for loop, which corresponds to the position `dp[i][j-1]` in the two-dimensional `dp` array**.

So the problem is more than half solved. All that's left is the state `dp[i+1][j-1]` in the two-dimensional `dp` array, which we can't get directly from the one-dimensional `dp` array:





```java
for (int i = n - 2; i >= 0; i--) {
    for (int j = i + 1; j < n; j++) {
        if (s.charAt(i) == s.charAt(j)) {
            // dp[i][j] = dp[i+1][j-1] + 2;
            dp[j] = ?? + 2;
        } else {
            // dp[i][j] = max(dp[i+1][j], dp[i][j-1]);
            dp[j] = Math.max(dp[j], dp[j - 1]);
        }
    }
}
```



Because the for loops traverse `i` and `j` from left to right and from bottom to top, we can see that when updating the one-dimensional `dp` array, `dp[i+1][j-1]` gets overwritten by `dp[i][j-1]`. The figure marks the order in which these four positions are visited:

![](https://labuladong.online/algo/images/space-optimal/3.jpeg)

**So if we want `dp[i+1][j-1]`, we must save it in a temporary variable `temp` before it gets overwritten, and keep the value of this variable until `dp[i][j]` is computed**. To achieve this, following the figure above, we can write the code like this:





```java
for (int i = n - 2; i >= 0; i--) {
    // variable that stores dp[i+1][j-1]
    int pre = 0;
    for (int j = i + 1; j < n; j++) {
        int temp = dp[j];
        if (s.charAt(i) == s.charAt(j)) {
            // dp[i][j] = dp[i+1][j-1] + 2;
            dp[j] = pre + 2;
        } else {
            dp[j] = Math.max(dp[j], dp[j - 1]);
        }
        // in the next iteration, pre is dp[i+1][j-1]
        pre = temp;
    }
}
```



Don't underestimate this code. It is the most ingenious part of the one-dimensional `dp`: easy once you know it, hard if you don't. For clarity, let me break down the logic with concrete values:

Suppose `i = 5, j = 7` and `s[5] == s[7]`. Then we enter the following logic, right?





```java
for (int i = 5; i--) {
    for (int j = 7; j++) {
        if (s[5] == s[7]) {
            // dp[5][7] = dp[i+1][j-1] + 2;
            dp[7] = pre + 2;
        }
    }
}
```



Let me ask you: what is this `pre` variable? It is the `temp` value of the previous iteration of the inner for loop.

Then let me ask again: what is the `temp` value of the previous iteration of the **inner** for loop? It is `dp[j-1]`, that is, `dp[6]`. But note that this is the `dp[6]` from the **previous iteration** of the **outer** for loop, not the current `dp[6]`.

You need to map this to the indices of the two-dimensional array to understand it. Your current `dp[6]` is `dp[i][6] = dp[5][6]` in the two-dimensional `dp` array, while this `temp` is `dp[i+1][6] = dp[6][6]` in the two-dimensional `dp` array.

In other words, the `pre` variable is `dp[i+1][j-1] = dp[6][6]`, which is exactly the result we want.

We have now successfully performed a dimensionality reduction strike on the state transition equation, and the toughest bone has been chewed through. But notice that we still have the base case to handle:

```java
// initialize the whole dp array to 0
int[][] dp = new int[n][n];
// base case
for (int i = 0; i < n; i++) {
    dp[i][i] = 1;
}
```

How do we flatten the base case to one dimension too? Simple. Remember that space compression is projection. Let's project the base case to one dimension:

![](https://labuladong.online/algo/images/space-optimal/4.jpeg)

All of the base cases in the two-dimensional `dp` array fall into the one-dimensional `dp` array, with no conflicts or overwriting, so we can write the code directly like this:

```java
// base case: initialize the whole one-dimensional dp array to 1
int[] dp = new int[n];
Arrays.fill(dp, 1);
```

At this point, we've reduced the dimensions of both the base case and the state transition equation, and have in fact already written the complete code:

```java
class Solution {
    public int longestPalindromeSubseq(String s) {
        int n = s.length();
        // base case: initialize the whole one-dimensional dp array to 1
        int[] dp = new int[n];
        Arrays.fill(dp, 1);

        for (int i = n - 2; i >= 0; i--) {
            int pre = 0;
            for (int j = i + 1; j < n; j++) {
                int temp = dp[j];
                // state transition equation
                if (s.charAt(i) == s.charAt(j))
                    dp[j] = pre + 2;
                else
                    dp[j] = Math.max(dp[j], dp[j - 1]);
                pre = temp;
            }
        }
        return dp[n - 1];
    }
}
```

That's the end of this article. But however awesome the space compression technique is, it is still built on the regular dynamic programming approach.

As you've seen, after using space compression to perform a dimensionality reduction strike on the two-dimensional `dp` array, the readability of the solution code becomes very poor. Anyone who looks at this kind of solution directly would be completely baffled. Optimizing an algorithm is just such a process: first write a very readable brute-force recursive algorithm, then try dynamic programming to optimize the overlapping subproblems, and finally try space compression to optimize the space complexity.

That is to say, you should at least be able to skillfully use the pattern in our earlier article [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/) to find the state transition equation and write a correct dynamic programming solution. Only then can you observe the state transitions and analyze whether the space compression technique can be used to optimize.

I hope readers can proceed steadily, one layer at a time. As for this kind of extreme optimization, it's fine not to do it. After all, with the patterns in your heart, you can go anywhere in the world without fear!







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [One Method to Solve All LeetCode Stock Trading Problems](https://labuladong.online/algo/dynamic-programming/stock-problem-summary/)
 - [Dynamic Programming: Minimum Path Sum](https://labuladong.online/algo/dynamic-programming/minimum-path-sum/)
 - [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/)
 - [Dynamic Programming Design: Maximum Subarray](https://labuladong.online/algo/dynamic-programming/maximum-subarray/)
 - [The Framework Thinking for Learning Data Structures and Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/)
 - [Classic Dynamic Programming: Subset Knapsack Problem](https://labuladong.online/algo/dynamic-programming/knapsack2/)
 - [Classic Dynamic Programming: Unbounded Knapsack Problem](https://labuladong.online/algo/dynamic-programming/knapsack3/)
 - [Classic Dynamic Programming: Longest Common Subsequence](https://labuladong.online/algo/dynamic-programming/longest-common-subsequence/)
 - [Classic Dynamic Programming: Egg Drop](https://labuladong.online/algo/dynamic-programming/egg-drop/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [63. Unique Paths II](https://leetcode.com/problems/unique-paths-ii/?show=1) | [63. Unique Paths II](https://leetcode.cn/problems/unique-paths-ii/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)