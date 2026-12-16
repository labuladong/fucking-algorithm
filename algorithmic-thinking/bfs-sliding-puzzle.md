# Solve All Kinds of Puzzle Games with BFS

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
| [773. Sliding Puzzle](https://leetcode.com/problems/sliding-puzzle/) | [773. Sliding Puzzle](https://leetcode.cn/problems/sliding-puzzle/) | 🔴

**-----------**

Everyone has probably played sliding puzzles. The figure below shows a 4x4 sliding puzzle:

![](https://labuladong.online/algo/images/sliding_puzzle/1.jpeg)

One cell in the puzzle is empty, and you can use this empty cell to move the other numbers. You need to move these numbers into a specific arrangement to win.

When I was little, I also played a puzzle game called "Huarong Dao" (Klotski), which is quite similar to the sliding puzzle:

![](https://labuladong.online/algo/images/sliding_puzzle/2.jpeg)

In fact, the sliding puzzle is also called the number Huarong Dao. You see, the two are quite alike.

So how do you play this kind of game? I remember there are some tricks, similar to the formulas for solving a Rubik's Cube. But today we are not going to study hair-losing techniques. **All of these puzzle games can be solved with brute-force search algorithms, so today we'll put what we've learned into practice and use the BFS algorithm framework to solve them**.

### 1. Problem Analysis

LeetCode problem 773, "Sliding Puzzle", is this problem. Its requirements are as follows:

You are given a 2x3 sliding puzzle, represented by a 2x3 array `board`. The puzzle contains the six numbers 0~5, where **the number 0 represents the empty cell**. You can move the numbers, and when `board` becomes `[[1,2,3],[4,5,0]]`, you win the game.

Please write an algorithm to compute the minimum number of moves needed to win the game. If the game cannot be won, return -1.

For example, given the input 2D array `board = [[4,1,2],[5,0,3]]`, the algorithm should return 5:

![](https://labuladong.online/algo/images/sliding_puzzle/5.jpeg)

If the input is `board = [[1,2,3],[5,4,0]]`, the algorithm returns -1, because in this position there is no way to win the game.

### 2. Analyzing the approach

For this kind of problem that asks for the minimum number of steps, we should immediately think of the BFS algorithm.

It takes some technique to convert this problem into a BFS problem. We face the following questions:

1. A typical BFS algorithm starts from a start point `start` and searches for a path to the end point `target`. But the sliding puzzle is not about finding a path; it's about constantly swapping numbers. How can it be converted into a BFS problem?

2. Even if it can be converted into a BFS problem, how do we handle the start point `start` and the end point `target`? They are both arrays. Putting arrays into a queue and applying the BFS framework sounds troublesome and inefficient.

Let's answer the first question first. **BFS is not just a path-finding algorithm, but a brute-force search algorithm**. Whenever a problem involves brute-force enumeration, BFS can be used, and it can find the answer the fastest.

Think about how computers solve problems. There's no special trick: in essence, they brute-force enumerate all the feasible solutions and then find the optimal one among them.

With this understood, our problem becomes: **how do we enumerate all the states that can be derived from the current state of `board`**? That's simple: look at the position of the number 0 and swap it with the numbers above, below, left, and right of it:

![](https://labuladong.online/algo/images/sliding_puzzle/3.jpeg)

So this is actually a BFS problem. Each time, first find the number 0, then swap it with the surrounding numbers to form new states and add them to the queue... When `target` is reached for the first time, we get the minimum number of steps to win the game.

As for the second question, our `board` here is only a 2x3 2D array, so it can be compressed into a 1D string. **The tricky part is that a 2D array has the concept of "up, down, left, right". After compressing it into one dimension, how do we get the indexes above, below, left, and right of a given index**?

For this problem, the input arrays are all of size 2 x 3, so we can simply write out the mapping by hand:

<!-- muliti_language -->
```java
// record the adjacent indexes of the one-dimensional string
int[][] neighbor = new int[][]{
        {1, 3},
        {0, 4, 2},
        {1, 5},
        {0, 4},
        {3, 1, 5},
        {4, 2}
};
```

**This means that in the 1D string, the indexes adjacent to index `i` in the 2D array are `neighbor[i]`**:

![](https://labuladong.online/algo/images/sliding_puzzle/4.jpeg)

So for an `m x n` 2D array, writing the 1D index mapping by hand is certainly unrealistic. How do we generate its 1D index mapping with code?

Looking at the figure above, you can see that if an element `e` of the 2D array has index `i` in the 1D array, then the left and right neighbors of `e` have indexes `i - 1` and `i + 1` in the 1D array, and the upper and lower neighbors of `e` have indexes `i - n` and `i + n` in the 1D array, where `n` is the number of columns of the 2D array.

So for an `m x n` 2D array, we can write a function to generate its `neighbor` index mapping:

```java
int[][] generateNeighborMapping(int m, int n) {
    int[][] neighbor = new int[m * n][];
    for (int i = 0; i < m * n; i++) {
        List<Integer> neighbors = new ArrayList<>();

        // if not the first column, there is a left neighbor
        if (i % n != 0) neighbors.add(i - 1);
        // if not the last column, there is a right neighbor
        if (i % n != n - 1) neighbors.add(i + 1);
        // if not the first row, there is an upper neighbor
        if (i - n >= 0) neighbors.add(i - n);
        // if not the last row, there is a lower neighbor
        if (i + n < m * n) neighbors.add(i + n);

        // Java language feature: convert the List type to an int[] array
        neighbor[i] = neighbors.stream().mapToInt(Integer::intValue).toArray();
    }
    return neighbor;
}
```

At this point, we have completely converted this problem into a standard BFS problem. With the code framework from the earlier article [BFS Algorithm Framework](https://labuladong.online/algo/essential-technique/bfs-framework/), we can directly write out the solution code:

<!-- muliti_language -->
```java
class Solution {
    public int slidingPuzzle(int[][] board) {
        int m = 2, n = 3;
        StringBuilder sb = new StringBuilder();
        String target = "123450";
        // convert the 2x3 array to a string as the starting point of BFS
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                sb.append(board[i][j]);
            }
        }
        String start = sb.toString();

        // record the adjacent indexes of the one-dimensional string
        int[][] neighbor = new int[][]{
                {1, 3},
                {0, 4, 2},
                {1, 5},
                {0, 4},
                {3, 1, 5},
                {4, 2}
        };

        /******* start of the BFS framework *******/
        Queue<String> q = new LinkedList<>();
        HashSet<String> visited = new HashSet<>();
        // start the BFS search from the starting point
        q.offer(start);
        visited.add(start);

        int step = 0;
        while (!q.isEmpty()) {
            int sz = q.size();
            for (int i = 0; i < sz; i++) {
                String cur = q.poll();
                // check whether the target state is reached
                if (target.equals(cur)) {
                    return step;
                }
                // find the index of the number 0
                int idx = 0;
                for (; cur.charAt(idx) != '0'; idx++) ;
                // swap the digit 0 with the adjacent digit
                for (int adj : neighbor[idx]) {
                    String new_board = swap(cur.toCharArray(), adj, idx);
                    // prevent going back
                    if (!visited.contains(new_board)) {
                        q.offer(new_board);
                        visited.add(new_board);
                    }
                }
            }
            step++;
        }
        /******* end of the BFS framework *******/
        return -1;
    }

    private String swap(char[] chars, int i, int j) {
        char temp = chars[i];
        chars[i] = chars[j];
        chars[j] = temp;
        return new String(chars);
    }
}
```

<visual slug='sliding-puzzle'/>

With that, the problem is solved. The framework hasn't changed at all and the pattern is the same; we just spent more time converting the sliding puzzle game into a BFS algorithm.

Many puzzle games are like this. Although they look very clever, they can't stand up to brute-force enumeration. The common algorithms are backtracking or BFS.



<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [BFS Algorithm Framework](https://labuladong.online/algo/essential-technique/bfs-framework/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN |
| :----: | :----: |
| [365. Water and Jug Problem](https://leetcode.com/problems/water-and-jug-problem/?show=1) | [365. Water and Jug Problem](https://leetcode.cn/problems/water-and-jug-problem/?show=1) |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**

***labuladong's Algorithm Notes* has been published. Follow the WeChat account for details, and reply "toolkit" (全家桶) there to download the companion PDF and the problem-solving toolkit**:

![](https://labuladong.online/algo/images/souyisou2.png)