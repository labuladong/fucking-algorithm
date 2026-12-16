# Binary Search Algorithm Code Template



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [34. Find First and Last Position of Element in Sorted Array](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/) | [34. Find First and Last Position of Element in Sorted Array](https://leetcode.cn/problems/find-first-and-last-position-of-element-in-sorted-array/) | 🟠 |
| [704. Binary Search](https://leetcode.com/problems/binary-search/) | [704. Binary Search](https://leetcode.cn/problems/binary-search/) | 🟢 |
| - | [Sword Offer 53 - I. Find a Number in a Sorted Array I](https://leetcode.cn/problems/zai-pai-xu-shu-zu-zhong-cha-zhao-shu-zi-lcof/) | 🟢 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Array Basics](https://labuladong.online/algo/data-structure-basic/array-basic/)

> tip: This article has a video version: [Core Framework of Binary Search](https://www.bilibili.com/video/BV1Gt4y1b79Q/). I recommend following my Bilibili account, where I walk you through the slightly harder algorithm techniques on video.



This article is a revised version of an old one, [Binary Search Explained](https://mp.weixin.qq.com/s/uA2suoVykENmCQcKFMOSuQ), with a more detailed analysis of the binary search algorithm.

Let me start with a joke to lighten the mood:

One day Dong went to the library and borrowed `N` books. As he walked out, the alarm went off, so the security guard stopped him to check which book hadn't been registered as borrowed. Dong was about to pass each book through the alarm one by one to find the culprit, but the guard gave him a scornful look: You don't even know binary search?

So the guard split the books into two piles and passed the first pile through the alarm. It went off, which meant the culprit was in that pile. So he split that pile into two again and passed the first half through the alarm. It went off again, so he kept splitting into two piles... 

Finally, after `logN` checks, the guard successfully found the book that had triggered the alarm, and put on a smug and mocking smile. So Dong left with the rest of the books.

And from then on, the library was missing `N - 1` books (just kidding).







Binary search is not simple. Even the great Knuth (the one who invented the KMP algorithm) said of binary search: **the idea is simple, the devil is in the details**. Many people like to talk about the integer overflow bug, but the real pitfall of binary search is not that detail at all. It is whether to add one to or subtract one from `mid`, and whether to use `<=` or `<` in the while loop.

If you don't understand these details correctly, writing binary search is pure voodoo programming, and whether there's a bug is in the hands of the gods. Anyone who has written it knows.

This article explores the most common binary search scenarios: finding a number, finding the left boundary, and finding the right boundary. And we really will go deep into the details, such as whether the inequality should include the equals sign, whether `mid` should be incremented by one, and so on. By analyzing how these details differ and why, you will be able to write correct binary search algorithms flexibly and accurately.

One more thing to state up front: for each binary search scenario, this article also explores several ways of writing the code. The goal is to help you understand the essential reasons for these subtle differences, so that at the very least you won't be confused when you see other people's code. In fact, none of these versions is better than another; use whichever you like.

## 0. Binary Search Framework

```java
int binarySearch(int[] nums, int target) {
    int left = 0, right = ...;

    while(...) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) {
            ...
        } else if (nums[mid] < target) {
            left = ...
        } else if (nums[mid] > target) {
            right = ...
        }
    }
    return ...;
}
```

**One trick for analyzing binary search is: don't use else. Instead, write out every case with else if, so that all the details are clearly shown**. This article uses else if throughout to make things clear; once you understand it, you can simplify the code yourself.

The parts marked with `...` are where problems with details may occur. When you see a piece of binary search code, look at these places first. Later I will use examples to analyze how these places can vary.

**Also, a note in advance: you need to prevent overflow when calculating `mid`**. In the code, `left + (right - left) / 2` gives the same result as `(left + right) / 2`, but it effectively prevents the overflow caused by adding `left` and `right` directly when they are too large.







## 1. Finding a Number (Basic Binary Search)

This is the simplest scenario and probably the one you know best: search for a number, return its index if it exists, and otherwise return -1.

```java
class Solution {
    // standard binary search framework: search for the index of the target element, return -1 if it does not exist
    public int search(int[] nums, int target) {
        int left = 0;
        // note
        int right = nums.length - 1;

        while(left <= right) {
            int mid = left + (right - left) / 2;
            if(nums[mid] == target) {
                return mid;   
            } else if (nums[mid] < target) {
                // note
                left = mid + 1;
            } else if (nums[mid] > target) {
                // note
                right = mid - 1;
            }
        }
        return -1;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/binary-search/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌟 Code Visualization 🌟</strong>
</summary>
</details>
</a>
<hr/>



This code solves LeetCode problem 704 "Binary Search", but let's dig into its details.







### Why is the while loop condition `<=` instead of `<`?

Answer: Because `right` is initialized to `nums.length - 1`, the index of the last element, rather than `nums.length`.

Both can appear in binary searches with different purposes. The difference is: the former corresponds to the interval `[left, right]`, closed on both ends, while the latter corresponds to the left-closed, right-open interval `[left, right)`. Because the index `nums.length` is out of bounds, we treat the `right` side as open.

Our algorithm uses the former, the interval `[left, right]` closed on both ends. **This interval is really the interval searched in each iteration**.

When should the search stop? Of course, it can terminate when the target value is found:





```java
    if(nums[mid] == target)
        return mid; 
```



But if it isn't found, the while loop needs to terminate and then return -1. So when should the while loop terminate? **It should terminate when the search interval is empty**, which means there is nothing left to search, so the target was not found.

The termination condition of `while(left <= right)` is `left == right + 1`. Written as an interval, that is `[right + 1, right]`, or with concrete numbers, `[3, 2]`. Clearly **the interval is empty at this point**, because no number is both greater than or equal to 3 and less than or equal to 2. So it is correct for the while loop to terminate here, and we can just return -1.

The termination condition of `while(left < right)` is `left == right`. Written as an interval, that is `[right, right]`, or with concrete numbers, `[2, 2]`. **The interval is not empty at this point**: there is still the number 2, but the while loop has terminated. In other words, the interval `[2, 2]` was missed and index 2 was never searched, so returning -1 directly here would be wrong.

Of course, if you insist on using `while(left < right)`, that works too. We already know the cause of the error, so just add a patch:





```java
    // ...
    while(left < right) {
        // ...
    }
    return nums[left] == target ? left : -1;
```



### Why `left = mid + 1` and `right = mid - 1`?

Why `left = mid + 1` and `right = mid - 1`? I've seen code that uses `right = mid` or `left = mid`, without all this adding and subtracting. What's going on, and how do I decide?

Answer: This is another difficult point of binary search, but as long as you understand the content above, it is easy to decide.

We just clarified the concept of the "search interval", and the search interval of this algorithm is closed on both ends, i.e. `[left, right]`. So when we find that index `mid` is not the `target` we're looking for, where should we search next?

Of course, we search the interval `[left, mid-1]` or the interval `[mid+1, right]`, right? **Because `mid` has already been searched, it should be removed from the search interval**.







### What are the shortcomings of this algorithm?

Answer: By now, you should have mastered all the details of this algorithm and the reasons for handling them this way. However, this algorithm has limitations.

For example, given the sorted array `nums = [1,2,2,2,3]` and `target` 2, this algorithm returns index 2, which is correct. But if I want the left boundary of `target`, i.e. index 1, or the right boundary of `target`, i.e. index 3, this algorithm cannot handle it.

Such needs are very common. **You may say: can't I find one `target` and then search linearly to the left or right? You can, but it's not good, because it is then hard to guarantee the logarithmic complexity of binary search**.

The algorithms that follow discuss these two kinds of binary search.

## 2. Binary Search for the Left Boundary

Here is the most common form of the code. The marked places are the details to pay attention to:

```java
int left_bound(int[] nums, int target) {
    int left = 0;
    // note
    int right = nums.length;
    
    // note
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) {
            right = mid;
        } else if (nums[mid] < target) {
            left = mid + 1;
        } else if (nums[mid] > target) {
            // note
            right = mid;
        }
    }
    return left;
}
```

### Why does the while loop use `<` instead of `<=`?

Answer: Analyze it the same way. Because `right = nums.length` rather than `nums.length - 1`, the "search interval" of each iteration is `[left, right)`, left-closed and right-open.

The termination condition of `while(left < right)` is `left == right`. At this point the search interval `[left, left)` is empty, so the loop terminates correctly.

> [!NOTE]
> Here I should first mention a difference between searching for the left/right boundaries and the algorithm above, which many readers have asked about: **wasn't `right` just `nums.length - 1`? Why must it be written as `nums.length` here, making the "search interval" left-closed and right-open**?
> 
> Because this style is quite common for binary searches that look for the left and right boundaries, I use it as the example so that you can understand this kind of code when you run into it later. If you insist on the version closed on both ends, it is actually simpler. I will write that code later and unify all three kinds of binary search in a style closed on both ends. Just be patient and read on.

### What is returned when `target` does not exist?

If the value `target` does not exist in `nums`, what does the calculated index mean? And what if I want it to return -1?







::: important The meaning of the `left_bound` return value when `target` does not exist

This is a very good and very important question. If you understand this part, you won't be confused when applying binary search in practice.

Here is the conclusion: **if `target` does not exist, the binary search for the left boundary returns the smallest index whose element is greater than `target`**.

For example, with `nums = [2,3,5,7], target = 4`, the `left_bound` function returns 2, because element 5 is the smallest element greater than 4.

A bit dizzying, isn't it? This `left_bound` function is clearly meant to search for the left boundary, yet when `target` does not exist it returns the smallest index greater than `target`. You don't need to memorize this conclusion. If you're not sure, just try a simple example and you'll arrive at it.

That's why I say that the idea of binary search is simple but the devil is in the details. There are just too many traps in it. If someone really wants to test you, there is always a way to make you question your life.

I'm not deliberately making the code template this complicated. Binary search itself is complicated, and these details cannot be avoided. If you didn't know about them before, it only means you hadn't learned it solidly. Even if you don't use my template, you must understand how the algorithm behaves when `target` does not exist. Otherwise you won't even know how to fix a bug when one shows up. It really is that serious.

That said, this behavior of `left_bound` has a benefit. For example, if you are now asked to write a `floor` function, you can implement it directly with the `left_bound` function:





```java
// in a sorted array, find "the index of the largest element less than target"
// for example, with input nums = [1,2,2,2,3], target = 2, the function returns 0, because 1 is the largest element less than 2.
// another example: with input nums = [1,2,3,5,6], target = 4, the function returns 2, because 3 is the largest element less than 4.
int floor(int[] nums, int target) {
    // when target does not exist, e.g. input [4,6,8,10], target = 7
    // left_bound returns 2, minus one is 1, and element 6 is the largest element less than 7
    // when target exists, e.g. input [4,6,8,8,8,10], target = 8
    // left_bound returns 2, minus one is 1, and element 6 is the largest element less than 8
    return left_bound(nums, target) - 1;
}
```



Finally, my advice is: if you must write binary search by hand, be sure to understand every behavior of the code. The framework in this article is there to help you sort out these details. If it's not necessary, don't write it yourself; use the standard library functions of your programming language whenever possible. It saves time, and the behavior of standard library functions is clearly described in the documentation, so it's harder to make mistakes.

:::

If you want to return -1 when `target` does not exist, it's actually simple: just add an extra check on return to see whether `nums[left]` equals `target`. If not, `target` does not exist. Note that you must make sure the index is not out of bounds before accessing the array:





```java
while (left < right) {
    // ...
}
// if the index is out of bounds, the target element is not in the array, return -1
if (left < 0 || left >= nums.length) {
    return -1;
}
// tip: the left < 0 check in the if above can actually be omitted, because in this algorithm left can never be less than 0
// look at the logic of this algorithm: left is initialized to 0 and can only move right, so it can only go out of bounds on the right side
// still, I check both here, because making sure an index is within bounds on both ends before accessing an array is a good habit and does no harm
// another benefit is that it keeps the binary search templates more uniform and gives you less to memorize, because there is a similar out-of-bounds check when searching for the right boundary later

// check whether nums[left] is target
return nums[left] == target ? left : -1;
```



### Why `left = mid + 1` and `right = mid`?

Why `left = mid + 1` and `right = mid`? Isn't that different from the previous algorithm?

Answer: This is easy to explain. Because our "search interval" is `[left, right)`, left-closed and right-open, after `nums[mid]` has been checked, the next step is to search the interval to the left or right of `mid`, i.e. `[left, mid)` or `[mid + 1, right)`.

### Why can this algorithm find the left boundary?

Answer: The key lies in how the case `nums[mid] == target` is handled:

```java
    if (nums[mid] == target)
        right = mid;
```

As you can see, when target is found we don't return immediately. Instead we shrink the upper bound `right` of the "search interval" and continue searching in the interval `[left, mid)`. That is, we keep shrinking to the left, which locks in the left boundary.







### Why return `left` instead of `right`?

Answer: They are the same, because the while loop terminates when `left == right`.

### Can we unify it into a search interval closed on both ends?

Can we find a way to change `right` to `nums.length - 1`, that is, keep using a "search interval" closed on both ends? Then it could be unified to some extent with the first kind of binary search.

Answer: Of course. As long as you understand the concept of the "search interval", you can effectively avoid missing elements, and you can change it however you like. Let's modify it strictly according to the logic:

Because you insist on a search interval closed on both ends, `right` should be initialized to `nums.length - 1`, and the termination condition of the while loop should be `left == right + 1`, which means it should use `<=`:

```java
int left_bound(int[] nums, int target) {
    // the search interval is [left, right]
    int left = 0, right = nums.length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        // if else ...
    }
}
```

Because the search interval is closed on both ends and we are now searching for the left boundary, the update logic for `left` and `right` is as follows:

```java
if (nums[mid] < target) {
    // the search interval becomes [mid+1, right]
    left = mid + 1;
} else if (nums[mid] > target) {
    // the search interval becomes [left, mid-1]
    right = mid - 1;
} else if (nums[mid] == target) {
    // shrink the right boundary
    right = mid - 1;
}
```

As before, if you want to return -1 when `target` is not found, just check whether `nums[left]` equals `target`:

```java
// target is greater than all the numbers, return -1
if (left == nums.length) return -1;
// check whether nums[left] is target
return nums[left] == target ? left : -1;
```

At this point the whole algorithm is finished. The complete code is as follows:

```java
int left_bound(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    // the search interval is [left, right]
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] < target) {
            // the search interval becomes [mid+1, right]
            left = mid + 1;
        } else if (nums[mid] > target) {
            // the search interval becomes [left, mid-1]
            right = mid - 1;
        } else if (nums[mid] == target) {
            // shrink the right boundary
            right = mid - 1;
        }
    }
    // check whether target exists in nums
    // if out of bounds, target definitely does not exist, return -1
    if (left < 0 || left >= nums.length) {
        return -1;
    }
    // check whether nums[left] is target
    return nums[left] == target ? left : -1;
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/tutorial/binary-search-left-bound/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌟 Code Visualization 🌟</strong>
</summary>
</details>
</a>
<hr/>



Now it is unified with the first binary search algorithm: both use a "search interval" closed on both ends, and both return the value of the `left` variable at the end. As long as you have a firm grasp of the logic of binary search, just remember whichever of the two forms you prefer.

## 3. Binary Search for the Right Boundary

Similar to the algorithm for the left boundary, I will provide two versions here too. Let's start with the common left-closed, right-open version, which differs from the left boundary search in only two places:

```java
int right_bound(int[] nums, int target) {
    int left = 0, right = nums.length;
    
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) {
            // note
            left = mid + 1;
        } else if (nums[mid] < target) {
            left = mid + 1;
        } else if (nums[mid] > target) {
            right = mid;
        }
    }
    // note
    return left - 1;
}
```

### Why can this algorithm find the right boundary?

Answer: Similarly, the key point is still here:

```java
if (nums[mid] == target) {
    left = mid + 1;
}
```

When `nums[mid] == target`, don't return immediately. Instead, increase the left boundary `left` of the "search interval", so that the interval keeps moving to the right, which locks in the right boundary.







### Why return `left - 1`?

Why return `left - 1` at the end instead of `left`, like the left boundary function? Also, since this searches for the right boundary, I think it should return `right`.

Answer: First, the termination condition of the while loop is `left == right`, so `left` and `right` are the same. If you insist on emphasizing the right side, just return `right - 1`.

As for why we subtract one, this is a special point of searching for the right boundary. The key is this conditional check when locking in the right boundary:





```java
// increase left to lock in the right boundary
if (nums[mid] == target) {
    left = mid + 1;
    // think of it this way: mid = left - 1
}
```

![](https://labuladong.online/algo/images/binary-search/3.jpg)



Because our update to `left` must be `left = mid + 1`, when the while loop ends, `nums[left]` is definitely not equal to `target`, while `nums[left-1]` may be `target`.

As for why the update to `left` must be `left = mid + 1`, it is of course to exclude `nums[mid]` from the search interval, so I won't repeat that here.

### What is returned if `target` does not exist?

If the value `target` does not exist in `nums`, what does the calculated index mean? And what if I want it to return -1?

::: important The meaning of the `right_bound` return value when `target` does not exist

Here is the conclusion, which is the opposite of `left_bound` above: **if `target` does not exist, the binary search for the right boundary returns the largest index whose element is less than `target`**.

You don't need to memorize this conclusion. If you're not sure, just try a simple example and you'll arrive at it. For example, with `nums = [2,3,5,7], target = 4`, the `right_bound` function returns 1, because element 3 is the largest element less than 4.

As with the earlier advice, given how intricate the details of binary search code are, don't write it yourself unless necessary; use the standard library functions of your programming language whenever possible.

:::


If you want to return -1 when `target` does not exist, it's simple: just check at the end whether `nums[left-1]` is `target`. As with the left boundary search, a small extra check does it:

```java
while (left < right) {
    // ...
}
// check whether target exists in nums
// if the index left - 1 is out of bounds, target definitely does not exist
if (left - 1 < 0 || left - 1 >= nums.length) {
    return -1;
}
// check whether nums[left - 1] is target
return nums[left - 1] == target ? (left - 1) : -1;
```

**4. Can the "search interval" of this algorithm also be unified into the form closed on both ends? Then all three versions would be completely unified, and we could write them with our eyes closed**.

Answer: Of course. Similar to the unified version of the left boundary search, you only need to change two places:

```java
int right_bound(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] < target) {
            left = mid + 1;
        } else if (nums[mid] > target) {
            right = mid - 1;
        } else if (nums[mid] == target) {
            // just change this to shrink the left boundary
            left = mid + 1;
        }
    }
    // finally, change this to return left - 1
    if (left - 1 < 0 || left - 1 >= nums.length) {
        return -1;
    }
    return nums[left - 1] == target ? (left - 1) : -1;
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/tutorial/binary-search-right-bound/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🎃 Code Visualization 🎃</strong>
</summary>
</details>
</a>
<hr/>



Of course, since the while loop ends when `right == left - 1`, you can also change every `left - 1` in the code above to `right`. This may make it easier to see that this is "searching for the right boundary":





```java
int right_bound(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] < target) {
            left = mid + 1;
        } else if (nums[mid] > target) {
            right = mid - 1;
        } else if (nums[mid] == target) {
            // just change this to shrink the left boundary
            left = mid + 1;
        }
    }
    // finally, change this to return right
    if (right < 0 || right >= nums.length) {
        return -1;
    }
    return nums[right] == target ? right : -1;
}
```



Now both versions of the binary search for the right boundary are complete. Unifying the "search interval" to be closed on both ends is actually easier to remember, don't you think?

## 4. Unifying the Logic

With binary search for the left and right boundaries, you can go and solve LeetCode problem 34 "Find First and Last Position of Element in Sorted Array". Next, let's sort out the cause and effect behind these differences in detail:

**First, the most basic binary search algorithm**:





```java
because we initialize right = nums.length - 1
our "search interval" is [left, right]
which determines while (left <= right)
and also determines left = mid+1 and right = mid-1

because we only need to find one index of target
we can return immediately when nums[mid] == target
```



**Second, binary search for the left boundary**:





```java
because we initialize right = nums.length
our "search interval" is [left, right)
which determines while (left < right)
and also determines left = mid + 1 and right = mid

because we need to find the leftmost index of target
we don't return immediately when nums[mid] == target
but tighten the right boundary to lock in the left boundary
```



**Third, binary search for the right boundary**:





```java
because we initialize right = nums.length
our "search interval" is [left, right)
which determines while (left < right)
and also determines left = mid + 1 and right = mid

because we need to find the rightmost index of target
we don't return immediately when nums[mid] == target
but tighten the left boundary to lock in the right boundary

and because tightening the left boundary requires left = mid + 1
we must subtract one at the end, whether returning left or right
```



For binary searches that look for the left and right boundaries, the common approach is to use a left-closed, right-open "search interval". **Following the logic, we also unified all the "search intervals" to be closed on both ends, which is easier to remember: changing just two places gives you all three versions**:







If you can understand all of the above, congratulations: the details of binary search are nothing more than this. From this article, you have learned:

1. When analyzing binary search code, don't use else; expand everything into else if to make it easier to understand. Merge the branches after the logic is correct to improve runtime efficiency.

2. Pay attention to the "search interval" and the termination condition of the while loop. If any element may be missed, remember to check it at the end.

3. If you need to define a left-closed, right-open "search interval" to search for the left and right boundaries, you only need to make changes when `nums[mid] == target`, and you need to subtract one when searching for the right side.

4. If you unify all the "search intervals" to be closed on both ends, it's easy to remember: just slightly change the code at the `nums[mid] == target` condition and the return logic. I suggest writing this down in your notebook as your binary search template.

Finally, I want to say that the binary search framework above belongs to the level of "technique". If we rise to the level of "principle", **the essence of binary thinking is: use known information to shrink (halve) the search space as much as possible**, thereby making the enumeration more efficient and finding the target quickly.

Understanding this article ensures that you can write correct binary search code, but actual problems won't directly ask you to write binary search. In [Applications of Binary Search](https://labuladong.online/algo/frequency-interview/binary-search-in-action/) and [More Binary Search Exercises](https://labuladong.online/algo/problem-set/binary-search/), I will further explain how to apply binary thinking to more algorithm problems.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [How to Set the Base Case and Initial Memo Values?](https://labuladong.online/algo/dynamic-programming/memo-fundamental/)
 - [[Practice] Classic Binary Search Exercises](https://labuladong.online/algo/problem-set/binary-search/)
 - [Solve All Ugly Number Problems in One Article](https://labuladong.online/algo/frequency-interview/ugly-number-summary/)
 - [Dynamic Programming Design: Longest Increasing Subsequence](https://labuladong.online/algo/dynamic-programming/longest-increasing-subsequence/)
 - [Two Pointer Techniques for Seven Array Problems](https://labuladong.online/algo/essential-technique/array-two-pointers-summary/)
 - [The Framework Thinking for Learning Data Structures and Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/)
 - [A Thinking Framework for Applying Binary Search in Practice](https://labuladong.online/algo/frequency-interview/binary-search-in-action/)
 - [Weighted Random Selection Algorithm](https://labuladong.online/algo/frequency-interview/random-pick-with-weight/)
 - [Extension: Quick Sort Explained, with Applications](https://labuladong.online/algo/practice-in-action/quick-sort/)
 - [On Storage Systems: Design Principles of LSM Trees](https://labuladong.online/zh/fullstack/linux/lsm-tree/)
 - [Key Points and Pitfalls of Practicing Algorithms](https://labuladong.online/algo/intro/how-to-learn-algorithms/)
 - [Two Frequently Tested Factorial Problems](https://labuladong.online/algo/frequency-interview/factorial-problems/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [1201. Ugly Number III](https://leetcode.com/problems/ugly-number-iii/?show=1) | [1201. Ugly Number III](https://leetcode.cn/problems/ugly-number-iii/?show=1) | 🟠 |
| [1235. Maximum Profit in Job Scheduling](https://leetcode.com/problems/maximum-profit-in-job-scheduling/?show=1) | [1235. Maximum Profit in Job Scheduling](https://leetcode.cn/problems/maximum-profit-in-job-scheduling/?show=1) | 🔴 |
| [162. Find Peak Element](https://leetcode.com/problems/find-peak-element/?show=1) | [162. Find Peak Element](https://leetcode.cn/problems/find-peak-element/?show=1) | 🟠 |
| [240. Search a 2D Matrix II](https://leetcode.com/problems/search-a-2d-matrix-ii/?show=1) | [240. Search a 2D Matrix II](https://leetcode.cn/problems/search-a-2d-matrix-ii/?show=1) | 🟠 |
| [33. Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/?show=1) | [33. Search in Rotated Sorted Array](https://leetcode.cn/problems/search-in-rotated-sorted-array/?show=1) | 🟠 |
| [35. Search Insert Position](https://leetcode.com/problems/search-insert-position/?show=1) | [35. Search Insert Position](https://leetcode.cn/problems/search-insert-position/?show=1) | 🟢 |
| [658. Find K Closest Elements](https://leetcode.com/problems/find-k-closest-elements/?show=1) | [658. Find K Closest Elements](https://leetcode.cn/problems/find-k-closest-elements/?show=1) | 🟠 |
| [74. Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix/?show=1) | [74. Search a 2D Matrix](https://leetcode.cn/problems/search-a-2d-matrix/?show=1) | 🟠 |
| [792. Number of Matching Subsequences](https://leetcode.com/problems/number-of-matching-subsequences/?show=1) | [792. Number of Matching Subsequences](https://leetcode.cn/problems/number-of-matching-subsequences/?show=1) | 🟠 |
| [793. Preimage Size of Factorial Zeroes Function](https://leetcode.com/problems/preimage-size-of-factorial-zeroes-function/?show=1) | [793. Preimage Size of Factorial Zeroes Function](https://leetcode.cn/problems/preimage-size-of-factorial-zeroes-function/?show=1) | 🔴 |
| [81. Search in Rotated Sorted Array II](https://leetcode.com/problems/search-in-rotated-sorted-array-ii/?show=1) | [81. Search in Rotated Sorted Array II](https://leetcode.cn/problems/search-in-rotated-sorted-array-ii/?show=1) | 🟠 |
| [852. Peak Index in a Mountain Array](https://leetcode.com/problems/peak-index-in-a-mountain-array/?show=1) | [852. Peak Index in a Mountain Array](https://leetcode.cn/problems/peak-index-in-a-mountain-array/?show=1) | 🟠 |
| - | [Sword Offer 04. Search in a 2D Array](https://leetcode.cn/problems/er-wei-shu-zu-zhong-de-cha-zhao-lcof/?show=1) | 🟠 |
| - | [Sword Offer 53 - I. Find a Number in a Sorted Array I](https://leetcode.cn/problems/zai-pai-xu-shu-zu-zhong-cha-zhao-shu-zi-lcof/?show=1) | 🟢 |
| - | [Sword Offer 53 - II. Missing Number from 0 to n-1](https://leetcode.cn/problems/que-shi-de-shu-zi-lcof/?show=1) | 🟢 |
| - | [Sword Offer II 068. Search Insert Position](https://leetcode.cn/problems/N6YdxV/?show=1) | 🟢 |
| - | [Sword Offer II 069. Peak Index in a Mountain Array](https://leetcode.cn/problems/B1IidL/?show=1) | 🟢 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)