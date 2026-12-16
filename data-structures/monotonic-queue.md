# Monotonic Queue for Sliding Window Problems



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [239. Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) | [239. Sliding Window Maximum](https://leetcode.cn/problems/sliding-window-maximum/) | 🔴 |
| - | [Interview Question 59 - II. Maximum Value of a Queue](https://leetcode.cn/problems/dui-lie-de-zui-da-zhi-lcof/) | 🟠 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Array Basics](https://labuladong.online/algo/data-structure-basic/array-basic/)
> - [Linked List Basics](https://labuladong.online/algo/data-structure-basic/linkedlist-basic/)
> - [Queue/Stack Basics](https://labuladong.online/algo/data-structure-basic/queue-stack-basic/)

The earlier article [Monotonic Stack Solves Three Algorithm Problems](https://labuladong.online/algo/data-structure/monotonic-stack/) introduced the monotonic stack, a special data structure. This article covers a similar data structure, the "monotonic queue".

You may not have heard the name of this data structure, but it is actually not hard. It is just a "queue" that uses a slightly clever method to keep all the elements in the queue monotonically increasing (or decreasing).

Why was the "monotonic queue" structure invented? Mainly to solve the following scenario:

**You are given an array `window` whose max/min value is known to be `A`. If you add a number `B` to `window`, you can immediately compute the new max/min value by comparing `A` and `B`. But if you remove a number from the `window` array, you can't get the max/min value directly, because if the removed number happens to be `A`, you need to traverse all the elements in `window` to find the new max/min value**.

This scenario is common, but it seems you can do without a monotonic queue. For example, a [priority queue (binary heap)](https://labuladong.online/algo/data-structure-basic/binary-heap-basic/) is made specifically for finding the max/min value dynamically. If I create a max (min) heap, can't I get the maximum (minimum) value quickly?

If you simply want to maintain the max/min value, a priority queue is the specialist: the element at the head of the queue is the max/min value. But a priority queue can't satisfy the "first in, first out" **time order** of a standard queue. The underlying binary heap of a priority queue sorts the elements dynamically, so elements leave the queue in order of their size, which has nothing to do with the order in which they entered.

So now we need a new queue structure that can both maintain the "first in, first out" time order of the queue elements and correctly maintain the max/min value of all the elements in the queue. This is the "monotonic queue" structure.

The "monotonic queue" data structure is mainly used to help solve sliding window problems. The earlier article [Sliding Window Core Framework](https://labuladong.online/algo/essential-technique/sliding-window-framework/) explained the sliding window algorithm as part of the two pointer techniques, but some slightly more complex sliding window problems can't be solved with just two pointers and need a more advanced data structure.

For instance, look at the problems covered in the earlier article [Sliding Window Core Framework](https://labuladong.online/algo/essential-technique/sliding-window-framework/). Each time the window expands (`right++`) or shrinks (`left++`), you can decide whether to update the answer based only on the elements entering and leaving the window.

But in the example at the beginning of this article, finding the max/min value in a window, you can't update the max/min value of the window based only on the element leaving the window, unless you traverse all the elements again. But that raises the time complexity, which is not what we want to see.

Let's look at LeetCode Problem 239 "Sliding Window Maximum", a standard sliding window problem:

You are given an array `nums` and a positive integer `k`. A window of size `k` slides over `nums` from left to right. Output the maximum of the `k` elements in the window each time.

The function signature is as follows:

```java
int[] maxSlidingWindow(int[] nums, int k);
```

For example, here is a sample given by LeetCode:

```
Input: nums = [1,3,-1,-3,5,3,6,7], k = 3
Output: [3,3,5,5,6,7]
Explanation:
Window position                Max
---------------               -----
[1  3  -1] -3  5  3  6  7       3
 1 [3  -1  -3] 5  3  6  7       3
 1  3 [-1  -3  5] 3  6  7       5
 1  3  -1 [-3  5  3] 6  7       5
 1  3  -1  -3 [5  3  6] 7       6
 1  3  -1  -3  5 [3  6  7]      7
```



Next, we will use the monotonic queue structure to compute the maximum value in each sliding window in $O(1)$ time, so that the whole algorithm finishes in linear time.

### 1. Building the Solution Framework

Before introducing the API of the "monotonic queue" data structure, let's compare the standard API of an [ordinary queue](https://labuladong.online/algo/data-structure-basic/queue-stack-basic/) with the API implemented by a monotonic queue:

```java
// API of an ordinary queue
class Queue {
    // enqueue operation, add element n at the tail of the queue
    void push(int n);
    // dequeue operation, remove the element at the head of the queue
    void pop();
}

// API of a monotonic queue
class MonotonicQueue {
    // add element n at the tail of the queue
    void push(int n);
    // return the maximum value in the current queue
    int max();
    // if the head element is n, remove it
    void pop(int n);
}
```

Of course, the implementation of these monotonic queue APIs is certainly different from an ordinary Queue, but let's leave that aside for now and assume that these operations all have O(1) time complexity. First, let's build the solution framework for this "sliding window" problem:

```java
int[] maxSlidingWindow(int[] nums, int k) {
    MonotonicQueue window = new MonotonicQueue();
    List<Integer> res = new ArrayList<>();
    
    for (int i = 0; i < nums.length; i++) {
        if (i < k - 1) {
            // first fill the first k - 1 slots of the window
            window.push(nums[i]);
        } else {
            // the window starts sliding forward
            // move in the new element
            window.push(nums[i]);
            // record the maximum element in the current window in the result
            res.add(window.max());
            // move out the last element
            window.pop(nums[i - k + 1]);
        }
    }
    // convert the List to an int[] array as the return value
    int[] arr = new int[res.size()];
    for (int i = 0; i < res.size(); i++) {
        arr[i] = res.get(i);
    }
    return arr;
}
```

![](https://labuladong.online/algo/images/monotonic-queue/1.png)



This idea is simple, right? Now let's start the main event, the implementation of the monotonic queue.

### 2. Implementing the Monotonic Queue Data Structure

By observing how the window slides, you can see that implementing a "monotonic queue" requires a data structure that supports insertion and deletion at both the head and the tail. Clearly, a [doubly linked list](https://labuladong.online/algo/data-structure-basic/linkedlist-basic/) meets this condition.

The core idea of the "monotonic queue" is similar to that of the "monotonic stack". The `push` method still adds elements at the tail of the queue, but it must delete all the elements ahead that are smaller than the new one:

```java
class MonotonicQueue {
    // doubly linked list, supports fast insertion and deletion at the head and tail
    // keep its elements monotonically increasing from tail to head
    private LinkedList<Integer> maxq = new LinkedList<>();

    // add an element n at the tail, maintaining the monotonic property of maxq
    public void push(int n) {
        // delete all the elements ahead that are smaller than itself
        while (!maxq.isEmpty() && maxq.getLast() < n) {
            maxq.pollLast();
        }
        maxq.addLast(n);
    }
}
```

You can imagine that the size of the added number represents a person's weight. A heavier person squashes the lighter ones ahead, and only stops on meeting someone of a larger magnitude.

![](https://labuladong.online/algo/images/monotonic-queue/3.png)

If this is done for every element as it is added, the elements in the monotonic queue will end up in **monotonically decreasing** order. So our `max` method is easy to write: just return the element at the head of the queue. The `pop` method also operates on the head of the queue: if the head element is the element `n` to be deleted, delete it:

```java
class MonotonicQueue {
    // to save space, the code given above is omitted...

    public int max() {
        // the element at the head of the queue is always the largest
        return maxq.getFirst();
    }

    public void pop(int n) {
        if (n == maxq.getFirst()) {
            maxq.pollFirst();
        }
    }
}
```

The `pop` method needs to check `n == maxq.getFirst()` because the head element `n` we want to delete may already have been "squashed" during a `push` and may no longer exist. In that case, there is no need to delete it:

![](https://labuladong.online/algo/images/monotonic-queue/2.png)

At this point, the design of the monotonic queue is complete. Let's look at the full solution code:

```java
// implementation of the monotonic queue
class MonotonicQueue {
    LinkedList<Integer> maxq = new LinkedList<>();
    public void push(int n) {
        // delete all elements smaller than n
        while (!maxq.isEmpty() && maxq.getLast() < n) {
            maxq.pollLast();
        }
        // then add n at the tail
        maxq.addLast(n);
    }
    
    public int max() {
        return maxq.getFirst();
    }
    
    public void pop(int n) {
        if (n == maxq.getFirst()) {
            maxq.pollFirst();
        }
    }
}

class Solution {
    int[] maxSlidingWindow(int[] nums, int k) {
        MonotonicQueue window = new MonotonicQueue();
        List<Integer> res = new ArrayList<>();
        
        for (int i = 0; i < nums.length; i++) {
            if (i < k - 1) {
                // first fill the first k - 1 slots of the window
                window.push(nums[i]);
            } else {
                // the window slides forward, add the new number
                window.push(nums[i]);
                // record the maximum value of the current window
                res.add(window.max());
                // move out the old number
                window.pop(nums[i - k + 1]);
            }
        }
        // convert to an int[] array before returning
        int[] arr = new int[res.size()];
        for (int i = 0; i < res.size(); i++) {
            arr[i] = res.get(i);
        }
        return arr;
    }
}
```

There is one detail you shouldn't overlook. When implementing `MonotonicQueue`, we used Java's `LinkedList`, because a linked list supports fast insertion and deletion at the head and tail. But `res` in the solution code uses an `ArrayList`, because elements will later be accessed by index, so an array structure is more suitable. Pay attention to these details in other languages too.

You may have doubts about the time complexity of the monotonic queue API: the `push` operation contains a while loop, so its worst-case time complexity should be $O(N)$. Add the for loop on top, and shouldn't the time complexity of this algorithm be $O(N^2)$?

Here we use the amortized analysis covered in [A Practical Guide to Time and Space Complexity Analysis](https://labuladong.online/algo/essential-technique/complexity-analysis/):

Looking at the `push` operation alone, the worst-case time complexity is indeed $O(N)$, but the average time complexity is $O(1)$. We usually measure an API by its average complexity rather than its worst-case time complexity, so the overall time complexity of this algorithm is $O(N)$, not $O(N^2)$.

You can also analyze it as a whole like this: all the algorithm does is add each element of `nums` to `window` and remove it **at most once**. The same element can't be moved in and out of `window` multiple times, so the overall time complexity is $O(N)$.

The space complexity is easy to analyze. It is the size of the window, $O(k)$.







### Further Extensions

Finally, here are a few questions for you to think about:

1. The `MonotonicQueue` class given in this article only implements the `max` method. Can you add a `min` method that returns the minimum value of all the elements in the queue in $O(1)$ time?

2. The `pop` method of the `MonotonicQueue` class given in this article still needs to take a parameter, which is not so elegant and goes against the API of a standard queue. Please fix this flaw.

3. Please implement the `size` method of the `MonotonicQueue` class, which returns the number of elements in the monotonic queue (note that since each call to `push` may delete elements from the underlying `q` list, the number of elements in `q` is not the number of elements in the monotonic queue).

In other words, can you write a generic implementation of the monotonic queue:

```java
// generic implementation of the monotonic queue, which efficiently maintains the maximum and minimum values
class MonotonicQueue<E extends Comparable<E>> {

    // standard queue API, add an element at the tail of the queue
    public void push(E elem);

    // standard queue API, pop an element from the head of the queue, in first in, first out order
    public E pop();

    // standard queue API, return the number of elements in the queue
    public int size();

    // API specific to the monotonic queue, compute the maximum value in the queue in O(1) time
    public E max();

    // API specific to the monotonic queue, compute the minimum value in the queue in O(1) time
    public E min();
}
```

I will give the generic implementation of the monotonic queue and classic exercises in [Generic Implementation and Applications of the Monotonic Queue](https://labuladong.online/algo/problem-set/monotonic-queue/). For more data structure design problems, see [Classic Data Structure Design Exercises](https://labuladong.online/algo/problem-set/ds-design/).







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [[Practice] Generic Implementation of the Monotonic Queue and Classic Exercises](https://labuladong.online/algo/problem-set/monotonic-queue/)
 - [A Practical Guide to Time and Space Complexity Analysis](https://labuladong.online/algo/essential-technique/complexity-analysis/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [1425. Constrained Subsequence Sum](https://leetcode.com/problems/constrained-subsequence-sum/?show=1) | [1425. Constrained Subsequence Sum](https://leetcode.cn/problems/constrained-subsequence-sum/?show=1) | 🔴 |
| [1696. Jump Game VI](https://leetcode.com/problems/jump-game-vi/?show=1) | [1696. Jump Game VI](https://leetcode.cn/problems/jump-game-vi/?show=1) | 🟠 |
| [862. Shortest Subarray with Sum at Least K](https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k/?show=1) | [862. Shortest Subarray with Sum at Least K](https://leetcode.cn/problems/shortest-subarray-with-sum-at-least-k/?show=1) | 🔴 |
| [918. Maximum Sum Circular Subarray](https://leetcode.com/problems/maximum-sum-circular-subarray/?show=1) | [918. Maximum Sum Circular Subarray](https://leetcode.cn/problems/maximum-sum-circular-subarray/?show=1) | 🟠 |
| - | [Sword Offer 59 - I. Sliding Window Maximum](https://leetcode.cn/problems/hua-dong-chuang-kou-de-zui-da-zhi-lcof/?show=1) | 🔴 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)