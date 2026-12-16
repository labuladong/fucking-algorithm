# How to Reverse a Linked List in Groups of k

<p align='center'>
<a href="https://github.com/labuladong/fucking-algorithm" target="view_window"><img alt="GitHub" src="https://img.shields.io/github/stars/labuladong/fucking-algorithm?label=Stars&style=flat-square&logo=GitHub"></a>
<a href="https://labuladong.online/algo/" target="_blank"><img class="my_header_icon" src="https://img.shields.io/static/v1?label=Courses&message=View&color=pink&style=flat"></a>
<a href="https://www.zhihu.com/people/labuladong"><img src="https://img.shields.io/badge/Zhihu-@labuladong-000000.svg?style=flat-square&logo=Zhihu"></a>
<a href="https://space.bilibili.com/14089380"><img src="https://img.shields.io/badge/Bilibili-@labuladong-000000.svg?style=flat-square&logo=Bilibili"></a>
</p>

![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: The price of the [website membership](https://labuladong.online/algo/intro/site-vip/) will increase soon; existing users can now renew~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [25. Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group/) | [25. Reverse Nodes in k-Group](https://leetcode.cn/problems/reverse-nodes-in-k-group/) | 🔴

**-----------**

The earlier article [Reverse Part of a Linked List Recursively](https://labuladong.online/algo/data-structure/reverse-linked-list-recursion/) covered how to recursively reverse part of a linked list. Some readers asked how to reverse a linked list iteratively, so the first part of this article covers how to reverse a singly linked list iteratively.

With this reverse function, we will still use recursion to solve LeetCode Problem 25 "Reverse Nodes in k-Group". So it's time to test your recursive thinking. Are you ready?

First look at the problem. It is not hard to understand:

<Problem slug="reverse-nodes-in-k-group" />

This problem often shows up in interview experience posts, and its difficulty on LeetCode is Hard. Is it really that hard?

Algorithm problems on basic data structures are actually not hard. As long as you break them down bit by bit based on their characteristics, there is generally nothing difficult. Let's break this problem down.

### 1. Analyzing the Problem

First, the earlier article [The Framework Thinking for Learning Data Structures](https://labuladong.online/algo/essential-technique/algorithm-summary/) mentioned that a linked list is a data structure with both recursive and iterative properties. If you think about it carefully, you will find that **this problem has a recursive nature**.

What does recursive nature mean? Let's go straight to a picture. For example, we call `reverseKGroup(head, 2)` on this linked list, that is, we reverse the list in groups of 2 nodes:

![](https://labuladong.online/algo/images/kgroup/1.jpg)

If I manage to reverse the first 2 nodes, how should the remaining nodes be handled? The remaining nodes also form a linked list, and its size (length) is smaller than the original list. This is called a **subproblem**.

![](https://labuladong.online/algo/images/kgroup/2.jpg)

We can move the original `head` pointer to the beginning of the remaining part of the list and then recursively call `reverseKGroup(head, 2)`, because the subproblem (the remaining part of the list) has exactly the same structure as the original problem (the whole list). This is the so-called recursive nature.

Having found the recursive nature, we can get the rough flow of the algorithm:

**1. First reverse the `k` elements starting from `head`**.

![](https://labuladong.online/algo/images/kgroup/3.jpg)

**2. Take the `k + 1`-th element as `head` and call the `reverseKGroup` function recursively**.

![](https://labuladong.online/algo/images/kgroup/4.jpg)

**3. Connect the results of the two steps above**.

![](https://labuladong.online/algo/images/kgroup/5.jpg)

That is the overall idea. One last thing worth noting is that every recursive function has a base case. What is it for this problem?

The problem says that if there are fewer than `k` elements left at the end, they stay unchanged. This is the base case, and it will show up in the code shortly.

### 2. Code Implementation

First, we need to implement a `reverse` function that reverses the elements within an interval. Before that, let's simplify further: given the head node of a linked list, how do you reverse the whole list?

<!-- muliti_language -->
```java
// reverse the linked list whose head node is a
ListNode reverse(ListNode a) {
    ListNode pre, cur, nxt;
    pre = null; cur = a; nxt = a;
    while (cur != null) {
        nxt = cur.next;
        // reverse node by node
        cur.next = pre;
        // update the pointer positions
        pre = cur;
        cur = nxt;
    }
    // return the head node after reversal
    return pre;
}
```

The execution of the algorithm is shown in the GIF below:

![](https://labuladong.online/algo/images/kgroup/8.gif)

This time it is implemented iteratively. It should be easy to understand with the help of the animation.

"Reverse the linked list whose head node is `a`" is really "reverse the nodes between `a` and null". So if you are asked to "reverse the nodes between `a` and `b`", can you do it?

Just change the function signature and change `null` to `b` in the code above:

<!-- muliti_language -->
```java
/** reverse the elements in the interval [a, b), note that it is left-closed, right-open */
ListNode reverse(ListNode a, ListNode b) {
    ListNode pre, cur, nxt;
    pre = null; cur = a; nxt = a;
    // just change the termination condition of the while loop
    while (cur != b) {
        nxt = cur.next;
        cur.next = pre;
        pre = cur;
        cur = nxt;
    }
    // return the head node after reversal
    return pre;
}
```

Now that we have iteratively implemented reversing part of a linked list, we just write the `reverseKGroup` function following the earlier logic:

<!-- muliti_language -->
```java
ListNode reverseKGroup(ListNode head, int k) {
    if (head == null) return null;
    // the interval [a, b) contains k elements to be reversed
    ListNode a, b;
    a = b = head;
    for (int i = 0; i < k; i++) {
        // fewer than k elements, no need to reverse, base case
        if (b == null) return head;
        b = b.next;
    }
    // reverse the first k elements
    ListNode newHead = reverse(a, b);
    // recursively reverse the rest of the linked list and connect them
    a.next = reverseKGroup(b, k);
    return newHead;
}
```

Let me explain the lines of code after the `for` loop. Note that the `reverse` function reverses the interval `[a, b)`, so the situation looks like this:

![](https://labuladong.online/algo/images/kgroup/6.jpg)

I won't expand on the recursive part. After the whole function finishes recursing, this is the result, which fully meets the requirements of the problem:

![](https://labuladong.online/algo/images/kgroup/7.jpg)

<visual slug='reverse-nodes-in-k-group'/>

### 3. Final Words

Judging by the view counts, not many people read the algorithm articles on basic data structures. I want to say that you will lose out because of this.

People like reading about dynamic programming problems, perhaps because they are common in interviews. But in my own understanding, many algorithm ideas come from data structures. One of the articles that made our WeChat account famous, [The Framework Thinking for Learning Data Structures](https://labuladong.online/algo/essential-technique/algorithm-summary/), mentioned that dynamic programming, backtracking, and divide and conquer are all really tree traversal, and isn't a tree just a linked list with multiple branches? If you can handle problems on basic data structures, solving general algorithm problems shouldn't take too much effort.

So how do you break down problems and discover their recursive nature? This only comes with more practice. In my premium data structure course, I explain the [Recursive Implementation of a Singly Linked List](https://aep.h5.xeknow.com/s/1RQzXc), which should help you deepen your understanding of recursion.



<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Binary Tree in Action (Ideas)](https://labuladong.online/algo/data-structure/binary-tree-part1/)
 - [Tricks for Scoring Points in Algorithm Tests](../tech/problem-solving-tips.md)
 - [Recursion Magic: Reverse a Singly Linked List](https://labuladong.online/algo/data-structure/reverse-linked-list-recursion/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN |
| :----: | :----: |
| [24. Swap Nodes in Pairs](https://leetcode.com/problems/swap-nodes-in-pairs/?show=1) | [24. Swap Nodes in Pairs](https://leetcode.cn/problems/swap-nodes-in-pairs/?show=1) |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**

***labuladong's Algorithm Notes* has been published. Follow the WeChat account for details, and reply "toolkit" (全家桶) there to download the companion PDF and the problem-solving toolkit**:

![](https://labuladong.online/algo/images/souyisou2.png)

====== Code in other languages ======

[25. Reverse Nodes in k-Group](https://leetcode-cn.com/problems/reverse-nodes-in-k-group)

### javascript

```js
/**
 * Definition for singly-linked list.
 * function ListNode(val, next) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.next = (next===undefined ? null : next)
 * }
 */


// example 1: reverse the linked list whose head node is a
let reverse = function (a) {
    let pre, cur, nxt;
    pre = null;
    cur = a;
    nxt = a;
    while (cur != null) {
        nxt = cur.next;
        // reverse node by node
        cur.next = pre;
        // update the pointer positions
        pre = cur;
        cur = nxt;
    }
    // return the head node after reversal
    return pre;
}

/** reverse the elements in the interval [a, b), note that it is left-closed, right-open */
let reverse = (a, b) => {
    let pre, cur, nxt;
    pre = null;
    cur = a;
    nxt = a;
    // just change the termination condition of the while loop
    while (cur !== b) {
        nxt = cur.next;
        cur.next = pre;
        pre = cur;
        cur = nxt;
    }
    // return the head node after reversal
    return pre;
}


/**
 * @param {ListNode} head
 * @param {number} k
 * @return {ListNode}
 */
let reverseKGroup = (head, k) => {
    if (head == null) return null;
    // the interval [a, b) contains k elements to be reversed
    let a, b;
    a = b = head;
    for (let i = 0; i < k; i++) {
        // fewer than k elements, no need to reverse, base case
        if(b==null) return head;
        b = b.next;
    }

    // reverse the first k elements
    let newHead = reverse(a,b);

    // recursively reverse the rest of the linked list and connect them
    a.next = reverseKGroup(b,k);
    return newHead;
}
```

