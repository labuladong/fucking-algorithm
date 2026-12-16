# Weighted Random Selection Algorithm



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [528. Random Pick with Weight](https://leetcode.com/problems/random-pick-with-weight/) | [528. Random Pick with Weight](https://leetcode.cn/problems/random-pick-with-weight/) | 🟠 |
| - | [Sword Offer II 071. Generate Random Numbers by Weight](https://leetcode.cn/problems/cuyjEf/) | 🟠 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Prefix Sum Technique](https://labuladong.online/algo/data-structure/prefix-sum/)
> - [Binary Search Algorithm Code Template](https://labuladong.online/algo/essential-technique/binary-search-framework/)

I wrote this article because of playing the LOL mobile game. A friend of mine complained that the teammates he got matched with in ranked games were terrible. I said that my teammates in ranked all seemed pretty good, not really dragging me down?

My friend said meaningfully: players with a relatively high hidden score, when the ranked queue can't find them teammates of equal strength, get matched with some noobs.

Huh? I thought for a few seconds and felt something was off with this guy. Did he mean my hidden score was low, or that I was the noob?

I immediately demanded that we team up for a game, to prove that I was not the noob, he was. It is not convenient to reveal the result here, so feel free to guess.

After the game I came to write this article, because I had some thoughts about the game's matchmaking mechanism.

![](https://labuladong.online/algo/images/random-weight/images.png)

**I don't know whether the so-called "hidden score" is real. After all, matchmaking is a core part of all competitive games. It must be very complex and can't be handled with just a few simple metrics**.

But if we simplify this "hidden score" mechanism, it becomes an algorithm problem worth thinking about: how does the system do matchmaking with different random probabilities?

Or to put it more simply, how do you make a weighted random selection?

Don't think this is easy. If you are given an array of length `n` and asked to randomly pick an element with equal probability, you certainly know how: just random a number in `[0, n-1]` as the index, and the probability of each element being picked is `1/n`.

But suppose each element has a different weight, and the size of the weight represents the probability of randomly picking that element. How do you write an algorithm to get an element at random?

LeetCode Problem 528 "Random Pick with Weight" is exactly such a problem:

<Problem slug="random-pick-with-weight" />

Let's think about this problem and solve the random selection of elements by weight.







## Solution Approach

First, let's review our past articles related to random algorithms:

The earlier article [Design a Data Structure with Random Deletion](https://labuladong.online/algo/data-structure/random-set/) mainly tests the use of data structures. Moving an element to the end of the array before deleting it each time avoids moving data.

The earlier article [On Random Algorithms in Games](https://labuladong.online/algo/frequency-interview/random-algorithm/) covers the classic "reservoir sampling algorithm", which uses simple math to pick elements with equal probability from an infinite sequence.

In the earlier article [Algorithm Test Tricks](../tech/problem-solving-tips.md), I also shared a trick that cleverly uses probability to maximize the test case pass rate and grab points.

**However, the old articles above can't solve the problem raised in this article. Instead, the earlier article [Prefix Sum Technique](https://labuladong.online/algo/data-structure/prefix-sum/) together with [Binary Search Explained](https://labuladong.online/algo/essential-technique/binary-search-framework/) can solve the weighted random selection algorithm**.

What does this random algorithm have to do with the prefix sum technique and the binary search technique? Let me explain step by step.

Suppose the given weight array is `w = [1,3,2,1]`. We want the probabilities to match the weights, so we can abstract this and draw a colored line segment according to the weights:

![](https://labuladong.online/algo/images/random-weight/1.jpeg)

If I randomly drop a stone on the line segment, and choose the weight index corresponding to whichever color the stone lands on, then isn't the probability of each index being chosen tied to its weight?

**So look carefully at this colored line segment again. What does it look like? Isn't it just a [prefix sum array](https://labuladong.online/algo/data-structure/prefix-sum/)**?

![](https://labuladong.online/algo/images/random-weight/2.jpeg)







Next, how do we simulate throwing a stone onto the line segment?

With random numbers, of course. For example, the values of the prefix sum array `preSum` above range over `[1, 7]`, so generating a random number `target = 5` in this range is like randomly throwing a stone onto this line segment:

![](https://labuladong.online/algo/images/random-weight/3.jpeg)

There is one more issue. `preSum` doesn't contain the element 5. We should choose the smallest element greater than 5, which is 6, that is, index 3 of the `preSum` array:

![](https://labuladong.online/algo/images/random-weight/4.jpeg)

**How do you quickly find the smallest element in an array that is greater than or equal to the target value? The [binary search algorithm](https://labuladong.online/algo/essential-technique/binary-search-framework/) is just what we want**.

That covers the core idea of this problem. It mainly consists of these steps:

1. Generate the prefix sum array `preSum` from the weight array `w`.

2. Generate a random number within the range of `preSum`, and use binary search to find the index of the smallest element greater than or equal to this random number.

3. Finally, subtract one from this index (because the prefix sum array has an index offset of one), and it can be used as the index into the weight array, which is the final answer:

![](https://labuladong.online/algo/images/random-weight/5.jpeg)







## Solution Code

The idea above shouldn't be hard to understand, but there are plenty of pitfalls when writing the code.

You should know that problems involving open and closed intervals, index offsets, and binary search require very precise control over the details of the algorithm. Otherwise, all kinds of hard-to-find bugs will appear.

Now let's dig into the details, continuing with the previous example:

![](https://labuladong.online/algo/images/random-weight/3.jpeg)

Take this `preSum` array. In what range do you think the random number `target` should be? The closed interval `[0, 7]` or the left-closed, right-open interval `[0, 7)`?

Neither. It should be chosen from the closed interval `[1, 7]`, **because the 0 in the prefix sum array is essentially a placeholder**. Think about it carefully:

![](https://labuladong.online/algo/images/random-weight/6.jpeg)

So the code should be written like this:

```java
int n = preSum.length;
// target ranges over the closed interval [1, preSum[n - 1]]
int target = rand.nextInt(preSum[n - 1]) + 1;
```

Next, to find the index of the smallest element in `preSum` greater than or equal to `target`, which variety of binary search should we use? The one that searches for the left boundary or the one that searches for the right boundary?

We should actually use the binary search that searches for the left boundary:

```java
// binary search for the left boundary
int left_bound(int[] nums, int target) {
    if (nums.length == 0) return -1;
    int left = 0, right = nums.length;
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) {
            right = mid;
        } else if (nums[mid] < target) {
            left = mid + 1;
        } else if (nums[mid] > target) {
            right = mid;
        }
    }
    return left;
}
```

The earlier article [Binary Search Explained](https://labuladong.online/algo/essential-technique/binary-search-framework/) focused on the case where the target element appears multiple times in the array, and didn't go into detail about the case where the target element doesn't exist. Let me add that here.

**When the target element `target` doesn't exist in the array `nums`, the return value of the left-boundary binary search can be interpreted in the following ways**:

1. The returned value is the index of the smallest element in `nums` greater than or equal to `target`.

2. The returned value is the index at which `target` should be inserted into `nums`.

3. The returned value is the number of elements in `nums` smaller than `target`.

For example, searching for `target = 4` in the sorted array `nums = [2,3,5,7]`, the left-boundary binary search returns 2. Plug this into the statements above, and they are all correct.

So the three interpretations above are all equivalent and can be used flexibly depending on the problem. Obviously, here we need the first one.

To sum up, we can write the final solution code:

```java
class Solution {
    // prefix sum array
    private int[] preSum;
    private Random rand = new Random();
    
    public Solution(int[] w) {
        int n = w.length;
        // build the prefix sum array, offset by one to leave room for preSum[0]
        preSum = new int[n + 1];
        preSum[0] = 0;
        // preSum[i] = sum(w[0..i-1])
        for (int i = 1; i <= n; i++) {
            preSum[i] = preSum[i - 1] + w[i - 1];
        }
    }
    
    public int pickIndex() {
        int n = preSum.length;
        // Java's nextInt(n) method generates a random integer in [0, n)
        // adding one means randomly choosing a number in the closed interval [1, preSum[n - 1]]
        int target = rand.nextInt(preSum[n - 1]) + 1;
        // get the index of target in the prefix sum array preSum
        // don't forget that the prefix sum array preSum and the original array w have an index offset of one
        return left_bound(preSum, target) - 1;
    }

    // binary search for the left boundary
    private int left_bound(int[] nums, int target) {
        int left = 0, right = nums.length;
        while (left < right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] == target) {
                right = mid;
            } else if (nums[mid] < target) {
                left = mid + 1;
            } else if (nums[mid] > target) {
                right = mid;
            }
        }
        return left;
    }
}
```

With the groundwork above, I believe you can fully understand this code, and this random weight problem is solved.

Readers often leave comments joking that they "cloud-solve" problems by reading my articles: once they finish reading, they get it, and there is no need to solve the problems by hand.

But what I want to say is that for many problems, you get the idea as soon as it is explained, but if you go a little deeper, many details may have pitfalls. The problem in this article is one example. So I still recommend practicing more and summarizing more.









<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Enhance a Hash Table with an Array (ArrayHashMap)](https://labuladong.online/algo/data-structure-basic/hashtable-with-array/)
 - [On Random Algorithms in Games](https://labuladong.online/algo/frequency-interview/random-algorithm/)

</details><hr>





**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)