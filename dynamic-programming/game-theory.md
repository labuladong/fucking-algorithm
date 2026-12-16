# Classic Dynamic Programming: Game Theory Problems



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [486. Predict the Winner](https://leetcode.com/problems/predict-the-winner/) | [486. Predict the Winner](https://leetcode.cn/problems/predict-the-winner/) | 🟠 |
| [877. Stone Game](https://leetcode.com/problems/stone-game/) | [877. Stone Game](https://leetcode.cn/problems/stone-game/) | 🟠 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/)

The previous article, [Algorithm Problems You Can Solve in One Line of Code](https://labuladong.online/algo/frequency-interview/one-line-solutions/), discussed an interesting "stone game". Because of the constraints in that problem, the first player always wins. But a brain teaser is only a brain teaser, and a real algorithm problem can't be handled with a clever shortcut. So this article uses the stone game to explain how to use dynamic programming for problems of the type "assuming both players are smart enough, who will win in the end".

The pattern for game theory problems is always much the same. The explanation below follows the idea in [this YouTube video](https://www.youtube.com/watch?v=WxpIHvsu1RI). The core idea is to build on a two-dimensional dp and use tuples to store the game results of the two players separately. Once you've mastered this technique, when someone asks you about two pirates splitting gems or two people taking coins, just tell them: I can't be bothered to think, I'll simply write you an algorithm to compute it.







Let's make LeetCode problem 877, "Stone Game", more general:

In front of you and your friend is a row of stone piles, represented by an array `piles`, where `piles[i]` is the number of stones in pile `i`. You take turns taking stones, one pile at a time, but you can only take the leftmost or the rightmost pile. When all the stones have been taken, whoever has more stones wins.

The number of piles can be any positive integer, and the total number of stones can also be any positive integer, which breaks the situation where the first player always wins. For example, with three piles `piles = [1, 100, 3]`, whether the first player takes 1 or 3, the decisive 100 will be taken by the second player, and the second player wins.

**Assuming both players are very smart**, write a `stoneGame` function that returns the difference between the final scores (total stones) of the first player and the second player. In the example above, the first player gets 4 points and the second player gets 100 points, so your algorithm should return -96:

```java
int stoneGame(int[] nums);
```

Generalized this way, it becomes a fairly difficult dynamic programming problem. LeetCode problem 486, "Predict the Winner", is a similar problem:

<Problem slug="predict-the-winner" />

The function signature is as follows:

```java
boolean predictTheWinner(int[] nums);
```

If we had a `stoneGame` function that computes the score difference between the first and second players, the solution to this problem would follow directly:

```java
public boolean predictTheWinner(int[] nums) {
    // if the first player's score is greater than or equal to the second player's, the first player can win
    return stoneGame(nums) >= 0;
}
```

So how do we write this `stoneGame` function? The difficulty of game theory problems is that two people take turns making choices, and both are extremely shrewd. How do we express this process in code? It's actually not hard. Just follow the pattern emphasized many times in [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/): first make clear the meaning of the `dp` array, then find the "states" and the "choices", and everything falls into place.

## 1. Defining the meaning of the `dp` array

Defining the meaning of the `dp` array takes real skill. The same problem may have several possible definitions, and different definitions lead to different state transition equations, but as long as the logic is sound, they all give the same answer in the end.

I suggest not being infatuated with solutions that look awesome and have very short code. It's better to be steady, and go with the solution that is the easiest to explain and to generalize. This article gives a general design framework for game theory problems.

Before introducing the meaning of the `dp` array, let's look at what the `dp` array finally looks like:

![](https://labuladong.online/algo/images/stone-game/1.png)

In the explanation below, a tuple is regarded as a class with the attributes `first` and `second`, and to save space these two attributes are abbreviated as `fir` and `sec`. For example, with the data in the figure above, we say `dp[1][3].fir = 11` and `dp[0][1].sec = 2`.







First, let me answer a few questions readers may have:

This two-dimensional dp table stores tuples, so how do we express that in code? Half of this dp table isn't used at all, so how do we optimize it? Simple: ignore all of that. It's not too late to talk about it after we've figured out how to solve the problem.

**Here is the explanation of the meaning of the dp array:**

`dp[i][j].fir = x` means that for the stone piles `piles[i...j]`, the highest score the first player can get is `x`.

`dp[i][j].sec = y` means that for the stone piles `piles[i...j]`, the highest score the second player can get is `y`.

Here's an example to help you understand. Suppose `piles = [2, 8, 3, 5]`, with indices starting from 0. Then:

`dp[0][1].fir = 8` means: facing the stone piles `[2, 8]`, the first player can get at most 8 points; `dp[1][3].sec = 5` means: facing the stone piles `[8, 3, 5]`, the second player can get at most 5 points.

The answer we want is the difference between the final scores of the first and second players. By this definition, that is `dp[0][n-1].fir - dp[0][n-1].sec`: facing the whole `piles`, the difference between the first player's best score and the second player's best score.







## 2. State transition equation

Writing the state transition equation is simple: first find all the "states" and the "choices" available in each state, then pick the best.

According to the definition of the `dp` array above, **there are clearly three states: the start index `i`, the end index `j`, and whose turn it is.**

```python
dp[i][j][fir or sec]
where:
0 <= i < piles.length
i <= j < piles.length
```

For each state of this problem, **there are two choices: take the leftmost pile of stones, or take the rightmost pile of stones.** We can enumerate all the states like this:

```python
n = piles.length
for 0 <= i < n:
    for j <= i < n:
        for who in {fir, sec}:
            dp[i][j][who] = max(left, right)
```

The pseudo-code above is a rough dynamic programming framework. The difficulty of this problem is that both players are smart enough and they choose alternately, which means that the first player's choice affects the second player. How do we express that?

With our definition of the `dp` array, this difficulty is easy to solve. **Write out the state transition equation**:





```python
dp[i][j].fir = max(piles[i] + dp[i+1][j].sec, piles[j] + dp[i][j-1].sec)
dp[i][j].fir = max(   take the leftmost stone pile     ,   take the rightmost stone pile     )
# explanation: as the first player, facing piles[i...j], I have two choices:

# either I take the leftmost pile piles[i], and the situation becomes piles[i+1...j],
# then it's the opponent's turn to choose and I become the second player, so my best score as the second player is dp[i+1][j].sec

# or I take the rightmost pile piles[j], and the situation becomes piles[i...j-1]
# then it's the opponent's turn to choose and I become the second player, so my best score as the second player is dp[i][j-1].sec

if the first player takes the left:
    dp[i][j].sec = dp[i+1][j].fir
if the first player takes the right:
    dp[i][j].sec = dp[i][j-1].fir
# explanation: as the second player, I have to wait for the first player to choose first, and there are two cases:

# if the first player takes the leftmost pile, piles[i+1...j] is left for me
# now it's my turn and I become the first player, so my best score is dp[i+1][j].fir

# if the first player takes the rightmost pile, piles[i...j-1] is left for me
# now it's my turn and I become the first player, so my best score is dp[i][j-1].fir
```



From the definition of the dp array, we can also find the **base case**, that is, the simplest situation:





```python
dp[i][j].fir = piles[i]
dp[i][j].sec = 0
where 0 <= i == j < n
# explanation: i equal to j means there is only one pile of stones, piles[i]
# so obviously the first player's score is piles[i]
# the second player has no stones to take, so the score is 0
```

![](https://labuladong.online/algo/images/stone-game/2.png)



One thing to note here: the base case runs along the diagonal, and to compute `dp[i][j]` we need `dp[i+1][j]` and `dp[i][j-1]`:

![](https://labuladong.online/algo/images/stone-game/3.png)

By the principle for determining the traversal direction of the `dp` array in the earlier article [Optimal Substructure and the dp Array Traversal Direction](https://labuladong.online/algo/dynamic-programming/faq-summary/), the algorithm should traverse the `dp` array in reverse:

```java
for (int i = n - 2; i >= 0; i--) {
    for (int j = i + 1; j < n; j++) {
        dp[i][j] = ...
    }
}
```

![](https://labuladong.online/algo/images/stone-game/4.png)

## 3. Code Implementation

How do we implement the fir and sec tuple? You can use python, which has a built-in tuple type; or the pair container in C++; or a three-dimensional array `dp[n][n][2]`, whose last dimension is equivalent to the tuple; or we can write a Pair class ourselves:

```java
class Pair {
    int fir, sec;
    Pair(int fir, int sec) {
        this.fir = fir;
        this.sec = sec;
    }
}
```

Then just translate our state transition equation directly into code. Note that we need to traverse the array in reverse:

```java
// return the difference between the final scores of the first and second players
int stoneGame(int[] piles) {
    int n = piles.length;
    // initialize the dp array
    Pair[][] dp = new Pair[n][n];
    for (int i = 0; i < n; i++) 
        for (int j = i; j < n; j++)
            dp[i][j] = new Pair(0, 0);
    // fill in the base case
    for (int i = 0; i < n; i++) {
        dp[i][i].fir = piles[i];
        dp[i][i].sec = 0;
    }

    // traverse the array in reverse
    for (int i = n - 2; i >= 0; i--) {
        for (int j = i + 1; j < n; j++) {
            // the scores when the first player takes the leftmost or the rightmost pile
            int left = piles[i] + dp[i+1][j].sec;
            int right = piles[j] + dp[i][j-1].sec;
            // apply the state transition equation
            // the first player always takes the larger result, and the second player's choice changes accordingly
            if (left > right) {
                dp[i][j].fir = left;
                dp[i][j].sec = dp[i+1][j].fir;
            } else {
                dp[i][j].fir = right;
                dp[i][j].sec = dp[i][j-1].fir;
            }
        }
    }
    Pair res = dp[0][n-1];
    return res.fir - res.sec;
}
```

Without the state transition equation as a guide, this dynamic programming solution would be completely baffling. But with the detailed explanation above, you should be able to clearly understand what this big chunk of code means.

Also, note that computing `dp[i][j]` depends only on the elements to its left and below it, so there must be room to optimize by converting it to a one-dimensional dp: imagine squashing the two-dimensional plane flat, that is, projecting it onto one dimension. But the one-dimensional `dp` is rather complex and hard to explain, so there's no need to waste your time on it.

## 4. Final summary

This article presented a dynamic programming solution to game theory problems. Such problems generally assume that the game is played between two smart people. The general way to describe this kind of game in code is a two-dimensional dp array, in which tuples represent the optimal decisions of the two players.

The reason for this design is that after the first player makes a choice, they become the second player, and after the opponent makes a choice, the second player becomes the first player. **This switching of roles lets us reuse earlier results, a typical sign of dynamic programming**.

If you've read this far, you should understand the pattern for solving game theory problems with algorithms. When learning algorithms, be sure to focus on the template frameworks, not on ideas that merely look awesome, and don't expect to write an optimal solution right away. Don't be reluctant to use more space, don't optimize too early, and don't be afraid of multi-dimensional arrays. The `dp` array is there to store information and avoid repeated computation, so use it freely until you're satisfied.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Greedy Algorithm: Interval Scheduling](https://labuladong.online/algo/frequency-interview/interval-scheduling/)

</details><hr>





**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)