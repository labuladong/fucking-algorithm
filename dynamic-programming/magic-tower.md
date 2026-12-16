# Dynamic Programming Helped Me Beat *Magic Tower*



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [174. Dungeon Game](https://leetcode.com/problems/dungeon-game/) | [174. Dungeon Game](https://leetcode.cn/problems/dungeon-game/) | 🔴 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/)

*Magic Tower* is a classic dungeon game. You lose HP when you run into monsters and gain HP when you drink potions. You need to collect keys, climb the tower floor by floor, and finally rescue the beautiful princess.

You can still play this game on your phone now:

![](https://labuladong.online/algo/images/dungeons/0.png)

Well, I believe this game is part of many people's childhood memories. I remember that as kids, one person would hold the game console and play while two or three others crowded around, pointing and giving orders. The player had a terrible experience, while the people around were extremely happy 😂

LeetCode problem 174 "Dungeon Game" is a similar problem:

<Problem slug="dungeon-game" />

**Simply put, it asks for the minimum initial health points needed for the knight to move from the top-left corner to the bottom-right corner, with health points greater than 0 at all times**.

The function signature is as follows:

```java
int calculateMinimumHP(int[][] grid);
```

The previous article [Minimum Path Sum](https://labuladong.online/algo/dynamic-programming/minimum-path-sum/) covered a similar problem, asking for the minimum path sum from the top-left corner to the bottom-right corner.

When solving algorithm problems, we must try to draw inferences from one case to others. Today's problem seems somewhat related to the minimum path sum, right?

To minimize the knight's initial health, do we need to maximize the potions along the knight's route? Is that equivalent to finding the "maximum path sum"? Can we directly apply the approach for calculating the "minimum path sum"?

But with a little thought, we find that this inference doesn't hold. Drinking the most potions doesn't necessarily give the minimum initial health.

For example, in the following case, to drink the most potions and get the "maximum path sum", you should follow the path shown by the arrows in the figure below, which needs an initial health of 11:

![](https://labuladong.online/algo/images/dungeons/2.png)

But it is also easy to see that the correct answer is the path shown by the arrows in the figure below, which needs an initial health of only 1:

![](https://labuladong.online/algo/images/dungeons/3.png)

**So the key is not drinking the most potions, but losing the least health**.

For this kind of optimal value problem, we surely need dynamic programming, with a sensible definition of the `dp` array/function. By analogy with the earlier [Minimum Path Sum problem](https://labuladong.online/algo/dynamic-programming/minimum-path-sum/), the signature of the `dp` function surely looks like this:

```java
int dp(int[][] grid, int i, int j);
```

But the definition of the `dp` function in this problem is rather interesting. By common sense, the definition of this `dp` function should be:

**Going from the top-left corner (`grid[0][0]`) to `grid[i][j]` needs at least `dp(grid, i, j)` health points**.

With this definition, the base case is when `i, j` are both 0, and we can write the code like this:

```java
int calculateMinimumHP(int[][] grid) {
    int m = grid.length;
    int n = grid[0].length;
    // we want to calculate the minimum health needed from the top-left corner to the bottom-right corner
    return dp(grid, m - 1, n - 1);
}

int dp(int[][] grid, int i, int j) {
    // base case
    if (i == 0 && j == 0) {
        // just make sure the knight doesn't die on landing
        return grid[i][j] > 0 ? 1 : -grid[i][j] + 1;
    }
    ...
}
```

> [!NOTE]
> For brevity, `dp(grid, i, j)` is shortened to `dp(i, j)` from here on. Just keep that in mind.

Next we need to find the state transition. Do you remember how to find the state transition equation? Can the `dp` function defined this way make correct state transitions?

We hope `dp(i, j)` can be derived from `dp(i-1, j)` and `dp(i, j-1)`. That way we keep approaching the base case and can make correct state transitions.

Specifically, the "minimum health to reach `A`" should be derivable from the "minimum health to reach `B`" and the "minimum health to reach `C`":

![](https://labuladong.online/algo/images/dungeons/4.png)

**But the question is, can it be derived? Actually, it can't**.

Because according to the definition of the `dp` function, you only know the "minimum health needed to get from the top-left corner to `B`", but not the "health when reaching `B`".

The "health when reaching `B`" is a necessary reference for the state transition. Let me give an example and you will understand. Suppose we have the situation in the figure below:

![](https://labuladong.online/algo/images/dungeons/5.png)

In this situation, what is the optimal route for the knight to rescue the princess?

Obviously, follow the blue line in the figure to `B` and finally go to `A`, right? That way an initial health of only 1 is enough. If you take the path of the yellow arrows, going to `C` first and then to `A`, you need an initial health of at least 6.

Why is that? The minimum initial health for the knight to reach `B` and `C` is 1 in both cases. Why do we finally go from `B` to `A` instead of from `C` to `A`?

Because when the knight reaches `B`, his health is 11, while when he reaches `C`, his health is still 1.

If the knight insists on going through `C` to `A`, the initial health must be raised to 6. If he goes through `B` to `A`, an initial health of 1 is enough, because he drinks a potion on the way and has enough health to withstand the damage from the monster at `A`.

This should be very clear now. Look back at our definition of the `dp` function. In the situation in the figure above, the algorithm only knows that `dp(1, 2) = dp(2, 1) = 1`. They are the same, so how can it make the right decision and calculate `dp(2, 2)`?

**So our earlier definition of the `dp` array was wrong. It doesn't carry enough information, and the algorithm can't make the correct state transition**.

The correct approach requires thinking in reverse. It is still the following `dp` function:

```java
int dp(int[][] grid, int i, int j);
```

But we need to change the definition of the `dp` function:

**The minimum health needed to get from `grid[i][j]` to the destination (the bottom-right corner) is `dp(grid, i, j)`**.

Then we can write the code like this:

```java
int calculateMinimumHP(int[][] grid) {
    // we want to calculate the minimum health needed from the top-left corner to the bottom-right corner
    return dp(grid, 0, 0);
}

int dp(int[][] grid, int i, int j) {
    int m = grid.length;
    int n = grid[0].length;
    // base case
    if (i == m - 1 && j == n - 1) {
        return grid[i][j] >= 0 ? 1 : -grid[i][j] + 1;
    }
    ...
}
```

According to the new `dp` function definition and base case, we want `dp(0, 0)`, so we should try to derive `dp(i, j)` from `dp(i, j+1)` and `dp(i+1, j)`. Only this way can we keep approaching the base case and make correct state transitions.

Specifically, the "minimum health to get from `A` to the bottom-right corner" should be derived from the "minimum health to get from `B` to the bottom-right corner" and the "minimum health to get from `C` to the bottom-right corner":

![](https://labuladong.online/algo/images/dungeons/6.png)

Can it be derived? This time it can. Suppose `dp(0, 1) = 5, dp(1, 0) = 4`. Then we can be sure to go from `A` to `C`, because 4 is less than 5.

Then how do we derive the value of `dp(0, 0)`?

Suppose the value of `A` is 1. Since we know the next step is toward `C`, and `dp(1, 0) = 4` means having at least 4 health points when reaching `grid[1][0]`, we can be sure that the knight needs 4 - 1 = 3 initial health points when he appears at `A`, right?

And if the value of `A` is 10, the knight picks up a big potion as soon as he lands, which exceeds the later needs. 4 - 10 = -6 would mean the knight's initial health is negative, which is obviously not allowed. The knight dies if his health is less than 1, so in this case the knight's initial health should be 1.

In summary, we have derived the state transition equation:





```java
int res = min(
    dp(i + 1, j),
    dp(i, j + 1)
) - grid[i][j];

dp(i, j) = res <= 0 ? 1 : res;
```

Based on this core logic, add a memo to eliminate the overlapping subproblems, and you can directly write the final code:

```java
class Solution {
    // main function
    public int calculateMinimumHP(int[][] grid) {
        int m = grid.length;
        int n = grid[0].length;
        // the memo is initialized to all -1
        memo = new int[m][n];
        for (int[] row : memo) {
            Arrays.fill(row, -1);
        }

        return dp(grid, 0, 0);
    }

    // memo to eliminate overlapping subproblems
    int[][] memo;

    // definition: the minimum initial health needed to go from (i, j) to the bottom-right corner
    int dp(int[][] grid, int i, int j) {
        int m = grid.length;
        int n = grid[0].length;
        // base case
        if (i == m - 1 && j == n - 1) {
            return grid[i][j] >= 0 ? 1 : -grid[i][j] + 1;
        }
        if (i == m || j == n) {
            return Integer.MAX_VALUE;
        }
        // avoid repeated calculation
        if (memo[i][j] != -1) {
            return memo[i][j];
        }
        // state transition logic
        int res = Math.min(
                dp(grid, i, j + 1),
                dp(grid, i + 1, j)
            ) - grid[i][j];
        // the knight's health must be at least 1
        memo[i][j] = res <= 0 ? 1 : res;

        return memo[i][j];
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/dungeon-game/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>👾 Code Visualization 👾</strong>
</summary>
</details>
</a>
<hr/>



This is the top-down dynamic programming solution with a memo. Following the earlier article [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/), it is easy to rewrite it as an iterative solution with a `dp` array. I won't write it here; you can try writing it yourself.

The core of this problem is to define the `dp` function and find the correct state transition equation, and thereby calculate the correct answer.









**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)