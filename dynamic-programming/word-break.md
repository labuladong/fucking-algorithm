# Switching Your Thinking between Dynamic Programming and Backtracking



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [139. Word Break](https://leetcode.com/problems/word-break/) | [139. Word Break](https://leetcode.cn/problems/word-break/) | 🟠 |
| [140. Word Break II](https://leetcode.com/problems/word-break-ii/) | [140. Word Break II](https://leetcode.cn/problems/word-break-ii/) | 🔴 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Binary Tree Algorithms (Core Principles)](https://labuladong.online/algo/essential-technique/binary-tree-summary/)
> - [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/)

Earlier, [Binary Tree Algorithms (Core Principles)](https://labuladong.online/algo/essential-technique/binary-tree-summary/) divided recursive enumeration into two ways of thinking: "traversal" and "divide and conquer". Extend the "traversal" idea a bit and you get [backtracking](https://labuladong.online/algo/essential-technique/backtrack-framework/); the "divide and conquer" idea can be extended into [dynamic programming](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/).

This switch in thinking is not limited to binary tree algorithms. This article steps outside binary tree problems and looks at how to abstract the problem into a tree structure in real algorithm problems, then optimize step by step as issues come up, switching between the "traversal" and "divide and conquer" thinking modes, and moving smoothly from backtracking to dynamic programming.

A digression first. The earlier article [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/) said that **a standard dynamic programming problem always asks for an extreme value**, because dynamic programming problems have a property called "optimal substructure": the optimal solution of the original problem can be derived from the optimal solutions of its subproblems.

But in everyday usage, even if a problem doesn't ask for an extreme value, as long as we see a memo used to eliminate overlapping subproblems, we generally call it dynamic programming. Strictly speaking this doesn't fit the definition of a dynamic programming problem, and it might be more accurate to call such a solution "DFS with a memo". But there's no need to get hung up on terminology like this. Since everyone is used to saying it, calling it dynamic programming is fine.

The two problems in this article don't ask for an extreme value either, but I'll still call their solutions dynamic programming solutions. I'm mentioning this loose usage up front so that rigorous readers aren't confused. Enough said, let's go straight to the problems.





## Word Break I



First look at LeetCode problem 139, "Word Break":

<Problem slug="word-break" />

The function signature is as follows:

```java
boolean wordBreak(String s, List<String> wordDict);
```

This is a very frequent interview question. Let's think about how to solve it with the "traversal" and "divide and conquer" approaches.

### The traversal approach (backtracking solution)

**Let's start with the "traversal" approach, that is, solving this problem with backtracking**. The most classic application of backtracking is permutation and combination problems, and it's not hard to see that this problem, put another way, can also become a permutation problem:

You are given a word list `wordDict` without duplicate words and a string `s`. Determine whether you can pick some words from `wordDict` (repeated picks allowed) whose permutation forms the string `s`.

This is the last variant covered in the earlier article [Backtracking Algorithm for All Permutation/Combination/Subset Problems](https://labuladong.online/algo/essential-technique/permutation-combination-subset-all-in-one/): permutations of unique elements that can be chosen repeatedly. In that article I wrote a `permuteRepeat` function, with the following code:

```java
class Solution {
    List<List<Integer>> res = new LinkedList<>();
    LinkedList<Integer> track = new LinkedList<>();

    // all permutations of unique elements that can be chosen repeatedly
    public List<List<Integer>> permuteRepeat(int[] nums) {
        backtrack(nums);
        return res;
    }

    // core function of the backtracking algorithm
    void backtrack(int[] nums) {
        // base case, reached a leaf node
        if (track.size() == nums.length) {
            // collect the values on the path from the root to the leaf node
            res.add(new LinkedList(track));
            return;
        }

        // standard backtracking framework
        for (int i = 0; i < nums.length; i++) {
            // make a choice
            track.add(nums[i]);
            // go to the next level of the backtracking tree
            backtrack(nums);
            // undo the choice
            track.removeLast();
        }
    }
}
```

Given the input `nums = [1,2,3]`, this function outputs 3^3 = 27 possible combinations:





```java
[
  [1,1,1],[1,1,2],[1,1,3],[1,2,1],[1,2,2],[1,2,3],[1,3,1],[1,3,2],[1,3,3],
  [2,1,1],[2,1,2],[2,1,3],[2,2,1],[2,2,2],[2,2,3],[2,3,1],[2,3,2],[2,3,3],
  [3,1,1],[3,1,2],[3,1,3],[3,2,1],[3,2,2],[3,2,3],[3,3,1],[3,3,2],[3,3,3]
]
```



This code actually traverses a full `N`-ary tree of height `N + 1` (`N` is the length of `nums`), where the elements on each path from the root to a leaf form one permutation:

![](https://labuladong.online/algo/images/word-break/1.jpeg)

By analogy, the problem in this article works in a similar way. Suppose `wordDict = ["a", "aa", "ab"], s = "aaab"`, and we want to use the words in `wordDict` to spell out `s`. We are in fact facing a similar `M`-ary tree, where `M` is the number of words in `wordDict`. **What you need to do is stand on each node of the backtracking tree, see which word can match a prefix of `s[i..]`, and so decide which branch to take**:

![](https://labuladong.online/algo/images/word-break/2.jpeg)

Then, as the earlier article [Backtracking Algorithm Framework](https://labuladong.online/algo/essential-technique/backtrack-framework/) says, think of the `backtrack` function as a pointer walking on the backtracking tree. By maintaining the variable `i` at each node, you can traverse the whole backtracking tree and find the combinations that match `s`.

The backtracking solution code is as follows:

```java
class Solution {
    List<String> wordDict;
    // record whether a valid answer has been found
    boolean found = false;
    // record the path of the backtracking algorithm
    LinkedList<String> track = new LinkedList<>();

    // main function
    public boolean wordBreak(String s, List<String> wordDict) {
        this.wordDict = wordDict;
        // run the backtracking algorithm to enumerate all possible combinations
        backtrack(s, 0);
        return found;
    }

    // backtracking framework
    void backtrack(String s, int i) {
        // base case
        if (found) {
            // if an answer has already been found, stop the recursive search
            return;
        }
        if (i == s.length()) {
            // all of s has been matched, a valid answer is found
            found = true;
            return;
        }

        // backtracking framework
        for (String word : wordDict) {
            // see which word can match a prefix of s[i..]
            int len = word.length();
            if (i + len <= s.length()
                && s.substring(i, i + len).equals(word)) {
                // found a word matching s[i..i+len)
                // make a choice
                track.addLast(word);
                // enter the next level of the backtracking tree and continue matching s[i+len..]
                backtrack(s, i + len);
                // undo the choice
                track.removeLast();
            }
        }
    }
}
```

This code is written strictly by the backtracking framework, so it should be easy to understand. But it can't pass all the test cases. Let's analyze its time complexity with the method from [A Practical Guide to Time and Space Complexity Analysis](https://labuladong.online/algo/essential-technique/complexity-analysis/).

A rough way to estimate the time complexity of a recursive function is the number of recursive calls (the number of nodes in the recursion tree) x the complexity of the function itself. For this problem, each node of the recursion tree is really one cut made in `s`. So in the worst case, how many ways are there to cut `s`? A string `s` of length `N` has `N - 1` "gaps" where it can be cut, and for each gap you can choose to "cut" or "not cut", so `s` has at most $O(2^N)$ ways to be cut, which means the recursion tree has at most $O(2^N)$ nodes.

Of course, the actual situation will be somewhat better, since there is pruning logic. But in terms of worst-case complexity, the number of nodes in the recursion tree really is exponential.

So what is the time complexity of the `backtrack` function itself? The main cost is traversing `wordDict` to find words that match a prefix of `s[i..]`:

```java
// traverse all the words in wordDict
for (String word : wordDict) {
    // see which word can match a prefix of s[i..]
    int len = word.length();
    if (i + len <= s.length()
        && s.substring(i, i + len).equals(word)) {
        // found a word matching s[i..i+len)
        // ...
    }
}
```

Let the length of `wordDict` be `M` and the length of the string `s` be `N`. Then the worst-case time complexity of this code is $O(MN)$ ($O(M)$ for the for loop and $O(N)$ for Java's `substring` method), so the total time complexity is $O(2^N * MN)$.

By the way, here is a small optimization. You can also do it the other way around: enumerate the prefixes of `s[i..]` and check whether `wordDict` contains the corresponding word:

```java
// note: convert to a hash set to make the contains method more efficient
HashSet<String> wordDict = new HashSet<>(wordDict);

// traverse all the prefixes of s[i..]
for (int len = 1; i + len <= s.length(); len++) {
    // see whether any word in wordDict matches a prefix of s[i..]
    String prefix = s.substring(i, i + len);
    if (wordDict.contains(prefix)) {
        // found a word matching s[i..i+len)
        // ...
    }
}
```

This code gives the same result as the previous code, but its time complexity becomes $O(N^2)$, which is different from before.

So which one is better? That depends on the data range given by the problem. This problem says `1 <= s.length <= 300, 1 <= wordDict.length <= 1000`, so $O(N^2)$ is smaller, and this code should run somewhat faster in practice. This is a small optimization that you can do yourself, so I won't write it out.

But even if you optimize this code, the total time complexity is still the exponential $O(2^N * N^2)$, which can't pass all the test cases. So where is the problem?

For example, with the input `wordDict = ["a", "aa", "b"], s = "aaab"`, notice that the backtracking enumeration runs into repeated cases:

![](https://labuladong.online/algo/images/word-break/3.jpeg)

The two parts marked in red in the figure went through different cuts, but the result of the cuts is the same `"aab"`. So the subtrees under these two nodes are also the same, which means there is redundant computation. This is why the complexity of this algorithm is exponential.

### Optimizing with the postorder position

Whatever the algorithm, the way to eliminate redundant computation is to add a memo. Backtracking can have a memo too. We can call it "pruning": cutting off the redundant subtrees.

Take the situation with the substring `"aab"`. I want the memo to tell me whether this `"aab"` can be cut successfully. If I tried before and it can't, I just skip it and don't traverse the subtree to enumerate the cuts, which improves efficiency. If I tried before and it can be cut successfully, then it's no longer the memo's business, because `found == true` is itself a base case and the whole recursion is terminated.

As [Core Principles of Binary Tree Algorithms](https://labuladong.online/algo/essential-technique/binary-tree-summary/) analyzed for the preorder/postorder positions, for the memo to do this it must be updated at the postorder position, because this `"aab"` is really a subtree, right? **When you finish traversing the subtree, you need to record in the memo whether that subtree can be cut successfully**.

The backtracking function `backtrack` is made for traversal and has no return value, so no information is passed back from the subtrees. But for this problem we still have a way, because isn't there an external variable `found`? This variable can tell us whether the subtree can be cut successfully:

**If `found` is false, no successful cut has been found yet, which indirectly means that the current subtree can't be cut successfully**. At this point we can make a note in the memo and so eliminate the redundant enumeration.

In code, a slight modification is enough to implement the memo. To save space, I only show the modified parts:

```java
class Solution {
    // memo that stores substrings (subtrees) that can't be cut, to avoid repeated computation
    HashSet<String> memo = new HashSet<>();

    // ...

    void backtrack(String s, int i) {
        if (found) {
            return;
        }
        if (i == s.length()) {
            found = true;
            return;
        }

        // new pruning logic: check whether the substring (subtree) has already been computed
        String suffix = s.substring(i);
        if (memo.contains(suffix)) {
            // the current substring (subtree) can't be cut, so no need to keep recursing
            return;
        }

        for (String word : wordDict) {
            // ...
        }

        // postorder position: record the substring (subtree) that can't be cut in the memo
        if (!found) {
            memo.add(suffix);
        }
    }
}
```

### The divide and conquer approach (dynamic programming)

Backtracking can solve the problem above only because this problem is fairly simple and we can use the `found` variable to update the memo at the postorder position. You'll see that this doesn't work for Word Break II below.

To update the memo at the postorder position with the answers of the subtrees, you generally need the return value of the recursive function, so you still need the "divide and conquer" thinking mode.

We just thought about this problem from the angle of permutations and combinations. Now let's change the angle and think about whether the original problem can be broken down into smaller subproblems with the same structure, and then computed from the results of those subproblems.

For the input string `s`, if I can find a word in the word list `wordDict` that matches the prefix `s[0..k]` of `s`, then as long as I can spell out `s[k+1..]`, I can definitely spell out the whole `s`. In other words, I break the larger original problem `wordBreak(s[0..])` down into the smaller subproblem `wordBreak(s[k+1..])`, and then derive the solution of the original problem from the solution of the subproblem.

With this idea we can define a `dp` function. Here is its definition:

```java
// definition: returns whether s[i..] can be spelled out
int dp(String s, int i);

// to compute whether the whole s can be spelled out, call dp(s, 0)
```

With this function definition, we can roughly translate the logic above into pseudo-code:

```java
List<String> wordDict;

// definition: returns whether s[i..] can be spelled out
int dp(String s, int i) {
    // base case, s[i..] is an empty string
    if (i == s.length()) {
        return true;
    }
    // traverse wordDict to see which words are prefixes of s[i..]
    for (Strnig word : wordDict) {
        // word is a prefix of s[i..]
        if (s.substring(i).startsWith(word)) {
            int len = word.length();
            // as long as s[i+len..] can be spelled out, s[i..] can be spelled out
            if (dp(s, i + len) == true) {
                return true;
            }
        }
    }
    // all the words have been tried, the whole s can't be spelled out
    return false;
}
```

Similar to the backtracking algorithm above, the for loop in the `dp` function can also be optimized:

```java
// note: use a hash set to quickly check whether an element exists
HashSet<String> wordDict;

// definition: returns whether s[i..] can be spelled out
int dp(String s, int i) {
    // base case, s[i..] is an empty string
    if (i == s.length()) {
        return true;
    }
    
    // traverse all the prefixes of s[i..] to see which prefixes exist in wordDict
    for (int len = 1; i + len <= s.length(); len++) {
        // s[i..len) exists in wordDict
        if (wordDict.contains(s.substring(i, i + len))) {
            // as long as s[i+len..] can be spelled out, s[i..] can be spelled out
            if (dp(s, i + len) == true) {
                return true;
            }
        }
    }
    // all the words have been tried, the whole s can't be spelled out
    return false;
}
```

For this `dp` function, the position of the pointer `i` is the "state", so we can add a memo to improve efficiency and avoid redundant computation of the same subproblems. The final solution code is as follows:

```java
class Solution {
    // use a hash set to quickly check existence
    HashSet<String> wordDict;
    // memo: -1 means not computed, 0 means it can't be formed, 1 means it can be formed
    int[] memo;

    // main function
    public boolean wordBreak(String s, List<String> wordDict) {
        // convert to a hash set to quickly check whether an element exists
        this.wordDict = new HashSet<>(wordDict);
        // initialize the memo to -1
        this.memo = new int[s.length()];
        Arrays.fill(memo, -1);
        return dp(s, 0);
    }

    // definition: whether s[i..] can be spelled out
    boolean dp(String s, int i) {
        // base case
        if (i == s.length()) {
            return true;
        }
        // prevent redundant computation
        if (memo[i] != -1) {
            return memo[i] == 0 ? false : true;
        }

        // traverse all the prefixes of s[i..]
        for (int len = 1; i + len <= s.length(); len++) {
            // see which prefixes exist in wordDict
            String prefix = s.substring(i, i + len);
            if (wordDict.contains(prefix)) {
                // found a word matching s[i..i+len)
                // as long as s[i+len..] can be spelled out, s[i..] can be spelled out
                boolean subProblem = dp(s, i + len);
                if (subProblem == true) {
                    memo[i] = 1;
                    return true;
                }
            }
        }
        // s[i..] can't be spelled out
        memo[i] = 0;
        return false;
    }
}
```

> [!TIP]
> Notice that when computing `prefix`, we directly call the substring function provided by the programming language, and its time complexity is $O(N)$. It's not hard to see that the start index of the substring is the fixed `i` and the end index is the increasing `j`, so we can maintain the `prefix` substring manually, avoid calling the substring function, and improve efficiency further. I'll leave this small optimization to you.


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/word-break/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌈 Code Visualization 🌈</strong>
</summary>
</details>
</a>
<hr/>

This solution passes all the test cases. Let's compute its time complexity according to [A Practical Guide to Time and Space Complexity Analysis](https://labuladong.online/algo/essential-technique/complexity-analysis/):

With the help of the memo, the repeated nodes in the recursion tree are eliminated, so the number of recursive calls drops from exponential to the number of states, $O(N)$. The complexity of the function itself is still $O(N^2)$, so the total time complexity is $O(N^3)$, a big improvement over backtracking.

## Word Break II

With the previous problem as groundwork, LeetCode problem 140, "Word Break II", is much easier. First look at the problem:

<Problem slug="word-break-ii" />

Compared with the previous problem, this one doesn't just ask whether `s` can be spelled out, but also how. In fact, a slight change to the previous solution is enough to solve it.

### The traversal approach (backtracking)

The backtracking algorithm in the previous problem maintains a `found` variable and stops traversing the backtracking tree as soon as one way of concatenating is found. In this problem, we don't stop early, and instead collect all the valid ways of concatenating to get the answer:

```java
class Solution {
    // record the result
    List<String> res = new LinkedList<>();
    // record the path of the backtracking algorithm
    LinkedList<String> track = new LinkedList<>();
    List<String> wordDict;

    // main function
    public List<String> wordBreak(String s, List<String> wordDict) {
        this.wordDict = wordDict;
        // run the backtracking algorithm to enumerate all possible combinations
        backtrack(s, 0);
        return res;
    }

    // backtracking framework
    void backtrack(String s, int i) {
        // base case
        if (i == s.length()) {
            // found a valid combination that spells out the whole s, convert it to a string
            res.add(String.join(" ", track));
            return;
        }

        // backtracking framework
        for (String word : wordDict) {
            // see which word can match a prefix of s[i..]
            int len = word.length();
            if (i + len <= s.length()
                && s.substring(i, i + len).equals(word)) {
                // found a word matching s[i..i+len)
                // make a choice
                track.addLast(word);
                // enter the next level of the backtracking tree and continue matching s[i+len..]
                backtrack(s, i + len);
                // undo the choice
                track.removeLast();
            }
        }
    }
}
```

The time complexity of this solution is similar to the previous problem, still $O(2^N * MN)$. But because the data size in this problem is small, it can pass all the test cases.

### Can we optimize with the postorder position?

As before, this solution still has room for optimization. It's the same situation again:

![](https://labuladong.online/algo/images/word-break/3.jpeg)

Repeated subtrees still cause unnecessary repeated traversal, and we can still optimize with a memo: cache the cutting results of the substring `"aab"` in the memo to avoid traversing the same subtree again.

But it's not easy to add a memo to the backtracking algorithm, because its `track` variable only maintains the path from the root node to the current node, and doesn't record any information about the subtrees.

So to eliminate overlapping subproblems in this kind of problem, you generally use the divide and conquer approach and update the memo with the function's return value.

### The divide and conquer approach (dynamic programming)

This problem can also be solved with the divide and conquer thinking mode. Just slightly modify the `dp` function from the previous problem:

```java
class Solution {
    HashSet<String> wordDict;
    // memo
    List<String>[] memo;

    public List<String> wordBreak(String s, List<String> wordDict) {
        this.wordDict = new HashSet<>(wordDict);
        memo = new List[s.length()];
        return dp(s, 0);
    }

    // definition: returns all the possible ways to form s[i..] with wordDict
    List<String> dp(String s, int i) {
        List<String> res = new LinkedList<>();
        if (i == s.length()) {
            res.add("");
            return res;
        }
        // prevent redundant computation
        if (memo[i] != null) {
            return memo[i];
        }
        
        // traverse all the prefixes of s[i..]
        for (int len = 1; i + len <= s.length(); len++) {
            // see which prefixes exist in wordDict
            String prefix = s.substring(i, i + len);
            if (wordDict.contains(prefix)) {
                // found a word matching s[i..i+len)
                List<String> subProblem = dp(s, i + len);
                // all the combinations that form s[i+len..], with prefix added, 
                // are all the combinations that form s[i]
                for (String sub : subProblem) {
                    if (sub.isEmpty()) {
                        // prevent extra spaces
                        res.add(prefix);
                    } else {
                        res.add(prefix + " " + sub);
                    }
                }
            }
        }
        // store in the memo
        memo[i] = res;
        
        return res;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/word-break-ii/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🎃 Code Visualization 🎃</strong>
</summary>
</details>
</a>
<hr/>

This solution still uses a memo to eliminate overlapping subproblems, so the number of recursive calls of the `dp` function is reduced to $O(N)$. But the time complexity of the `dp` function itself goes up, because `subProblem` is a list of subsets whose length is exponential.

On top of that, string concatenation is not very efficient, and the memo consumes space to store the results of all the subproblems. So in Big O terms, the time complexity of this algorithm is no lower than backtracking, and is still exponential. But this solution does eliminate overlapping subproblems, so it is somewhat smarter than backtracking.

To sum up, for permutation and combination problems we generally use backtracking to "traverse" the backtracking tree, rather than the "divide and conquer" approach, because storing the results of the subproblems takes a lot of time and space. Except in extreme cases with a large number of overlapping subproblems, it's not worth it.

That's all for this article. I hope it gives you a deeper understanding of the backtracking approach and the divide and conquer approach.





**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)