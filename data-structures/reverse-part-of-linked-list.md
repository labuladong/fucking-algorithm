# All the Ways to Reverse a Singly Linked List



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [206. Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) | [206. Reverse Linked List](https://leetcode.cn/problems/reverse-linked-list/) | 🟢 |
| [25. Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group/) | [25. Reverse Nodes in k-Group](https://leetcode.cn/problems/reverse-nodes-in-k-group/) | 🔴 |
| [92. Reverse Linked List II](https://leetcode.com/problems/reverse-linked-list-ii/) | [92. Reverse Linked List II](https://leetcode.cn/problems/reverse-linked-list-ii/) | 🟠 |

**-----------**



The iterative solution for reversing a singly linked list isn't difficult, but the recursive implementation is a bit harder. If we raise the difficulty a little more and ask you to reverse only part of a singly linked list, can you implement it both iteratively and recursively? And going one step further, if you're asked to reverse the linked list in groups of k, how would you respond, dear reader?

This article goes from easy to hard and solves these linked list operations in one go. I'll use both recursion and iteration, along with the visualization panels, to help you understand, strengthening both your recursive thinking and your ability to manipulate linked list pointers.

## Reversing an Entire Singly Linked List

On LeetCode, the common structure of a singly linked list looks like this:

```java
// structure of a singly linked list node
class ListNode {
    int val;
    ListNode next;
    ListNode(int x) { val = x; }
}
```

Reversing a singly linked list is a fairly basic algorithm problem. LeetCode 206 "Reverse Linked List" is exactly this problem:

<Pronlem slug="reverse-linked-list" />

Let's try to solve this problem in several ways.

### Iterative Solution

The standard approach to this problem is the iterative solution: by manipulating a few pointers, we reverse the pointer direction of each node in the linked list. There's nothing hard about it; it's mainly about the details of the pointer operations.

Here is the code directly. With the comments and the visualization panel, it shouldn't be hard to understand:

```java
class Solution {
    // reverse the singly linked list starting at head
    public ListNode reverseList(ListNode head) {
        if (head == null || head.next == null) {
            return head;
        }
        // due to the structure of a singly linked list, at least three pointers are needed for iterative reversal
        // cur is the node being traversed, pre is the predecessor of cur, nxt is the successor of cur
        ListNode pre, cur, nxt;
        pre = null; cur = head; nxt = head.next;
        while (cur != null) {
            // reverse node by node
            cur.next = pre;
            // update the pointer positions
            pre = cur;
            cur = nxt;
            if (nxt != null) {
                nxt = nxt.next;
            }
        }
        // return the head node after reversal
        return pre;
    }
}
```

<visual slug="reverse-linked-list-iter" >

You can open the visualization panel below and click the line <code type="click">cur.next = pre</code> repeatedly to see the reversal process of the singly linked list:

</visual>

> [!TIP]
> The logic of the linked list code above isn't complicated, and mine isn't the only correct way to write it. But when manipulating pointers, there are some very basic and simple tips that can make your thinking clearer when writing code:
> 
> 1. Whenever an operation like `nxt.next` appears, you should reflexively think to check whether `nxt` is null first, otherwise you can easily get a null pointer exception.
> 
> 2. Pay attention to the loop's termination condition. You need to know where each pointer is when the loop ends in order to return the correct answer. If that feels complicated and you can't think it through, draw the simplest case and run the algorithm on it. For this problem, you can draw a singly linked list with only two nodes, `1->2`, and then you can determine where each pointer is after the loop ends.

### Recursive Solution

Although the pointer operations in the iterative solution above are a bit tedious, the idea is still fairly clear. If you were now asked to reverse a singly linked list with recursion, do you have any ideas?

Beginners will probably find it hard to come up with, and that's normal. Once you've learned the algorithmic thinking in the binary tree series later on, you may be able to come up with this algorithm yourself when you return to this problem.

Because the binary tree structure is itself an extension of the singly linked list, basically a linked list with two branches, the recursive thinking used on binary trees applies to singly linked lists just the same.

**The key to recursively reversing a singly linked list is that the problem itself has a subproblem structure**.

For example, suppose you're given a singly linked list `1->2->3->4` with `1` as the head node. If I ignore the head node `1` and take only the sublist `2->3->4`, that's also a singly linked list, right?

And your `reverseList` function can reverse any singly linked list I give it, right? So could you use this function to reverse the sublist `2->3->4` first, and then find a way to attach `1` to the very end of the reversed `4->3->2`? Wouldn't that complete the reversal of the whole linked list?





```java
reverseList(1->2->3->4) = reverseList(2->3->4) -> 1
```



**This is the "divide and conquer" idea: through the definition of the recursive function, break the original problem into several smaller subproblems with the same structure, and finally assemble the solution of the original problem from the answers to the subproblems**.

Later tutorials have dedicated chapters that explain and practice this way of thinking, so I won't expand on it here.

Let's first look at the code for recursively reversing a singly linked list:

```java
class Solution {
    // definition: given the head node of a singly linked list, reverse the list and return the new head node
    public ListNode reverseList(ListNode head) {
        if (head == null || head.next == null) {
            return head;
        }
        ListNode last = reverseList(head.next);
        head.next.next = head;
        head.next = null;
        return last;
    }
}
```

This algorithm is often used to show how clever and elegant recursion is. Let's explain this code in detail below, and at the end I'll give a visualization panel so you can explore the recursive process yourself.

For recursive algorithms based on the "divide and conquer" idea, the most important thing is to be clear about the definition of the recursive function. Specifically, our `reverseList` function is defined like this:

**Given a node `head`, reverse the linked list "starting at `head`", and return the head node after the reversal**.

With the function's definition clear, let's look at the problem again. For example, say we want to reverse this linked list:

![](https://labuladong.online/algo/images/reverse-linked-list/1.jpg)

Then after calling `reverseList(head)`, the recursion happens here:





```java
ListNode last = reverseList(head.next);
```



Don't jump into the recursion (how many stack frames can your brain hold?). Instead, use the function definition above to figure out what result this code produces:

![](https://labuladong.online/algo/images/reverse-linked-list/2.jpg)

After this `reverseList(head.next)` finishes, the whole linked list looks like this:

![](https://labuladong.online/algo/images/reverse-linked-list/3.jpg)

And according to the function definition, `reverseList` returns the head node after the reversal, which we store in the variable `last`.

Now let's look at the next piece of code:

```java
head.next.next = head;
```

![](https://labuladong.online/algo/images/reverse-linked-list/4.jpg)

Next:

```java
head.next = null;
return last;
```

![](https://labuladong.online/algo/images/reverse-linked-list/5.jpg)







Isn't it magical? The whole linked list is now reversed! Recursive code is this concise and elegant. But there are two things to watch out for:

1. A recursive function needs a base case, namely this part:

```java
if (head == null || head.next == null) {
    return head;
}
```

It means that if the linked list is empty or has only one node, the reversed result is the list itself, so just return it.

2. After the linked list is recursively reversed, the new head node is `last`, and the previous `head` becomes the last node. Don't forget that the end of the linked list must point to null:

```java
head.next = null;
```

And with that, the whole singly linked list is reversed. Magical, isn't it? Below is the visualization of recursively reversing a linked list:


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/reverse-linked-list/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🎃 Code Visualization 🎃</strong>
</summary>
</details>
</a>
<hr/>

> [!NOTE]
> Although the visualization panel can show every detail of the whole recursive process, I don't recommend that beginners get too hung up on the details. I suggest first understanding recursion with the way of thinking shown in the diagrams above, and then using the visualization panel to deepen your understanding.

> [!NOTE]
> It's worth mentioning that manipulating linked lists recursively is not efficient.
> 
> Compared with the iterative solution, the recursive solution has the same O(N) time complexity, but the iterative solution's space complexity is O(1), while the recursive solution needs a stack and its space complexity is O(N).
> 
> So recursive linked list operations are good for practicing recursive thinking, but when efficiency matters, the iterative algorithm is better.

## Reversing the First N Nodes of a Linked List

This time, let's implement a function like this:

```java
// reverse the first n nodes of the linked list (n <= length of the linked list)
ListNode reverseN(ListNode head, int n)
```

For example, for the linked list below, run `reverseN(head, 3)`:

![](https://labuladong.online/algo/images/reverse-linked-list/6.jpg)







### Iterative Solution

The iterative solution should be fairly easy to write. Just make small changes to the `reverseList` we implemented earlier:

```java
ListNode reverseN(ListNode head, int n) {
    if (head == null || head.next == null) {
        return head;
    }
    ListNode pre, cur, nxt;
    pre = null; cur = head; nxt = head.next;
    while (n > 0) {
        cur.next = pre;
        pre = cur;
        cur = nxt;
        if (nxt != null) {
            nxt = nxt.next;
        }
        n--;
    }
    // now cur is the (n + 1)-th node, and head is the tail node after the reversal
    head.next = cur;
    // now pre is the head node after the reversal
    return pre;
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/tutorial/reverse-n-iter/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌟 Code Visualization 🌟</strong>
</summary>
</details>
</a>
<hr/>



### Recursive Solution

The recursive idea is similar to recursively reversing the entire linked list; it only needs small changes:

```java
// successor node
ListNode successor = null;

// reverse n nodes starting at head and return the new head node
ListNode reverseN(ListNode head, int n) {
    if (n == 1) {
        // record the (n + 1)-th node
        successor = head.next;
        return head;
    }
    // starting at head.next, the first n - 1 nodes need to be reversed
    ListNode last = reverseN(head.next, n - 1);

    head.next.next = head;
    // connect the reversed head node to the nodes after it
    head.next = successor;
    return last;
}
```

The specific differences:

1. The base case becomes `n == 1`. Reversing a single element gives the element itself, and **at the same time we must record the successor node**, that is, the `n + 1`-th node.

2. Earlier, we set `head.next` directly to null, because after reversing the entire linked list, the original `head` becomes the last node of the list. But now `head` isn't necessarily the last node after the recursive reversal, so we need to record the `successor` (the `n + 1`-th node) and connect `head` to it after the reversal.





![](https://labuladong.online/algo/images/reverse-linked-list/7.jpg)


<hr/>
<a href="https://labuladong.online/algo-visualize/tutorial/list-reverse-n/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🍭 Code Visualization 🍭</strong>
</summary>
</details>
</a>
<hr/>



## Reversing Part of a Linked List

We can go one step further: given an index range, reverse that part of the singly linked list and leave the rest unchanged.

LeetCode 92 "Reverse Linked List II" is exactly this problem:





<Problem slug="reverse-linked-list-ii" />



The problem gives an index range `[m, n]` (indices start from 1) and asks you to reverse only the linked list elements in that range. The function signature is:

```java
ListNode reverseBetween(ListNode head, int m, int n)
```

### Iterative Solution

The purely iterative idea is straightforward: first find the `m - 1`-th node, then reuse the `reverseN` function we implemented earlier:

```java
class Solution {
    public ListNode reverseBetween(ListNode head, int m, int n) {
        if (m == 1) {
            return reverseN(head, n);
        }
        // find the predecessor of the m-th node
        ListNode pre = head;
        for (int i = 1; i < m - 1; i++) {
            pre = pre.next;
        }
        // start reversing from the m-th node
        pre.next = reverseN(pre.next, n - m + 1);
        return head;
    }

    ListNode reverseN(ListNode head, int n) {
        if (head == null || head.next == null) {
            return head;
        }
        ListNode pre, cur, nxt;
        pre = null; cur = head; nxt = head.next;
        while (n > 0) {
            cur.next = pre;
            pre = cur;
            cur = nxt;
            if (nxt != null) {
                nxt = nxt.next;
            }
            n--;
        }
        // now cur is the (n + 1)-th node, and head is the tail node after the reversal
        head.next = cur;
        // now pre is the head node after the reversal
        return pre;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/tutorial/reverse-linked-list-ii-iter/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>👾 Code Visualization 👾</strong>
</summary>
</details>
</a>
<hr/>



### Recursive Solution

The purely recursive solution still finds the `m - 1`-th node and then reuses the `reverseN` function we implemented earlier.

The key question is: how do we find the `m - 1`-th node recursively?

If we treat the index of `head` as 1, then we want to start reversing from the `m`-th element, right? What if we treat the index of `head.next` as 1? Then relative to `head.next`, the range to reverse should start from the `m - 1`-th element. And what about `head.next.next`...

This is really using recursion to iterate. We can write the code like this:

```java
class Solution {
    public ListNode reverseBetween(ListNode head, int m, int n) {
        // base case
        if (m == 1) {
            return reverseN(head, n);
        }
        // advance to the start of the reversal to trigger the base case
        head.next = reverseBetween(head.next, m - 1, n - 1);
        return head;
    }

    // successor node
    ListNode successor = null;

    // reverse n nodes starting at head and return the new head node
    ListNode reverseN(ListNode head, int n) {
        if (n == 1) {
            // record the (n + 1)-th node
            successor = head.next;
            return head;
        }
        ListNode last = reverseN(head.next, n - 1);

        head.next.next = head;
        head.next = successor;
        return last;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/reverse-linked-list-ii/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🎃 Code Visualization 🎃</strong>
</summary>
</details>
</a>
<hr/>



## Reversing a Linked List in Groups of K

This problem often shows up in interview write-ups, and its difficulty on LeetCode is Hard. Here is the problem:

<Problem slug="reverse-nodes-in-k-group" />

With all the groundwork laid above, is it really that hard? In fact, you just need to apply the "divide and conquer" thinking mode and directly reuse the `reverseN` function from before.







### Analysis

If you think about it carefully, you'll find that **this problem has a recursive nature**.

For example, suppose we call `reverseKGroup(head, 2)` on this linked list, i.e., reverse the linked list in groups of 2 nodes:

![](https://labuladong.online/algo/images/kgroup/1.jpg)

If I manage to reverse the first 2 nodes, what about the nodes after them? Those nodes also form a linked list, and its size (length) is smaller than the original one. This is what we call a smaller subproblem with the same structure.

We can move the original `head` pointer to the beginning of the remaining part of the linked list, and then keep calling `reverseKGroup(head, 2)` recursively:

![](https://labuladong.online/algo/images/kgroup/2.jpg)

Having found the recursive nature, we can get the rough flow of the algorithm:

**1. First reverse the `k` elements starting at `head`**. Here we can reuse the `reverseN` function implemented earlier.

![](https://labuladong.online/algo/images/kgroup/3.jpg)

**2. Take the `k + 1`-th element as `head` and call the `reverseKGroup` function recursively**.

![](https://labuladong.online/algo/images/kgroup/4.jpg)

**3. Connect the results of the two steps above**.

![](https://labuladong.online/algo/images/kgroup/5.jpg)

### Code Implementation

With the step-by-step explanation above, the code can be written right away. I'll use the iterative `reverseN` function here, but you can use the recursive one if you like:

```java
class Solution {
    public ListNode reverseKGroup(ListNode head, int k) {
        if (head == null) return null;
        // the interval [a, b) contains k elements to be reversed
        ListNode a, b;
        a = b = head;
        for (int i = 0; i < k; i++) {
            // fewer than k nodes, no need to reverse
            if (b == null) return head;
            b = b.next;
        }
        // reverse the first k elements
        ListNode newHead = reverseN(a, k);
        // now b points to the head node of the next group to be reversed
        // recursively reverse the rest of the linked list and connect them
        a.next = reverseKGroup(b, k);
        return newHead;
    }

    // the function implemented above that reverses the first N nodes
    ListNode reverseN(ListNode head, int n) {
        if (head == null || head.next == null) {
            return head;
        }
        ListNode pre, cur, nxt;
        pre = null; cur = head; nxt = head.next;
        while (n > 0) {
            cur.next = pre;
            pre = cur;
            cur = nxt;
            if (nxt != null) {
                nxt = nxt.next;
            }
            n--;
        }
        head.next = cur;
        return pre;
    }
}
```

That was quick. This problem is solved.


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/reverse-nodes-in-k-group/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌈 Code Visualization 🌈</strong>
</summary>
</details>
</a>
<hr/>


## Summary

Recursive thinking is a bit harder to understand than iterative thinking. The trick is: don't jump into the recursion; use a clear definition to implement the algorithm's logic.

For problems that look difficult, try breaking the whole into parts, and adapt some simple solutions to solve the hard problem.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [[Practice] Classic Two Pointer Exercises on Linked Lists](https://labuladong.online/algo/problem-set/linkedlist-two-pointers/)
 - [Binary Tree in Action (Ideas)](https://labuladong.online/algo/data-structure/binary-tree-part1/)
 - [How to Check for a Palindrome Linked List](https://labuladong.online/algo/data-structure/palindrome-linked-list/)
 - [Pancake Sorting Algorithm](https://labuladong.online/algo/frequency-interview/pancake-sorting/)
 - [Tricks for Scoring Points in Algorithm Tests](../tech/problem-solving-tips.md)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [2. Add Two Numbers](https://leetcode.com/problems/add-two-numbers/?show=1) | [2. Add Two Numbers](https://leetcode.cn/problems/add-two-numbers/?show=1) | 🟠 |
| [24. Swap Nodes in Pairs](https://leetcode.com/problems/swap-nodes-in-pairs/?show=1) | [24. Swap Nodes in Pairs](https://leetcode.cn/problems/swap-nodes-in-pairs/?show=1) | 🟠 |
| [445. Add Two Numbers II](https://leetcode.com/problems/add-two-numbers-ii/?show=1) | [445. Add Two Numbers II](https://leetcode.cn/problems/add-two-numbers-ii/?show=1) | 🟠 |
| - | [Sword Offer 24. Reverse Linked List](https://leetcode.cn/problems/fan-zhuan-lian-biao-lcof/?show=1) | 🟢 |
| - | [Sword Offer II 024. Reverse Linked List](https://leetcode.cn/problems/UHnkqh/?show=1) | 🟢 |
| - | [Sword Offer II 025. Add Two Numbers in Linked Lists](https://leetcode.cn/problems/lMSNwu/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)