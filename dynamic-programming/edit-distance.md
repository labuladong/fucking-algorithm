# Classic Dynamic Programming: Edit Distance



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [72. Edit Distance](https://leetcode.com/problems/edit-distance/) | [72. Edit Distance](https://leetcode.cn/problems/edit-distance/) | 🔴 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Binary Tree Algorithms (Core Principles)](https://labuladong.online/algo/essential-technique/binary-tree-summary/)
> - [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/)


> tip: this article has a video version: [Edit Distance: Dynamic Programming Explained](https://www.bilibili.com/video/BV1uv411W73P/). I suggest following my Bilibili account, where I walk you through these slightly difficult algorithm techniques in videos.



A few days ago I read a set of interview questions from Tencent. Most of the algorithm part was dynamic programming, and the last question was to write a function that computes the edit distance. So today I'm writing an article dedicated to this problem.

LeetCode problem 72 "Edit Distance" is exactly this problem. Let's look at it first:





<Problem slug="edit-distance" />

```java
// The function signature is as follows
int minDistance(String s1, String s2)
```

For readers who have never been exposed to dynamic programming, this problem is fairly difficult. Do you feel you have no idea where to start?

But the problem itself is quite practical, and I have actually used this algorithm in daily life. Once, in one of my WeChat account articles, I carelessly put a section of content in the wrong place, and I decided to modify that part to make the logic flow. But a WeChat account article can have at most 20 characters modified, and only insert, delete and replace operations are supported (exactly the same as the edit distance problem). So I used the algorithm to find an optimal plan and finished the modification in only 16 steps.

For a fancier application, a DNA sequence is a sequence made up of A,G,C,T and can be compared to a string. Edit distance can measure the similarity of two DNA sequences. The smaller the edit distance, the more similar the two pieces of DNA are. Who knows, the owners of these two pieces of DNA may be ancient relatives or something.

Back to the topic. Below I explain in detail how to compute the edit distance. I believe you will get something out of this article.







## 1. Approach

The edit distance problem gives us two strings `s1` and `s2`, and asks for the minimum number of operations to turn `s1` into `s2` using only three kinds of operations. To be clear, whether you turn `s1` into `s2` or the other way around, the result is the same, so below I will use turning `s1` into `s2` as the example.

> [!TIP]
> To solve dynamic programming problems on two strings, we generally use two pointers `i, j` pointing to the heads or tails of the two strings, and then try to write the state transition equation.
> 
> For example, let `i, j` point to the tails of the two strings, and define `dp[i], dp[j]` as the edit distance of the substrings `s1[0..i], s2[0..j]`. Then the process of `i, j` moving forward step by step is the process of the problem size (substring length) gradually shrinking.
> 
> Of course, you can also let `i, j` point to the heads of the strings and move backward step by step. There is no essential difference, you only need to change the definition of the `dp` function/array.

Suppose the two strings are `"rad"` and `"apple"`, and the two pointers `i, j` point to the tails of `s1, s2`. To turn `s1` into `s2`, the algorithm proceeds like this:

![](https://labuladong.online/algo/images/editDistance/edit.gif)

![](https://labuladong.online/algo/images/editDistance/1.jpg)

Please remember the process in this GIF, as this is how the edit distance is computed. The key is how to make the right operation, which I will talk about shortly.

From the GIF above, you can see that there are not just three operations. There is actually a fourth one, which is to do nothing (skip). For example, this case:

![](https://labuladong.online/algo/images/editDistance/2.jpg)

Because these two characters are already the same, to minimize the edit distance, obviously no operation should be done on them. Just move `i, j` forward.

There is another case that is easy to handle: when `j` has finished `s2` but `i` has not finished `s1`, we can only use delete operations to shorten `s1` into `s2`. For example, this case:

![](https://labuladong.online/algo/images/editDistance/3.jpg)

Similarly, if `i` has finished `s1` but `j` has not finished `s2`, then we can only use insert operations to insert all the remaining characters of `s2` into `s1`. As you will see later, these two cases are the **base case** of the algorithm.

Now let's go through in detail how to turn the idea into code.







## 2. Code Explanation

First, let's go over the earlier idea:

The base case is when `i` has finished `s1` or `j` has finished `s2`, and we can directly return the remaining length of the other string.

For each pair of characters `s1[i]` and `s2[j]`, there are four possible operations:

```python
if s1[i] == s2[j]:
    do nothing (skip)
    move i, j forward at the same time
else:
    choose one of three:
        insert
        delete
        replace
```

With this framework, the problem is already solved. Readers may ask: how exactly do we make this "choose one of three" decision? It's simple: try them all, and choose whichever operation gives the smallest edit distance in the end. Recursion is needed here. Let's first look at the brute-force code:

```java
class Solution {
    public int minDistance(String s1, String s2) {
        int m = s1.length(), n = s2.length();
        // i, j are initialized to the last index
        return dp(s1, m - 1, s2, n - 1);
    }

    // definition: return the minimum edit distance between s1[0..i] and s2[0..j]
    int dp(String s1, int i, String s2, int j) {
        // base case
        if (i == -1) return j + 1;
        if (j == -1) return i + 1;

        if (s1.charAt(i) == s2.charAt(j)) {
            // do nothing
            return dp(s1, i - 1, s2, j - 1);
        }
        return min(
            // insert
            dp(s1, i, s2, j - 1) + 1,
            // delete
            dp(s1, i - 1, s2, j) + 1,
            // replace
            dp(s1, i - 1, s2, j - 1) + 1
        );
    }

    int min(int a, int b, int c) {
        return Math.min(a, Math.min(b, c));
    }
}
```

Now let me explain this recursive code in detail. The base case should need no explanation, so I will mainly explain the recursive part.

People say recursive code is very explainable, and there is good reason for that: as long as you understand the definition of the function, you can clearly understand the logic of the algorithm. The definition of our `dp` function here is:

```java
// definition: return the minimum edit distance between s1[0..i] and s2[0..j]
int dp(String s1, int i, String s2, int j)
```

**After remembering this definition**, let's first look at this piece of code:

```python
if s1[i] == s2[j]:
    # do nothing
    return dp(s1, i - 1, s2, j - 1)
# explanation:
# they are already equal, no operation is needed
# the minimum edit distance between s1[0..i] and s2[0..j] is equal to
# the minimum edit distance between s1[0..i-1] and s2[0..j-1]
# in other words, dp(i, j) equals dp(i-1, j-1)
```

If `s1[i] != s2[j]`, we have to recurse on the three operations, which takes a bit of thinking:

```python
# insert
dp(s1, i, s2, j - 1) + 1,
# explanation:
# I directly insert a character equal to s2[j] at s1[i]
# then s2[j] is matched, so move j forward and keep comparing with i
# don't forget to add one to the operation count
```

![](https://labuladong.online/algo/images/editDistance/insert.gif)

```python
# delete
dp(s1, i - 1, s2, j) + 1,
# explanation:
# I directly delete the character s[i]
# move i forward and keep comparing with j
# add one to the operation count
```

![](https://labuladong.online/algo/images/editDistance/delete.gif)

```python
# replace
dp(s1, i - 1, s2, j - 1) + 1
# explanation:
# I directly replace s1[i] with s2[j], so the two match
# move i, j forward at the same time and keep comparing
# add one to the operation count
```

![](https://labuladong.online/algo/images/editDistance/replace.gif)



Now you should fully understand this short and neat code. There is still a small problem: this is a brute-force solution with overlapping subproblems, which needs to be optimized with dynamic programming techniques.

**How can you tell at a glance that there are overlapping subproblems**? I talked about this in [Dynamic Programming Q&A](https://labuladong.online/algo/dynamic-programming/faq-summary/), and will briefly mention it again here. We need to abstract the recursive framework of the algorithm in this article:

```java
int dp(i, j) {
    dp(i - 1, j - 1); // #1
    dp(i, j - 1);     // #2
    dp(i - 1, j);     // #3
}
```

For the subproblem `dp(i-1, j-1)`, how can we get to it from the original problem `dp(i, j)`? There is more than one path, for example `dp(i, j) -> #1` and `dp(i, j) -> #2 -> #3`. Once you find one duplicate path, it means there are a huge number of duplicate paths, that is, overlapping subproblems.

## 3. Dynamic Programming Optimization

As for overlapping subproblems, the earlier article [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/) covers them in detail. The optimization is nothing more than adding a memo to the recursive solution, or implementing the dynamic programming process iteratively with a DP table. Let's go through them one by one.

### Memo Solution

Since the brute-force recursive solution is already written, adding a memo is very easy. Just slightly modify the original code:

```java
class Solution {
    // memo
    int[][] memo;
        
    public int minDistance(String s1, String s2) {
        int m = s1.length(), n = s2.length();
        // initialize the memo with a special value, meaning not yet computed
        memo = new int[m][n];
        for (int[] row : memo) {
            Arrays.fill(row, -1);
        }
        return dp(s1, m - 1, s2, n - 1);
    }

    int dp(String s1, int i, String s2, int j) {
        if (i == -1) return j + 1;
        if (j == -1) return i + 1;
        // check the memo to avoid overlapping subproblems
        if (memo[i][j] != -1) {
            return memo[i][j];
        }
        // state transition, store the result in the memo
        if (s1.charAt(i) == s2.charAt(j)) {
            memo[i][j] = dp(s1, i - 1, s2, j - 1);
        } else {
            memo[i][j] =  min(
                dp(s1, i, s2, j - 1) + 1,
                dp(s1, i - 1, s2, j) + 1,
                dp(s1, i - 1, s2, j - 1) + 1
            );
        }
        return memo[i][j];
    }

    int min(int a, int b, int c) {
        return Math.min(a, Math.min(b, c));
    }
}
```

### DP Table Solution

Let me mainly talk about the DP table solution. We need to define a `dp` array, and then execute the state transition equation on this array.

First, clarify the meaning of the `dp` array. Since this problem has two states (indexes `i` and `j`), the `dp` array is a 2D array, which looks roughly like this:

![](https://labuladong.online/algo/images/editDistance/dp.jpg)

The state transition is the same as in the recursive solution. `dp[..][0]` and `dp[0][..]` correspond to the base case, and the meaning of `dp[i][j]` is similar to the earlier definition of the `dp` function:





```java
int dp(String s1, int i, String s2, int j)
// return the minimum edit distance between s1[0..i] and s2[0..j]

dp[i-1][j-1]
// store the minimum edit distance between s1[0..i] and s2[0..j]
```



The base case of the `dp` function is when `i, j` equal -1, while array indexes are at least 0, so the `dp` array is offset by one.

Since the `dp` array has the same meaning as the recursive `dp` function, we can directly apply the earlier idea to write the code. **The only difference is that the recursive solution solves the problem top-down (starting from the original problem and breaking it down step by step to the base case), while the DP table solves it bottom-up (starting from the base case and working toward the original problem)**:

```java
class Solution {
    public int minDistance(String s1, String s2) {
        int m = s1.length(), n = s2.length();
        // definition: the minimum edit distance between s1[0..i] and s2[0..j] is dp[i+1][j+1]
        int[][] dp = new int[m + 1][n + 1];
        // base case 
        for (int i = 1; i <= m; i++)
            dp[i][0] = i;
        for (int j = 1; j <= n; j++)
            dp[0][j] = j;
        // solve bottom-up
        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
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
        // stores the minimum edit distance of the entire s1 and s2
        return dp[m][n];
    }

    int min(int a, int b, int c) {
        return Math.min(a, Math.min(b, c));
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/edit-distance/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🎃 Code Visualization 🎃</strong>
</summary>
</details>
</a>
<hr/>



## 4. Further Extensions

Generally speaking, dynamic programming problems on two strings are all handled with the idea in this article, by building a DP table. Why? Because it makes it easy to find the state transition relation. For example, the DP table of edit distance:

![](https://labuladong.online/algo/images/editDistance/4.jpg)

There is one more detail. Since each `dp[i][j]` only depends on the three states near it, the space complexity can be compressed to $O(min(M, N))$ (M, N are the lengths of the two strings). It's not hard, but the explainability drops greatly. Readers can try to optimize it themselves.

You may also ask: **this only finds the minimum edit distance, so what are the specific operations**? In your earlier example of modifying a WeChat account article, the minimum edit distance alone is certainly not enough. You also need to know exactly how to make the modifications.

This is actually very simple. Just slightly modify the code and add extra information to the dp array:

```java
// int[][] dp;
Node[][] dp;

class Node {
    int val;
    int choice;
    // 0 means do nothing
    // 1 means insert
    // 2 means delete
    // 3 means replace
}
```

The `val` attribute is the value of the earlier dp array, and the `choice` attribute represents the operation. When making the optimal choice, record the operation as well, and then derive the specific operations backward from the result.

Isn't our final result `dp[m][n]`? Here `val` stores the minimum edit distance, and `choice` stores the last operation. For example, if it is an insert operation, we can move one cell to the left:

![](https://labuladong.online/algo/images/editDistance/5.jpg)

Repeating this process, we can return step by step to the starting point `dp[0][0]`, forming a path. Editing according to the operations on this path is the best plan.

![](https://labuladong.online/algo/images/editDistance/6.jpg)

At everyone's request, I have written out this idea as well. You can run it and try it yourself:

```java
int minDistance(String s1, String s2) {
    int m = s1.length(), n = s2.length();
    Node[][] dp = new Node[m + 1][n + 1];
    // base case
    for (int i = 0; i <= m; i++) {
        // turning s1 into s2 only requires deleting one character
        dp[i][0] = new Node(i, 2);
    }
    for (int j = 1; j <= n; j++) {
        // turning s1 into s2 only requires inserting one character
        dp[0][j] = new Node(j, 1);
    }
    // state transition equation
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (s1.charAt(i-1) == s2.charAt(j-1)){
                // if the two characters are the same, nothing needs to be done
                Node node = dp[i - 1][j - 1];
                dp[i][j] = new Node(node.val, 0);
            } else {
                // otherwise, record the operation with the minimum cost
                dp[i][j] = minNode(
                    dp[i - 1][j],
                    dp[i][j - 1],
                    dp[i-1][j-1]
                );
                // and add one to the edit distance
                dp[i][j].val++;
            }
        }
    }
    // derive the specific operations backward from the dp table and print them
    printResult(dp, s1, s2);
    return dp[m][n].val;
}

// compute the operation with the minimum cost among delete, insert, replace
Node minNode(Node a, Node b, Node c) {
    Node res = new Node(a.val, 2);
    
    if (res.val > b.val) {
        res.val = b.val;
        res.choice = 1;
    }
    if (res.val > c.val) {
        res.val = c.val;
        res.choice = 3;
    }
    return res;
}
```

Finally, the `printResult` function works backward from the result and prints the specific operations:

```java
void printResult(Node[][] dp, String s1, String s2) {
    int rows = dp.length;
    int cols = dp[0].length;
    int i = rows - 1, j = cols - 1;
    System.out.println("Change s1=" + s1 + " to s2=" + s2 + ":\n");
    while (i != 0 && j != 0) {
        char c1 = s1.charAt(i - 1);
        char c2 = s2.charAt(j - 1);
        int choice = dp[i][j].choice;
        System.out.print("s1[" + (i - 1) + "]:");
        switch (choice) {
            case 0:
                // skip: both pointers move forward at the same time
                System.out.println("skip '" + c1 + "'");
                i--; j--;
                break;
            case 1:
                // insert s2[j] into s1[i]: the s2 pointer moves forward
                System.out.println("insert '" + c2 + "'");
                j--;
                break;
            case 2:
                // delete s1[i]: the s1 pointer moves forward
                System.out.println("delete '" + c1 + "'");
                i--;
                break;
            case 3:
                // replace s1[i] with s2[j]: both pointers move forward at the same time
                System.out.println(
                    "replace '" + c1 + "'" + " with '" + c2 + "'");
                i--; j--;
                break;
        }
    }
    // if s1 is not finished, the remaining characters all need to be deleted
    while (i > 0) {
        System.out.print("s1[" + (i - 1) + "]:");
        System.out.println("delete '" + s1.charAt(i - 1) + "'");
        i--;
    }
    // if s2 is not finished, the remaining characters all need to be inserted into s1
    while (j > 0) {
        System.out.print("s1[0]:");
        System.out.println("insert '" + s2.charAt(j - 1) + "'");
        j--;
    }
}
```



<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Dynamic Programming Template for Subsequence Problems](https://labuladong.online/algo/dynamic-programming/subsequence-problem/)
 - [Optimal Substructure and the dp Array Traversal Direction](https://labuladong.online/algo/dynamic-programming/faq-summary/)
 - [Classic Dynamic Programming: Regular Expressions](https://labuladong.online/algo/dynamic-programming/regular-expression-matching/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [97. Interleaving String](https://leetcode.com/problems/interleaving-string/?show=1) | [97. Interleaving String](https://leetcode.cn/problems/interleaving-string/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)