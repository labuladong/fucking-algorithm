# Dynamic Programming: Solution Templates for Subsequence Problems



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [1312. Minimum Insertion Steps to Make a String Palindrome](https://leetcode.com/problems/minimum-insertion-steps-to-make-a-string-palindrome/) | [1312. Minimum Insertion Steps to Make a String Palindrome](https://leetcode.cn/problems/minimum-insertion-steps-to-make-a-string-palindrome/) | 🔴 |
| [516. Longest Palindromic Subsequence](https://leetcode.com/problems/longest-palindromic-subsequence/) | [516. Longest Palindromic Subsequence](https://leetcode.cn/problems/longest-palindromic-subsequence/) | 🟠 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/)

Subsequence problems are common algorithm problems, and they are not easy to solve.

First, subsequence problems are inherently harder than substring and subarray problems, because the former deal with non-contiguous sequences while the latter two are contiguous. You may not even know how to enumerate them, let alone solve the related algorithm problems.

Moreover, subsequence problems often involve two strings, as in the earlier article [Longest Common Subsequence](https://labuladong.online/algo/dynamic-programming/longest-common-subsequence/). Without some experience, it's really hard to come up with the solution. So this article digs into the patterns of subsequence problems. There are really just two templates, and if you think along these two lines for related problems, you'll almost certainly get there.

Generally, this kind of problem asks you for a **longest subsequence**, because the shortest subsequence is just one character, so there's nothing to ask. Once a subsequence and an extreme value are involved, it's almost certain that **the problem is testing dynamic programming, and the time complexity is generally O(n^2)**.

The reason is simple. Think about a string: how many possible subsequences does it have? At least exponentially many, right? In that case, if you don't use dynamic programming, what else can you do?

Since we're using dynamic programming, we need to define the `dp` array and find the state transition relation. The two templates we're talking about are two ways of defining the `dp` array. Different problems may need different `dp` array definitions.

## 1. Two approaches







**1. The first template is a one-dimensional `dp` array**:

```java
int n = array.length;
int[] dp = new int[n];

for (int i = 1; i < n; i++) {
    for (int j = 0; j < i; j++) {
        dp[i] = best(dp[i], dp[j] + ...)
    }
}
```

For example, [Longest Increasing Subsequence](https://labuladong.online/algo/dynamic-programming/longest-increasing-subsequence/) and [Maximum Subarray](https://labuladong.online/algo/dynamic-programming/maximum-subarray/), which we've written about, both follow this approach.

In this approach, the definition of the `dp` array is:

**In the subarray `arr[0..i]`, the length of the subsequence ending with `arr[i]` is `dp[i]`**.

Why does the longest increasing subsequence need this approach? The earlier article made it very clear: it fits induction and lets us find the state transition relation. I won't go into the details here.

**2. The second template is a two-dimensional `dp` array**:

```java
int n = arr.length;
int[][] dp = new dp[n][n];

for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
        if (arr[i] == arr[j]) 
            dp[i][j] = dp[i][j] + ...
        else
            dp[i][j] = best(...)
    }
}
```

This approach is used relatively more, especially for subsequences involving two strings/arrays, such as [Longest Common Subsequence](https://labuladong.online/algo/dynamic-programming/longest-common-subsequence/) and [Edit Distance](https://labuladong.online/algo/dynamic-programming/edit-distance/) covered earlier. It can also be used when only one string/array is involved, such as the palindromic subsequence problem in this article.

**2.1 When two strings/arrays are involved**, the definition of the `dp` array is as follows:

**In the subarray `arr1[0..i]` and the subarray `arr2[0..j]`, the length of the subsequence we want is `dp[i][j]`**.

**2.2 When only one string/array is involved**, the definition of the `dp` array is as follows:

**In the subarray `array[i..j]`, the length of the subsequence we want is `dp[i][j]`**.

Now let's look at the longest palindromic subsequence problem and explain in detail how to use dynamic programming in the second case.

## 2. Longest palindromic subsequence

We solved the [longest palindromic substring](https://labuladong.online/algo/essential-technique/array-two-pointers-summary/) problem before. This time let's raise the difficulty and look at LeetCode problem 516, "Longest Palindromic Subsequence", which asks for the length of the longest palindromic subsequence:

Given a string `s`, find the length of the longest palindromic subsequence in `s`. The function signature is as follows:

```java
int longestPalindromeSubseq(String s);
```

For example, given `s = "aecda"`, the algorithm returns 3, because the longest palindromic subsequence is `"aca"`, with length 3.

Our definition of the `dp` array is: **in the substring `s[i..j]`, the length of the longest palindromic subsequence is `dp[i][j]`**. Be sure to remember this definition in order to understand the algorithm.

Why define a two-dimensional `dp` array like this for this problem? In [Longest Increasing Subsequence](https://labuladong.online/algo/dynamic-programming/longest-increasing-subsequence/) I mentioned that finding the state transition requires inductive thinking, which, put plainly, is how to derive the unknown part from the known results. This definition lends itself to induction and makes the state transition relation easy to spot.

Specifically, if we want `dp[i][j]`, suppose you know the result of the subproblem `dp[i+1][j-1]` (the length of the longest palindromic subsequence in `s[i+1..j-1]`). Can you find a way to compute the value of `dp[i][j]` (the length of the longest palindromic subsequence in `s[i..j]`)?

![](https://labuladong.online/algo/images/lps/1.jpg)

Yes! It depends on the characters `s[i]` and `s[j]`:

**If they are equal**, then the two of them plus the longest palindromic subsequence in `s[i+1..j-1]` form the longest palindromic subsequence of `s[i..j]`:

![](https://labuladong.online/algo/images/lps/2.jpg)

**If they are not equal**, they **can't both** appear in the longest palindromic subsequence of `s[i..j]`. So add each of them **separately** to `s[i+1..j-1]` and see which substring produces the longer palindromic subsequence:

![](https://labuladong.online/algo/images/lps/3.jpg)

The two cases above, written as code, look like this:





```java
if (s[i] == s[j])
    // both of them must be in the longest palindromic subsequence
    dp[i][j] = dp[i + 1][j - 1] + 2;
else
    // which has the longer palindromic subsequence, s[i+1..j] or s[i..j-1]?
    dp[i][j] = max(dp[i + 1][j], dp[i][j - 1]);
```



At this point the state transition equation is written. According to the definition of the dp array, what we want is `dp[0][n - 1]`, the length of the longest palindromic subsequence of the whole `s`.

## 3. Code Implementation

First, let's make the base case clear. If there is only one character, the length of the longest palindromic subsequence is obviously 1, that is, `dp[i][j] = 1 (i == j)`.

Because `i` must be less than or equal to `j`, at the positions where `i > j` there is no subsequence at all, so they should be initialized to 0.

Also, look at the state transition equation we just wrote: to get `dp[i][j]`, we need the three positions `dp[i+1][j-1]`, `dp[i+1][j]` and `dp[i][j-1]`. Now look at the base case we determined. After filling it in, the `dp` array looks like this:

![](https://labuladong.online/algo/images/lps/4.jpg)

**To guarantee that each time we compute `dp[i][j]`, the positions to the left, below and lower left have already been computed, we can only traverse diagonally or in reverse**:

![](https://labuladong.online/algo/images/lps/5.jpg)

> [!TIP]
> For the traversal direction of the `dp` array, see [Optimal Substructure and the dp Array Traversal Direction](https://labuladong.online/algo/dynamic-programming/faq-summary/) for details.

I choose to traverse in reverse. The code is as follows:

```java
class Solution {
    public int longestPalindromeSubseq(String s) {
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
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/longest-palindromic-subsequence/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🥳 Code Visualization 🥳</strong>
</summary>
</details>
</a>
<hr/>



With this, the longest palindromic subsequence problem is solved.

## 4. Extension

Although palindrome problems don't have particularly broad uses, once you can compute the longest palindromic subsequence, you can easily handle some similar problems too.

For example, LeetCode problem 1312, "Minimum Insertion Steps to Make a String Palindrome":

Given a string `s`, you can insert any character at any position in the string. To turn `s` into a palindrome, what is the minimum number of insertions needed?

The function signature is as follows:

```java
int minInsertions(String s);
```

For example, given `s = "abcea"`, the algorithm returns 2, because inserting 2 characters into `s` can turn it into the palindrome `"abeceba"` or `"aebcbea"`. Given `s = "aba"`, the algorithm returns 0, because `s` is already a palindrome and no characters need to be inserted.

This is also a subsequence problem on a single string, so we can also use a two-dimensional `dp` array, where `dp[i][j]` is defined as follows:

**For the string `s[i..j]`, at least `dp[i][j]` insertions are needed to turn it into a palindrome**.

According to the definition of the `dp` array, the base case is `dp[i][i] = 0`, because a single character is itself a palindrome and needs no insertion.

Then use mathematical induction. Suppose the value of the subproblem `dp[i+1][j-1]` has already been computed, and think about how to derive the value of `dp[i][j]`:

![](https://labuladong.online/algo/images/palindrome-insert/1.jpeg)

It's actually very similar to the state transition equation of the longest palindromic subsequence problem. Again there are two cases:





```java
if (s[i] == s[j]) {
    // no characters need to be inserted
    dp[i][j] = dp[i + 1][j - 1];
} else {
    // turn s[i+1..j] or s[i..j-1] into a palindrome, choosing the one with fewer insertions
    // then insert one more s[i] or s[j] to make s[i..j] a palindrome
    dp[i][j] = min(dp[i + 1][j], dp[i][j - 1]) + 1;
}
```



Finally, we again traverse the `dp` array in reverse and write the code:

```java
class Solution {
    public int minInsertions(String s) {
        int n = s.length();
        // dp[i][j] is the minimum number of insertions to turn the string s[i..j] into a palindrome
        // initialize the whole dp array to 0
        int[][] dp = new int[n][n];
        // traverse in reverse to ensure correct state transitions
        for (int i = n - 1; i >= 0; i--) {
            for (int j = i + 1; j < n; j++) {
                // state transition equation
                if (s.charAt(i) == s.charAt(j)) {
                    dp[i][j] = dp[i + 1][j - 1];
                } else {
                    dp[i][j] = Math.min(dp[i + 1][j], dp[i][j - 1]) + 1;
                }
            }
        }
        // the minimum number of insertions for the whole s
        return dp[0][n - 1];
    }
}
```

With this, we've solved this problem with the subsequence template too. The overall logic is very similar to the longest palindromic subsequence, so can this problem directly reuse the palindromic subsequence solution?

Actually it can, and we don't even need to write a state transition equation. Think carefully:

**If I first compute the longest palindromic subsequence of the string `s`, aren't the characters not in it exactly the ones that need insertions**?

So this problem can directly reuse the `longestPalindromeSubseq` function implemented earlier:

```java
class Solution {
    // compute the minimum number of insertions to turn s into a palindrome
    public int minInsertions(String s) {
        return s.length() - longestPalindromeSubseq(s);
    }

    // compute the length of the longest palindromic subsequence in s
    int longestPalindromeSubseq(String s) {
        // see above
    }
}
```

OK, that's all for the subsequence algorithms. I hope it gives you some inspiration.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Dynamic Programming Design: Longest Increasing Subsequence](https://labuladong.online/algo/dynamic-programming/longest-increasing-subsequence/)
 - [Space Compression for Dynamic Programming](https://labuladong.online/algo/dynamic-programming/space-optimization/)
 - [Optimal Substructure and the dp Array Traversal Direction](https://labuladong.online/algo/dynamic-programming/faq-summary/)
 - [Classic Dynamic Programming: Longest Common Subsequence](https://labuladong.online/algo/dynamic-programming/longest-common-subsequence/)

</details><hr>





**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)