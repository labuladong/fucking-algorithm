# Monotonic Stack Template for Three Example Problems



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [496. Next Greater Element I](https://leetcode.com/problems/next-greater-element-i/) | [496. Next Greater Element I](https://leetcode.cn/problems/next-greater-element-i/) | 🟢 |
| [503. Next Greater Element II](https://leetcode.com/problems/next-greater-element-ii/) | [503. Next Greater Element II](https://leetcode.cn/problems/next-greater-element-ii/) | 🟠 |
| [739. Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) | [739. Daily Temperatures](https://leetcode.cn/problems/daily-temperatures/) | 🟠 |
| - | [Sword Offer II 038. Daily Temperatures](https://leetcode.cn/problems/iIQa4I/) | 🟠 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Array Basics](https://labuladong.online/algo/data-structure-basic/array-basic/)
> - [Linked List Basics](https://labuladong.online/algo/data-structure-basic/linkedlist-basic/)
> - [Queue/Stack Basics](https://labuladong.online/algo/data-structure-basic/queue-stack-basic/)

A stack is a very simple data structure. Its last in, first out logical order fits the characteristics of certain problems, such as the function call stack. A monotonic stack is really just a stack that uses some clever logic to keep the elements in the stack in order (monotonically increasing or monotonically decreasing) each time a new element is pushed.

Sounds a bit like a heap? No. The monotonic stack is not used very widely. It only handles one typical kind of problem, such as "next greater element" and "previous smaller element". This article uses the monotonic stack algorithm template to solve problems related to the "next greater element", and discusses strategies for handling "circular arrays". Other variations and classic examples will be covered in the next article, [Variations of the Monotonic Stack and Classic Exercises](https://labuladong.online/algo/problem-set/monotonic-stack/).

## Monotonic Stack Template

Here is a problem for you: given an array `nums`, return a result array of equal length, where each index stores the next greater element of the corresponding element. If there is no greater element, store -1. The function signature is as follows:

```java
int[] calculateGreaterElement(int[] nums);
```

For example, given an array `nums = [2,1,2,4,3]`, you return the array `[4,2,4,-1,-1]`. The number greater than 2 after the first 2 is 4; the number greater than 1 after 1 is 2; the number greater than 2 after the second 2 is 4; there is no number greater than 4 after 4, so fill in -1; there is no number greater than 3 after 3, so fill in -1.

The brute-force solution to this problem is easy to think of: scan everything after each element and find the first greater element. But the time complexity of the brute-force solution is $O(n^2)$.

You can think about this problem abstractly like this: imagine the elements of the array as people standing in a line, with the size of each element as the person's height. These people stand in a single file facing you. How do you find the next greater element of element "2"? Very simple. If you can see element "2", then the first visible person behind him is the next greater element of "2", because elements smaller than "2" are not tall enough and are all blocked by "2". The first one to show up is the answer.

![](https://labuladong.online/algo/images/monotonic-stack/1.jpeg)

This scene is easy to understand, right? With this abstract scene in mind, let's look at the code.

```java
int[] calculateGreaterElement(int[] nums) {
    int n = nums.length;
    // array that stores the answers
    int[] res = new int[n];
    Stack<Integer> s = new Stack<>(); 
    // push onto the stack in reverse order
    for (int i = n - 1; i >= 0; i--) {
        // compare heights
        while (!s.isEmpty() && s.peek() <= nums[i]) {
            // shorter ones step aside, you're blocked anyway...
            s.pop();
        }
        // the next greater element behind nums[i]
        res[i] = s.isEmpty() ? -1 : s.peek();
        s.push(nums[i]);
    }
    return res;
}
```

This is the template for solving problems with a monotonic stack. The for loop scans the elements from back to front, because we are using the structure of a stack: pushing in reverse order means popping in forward order. The while loop removes the elements between two "tall" elements, because their existence is meaningless. There is a "taller" element blocking in front of them, so they can never be the next greater element of elements that come in later.

The time complexity of this algorithm is not that intuitive. If you see a while loop nested in a for loop, you may think the complexity of this algorithm is also $O(n^2)$, but in fact it is only $O(n)$.

To analyze its time complexity, you need to look at it as a whole: there are `n` elements in total, and each element is `push`ed onto the stack once and `pop`ped at most once, with no redundant operations. So the total amount of computation is proportional to the number of elements `n`, that is, $O(n)$ complexity.

## Problem Variations

The code implementation of the monotonic stack is fairly simple. Let's look at some specific problems.

### 496. Next Greater Element I

First, a simple variation, LeetCode Problem 496 "Next Greater Element I":

<Problem slug="next-greater-element-i" />

This problem gives you two arrays, `nums1` and `nums2`, and asks you to find the next greater element in `nums2` for each element of `nums1`. The function signature is as follows:

```java
int[] nextGreaterElement(int[] nums1, int[] nums2)
```

You can actually solve this problem by slightly changing our earlier code. The problem says that `nums1` is a subset of `nums2`, so we first compute the next greater element of each element in `nums2` and store it in a map, and then look up the elements of `nums1` in the map:

```java
class Solution {
    public int[] nextGreaterElement(int[] nums1, int[] nums2) {
        // record the next greater element of each element in nums2
        int[] greater = calculateGreaterElement(nums2);
        // convert to a map: element x -> next greater element of x
        HashMap<Integer, Integer> greaterMap = new HashMap<>();
        for (int i = 0; i < nums2.length; i++) {
            greaterMap.put(nums2[i], greater[i]);
        }
        // nums1 is a subset of nums2, so the result can be obtained from greaterMap
        int[] res = new int[nums1.length];
        for (int i = 0; i < nums1.length; i++) {
            res[i] = greaterMap.get(nums1[i]);
        }
        return res;
    }

    int[] calculateGreaterElement(int[] nums) {
        // see above
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/next-greater-element-i/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌈 Code Visualization 🌈</strong>
</summary>
</details>
</a>
<hr/>




### 739. Daily Temperatures

Now look at LeetCode Problem 739 "Daily Temperatures":

You are given an array `temperatures` that stores the temperatures of recent days. Return an array of equal length that gives, for each day, the minimum number of days you have to wait until a warmer temperature. If no such day comes, fill in 0. The function signature is as follows:

```java
int[] dailyTemperatures(int[] temperatures);
```

For example, given `temperatures = [73,74,75,71,69,76]`, you return `[1,1,3,2,1,0]`. The first day is 73 degrees Fahrenheit and the second day is 74, which is greater than 73, so for the first day, you only need to wait one day for a warmer temperature. The rest follow the same logic.

This problem is also essentially about finding the next greater element. The only difference is that instead of asking for the value of the next greater element, it asks for the index distance between the current element and the next greater element.

The idea is the same. Just use the monotonic stack template directly with slight changes. Here is the code:

```java
class Solution {
    public int[] dailyTemperatures(int[] temperatures) {
        int n = temperatures.length;
        int[] res = new int[n];
        // store element indices here, not the elements
        Stack<Integer> s = new Stack<>(); 
        // Monotonic Stack Template
        for (int i = n - 1; i >= 0; i--) {
            while (!s.isEmpty() && temperatures[s.peek()] <= temperatures[i]) {
                s.pop();
            }
            // get the distance between indices
            res[i] = s.isEmpty() ? 0 : (s.peek() - i); 
            // push the index onto the stack, not the element
            s.push(i); 
        }
        return res;
    }
}
```

That's it for the monotonic stack. Now let's move on to another key point: how to handle "circular arrays".

## How to Handle Circular Arrays

We are still looking for the next greater element, but now suppose the given array is circular. How do you handle it? LeetCode Problem 503 "Next Greater Element II" is exactly this problem: given a "circular array", compute the next greater element of each element in it.

For example, given `[2,1,2,4,3]`, you should return `[4,2,4,-1,4]`. Because of the circular property, **the last element 3 goes around the circle and finds the element 4, which is greater than itself**.

If you have read [Circular Array Technique](https://labuladong.online/algo/data-structure-basic/cycle-array/) in the basics chapter, this should be familiar. We usually use the % operator to take the modulo (remainder) to simulate the circular effect:

```java
int[] arr = {1,2,3,4,5};
int n = arr.length, index = 0;
while (true) {
    // going around in circles in the circular array
    print(arr[index % n]);
    index++;
}
```

This problem definitely still uses the monotonic stack template, but the difficulty is this: with the input `[2,1,2,4,3]`, for example, how does the last element 3 find element 4 as its next greater element?

**For this kind of requirement, the common pattern is to double the length of the array**:

![](https://labuladong.online/algo/images/monotonic-stack/2.jpeg)

This way, element 3 can find element 4 as its next greater element, and all the other elements can also be computed correctly.

With this idea, the simplest implementation is of course to construct this double-length array and then apply the algorithm template. However, **we can avoid constructing a new array and instead use the circular array technique to simulate the effect of doubling the array length**. Let's go straight to the code:

```java
class Solution {
    public int[] nextGreaterElements(int[] nums) {
        int n = nums.length;
        int[] res = new int[n];
        Stack<Integer> s = new Stack<>();
        // double the array length to simulate a circular array
        for (int i = 2 * n - 1; i >= 0; i--) {
            // index i needs the modulo, everything else is the same as the template
            while (!s.isEmpty() && s.peek() <= nums[i % n]) {
                s.pop();
            }
            res[i % n] = s.isEmpty() ? -1 : s.peek();
            s.push(nums[i % n]);
        }
        return res;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/next-greater-element-ii/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🎃 Code Visualization 🎃</strong>
</summary>
</details>
</a>
<hr/>



This cleverly solves the circular array problem, with time complexity $O(N)$.

Finally, some questions. The monotonic stack template provided in this article is the `nextGreaterElement` function, which computes the next greater element of each element. But if a problem asks you to compute the previous greater element, or the previous greater or equal element, how should you modify the template? And in practice, problems won't directly ask you to compute the next (previous) greater (smaller) element. How do you convert them into problems related to the monotonic stack?

In [Variations of the Monotonic Stack and Exercises](https://labuladong.online/algo/problem-set/monotonic-stack/), I will compare several other forms of the monotonic stack and give classic examples of it. For more data structure design problems, see [Classic Data Structure Design Exercises](https://labuladong.online/algo/problem-set/ds-design/).







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [[Practice] Variations of the Monotonic Stack and Classic Exercises](https://labuladong.online/algo/problem-set/monotonic-stack/)
 - [[Practice] Generic Implementation of the Monotonic Queue and Classic Exercises](https://labuladong.online/algo/problem-set/monotonic-queue/)
 - [One Method to Solve All LeetCode House Robber Problems](https://labuladong.online/algo/dynamic-programming/house-robber/)
 - [Monotonic Queue for Sliding Window Problems](https://labuladong.online/algo/data-structure/monotonic-queue/)
 - [Common Bit Manipulations](https://labuladong.online/algo/frequency-interview/bitwise-operation/)
 - [Extension: Array Deduplication (Hard Version)](https://labuladong.online/algo/frequency-interview/remove-duplicate-letters/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [1019. Next Greater Node In Linked List](https://leetcode.com/problems/next-greater-node-in-linked-list/?show=1) | [1019. Next Greater Node In Linked List](https://leetcode.cn/problems/next-greater-node-in-linked-list/?show=1) | 🟠 |
| [1944. Number of Visible People in a Queue](https://leetcode.com/problems/number-of-visible-people-in-a-queue/?show=1) | [1944. Number of Visible People in a Queue](https://leetcode.cn/problems/number-of-visible-people-in-a-queue/?show=1) | 🔴 |
| [402. Remove K Digits](https://leetcode.com/problems/remove-k-digits/?show=1) | [402. Remove K Digits](https://leetcode.cn/problems/remove-k-digits/?show=1) | 🟠 |
| [42. Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/?show=1) | [42. Trapping Rain Water](https://leetcode.cn/problems/trapping-rain-water/?show=1) | 🔴 |
| [901. Online Stock Span](https://leetcode.com/problems/online-stock-span/?show=1) | [901. Online Stock Span](https://leetcode.cn/problems/online-stock-span/?show=1) | 🟠 |
| [918. Maximum Sum Circular Subarray](https://leetcode.com/problems/maximum-sum-circular-subarray/?show=1) | [918. Maximum Sum Circular Subarray](https://leetcode.cn/problems/maximum-sum-circular-subarray/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)