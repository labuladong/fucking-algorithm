# How to Find the Missing and Duplicate Elements at the Same Time



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [645. Set Mismatch](https://leetcode.com/problems/set-mismatch/) | [645. Set Mismatch](https://leetcode.cn/problems/set-mismatch/) | 🟢 |

**-----------**



Today let's talk about a problem that looks simple but is very clever: finding the missing and duplicate elements. An earlier article, [Common Bit Operations](https://labuladong.online/algo/frequency-interview/bitwise-operation/), covered a similar problem, but the technique used this time is different.

This is LeetCode problem 645 "Set Mismatch". Let me describe it:

You are given an array `nums` of length `N`, which originally contained the `N` elements `[1..N]`, unordered. But now something has gone wrong: one element in `nums` is duplicated, which in turn causes another element to be missing. Write an algorithm to find the values of the duplicate element and the missing element in `nums`.

```java
// return two numbers, namely {dup, missing}
int[] findErrorNums(int[] nums);
```

For example, given the input `nums = [1,2,2,4]`, the algorithm returns `[2,3]`.

This problem is actually easy to solve: first traverse the array once and use a hash table to record how many times each number appears, then traverse `[1..N]` once to see which element is duplicated and which doesn't appear, and that's it.

But the problem is that this conventional solution needs a hash table, i.e. O(N) space. Look at how convenient the given conditions are: among the numbers in `[1..N]`, exactly one is duplicated and one is missing. **When something is this unusual, there must be a trick to it**, right?

Traversing the array in O(N) time is unavoidable, so let's think about how to reduce the space complexity. Can we find the duplicate and missing elements in O(1) space?







## Analysis

The characteristic of this problem is that there is a certain correspondence between each element and the array indices.

Let's modify the problem ourselves: **for now, change the elements in `nums` to `[0..N-1]`, so that each element corresponds exactly to an array index, which makes it easier to understand**.

If there were no duplicate or missing elements in `nums`, each element would correspond to a unique index, right?

The problem now is that one element is duplicated, which causes another to be missing. What happens then? **Two elements correspond to the same index, and one index has no element corresponding to it**.

So if I can somehow find the index that is mapped to twice, haven't I found the duplicate element? And if I find the index that no element corresponds to, haven't I found the missing element?

So how can we tell how many elements correspond to an index without using extra space? This is the ingenious part of the problem:

**Turn the element at each corresponding index negative to indicate that this index has been mapped to once**. The algorithm process is shown in the GIF below:

![](https://labuladong.online/algo/images/dupmissing/1.gif)

If the duplicate element `4` appears, the intuitive result is that the element at index `4` is already negative:

![](https://labuladong.online/algo/images/dupmissing/2.jpg)

For the missing element `3`, the intuitive result is that the element at index `3` is positive:

![](https://labuladong.online/algo/images/dupmissing/3.jpg)

We can translate this phenomenon into code:

```java
int[] findErrorNums(int[] nums) {
    int n = nums.length;
    int dup = -1;
    for (int i = 0; i < n; i++) {
        int index = Math.abs(nums[i]);
        // nums[index] less than 0 means it is visited again
        if (nums[index] < 0)
            dup = Math.abs(nums[i]);
        else
            nums[index] *= -1;
    }

    int missing = -1;
    for (int i = 0; i < n; i++)
        // nums[i] greater than 0 means it was not visited
        if (nums[i] > 0)
            missing = i;
    
    return new int[]{dup, missing};
}
```

This problem is basically solved. Don't forget that, to make the analysis easier, we assumed the elements were `[0..N-1]`, but the problem requires `[1..N]`, so we just need to change two places to get the answer to the original problem:

```java
class Solution {
    public int[] findErrorNums(int[] nums) {
        int n = nums.length;
        int dup = -1;
        for (int i = 0; i < n; i++) {
            // the elements now start from 1
            int index = Math.abs(nums[i]) - 1;
            if (nums[index] < 0)
                dup = Math.abs(nums[i]);
            else
                nums[index] *= -1;
        }

        int missing = -1;
        for (int i = 0; i < n; i++)
            if (nums[i] > 0)
                // convert the index to the element
                missing = i + 1;

        return new int[]{dup, missing};
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/set-mismatch/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🥳 Code Visualization 🥳</strong>
</summary>
</details>
</a>
<hr/>



In fact, there is a reason for the elements to start from 1, and they must start from a nonzero number. If the elements started from 0, the opposite of 0 is still 0, so if the number 0 were duplicated or missing, the algorithm could not tell whether 0 had been visited. Our earlier assumption was only meant to simplify the problem and make it easier to understand.

## Summary

For array problems like this, **the key point is that elements and indices appear in pairs, and the common methods are sorting, XOR, and mapping**.

The mapping idea is what we just analyzed: map each index to an element and use the sign to record whether an element has been mapped.

The sorting method is also easy to understand. For this problem, imagine that the elements are sorted in ascending order; if the element at an index doesn't match the index, we can find the duplicate and missing elements.

XOR is also commonly used, because of the XOR properties `a ^ a = 0, a ^ 0 = a`. If we XOR the indices and elements together, the paired indices and elements cancel out, and what is left is the duplicate or missing element. See the earlier article [Common Bit Operations](https://labuladong.online/algo/frequency-interview/bitwise-operation/), which introduced this method.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [[Practice] More Hash Table Exercises](https://labuladong.online/algo/problem-set/hash-table/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [442. Find All Duplicates in an Array](https://leetcode.com/problems/find-all-duplicates-in-an-array/?show=1) | [442. Find All Duplicates in an Array](https://leetcode.cn/problems/find-all-duplicates-in-an-array/?show=1) | 🟠 |
| [448. Find All Numbers Disappeared in an Array](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array/?show=1) | [448. Find All Numbers Disappeared in an Array](https://leetcode.cn/problems/find-all-numbers-disappeared-in-an-array/?show=1) | 🟢 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)