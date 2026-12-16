# How to Efficiently Solve the Trapping Rain Water Problem



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [11. Container With Most Water](https://leetcode.com/problems/container-with-most-water/) | [11. Container With Most Water](https://leetcode.cn/problems/container-with-most-water/) | 🟠 |
| [42. Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) | [42. Trapping Rain Water](https://leetcode.cn/problems/trapping-rain-water/) | 🔴 |

**-----------**




> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Two Pointer Techniques for Seven Array Problems](https://labuladong.online/algo/essential-technique/array-two-pointers-summary/)

LeetCode problem 42, "Trapping Rain Water", is quite interesting, and it appears in interviews fairly often. This article explains it, optimizing step by step.

First look at the problem:

<Problem slug="trapping-rain-water" />

An array represents a bar chart, and you are asked how much water this bar chart can hold at most.

```java
int trap(int[] height);
```

Below, going from simple to deep, I'll introduce the brute-force solution -> memo solution -> two-pointer solution, and solve this problem in O(N) time and O(1) space.

## 1. Core idea

> [!TIP]
> When doing algorithm problems, if you have no idea how to approach the question, try simplifying it. Think locally first, and write the simplest, crudest solution. That may give you a breakthrough, and after step-by-step optimization you may find the optimal solution.

Take this problem: don't consider how much water the whole bar chart can hold yet, and only consider how much water the single position `i` can hold.

![](https://labuladong.online/algo/images/rain-water/0.jpg)

It can hold 2 units of water, because the height of `height[i]` is 0 and at most 2 units of water fit here: 2-0=2.

Why can position `i` hold at most 2 units of water? Because the height the water column can reach at position `i` depends on the tallest bar to its left and the tallest bar to its right. We call the heights of these two bars `l_max` and `r_max` respectively. **The maximum height of the water column at position `i` is `min(l_max, r_max)`**.

In other words, the water that position `i` can hold is:





```python
water[i] = min(
    # the tallest bar on the left
    max(height[0..i]),  
    # the tallest bar on the right
    max(height[i..end]) 
) - height[i]
```

![](https://labuladong.online/algo/images/rain-water/1.jpg)

![](https://labuladong.online/algo/images/rain-water/2.jpg)



This is the core idea of the problem. We can write a simple brute-force algorithm:

```java
class Solution {
    public int trap(int[] height) {
        int n = height.length;
        int res = 0;
        for (int i = 1; i < n - 1; i++) {
            int l_max = 0, r_max = 0;
            // find the tallest bar on the right
            for (int j = i; j < n; j++)
                r_max = Math.max(r_max, height[j]);
            // find the tallest bar on the left
            for (int j = i; j >= 0; j--)
                l_max = Math.max(l_max, height[j]);
            // if this bar itself is the tallest,
            // l_max == r_max == height[i]
            res += Math.min(l_max, r_max) - height[i];
        }
        return res;
    }
}
```

This solution is very direct and crude, with time complexity O(N^2) and space complexity O(1). But this way of computing `r_max` and `l_max` is obviously very clumsy, traversing with a for loop every time. Can we optimize this process?

## 2. Memo optimization

Doesn't the brute-force solution compute `r_max` and `l_max` at every position `i`? Let's just compute all the results in advance instead of foolishly traversing every time, and won't that bring the time complexity down?

**We create two arrays, `r_max` and `l_max`, to serve as the memo. `l_max[i]` is the height of the tallest bar to the left of position `i`, and `r_max[i]` is the height of the tallest bar to the right of position `i`**. Compute these two arrays in advance to avoid repeated computation:

```java
class Solution {
    public int trap(int[] height) {
        if (height.length == 0) {
            return 0;
        }
        int n = height.length;
        int res = 0;
        // arrays serve as the memo
        int[] l_max = new int[n];
        int[] r_max = new int[n];
        // initialize the base case
        l_max[0] = height[0];
        r_max[n - 1] = height[n - 1];
        // compute l_max from left to right
        for (int i = 1; i < n; i++)
            l_max[i] = Math.max(height[i], l_max[i - 1]);
        // compute r_max from right to left
        for (int i = n - 2; i >= 0; i--)
            r_max[i] = Math.max(height[i], r_max[i + 1]);
        // compute the answer
        for (int i = 1; i < n - 1; i++)
            res += Math.min(l_max[i], r_max[i]) - height[i];
        return res;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/trapping-rain-water/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🎃 Code Visualization 🎃</strong>
</summary>
</details>
</a>
<hr/>



The idea of this optimization is much the same as the brute-force solution. It just avoids repeated computation and lowers the time complexity to O(N), which is already optimal, but the space complexity is O(N). Now let's look at a more ingenious solution that lowers the space complexity to O(1).

## 3. Two-pointer solution

> [!NOTE]
> This solution is here to broaden your thinking. Just take a look, and don't be too fixated on the optimal solution. For most people, in a real interview/written test, it's enough to tackle the problem with plain methods and write the solution above. It uses some extra space, but it will generally pass on the judging platform.
> 
> Unless it can't pass all the test cases, and you still have time left after finishing the other problems, there's no hurry to spend time optimizing the solution above.

The idea of this solution is exactly the same, but the implementation is very clever. This time we don't compute in advance with a memo, but use two pointers to **compute as we go**, which saves space.

First, look at part of the code:

```java
int trap(int[] height) {
    int left = 0, right = height.length - 1;
    int l_max = 0, r_max = 0;
    
    while (left < right) {
        l_max = Math.max(l_max, height[left]);
        r_max = Math.max(r_max, height[right]);
        // what do l_max and r_max represent at this point?
        left++; right--;
    }
}
```

In this part of the code, what do `l_max` and `r_max` represent?

It's easy to understand: **`l_max` is the height of the tallest bar in `height[0..left]`, and `r_max` is the height of the tallest bar in `height[right..end]`**.

With this clear, go straight to the solution:

```java
class Solution {
    public int trap(int[] height) {
        int left = 0, right = height.length - 1;
        int l_max = 0, r_max = 0;

        int res = 0;
        while (left < right) {
            l_max = Math.max(l_max, height[left]);
            r_max = Math.max(r_max, height[right]);

            // res += min(l_max, r_max) - height[i]
            if (l_max < r_max) {
                res += l_max - height[left];
                left++;
            } else {
                res += r_max - height[right];
                right--;
            }
        }
        return res;
    }
}
```

You see, the core idea is exactly the same as before, old wine in a new bottle. But careful readers may notice a difference in the details of this solution:

In the earlier memo solution, `l_max[i]` and `r_max[i]` are the heights of the tallest bars in `height[0..i]` and `height[i..end]` respectively.

```java
res += Math.min(l_max[i], r_max[i]) - height[i];
```

![](https://labuladong.online/algo/images/rain-water/3.jpg)

But in the two-pointer solution, `l_max` and `r_max` are the heights of the tallest bars in `height[0..left]` and `height[right..end]`. Take this code for example:

```java
if (l_max < r_max) {
    res += l_max - height[left];
    left++; 
} 
```

![](https://labuladong.online/algo/images/rain-water/4.jpg)

At this point `l_max` is the tallest bar to the left of the `left` pointer, but `r_max` is not necessarily the tallest bar to the right of the `left` pointer. Can this really give the correct answer?

Think about it this way: we only care about `min(l_max, r_max)`. **In the situation in the figure above, we already know that `l_max < r_max`. Whether this `r_max` is the largest on the right doesn't matter. What matters is that the water `height[i]` can hold depends only on its difference from the lower `l_max`**:

![](https://labuladong.online/algo/images/rain-water/5.jpg)

With this, the rain water problem is solved.

## Extension: Container With Most Water

Now let's look at a problem that is very similar to the rain water problem, LeetCode problem 11, "Container With Most Water":





<Problem slug="container-with-most-water" />

```java
// The function signature is as follows
int maxArea(int[] height);
```

This problem is very similar to the rain water problem. The idea above applies completely, and it's even simpler. The difference between the two problems is:

**The rain water problem gives something like a histogram, where each x-coordinate has a width, while in this problem each x-coordinate is a vertical line with no width**.

We discussed `l_max` and `r_max` at length earlier, all to compute how much water `height[i]` can hold. In this problem `height[i]` has no width, so naturally things are much easier.

For example, in the rain water problem, if you know the heights `height[left]` and `height[right]`, can you compute how much water fits between `left` and `right`?

No, because you don't know how much water each bar between `left` and `right` can hold. You have to compute it from the `l_max` and `r_max` of each bar.

Conversely, in this problem, if you know the heights `height[left]` and `height[right]`, can you compute how much water fits between `left` and `right`?

Yes, because the vertical lines in this problem have no width, so the water that fits between `left` and `right` is:

```python
min(height[left], height[right]) * (right - left)
```

As in the rain water problem, the height is determined by the smaller of `height[left]` and `height[right]`.

The way to solve this problem is again the two-pointer technique:

**Use two pointers, `left` and `right`, that close in from both ends toward the center. While closing in, compute the rectangle area between `[left, right]`, and the largest area is the answer**.

Let's go straight to the solution code:

```java
class Solution {
    public int maxArea(int[] height) {
        int left = 0, right = height.length - 1;
        int res = 0;
        while (left < right) {
            // the rectangle area between [left, right]
            int cur_area = Math.min(height[left], height[right]) * (right - left);
            res = Math.max(res, cur_area);
            // two-pointer technique: move the lower side
            if (height[left] < height[right]) {
                left++;
            } else {
                right--;
            }
        }
        return res;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/container-with-most-water/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🎃 Code Visualization 🎃</strong>
</summary>
</details>
</a>
<hr/>



The code is roughly the same as for the rain water problem. But some readers will surely ask why the if statement below moves the lower side:





```java
// two-pointer technique: move the lower side
if (height[left] < height[right]) {
    left++;
} else {
    right--;
}
```



**It's actually easy to understand, because the height of the rectangle is determined by `min(height[left], height[right])`, that is, by the lower side**:

If you move the lower side, that side may become taller, which increases the height of the rectangle, and so it's "possible" for the area of the rectangle to grow. Conversely, if you move the taller side, the height of the rectangle can't increase no matter what, so the area of the rectangle can't possibly become larger.

With this, this problem is solved too.









**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)