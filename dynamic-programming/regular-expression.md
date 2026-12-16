# Classic Dynamic Programming: Regular Expressions



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [10. Regular Expression Matching](https://leetcode.com/problems/regular-expression-matching/) | [10. Regular Expression Matching](https://leetcode.cn/problems/regular-expression-matching/) | 🔴 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/)
> - [Classic Dynamic Programming: Edit Distance](https://labuladong.online/algo/dynamic-programming/edit-distance/)

Regular expressions are a very powerful tool. This article takes a concrete look at how they work under the hood. LeetCode problem 10 "Regular Expression Matching" asks us to implement a simple regex matching algorithm, including the "." wildcard and the "*" wildcard.

These two wildcards are the most commonly used. The dot "." matches any single character, and the star "*" lets the preceding character repeat any number of times (including 0 times).

For example, the pattern `".a*b"` can match the text `"zaaab"` and also `"cb"`; the pattern `"a..b"` can match the text `"amnb"`; and the pattern `".*"` is really awesome, as it can match any text.

The problem gives us two strings `s` and `p`, where `s` is the text and `p` is the pattern, and asks whether the pattern `p` can match the text `s`. We can assume that the pattern contains only lowercase letters and the two wildcards above, and that it is always valid: there will be no invalid patterns such as `*a` or `b**`.

The function signature is as follows:

```java
boolean isMatch(string s, string p);
```

For the regular expression we are about to implement, where is the difficulty?

The dot wildcard is actually easy to implement: whenever any character in `s` meets the `.` wildcard, just match it without thinking. It's mainly the star wildcard that is hard to implement. Once we meet a `*` wildcard, the preceding character may repeat once, repeat many times, or not appear at all. What should we do?

The answer to this question is simple: enumerate all the possible cases, and as long as one of them completes the match, we consider that `p` can match `s`. And once enumeration over two strings is involved, we should think of dynamic programming by reflex.

## 1. Analysis

Let's first picture the process of matching `s` and `p`. Roughly, two pointers `i, j` move along `s` and `p` respectively. If both pointers can finally reach the end of their strings, the match succeeds; otherwise it fails.

**If we ignore the `*` wildcard, then facing two characters to be matched, `s[i]` and `p[j]`, the only thing we can do is check whether they match**:

```java
boolean isMatch(String s, String p) {
    int i = 0, j = 0;
    while (i < s.length() && j < p.length()) {
        // the "." wildcard matches anything
        if (s.charAt(i) == p.charAt(j) || p.charAt(j) == '.') {
            // match, go on to match s[i+1..] and p[j+1..]
            i++; j++;
        } else {
            // no match
            return false;
        }
    }
    return i == j;
}
```

Now consider adding the `*` wildcard. The situation becomes slightly more complex, but it's not hard to understand if we analyze it case by case.

**When `p[j + 1]` is the `*` wildcard, let's discuss the cases**:

1. If `s[i] == p[j]`, there are two cases:

1.1 `p[j]` may match multiple characters. For example, with `s = "aaa", p = "a*"`, `p[0]` matches 3 characters `"a"` through `*`.

1.2 `p[i]` may also match 0 characters. For example, with `s = "aa", p = "a*aa"`, since the later characters can match `s`, `p[0]` can only match 0 times.

2. If `s[i] != p[j]`, there is only one case:

`p[j]` can only match 0 times, and then we see whether the next character can match `s[i]`. For example, with `s = "aa", p = "b*aa"`, `p[0]` can only match 0 times.

To sum up, we can modify the previous code to handle the `*` wildcard:

```java
if (s.charAt(i) == p.charAt(j) || p.charAt(j) == '.') {
    // match
    if (j < p.length() - 1 && p.charAt(j + 1) == '*') {
        // there is a * wildcard, can match 0 or more times
    } else {
        // no * wildcard, simply match once
        i++; j++;
    }
} else {
    // no match
    if (j < p.length() - 1 && p.charAt(j + 1) == '*') {
        // there is a * wildcard, can only match 0 times
    } else {
        // no * wildcard, the match cannot continue
        return false;
    }
}
```

The overall idea is now very clear. But the question is, when we meet a `*` wildcard, should we match 0 times or multiple times? And how many is "multiple"?

You see, this is a problem of making "choices": we have to enumerate all possible choices to get the result. The core of dynamic programming is "states" and "choices". **The "state" is simply the positions of the two pointers `i` and `j`, and the "choice" is how many characters `p[j]` chooses to match**.

## 2. Dynamic Programming Solution

Based on the "state", we can define a `dp` function:





```java
boolean dp(String s, int i, String p, int j);
```



The `dp` function is defined as follows:

**If `dp(s, i, p, j) = true`, then `s[i..]` can match `p[j..]`; if `dp(s, i, p, j) = false`, then `s[i..]` cannot match `p[j..]`**.

According to this definition, the answer we want is the result of the `dp` function when `i = 0, j = 0`, so we can use this `dp` function like this:

```java
boolean isMatch(String s, String p) {
    // pointers i, j start moving from index 0
    return dp(s, 0, p, 0);
}
```

Based on the previous code, we can write the main logic of the `dp` function:

```java
// core logic of the dp function (pseudo-code)
// definition: returns whether s[i..] can match p[j..]
boolean dp(String s, int i, String p, int j) {
    if (s.charAt(i) == p.charAt(j) || p.charAt(j) == '.') {
        // match
        if (j < p.length() - 1 && p.charAt(j + 1) == '*') {
            // 1.1 the wildcard matches 0 or more times
            return dp(s, i, p, j + 2) || dp(s, i + 1, p, j);
        } else {
            // 1.2 regular match, once
            return dp(s, i + 1, p, j + 1);
        }
    } else {
        // no match
        if (j < p.length() - 1 && p.charAt(j + 1) == '*') {
            // 2.1 the wildcard matches 0 times
            return dp(s, i, p, j + 2);
        } else {
            // 2.2 cannot continue matching
            return false;
        }
    }
}
```

**According to the definition of the `dp` function**, these cases are all easy to explain:

**1.1 The wildcard matches 0 or more times**

Adding 2 to `j` and leaving `i` unchanged means skipping `p[j]` and the wildcard after it directly, i.e. the wildcard matches 0 times.

Even if `s[i] == p[j]`, this case can still occur, as shown below:

![](https://labuladong.online/algo/images/regex/5.jpeg)

Adding 1 to `i` and leaving `j` unchanged means that `p[j]` matches `s[i]`, but `p[j]` can continue to match, i.e. the case where the wildcard matches multiple times:

![](https://labuladong.online/algo/images/regex/2.jpeg)

It is enough for either of the two cases to complete the match, so we take the logical OR of the two cases above.

**1.2 Regular match, once**

Since this branch is a regular match without `*`, if `s[i] == p[j]`, we add one to both `i` and `j`:

![](https://labuladong.online/algo/images/regex/3.jpeg)

**2.1 The wildcard matches 0 times**

Similar to case 1.1, add 2 to `j` and leave `i` unchanged:

![](https://labuladong.online/algo/images/regex/1.jpeg)

**2.2 If there is no `*` wildcard and the characters don't match either, the match has simply failed**

![](https://labuladong.online/algo/images/regex/4.jpeg)

It should be easy to understand with the pictures. Now let's think about the base cases of the `dp` function:

**One base case is when `j == p.length()`**. According to the definition of the `dp` function, this means that the pattern `p` has been fully matched, so we should see how far the text `s` has been matched. If `s` has also just been fully matched, the match succeeds:





```java
if (j == p.length()) {
    return i == s.length();
}
```



**The other base case is when `i == s.length()`**. According to the definition of the `dp` function, this means that the text `s` has been fully matched. So is it enough to simply check whether `p` has been fully matched too?





```java
if (i == s.length()) {
    // is this OK?
    return j == p.length();
}
```



**This is incorrect. At this point we cannot decide whether the match is complete based on whether `j` equals `p.length()`. As long as `p[j..]` can match the empty string, the match is complete**. For example, with `s = "a", p = "ab*c*"`, when `i` reaches the end of `s`, `j` has not reached the end of `p`, but `p` can still match `s`.

So we can write the following code:

```java
int m = s.length(), n = p.length();

if (i == s.length()) {
    // if it can match the empty string, characters and * must appear in pairs
    if ((n - j) % 2 == 1) {
        return false;
    }
    // check whether it has the form x*y*z*
    for (; j + 1 < p.length(); j += 2) {
        if (p.charAt(j + 1) != '*') {
            return false;
        }
    }
    return true;
}
```

Following the ideas above, we can write the complete code:

```java
class Solution {
    // memo
    int[][] memo;

    public boolean isMatch(String s, String p) {
        int m = s.length(), n = p.length();
        memo = new int[m][n];
        for (int[] row : memo) {
            Arrays.fill(row, -1);
        }
        // pointers i, j start moving from index 0
        return dp(s, 0, p, 0);
    }

    // compute whether p[j..] matches s[i..]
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

        // check the memo to avoid repeated calculation
        if (memo[i][j] != -1) {
            return memo[i][j] == 1;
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
        // store the current result in the memo
        memo[i][j] = res ? 1 : 0;
        return res;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/regular-expression-matching/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🍭 Code Visualization 🍭</strong>
</summary>
</details>
</a>
<hr/>



The code uses a hash table `memo` to eliminate overlapping subproblems. How can you spot overlapping subproblems at a glance? You can refer to the technique in the earlier article [Optimal Substructure and the dp Array Traversal Direction](https://labuladong.online/algo/dynamic-programming/faq-summary/) and extract the recursive framework of the regex algorithm:

```java
boolean dp(String s, int i, String p, int j) {
    dp(s, i, p, j + 2);     // 1
    dp(s, i + 1, p, j);     // 2
    dp(s, i + 1, p, j + 1); // 3
    dp(s, i, p, j + 2);     // 4
}
```

If you are asked to get from `dp(s, i, p, j)` to `dp(s, i+2, p, j+2)`, there are at least two paths: `1 -> 2 -> 2` and `3 -> 3`. This shows that the state `(i+2, j+2)` must be computed repeatedly, which means there are overlapping subproblems. We need a memo to eliminate them and improve efficiency.

The time complexity of dynamic programming is "the total number of states" * "the time spent on each recursion". In this problem, the total number of states is of course the number of combinations of `i` and `j`, i.e. `M * N` (`M` is the length of `s`, `N` is the length of `p`). The recursive function `dp` has no loops (ignoring those in the base case, because the base case is triggered a limited number of times), so the time spent on one recursion is constant. Multiplying the two, the total time complexity is $O(MN)$.

The space complexity is simple: it is the size of the memo `memo`, i.e. $O(MN)$.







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
| - | [Sword Offer 19. Regular Expression Matching](https://leetcode.cn/problems/zheng-ze-biao-da-shi-pi-pei-lcof/?show=1) | 🔴 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)