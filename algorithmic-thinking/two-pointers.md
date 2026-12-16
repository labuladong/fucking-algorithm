# Two Pointer Techniques for Seven Array Problems



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [167. Two Sum II - Input Array Is Sorted](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) | [167. Two Sum II - Input Array Is Sorted](https://leetcode.cn/problems/two-sum-ii-input-array-is-sorted/) | 🟠 |
| [26. Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) | [26. Remove Duplicates from Sorted Array](https://leetcode.cn/problems/remove-duplicates-from-sorted-array/) | 🟢 |
| [27. Remove Element](https://leetcode.com/problems/remove-element/) | [27. Remove Element](https://leetcode.cn/problems/remove-element/) | 🟢 |
| [283. Move Zeroes](https://leetcode.com/problems/move-zeroes/) | [283. Move Zeroes](https://leetcode.cn/problems/move-zeroes/) | 🟢 |
| [344. Reverse String](https://leetcode.com/problems/reverse-string/) | [344. Reverse String](https://leetcode.cn/problems/reverse-string/) | 🟢 |
| [5. Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/) | [5. Longest Palindromic Substring](https://leetcode.cn/problems/longest-palindromic-substring/) | 🟠 |
| [83. Remove Duplicates from Sorted List](https://leetcode.com/problems/remove-duplicates-from-sorted-list/) | [83. Remove Duplicates from Sorted List](https://leetcode.cn/problems/remove-duplicates-from-sorted-list/) | 🟢 |
| - | [Sword Offer 57. Two Numbers with Sum s](https://leetcode.cn/problems/he-wei-sde-liang-ge-shu-zi-lcof/) | 🟢 |
| - | [Sword Offer II 006. Sum of Two Numbers in a Sorted Array](https://leetcode.cn/problems/kLl5u1/) | 🟢 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Array Basics](https://labuladong.online/algo/data-structure-basic/array-basic/)
> - [Six Problem-Solving Patterns for Singly Linked Lists](https://labuladong.online/algo/essential-technique/linked-list-skills-summary/)


Two pointer techniques are often used for problems related to arrays and linked lists. They fall mainly into two categories: **left and right pointers** and **fast and slow pointers**.

Left and right pointers are two pointers moving toward each other or away from each other, while fast and slow pointers are two pointers moving in the same direction, one fast and one slow.

For singly linked lists, most techniques are fast and slow pointers, and [Six Problem-Solving Patterns for Singly Linked Lists](https://labuladong.online/algo/essential-technique/linked-list-skills-summary/) covers them all, such as detecting cycles in a linked list and finding the `K`th node from the end. They all complete the task by combining a `fast` pointer and a `slow` pointer.

Arrays don't have pointers in the true sense, but we can treat indices as pointers in an array, so we can apply two pointer techniques to arrays too. **This article mainly covers two pointer algorithms related to arrays**.

## 1. Fast and Slow Pointer Techniques

### In-Place Modification

**A common fast and slow pointer technique in array problems is modifying an array in place**.

For example, look at LeetCode Problem 26 "Remove Duplicates from Sorted Array", which asks you to remove duplicates from a sorted array:

<Problem slug="remove-duplicates-from-sorted-array" />

The function signature is as follows:

```java
int removeDuplicates(int[] nums);
```

Let me briefly explain what in-place modification is:

If it weren't in-place modification, we could just new an `int[]` array, put the deduplicated elements into this new array, and return it.

But now the problem asks you to delete in place. You are not allowed to new an array. You can only operate on the original array and then return a length. With the returned length and the original array, we can tell which elements remain after deduplication.

Since the array is already sorted, duplicate elements must be next to each other, and finding them is not hard. But if you delete each duplicate in place as soon as you find it, the whole time complexity reaches $O(N^2)$, because deleting an element from an array involves moving data.

To solve this problem efficiently, we need the fast and slow pointer technique:

We let the slow pointer `slow` walk behind and the fast pointer `fast` walk ahead to scout the way. When it finds a non-duplicate element, we assign it to `slow` and move `slow` one step forward.

This way, `nums[0..slow]` is guaranteed to have no duplicates. After the `fast` pointer has traversed the whole array `nums`, `nums[0..slow]` is the result of deduplicating the whole array.

Look at the code:

```java
class Solution {
    public int removeDuplicates(int[] nums) {
        if (nums.length == 0) {
            return 0;
        }
        int slow = 0, fast = 0;
        while (fast < nums.length) {
            if (nums[fast] != nums[slow]) {
                slow++;
                // keep nums[0..slow] free of duplicates
                nums[slow] = nums[fast];
            }
            fast++;
        }
        // the array length is the index + 1
        return slow + 1;
    }
}
```

<visual slug='remove-duplicates-from-sorted-array' >

You can open the visualization panel below and click the line <code type="click">while (fast < nums.length)</code> multiple times to see the two pointers keep `nums[0..slow]` free of duplicates:

</visual>

Let's extend this a little and look at LeetCode Problem 83 "Remove Duplicates from Sorted List". If you are given a sorted singly linked list, how do you remove duplicates?

It is actually exactly the same as deduplicating an array. The only difference is that array assignments become pointer operations. Compare it with the previous code:

```java
class Solution {
    public ListNode deleteDuplicates(ListNode head) {
        if (head == null) return null;
        ListNode slow = head, fast = head;
        while (fast != null) {
            if (fast.val != slow.val) {
                // nums[slow] = nums[fast];
                slow.next = fast;
                // slow++;
                slow = slow.next;
            }
            // fast++
            fast = fast.next;
        }
        // disconnect from the duplicate elements that follow
        slow.next = null;
        return head;
    }
}
```

For the execution of the algorithm, see the visualization panel below:


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/remove-duplicates-from-sorted-list/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🥳 Code Visualization 🥳</strong>
</summary>
</details>
</a>
<hr/>

> [!NOTE]
> Some readers may ask: the duplicate elements in the linked list have not been deleted. Is it okay to just leave those nodes hanging on the list?
> 
> This brings us to the features of different languages. Languages with garbage collection, like Java/Python, can automatically find and reclaim the memory of these "dangling" linked list nodes for us. Languages like C++ have no automatic garbage collection mechanism, so we do need to manually free the memory of these nodes when writing code.
> 
> That said, as far as developing algorithmic thinking goes, we only need to know this fast and slow pointer technique.

**Besides removing duplicates from a sorted array/linked list, a problem may also ask you to "delete in place" certain elements of an array**.

For example, LeetCode Problem 27 "Remove Element". Take a look at the problem:





<Problem slug="remove-element" />

```java
// The function signature is as follows
int removeElement(int[] nums, int val);
```

The problem asks us to delete in place all elements in `nums` whose value is `val`. We still need the fast and slow pointer technique:

If `fast` meets an element whose value is `val`, skip it directly. Otherwise, assign it to the `slow` pointer and move `slow` one step forward.

This is exactly the same idea as the array deduplication problem mentioned earlier, so let's go straight to the code:

```java
class Solution {
    public int removeElement(int[] nums, int val) {
        int fast = 0, slow = 0;
        while (fast < nums.length) {
            if (nums[fast] != val) {
                nums[slow] = nums[fast];
                slow++;
            }
            fast++;
        }
        return slow;
    }
}
```

<visual slug='remove-element' >

You can open the visualization panel below and click the line <code type="click">while (fast !== null)</code> multiple times to see the two pointers keep `nums[0..slow]` free of duplicates:

</visual>

Note that there is one difference in detail from the solution for deduplicating a sorted array. Here we first assign to `nums[slow]` and then do `slow++`. This guarantees that `nums[0..slow-1]` contains no elements with value `val`, and the length of the final result array is `slow`.

Now that we have implemented this `removeElement` function, let's look at LeetCode Problem 283 "Move Zeroes":

Given an array `nums`, **modify it in place** so that all elements with value 0 are moved to the end of the array. The function signature is as follows:

```java
void moveZeroes(int[] nums);
```

For example, given `nums = [0,1,4,0,2]`, your algorithm has no return value, but it modifies the `nums` array in place to `[1,4,2,0,0]`.

Thinking of the problems discussed earlier, do you already have the answer?

You can solve this problem by slightly modifying the `removeElement` function from the previous problem, or by directly reusing the `removeElement` function.

The problem asks us to move all 0s to the end, which is really equivalent to removing all 0s from `nums` and then assigning 0 to all the elements after that:

```java
class Solution {
    public void moveZeroes(int[] nums) {
        // remove all 0s from nums and return the length of the array without 0s
        int p = removeElement(nums, 0);
        // set the elements of nums[p..] to 0
        for (; p < nums.length; p++) {
            nums[p] = 0;
        }
    }

    public int removeElement(int[] nums, int val) {
        // see the code implementation above
    }
}
```

<visual slug='move-zeroes' >

You can open the visualization panel below and click the line <code type="click">while (fast < nums.length)</code> multiple times to see the movement of the fast and slow pointers, then click the line <code type="click">nums[p] = 0;</code> multiple times to change all the remaining elements to 0:

</visual>

That about covers the problems on modifying arrays in place.

### Sliding Window

Another major category of fast and slow pointer problems on arrays is the "sliding window algorithm". In another article, [Sliding Window Algorithm Core Framework Explained](https://labuladong.online/algo/essential-technique/sliding-window-framework/), I gave the code framework of the sliding window:





```java
// pseudocode of the sliding window framework
int left = 0, right = 0;

while (right < nums.size()) {
    // expand the window
    window.addLast(nums[right]);
    right++;
    
    while (window needs shrink) {
        // shrink the window
        window.removeFirst(nums[left]);
        left++;
    }
}
```



I won't repeat the specific problems in this article. Here I only emphasize the fast and slow pointer nature of the sliding window algorithm:

The `left` pointer is behind and the `right` pointer is ahead. The part between the two pointers is the "window", and the algorithm solves certain problems by expanding and shrinking the "window".

## 2. Common Algorithms with Left and Right Pointers

### Binary Search

In another article, [Binary Search Framework Explained](https://labuladong.online/algo/essential-technique/binary-search-framework/), I discuss the details of binary search code in depth. Here I only write the simplest binary search algorithm, to highlight its two pointer nature:

```java
int binarySearch(int[] nums, int target) {
    // two pointers, left and right, moving toward each other
    int left = 0, right = nums.length - 1;
    while(left <= right) {
        int mid = (right + left) / 2;
        if(nums[mid] == target)
            return mid; 
        else if (nums[mid] < target)
            left = mid + 1; 
        else if (nums[mid] > target)
            right = mid - 1;
    }
    return -1;
}
```

### `n` Sum

Look at LeetCode Problem 167 "Two Sum II":

<Problem slug="two-sum-ii-input-array-is-sorted" />

As long as the array is sorted, you should think of the two pointer technique. The solution to this problem is a bit like binary search: by adjusting `left` and `right`, you can adjust the size of `sum`:

```java
class Solution {
    public int[] twoSum(int[] numbers, int target) {
        // two pointers, left and right, moving toward each other
        int left = 0, right = numbers.length - 1;
        while (left < right) {
            int sum = numbers[left] + numbers[right];
            if (sum == target) {
                // the problem requires indices starting from 1
                return new int[]{left + 1, right + 1};
            } else if (sum < target) {
                // make sum larger
                left++;
            } else if (sum > target) {
                // make sum smaller
                right--;
            }
        }
        return new int[]{-1, -1};
    }
}
```

In another article, [One Function to Solve All nSum Problems](https://labuladong.online/algo/practice-in-action/nsum/), I also use a similar left and right pointer technique to give a general approach to the `nSum` problem, which in essence also uses the two pointer technique.

### Reverse an Array

Most programming languages provide a `reverse` function. The principle behind it is actually very simple. LeetCode Problem 344 "Reverse String" has a similar requirement, asking you to reverse a character array of type `char[]`. Let's go straight to the code:

```java
void reverseString(char[] s) {
    // two pointers, left and right, moving toward each other
    int left = 0, right = s.length - 1;
    while (left < right) {
        // swap s[left] and s[right]
        char temp = s[left];
        s[left] = s[right];
        s[right] = temp;
        left++;
        right--;
    }
}
```

For more advanced problems about reversing arrays, see [Fancy Traversal Techniques for 2D Arrays](https://labuladong.online/algo/practice-in-action/2d-array-traversal-summary/).

### Palindrome Check

A palindrome is a string that reads the same forward and backward. For example, the strings `aba` and `abba` are both palindromes, because they are symmetric and are still themselves when reversed. On the other hand, the string `abac` is not a palindrome.

By now you can probably sense that palindrome problems must be closely related to left and right pointers. For example, if you are asked to determine whether a string is a palindrome, you can write the following code:

```java
boolean isPalindrome(String s) {
    // two pointers, left and right, moving toward each other
    int left = 0, right = s.length() - 1;
    while (left < right) {
        if (s.charAt(left) != s.charAt(right)) {
            return false;
        }
        left++;
        right--;
    }
    return true;
}
```

Now let me raise the difficulty a bit. Given a string, use the two pointer technique to find the longest palindrome in it. Can you do it?

This is LeetCode Problem 5 "Longest Palindromic Substring":

<Problem slug="longest-palindromic-substring" />

The function signature is as follows:

```java
String longestPalindrome(String s);
```

The difficulty in finding palindromes is that the length of a palindrome may be odd or even. The core of solving this problem is **the two pointer technique that expands from the center to both ends**.

If the length of a palindrome is odd, it has one center character. If the length is even, it can be considered to have two center characters. So we can first implement a function like this:

```java
// find the longest palindrome in s centered at s[l] and s[r]
String palindrome(String s, int l, int r) {
    // prevent index out of bounds
    while (l >= 0 && r < s.length()
            && s.charAt(l) == s.charAt(r)) {
        // two pointers, expanding to both sides
        l--; r++;
    }
    // return the longest palindrome centered at s[l] and s[r]
    return s.substring(l + 1, r);
}
```

This way, if you pass in the same `l` and `r`, it is equivalent to looking for a palindrome of odd length, and if you pass in adjacent `l` and `r`, it is equivalent to looking for a palindrome of even length.

So back to the longest palindrome problem, the general idea of the solution is:

```python
for 0 <= i < len(s):
    find the palindrome centered at s[i]
    find the palindrome centered at s[i] and s[i+1]
    update the answer
```

Translated into code, this solves the longest palindromic substring problem:

```java
String longestPalindrome(String s) {
    String res = "";
    for (int i = 0; i < s.length(); i++) {
        // the longest palindromic substring centered at s[i]
        String s1 = palindrome(s, i, i);
        // the longest palindromic substring centered at s[i] and s[i+1]
        String s2 = palindrome(s, i, i + 1);
        // res = longest(res, s1, s2)
        res = res.length() > s1.length() ? res : s1;
        res = res.length() > s2.length() ? res : s2;
    }
    return res;
}
```

<visual slug='longest-palindromic-substring' >

You can open the visualization panel below and click the line <code type="click">while (l >= 0 && r < s.length && s[l] === s[r])</code> multiple times to see the two pointers `l, r` expand to both sides:

</visual>

You may have noticed that the left and right pointers used for the longest palindromic substring are a bit different from those in the previous problems: the previous left and right pointers move from the two ends toward the middle, while the palindromic substring problem has the left and right pointers expand from the center toward the two ends. But this only comes up in palindrome problems, so I also classify it as left and right pointers.

That covers all the two pointer techniques related to arrays. For more extensions of these techniques, see [More Classic High-Frequency Two Pointer Problems on Arrays](https://labuladong.online/algo/problem-set/array-two-pointers/).







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [[Practice] Classic Binary Search Exercises](https://labuladong.online/algo/problem-set/binary-search/)
 - [[Practice] More Hash Table Exercises](https://labuladong.online/algo/problem-set/hash-table/)
 - [[Practice] Classic Backtracking Exercises I](https://labuladong.online/algo/problem-set/backtrack-i/)
 - [[Practice] Classic Backtracking Exercises III](https://labuladong.online/algo/problem-set/backtrack-iii/)
 - [[Practice] Math Technique Exercises](https://labuladong.online/algo/problem-set/math-tricks/)
 - [[Practice] Classic Two Pointer Exercises on Arrays](https://labuladong.online/algo/problem-set/array-two-pointers/)
 - [[Practice] More Classic Design Exercises](https://labuladong.online/algo/problem-set/ds-design/)
 - [[Practice] Classic Two Pointer Exercises on Linked Lists](https://labuladong.online/algo/problem-set/linkedlist-two-pointers/)
 - [One Method to Solve All nSum Problems](https://labuladong.online/algo/practice-in-action/nsum/)
 - [Fancy Traversal Techniques for 2D Arrays](https://labuladong.online/algo/practice-in-action/2d-array-traversal-summary/)
 - [Dynamic Programming Template for Subsequence Problems](https://labuladong.online/algo/dynamic-programming/subsequence-problem/)
 - [Combining Strengths: Bucket Sort](https://labuladong.online/algo/data-structure-basic/bucket-sort/)
 - [How to Check for a Palindrome Linked List](https://labuladong.online/algo/data-structure/palindrome-linked-list/)
 - [How to Efficiently Solve the Trapping Rain Water Problem](https://labuladong.online/algo/frequency-interview/trapping-rain-water/)
 - [Clever Use of the Binary Tree Preorder Position: Quick Sort](https://labuladong.online/algo/data-structure-basic/quick-sort/)
 - [The Framework Thinking for Learning Data Structures and Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/)
 - [Sweep Line Technique: Arranging Meeting Rooms](https://labuladong.online/algo/frequency-interview/scan-line-technique/)
 - [Extension: Array Deduplication (Hard Version)](https://labuladong.online/algo/frequency-interview/remove-duplicate-letters/)
 - [Sliding Window Algorithm Code Template](https://labuladong.online/algo/essential-technique/sliding-window-framework/)
 - [The Algorithmic Decisions Behind Tian Ji's Horse Racing](https://labuladong.online/algo/practice-in-action/advantage-shuffle/)
 - [Key Points and Pitfalls of Practicing Algorithms](https://labuladong.online/algo/intro/how-to-learn-algorithms/)
 - [A Practical Guide to Time and Space Complexity Analysis](https://labuladong.online/algo/essential-technique/complexity-analysis/)
 - [Tricks for Scoring Points in Algorithm Tests](../tech/problem-solving-tips.md)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [1. Two Sum](https://leetcode.com/problems/two-sum/?show=1) | [1. Two Sum](https://leetcode.cn/problems/two-sum/?show=1) | 🟢 |
| [125. Valid Palindrome](https://leetcode.com/problems/valid-palindrome/?show=1) | [125. Valid Palindrome](https://leetcode.cn/problems/valid-palindrome/?show=1) | 🟢 |
| [131. Palindrome Partitioning](https://leetcode.com/problems/palindrome-partitioning/?show=1) | [131. Palindrome Partitioning](https://leetcode.cn/problems/palindrome-partitioning/?show=1) | 🟠 |
| [267. Palindrome Permutation II](https://leetcode.com/problems/palindrome-permutation-ii/?show=1)🔒 | [267. Palindrome Permutation II](https://leetcode.cn/problems/palindrome-permutation-ii/?show=1)🔒 | 🟠 |
| [281. Zigzag Iterator](https://leetcode.com/problems/zigzag-iterator/?show=1)🔒 | [281. Zigzag Iterator](https://leetcode.cn/problems/zigzag-iterator/?show=1)🔒 | 🟠 |
| [42. Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/?show=1) | [42. Trapping Rain Water](https://leetcode.cn/problems/trapping-rain-water/?show=1) | 🔴 |
| [543. Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/?show=1) | [543. Diameter of Binary Tree](https://leetcode.cn/problems/diameter-of-binary-tree/?show=1) | 🟢 |
| [658. Find K Closest Elements](https://leetcode.com/problems/find-k-closest-elements/?show=1) | [658. Find K Closest Elements](https://leetcode.cn/problems/find-k-closest-elements/?show=1) | 🟠 |
| [75. Sort Colors](https://leetcode.com/problems/sort-colors/?show=1) | [75. Sort Colors](https://leetcode.cn/problems/sort-colors/?show=1) | 🟠 |
| [80. Remove Duplicates from Sorted Array II](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/?show=1) | [80. Remove Duplicates from Sorted Array II](https://leetcode.cn/problems/remove-duplicates-from-sorted-array-ii/?show=1) | 🟠 |
| [82. Remove Duplicates from Sorted List II](https://leetcode.com/problems/remove-duplicates-from-sorted-list-ii/?show=1) | [82. Remove Duplicates from Sorted List II](https://leetcode.cn/problems/remove-duplicates-from-sorted-list-ii/?show=1) | 🟠 |
| [9. Palindrome Number](https://leetcode.com/problems/palindrome-number/?show=1) | [9. Palindrome Number](https://leetcode.cn/problems/palindrome-number/?show=1) | 🟢 |
| - | [Sword Offer 21. Reorder an Array So That Odd Numbers Come Before Even Numbers](https://leetcode.cn/problems/diao-zheng-shu-zu-shun-xu-shi-qi-shu-wei-yu-ou-shu-qian-mian-lcof/?show=1) | 🟢 |
| - | [Sword Offer 57. Two Numbers with Sum s](https://leetcode.cn/problems/he-wei-sde-liang-ge-shu-zi-lcof/?show=1) | 🟢 |
| - | [Sword Offer II 018. Valid Palindrome](https://leetcode.cn/problems/XltzEq/?show=1) | 🟢 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)