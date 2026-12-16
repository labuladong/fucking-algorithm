# Small but Beautiful Algorithm Technique: Prefix Sum Array



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [303. Range Sum Query - Immutable](https://leetcode.com/problems/range-sum-query-immutable/) | [303. Range Sum Query - Immutable](https://leetcode.cn/problems/range-sum-query-immutable/) | 🟢 |
| [304. Range Sum Query 2D - Immutable](https://leetcode.com/problems/range-sum-query-2d-immutable/) | [304. Range Sum Query 2D - Immutable](https://leetcode.cn/problems/range-sum-query-2d-immutable/) | 🟠 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Array Basics](https://labuladong.online/algo/data-structure-basic/array-basic/)

The prefix sum technique is suitable for quickly and frequently computing the sum of the elements in an index interval.

## Prefix Sum in 1D Arrays

Let's start with an example, LeetCode problem 303 "Range Sum Query - Immutable", which asks you to compute the sum of the elements in an array interval. This is a standard prefix sum problem:





<Problem slug="range-sum-query-immutable" />

```java
// the problem asks you to implement a class like this
class NumArray {

    public NumArray(int[] nums) {}
    
    // query the cumulative sum of the closed interval [left, right]
    public int sumRange(int left, int right) {}
}
```

The `sumRange` function needs to compute and return the sum of the elements in an index interval. Someone who hasn't learned prefix sums might write the following code:

```java
class NumArray {
    // prefix sum array
    private int[] preSum;

    // input an array and construct the prefix sum
    public NumArray(int[] nums) {
        // preSum[0] = 0, to make it easier to calculate the cumulative sum
        preSum = new int[nums.length + 1];
        // calculate the cumulative sum of nums
        for (int i = 1; i < preSum.length; i++) {
            preSum[i] = preSum[i - 1] + nums[i - 1];
        }
    }

    // query the cumulative sum of the closed interval [left, right]
    public int sumRange(int left, int right) {
        return preSum[right + 1] - preSum[left];
    }
}
```

The core idea is to create a new array `preSum`, where `preSum[i]` records the cumulative sum of `nums[0..i-1]`. See the figure, $10 = 3 + 5 + 2$:

![](https://labuladong.online/algo/images/difference/1.jpeg)

Look at this `preSum` array. If I want the sum of all the elements in the index interval `[1, 4]`, I can get it with `preSum[5] - preSum[1]`.

This way, the `sumRange` function only needs one subtraction and avoids running a for loop on each call. The worst-case time complexity is constant, $O(1)$.

<visual slug='range-sum-query-immutable' >

You can open the visualization below and click the line <code type="click">preSum[i] = preSum[i - 1] + nums[i - 1]</code> to see the computation of the `preSum` array, and click the line <code type="click">console.log</code> multiple times to see the calls to the `sumRange` function:

</visual>

This technique is also widely used in daily life. For example, your class has a number of students, and each student has a final exam score (out of 100). Please implement an API that takes any score range as input and returns how many students have scores in that range.

You can first use counting sort to count how many students have each score, and then use the prefix sum technique to implement the score range query API:





```java
// stores the scores of all students
int[] scores;
// the full score of the exam is 100
int[] count = new int[100 + 1];
// record how many students have each score
for (int score : scores)
    count[score]++;
// construct the prefix sum
for (int i = 1; i < count.length; i++)
    count[i] = count[i] + count[i-1];
// use the prefix sum array count to query score ranges
```



Next, let's see how the prefix sum idea is applied to 2D arrays.

## Prefix Sum in 2D Matrices

This is LeetCode problem 304 "Range Sum Query 2D - Immutable". It's actually similar to the previous problem. The previous one asks you to compute the sum of the elements of a subarray, and this one asks you to compute the sum of the elements of a submatrix in a 2D matrix:

<Problem slug="range-sum-query-2d-immutable" />

Of course, you can use a nested for loop to traverse the matrix, but then the time complexity of the `sumRegion` function is high, and your algorithm loses its class.

Note that the sum of any submatrix can be converted into operations on the sums of several large matrices around it:

![](https://labuladong.online/algo/images/presum/5.jpeg)

And these four large matrices have one thing in common: their top-left corners are all the origin `(0, 0)`.

So the better idea for this problem is very similar to the prefix sum in 1D arrays. We can maintain a 2D `preSum` array that records the sums of the matrices with the origin as a vertex, and then compute the sum of any submatrix with a few additions and subtractions:

```java
class NumMatrix {
    // preSum[i][j] records the sum of elements in the matrix [0, 0, i-1, j-1]
    private int[][] preSum;

    public NumMatrix(int[][] matrix) {
        int m = matrix.length, n = matrix[0].length;
        if (m == 0 || n == 0) return;
        // build the prefix sum matrix
        preSum = new int[m + 1][n + 1];
        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                // compute the sum of elements of each matrix [0, 0, i, j]
                preSum[i][j] = preSum[i-1][j] + preSum[i][j-1] + matrix[i - 1][j - 1] - preSum[i-1][j-1];
            }
        }
    }

    // compute the sum of elements of the submatrix [x1, y1, x2, y2]
    public int sumRegion(int x1, int y1, int x2, int y2) {
        // the sum of the target matrix is computed from four adjacent matrices
        return preSum[x2+1][y2+1] - preSum[x1][y2+1] - preSum[x2+1][y1] + preSum[x1][y1];
    }
}
```

This way, the time complexity of the `sumRegion` function is also optimized to $O(1)$ with the prefix sum technique. This is the typical idea of "trading space for time".

<visual slug='range-sum-query-2d-immutable' >

You can open the visualization below and click the line <code type="click">preSum[i][j] = ...</code> multiple times to see the computation of the <code type="click">preSum</code> array, and click the line <code type="click">console.log</code> multiple times to see the calls to the <code type="click">sumRegion</code> function:

</visual>

That's all for the prefix sum technique. This technique is easy if you know it and hard if you don't. In practice you still need to develop flexible thinking, so that you can tell at a glance that a problem is a prefix sum problem.







## Further Extensions

The prefix sum technique explained in this article uses a precomputed `preSum` array to quickly compute the sum of the elements in an index interval. But it is actually not limited to sums, and can also be used to quickly compute the maximum, minimum, product and so on of an interval.

Moreover, prefix sum arrays are often combined with other data structures or algorithm techniques. I will explain this with exercises in [Frequently Asked Prefix Sum Exercises](https://labuladong.online/algo/problem-set/perfix-sum/).

**There is one more important point: the prerequisite for using the prefix sum technique is that the original array `nums` does not change**.

If an element in the original array changes, then the values after that element in the `preSum` array become invalid, and it takes another $O(n)$ time to recompute them, which is not much different from an ordinary brute-force solution.

So in scenarios where the array elements can change, we can't use the prefix sum technique, but use the [Segment Tree](https://labuladong.online/algo/data-structure/segment-tree-implement/) data structure to handle range queries and dynamic updates.








<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Segment Tree Code Implementation](https://labuladong.online/algo/data-structure/segment-tree-implement/)
 - [[Practice] Classic Prefix Sum Exercises](https://labuladong.online/algo/problem-set/perfix-sum/)
 - [[Practice] Generic Implementation of the Monotonic Queue and Classic Exercises](https://labuladong.online/algo/problem-set/monotonic-queue/)
 - [[Practice] Solve Problems with "Traversal" Thinking III](https://labuladong.online/algo/problem-set/binary-tree-traverse-iii/)
 - [Fancy Traversal Techniques for 2D Arrays](https://labuladong.online/algo/practice-in-action/2d-array-traversal-summary/)
 - [Dynamic Programming Design: Maximum Subarray](https://labuladong.online/algo/dynamic-programming/maximum-subarray/)
 - [The Framework Thinking for Learning Data Structures and Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/)
 - [Small but Beautiful Algorithm Technique: Difference Array](https://labuladong.online/algo/data-structure/diff-array/)
 - [Weighted Random Selection Algorithm](https://labuladong.online/algo/frequency-interview/random-pick-with-weight/)
 - [Extension: Merge Sort Explained, with Applications](https://labuladong.online/algo/practice-in-action/merge-sort/)
 - [Key Points and Pitfalls of Practicing Algorithms](https://labuladong.online/algo/intro/how-to-learn-algorithms/)
 - [Core Principles of Segment Trees and Visualization](https://labuladong.online/algo/data-structure-basic/segment-tree-basic/)
 - [Problems Faced by Selection Sort](https://labuladong.online/algo/data-structure-basic/select-sort/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [1314. Matrix Block Sum](https://leetcode.com/problems/matrix-block-sum/?show=1) | [1314. Matrix Block Sum](https://leetcode.cn/problems/matrix-block-sum/?show=1) | 🟠 |
| [1352. Product of the Last K Numbers](https://leetcode.com/problems/product-of-the-last-k-numbers/?show=1) | [1352. Product of the Last K Numbers](https://leetcode.cn/problems/product-of-the-last-k-numbers/?show=1) | 🟠 |
| [238. Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/?show=1) | [238. Product of Array Except Self](https://leetcode.cn/problems/product-of-array-except-self/?show=1) | 🟠 |
| [325. Maximum Size Subarray Sum Equals k](https://leetcode.com/problems/maximum-size-subarray-sum-equals-k/?show=1)🔒 | [325. Maximum Size Subarray Sum Equals k](https://leetcode.cn/problems/maximum-size-subarray-sum-equals-k/?show=1)🔒 | 🟠 |
| [327. Count of Range Sum](https://leetcode.com/problems/count-of-range-sum/?show=1) | [327. Count of Range Sum](https://leetcode.cn/problems/count-of-range-sum/?show=1) | 🔴 |
| [437. Path Sum III](https://leetcode.com/problems/path-sum-iii/?show=1) | [437. Path Sum III](https://leetcode.cn/problems/path-sum-iii/?show=1) | 🟠 |
| [523. Continuous Subarray Sum](https://leetcode.com/problems/continuous-subarray-sum/?show=1) | [523. Continuous Subarray Sum](https://leetcode.cn/problems/continuous-subarray-sum/?show=1) | 🟠 |
| [525. Contiguous Array](https://leetcode.com/problems/contiguous-array/?show=1) | [525. Contiguous Array](https://leetcode.cn/problems/contiguous-array/?show=1) | 🟠 |
| [560. Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/?show=1) | [560. Subarray Sum Equals K](https://leetcode.cn/problems/subarray-sum-equals-k/?show=1) | 🟠 |
| [724. Find Pivot Index](https://leetcode.com/problems/find-pivot-index/?show=1) | [724. Find Pivot Index](https://leetcode.cn/problems/find-pivot-index/?show=1) | 🟢 |
| [862. Shortest Subarray with Sum at Least K](https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k/?show=1) | [862. Shortest Subarray with Sum at Least K](https://leetcode.cn/problems/shortest-subarray-with-sum-at-least-k/?show=1) | 🔴 |
| [918. Maximum Sum Circular Subarray](https://leetcode.com/problems/maximum-sum-circular-subarray/?show=1) | [918. Maximum Sum Circular Subarray](https://leetcode.cn/problems/maximum-sum-circular-subarray/?show=1) | 🟠 |
| [974. Subarray Sums Divisible by K](https://leetcode.com/problems/subarray-sums-divisible-by-k/?show=1) | [974. Subarray Sums Divisible by K](https://leetcode.cn/problems/subarray-sums-divisible-by-k/?show=1) | 🟠 |
| - | [Sword Offer 57 - II. Continuous Positive Number Sequences with Sum s](https://leetcode.cn/problems/he-wei-sde-lian-xu-zheng-shu-xu-lie-lcof/?show=1) | 🟢 |
| - | [Sword Offer II 010. Subarray Sum Equals K](https://leetcode.cn/problems/QTMn0o/?show=1) | 🟠 |
| - | [Sword Offer II 011. Contiguous Array with Equal Numbers of 0 and 1](https://leetcode.cn/problems/A1NYOS/?show=1) | 🟠 |
| - | [Sword Offer II 012. Equal Sums of the Left and Right Subarrays](https://leetcode.cn/problems/tvdfij/?show=1) | 🟢 |
| - | [Sword Offer II 013. Sum of a 2D Submatrix](https://leetcode.cn/problems/O4NDxx/?show=1) | 🟠 |
| - | [Sword Offer II 050. Sum of Nodes on Downward Paths](https://leetcode.cn/problems/6eUYwP/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)