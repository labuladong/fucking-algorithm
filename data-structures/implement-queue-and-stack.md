# Implement a Stack with Queues and a Queue with Stacks



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [225. Implement Stack using Queues](https://leetcode.com/problems/implement-stack-using-queues/) | [225. Implement Stack using Queues](https://leetcode.cn/problems/implement-stack-using-queues/) | 🟢 |
| [232. Implement Queue using Stacks](https://leetcode.com/problems/implement-queue-using-stacks/) | [232. Implement Queue using Stacks](https://leetcode.cn/problems/implement-queue-using-stacks/) | 🟢 |
| - | [Sword Offer 09. Implement a Queue with Two Stacks](https://leetcode.cn/problems/yong-liang-ge-zhan-shi-xian-dui-lie-lcof/) | 🟢 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Array Basics](https://labuladong.online/algo/data-structure-basic/array-basic/)
> - [Linked List Basics](https://labuladong.online/algo/data-structure-basic/linkedlist-basic/)
> - [Queue Basics](https://labuladong.online/algo/data-structure-basic/queue-stack-basic/)

A queue is a first-in, first-out data structure, and a stack is a first-in, last-out data structure. Visually, it looks like this:

![](https://labuladong.online/algo/images/stack-queue/1.jpg)

Under the hood, both data structures are actually implemented with arrays or linked lists; it is just that the APIs restrict their behavior. For the concrete implementations, see [Queue/Stack Principles and Implementation](https://labuladong.online/algo/data-structure-basic/queue-stack-basic/) in the basics chapter.

Today let's see how to use the properties of a "stack" to implement a "queue", and how to use a "queue" to implement a "stack".

### 1. Implement a Queue with Stacks

LeetCode problem 232 "Implement Queue using Stacks" asks us to implement the following API:

```java
class MyQueue {
    
    // add an element to the back of the queue
    public void push(int x);
    
    // remove the element at the front of the queue and return it
    public int pop();
    
    // return the element at the front of the queue
    public int peek();
    
    // check whether the queue is empty
    public boolean empty();
}
```

With two stacks `s1, s2`, we can implement the functionality of a queue (placing the stacks this way may make it easier to understand):

![](https://labuladong.online/algo/images/stack-queue/2.jpg)

When `push` is called to enqueue an element, we just push the element onto `s1`. For example, after we `push` the 3 elements 1, 2, 3, the underlying structure looks like this:

![](https://labuladong.online/algo/images/stack-queue/3.jpg)

Then what if we use `peek` to look at the front of the queue at this point? The front element should be 1, but in `s1` the 1 is pressed at the bottom of the stack. Now it's time for `s2` to act as a relay: when `s2` is empty, we can take out all the elements of `s1` and add them to `s2`. **The elements in `s2` are then in first-in, first-out order**:

![](https://labuladong.online/algo/images/stack-queue/4.jpg)

When `s2` contains elements, just call the `pop` method of `s2` directly. What pops out is the element inserted earliest, which implements the `pop` operation of the queue.

The complete code is as follows:

```java
class MyQueue {
    private Stack<Integer> s1, s2;
    
    public MyQueue() {
        s1 = new Stack<>();
        s2 = new Stack<>();
    }

    // add an element to the back of the queue
    public void push(int x) {
        s1.push(x);
    }
    
    // return the element at the front of the queue
    public int peek() {
        if (s2.isEmpty())
            // push the elements of s1 onto s2
            while (!s1.isEmpty()) {
                s2.push(s1.pop());
            }
        return s2.peek();
    }

    // remove the front element of the queue and return it
    public int pop() {
        // call peek first to make sure s2 is not empty
        peek();
        return s2.pop();
    }

     // check whether the queue is empty
     // the queue is empty only when both stacks are empty
    public boolean empty() {
        return s1.isEmpty() && s2.isEmpty();
    }
}
```

At this point, we have implemented a queue with stacks. The core idea is to have two stacks work together.

It is worth asking: what is the time complexity of these operations?

The interesting one is the `peek` operation. Calling it may trigger the `while` loop, in which case the time complexity is O(N), but most of the time the `while` loop is not triggered and the time complexity is O(1). Since the `pop` operation calls `peek`, its time complexity is the same as that of `peek`.

In a case like this, we can say that their **worst-case time complexity** is O(N), because they contain a `while` loop and **may** need to move elements from `s1` to `s2`.

But their **amortized time complexity** is O(1). Understand it this way: each element can be moved at most once, so the time complexity of the `peek` operation averaged over each element is O(1).

For how to analyze time complexity, see [A Practical Guide to Time and Space Complexity Analysis](https://labuladong.online/algo/essential-technique/complexity-analysis/).

### 2. Implement a Stack with Queues

If implementing a queue with two stacks is rather clever, then implementing a stack with a queue is rather simple and crude: a single queue as the underlying data structure is enough.

LeetCode problem 225 "Implement Stack using Queues" asks us to implement the following API:

```java
class MyStack {
    
    // add an element to the top of the stack
    public void push(int x);
    
    // remove the element at the top of the stack and return it
    public int pop();
    
    // return the element at the top of the stack
    public int top();
    
    // check whether the stack is empty
    public boolean empty();
}
```

Let's start with the `push` API. Just add the element to the queue and record the element at the back of the queue, because the back of the queue corresponds to the top of the stack. If `top` is called to look at the top of the stack, it can be returned directly:

```java
class MyStack {
    Queue<Integer> q = new LinkedList<>();
    int top_elem = 0;

    // add an element to the top of the stack
    public void push(int x) {
        // x is the back of the queue and the top of the stack
        q.offer(x);
        top_elem = x;
    }
    
    // return the element at the top of the stack
    public int top() {
        return top_elem;
    }

    public boolean empty() {
        return q.isEmpty();
    }
}
```

Our underlying data structure is a first-in, first-out queue, and each `pop` can only take an element from the front of the queue. But a stack is last-in, first-out, which means the `pop` API has to take an element from the back of the queue:

![](https://labuladong.online/algo/images/stack-queue/5.jpg)

The fix is simple and crude: take out everything in front and add it to the back of the queue, so that the former back element moves to the front, and then it can be taken out:

![](https://labuladong.online/algo/images/stack-queue/6.jpg)

```java
class MyStack {
    // to save space, the code given above is omitted...

    // remove the element at the top of the stack and return it
    public int pop() {
        int size = q.size();
        while (size > 1) {
            q.offer(q.poll());
            size--;
        }
        // the former back element has reached the front of the queue
        return q.poll();
    }
}
```

There is still a small problem with this implementation: the original back element was pushed to the front of the queue and deleted, but the `top_elem` variable was not updated. We need one more small modification:

```java
class MyStack {
    // to save space, the code given above is omitted...

    // remove the element at the top of the stack and return it
    public int pop() {
        int size = q.size();
        // leave 2 elements at the back of the queue
        while (size > 2) {
            q.offer(q.poll());
            size--;
        }
        // record the new back element
        top_elem = q.peek();
        q.offer(q.poll());
        // delete the former back element
        return q.poll();
    }
}
```

And that completes the implementation. The complete code is as follows:

```java
class MyStack {
    Queue<Integer> q = new LinkedList<>();
    int top_elem = 0;

    // add an element to the top of the stack
    public void push(int x) {
        q.offer(x);
        top_elem = x;
    }
    
    // remove the element at the top of the stack and return it
    public int pop() {
        int size = q.size();
        while (size > 2) {
            q.offer(q.poll());
            size--;
        }
        top_elem = q.peek();
        q.offer(q.poll());
        return q.poll();
    }
    
    // return the element at the top of the stack
    public int top() {
        return top_elem;
    }
    
    // check whether the stack is empty
    public boolean empty() {
        return q.isEmpty();
    }
}
```

Obviously, when implementing a stack with a queue, the `pop` operation takes O(N) time and all the other operations take O(1).

Personally, I think implementing a stack with a queue is nothing special, but implementing a queue with two stacks is worth learning.

![](https://labuladong.online/algo/images/stack-queue/4.jpg)

After elements are moved from stack `s1` to `s2`, they are in the first-in, first-out order of a queue in `s2`. This property is a bit like "two negatives make a positive", and it is indeed not easy to think of.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [[Practice] Classic Stack Exercises](https://labuladong.online/algo/problem-set/stack/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| - | [Sword Offer 09. Implement a Queue with Two Stacks](https://leetcode.cn/problems/yong-liang-ge-zhan-shi-xian-dui-lie-lcof/?show=1) | 🟢 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)