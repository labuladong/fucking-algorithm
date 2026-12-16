# A Thinking Framework for Applying Binary Search in Practice



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [1011. Capacity To Ship Packages Within D Days](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/) | [1011. Capacity To Ship Packages Within D Days](https://leetcode.cn/problems/capacity-to-ship-packages-within-d-days/) | 🟠 |
| [410. Split Array Largest Sum](https://leetcode.com/problems/split-array-largest-sum/) | [410. Split Array Largest Sum](https://leetcode.cn/problems/split-array-largest-sum/) | 🔴 |
| [875. Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/) | [875. Koko Eating Bananas](https://leetcode.cn/problems/koko-eating-bananas/) | 🟠 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Binary Search Algorithm Code Template](https://labuladong.online/algo/essential-technique/binary-search-framework/)

In [Binary Search Algorithm Code Template](https://labuladong.online/algo/essential-technique/binary-search-framework/), we studied the details of binary search and explored three cases, "searching for an element", "searching for the left boundary", and "searching for the right boundary", to teach you how to write correct, bug-free binary search algorithms.

**But the binary search code framework summarized there is limited to the basic scenario of "searching for a given element in a sorted array". Real algorithm problems are not so direct, and you may not even see that a problem can be solved with binary search**.

So this article summarizes a framework for applying binary search, to help you think and analyze in an orderly way when you meet practical problems related to binary search, and work out the answer step by step.







## The Original Binary Search Code

The prototype of binary search is to search for an element `target` in a "**sorted array**" and return its index.

If the element does not exist, you can return some special value. Details like this can be handled by slightly adjusting the algorithm.

There is another important question. If there are multiple `target` elements in the "**sorted array**", they must be next to each other. Should the algorithm then return the index of the leftmost `target` or of the rightmost `target`? This is what we call "searching for the left boundary" and "searching for the right boundary", and it can also be done by slightly adjusting the code.

**The earlier article [Binary Search Algorithm Code Template](https://labuladong.online/algo/essential-technique/binary-search-framework/) explored the questions above in detail. If you are still unclear about this part, I suggest reviewing it**. If you already understand the basic binary search algorithm, you can read on.

**In actual algorithm problems, the two scenarios used most often are "searching for the left boundary" and "searching for the right boundary"**. You are rarely asked just to "search for an element".

This is because algorithm problems usually ask for an extreme value, such as the "minimum speed" for eating bananas or the "minimum carrying capacity" of a ship. The process of finding an extreme value is necessarily a process of searching for a boundary, so next we will analyze the code of these two boundary-searching binary search algorithms in detail.

> [!NOTE]
> Note that the binary search in this article is always written with a left-closed, right-open interval. If you are used to closing both ends, you can rewrite the code yourself.

The code for the binary search algorithm that "searches for the left boundary" is as follows:

```java
// search for the left boundary
int left_bound(int[] nums, int target) {
    if (nums.length == 0) return -1;
    int left = 0, right = nums.length;
    
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) {
            // when target is found, shrink the right boundary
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

Suppose the input array is `nums = [1,2,3,3,3,5,7]` and the element to search for is `target = 3`. Then the algorithm returns index 2.

If we draw a picture, it looks like this:

![](https://labuladong.online/algo/images/binary-search-in-action/1.jpeg)

The code for the binary search algorithm that "searches for the right boundary" is as follows:

```java
// search for the right boundary
int right_bound(int[] nums, int target) {
    if (nums.length == 0) return -1;
    int left = 0, right = nums.length;

    while (left < right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) {
            // when target is found, shrink the left boundary
            left = mid + 1;
        } else if (nums[mid] < target) {
            left = mid + 1;
        } else if (nums[mid] > target) {
            right = mid;
        }
    }
    return left - 1;
}
```

With the same input as above, the algorithm returns index 4. If we draw a picture, it looks like this:

![](https://labuladong.online/algo/images/binary-search-in-action/2.jpeg)

OK, all of the above is review, and I think readers who have made it here should understand it. Remember the pictures above: any problem that can be abstracted into them can be solved with binary search.







## Generalizing Binary Search Problems

What kinds of problems can be solved with binary search?

**First, you need to abstract from the problem an independent variable `x`, a function `f(x)` of `x`, and a target value `target`**.

At the same time, `x, f(x), target` must satisfy the following conditions:

**1. `f(x)` must be a monotonic function of `x` (either increasing or decreasing is fine)**.

**2. The problem asks you to compute the value of `x` when the constraint `f(x) == target` is satisfied**.

These rules sound a bit abstract, so here is a concrete example:

Given a sorted array `nums` in ascending order and a target element `target`, compute the index of `target` in the array. If there are multiple target elements, return the smallest index.

This is the basic problem type "searching for the left boundary". The solution code was written above, but what are `x, f(x), target` here?

We can treat the index of an element in the array as the independent variable `x`, and then the function `f(x)` can be set up like this:

```java
// function f(x) is a monotonically increasing function of the independent variable x
// the parameter nums never changes, so it can be ignored and doesn't count as an independent variable
int f(int x, int[] nums) {
    return nums[x];
}
```

In fact, this function `f` just accesses the array `nums`. Because the given array `nums` is sorted in ascending order, the function `f(x)` is monotonically increasing in `x`.

Finally, what does the problem ask us to find? Isn't it the leftmost index of the element `target`?

Isn't that the same as asking "what is the minimum `x` that satisfies `f(x) == target`"?

Here is a picture:

![](https://labuladong.online/algo/images/binary-search-in-action/3.jpeg)

**If you can abstract an algorithm problem into this picture, you can apply binary search to it**.

The code is as follows:

```java
// function f is a monotonically increasing function of the independent variable x
int f(int x, int[] nums) {
    return nums[x];
}

int left_bound(int[] nums, int target) {
    if (nums.length == 0) return -1;
    int left = 0, right = nums.length;
    
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (f(mid, nums) == target) {
            // when target is found, shrink the right boundary
            right = mid;
        } else if (f(mid, nums) < target) {
            left = mid + 1;
        } else if (f(mid, nums) > target) {
            right = mid;
        }
    }
    return left;
}
```

This code is actually redundant. It slightly adjusts the regular binary search code by wrapping the direct access to `nums[mid]` in a function `f`. But doing so lets us abstract a framework for using the binary search idea in concrete algorithm problems.

## A Framework for Applying Binary Search

To solve a concrete algorithm problem with binary search, you can start thinking from the following code framework:

```java
// function f is a monotonic function of the independent variable x
int f(int x) {
    // ...
}

// main function, finds the extreme value of x under the constraint f(x) == target
int solution(int[] nums, int target) {
    if (nums.length == 0) return -1;
    // ask yourself: what is the minimum value of the independent variable x?
    int left = ...;
    // ask yourself: what is the maximum value of the independent variable x?
    int right = ... + 1;
    
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (f(mid) == target) {
            // ask yourself: does the problem ask for the left boundary or the right boundary?
            // ...
        } else if (f(mid) < target) {
            // ask yourself: how do I make f(x) larger?
            // ...
        } else if (f(mid) > target) {
            // ask yourself: how do I make f(x) smaller?
            // ...
        }
    }
    return left;
}
```

Specifically, solving a problem with binary search takes the following steps:

**1. Determine what `x, f(x), target` are, and write the code for the function `f`**.

**2. Find the value range of `x` as the search interval of the binary search, and initialize the `left` and `right` variables**.

**3. Based on what the problem asks for, determine whether to use the binary search for the left boundary or for the right boundary, and write the solution code**.

Let's go through this process with a few example problems.

## Example 1: Koko Eating Bananas

This is LeetCode problem 875 "Koko Eating Bananas":

<Problem slug="koko-eating-bananas" />

Koko can eat at most one pile of bananas per hour. If she can't finish the pile, she leaves the rest for the next hour. If she finishes the pile and still has an appetite, she still waits until the next hour to eat the next pile.

She wants to finish all the bananas before the guards come back. We need to determine the **minimum speed `K`** at which she eats bananas. The function signature is as follows:

```java
int minEatingSpeed(int[] piles, int H);
```

So for this problem, how do we use the pattern we just summarized to write the binary search solution?

Just think it through step by step:

**1. Determine what `x, f(x), target` are, and write the code for the function `f`**.

What is the independent variable `x`? Recall the function graph from before: the essence of binary search is searching for the independent variable.

So whatever the problem asks for, set that as the independent variable. Koko's eating speed is the independent variable `x`.

Then what is the function `f(x)` that is monotonic in `x`?

Obviously, the faster she eats, the less time she needs to finish all the piles, so speed and time have a monotonic relationship.

So the function `f(x)` can be defined like this:

If the eating speed is `x` bananas/hour, then it takes `f(x)` hours to finish all the bananas.

The code is as follows:

```java
// definition: at speed x, it takes f(x) hours to finish all the bananas
// f(x) decreases monotonically as x increases
long f(int[] piles, int x) {
    long hours = 0;
    for (int i = 0; i < piles.length; i++) {
        hours += piles[i] / x;
        if (piles[i] % x > 0) {
            hours++;
        }
    }
    return hours;
}
```

> [!NOTE]
> Why is the return type of `f(x)` `long`? Look at the data range given in the problem and the logic of the function `f`. The maximum element in the `piles` array is 10^9, and there are at most 10^4 elements, so when `x` is 1, the `hours` variable is added up to the order of 10^13, which exceeds the maximum value of the `int` type (on the order of 2x10^9). So we use `long` here to avoid possible integer overflow.

`target` is obvious: the time limit `H` for eating bananas is naturally `target`, the maximum constraint on the return value of `f(x)`.

**2. Find the value range of `x` as the search interval of the binary search, and initialize the `left` and `right` variables**.

What is Koko's minimum eating speed? And the maximum?

Obviously, the minimum speed should be 1 and the maximum speed is the maximum element in the `piles` array, because she can eat at most one pile per hour, and a bigger appetite is of no use.

You have two options here. Either use a for loop to traverse the `piles` array and compute the maximum, or look at the constraints of the problem to see the value range of the elements in `piles`, and initialize `right` to a value outside that range.

I choose the second. The problem says `1 <= piles[i] <= 10^9`, so I can determine the boundaries of the binary search interval:

```java
public int minEatingSpeed(int[] piles, int H) {
    int left = 1;
    // note: I use the left-closed, right-open binary search, right is an open bound, so add one
    int right = 1000000000 + 1;

    // ...
}
```

Because binary search has logarithmic complexity, the algorithm is still very efficient even if `right` is a very large value.

**3. Based on what the problem asks for, determine whether to use the binary search for the left boundary or for the right boundary, and write the solution code**.

Now we have determined that the independent variable `x` is the eating speed, `f(x)` is a monotonically decreasing function, and `target` is the time limit `H` for eating bananas. The problem asks for the minimum speed, so `x` should be as small as possible:

![](https://labuladong.online/algo/images/binary-search-in-action/4.jpeg)

This is just the binary search for the left boundary. But note that `f(x)` is monotonically decreasing, so don't apply the framework with your eyes closed. Think with the picture above and write the code:

```java
class Solution {
    public int minEatingSpeed(int[] piles, int H) {
        int left = 1;
        int right = 1000000000 + 1;
        
        while (left < right) {
            int mid = left + (right - left) / 2;
            if (f(piles, mid) == H) {
                // searching for the left boundary, so shrink the right boundary
                right = mid;
            } else if (f(piles, mid) < H) {
                // need to make the return value of f(x) larger
                right = mid;
            } else if (f(piles, mid) > H) {
                // need to make the return value of f(x) smaller
                left = mid + 1;
            }
        }
        return left;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/koko-eating-bananas/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🍭 Code Visualization 🍭</strong>
</summary>
</details>
</a>
<hr/>



> [!TIP]
> Here I use the left-closed, right-open binary search. If you want to close both ends, just change the initial value of `right` and the logic for updating `right`:
> 
> 
> 
> 
> 
> ```java
> // binary search with both ends closed
> int minEatingSpeed(int[] piles, int H) {
>     int left = 1;
>     // right is a closed bound, so change it to the maximum possible value here
>     int right = 1000000000;
> 
>     // right is a closed bound, so change it to <= here
>     while (left <= right) {
>         int mid = left + (right - left) / 2;
>         if (f(piles, mid) <= H) {
>             // right is a closed bound, so use mid - 1 here
>             right = mid - 1;
>         } else {
>             left = mid + 1;
>         }
>     }
>     return left;
> }
> ```
> 
> 
> 
> The details of this algorithm were analyzed thoroughly in the earlier article [Binary Search Algorithm Code Template](https://labuladong.online/algo/essential-technique/binary-search-framework/), so I won't expand on them here.

With that, this problem is solved. The extra if branches in our code framework are mainly there to help understanding. After writing a correct solution, I suggest merging the extra branches to make the algorithm run faster:

```java
class Solution {
    public int minEatingSpeed(int[] piles, int H) {
        int left = 1;
        int right = 1000000000 + 1;
        
        while (left < right) {
            int mid = left + (right - left) / 2;
            if (f(piles, mid) <= H) {
                right = mid;
            } else {
                left = mid + 1;
            }
        }
        return left;
    }

    // f(x) decreases monotonically as x increases
    long f(int[] piles, int x) {
        long hours = 0;
        for (int i = 0; i < piles.length; i++) {
            hours += piles[i] / x;
            if (piles[i] % x > 0) {
                hours++;
            }
        }
        return hours;
    }
}
```

## Example 2: Shipping Packages

Now let's look at LeetCode problem 1011 "Capacity To Ship Packages Within D Days":

<Problem slug="capacity-to-ship-packages-within-d-days" />

All packages must be shipped in order within `D` days, and packages cannot be split. How do we determine the minimum carrying capacity for shipping?

The function signature is as follows:

```java
int shipWithinDays(int[] weights, int days);
```

As with the previous problem, just follow the process:

**1. Determine what `x, f(x), target` are, and write the code for the function `f`**.

Whatever the problem asks for is the independent variable, so the ship's carrying capacity is the independent variable `x`.

The number of shipping days is inversely related to the carrying capacity, so we can let `f(x)` compute the number of days needed with a carrying capacity of `x`. Then `f(x)` is monotonically decreasing.

The function `f(x)` is implemented as follows:

```java
// definition: when the shipping capacity is x, it takes f(x) days to ship all the cargo
// f(x) decreases monotonically as x increases
int f(int[] weights, int x) {
    int days = 0;
    for (int i = 0; i < weights.length; ) {
        // load as much cargo as possible
        int cap = x;
        while (i < weights.length) {
            if (cap < weights[i]) break;
            else cap -= weights[i];
            i++;
        }
        days++;
    }
    return days;
}
```

For this problem, `target` is obviously the number of shipping days `D`. We need to compute the minimum carrying capacity of the ship under the constraint `f(x) == D`.

**2. Find the value range of `x` as the search interval of the binary search, and initialize the `left` and `right` variables**.

What is the minimum carrying capacity of the ship? What is the maximum?

Obviously, the minimum carrying capacity should be the maximum element in the `weights` array, because each trip must carry at least one package. It can't be that a package doesn't fit.

The maximum carrying capacity is obviously the sum of all elements in the `weights` array, i.e. shipping all packages at once.

This determines the search interval `[left, right)`:

```java
int shipWithinDays(int[] weights, int days) {
    int left = 0;
    // note: right is an open bound, so add one
    int right = 1;
    for (int w : weights) {
        left = Math.max(left, w);
        right += w;
    }
    
    // ...
}
```

**3. Based on what the problem asks for, determine whether to use the binary search for the left boundary or for the right boundary, and write the solution code**.

Now we have determined that the independent variable `x` is the ship's carrying capacity, `f(x)` is a monotonically decreasing function, and `target` is the limit on total shipping days `D`. The problem asks for the minimum carrying capacity, so `x` should be as small as possible:

![](https://labuladong.online/algo/images/binary-search-in-action/5.jpeg)

This is just the binary search for the left boundary. With the picture above, we can write the binary search code:

```java
public int shipWithinDays(int[] weights, int days) {
    int left = 0;
    // note: right is an open bound, so add one
    int right = 1;
    for (int w : weights) {
        left = Math.max(left, w);
        right += w;
    }
    
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (f(weights, mid) == days) {
            // searching for the left boundary, so shrink the right boundary
            right = mid;
        } else if (f(weights, mid) < days) {
            // need to make the return value of f(x) larger
            right = mid;
        } else if (f(weights, mid) > days) {
            // need to make the return value of f(x) smaller
            left = mid + 1;
        }
    }
    
    return left;
}
```

At this point, the solution to this problem is also written. Let's merge the extra if branches to make the code run faster. The final code is as follows:

```java
class Solution {
    public int shipWithinDays(int[] weights, int days) {
        int left = 0;
        int right = 1;
        for (int w : weights) {
            left = Math.max(left, w);
            right += w;
        }

        while (left < right) {
            int mid = left + (right - left) / 2;
            if (f(weights, mid) <= days) {
                right = mid;
            } else {
                left = mid + 1;
            }
        }

        return left;
    }

    int f(int[] weights, int x) {
        int days = 0;
        for (int i = 0; i < weights.length; ) {
            int cap = x;
            while (i < weights.length) {
                if (cap < weights[i]) break;
                else cap -= weights[i];
                i++;
            }
            days++;
        }
        return days;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/capacity-to-ship-packages-within-d-days/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🎃 Code Visualization 🎃</strong>
</summary>
</details>
</a>
<hr/>



## Example 3: Split Array

Let's get hands-on with LeetCode problem 410 "Split Array Largest Sum", whose difficulty is Hard:

<Problem slug="split-array-largest-sum" />

The function signature is as follows:

```java
int splitArray(int[] nums, int m);
```

This problem is somewhat similar to a classic dynamic programming problem from an earlier article, [Egg Drop](https://labuladong.online/algo/dynamic-programming/egg-drop/). The statement is rather convoluted, with both a maximum and a minimum.

Simply put, you are given an array `nums` and a number `m`, and you need to split `nums` into `m` subarrays.

There is surely more than one way to split. Each way splits `nums` into `m` subarrays, and one of these `m` subarrays must have the largest sum, right?

We want to find a way of splitting whose largest subarray sum is the smallest among all ways.

Your algorithm should return the largest subarray sum for this way of splitting.

Oh my, this problem looks impossibly hard at first glance, and I have no idea where to start. How can we apply the pattern above and turn it into binary search?

**Actually, this problem is exactly the same as the shipping problem above. If you don't believe me, let me rewrite the problem for you**:

You have only one cargo ship and a number of packages, each with weight `nums[i]`. You need to ship all the packages within `m` days. What is the minimum carrying capacity of your ship?

Isn't this LeetCode problem 1011 "Capacity To Ship Packages Within D Days", which we just solved?

The packages the ship carries each day are a subarray of `nums`; shipping everything within `m` days means splitting `nums` into `m` subarrays; making the carrying capacity as small as possible means making the largest of all the subarray sums as small as possible.

So for this problem, just copy and paste the solution code of the shipping problem:

```java
class Solution {
     public int splitArray(int[] nums, int m) {
        return shipWithinDays(nums, m);
    }

    int shipWithinDays(int[] weights, int days) {
        // see above
    }

    int f(int[] weights, int x) {
        // see above
    }
}
```

That's all for this article. To sum up, if you find a monotonic relationship in a problem, you can try to solve it with binary search. Figure out the monotonicity and the type of binary search, then analyze and draw a picture, and you'll be able to write the final code.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [[Practice] Classic Binary Search Exercises](https://labuladong.online/algo/problem-set/binary-search/)
 - [[Practice] Classic Backtracking Exercises II](https://labuladong.online/algo/problem-set/backtrack-ii/)
 - [Solve All Ugly Number Problems in One Article](https://labuladong.online/algo/frequency-interview/ugly-number-summary/)
 - [Binary Search Algorithm Code Template](https://labuladong.online/algo/essential-technique/binary-search-framework/)
 - [The Framework Thinking for Learning Data Structures and Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/)
 - [Classic Dynamic Programming: Egg Drop](https://labuladong.online/algo/dynamic-programming/egg-drop/)
 - [Two Frequently Tested Factorial Problems](https://labuladong.online/algo/frequency-interview/factorial-problems/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [1201. Ugly Number III](https://leetcode.com/problems/ugly-number-iii/?show=1) | [1201. Ugly Number III](https://leetcode.cn/problems/ugly-number-iii/?show=1) | 🟠 |
| [1723. Find Minimum Time to Finish All Jobs](https://leetcode.com/problems/find-minimum-time-to-finish-all-jobs/?show=1) | [1723. Find Minimum Time to Finish All Jobs](https://leetcode.cn/problems/find-minimum-time-to-finish-all-jobs/?show=1) | 🔴 |
| - | [Sword Offer II 073. Koko Eating Bananas](https://leetcode.cn/problems/nZZqjQ/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)