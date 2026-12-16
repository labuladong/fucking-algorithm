# One Method to Solve All LeetCode House Robber Problems



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [198. House Robber](https://leetcode.com/problems/house-robber/) | [198. House Robber](https://leetcode.cn/problems/house-robber/) | 🟠 |
| [213. House Robber II](https://leetcode.com/problems/house-robber-ii/) | [213. House Robber II](https://leetcode.cn/problems/house-robber-ii/) | 🟠 |
| [337. House Robber III](https://leetcode.com/problems/house-robber-iii/) | [337. House Robber III](https://leetcode.cn/problems/house-robber-iii/) | 🟠 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Binary Tree Algorithms (Core Principles)](https://labuladong.online/algo/essential-technique/binary-tree-summary/)
> - [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/)

Today let's talk about the "House Robber" series of problems. This series is a fairly representative set of dynamic programming problems that take some technique.

There are three problems in the House Robber series, and their difficulty is well designed, going deeper step by step. The first is a fairly standard dynamic programming problem, the second adds the condition of a circular array, and the third is even more brilliant: it combines the bottom-up and top-down dynamic programming solutions with binary trees. I find it very instructive.

Let's start the analysis with the first one.

## House Robber I

LeetCode problem 198, "House Robber", is as follows:

There is a row of houses on the street, represented by an array `nums` of non-negative integers, where each element `nums[i]` is the amount of cash in house `i`. You are a professional robber and want to steal **as much** cash as possible from these houses, but **adjacent houses can't be robbed at the same time**, otherwise the alarm will go off and you're done for.

Please write an algorithm to calculate the maximum amount of cash you can steal without triggering the alarm. The function signature is as follows:

```java
int rob(int[] nums);
```

For example, given `nums=[2,1,7,9,3,1]`, the algorithm returns 12. The robber can rob the three houses `nums[0], nums[3], nums[5]`, and the total cash is 2 + 9 + 1 = 12, which is the optimal choice.

The problem is easy to understand, and the signs of dynamic programming are obvious. As summarized in our earlier article [Dynamic Programming Explained](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/), **solving a dynamic programming problem is about finding the "states" and "choices", and that's all**.







Imagine you are this professional robber, walking past this row of houses from left to right. In front of each house you have two **choices**: rob it or don't rob it.

If you rob this house, then you **definitely** can't rob the next adjacent house, and can only start making choices again from the house after the next one.

If you don't rob this house, you can walk to the next house and continue making choices.

After you walk past the last house, there is nothing left to rob, so the money you can get is obviously 0 (**base case**).

The logic above is simple, right? In fact, we have already identified the "state" and the "choices": **the index of the house in front of you is the state, and robbing or not robbing is the choice**.

![](https://labuladong.online/algo/images/robber/1.jpg)

Of the two choices, always pick the larger result, and what you get in the end is the most money you can rob:

```java
class Solution {
    // main function
    public int rob(int[] nums) {
        return dp(nums, 0);
    }

    // definition: return the maximum value that can be robbed from nums[start..]
    private int dp(int[] nums, int start) {
        if (start >= nums.length) {
            return 0;
        }
        
        int res = Math.max(
                // don't rob, go to the next house
                dp(nums, start + 1), 
                // rob, go to the house after the next one
                nums[start] + dp(nums, start + 2)
            );
        return res;
    }
}
```

With the state transition clear, we can see that there are overlapping subproblems for the same `start` position, as in the figure below:

![](https://labuladong.online/algo/images/robber/2.jpg)

The robber can reach this position through several different choices. If we go into the recursion every time we get here, isn't that a waste of time? So there are overlapping subproblems, which can be optimized with a memo:

```java
class Solution {

    private int[] memo;
    // main function
    public int rob(int[] nums) {
        // initialize the memo
        memo = new int[nums.length];
        Arrays.fill(memo, -1);
        // the robber starts robbing from house 0
        return dp(nums, 0);
    }

    // definition: return the maximum value that can be robbed from dp[start..]
    private int dp(int[] nums, int start) {
        if (start >= nums.length) {
            return 0;
        }
        // avoid repeated calculation
        if (memo[start] != -1) return memo[start];
        
        int res = Math.max(
            dp(nums, start + 1), 
            dp(nums, start + 2) + nums[start]
        );
        // store in the memo
        memo[start] = res;
        return res;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/house-robber/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🎃 Code Visualization 🎃</strong>
</summary>
</details>
</a>
<hr/>



This is the top-down dynamic programming solution. With a slight modification, we can also write the **bottom-up** solution:

```java
class Solution {
    public int rob(int[] nums) {
        int n = nums.length;
        // dp[i] = x means:
        // starting the robbery from house i, the maximum money that can be robbed is x
        // base case: dp[n] = 0
        int[] dp = new int[n + 2];
        for (int i = n - 1; i >= 0; i--) {
            dp[i] = Math.max(dp[i + 1], nums[i] + dp[i + 2]);
        }
        return dp[0];
    }
}
```

We also notice that the state transition only depends on the two states nearest to `dp[i]`, so we can optimize further and reduce the space complexity to O(1).

```java
class Solution {
    public int rob(int[] nums) {
        int n = nums.length;
        // record dp[i+1] and dp[i+2]
        int dp_i_1 = 0, dp_i_2 = 0;
        // record dp[i]
        int dp_i = 0; 
        for (int i = n - 1; i >= 0; i--) {
            dp_i = Math.max(dp_i_1, nums[i] + dp_i_2);
            dp_i_2 = dp_i_1;
            dp_i_1 = dp_i;
        }
        return dp_i;
    }
}
```

The process above was explained in detail in our [Dynamic Programming Explained](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/), and I believe everyone can do it with ease by now. What I find interesting is the follow-up to this problem, which requires some clever adaptation of our current idea.

## House Robber II

LeetCode problem 213, "House Robber II", has basically the same description as the previous problem. The robber still can't rob adjacent houses, and the input is still an array, but you are told that **these houses are not in a row, but arranged in a circle**.

In other words, the first house and the last house are now also adjacent and can't both be robbed. For example, given the input array `nums=[2,3,2]`, the algorithm should return 3 instead of 4, because the first and last houses can't be robbed at the same time.

This constraint doesn't look hard to handle. Our earlier article [Summary of Monotonic Stack Problems](https://labuladong.online/algo/data-structure/monotonic-stack/) described a way to deal with circular arrays, so how do we handle it in this problem?

First, the first and last houses can't be robbed at the same time, so there are only three different cases: neither is robbed; the first house is robbed and the last is not; or the last house is robbed and the first is not.

![](https://labuladong.online/algo/images/robber/3.jpg)

Then it's simple: whichever of these three cases gives the largest result is the final answer! Actually, we don't need to compare all three cases. Comparing case two and case three is enough, **because these two cases leave more room for choosing houses than case one. The money in the houses is non-negative, so with more room to choose, the result of the optimal decision certainly won't be smaller**.

So we only need to slightly modify the previous solution:

```java
class Solution {
    public int rob(int[] nums) {
        int n = nums.length;
        if (n == 1) return nums[0];
        return Math.max(robRange(nums, 0, n - 2), 
                        robRange(nums, 1, n - 1));
    }

    // definition: return the maximum value that can be robbed from the closed interval [start,end]
    int robRange(int[] nums, int start, int end) {
        int n = nums.length;
        int dp_i_1 = 0, dp_i_2 = 0;
        int dp_i = 0;
        for (int i = end; i >= start; i--) {
            dp_i = Math.max(dp_i_1, nums[i] + dp_i_2);
            dp_i_2 = dp_i_1;
            dp_i_1 = dp_i;
        }
        return dp_i;
    }
}
```

With that, the second problem is also solved.

## House Robber III

LeetCode problem 337, "House Robber III", finds yet another way to change things up. This time the robber finds that the houses are not in a row, not in a circle, but in a binary tree! The houses are on the nodes of the binary tree, and two connected houses can't be robbed at the same time. This really is the legendary high-IQ crime. The function signature is as follows:

```java
int rob(TreeNode root);
```

For example, if the input is the binary tree below:

```
     3
    / \
   2   3
    \   \ 
     3   1
```

The algorithm should return 7, because robbing the houses on the first and third levels gives the maximum amount 3 + 3 + 1 = 7.

If the input is the binary tree below:

```
     3
    / \
   4   5
  / \   \ 
 1   3   1
```

Then the algorithm should return 9, because robbing the houses on the second level gives the maximum amount 4 + 5 = 9.

The overall idea hasn't changed at all. We still choose between robbing and not robbing, and take the choice with the larger gain. We can even write the code directly following this pattern:

```java
class Solution {
    Map<TreeNode, Integer> memo = new HashMap<>();
    public int rob(TreeNode root) {
        if (root == null) return 0;
        // use a memo to eliminate overlapping subproblems
        if (memo.containsKey(root)) 
            return memo.get(root);
        // rob, then go to the houses after the next ones
        int do_it = root.val
            + (root.left == null ? 
                0 : rob(root.left.left) + rob(root.left.right))
            + (root.right == null ? 
                0 : rob(root.right.left) + rob(root.right.right));
        // don't rob, then go to the next houses
        int not_do = rob(root.left) + rob(root.right);
        
        int res = Math.max(do_it, not_do);
        memo.put(root, res);
        return res;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/house-robber-iii/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>👾 Code Visualization 👾</strong>
</summary>
</details>
</a>
<hr/>



Let's analyze the time complexity. Although this recursive structure looks like a 4-ary tree, thanks to the memo, the recursive function really just traverses each node and never enters the same node multiple times. So the time complexity is still $O(N)$, where `N` is the number of nodes in the tree. The space complexity is the size of the memo, i.e. $O(N)$.

If you are confused about time/space complexity analysis, see [A Practical Guide to Time and Space Complexity Analysis](https://labuladong.online/algo/essential-technique/complexity-analysis/).

But the clever thing about this problem is that there is an even more elegant solution. For example, a reader posted this solution in the comments:

```java
class Solution {
    int rob(TreeNode root) {
        int[] res = dp(root);
        return Math.max(res[0], res[1]);
    }

    // return an array arr of size 2
    // arr[0] is the maximum money obtained if root is not robbed
    // arr[1] is the maximum money obtained if root is robbed
    int[] dp(TreeNode root) {
        if (root == null)
            return new int[]{0, 0};
        int[] left = dp(root.left);
        int[] right = dp(root.right);
        // rob, so the next houses can't be robbed
        int rob = root.val + left[0] + right[0];
        // don't rob, so the next houses may or may not be robbed, depending on the gain
        int not_rob = Math.max(left[0], left[1])
                    + Math.max(right[0], right[1]);
        
        return new int[]{not_rob, rob};
    }
}
```

The time complexity is still $O(N)$, and the space complexity is only the space needed by the recursion stack, i.e. the height of the tree $O(H)$. No extra space for a memo is needed.

You see, his idea is different from ours. He changed the definition of the recursive function and slightly adjusted the idea so that the logic is self-consistent. It still gets the correct answer, and the code is more elegant. This is the clever use of the postorder position described in our earlier article [Binary Tree Thinking (Core Principles)](https://labuladong.online/algo/essential-technique/binary-tree-summary/).

In fact, this solution runs much faster than ours, even though the time complexity is the same in terms of algorithm analysis. The reason is that it doesn't use an extra memo, which reduces the overhead of data operations, so it is faster in practice.








<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| - | [Sword Offer II 089. House Robber](https://leetcode.cn/problems/Gu0c2T/?show=1) | 🟠 |
| - | [Sword Offer II 090. House Robber II](https://leetcode.cn/problems/PzWKhm/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)