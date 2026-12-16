# Classic Dynamic Programming: Longest Common Subsequence



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [1143. Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/) | [1143. Longest Common Subsequence](https://leetcode.cn/problems/longest-common-subsequence/) | 🟠 |
| [583. Delete Operation for Two Strings](https://leetcode.com/problems/delete-operation-for-two-strings/) | [583. Delete Operation for Two Strings](https://leetcode.cn/problems/delete-operation-for-two-strings/) | 🟠 |
| [712. Minimum ASCII Delete Sum for Two Strings](https://leetcode.com/problems/minimum-ascii-delete-sum-for-two-strings/) | [712. Minimum ASCII Delete Sum for Two Strings](https://leetcode.cn/problems/minimum-ascii-delete-sum-for-two-strings/) | 🟠 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/)

I don't know how you feel about solving algorithm problems, but the technique I've distilled is this: narrow a big problem down to a single point, first study how to solve it at that small point, and then extend it to the whole problem through recursion/iteration.

For example, in the earlier article [Binary Tree in Action (Postorder)](https://labuladong.online/algo/data-structure/binary-tree-part3/), when solving binary tree problems, we narrow the whole problem down to a single node, imagine standing on that node and ask what needs to be done, and then just apply the binary tree recursion framework.

Dynamic programming problems are the same, especially those related to subsequences. **This article starts from the "longest common subsequence problem" and summarizes three subsequence problems**. I'll walk through the pattern of this kind of subsequence problem in detail, and you'll get a feel for this way of thinking.

## Longest Common Subsequence

Computing the Longest Common Subsequence (LCS for short) is a classic dynamic programming problem. LeetCode problem 1143 "Longest Common Subsequence" is exactly this problem:

Given two strings `s1` and `s2`, find their longest common subsequence and return its length. The function signature is as follows:

```java
int longestCommonSubsequence(String s1, String s2);
```

For example, given `s1 = "zabcde", s2 = "acez"`, their longest common subsequence is `lcs = "ace"`, with length 3, so the algorithm returns 3.

If you haven't done this problem before, the simplest brute-force algorithm is to enumerate all subsequences of `s1` and `s2`, see which ones are common, and then find the longest among all the common subsequences.

Obviously, the complexity of this idea is very high. Enumerating all subsequences takes exponential time, so it is certainly not practical.

The right idea is not to consider the whole strings, but to narrow down to each character of `s1` and `s2`. The earlier article [Dynamic Programming Template for Subsequence Problems](https://labuladong.online/algo/dynamic-programming/subsequence-problem/) summarized a rule:







**For subsequence problems on two strings, we use two pointers `i` and `j` that move along the two strings respectively, and most likely it is a dynamic programming approach**.

The longest common subsequence problem also follows this rule. We can first write a `dp` function:

```java
// definition: compute the length of the longest common subsequence of s1[i..] and s2[j..]
int dp(String s1, int i, String s2, int j)
```

According to the definition of this `dp` function, the answer we want is `dp(s1, 0, s2, 0)`, and the base case is when `i == len(s1)` or `j == len(s2)`, because then `s1[i..]` or `s2[j..]` is an empty string, and the length of the longest common subsequence is obviously 0:

```java
int longestCommonSubsequence(String s1, String s2) {
    return dp(s1, 0, s2, 0);
}

// definition: compute the length of the longest common subsequence of s1[i..] and s2[j..]
int dp(String s1, int i, String s2, int j) {
    // base case
    if (i == s1.length() || j == s2.length()) {
        return 0;
    }
    // ...
}
```

**Next, let's not look at the two strings `s1` and `s2`, but get down to each character and think about what each character should do**.

![](https://labuladong.online/algo/images/LCS/1.jpeg)

We only look at `s1[i]` and `s2[j]`. **If `s1[i] == s2[j]`, this character must be in the `lcs`**:

![](https://labuladong.online/algo/images/LCS/2.jpeg)

This way, we have found one character of the `lcs`. Based on the definition of the `dp` function, we can fill in the code a bit:

```java
// definition: compute the length of the longest common subsequence of s1[i..] and s2[j..]
int dp(String s1, int i, String s2, int j) {
    if (s1.charAt(i) == s2.charAt(j)) {
        // s1[i] and s2[j] must be in the lcs,
        // add the lcs length of s1[i+1..] and s2[j+1..], and that is the answer
        return 1 + dp(s1, i + 1, s2, j + 1);
    } else {
        // ...
    }
}
```

That was the case where `s1[i] == s2[j]`. But what should we do if `s1[i] != s2[j]`?

**`s1[i] != s2[j]` means that at least one of the characters `s1[i]` and `s2[j]` is not in the `lcs`**:

![](https://labuladong.online/algo/images/LCS/3.jpeg)

As the figure above shows, there are three possible cases in total. How do I know which one it is?

Actually, we don't know either, so let's compute the answers for all three cases and take the largest, since the problem asks for the length of the "longest" common subsequence.

How do we compute the answers for these three cases? Recall the definition of our `dp` function: isn't it designed precisely to compute them?

The code can go one step further:

```java
// definition: compute the length of the longest common subsequence of s1[i..] and s2[j..]
int dp(String s1, int i, String s2, int j) {
    if (s1.charAt(i) == s2.charAt(j)) {
        return 1 + dp(s1, i + 1, s2, j + 1);
    } else {
        // at least one of the characters s1[i] and s2[j] is not in the lcs,
        // enumerate the results of the three cases and take the largest
        return max(
            // case 1: s1[i] is not in the lcs
            dp(s1, i + 1, s2, j),
            // case 2: s2[j] is not in the lcs
            dp(s1, i, s2, j + 1),
            // case 3: neither is in the lcs
            dp(s1, i + 1, s2, j + 1)
        );
    }
}
```

This is already very close to our final answer. **There is one more small optimization: case 3, "neither `s1[i]` nor `s2[j]` is in the lcs", can actually be ignored**.

Because we are looking for the maximum, and case 3 computes the `lcs` length of `s1[i+1..]` and `s2[j+1..]`, which must be less than or equal to the `lcs` length of `s1[i..]` and `s2[j+1..]` in case 2. Since `s1[i+1..]` is shorter than `s1[i..]`, the `lcs` computed from it can't be longer either.

Similarly, the result of case 3 must also be less than or equal to that of case 1. **To put it plainly, case 3 is covered by case 1 and case 2**, so we can simply ignore case 3. The complete code is as follows:

```java
class Solution {
    // memo to eliminate overlapping subproblems
    int[][] memo;

    // main function
    public int longestCommonSubsequence(String s1, String s2) {
        int m = s1.length(), n = s2.length();
        // a memo value of -1 means not yet computed
        memo = new int[m][n];
        for (int[] row : memo) 
            Arrays.fill(row, -1);
        // compute the lcs length of s1[0..] and s2[0..]
        return dp(s1, 0, s2, 0);
    }

    // definition: compute the length of the longest common subsequence of s1[i..] and s2[j..]
    int dp(String s1, int i, String s2, int j) {
        // base case
        if (i == s1.length() || j == s2.length()) {
            return 0;
        }
        // if computed before, return the answer in the memo directly
        if (memo[i][j] != -1) {
            return memo[i][j];
        }
        // make a choice based on s1[i] and s2[j]
        if (s1.charAt(i) == s2.charAt(j)) {
            // s1[i] and s2[j] must be in the lcs
            memo[i][j] = 1 + dp(s1, i + 1, s2, j + 1);
        } else {
            // at least one of s1[i] and s2[j] is not in the lcs
            memo[i][j] = Math.max(
                dp(s1, i + 1, s2, j),
                dp(s1, i, s2, j + 1)
            );
        }
        return memo[i][j];
    }
}
```

The approach above follows our earlier hit article [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/) exactly, so it should be easy to understand. As for why we add the `memo`, I have written about it many times. For the sake of new readers, I'll briefly repeat it here. First, abstract the recursive framework of our core `dp` function:

```java
int dp(int i, int j) {
    dp(i + 1, j + 1); // #1
    dp(i, j + 1);     // #2
    dp(i + 1, j);     // #3
}
```

You see, suppose I want to transition from `dp(i, j)` to `dp(i+1, j+1)`. There is more than one way: I can take `#1` directly, or `#2 -> #3`, or `#3 -> #2`.

This is an overlapping subproblem. If we don't use the `memo` to eliminate subproblems, `dp(i+1, j+1)` will be computed multiple times, which is unnecessary.

At this point, the longest common subsequence problem is completely solved, using the top-down dynamic programming approach with a memo. Of course, we can also use the bottom-up iterative dynamic programming approach. As with our recursive approach, the key is how to define the `dp` array. I'll write the bottom-up solution here too:

```java
class Solution {
    public int longestCommonSubsequence(String s1, String s2) {
        int m = s1.length(), n = s2.length();
        int[][] dp = new int[m + 1][n + 1];
        // definition: the lcs length of s1[0..i-1] and s2[0..j-1] is dp[i][j]
        // goal: the lcs length of s1[0..m-1] and s2[0..n-1], i.e. dp[m][n]
        // base case: dp[0][..] = dp[..][0] = 0

        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                // now i and j start from 1, so subtract one
                if (s1.charAt(i - 1) == s2.charAt(j - 1)) {
                    // s1[i-1] and s2[j-1] must be in the lcs
                    dp[i][j] = 1 + dp[i - 1][j - 1];
                } else {
                    // at least one of s1[i-1] and s2[j-1] is not in the lcs
                    dp[i][j] = Math.max(dp[i][j - 1], dp[i - 1][j]);
                }
            }
        }

        return dp[m][n];
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/longest-common-subsequence/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🍭 Code Visualization 🍭</strong>
</summary>
</details>
</a>
<hr/>



In the bottom-up solution, the `dp` array is defined a little differently from our recursive solution, but the idea is exactly the same. If you understood the recursive solution, this one shouldn't be hard to understand.

Beginners may overlook a small detail: in `s1.charAt(i - 1) == s2.charAt(j - 1)`, the string index and the `dp` array index are not the same. This is also called an **index offset**. Recall the definition of the `dp` array:

```java
        // definition: the lcs length of s1[0..i-1] and s2[0..j-1] is dp[i][j]
```

What changes in the `i`-th iteration of the loop is the value of `dp[i]`. By definition, what needs to be compared is the **i-th character** of `s1`, i.e. `s1[i-1]`. The same goes for `s2[j-1]`. This kind of detail is very common in dynamic programming on strings and needs extra attention.

In addition, the bottom-up solution can be optimized with the [Space Compression for Dynamic Programming](https://labuladong.online/algo/dynamic-programming/space-optimization/) technique I covered earlier, which compresses the space complexity to O(N). Due to limited space, I won't expand on it here.

Next, let's look at two problems similar to the longest common subsequence.

## Deleting Characters from Strings

This is LeetCode problem 583 "Delete Operation for Two Strings". Let's look at the problem:

Given two words `s1` and `s2`, return the minimum number of steps needed to make `s1` and `s2` the same. In each step you can delete one character from either string.

The function signature is as follows:

```java
int minDistance(String s1, String s2);
```

For example, given `s1 = "sea" s2 = "eat"`, the algorithm returns 2: the first step turns `"sea"` into `"ea"`, and the second step turns `"eat"` into `"ea"`.

The problem asks for the minimum number of deletions that make the two strings the same. So let's think: what will the two strings look like after the deletions?

Isn't the result of the deletions just their longest common subsequence?

So the number of deletions can be derived from the length of the longest common subsequence:

```java
int minDistance(String s1, String s2) {
    int m = s1.length(), n = s2.length();
    // reuse the function from the earlier article that computes the lcs length
    int lcs = longestCommonSubsequence(s1, s2);
    return m - lcs + n - lcs;
}
```

And the problem is solved!

## Minimum ASCII Delete Sum

This is LeetCode problem 712 "Minimum ASCII Delete Sum for Two Strings". It is similar to the previous problem, except that the previous one minimizes the number of deletions, while this one minimizes the sum of the ASCII values of the deleted characters.

The function signature is as follows:

```java
int minimumDeleteSum(String s1, String s2)
```

For example, given `s1 = "sea", s2 = "eat"`, the algorithm returns 231.

Because deleting `"s"` from `"sea"` and `"t"` from `"eat"` makes the two strings equal and minimizes the sum of the ASCII values of the deleted characters, i.e. `s(115) + t(116) = 231`.

**For this problem we can't directly reuse the function that computes the longest common subsequence, but following the same idea, we can write the solution by slightly modifying the base case and the state transition**:

```java
class Solution {
    // memo
    int memo[][];
    // main function
    public int minimumDeleteSum(String s1, String s2) {
        int m = s1.length(), n = s2.length();
        // a memo value of -1 means not yet computed
        memo = new int[m][n];
        for (int[] row : memo) 
            Arrays.fill(row, -1);
        
        return dp(s1, 0, s2, 0);
    }

    // definition: to delete s1[i..] and s2[j..] down to the same string,
    // the minimum ASCII sum is dp(s1, i, s2, j).
    int dp(String s1, int i, String s2, int j) {
        int res = 0;
        // base case
        if (i == s1.length()) {
            // if s1 has reached the end, everything left in s2 must be deleted
            for (; j < s2.length(); j++)
                res += s2.charAt(j);
            return res;
        }
        if (j == s2.length()) {
            // if s2 has reached the end, everything left in s1 must be deleted
            for (; i < s1.length(); i++)
                res += s1.charAt(i);
            return res;
        }
        
        if (memo[i][j] != -1) {
            return memo[i][j];
        }
        
        if (s1.charAt(i) == s2.charAt(j)) {
            // s1[i] and s2[j] are both in the lcs, no need to delete
            memo[i][j] = dp(s1, i + 1, s2, j + 1);
        } else {
            // at least one of s1[i] and s2[j] is not in the lcs, delete one
            memo[i][j] = Math.min(
                s1.charAt(i) + dp(s1, i + 1, s2, j),
                s2.charAt(j) + dp(s1, i, s2, j + 1)
            );
        }
        return memo[i][j];
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/minimum-ascii-delete-sum-for-two-strings/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🍭 Code Visualization 🍭</strong>
</summary>
</details>
</a>
<hr/>



The base case is somewhat different. When computing the `lcs` length, if one string is empty, the `lcs` length must be 0. But in this problem, if one string is empty, the other must be deleted entirely, so we need to compute the sum of the ASCII values of all characters in the other string.

As for the state transition, when `s1[i]` and `s2[j]` are the same, nothing needs to be deleted; when they differ, a deletion is needed. So we can use the `dp` function to compute the two cases and get the best result. The rest is much the same, so I won't expand on it.

At this point, the three subsequence problems are solved. The key is to narrow the problem down to characters and judge whether they are in the resulting subsequence based on whether each pair of characters is the same, thus avoiding enumerating all subsequences.

This can be considered a common approach to finding subsequences in two strings. I suggest you take time to absorb it and practice a lot~







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Dynamic Programming Template for Subsequence Problems](https://labuladong.online/algo/dynamic-programming/subsequence-problem/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [97. Interleaving String](https://leetcode.com/problems/interleaving-string/?show=1) | [97. Interleaving String](https://leetcode.cn/problems/interleaving-string/?show=1) | 🟠 |
| - | [Sword Offer II 095. Longest Common Subsequence](https://leetcode.cn/problems/qJnOS7/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)