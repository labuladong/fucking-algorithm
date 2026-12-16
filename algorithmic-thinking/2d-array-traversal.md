# Fancy Traversal Techniques for 2D Arrays



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [151. Reverse Words in a String](https://leetcode.com/problems/reverse-words-in-a-string/) | [151. Reverse Words in a String](https://leetcode.cn/problems/reverse-words-in-a-string/) | 🟠 |
| [48. Rotate Image](https://leetcode.com/problems/rotate-image/) | [48. Rotate Image](https://leetcode.cn/problems/rotate-image/) | 🟠 |
| [54. Spiral Matrix](https://leetcode.com/problems/spiral-matrix/) | [54. Spiral Matrix](https://leetcode.cn/problems/spiral-matrix/) | 🟠 |
| [59. Spiral Matrix II](https://leetcode.com/problems/spiral-matrix-ii/) | [59. Spiral Matrix II](https://leetcode.cn/problems/spiral-matrix-ii/) | 🟠 |
| [61. Rotate List](https://leetcode.com/problems/rotate-list/) | [61. Rotate List](https://leetcode.cn/problems/rotate-list/) | 🟠 |
| - | [Sword Offer 29. Print Matrix in Clockwise Order](https://leetcode.cn/problems/shun-shi-zhen-da-yin-ju-zhen-lcof/) | 🟢 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Array Basics](https://labuladong.online/algo/data-structure-basic/array-basic/)

Some readers say that after reading many articles on this site, they have mastered framework thinking and can solve most problems that have a pattern to follow.

But framework thinking isn't a cure-all. Some specific techniques are of the kind that is easy if you know it and hard if you don't, and you can only accumulate them by practicing more problems and summarizing.

So in this article I'll share some clever operations on 2D arrays. You just need to get an impression of them, so that you won't be at a loss when you meet similar problems later.

## Rotate a Matrix Clockwise/Counterclockwise

Rotating a 2D array is a common written test problem. LeetCode problem 48, "Rotate Image", is a classic one:

<Problem slug="rotate-image" />

The problem is easy to understand: rotate a 2D matrix clockwise by 90 degrees. **The difficulty is that it must be modified "in place"**. The function signature is as follows:

```java
void rotate(int[][] matrix)
```

How do we rotate a 2D matrix "in place"? With a little thought, it seems very complicated; maybe we need some clever algorithm to rotate the matrix "ring by ring":

![](https://labuladong.online/algo/images/2d-array/1.png)

**But in fact, this problem can't be solved in the usual way**. Before explaining the clever solution, let's warm up with another algorithm problem that Google once asked:

Given a string `s` containing some words and spaces, write an algorithm to reverse the order of all the words **in place**.

For example, given an input string like this:

```shell
s = "hello world labuladong"
```

Your algorithm needs to reverse the order of the words in this string **in place**:

```shell
s = "labuladong world hello"
```

The usual way is to `split` `s` into words by spaces, then `reverse` the order of these words, and finally `join` them into a sentence. But this uses extra space and is not reversing the words "in place".

**The right way is to first reverse the whole string `s`**:

```shell
s = "gnodalubal dlrow olleh"
```

**Then reverse each word separately**:

```shell
s = "labuladong world hello"
```







This way, we have reversed the order of all the words in place. LeetCode problem 151, "Reverse Words in a String", is a similar problem; you can go solve it while you're at it.

The little trick above can be dressed up further. For example, take a look at LeetCode problem 61, "Rotate List": given a singly linked list, rotate it by moving every node to the right by `k` positions.

For example, given the singly linked list `1 -> 2 -> 3 -> 4 -> 5` and `k = 2`, your algorithm needs to return `4 -> 5 -> 1 -> 2 -> 3`, i.e. move every node of the list to the right by 2 positions.

For this problem, don't foolishly move the nodes one by one. Let me translate it for you: it's really just moving the last `k` nodes of the list to the head. Do you get it now?

Still not? Then here is another hint: moving the last `k` nodes to the head of the list is really asking you to swap the first `n - k` nodes and the last `k` nodes in place, right?

So isn't this the same principle as reversing the words in a string in place, as described above? You just need to reverse the whole list first, and then reverse the first `k` nodes and the last `n - k` nodes separately, and you get the result.

Of course, this problem has some small details. For example, `k` may be larger than the length of the list, so you need to first find the length `n` of the list and then take the modulus `k = k % n`. This way `k` won't be larger than the length of the list, and the final result is still correct.

Solve this problem yourself when you have time. It's fairly simple, so I won't paste the code here.

Why did I talk about the two problems above?

**The point is that sometimes the conventional idea that pops into our heads may not be the most elegant from the computer's point of view, while the idea the computer finds most elegant is not so intuitive to us**. Maybe that is the charm of algorithms.







Back to the problem of rotating a 2D matrix clockwise. The conventional idea is to look for the mapping between the original coordinates and the rotated coordinates. But can we let our thinking jump around a bit and try operations such as reversing and mirroring the matrix? That may lead to a new breakthrough.

**We can first mirror the `n x n` matrix `matrix` along the diagonal from top left to bottom right**:

![](https://labuladong.online/algo/images/2d-array/2.jpeg)

**Then reverse each row of the matrix**:

![](https://labuladong.online/algo/images/2d-array/3.jpeg)

**And the result turns out to be `matrix` rotated clockwise by 90 degrees**:

![](https://labuladong.online/algo/images/2d-array/4.jpeg)

Translating the idea above into code solves this problem:

```java
class Solution {
    // rotate the 2D matrix clockwise by 90 degrees in place
    public void rotate(int[][] matrix) {
        int n = matrix.length;
        // first mirror the 2D matrix along the diagonal
        for (int i = 0; i < n; i++) {
            for (int j = i; j < n; j++) {
                // swap(matrix[i][j], matrix[j][i]);
                int temp = matrix[i][j];
                matrix[i][j] = matrix[j][i];
                matrix[j][i] = temp;
            }
        }
        // then reverse each row of the 2D matrix
        for (int[] row : matrix) {
            reverse(row);
        }
    }

    // reverse a 1D array
    void reverse(int[] arr) {
        int i = 0, j = arr.length - 1;
        while (j > i) {
            // swap(arr[i], arr[j]);
            int temp = arr[i];
            arr[i] = arr[j];
            arr[j] = temp;
            i++;
            j--;
        }
    }
}
```

<visual slug='rotate-image'>

You can open the visualization panel below and click the line <code type="click">let temp = matrix[i][j]</code> multiple times to see the diagonal flip. Then click the line <code type="click">reverse(row)</code> multiple times to see each row being reversed, giving the final answer:

</visual>

Some readers will surely ask: if I've never done this problem, how could I possibly come up with this idea?

True, if you haven't done this kind of problem, it's indeed hard to come up with this idea. But haven't you done it now? It's easy if you know it and hard if you don't, and you will probably never forget it for the rest of your life.

**Since we are on the topic, let's explore a bit further: how do we rotate a matrix counterclockwise by 90 degrees**?

The idea is similar. Just mirror the matrix along the other diagonal, then reverse each row, and you get the matrix rotated counterclockwise:

![](https://labuladong.online/algo/images/2d-array/5.jpeg)

Translated into code:

```java
class Solution {

    // rotate the 2D matrix counterclockwise by 90 degrees in place
    public void rotate2(int[][] matrix) {
        int n = matrix.length;
        // mirror the 2D matrix along the diagonal from bottom left to top right
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n - i; j++) {
                // swap(matrix[i][j], matrix[n-j-1][n-i-1])
                int temp = matrix[i][j];
                matrix[i][j] = matrix[n - j - 1][n - i - 1];
                matrix[n - j - 1][n - i - 1] = temp;
            }
        }
        // then reverse each row of the 2D matrix
        for (int[] row : matrix) {
            reverse(row);
        }
    }

    void reverse(int[] arr) {
        // see above
    }
}
```

With that, the matrix rotation problem is solved.

## Spiral Traversal of a Matrix

Next, let's look at LeetCode problem 54, "Spiral Matrix", and see how a 2D matrix can be traversed in a fancy way:





<Problem slug="spiral-matrix" />

```java
// The function signature is as follows
List<Integer> spiralOrder(int[][] matrix)
```

**The core idea is to traverse the array in the order right, down, left, up, and use four variables to mark the boundaries of the untraversed elements**:

![](https://labuladong.online/algo/images/2d-array/6.png)

As the spiral traversal goes on, the corresponding boundaries shrink until the whole array has been traversed:

![](https://labuladong.online/algo/images/2d-array/7.png)

With this idea, it's easy to write the code:

```java
class Solution {
    public List<Integer> spiralOrder(int[][] matrix) {
        int m = matrix.length, n = matrix[0].length;
        int upper_bound = 0, lower_bound = m - 1;
        int left_bound = 0, right_bound = n - 1;
        List<Integer> res = new LinkedList<>();
        // if res.size() == m * n, the whole array has been traversed
        while (res.size() < m * n) {
            if (upper_bound <= lower_bound) {
                // traverse from left to right at the top
                for (int j = left_bound; j <= right_bound; j++) {
                    res.add(matrix[upper_bound][j]);
                }
                // move the upper bound down
                upper_bound++;
            }
            
            if (left_bound <= right_bound) {
                // traverse from top to bottom on the right
                for (int i = upper_bound; i <= lower_bound; i++) {
                    res.add(matrix[i][right_bound]);
                }
                // move the right bound left
                right_bound--;
            }
            
            if (upper_bound <= lower_bound) {
                // traverse from right to left at the bottom
                for (int j = right_bound; j >= left_bound; j--) {
                    res.add(matrix[lower_bound][j]);
                }
                // move the lower bound up
                lower_bound--;
            }
            
            if (left_bound <= right_bound) {
                // traverse from bottom to top on the left
                for (int i = lower_bound; i >= upper_bound; i--) {
                    res.add(matrix[i][left_bound]);
                }
                // move the left bound right
                left_bound++;
            }
        }
        return res;
    }
}
```

<visual slug='spiral-matrix' >

You can open the visualization panel below and click the line <code type="click">while (res.length < m * n)</code> multiple times to see the spiral traversal from the outside to the inside:

</visual>

LeetCode problem 59, "Spiral Matrix II", is a similar problem, only the other way around: it asks you to generate a matrix in spiral order:





<Problem slug="spiral-matrix-ii" />

```java
// The function signature is as follows
int[][] generateMatrix(int n)
```

With the groundwork above, a small change to the code solves this problem:

```java
class Solution {
    public int[][] generateMatrix(int n) {
        int[][] matrix = new int[n][n];
        int upper_bound = 0, lower_bound = n - 1;
        int left_bound = 0, right_bound = n - 1;
        // the number to fill into the matrix
        int num = 1;
        
        while (num <= n * n) {
            if (upper_bound <= lower_bound) {
                // traverse from left to right at the top
                for (int j = left_bound; j <= right_bound; j++) {
                    matrix[upper_bound][j] = num++;
                }
                // move the upper bound down
                upper_bound++;
            }
            
            if (left_bound <= right_bound) {
                // traverse from top to bottom on the right
                for (int i = upper_bound; i <= lower_bound; i++) {
                    matrix[i][right_bound] = num++;
                }
                // move the right bound left
                right_bound--;
            }
            
            if (upper_bound <= lower_bound) {
                // traverse from right to left at the bottom
                for (int j = right_bound; j >= left_bound; j--) {
                    matrix[lower_bound][j] = num++;
                }
                // move the lower bound up
                lower_bound--;
            }
            
            if (left_bound <= right_bound) {
                // traverse from bottom to top on the left
                for (int i = lower_bound; i >= upper_bound; i--) {
                    matrix[i][left_bound] = num++;
                }
                // move the left bound right
                left_bound++;
            }
        }
        return matrix;
    }
}
```

<visual slug='spiral-matrix-ii' >

You can open the visualization panel below and click the line <code type="click">while (num <= n * n)</code> multiple times to see the spiral matrix being generated:

</visual>

With that, both spiral matrix problems are solved.

Those are some techniques for traversing 2D arrays. For other array techniques, see the earlier articles [Prefix Sum Array](https://labuladong.online/algo/data-structure/prefix-sum/), [Difference Array](https://labuladong.online/algo/data-structure/diff-array/), and [Collection of Two Pointer Algorithms for Arrays](https://labuladong.online/algo/essential-technique/array-two-pointers-summary/). For linked list techniques, see [Summary of Six Techniques for Singly Linked Lists](https://labuladong.online/algo/essential-technique/linked-list-skills-summary/). 









<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [[Practice] Classic Two Pointer Exercises on Arrays](https://labuladong.online/algo/problem-set/array-two-pointers/)
 - [Two Pointer Techniques for Seven Array Problems](https://labuladong.online/algo/essential-technique/array-two-pointers-summary/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [1260. Shift 2D Grid](https://leetcode.com/problems/shift-2d-grid/?show=1) | [1260. Shift 2D Grid](https://leetcode.cn/problems/shift-2d-grid/?show=1) | 🟢 |
| [1329. Sort the Matrix Diagonally](https://leetcode.com/problems/sort-the-matrix-diagonally/?show=1) | [1329. Sort the Matrix Diagonally](https://leetcode.cn/problems/sort-the-matrix-diagonally/?show=1) | 🟠 |
| [867. Transpose Matrix](https://leetcode.com/problems/transpose-matrix/?show=1) | [867. Transpose Matrix](https://leetcode.cn/problems/transpose-matrix/?show=1) | 🟢 |
| - | [Sword Offer 58 - I. Reverse Words in a String](https://leetcode.cn/problems/fan-zhuan-dan-ci-shun-xu-lcof/?show=1) | 🟢 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)