# Dynamic Programming: The KMP String Matching Algorithm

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
| [28. Find the Index of the First Occurrence in a String](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/) | [28. Find the Index of the First Occurrence in a String](https://leetcode.cn/problems/find-the-index-of-the-first-occurrence-in-a-string/) | 🟠

**-----------**

::: tip

Before reading this article, I suggest you first learn another string matching algorithm: [Rabin Karp String Matching Algorithm](https://labuladong.online/algo/practice-in-action/rabinkarp/).

:::

The KMP algorithm (Knuth-Morris-Pratt algorithm) is a famous string matching algorithm. It's very efficient, but it really is a bit complicated.

Many readers complain that they can't understand the KMP algorithm. That's normal. When I think of how university textbooks explain KMP, I wonder how many future Knuths, Morrises and Pratts have been put off early. Some excellent students work through the KMP process by hand to help themselves understand the algorithm, which is one way to do it, but this article will help readers understand the principle at the logical level. In the span of ten lines of code, KMP turns to ashes.

**Let's agree on notation up front: this article uses `pat` for the pattern string, with length `M`, and `txt` for the text string, with length `N`. The KMP algorithm searches for the substring `pat` in `txt`. If it exists, return the starting index of the substring; otherwise return -1**.

Why do I think the KMP algorithm is a dynamic programming problem? I'll explain in a moment. For dynamic programming, I've stressed many times that you must be clear about the meaning of the `dp` array, and that the same problem may have more than one way to define the `dp` array, with different definitions leading to different solutions.

The KMP algorithm readers have seen probably goes like this: a wave of weird operations processes `pat` into a one-dimensional array `next`, and then another wave of complicated operations uses that array to match `txt`. The time complexity is O(N) and the space complexity is O(M). In fact, this `next` array is equivalent to the `dp` array. The meaning of its elements relates to the prefixes and suffixes of `pat`, and the rules are complicated and hard to understand. **This article instead uses a two-dimensional `dp` array (though the space complexity is still O(M)) and redefines the meaning of its elements, which greatly shortens the code and greatly improves its interpretability**.

::: note

The code in this article is based on *Algorithms, 4th Edition*. The original code names the array `dfa` (deterministic finite automaton). Since our WeChat account has already published a series of articles on dynamic programming, I won't use such a fancy term. I made small changes to the book's code and kept the name `dp` array.

:::

### 1. Overview of the KMP Algorithm

First, let me briefly introduce how the KMP algorithm differs from the brute-force matching algorithm, where the difficulty lies, and what it has to do with dynamic programming.

LeetCode 28 "Implement strStr" is the string matching problem. The brute-force string matching algorithm is easy to write. Let's look at its logic:

<!-- muliti_language -->
```java
// brute-force matching (pseudo-code)
int search(String pat, String txt) {
    int M = pat.length;
    int N = txt.length;
    for (int i = 0; i <= N - M; i++) {
        int j;
        for (j = 0; j < M; j++) {
            if (pat[j] != txt[i+j])
                break;
        }
        // all of pat matched
        if (j == M) return i;
    }
    // the substring pat does not exist in txt
    return -1;
}
```

In the brute-force algorithm, whenever a mismatched character appears, the pointers of both `txt` and `pat` are moved back. With nested for loops, the time complexity is `O(MN)` and the space complexity is `O(1)`. The main problem is that if the string has many repeated characters, the algorithm looks really dumb.

For example, `txt = "aaacaaab", pat = "aaab"`:

![](https://labuladong.online/algo/images/kmp/1.gif)

Clearly, there is no character c in `pat` at all, so there's no need to move the pointer `i` back. The brute-force solution obviously does many unnecessary operations.

The KMP algorithm is different in that it spends some space to record information, which makes it look very smart in the situation above:

![](https://labuladong.online/algo/images/kmp/2.gif)

Take another similar example, `txt = "aaaaaaab", pat = "aaab"`. The brute-force solution will dumbly move the pointer `i` back just like in the example above, while the KMP algorithm plays smart again:

![](https://labuladong.online/algo/images/kmp/3.gif)

Because the KMP algorithm knows that the characters a before the character b all match, it only needs to check whether the character b matches each time.

**The KMP algorithm never moves the pointer `i` of `txt` back and never retraces its steps (it doesn't rescan `txt`). Instead, it uses the information stored in the `dp` array to move `pat` to the correct position and continue matching**. The time complexity is only O(N). It trades space for time, so I consider it a dynamic programming algorithm.

The difficulty of the KMP algorithm is this: how do we compute the information in the `dp` array? And how do we move the pointer of `pat` correctly based on that information? This is where a **deterministic finite automaton** comes in to help. Don't be afraid of such a fancy term. It's really the same thing as the `dp` array in dynamic programming, and once you've learned it, you can use the word to scare other people too.

One more thing needs to be clear: **computing this `dp` array depends only on the string `pat`**. That is, as long as you give me a `pat`, I can compute the `dp` array from this pattern string. Then you can give me all sorts of different `txt`, and I'm not afraid: with this `dp` array, I can finish the string matching in O(N) time.

Specifically, take the two examples above:

```python
txt1 = "aaacaaab" 
pat = "aaab"
txt2 = "aaaaaaab" 
pat = "aaab"
```

Our `txt` differs, but `pat` is the same, so the KMP algorithm uses the same `dp` array.

It's just that for `txt1`, in the upcoming mismatch below:

![](https://labuladong.online/algo/images/kmp/txt1.jpg)

The `dp` array tells `pat` to move like this:

![](https://labuladong.online/algo/images/kmp/txt2.jpg)

::: note

Don't think of this `j` as an index. More precisely, its meaning is a **state**, which is why it shows up in this odd position. This is explained in detail later.

:::

And for `txt2`, in the upcoming mismatch below:

![](https://labuladong.online/algo/images/kmp/txt3.jpg)

The `dp` array tells `pat` to move like this:

![](https://labuladong.online/algo/images/kmp/txt4.jpg)

Now that we know the `dp` array depends only on `pat`, designing the KMP algorithm like this is rather elegant:

<!-- muliti_language -->
```java
public class KMP {
    private int[][] dp;
    private String pat;

    public KMP(String pat) {
        this.pat = pat;
        // build the dp array from pat
        // takes O(M) time
    }

    public int search(String txt) {
        // use the dp array to match txt
        // takes O(N) time
    }
}
```

This way, when we need to match different `txt` with the same `pat`, we don't waste time constructing the `dp` array again:

```java
KMP kmp = new KMP("aaab");
int pos1 = kmp.search("aaacaaab"); //4
int pos2 = kmp.search("aaaaaaab"); //4
```

### 2. Overview of the State Machine

Why is the KMP algorithm related to a state machine? Here's the thing: we can regard the matching of `pat` as state transitions. For example, when pat = "ABABC":

![](https://labuladong.online/algo/images/kmp/state.jpg)

As shown above, the numbers in the circles are states. State 0 is the start state and state 5 (`pat.length`) is the final state. When matching starts, `pat` is in the start state. Once it transitions to the final state, `pat` has been found in `txt`. For example, being in state 2 means the characters "AB" have been matched:

![](https://labuladong.online/algo/images/kmp/state2.jpg)

Also, `pat` transitions differently in different states. For example, suppose we've now matched up to state 4. On character A it should transition to state 3, on character C to state 5, and on character B to state 0:

![](https://labuladong.online/algo/images/kmp/state4.jpg)

What does that mean exactly? Let's go through examples one by one. The variable `j` denotes the pointer to the current state, and `pat` has currently matched up to state 4:

![](https://labuladong.online/algo/images/kmp/exp1.jpg)

If it meets the character "A", following the arrow, transitioning to state 3 is the smartest:

![](https://labuladong.online/algo/images/kmp/exp3.jpg)

If it meets the character "B", following the arrow, it can only transition to state 0 (back to square one overnight):

![](https://labuladong.online/algo/images/kmp/exp5.jpg)

If it meets the character "C", following the arrow, it should transition to the final state 5, which means the match is complete:

![](https://labuladong.online/algo/images/kmp/exp7.jpg)

Of course, it may also meet other characters, such as Z. Obviously it should then transition to the start state 0, because there is no character Z in `pat` at all:

![](https://labuladong.online/algo/images/kmp/z.jpg)

For clarity, when drawing the state diagram we omit the arrows for other characters transitioning to state 0, and only draw the transitions for characters that appear in `pat`:

![](https://labuladong.online/algo/images/kmp/allstate.jpg)

The most crucial step of the KMP algorithm is constructing this state transition diagram. **To determine a state transition, you need to know two variables: the current matching state and the character encountered**. Once these two are determined, you know which state to transition to in that situation.

Now let's see how the KMP algorithm matches the string `txt` according to this state transition diagram:

![](https://labuladong.online/algo/images/kmp/kmp.gif)

**Please remember the matching process in this GIF. This is the core logic of the KMP algorithm**!

To describe the state transition diagram, we define a two-dimensional dp array with the following meaning:

```python
dp[j][c] = next
0 <= j < M, the current state
0 <= c < 256, the character encountered (ASCII code)
0 <= next <= M, the next state

dp[4]['A'] = 3 means:
currently in state 4, if the character A is encountered,
pat should transition to state 3

dp[1]['B'] = 2 means:
currently in state 1, if the character B is encountered,
pat should transition to state 2
```

Based on this definition of the dp array and the state transition process just described, we can first write the search function of the KMP algorithm:

<!-- muliti_language -->
```java
public int search(String txt) {
    int M = pat.length();
    int N = txt.length();
    // the initial state of pat is 0
    int j = 0;
    for (int i = 0; i < N; i++) {
        // currently in state j, encountering the character txt[i],
        // which state should pat transition to?
        j = dp[j][txt.charAt(i)];
        // if the final state is reached, return the index where the match starts
        if (j == M) return i - M + 1;
    }
    // the final state was not reached, the match failed
    return -1;
}
```

So far it should be pretty easy to understand, right? The `dp` array is just the state transition diagram we drew. If it's not clear, go back and look at how the algorithm progresses in the GIF. Next up: how do we build this `dp` array from `pat`?

### 3. Building the State Transition Diagram

Recall what we just said: **to determine a state transition, you must know two variables: the current matching state and the character encountered**. We've already determined the meaning of the `dp` array based on this logic, so the framework for constructing the `dp` array is:

```python
for 0 <= j < M: # state
    for 0 <= c < 256: # character
        dp[j][c] = next
```

How should we find this next state? Obviously, **if the character `c` encountered matches `pat[j]`**, the state should advance by one, that is, `next = j + 1`. Let's call this case **state advance**:

![](https://labuladong.online/algo/images/kmp/forward.jpg)

**If the character `c` doesn't match `pat[j]`**, the state has to fall back (or stay where it is). Let's call this case **state restart**:

![](https://labuladong.online/algo/images/kmp/back.jpg)

So how do we know which state to restart from? Before answering, let's define one more name: the **shadow state** (a name I made up), denoted by the variable `X`. **A shadow state is one that has the same prefix as the current state**. For example, the situation below:

![](https://labuladong.online/algo/images/kmp/shadow.jpg)

The current state is `j = 4` and its shadow state is `X = 2`. They both have the same prefix "AB". Because state `X` and state `j` share the same prefix, when state `j` is about to restart (the character `c` encountered doesn't match `pat[j]`), it can use the state transition diagram of `X` to get the **nearest restart position**.

In the situation above, if state `j` meets the character "A", where should it transition to? First, only "C" can advance the state, so on "A" it can obviously only restart. **State `j` delegates this character to state `X`, that is, `dp[j]['A'] = dp[X]['A']`**:

![](https://labuladong.online/algo/images/kmp/shadow1.jpg)

Why does this work? Since `j` already knows the character "A" can't advance the state, it **can only fall back**, and KMP wants to **fall back as little as possible** to avoid extra computation. So `j` can go and ask `X`, which has the same prefix as itself. If `X` can do a "state advance" on "A", then transition there, because that falls back the least.

![](https://labuladong.online/algo/images/kmp/A.gif)

Of course, if the character encountered is "B", state `X` can't do a "state advance" either and can only fall back. `j` just follows the direction `X` points to:

![](https://labuladong.online/algo/images/kmp/shadow2.jpg)

You may ask: how does this `X` know to fall back to state 0 on the character "B"? Because `X` always follows behind `j`, and how state `X` transitions has already been computed earlier. Isn't dynamic programming all about using past results to solve the present problem?

With this, let's refine the framework code from before:

```python
int X # shadow state
for 0 <= j < M:
    for 0 <= c < 256:
        if c == pat[j]:
            # state advance
            dp[j][c] = j + 1
        else: 
            # state restart
            # delegate to X to compute the restart position
            dp[j][c] = dp[X][c] 
```

### 4. Code Implementation

If you understood everything so far, congratulations: there's only one question left. How is the shadow state `X` obtained? Let's look at the complete code first.

<!-- muliti_language -->
```java
public class KMP {
    private int[][] dp;
    private String pat;

    public KMP(String pat) {
        this.pat = pat;
        int M = pat.length();
        // dp[state][character] = next state
        dp = new int[M][256];
        // base case
        dp[0][pat.charAt(0)] = 1;
        // the shadow state X is initially 0
        int X = 0;
        // the current state j starts from 1
        for (int j = 1; j < M; j++) {
            for (int c = 0; c < 256; c++) {
                if (pat.charAt(j) == c) 
                    dp[j][c] = j + 1;
                else 
                    dp[j][c] = dp[X][c];
            }
            // update the shadow state
            X = dp[X][pat.charAt(j)];
        }
    }

    public int search(String txt) {...}
}
```

Let me first explain this line of code:

```java
// base case
dp[0][pat.charAt(0)] = 1;
```

This line is the base case. Only the character pat[0] can move the state from 0 to 1; on any other character it stays in state 0 (Java initializes arrays to all 0 by default).

The shadow state `X` is first initialized to 0 and then keeps being updated as `j` advances. Let's see exactly **how the shadow state `X` should be updated**:

```java
int X = 0;
for (int j = 1; j < M; j++) {
    ...
    // update the shadow state
    // currently in state X, encountering the character pat[j],
    // which state should pat transition to?
    X = dp[X][pat.charAt(j)];
}
```

Updating `X` is actually very similar to updating the state `j` in the `search` function:

```java
int j = 0;
for (int i = 0; i < N; i++) {
    // currently in state j, encountering the character txt[i],
    // which state should pat transition to?
    j = dp[j][txt.charAt(i)];
    ...
}
```

**The principle here is very subtle**. Note the initial values of the for loop variables in the code. You can understand it this way: the latter matches `pat` in `txt`, while the former matches `pat[1..end]` in `pat`. State `X` is always one state behind state `j` and has the longest common prefix with `j`. So my metaphor of `X` as a shadow state seems somewhat fitting.

Also, the dp array is built by working forward from the base case `dp[0][..]`. This is why I consider the KMP algorithm a dynamic programming algorithm.

Now let's look at the complete construction process of the state transition diagram, and you'll see how ingenious the role of state `X` is:

![](https://labuladong.online/algo/images/kmp/dfa.gif)

And with that, the core of the KMP algorithm is finally done, woohoo! Let's look at the complete code of the KMP algorithm:

<!-- muliti_language -->
```java
public class KMP {
    private int[][] dp;
    private String pat;

    public KMP(String pat) {
        this.pat = pat;
        int M = pat.length();
        // dp[state][character] = next state
        dp = new int[M][256];
        // base case
        dp[0][pat.charAt(0)] = 1;
        // the shadow state X is initially 0
        int X = 0;
        // build the state transition diagram (slightly modified to be more compact)
        for (int j = 1; j < M; j++) {
            for (int c = 0; c < 256; c++)
                dp[j][c] = dp[X][c];
            dp[j][pat.charAt(j)] = j + 1;
            // update the shadow state
            X = dp[X][pat.charAt(j)];
        }
    }

    public int search(String txt) {
        int M = pat.length();
        int N = txt.length();
        // the initial state of pat is 0
        int j = 0;
        for (int i = 0; i < N; i++) {
            // compute the next state of pat
            j = dp[j][txt.charAt(i)];
            // the final state is reached, return the result
            if (j == M) return i - M + 1;
        }
        // the final state was not reached, the match failed
        return -1;
    }
}
```

After the detailed examples above, you should be able to understand what this code means. Of course, you can also write the KMP algorithm as a single function. The core code is just the for loops in the two functions. Count them: is it more than ten lines?

### 5. Final Summary

The traditional KMP algorithm uses a one-dimensional array `next` to record prefix information, while this article uses a two-dimensional array `dp` to solve the string matching problem from the perspective of state transitions, but the space complexity is still O(256M) = O(M).

While `pat` is matching `txt`, as long as we know "which state we are in" and "which character we encounter", we can determine which state to transition to (advance or fall back).

A pattern string `pat` has M states in total, and there are no more than 256 ASCII characters. So we construct an array `dp[M][256]` to cover all cases, and define the meaning of the `dp` array clearly:

`dp[j][c] = next` means: currently in state `j`, on encountering the character `c`, transition to state `next`.

Once its meaning is clear, it's easy to write the code of the search function.

To build this `dp` array, we need a helper state `X`, which is always one state behind the current state `j` and has the longest common prefix with `j`. We gave it the name "shadow state".

When building the transitions of the current state `j`, only the character `pat[j]` can advance the state (`dp[j][pat[j]] = j+1`). For any other character the state can only fall back, and we should ask the shadow state `X` where to fall back to (`dp[j][other] = dp[X][other]`, where `other` is every character except `pat[j]`).

As for the shadow state `X`, we initialize it to 0 and update it as `j` advances. The update is very similar to how the search process updates `j` (`X = dp[X][pat[j]]`).

The KMP algorithm is just the usual dynamic programming stuff. The article index of our WeChat account has a whole series dedicated to dynamic programming, all following one framework. It's nothing more than describing the logic of the problem, clarifying the meaning of the `dp` array, and defining the base case. I hope this article gives you a deeper understanding of dynamic programming.



<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [My Takeaways from Problem Solving: The Essence of Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/)
 - [Sliding Window Extension: Rabin Karp String Matching Algorithm](https://labuladong.online/algo/practice-in-action/rabinkarp/)

</details><hr>





**＿＿＿＿＿＿＿＿＿＿＿＿＿**

***labuladong's Algorithm Notes* has been published. Follow the WeChat account for details, and reply "toolkit" (全家桶) there to download the companion PDF and the problem-solving toolkit**:

![](https://labuladong.online/algo/images/souyisou2.png)

====== Code in other languages ======

[28. Implement strStr()](https://leetcode.cn/problems/find-the-index-of-the-first-occurrence-in-a-string/)

### python

[MoguCloud](https://github.com/MoguCloud) provides the complete Python code for Implement strStr():

```python
class Solution:
  def strStr(self, haystack: str, needle: str) -> int:
    # check the edge cases
    if not needle:
      return 0
    pat = needle
    txt = haystack

    M = len(pat)
    # dp[state][character] = next state
    dp = [[0 for _ in range(256)] for _ in pat]
    # base case
    dp[0][ord(pat[0])] = 1
    # initialize the shadow state X to 0
    X = 0
    for j in range(1, M):
      for c in range(256):
        dp[j][c] = dp[X][c]
        dp[j][ord(pat[j])] = j + 1
        # update the shadow state
        X = dp[X][ord(pat[j])]

        N = len(txt)
        # the initial state of pat is 0 
        j = 0
        for i in range(N):
          # compute the next state of pat
          j = dp[j][ord(txt[i])]
          # the final state is reached, return the result
          if j == M:
            return i - M + 1
          # the final state was not reached, the match failed
          return -1
```



### javascript

```js
class KMP {
  constructor(pat) {
    this.pat = pat;
    let m = pat.length;

    // dp[state][character] = next state; initialize an m*256 integer matrix
    this.dp = new Array(m);
    for (let i = 0; i < m; i++) {
      this.dp[i] = new Array(256);
      this.dp[i].fill(0, 0, 256);
    }

    // base case
    this.dp[0][this.pat[0].charCodeAt()] = 1;

    // the shadow state X is initially 0
    let x = 0;

    // build the state transition diagram
    for (let j = 1; j < m; j++) {
      for (let c = 0; c < 256; c++) {
        this.dp[j][c] = this.dp[x][c];
      }

      // dp[][the corresponding ASCII code]
      this.dp[j][this.pat[j].charCodeAt()] = j + 1;

      // update the shadow state
      x = this.dp[x][this.pat[j].charCodeAt()]
    }
  }

  search(txt) {

    let m = this.pat.length;
    let n = txt.length;

    // the initial state of pat is 0
    let j = 0;
    for (let i = 0; i < n; i++) {
      // compute the next state of pat
      j = this.dp[j][txt[i].charCodeAt()];

      // the final state is reached, return the result
      if (j === m) return i - m + 1;
    }

    // the final state was not reached, the match failed
    return -1;
  }

}

/**
 * @param {string} haystack
 * @param {string} needle
 * @return {number}
 */
var strStr = function(haystack, needle) { 
  if(haystack === ""){
    if(needle !== ""){
      return -1;
    }
    return 0;
  }

  if(needle === ""){
    return 0;
  }
  let kmp = new KMP(needle);
  return kmp.search(haystack)
};
```



