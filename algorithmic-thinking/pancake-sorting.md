# Pancake Sorting Algorithm



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [969. Pancake Sorting](https://leetcode.com/problems/pancake-sorting/) | [969. Pancake Sorting](https://leetcode.cn/problems/pancake-sorting/) | 🟠 |

**-----------**



LeetCode problem 969 "Pancake Sorting" is a very interesting practical problem: suppose there are `n` pancakes of **different sizes** on a plate. How do you use a spatula to flip them several times so that the pancakes are in order of size (small ones on top, large ones at the bottom)?

![](https://labuladong.online/algo/images/pancakeSort/1.jpg)

Imagine flipping a stack of pancakes with a spatula. There is actually a restriction: each time we can only flip some number of pancakes at the top:

![](https://labuladong.online/algo/images/pancakeSort/2.png)

Our question is, **how do we use an algorithm to get a sequence of flips that puts the pancake stack in order**?

First, we need to abstract this problem and use an array to represent the pancake stack:

<Problem slug="pancake-sorting" />

How do we solve this problem? It is actually similar to the previous article [Reversing Part of a Linked List Recursively](https://labuladong.online/algo/data-structure/reverse-linked-list-recursion/), in that it also requires **recursive thinking**.

### 1. Analysis

Why do we say this problem is recursive in nature? For example, suppose we need to implement a function like this:

```java
// cakes is a stack of pancakes, the function sorts the first n pancakes
void sort(int[] cakes, int n);
```

If we find the largest of the first `n` pancakes and then manage to flip it to the very bottom:

![](https://labuladong.online/algo/images/pancakeSort/3.jpg)

then the size of the original problem is reduced, and we just call `pancakeSort(A, n-1)` recursively:

![](https://labuladong.online/algo/images/pancakeSort/4.jpg)

Next, how do we sort the `n - 1` pancakes above? Again, first find the largest pancake among them, put it at the bottom, and then recursively call `pancakeSort(A, n-1-1)`...

See, this is the recursive nature. To summarize the approach:

1. Find the largest of the `n` pancakes.

2. Move this largest pancake to the very bottom.

3. Recursively call `pancakeSort(A, n - 1)`.

Base case: when `n == 1`, sorting 1 pancake needs no flipping.

Then there is one last question: **how do we flip a certain pancake to the end**?

It is actually simple. For example, suppose the 3rd pancake is the largest and we want to move it to the end, that is, to the `n`-th position. We can do this:

1. Use the spatula to flip the first 3 pancakes, so the largest one is flipped to the very top.

2. Use the spatula to flip all of the first `n` pancakes, so the largest one is flipped to the `n`-th position, which is the last one.

Once you understand these two steps, you can basically write the solution. However, the problem asks us to output the specific sequence of flip operations. This is also simple: just record each flip as you make it.    

### 2. Code Implementation

Just implement the approach above in code. The only thing to note is that array indices start from 0, while the result we return counts from 1.

```java
class Solution {
    // record the sequence of flip operations
    LinkedList<Integer> res = new LinkedList<>();

    public List<Integer> pancakeSort(int[] cakes) {
        sort(cakes, cakes.length);
        return res;
    }

    void sort(int[] cakes, int n) {
        // base case
        if (n == 1) return;
        
        // find the index of the largest pancake
        int maxCake = 0;
        int maxCakeIndex = 0;
        for (int i = 0; i < n; i++)
            if (cakes[i] > maxCake) {
                maxCakeIndex = i;
                maxCake = cakes[i];
            }
        
        // first flip, flip the largest pancake to the top
        reverse(cakes, 0, maxCakeIndex);
        res.add(maxCakeIndex + 1);
        // second flip, flip the largest pancake to the bottom
        reverse(cakes, 0, n - 1);
        res.add(n);

        // recursive call
        sort(cakes, n - 1);
    }

    void reverse(int[] arr, int i, int j) {
        while (i < j) {
            int temp = arr[i];
            arr[i] = arr[j];
            arr[j] = temp;
            i++; j--;
        }
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/pancake-sorting/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌟 Code Visualization 🌟</strong>
</summary>
</details>
</a>
<hr/>



With the detailed explanation above, this code should be quite clear.

The time complexity of the algorithm is easy to calculate. There are `n` recursive calls, and each recursive call needs one for loop with time complexity O(n), so the total complexity is O(n^2).

**Finally, we can think about a question**: with our approach, the length of the resulting operation sequence should be `2(n - 1)`, because each recursion does 2 flips and records the operations, and there are `n` levels of recursion in total. But since the base case returns directly without flipping, the length of the final operation sequence should be a fixed `2(n - 1)`.

Obviously, this result is not optimal (shortest). For example, for a stack of pancakes `[3,2,4,1]`, our algorithm gives the flip sequence `[3,4,2,3,1,2]`, but the fastest way to flip should be `[2,3,4]`:

```
initial state  : [3,2,4,1]
flip first 2   : [2,3,4,1]
flip first 3   : [4,3,2,1]
flip first 4   : [1,2,3,4]
```

If your algorithm were required to calculate the **shortest** operation sequence for sorting the pancakes, how would you calculate it? In other words, what is the core idea for solving this kind of problem that asks for an optimal solution, and what algorithm technique must be used?

Feel free to share your thoughts.









**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)