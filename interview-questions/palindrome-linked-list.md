# How to Check for a Palindrome Linked List



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [234. Palindrome Linked List](https://leetcode.com/problems/palindrome-linked-list/) | [234. Palindrome Linked List](https://leetcode.cn/problems/palindrome-linked-list/) | 🟢 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Linked List Basics](https://labuladong.online/algo/data-structure-basic/linkedlist-basic/)
> - [Two-Pointer Techniques for Linked Lists](https://labuladong.online/algo/essential-technique/linked-list-skills-summary/)
> - [Summary of Two-Pointer Techniques for Arrays](https://labuladong.online/algo/essential-technique/array-two-pointers-summary/)

The earlier article [Summary of Two-Pointer Techniques for Arrays](https://labuladong.online/algo/essential-technique/array-two-pointers-summary/) covered problems related to palindromic strings and palindromic sequences. Let's briefly review them first.

The core idea of **finding** a palindrome is to expand from the center to both ends:

```java
// find the longest palindrome in s centered at s[left] and s[right]
String palindrome(String s, int left, int right) {
    // prevent index out of bounds
    while (left >= 0 && right < s.length()
            && s.charAt(left) == s.charAt(right)) {
        // two pointers, expanding to both sides
        left--;
        right++;
    }
    // return the longest palindrome centered at s[left] and s[right]
    return s.substring(left + 1, right);
}
```

Because the length of a palindrome may be odd or even, there is only one center when the length is odd and two centers when the length is even, so the function above needs to take `l` and `r`.

**Checking** whether a string is a palindrome is much simpler. There's no need to consider odd or even lengths; just use the [two-pointer technique](https://labuladong.online/algo/essential-technique/array-two-pointers-summary/) to close in from both ends toward the middle:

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

The code above is easy to understand, right? **Because a palindrome is symmetric, it should read the same forward and backward. This property is the key to solving palindrome problems**.

Now let's extend this simplest case to solve: how to check whether a "singly linked list" is a palindrome.

## 1. Checking for a Palindrome Singly Linked List

Look at LeetCode problem 234 "Palindrome Linked List":

<Problem slug="palindrome-linked-list" />

The function signature is as follows:

```java
boolean isPalindrome(ListNode head);
```

The key to this problem is that a singly linked list cannot be traversed backward, so the two-pointer technique cannot be used.

The simplest approach is to reverse the original list into a new linked list and then compare whether the two lists are the same. For how to reverse a linked list, see the earlier article [Recursively Reversing Part of a Linked List](https://labuladong.online/algo/data-structure/reverse-linked-list-recursion/).

I said in [The Framework Thinking for Learning Data Structures](https://labuladong.online/algo/essential-technique/algorithm-summary/) that a linked list also has a recursive structure, and a tree structure is just derived from the linked list. So **a linked list can also have preorder and postorder traversals, and by borrowing the idea of binary tree postorder traversal, we can traverse a linked list in reverse without explicitly reversing the original list**:

```java
// binary tree traversal framework
void traverse(TreeNode root) {
    // preorder traversal code
    traverse(root.left);
    // inorder traversal code
    traverse(root.right);
    // postorder traversal code
}

// recursively traverse the singly linked list
void traverse(ListNode head) {
    // preorder traversal code
    traverse(head.next);
    // postorder traversal code
}
```

What guidance does this framework offer? If I want to print the `val` values of the linked list in forward order, I can write code at the preorder position; conversely, if I want to traverse the list in reverse, I can operate at the postorder position:

```java
// print the element values of the singly linked list in reverse order
void traverse(ListNode head) {
    if (head == null) return;
    traverse(head.next);
    // postorder traversal code
    print(head.val);
}
```

At this point, with a slight modification we can imitate two pointers to check for a palindrome:

```java
class Solution {
    // pointer moving from left to right
    ListNode left;
    // pointer moving from right to left
    ListNode right;

    // record whether the linked list is a palindrome
    boolean res = true;

    boolean isPalindrome(ListNode head) {
        left = head;
        traverse(head);
        return res;
    }

    void traverse(ListNode right) {
        if (right == null) {
            return;
        }

        // use recursion to reach the end of the linked list
        traverse(right.next);

        // postorder position, where the right pointer points to the right end of the linked list
        // so it can be compared with the left pointer to check whether the list is a palindrome
        if (left.val != right.val) {
            res = false;
        }
        left = left.next;
    }
}
```

What is the core logic of doing this? **It actually puts the linked list nodes onto a stack and then takes them out, at which point the order of the elements is reversed**. We're just using the call stack of the recursive function.

<visual slug='is-palindrome' >

You can open the visualization panel below and click the line <code type="click">if (right === null)</code> several times to see the `right` pointer use the recursion stack to reach the end of the linked list. Then click the line <code type="click">left = left.next;</code> several times to see `left` move forward while the `right` pointer moves back, toward each other, until the palindrome check is complete:

</visual>

Of course, whether we create a reversed list or use postorder traversal, the time and space complexity are both O(N). Now let's think: can we solve this problem without extra space?

## 2. Optimizing the Space Complexity

A better idea is as follows:

**1. First, use the fast and slow pointers from [Two-Pointer Techniques for Linked Lists](https://labuladong.online/algo/essential-technique/linked-list-skills-summary/) to find the middle of the linked list**:

```java
ListNode slow, fast;
slow = fast = head;
while (fast != null && fast.next != null) {
    slow = slow.next;
    fast = fast.next.next;
}
// the slow pointer now points to the middle of the linked list
```

![](https://labuladong.online/algo/images/palindrome-list/1.jpg)



**2. If the `fast` pointer does not point to `null`, the length of the linked list is odd, and `slow` needs to move one more step forward**:

```java
if (fast != null)
    slow = slow.next;
```

![](https://labuladong.online/algo/images/palindrome-list/2.jpg)

**3. Reverse the rest of the linked list starting from `slow`. Now we can start comparing to check for a palindrome**:

```java
ListNode left = head;
ListNode right = reverse(slow);

while (right != null) {
    if (left.val != right.val)
        return false;
    left = left.next;
    right = right.next;
}
return true;
```

![](https://labuladong.online/algo/images/palindrome-list/3.jpg)



At this point, putting the 3 pieces of code above together solves this problem efficiently. For the `reverse` function, see [Reversing a Singly Linked List](https://labuladong.online/algo/data-structure/reverse-linked-list-recursion/):

```java
class Solution {
    public boolean isPalindrome(ListNode head) {
        ListNode slow, fast;
        slow = fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        
        if (fast != null)
            slow = slow.next;
        
        ListNode left = head;
        ListNode right = reverse(slow);
        while (right != null) {
            if (left.val != right.val)
                return false;
            left = left.next;
            right = right.next;
        }
        
        return true;
    }

    ListNode reverse(ListNode head) {
        ListNode pre = null, cur = head;
        while (cur != null) {
            ListNode next = cur.next;
            cur.next = pre;
            pre = cur;
            cur = next;
        }
        return pre;
    }
}
```

The algorithm process is shown in the GIF below:

![](https://labuladong.online/algo/images/kgroup/8.gif)

<visual slug='palindrome-linked-list'>

You can open the visualization panel below and click the line <code type="click">while (right != null)</code> several times to see the `left` and `right` pointers move toward each other until the palindrome check is complete:

</visual>

The overall time complexity of the algorithm is O(N) and the space complexity is O(1), which is already optimal.

I know some readers will surely ask: this solution is efficient, but it destroys the original structure of the input list. Can we avoid this flaw?

This is actually easy to solve. The key is to get the positions of the two pointers `p, q`:

![](https://labuladong.online/algo/images/palindrome-list/4.jpg)

Then we just need to add a piece of code before the function returns to restore the original order of the list:

```java
p.next = reverse(q);
```

Due to limited space, I won't write it out here. You can try it yourself.

## 3. Summary

First, finding a palindrome expands from the middle to both ends, while checking a palindrome shrinks from both ends to the middle. A singly linked list cannot be directly traversed in reverse, so you can create a new reversed list, use the postorder traversal of the list, or use a stack to process the singly linked list in reverse order.

As for checking a palindrome linked list, because of the special nature of palindromes, we don't need to reverse the whole list; reversing only part of it reduces the space complexity to O(1).










<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| - | [Sword Offer II 027. Palindrome Linked List](https://leetcode.cn/problems/aMhZSa/?show=1) | 🟢 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)