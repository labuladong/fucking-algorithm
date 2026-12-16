# Greedy Algorithm: Interval Scheduling



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [435. Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/) | [435. Non-overlapping Intervals](https://leetcode.cn/problems/non-overlapping-intervals/) | 🟠 |
| [452. Minimum Number of Arrows to Burst Balloons](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/) | [452. Minimum Number of Arrows to Burst Balloons](https://leetcode.cn/problems/minimum-number-of-arrows-to-burst-balloons/) | 🟠 |

**-----------**



What is a greedy algorithm? A greedy algorithm can be considered a special case of dynamic programming. Compared with dynamic programming, using a greedy algorithm requires satisfying more conditions (the greedy choice property), but it is more efficient than dynamic programming.

For example, suppose an algorithm problem takes exponential time with a brute-force solution. If dynamic programming can be used to eliminate overlapping subproblems, the time can be reduced to polynomial. If the greedy choice property is satisfied, the time complexity can be reduced further to linear.

What is the greedy choice property? Simply put: make a locally optimal choice at every step, and the final result is globally optimal. Note that this is a special property, and only some problems have it.

For example, there are 100 banknotes in front of you and you can take only ten. How do you take the largest total value? Obviously, choose the one with the largest value among the remaining banknotes each time, and your final choice must be optimal.

However, most problems clearly do not have the greedy choice property. For example, in the card game Dou Dizhu, your opponent plays a pair of threes. By the greedy strategy, you should play the smallest cards that just beat your opponent, but in reality we might even play the joker bomb. In this case a greedy algorithm can't be used, and dynamic programming is needed instead. See the earlier article [Dynamic Programming for Game Theory Problems](https://labuladong.online/algo/dynamic-programming/game-theory/).

## 1. Problem Overview

Back to the main topic. This article solves a very classic greedy algorithm problem, Interval Scheduling, which is LeetCode problem 435 "Non-overlapping Intervals":

You are given many closed intervals of the form `[start, end]`. Design an algorithm to **calculate the maximum number of mutually disjoint intervals among them**.

```java
int intervalSchedule(int[][] intvs);
```

For example, with `intvs = [[1,3], [2,4], [3,6]]`, at most 2 of these intervals are mutually disjoint, namely `[[1,3], [3,6]]`, so your algorithm should return 2. Note that intervals with the same boundary do not count as intersecting.

This problem has wide applications in daily life. For example, you have several activities today, and each activity can be represented by an interval `[start, end]` giving its start and end times. **What is the maximum number of activities you can attend** today? Obviously you can't attend two activities at the same time, so this problem is to find the maximum disjoint subset of these time intervals.







## 2. Greedy Solution

This problem has many greedy approaches that look good but don't give the correct answer. For example:

Maybe we can choose the available interval that starts earliest each time? But some intervals may start early and be very long, making us wrongly miss some short intervals. Or we can choose the shortest available interval each time? Or the interval with the fewest conflicts? Counterexamples are easy to find for all these schemes, so they are not correct.

The correct approach is actually very simple and can be divided into the following three steps:

1. Choose an interval `x` from the set of intervals `intvs`, where `x` is the one that **ends earliest** among all current intervals (the smallest `end`).

2. Delete all intervals that intersect with `x` from the set of intervals `intvs`.

3. Repeat steps 1 and 2 until `intvs` is empty. The `x` intervals chosen along the way are the maximum disjoint subset.

To implement this approach as an algorithm, we can sort the intervals by their `end` values in ascending order, because this makes steps 1 and 2 much more convenient to implement, as shown in the GIF below:

![](https://labuladong.online/algo/images/interval/1.gif)

Now let's implement the algorithm. For step 1, since we have sorted by `end` in advance, choosing `x` is easy. The key is how to remove the intervals that intersect with `x` and choose the `x` for the next iteration.

**Because we sorted in advance**, it is not hard to see that every interval that intersects with `x` must intersect with the `end` of `x`. If an interval is not to intersect with the `end` of `x`, its `start` must be greater than (or equal to) the `end` of `x`:

![](https://labuladong.online/algo/images/interval/2.jpg)

Let's look at the code:

```java
class Solution {
    public int intervalSchedule(int[][] intvs) {
        if (intvs.length == 0) return 0;
        // sort by end in ascending order
        Arrays.sort(intvs, (a, b) -> Integer.compare(a[1], b[1]));
        // at least one interval does not overlap
        int count = 1;
        // after sorting, the first interval is x
        int x_end = intvs[0][1];
        for (int[] interval : intvs) {
            int start = interval[0];
            if (start >= x_end) {
                // found the next interval to choose
                count++;
                x_end = interval[1];
            }
        }
        return count;
    }
}
```

## 3. Application Examples

Here are a few specific problems that apply the interval scheduling algorithm.

First is LeetCode problem 435 "Non-overlapping Intervals":

Given a set of intervals, calculate the minimum number of intervals you need to remove so that the rest do not overlap each other. The function signature is as follows:

```java
int eraseOverlapIntervals(int[][] intvs);
```

You can assume that the end of an input interval is always greater than its start. Also, intervals with equal boundaries only touch each other and do not count as overlapping.

For example, if the input is `intvs = [[1,2],[2,3],[3,4],[1,3]]`, the algorithm returns 1, because after removing just `[1,3]`, the remaining intervals do not overlap.

We already know how to find the maximum number of non-overlapping intervals, so aren't the rest exactly the minimum number of intervals to remove?

```java
class Solution {
    public int eraseOverlapIntervals(int[][] intvs) {
        int n = intvs.length;
        return n - intervalSchedule(intvs);
    }

    private int intervalSchedule(int[][] intvs) {
        // see above
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/non-overlapping-intervals/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🍭 Code Visualization 🍭</strong>
</summary>
</details>
</a>
<hr/>



Next is LeetCode problem 452 "Minimum Number of Arrows to Burst Balloons". Let me describe the problem:

Suppose there are many round balloons on a two-dimensional plane, and the projections of these circles onto the x-axis form intervals, right? You are given these intervals. As you move along the x-axis, you can shoot arrows vertically upward. What is the minimum number of arrows you need to shoot to burst all these balloons?

The function signature is as follows:

```java
int findMinArrowShots(int[][] intvs);
```

For example, if the input is `[[10,16],[2,8],[1,6],[7,12]]`, the algorithm should return 2, because we can shoot one arrow where `x` is 6 to burst the two balloons `[2,8]` and `[1,6]`, then shoot another where `x` is 10, 11, or 12 to burst the two balloons `[10,16]` and `[7,12]`.

If you think about it a little, this problem is exactly the same as the interval scheduling algorithm! If there are at most `n` non-overlapping intervals, then at least `n` arrows are needed to pierce all the intervals:

![](https://labuladong.online/algo/images/interval/3.jpg)

There is just one difference. In the `intervalSchedule` algorithm, two intervals whose boundaries touch do not count as overlapping. But according to this problem's description, a balloon also bursts if an arrow touches its boundary, so touching interval boundaries effectively count as overlapping:

![](https://labuladong.online/algo/images/interval/4.jpg)

So we only need to modify the previous algorithm slightly to get the answer to this problem:

```java
class Solution {
    public int findMinArrowShots(int[][] intvs) {
        if (intvs.length == 0) return 0;
        Arrays.sort(intvs, (a, b) -> Integer.compare(a[1], b[1]));
        int count = 1;
        int x_end = intvs[0][1];
        
        for (int[] interval : intvs) {
            int start = interval[0];
            // just change >= to >
            if (start > x_end) {
                count++;
                x_end = interval[1];
            }
        }
        return count;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/minimum-number-of-arrows-to-burst-balloons/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌈 Code Visualization 🌈</strong>
</summary>
</details>
</a>
<hr/>



<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [One Method to Solve Three Interval Problems](https://labuladong.online/algo/practice-in-action/interval-problem-summary/)
 - [A Greedy Algorithm from Video Stitching](https://labuladong.online/algo/frequency-interview/cut-video/)
 - [Sweep Line Technique: Arranging Meeting Rooms](https://labuladong.online/algo/frequency-interview/scan-line-technique/)

</details><hr>





**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)