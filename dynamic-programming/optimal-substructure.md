# Optimal Substructure and the dp Array Traversal Direction



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/)

> tip: this article has a video version: [Dynamic Programming Explained, Advanced](https://www.bilibili.com/video/BV1uv411W73P/). I suggest following my Bilibili account, where I use videos to walk you through the algorithm techniques that are a bit harder.



This article is a revised version of the old article [Dynamic Programming Q&A](https://mp.weixin.qq.com/s/qvlfyKBiXVX7CCwWFR-XKg). Based on my continued learning and summarizing, as well as readers' comments and feedback, I have expanded it with more content, aiming to make it a comprehensive Q&A article that follows [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/). Below is the main text.

This article will make the following questions clear to you:

1. What exactly is "optimal substructure", and how is it related to dynamic programming?

2. How do you determine whether a problem is a dynamic programming problem, that is, how do you see whether there are overlapping subproblems?

3. Why do you often see the size of the `dp` array set to `n + 1` instead of `n`?

4. Why are there so many different ways to traverse the `dp` array in dynamic programming: some forward, some backward, some diagonally?







## 1. Optimal Substructure Explained

"Optimal substructure" is a specific property of certain problems and is not exclusive to dynamic programming. In other words, many problems actually have optimal substructure, but most of them don't have overlapping subproblems, so we don't classify them as dynamic programming problems.

Let me start with an example that is easy to understand. Suppose your school has 10 classes, and you have already calculated the highest exam score of each class. Now I ask you to calculate the highest score in the whole school. Can you do it? Of course, and you don't need to go through the scores of all the students in the school again to compare them. You just take the largest of these 10 highest scores, and that is the highest score in the school.

The problem I gave you **has optimal substructure**: the optimal result of a larger problem can be derived from the optimal results of its subproblems. Calculating the best score of **each class** is the subproblem. Once you know the answers to all the subproblems, you can use them to derive the answer to the larger problem, the best score among the students of the **whole school**.

See, even such a simple problem has the optimal substructure property. But since there are obviously no overlapping subproblems, we certainly don't need dynamic programming for simply finding the maximum.

Another example: suppose your school has 10 classes, and you know the maximum score difference of each class (the difference between the highest and lowest scores). Now I ask you to calculate the maximum score difference among all the students in the school. Can you do it? You can find some way to calculate it, but you definitely can't derive it from the known maximum score differences of these 10 classes. Because the maximum score differences of these 10 classes don't necessarily include the maximum score difference of the whole school. For example, the maximum score difference of the school may be the difference between the highest score in Class 3 and the lowest score in Class 6.

This time, the problem I gave you **does not have optimal substructure**, because you can't derive the optimal value of the whole school from the optimal value of each class, so you can't derive the optimal value of a larger problem from the optimal values of its subproblems. As the earlier article [Dynamic Programming Explained](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/) said, for optimal substructure to hold, the subproblems must be independent of each other. The maximum score difference of the school may occur between two classes, so the subproblems are obviously not independent, and so this problem itself does not have optimal substructure.

**So what do you do when optimal substructure fails like this? The strategy is: transform the problem**. For the maximum score difference problem, since we can't use the known score difference of each class, I can only write a piece of brute-force code like this:





```java
int result = 0;
for (Student a : school) {
    for (Student b : school) {
        if (a is b) continue;
        result = max(result, |a.score - b.score|);
    }
}
return result;
```



Transforming the problem means converting it into an equivalent one. Isn't the maximum score difference equivalent to the difference between the highest score and the lowest score? Isn't that just asking for the highest and lowest scores? Isn't that the first problem we discussed? And doesn't that have optimal substructure? So now change your approach: use optimal substructure to solve the max/min problem, then go back and solve the maximum score difference problem. Isn't that much more efficient?

Of course, the example above is too simple. But please think back: when we do dynamic programming problems, aren't we always finding various max/min values? In essence, this is no different from our examples, except that we also need to deal with overlapping subproblems.

The earlier article [Egg Drop Problem](https://labuladong.online/algo/dynamic-programming/egg-drop/) shows how to transform a problem. Different optimal substructures may lead to different solutions and efficiency.

Here is another common but very simple example: finding the maximum value of a binary tree. Not hard, right? (For simplicity, assume all the values in the nodes are non-negative):

```java
int maxVal(TreeNode root) {
    if (root == null)
        return -1;
    int left = maxVal(root.left);
    int right = maxVal(root.right);
    return max(root.val, left, right);
}
```

See, this problem also has optimal substructure. The maximum value of the tree rooted at `root` can be derived from the maximum values of the subtrees on both sides (the subproblems). With the school and class example from before, this is easy to understand.

Of course, this isn't a dynamic programming problem either. The point is that optimal substructure is not a property unique to dynamic programming. Most problems that ask for a max/min value have this property. **But conversely, as a necessary condition of dynamic programming problems, the optimal substructure property always means you are asked to find a max/min value**. When you run into one of those nasty max/min problems in the future, just think in the direction of dynamic programming. That is the pattern.

Isn't dynamic programming just deriving forward from the simplest base case? You can imagine it as a chain reaction, where something small leads to something big. But only problems with optimal substructure have the property that lets this chain reaction happen.

The process of finding the optimal substructure is really the process of proving the correctness of the state transition equation. If the equation has optimal substructure, you can write the brute-force solution. Once you have the brute-force solution, you can see whether there are overlapping subproblems. If there are, optimize; if not, you're OK. This is also a pattern, and readers who practice problems often should be able to relate.

I won't give examples of genuine dynamic programming here. You can look through past articles to see how state transitions follow optimal substructure. That's it for this topic. Now let's look at other confusing behaviors of dynamic programming.







## 2. How to Spot Overlapping Subproblems at a Glance

Readers often say:

After reading the earlier article [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/), I know how to optimize a dynamic programming problem step by step;

After reading the earlier article [Dynamic Programming Design: Mathematical Induction](https://labuladong.online/algo/dynamic-programming/longest-increasing-subsequence/), I know how to use mathematical induction to write the brute-force solution (the state transition equation).

**But even if I write out the brute-force solution, I find it hard to tell whether it has overlapping subproblems**, so I can't be sure whether I can use a memo or other methods to optimize the efficiency of the algorithm.

I have actually written about this question several times in the dynamic programming series. Let me summarize it here once and for all.

**First, the simplest and crudest way is to draw a picture. Draw the recursion tree and see whether there are duplicate nodes**.

Take the simplest example, the recursion tree of the Fibonacci sequence in [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/):

![](https://labuladong.online/algo/images/dynamic-programming/1.jpg)

This recursion tree obviously has duplicate nodes, so we can use a memo to avoid redundant computation.

But the Fibonacci problem is, after all, too simple. Actual dynamic programming problems are more complex, such as two-dimensional or even three-dimensional dynamic programming. You can draw a recursion tree for them too, of course, but it inevitably gets a bit complicated.

For example, in the [Minimum Path Sum Problem](https://labuladong.online/algo/dynamic-programming/minimum-path-sum/), we wrote this brute-force solution:

```java
int dp(int[][] grid, int i, int j) {
    if (i == 0 && j == 0) {
        return grid[0][0];
    }
    if (i < 0 || j < 0) {
        return Integer.MAX_VALUE;
    }

    return Math.min(
            dp(grid, i - 1, j), 
            dp(grid, i, j - 1)
        ) + grid[i][j];
}
```

You don't need to have read the earlier article. Just by looking at this function's code, you can see that the parameters `i, j` keep changing during the recursion, so the "state" is the value of `(i, j)`. Can you tell whether this solution has overlapping subproblems?

Suppose the input is `i = 8, j = 7`. The recursion tree of the two-dimensional state is shown below, and overlapping subproblems clearly appear:

![](https://labuladong.online/algo/images/optimal/2.jpeg)

**But if you think about it a little, you will realize there is no need to draw a picture at all. You can tell directly from the recursion framework whether there are overlapping subproblems**.

The specific operation is to simply delete the code details and abstract out the recursion framework of the solution:





```java
int dp(int[][] grid, int i, int j) {
    dp(grid, i - 1, j), // #1
    dp(grid, i, j - 1)  // #2
}
```



You can see that the values of `i, j` keep decreasing. So let me ask you a question: if I want to go from state `(i, j)` to `(i-1, j-1)`, how many paths are there?

Obviously there are two paths: `(i, j) -> #1 -> #2` or `(i, j) -> #2 -> #1`. More than one path means that `(i-1, j-1)` will be computed multiple times, so there must be overlapping subproblems.

Here is a slightly more complex example, the brute-force code of the earlier article [Regular Expression Problem](https://labuladong.online/algo/dynamic-programming/regular-expression-matching/):

```java
boolean dp(String s, int i, String p, int j) {
    int m = s.length(), n = p.length();
    // base case
    if (j == n) {
        return i == m;
    }
    if (i == m) {
        if ((n - j) % 2 == 1) {
            return false;
        }
        for (; j + 1 < n; j += 2) {
            if (p.charAt(j + 1) != '*') {
                return false;
            }
        }
        return true;
    }

    boolean res = false;

    if (s.charAt(i) == p.charAt(j) || p.charAt(j) == '.') {
        if (j < n - 1 && p.charAt(j + 1) == '*') {
            res = dp(s, i, p, j + 2) || dp(s, i + 1, p, j);
        } else {
            res = dp(s, i + 1, p, j + 1);
        }
    } else {
        if (j < n - 1 && p.charAt(j + 1) == '*') {
            res = dp(s, i, p, j + 2);
        } else {
            res = false;
        }
    }
    
    return res;
}
```

The code is a bit complex, right? Drawing a picture would be some trouble. But we don't draw a picture. We just ignore all the detail code and conditional branches and only abstract out the recursion framework:

```java
boolean dp(String s, int i, String p, int j) {
    dp(s, i, p, j + 2);     // #1
    dp(s, i + 1, p, j);     // #2
    dp(s, i + 1, p, j + 1); // #3
}
```

As with the previous problem, the "state" of this solution is also the value of `(i, j)`. So let me ask again: if I want to go from state `(i, j)` to `(i+2, j+2)`, how many paths are there?

Obviously, there are at least two paths: `(i, j) -> #1 -> #2 -> #2` and `(i, j) -> #3 -> #3`. This shows that this solution has a huge number of overlapping subproblems.

So without drawing a picture, we know this solution also has overlapping subproblems and needs to be optimized with a memo.

## 3. Setting the Size of the dp Array

For example, in the earlier article [Edit Distance Problem](https://labuladong.online/algo/dynamic-programming/edit-distance/), I first talked about the top-down recursive solution, which implements a `dp` function like this:

```java
class Solution {
    public int minDistance(String s1, String s2) {
        int m = s1.length(), n = s2.length();
        // by the definition of the dp function, calculate the minimum edit distance between s1 and s2
        return dp(s1, m - 1, s2, n - 1);
    }

    // definition: the minimum edit distance between s1[0..i] and s2[0..j] is dp(s1, i, s2, j)
    int dp(String s1, int i, String s2, int j) {
        // handle the base case
        if (i == -1) {
            return j + 1;
        }
        if (j == -1) {
            return i + 1;
        }

        // perform the state transition
        if (s1.charAt(i) == s2.charAt(j)) {
            return dp(s1, i - 1, s2, j - 1);
        } else {
            return min(
                dp(s1, i, s2, j - 1) + 1,
                dp(s1, i - 1, s2, j) + 1,
                dp(s1, i - 1, s2, j - 1) + 1
            );
        }
    }

    int min(int a, int b, int c) {
        return Math.min(a, Math.min(b, c));
    }
}
```

Then it was transformed into a bottom-up iterative solution:

```java
class Solution {
    public int minDistance(String s1, String s2) {
        int m = s1.length(), n = s2.length();
        // definition: the minimum edit distance between s1[0..i] and s2[0..j] is dp[i+1][j+1]
        int[][] dp = new int[m + 1][n + 1];
        // initialize the base case 
        for (int i = 1; i <= m; i++)
            dp[i][0] = i;
        for (int j = 1; j <= n; j++)
            dp[0][j] = j;
        
        // solve bottom-up
        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                // perform the state transition
                if (s1.charAt(i-1) == s2.charAt(j-1)) {
                    dp[i][j] = dp[i - 1][j - 1];
                } else {
                    dp[i][j] = min(
                        dp[i - 1][j] + 1,
                        dp[i][j - 1] + 1,
                        dp[i - 1][j - 1] + 1
                    );
                }
            }
        }
        // by the definition of the dp array, this stores the minimum edit distance between s1 and s2
        return dp[m][n];
    }
}
```

The ideas of these two solutions are exactly the same, but some readers asked: why is the `dp` array in the iterative solution initialized with size `int[m+1][n+1]`? Why is the minimum edit distance between `s1[0..i]` and `s2[0..j]` stored in `dp[i+1][j+1]`, with an index offset of one?

Can we imitate the definition of the `dp` function, initialize the `dp` array as `int[m][n]`, and then store the minimum edit distance between `s1[0..i]` and `s2[0..j]` in `dp[i][j]`?

**In theory, you can define it however you like, as long as you handle the base case properly according to the definition**.

Look at the definition of the `dp` function: `dp(s1, i, s2, j)` calculates the edit distance between `s1[0..i]` and `s2[0..j]`. So when `i, j` equal -1, they represent the base case of an empty string, and the function handles these two special cases at the beginning.

Now look at the `dp` array. Of course you can also define `dp[i][j]` to store the edit distance between `s1[0..i]` and `s2[0..j]`, but the problem is, what about the base case? How can an index be -1?

So we initialize the `dp` array as `int[m+1][n+1]`, shift all the indices by one, and reserve index 0 as the base case that represents an empty string. Then we define `dp[i+1][j+1]` to store the edit distance between `s1[0..i]` and `s2[0..j]`.

## 4. Traversal Direction of the dp Array

I believe that when you do dynamic programming problems, the traversal order of the `dp` array must give you some headaches. Let's take a two-dimensional `dp` array as an example. Sometimes we traverse forward:





```java
int[][] dp = new int[m][n];
for (int i = 0; i < m; i++)
    for (int j = 0; j < n; j++)
        // calculate dp[i][j]
```



Sometimes we traverse backward:





```java
for (int i = m - 1; i >= 0; i--)
    for (int j = n - 1; j >= 0; j--)
        // calculate dp[i][j]
```



Sometimes we may traverse diagonally:





```java
// traverse the array diagonally
for (int l = 2; l <= n; l++) {
    for (int i = 0; i <= n - l; i++) {
        int j = l + i - 1;
        // calculate dp[i][j]
    }
}
```



What is even more confusing is that sometimes both forward and backward traversal give the correct answer. For example, in some places in [Solve All Stock Problems](https://labuladong.online/algo/dynamic-programming/stock-problem-summary/), either direction works.

If you look carefully, you can find the reason. You just need to hold on to two points:

**1. During the traversal, the states you need must already have been computed**.

**2. After the traversal ends, the position that stores the result must already have been computed**.

Let me explain in detail what the two principles above mean.

Take the classic [Edit Distance](https://labuladong.online/algo/dynamic-programming/edit-distance/) problem. From the definition of the `dp` array, we determined that the base cases are `dp[..][0]` and `dp[0][..]`, and the final answer is `dp[m][n]`. We also know from the state transition equation that `dp[i][j]` needs to transition from `dp[i-1][j]`, `dp[i][j-1]`, `dp[i-1][j-1]`, as shown below:

![](https://labuladong.online/algo/images/optimal/1.jpg)

So, referring to the two principles just mentioned, how should you traverse the `dp` array? Definitely forward:





```java
for (int i = 1; i < m; i++)
    for (int j = 1; j < n; j++)
        // from dp[i-1][j], dp[i][j - 1], dp[i-1][j-1]
        // calculate dp[i][j]
```



Because this way, at every step of the iteration, the positions on the left, above, and upper left are all either base cases or already computed, and the traversal finally ends at the answer we want, `dp[m][n]`.

Another example is the palindromic subsequence problem, see the earlier article [Subsequence Problem Template](https://labuladong.online/algo/dynamic-programming/subsequence-problem/) for details. From the definition of the `dp` array, we determined that the base case is on the diagonal in the middle, `dp[i][j]` needs to transition from `dp[i+1][j]`, `dp[i][j-1]`, `dp[i+1][j-1]`, and the final answer we want is `dp[0][n-1]`, as shown below:

![](https://labuladong.online/algo/images/lps/4.jpg)

In this case, according to the two principles above, there are two correct ways to traverse:

![](https://labuladong.online/algo/images/lps/5.jpg)

Either traverse diagonally from the upper left to the lower right, or traverse from bottom to top and left to right. Only this way can we make sure that the positions to the left, below, and lower left of `dp[i][j]` have been computed each time, so we get the correct result.

By now, you should understand these two principles. It mainly comes down to looking at where the base case and the final result are stored, and making sure that all the data used during the traversal has already been computed. Sometimes there really are multiple ways to get the correct answer, and you can choose according to your own taste.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [One Method to Solve All LeetCode Stock Trading Problems](https://labuladong.online/algo/dynamic-programming/stock-problem-summary/)
 - [Dynamic Programming Template for Subsequence Problems](https://labuladong.online/algo/dynamic-programming/subsequence-problem/)
 - [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/)
 - [Classic Dynamic Programming: Game Theory Problems](https://labuladong.online/algo/dynamic-programming/game-theory/)
 - [Classic Dynamic Programming: Burst Balloons](https://labuladong.online/algo/dynamic-programming/burst-balloons/)
 - [Classic Dynamic Programming: Regular Expressions](https://labuladong.online/algo/dynamic-programming/regular-expression-matching/)
 - [Classic Dynamic Programming: Edit Distance](https://labuladong.online/algo/dynamic-programming/edit-distance/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [115. Distinct Subsequences](https://leetcode.com/problems/distinct-subsequences/?show=1) | [115. Distinct Subsequences](https://leetcode.cn/problems/distinct-subsequences/?show=1) | 🔴 |
| [139. Word Break](https://leetcode.com/problems/word-break/?show=1) | [139. Word Break](https://leetcode.cn/problems/word-break/?show=1) | 🟠 |
| [221. Maximal Square](https://leetcode.com/problems/maximal-square/?show=1) | [221. Maximal Square](https://leetcode.cn/problems/maximal-square/?show=1) | 🟠 |
| [256. Paint House](https://leetcode.com/problems/paint-house/?show=1)🔒 | [256. Paint House](https://leetcode.cn/problems/paint-house/?show=1)🔒 | 🟠 |
| [343. Integer Break](https://leetcode.com/problems/integer-break/?show=1) | [343. Integer Break](https://leetcode.cn/problems/integer-break/?show=1) | 🟠 |
| [576. Out of Boundary Paths](https://leetcode.com/problems/out-of-boundary-paths/?show=1) | [576. Out of Boundary Paths](https://leetcode.cn/problems/out-of-boundary-paths/?show=1) | 🟠 |
| [63. Unique Paths II](https://leetcode.com/problems/unique-paths-ii/?show=1) | [63. Unique Paths II](https://leetcode.cn/problems/unique-paths-ii/?show=1) | 🟠 |
| [91. Decode Ways](https://leetcode.com/problems/decode-ways/?show=1) | [91. Decode Ways](https://leetcode.cn/problems/decode-ways/?show=1) | 🟠 |
| - | [Sword Offer II 091. Paint House](https://leetcode.cn/problems/JEj789/?show=1) | 🟠 |
| - | [Sword Offer II 097. Number of Subsequences](https://leetcode.cn/problems/21dk04/?show=1) | 🔴 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)