# Sliding Window Algorithm Code Template



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [3. Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | [3. Longest Substring Without Repeating Characters](https://leetcode.cn/problems/longest-substring-without-repeating-characters/) | 🟠 |
| [438. Find All Anagrams in a String](https://leetcode.com/problems/find-all-anagrams-in-a-string/) | [438. Find All Anagrams in a String](https://leetcode.cn/problems/find-all-anagrams-in-a-string/) | 🟠 |
| [567. Permutation in String](https://leetcode.com/problems/permutation-in-string/) | [567. Permutation in String](https://leetcode.cn/problems/permutation-in-string/) | 🟠 |
| [76. Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) | [76. Minimum Window Substring](https://leetcode.cn/problems/minimum-window-substring/) | 🔴 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Array Basics](https://labuladong.online/algo/data-structure-basic/array-basic/)

For the use of fast and slow pointers and left and right pointers, see the earlier article [Summary of Two Pointer Techniques](https://labuladong.online/algo/essential-technique/array-two-pointers-summary/). This article deals with the hardest kind of two-pointer technique to master: the sliding window technique. I will summarize a framework that lets you write the correct solution even with your eyes closed.

## Overview of the Sliding Window Framework

**The sliding window technique is mainly used to solve subarray problems, such as finding the longest/shortest subarray that meets a certain condition**.

With brute force, you need nested for loops like this to enumerate all the subarrays, with time complexity $O(N^2)$:





```java
for (int i = 0; i < nums.length; i++) {
    for (int j = i; j < nums.length; j++) {
        // nums[i, j] is a subarray
    }
}
```



The idea of the sliding window technique is not hard either: maintain a window, keep sliding it, and update the answer. The rough logic of the algorithm is as follows:





```java
int left = 0, right = 0;

while (right < nums.size()) {
    // expand the window
    window.addLast(nums[right]);
    right++;
    
    while (window needs shrink) {
        // shrink the window
        window.removeFirst(nums[left]);
        left++;
    }
}
```



Code written with the sliding window framework has time complexity $O(N)$, which is more efficient than the brute-force solution with nested for loops.

::: info Why is it $O(N)$?

Some readers will surely ask: doesn't your sliding window framework also use a nested while loop? Why is the complexity $O(N)$?

Simply put, the pointers `left, right` never go back (their values only increase, never decrease), so each element in the string/array enters the window only once and is then removed from the window only once. No element enters and leaves the window multiple times, so the time complexity of the algorithm is proportional to the length of the string/array.

In contrast, in the brute-force solution with nested for loops, `j` does go back, so some elements enter and leave the window multiple times, and that's why the time complexity is $O(N^2)$.

In [A Practical Guide to Time and Space Complexity Analysis](https://labuladong.online/algo/essential-technique/complexity-analysis/) I explain in detail how to estimate time and space complexity in theory, so I won't expand on it here.

:::

::: info Why can a sliding window enumerate subarrays in $O(N)$ time?

This question itself is wrong. **A sliding window cannot enumerate all substrings**. To enumerate all substrings, you must use the nested for loops.

However, for some problems, you don't need to enumerate all substrings to find the answer. The sliding window is an algorithm template for exactly this scenario, helping you prune and optimize the enumeration process and avoid redundant computation.

So in [The Essence of Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/) I put the sliding window algorithm in the category of "how to enumerate smartly".

:::

Actually, what troubles people is not the idea of the algorithm, but all kinds of details. For example, how to add new elements to the window, how to shrink the window, and at which stage of the sliding to update the result. Even if you understand these details, the code is still prone to bugs, and you don't know how to find them, which is really quite annoying.

**So today I will write a code framework for the sliding window algorithm, and I have even marked for you where to print debug output. When you run into related problems later, just write out the following framework from memory and change three places, and it's guaranteed to have no bugs**.

Since most of the example problems in this article are about substrings, and a string is really just an array, I set the input to be a string. When you solve problems, just adapt it to the specific problem:

```java
// pseudocode framework of the sliding window algorithm
void slidingWindow(String s) {
    // use a suitable data structure to record the data in the window, adapting to the specific scenario
    // for example, to record the number of occurrences of elements in the window, use a map
    // to record the sum of the elements in the window, just an int is enough
    Object window = ...
    
    int left = 0, right = 0;
    while (right < s.length()) {
        // c is the character that will enter the window
        char c = s[right];
        window.add(c)
        // expand the window
        right++;
        // perform a series of updates to the data in the window
        ...

        // *** position for debug output ***
        // note: do not print in the final solution code
        // because IO operations are time-consuming and may cause a timeout
        printf("window: [%d, %d)\n", left, right);
        // ***********************

        // check whether the left side of the window should shrink
        while (left < right && window needs shrink) {
            // d is the character that will leave the window
            char d = s[left];
            window.remove(d)
            // shrink the window
            left++;
            // perform a series of updates to the data in the window
            ...
        }
    }
}
```

**The two places marked `...` in the framework are where the window data is updated. In a specific problem, what you need to do is fill in the code logic there**. Moreover, the operations at these two `...` are the updates for expanding and shrinking the window respectively, and you will see later that they are completely symmetrical.

As an aside, some readers commented on my framework that hash tables are slow and it would be better to use arrays instead; others like to write very short code and say that mine is too redundant and not fast enough. My opinion is that algorithms are mainly judged by time complexity, and it's enough to make sure your time complexity is optimal. As for the running speed on LeetCode, that is a bit of black magic. As long as it's not outrageously slow, it's fine, and it's simply not worth optimizing at the compilation level. Don't put the cart before the horse...

Besides, the focus of my algorithm tutorials is on algorithmic thinking. First get to the point where you can apply framework thinking freely, and then modify the code however you like. I guarantee you'll get it right no matter how you write it.

Back to the topic. Below we go straight to four LeetCode problems to apply this framework. The first one will be explained in detail, and the remaining ones can be solved with your eyes closed.







## 1. Minimum Window Substring

Let's first look at LeetCode problem 76 "Minimum Window Substring", difficulty Hard:

<Problem slug="minimum-window-substring" />

That is, find a substring in `S` (source) that contains all the letters of `T` (target), and this substring must be the shortest among all possible substrings.

If we use brute force, the code looks roughly like this:





```java
for (int i = 0; i < s.length(); i++)
    for (int j = i + 1; j < s.length(); j++)
        if s[i:j] contains all letters of t:
            update the answer
```



The idea is very direct, but obviously the complexity of this algorithm is greater than O(N^2), which is not good.

**The idea of the sliding window algorithm is as follows**:

1. We use the left and right pointer technique of two pointers on the string `S`, initialize `left = right = 0`, and call the **left-closed, right-open** index interval `[left, right)` a "window".

::: tip Why a "left-closed, right-open" interval

**In theory you can design an interval that is open on both ends or closed on both ends, but a left-closed, right-open interval is the most convenient to handle**.

Because this way, when `left = right = 0` is initialized, the interval `[0, 0)` contains no elements, but as soon as `right` moves right (expands) by one, the interval `[0, 1)` contains one element, `0`.

If you make the interval open on both ends, then after `right` moves right by one, the open interval `(0, 1)` still contains no elements; if you make the interval closed on both ends, then the initial interval `[0, 0]` already contains one element. Both cases bring unnecessary trouble to boundary handling.

:::

2. We first keep increasing the `right` pointer to expand the window `[left, right)`, until the string in the window meets the requirement (contains all the characters of `T`).

3. At this point, we stop increasing `right`, and instead keep increasing the `left` pointer to shrink the window `[left, right)`, until the string in the window no longer meets the requirement (no longer contains all the characters of `T`). At the same time, each time `left` is increased, we need to update the result.

4. Repeat steps 2 and 3 until `right` reaches the end of the string `S`.

This idea is not hard either. **Step 2 is like looking for a "feasible solution", and step 3 optimizes this "feasible solution" to finally find the optimal solution**, that is, the shortest covering substring. The left and right pointers take turns moving forward, and the window grows and shrinks, just like a caterpillar stretching and contracting, constantly sliding to the right. This is where the name "sliding window" comes from.







Let's use some figures to understand it. `needs` and `window` act as counters, recording respectively the number of occurrences of the characters in `T` and the number of occurrences of the corresponding characters in the "window".

Initial state:

![](https://labuladong.online/algo/images/slidingwindow/1.png)

Increase `right` until the window `[left, right)` contains all the characters of `T`:

![](https://labuladong.online/algo/images/slidingwindow/2.png)

Now start increasing `left` to shrink the window `[left, right)`:

![](https://labuladong.online/algo/images/slidingwindow/3.png)

Until the string in the window no longer meets the requirement, at which point `left` stops moving:

![](https://labuladong.online/algo/images/slidingwindow/4.png)

Then repeat the process above, first moving `right`, then moving `left`... until the `right` pointer reaches the end of the string `S`, and the algorithm ends.

If you can understand the process above, congratulations, you have fully mastered the idea of the sliding window algorithm. **Now let's see how to use this sliding window code framework**:

First, initialize two hash tables, `window` and `need`, to record the characters in the window and the characters that need to be collected:





```java
// record the number of occurrences of characters in window
HashMap<Character, Integer> window = new HashMap<>();
// record the required number of occurrences of characters
HashMap<Character, Integer> need = new HashMap<>();
for (int i = 0; i < t.length(); i++) {
    char c = t.charAt(i);
    need.put(c, need.getOrDefault(c, 0) + 1);
}
```



Then, use the `left` and `right` variables to initialize the two ends of the window. Don't forget that the interval `[left, right)` is left-closed and right-open, so initially the window contains no elements:





```java
int left = 0, right = 0;
int valid = 0;
while (right < s.length()) {
    // c is the character that will enter the window
    char c = s.charAt(right);
    // move the window to the right
    right++;
    // perform a series of updates to the data in the window
    ...
}
```



**The `valid` variable is the number of characters in the window that satisfy the `need` condition**. If `valid` equals `need.size`, the window has met the condition and completely covers the string `T`.

**Now start applying the template. You only need to think about the following questions**:

1. When should `right` be moved to expand the window? When a character is added to the window, which data should be updated?

2. When should the window stop expanding and start moving `left` to shrink? When a character is removed from the window, which data should be updated?

3. Should the result we want be updated when expanding the window or when shrinking it?

If a character enters the window, the `window` counter should be increased; if a character is about to leave the window, the `window` counter should be decreased; when `valid` satisfies `need`, the window should shrink; and the final result should be updated while shrinking the window.

Here is the complete code:

```java
class Solution {
    public String minWindow(String s, String t) {
        Map<Character, Integer> need = new HashMap<>();
        Map<Character, Integer> window = new HashMap<>();
        for (char c : t.toCharArray()) {
            need.put(c, need.getOrDefault(c, 0) + 1);
        }

        int left = 0, right = 0;
        int valid = 0;
        // record the start index and length of the minimum covering substring
        int start = 0, len = Integer.MAX_VALUE;
        while (right < s.length()) {
            // c is the character that will enter the window
            char c = s.charAt(right);
            // expand the window
            right++;
            // perform a series of updates to the data in the window
            if (need.containsKey(c)) {
                window.put(c, window.getOrDefault(c, 0) + 1);
                if (window.get(c).equals(need.get(c)))
                    valid++;
            }

            // check whether the left side of the window should shrink
            while (valid == need.size()) {
                // update the minimum covering substring here
                if (right - left < len) {
                    start = left;
                    len = right - left;
                }
                // d is the character that will leave the window
                char d = s.charAt(left);
                // shrink the window
                left++;
                // perform a series of updates to the data in the window
                if (need.containsKey(d)) {
                    if (window.get(d).equals(need.get(d)))
                        valid--;
                    window.put(d, window.get(d) - 1);
                }                    
            }
        }
        // return the minimum covering substring
        return len == Integer.MAX_VALUE ? "" : s.substring(start, start + len);
    }
}
```

<visual slug='minimum-window-substring' >

You can open the visualization panel below and click the line <code type="click">while (right < s.length)</code> multiple times to see the sliding process of the window `[left, right)`:

</visual>

::: warning Note for readers using Java

Be especially careful when comparing Java wrapper classes. Types such as `Integer` and `String` should be compared for equality with the `equals` method, not directly with `==`, otherwise errors will occur. So when updating data while shrinking the window, you cannot directly write `window.get(d) == need.get(d)`, but must use `window.get(d).equals(need.get(d))`. The same applies to the code of the later problems.

:::

In the code above, when we find that the count of some character in `window` satisfies what `need` requires, we update `valid` to indicate that one more character has met the requirement. Also, you can see that the two update operations on the window data are completely symmetrical.

When `valid == need.size()`, all the characters in `T` have been covered and we have a feasible covering substring. Now we should start shrinking the window in order to get the "minimum covering substring".

While moving `left` to shrink the window, the characters in the window are all feasible solutions, so the minimum covering substring should be updated during the shrinking stage, so as to find the shortest final result among the feasible solutions.

By now you should fully understand this framework. The sliding window algorithm is not hard, it's just that the details are really annoying. **From now on, whenever you encounter a sliding window algorithm, just write the code following this framework. It's guaranteed bug-free and saves you trouble**.

Now let's directly use this framework to solve a few problems. You will basically see the idea at a glance.







## 2. Permutation in String

This is LeetCode problem 567 "Permutation in String", difficulty Medium:

<Problem slug="permutation-in-string" />

Note that the input `s1` may contain duplicate characters, so this problem is not that easy.

This kind of problem is clearly a sliding window problem. **It's equivalent to giving you an `S` and a `T`, and asking whether there is a substring of `S` that contains all the characters of `T` and no other characters**?

First, copy and paste the earlier framework code, then answer the questions raised above, and you can write the solution to this problem:

```java
class Solution {
    // check whether s contains a permutation of t
    public boolean checkInclusion(String t, String s) {
        Map<Character, Integer> need = new HashMap<>();
        Map<Character, Integer> window = new HashMap<>();
        for (char c : t.toCharArray()) {
            need.put(c, need.getOrDefault(c, 0) + 1);
        }

        int left = 0, right = 0;
        int valid = 0;
        while (right < s.length()) {
            char c = s.charAt(right);
            right++;
            // perform a series of updates to the data in the window
            if (need.containsKey(c)) {
                window.put(c, window.getOrDefault(c, 0) + 1);
                if (window.get(c).intValue() == need.get(c).intValue())
                    valid++;
            }

            // check whether the left side of the window should shrink
            while (right - left >= t.length()) {
                // check here whether a valid substring has been found
                if (valid == need.size())
                    return true;
                char d = s.charAt(left);
                left++;
                // perform a series of updates to the data in the window
                if (need.containsKey(d)) {
                    if (window.get(d).intValue() == need.get(d).intValue())
                        valid--;
                    window.put(d, window.get(d) - 1);
                }
            }
        }
        // no substring meeting the condition was found
        return false;
    }
}
```

<visual slug='permutation-in-string' >

You can open the visualization panel below and click the line <code type="click">while (right < s.length)</code> multiple times to see the sliding process of the fixed-length window:

</visual>

The solution code for this problem is basically the same as for the minimum covering substring. Only a few places need to change:

1. In this problem, the time to move `left` and shrink the window is when the window size is greater than `t.length()`, because for a permutation, obviously the lengths should be the same.

2. When `valid == need.size()`, the window contains a valid permutation, so return `true` immediately.

As for how to handle expanding and shrinking the window, it is exactly the same as for the minimum covering substring.

> [!NOTE]
> Since in this problem `[left, right)` actually maintains a **fixed-length** window of length `t.length()`, and a fixed-length window only removes one character each time it slides forward, you can change the inner while to an if, and the effect is the same.







## 3. Find All Anagrams

This is LeetCode problem 438 "Find All Anagrams in a String", difficulty Medium:

<Problem slug="find-all-anagrams-in-a-string" />

Heh, aren't these so-called anagrams just permutations? Do they think a fancier name can fool people? **It's equivalent to this: given a string `S` and a string `T`, find all permutations of `T` in `S` and return their start indexes**.

Just write out the framework from memory, answer the 4 questions discussed above, and you can solve this problem:

```java
class Solution {
    public List<Integer> findAnagrams(String s, String t) {
        Map<Character, Integer> need = new HashMap<>();
        Map<Character, Integer> window = new HashMap<>();
        for (char c : t.toCharArray()) {
            need.put(c, need.getOrDefault(c, 0) + 1);
        }

        int left = 0, right = 0;
        int valid = 0;
        // record the result
        List<Integer> res = new ArrayList<>();
        while (right < s.length()) {
            char c = s.charAt(right);
            right++;
            // perform a series of updates to the data in the window
            if (need.containsKey(c)) {
                window.put(c, window.getOrDefault(c, 0) + 1);
                if (window.get(c).equals(need.get(c))) {
                    valid++;
                }
            }
            // check whether the left side of the window should shrink
            while (right - left >= t.length()) {
                // when the window meets the condition, add the start index to res
                if (valid == need.size())
                    res.add(left);
                char d = s.charAt(left);
                left++;
                // perform a series of updates to the data in the window
                if (need.containsKey(d)) {
                    if (window.get(d).equals(need.get(d))) {
                        valid--;
                    }
                    window.put(d, window.get(d) - 1);
                }
            }
        }
        return res;
    }
}
```

It's the same as finding a permutation of a string, except that after finding a valid anagram (permutation), you add its start index to `res`.

<visual slug='find-all-anagrams-in-a-string' >

You can open the visualization panel below and click the line <code type="click">while (right < s.length)</code> multiple times to see the sliding process of the fixed-length window:

</visual>

## 4. Longest Substring Without Repeating Characters

This is LeetCode problem 3 "Longest Substring Without Repeating Characters", difficulty Medium:

<Problem slug="longest-substring-without-repeating-characters" />

This problem finally has something new, and the answer doesn't come straight out of the framework. But it's actually simpler, and you just need to modify the framework slightly:

```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        Map<Character, Integer> window = new HashMap<>();
        int left = 0, right = 0;
        // record the result
        int res = 0;
        while (right < s.length()) {
            char c = s.charAt(right);
            right++;
            // perform a series of updates to the data in the window
            window.put(c, window.getOrDefault(c, 0) + 1);
            // check whether the left side of the window should shrink
            while (window.get(c) > 1) {
                char d = s.charAt(left);
                left++;
                // perform a series of updates to the data in the window
                window.put(d, window.get(d) - 1);
            }
            // update the answer here
            res = Math.max(res, right - left);
        }
        return res;
    }
}
```

<visual slug='longest-substring-without-repeating-characters' >

You can open the visualization panel below and click the line <code type="click">while (right < s.length)</code> multiple times to see how the window slides and updates the answer:

</visual>

This one is simpler: even `need` and `valid` are not needed, and updating the data in the window only requires updating the counter `window`.

When `window[c]` is greater than 1, there are duplicate characters in the window, which doesn't meet the condition, so it's time to move `left` to shrink the window.

The only thing to note is: where should the result `res` be updated? We want the longest substring without repeating characters, so at which stage can we guarantee that the string in the window has no duplicates?

This is different from before: `res` should be updated after the window has finished shrinking, because the while condition for shrinking is that duplicate elements exist. In other words, after the shrinking is done, the window is guaranteed to have no duplicates.

OK, that's it for the sliding window algorithm template. I hope you can understand the idea behind it, memorize the template and master it thoroughly. To recap, when you encounter a subarray/substring problem, as long as you can answer the following questions, you can use the sliding window algorithm:

1. When should the window be expanded?

2. When should the window be shrunk?

3. When should the answer be updated?

In [Classic Sliding Window Exercises](https://labuladong.online/algo/problem-set/sliding-window/) I list more classic exercises that use this way of thinking, aiming to strengthen your understanding and memory of the algorithm. After that you'll never be afraid of substring and subarray problems again.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [[Practice] Classic Prefix Sum Exercises](https://labuladong.online/algo/problem-set/perfix-sum/)
 - [[Practice] Generic Implementation of the Monotonic Queue and Classic Exercises](https://labuladong.online/algo/problem-set/monotonic-queue/)
 - [[Practice] Classic Sliding Window Exercises](https://labuladong.online/algo/problem-set/sliding-window/)
 - [Dynamic Programming Design: Maximum Subarray](https://labuladong.online/algo/dynamic-programming/maximum-subarray/)
 - [Monotonic Queue for Sliding Window Problems](https://labuladong.online/algo/data-structure/monotonic-queue/)
 - [Two Pointer Techniques for Seven Array Problems](https://labuladong.online/algo/essential-technique/array-two-pointers-summary/)
 - [The Framework Thinking for Learning Data Structures and Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/)
 - [Extension: Merge Sort Explained, with Applications](https://labuladong.online/algo/practice-in-action/merge-sort/)
 - [Sliding Window Extension: Rabin Karp String Matching Algorithm](https://labuladong.online/algo/practice-in-action/rabinkarp/)
 - [Circular Array Technique](https://labuladong.online/algo/data-structure-basic/cycle-array/)
 - [Key Points and Pitfalls of Practicing Algorithms](https://labuladong.online/algo/intro/how-to-learn-algorithms/)
 - [A Practical Guide to Time and Space Complexity Analysis](https://labuladong.online/algo/essential-technique/complexity-analysis/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [1004. Max Consecutive Ones III](https://leetcode.com/problems/max-consecutive-ones-iii/?show=1) | [1004. Max Consecutive Ones III](https://leetcode.cn/problems/max-consecutive-ones-iii/?show=1) | 🟠 |
| [1438. Longest Continuous Subarray With Absolute Diff Less Than or Equal to Limit](https://leetcode.com/problems/longest-continuous-subarray-with-absolute-diff-less-than-or-equal-to-limit/?show=1) | [1438. Longest Continuous Subarray With Absolute Diff Less Than or Equal to Limit](https://leetcode.cn/problems/longest-continuous-subarray-with-absolute-diff-less-than-or-equal-to-limit/?show=1) | 🟠 |
| [1658. Minimum Operations to Reduce X to Zero](https://leetcode.com/problems/minimum-operations-to-reduce-x-to-zero/?show=1) | [1658. Minimum Operations to Reduce X to Zero](https://leetcode.cn/problems/minimum-operations-to-reduce-x-to-zero/?show=1) | 🟠 |
| [209. Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/?show=1) | [209. Minimum Size Subarray Sum](https://leetcode.cn/problems/minimum-size-subarray-sum/?show=1) | 🟠 |
| [219. Contains Duplicate II](https://leetcode.com/problems/contains-duplicate-ii/?show=1) | [219. Contains Duplicate II](https://leetcode.cn/problems/contains-duplicate-ii/?show=1) | 🟢 |
| [220. Contains Duplicate III](https://leetcode.com/problems/contains-duplicate-iii/?show=1) | [220. Contains Duplicate III](https://leetcode.cn/problems/contains-duplicate-iii/?show=1) | 🔴 |
| [340. Longest Substring with At Most K Distinct Characters](https://leetcode.com/problems/longest-substring-with-at-most-k-distinct-characters/?show=1)🔒 | [340. Longest Substring with At Most K Distinct Characters](https://leetcode.cn/problems/longest-substring-with-at-most-k-distinct-characters/?show=1)🔒 | 🟠 |
| [395. Longest Substring with At Least K Repeating Characters](https://leetcode.com/problems/longest-substring-with-at-least-k-repeating-characters/?show=1) | [395. Longest Substring with At Least K Repeating Characters](https://leetcode.cn/problems/longest-substring-with-at-least-k-repeating-characters/?show=1) | 🟠 |
| [424. Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/?show=1) | [424. Longest Repeating Character Replacement](https://leetcode.cn/problems/longest-repeating-character-replacement/?show=1) | 🟠 |
| [560. Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/?show=1) | [560. Subarray Sum Equals K](https://leetcode.cn/problems/subarray-sum-equals-k/?show=1) | 🟠 |
| [713. Subarray Product Less Than K](https://leetcode.com/problems/subarray-product-less-than-k/?show=1) | [713. Subarray Product Less Than K](https://leetcode.cn/problems/subarray-product-less-than-k/?show=1) | 🟠 |
| [862. Shortest Subarray with Sum at Least K](https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k/?show=1) | [862. Shortest Subarray with Sum at Least K](https://leetcode.cn/problems/shortest-subarray-with-sum-at-least-k/?show=1) | 🔴 |
| - | [Sword Offer 48. Longest Substring Without Repeating Characters](https://leetcode.cn/problems/zui-chang-bu-han-zhong-fu-zi-fu-de-zi-zi-fu-chuan-lcof/?show=1) | 🟠 |
| - | [Sword Offer 57 - II. Continuous Positive Number Sequences with Sum s](https://leetcode.cn/problems/he-wei-sde-lian-xu-zheng-shu-xu-lie-lcof/?show=1) | 🟢 |
| - | [Sword Offer II 008. Minimum Size Subarray with Sum Greater Than or Equal to target](https://leetcode.cn/problems/2VG8Kg/?show=1) | 🟠 |
| - | [Sword Offer II 009. Subarray Product Less Than K](https://leetcode.cn/problems/ZVAVXX/?show=1) | 🟠 |
| - | [Sword Offer II 010. Subarray Sum Equals K](https://leetcode.cn/problems/QTMn0o/?show=1) | 🟠 |
| - | [Sword Offer II 014. Permutation in String](https://leetcode.cn/problems/MPnaiL/?show=1) | 🟠 |
| - | [Sword Offer II 015. Find All Anagrams in a String](https://leetcode.cn/problems/VabMRr/?show=1) | 🟠 |
| - | [Sword Offer II 016. Longest Substring Without Repeating Characters](https://leetcode.cn/problems/wtcaE1/?show=1) | 🟠 |
| - | [Sword Offer II 017. Minimum Window Substring](https://leetcode.cn/problems/M1oyTv/?show=1) | 🔴 |
| - | [Sword Offer II 057. Contains Duplicate with Value and Index Differences in a Given Range](https://leetcode.cn/problems/7WqeDu/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)