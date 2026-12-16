# Algorithms Are Like Building LEGO: Implement LRU by Hand



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [146. LRU Cache](https://leetcode.com/problems/lru-cache/) | [146. LRU Cache](https://leetcode.cn/problems/lru-cache/) | 🟠 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Linked List Basics](https://labuladong.online/algo/data-structure-basic/linkedlist-basic/)
> - [Hash Table Basics](https://labuladong.online/algo/data-structure-basic/hashmap-basic/)

The LRU algorithm is a cache eviction policy. The principle isn't hard, but writing a bug-free version in an interview takes some skill: you need to abstract and break down the data structures layer by layer. This article will show you how to write some beautiful code.

The key data structure used by the LRU algorithm is the linked hash map, `LinkedHashMap`. [Implement a Linked Hash Map Step by Step](https://labuladong.online/algo/data-structure-basic/hashtable-with-linked-list/) in the data structure basics chapter specifically explains the principle and code implementation of the linked hash map. It's fine if you haven't read it; this article will explain the core principle of the linked hash map again so that we can implement the LRU algorithm.

A computer's cache capacity is limited. When the cache is full, some content must be deleted to make room for new content. The question is, what should be deleted? We certainly want to delete the cached data that isn't much use and keep the useful data in the cache for later use. So what kind of data do we consider "useful"?

The LRU cache eviction algorithm is a common policy. LRU stands for Least Recently Used. That is, we consider recently used data to be "useful" and data that hasn't been used for a long time to be useless. When memory is full, we first delete the data that hasn't been used for a long time.

Here's a simple example. Android phones can run apps in the background. Say I opened "Settings", "Phone Manager" and "Calendar" in turn. Their order in the background is now:

![](https://labuladong.online/algo/images/lru/1.jpg)

But if I now visit the "Settings" screen, "Settings" is moved up to the first position, like this:

![](https://labuladong.online/algo/images/lru/2.jpg)

Suppose my phone only allows 3 apps to be open at the same time, and it's now full. If I open a new app, "Clock", I must close one app to make room for "Clock". Which one should be closed?

According to the LRU policy, close "Phone Manager" at the bottom, because it has gone unused the longest, and then put the newly opened app at the top:

![](https://labuladong.online/algo/images/lru/3.jpg)

Now you should understand the LRU (Least Recently Used) policy. Of course, there are other cache eviction policies, such as evicting by access frequency (the LFU policy) instead of by access order, and so on. Each has its own use cases. This article covers the LRU policy, and I'll explain the LFU algorithm in [LFU Algorithm Explained](https://labuladong.online/algo/frequency-interview/lfu/).







## 1. LRU Algorithm Description

LeetCode 146 "LRU Cache" asks you to design a data structure:

First, it takes a `capacity` parameter as the maximum capacity of the cache. Then you implement two APIs: the `put(key, val)` method stores a key-value pair, and the `get(key)` method gets the `val` corresponding to `key`, returning -1 if `key` doesn't exist.

Note that both the `get` and `put` methods must have $O(1)$ time complexity. Let's look at a concrete example to see how the LRU algorithm works.

```java
// the cache capacity is 2
LRUCache cache = new LRUCache(2);
// you can think of cache as a queue
// suppose the left is the head of the queue and the right is the tail
// the most recently used is at the head, the least recently used at the tail
// parentheses represent a key-value pair (key, val)

cache.put(1, 1);
// cache = [(1, 1)]

cache.put(2, 2);
// cache = [(2, 2), (1, 1)]

// returns 1
cache.get(1);
// cache = [(1, 1), (2, 2)]
// explanation: key 1 was just accessed, so it is moved to the head of the queue
// return the value 1 corresponding to key 1

cache.put(3, 3);
// cache = [(3, 3), (1, 1)]
// explanation: the cache is full, so something must be deleted to free up space
// delete the least recently used data first, i.e., the data at the tail
// then insert the new data at the head

// returns -1 (not found)
cache.get(2);
// cache = [(3, 3), (1, 1)]
// explanation: there is no data with key 2 in cache

cache.put(1, 4);    
// cache = [(1, 4), (3, 3)]
// explanation: key 1 already exists, so overwrite the original value 1 with 4
// don't forget to also move the key-value pair to the head
```

## 2. LRU Algorithm Design

From the operations above, for the `put` and `get` methods to have O(1) time complexity, we can summarize the conditions that the `cache` data structure must meet:

1. Obviously, the elements in `cache` must be ordered by time, to distinguish recently used data from data that hasn't been used for a long time. When the capacity is full, the least recently used element must be deleted to make room.

2. We need to quickly check whether a `key` exists in `cache` and get the corresponding `val`.

3. Each time a `key` in `cache` is accessed, that element must become the most recently used one, which means `cache` must support fast insertion and deletion at any position.

So what data structure satisfies all of these conditions? Hash tables are fast for lookup, but the data has no fixed order. Linked lists have an order and are fast for insertion and deletion, but slow for lookup. Combine the two and we get a new data structure: the linked hash map, `LinkedHashMap`.







The core data structure of the LRU cache algorithm is the linked hash map, a combination of a doubly linked list and a hash table. This data structure looks like this:

![](https://labuladong.online/algo/images/lru/4.jpg)

With the help of this structure, let's analyze the 3 conditions above one by one:

1. If we always add elements at the tail of the linked list by default, then obviously the closer an element is to the tail, the more recently it was used, and the closer it is to the head, the longer it has gone unused.

2. For a given `key`, we can quickly locate the node in the linked list through the hash table and thus get the corresponding `val`.

3. A linked list obviously supports fast insertion and deletion at any position: just change the pointers. It's just that a traditional linked list can't quickly access the element at a given position by index. Here, with the help of the hash table, we can quickly map a `key` to any linked list node and then insert or delete.

**Readers may ask: why does it have to be a doubly linked list? Would a singly linked list work? Also, since the hash table already stores `key`, why does the linked list need to store both `key` and `val`? Wouldn't storing only `val` be enough**?

While you only think, everything is a question; only by doing do you get the answers. The reasons for this design can only be understood after we implement the LRU algorithm ourselves, so let's start looking at the code~

## 3. Code Implementation

Many programming languages have a built-in linked hash map or library functions with LRU-like functionality. But to help you understand the details of the algorithm, let's first reinvent the wheel and implement the LRU algorithm ourselves, and then implement it again with Java's built-in `LinkedHashMap`.

First, let's write the node class of the [doubly linked list](https://labuladong.online/algo/data-structure-basic/linkedlist-basic/). For simplicity, both `key` and `val` are assumed to be int:

```java
class Node {
    public int key, val;
    public Node next, prev;
    public Node(int k, int v) {
        this.key = k;
        this.val = v;
    }
}
```

Then we use our `Node` type to build a doubly linked list and implement the few APIs the LRU algorithm needs:

```java
class DoubleList {  
    // dummy head and tail nodes
    private Node head, tail;  
    // number of elements in the linked list
    private int size;
    
    public DoubleList() {
        // initialize the data of the doubly linked list
        head = new Node(0, 0);
        tail = new Node(0, 0);
        head.next = tail;
        tail.prev = head;
        size = 0;
    }

    // add node x at the tail of the linked list, time O(1)
    public void addLast(Node x) {
        x.prev = tail.prev;
        x.next = tail;
        tail.prev.next = x;
        tail.prev = x;
        size++;
    }

    // delete node x from the linked list (x is guaranteed to exist)
    // since it's a doubly linked list and the target Node is given, time O(1)
    public void remove(Node x) {
        x.prev.next = x.next;
        x.next.prev = x.prev;
        size--;
    }
    
    // delete the first node of the linked list and return it, time O(1)
    public Node removeFirst() {
        if (head.next == tail)
            return null;
        Node first = head.next;
        remove(first);
        return first;
    }

    // return the length of the linked list, time O(1)
    public int size() { return size; }

}
```

If you're not familiar with linked list operations, see the earlier article [Implement a Doubly Linked List Step by Step](https://labuladong.online/algo/data-structure-basic/linkedlist-basic/).

Now we can answer the earlier question of "why it must be a doubly linked list": because we need the delete operation. Deleting a node requires not only the pointer to the node itself, but also operating on the pointer of its predecessor. Only a doubly linked list supports finding the predecessor directly, which keeps the operation's time complexity at O(1).

> [!IMPORTANT]
> Note that the doubly linked list API we implemented can only insert at the tail. In other words, data near the tail is the most recently used, and data near the head is the least recently used.

With the doubly linked list implemented, we just need to combine it with the hash table in the LRU algorithm. Let's set up the code framework first:

```java
class LRUCache {
    // key -> Node(key, val)
    private HashMap<Integer, Node> map;
    // Node(k1, v1) <-> Node(k2, v2)...
    private DoubleList cache;
    // maximum capacity
    private int cap;
    
    public LRUCache(int capacity) {
        this.cap = capacity;
        map = new HashMap<>();
        cache = new DoubleList();
    }
}
```

Don't rush to implement the `get` and `put` methods of the LRU algorithm yet. Since we have to maintain a doubly linked list `cache` and a hash table `map` at the same time, it's easy to miss some operations. For example, when deleting a `key`, we might delete the corresponding `Node` from `cache` but forget to delete the `key` from `map`.

**An effective way to solve this kind of problem is to provide a layer of abstract APIs on top of the two data structures**.

That is, try to keep the main LRU methods `get` and `put` from touching the details of `map` and `cache` directly. We can first implement the following functions:

```java
class LRUCache {
    // to save space, the code given above is omitted...

    // promote a key to the most recently used
    private void makeRecently(int key) {
        Node x = map.get(key);
        // first delete this node from the linked list
        cache.remove(x);
        // reinsert it at the tail of the queue
        cache.addLast(x);
    }

    // add a most recently used element
    private void addRecently(int key, int val) {
        Node x = new Node(key, val);
        // the tail of the linked list is the most recently used element
        cache.addLast(x);
        // don't forget to add the mapping of key in map
        map.put(key, x);
    }

    // delete a key
    private void deleteKey(int key) {
        Node x = map.get(key);
        // delete from the linked list
        cache.remove(x);
        // delete from map
        map.remove(key);
    }

    // delete the least recently used element
    private void removeLeastRecently() {
        // the first element at the head of the linked list is the least recently used
        Node deletedNode = cache.removeFirst();
        // also don't forget to delete its key from map
        int deletedKey = deletedNode.key;
        map.remove(deletedKey);
    }
}
```

Here we can answer the earlier question of "why store both key and val in the linked list instead of only val". Note that in the `removeLeastRecently` function, we need `deletedNode` to get `deletedKey`.

That is, when the cache is full, we not only have to delete the last `Node`, but also delete the `key` in `map` that maps to that node, and this `key` can only be obtained from the `Node`. If the `Node` structure stored only `val`, we couldn't know what the `key` is and couldn't delete the key in `map`, which would cause an error.

The methods above are simple wrappers around the operations. Calling these functions avoids operating on the `cache` linked list and the `map` hash table directly. Now let me first implement the `get` method of the LRU algorithm:

```java
class LRUCache {
    // to save space, the code given above is omitted...

    public int get(int key) {
        if (!map.containsKey(key)) {
            return -1;
        }
        // promote this data to the most recently used
        makeRecently(key);
        return map.get(key).val;
    }
}
```

The `put` method is slightly more complicated. Let's draw a diagram first to make its logic clear:

![](https://labuladong.online/algo/images/lru/put.jpg)

Now we can easily write the code of the `put` method:

```java
class LRUCache {
    // to save space, the code given above is omitted...
    
    public void put(int key, int val) {
        if (map.containsKey(key)) {
            // delete the old data
            deleteKey(key);
            // the newly inserted data is the most recently used data
            addRecently(key, val);
            return;
        }
        
        if (cap == cache.size()) {
            // delete the least recently used element
            removeLeastRecently();
        }
        // add as the most recently used element
        addRecently(key, val);
    }
}
```

At this point, you should have fully mastered the principle and implementation of the LRU algorithm. Here's the complete implementation:

```java
// doubly linked list node
class Node {
    public int key, val;
    public Node next, prev;
    public Node(int k, int v) {
        this.key = k;
        this.val = v;
    }
}

// doubly linked list
class DoubleList {  
    // dummy head and tail nodes
    private Node head, tail;  
    // number of elements in the linked list
    private int size;
    
    public DoubleList() {
        // initialize the data of the doubly linked list
        head = new Node(0, 0);
        tail = new Node(0, 0);
        head.next = tail;
        tail.prev = head;
        size = 0;
    }

    // add node x at the tail of the linked list, time O(1)
    public void addLast(Node x) {
        x.prev = tail.prev;
        x.next = tail;
        tail.prev.next = x;
        tail.prev = x;
        size++;
    }

    // delete node x from the linked list (x is guaranteed to exist)
    // since it's a doubly linked list and the target Node is given, time O(1)
    public void remove(Node x) {
        x.prev.next = x.next;
        x.next.prev = x.prev;
        size--;
    }
    
    // delete the first node of the linked list and return it, time O(1)
    public Node removeFirst() {
        if (head.next == tail)
            return null;
        Node first = head.next;
        remove(first);
        return first;
    }

    // return the length of the linked list, time O(1)
    public int size() { return size; }

}


class LRUCache {
    // key -> Node(key, val)
    private HashMap<Integer, Node> map;
    // Node(k1, v1) <-> Node(k2, v2)...
    private DoubleList cache;
    // maximum capacity
    private int cap;
    
    public LRUCache(int capacity) {
        this.cap = capacity;
        map = new HashMap<>();
        cache = new DoubleList();
    }
    
    public int get(int key) {
        if (!map.containsKey(key)) {
            return -1;
        }
        // promote this data to the most recently used
        makeRecently(key);
        return map.get(key).val;
    }
    
    public void put(int key, int val) {
        if (map.containsKey(key)) {
            // delete the old data
            deleteKey(key);
            // the newly inserted data is the most recently used data
            addRecently(key, val);
            return;
        }
        
        if (cap == cache.size()) {
            // delete the least recently used element
            removeLeastRecently();
        }
        // add as the most recently used element
        addRecently(key, val);
    }
    
    private void makeRecently(int key) {
        Node x = map.get(key);
        // first delete this node from the linked list
        cache.remove(x);
        // reinsert it at the tail of the queue
        cache.addLast(x);
    }

    private void addRecently(int key, int val) {
        Node x = new Node(key, val);
        // the tail of the linked list is the most recently used element
        cache.addLast(x);
        // don't forget to add the mapping of key in map
        map.put(key, x);
    }

    private void deleteKey(int key) {
        Node x = map.get(key);
        // delete from the linked list
        cache.remove(x);
        // delete from map
        map.remove(key);
    }

    private void removeLeastRecently() {
        // the first element at the head of the linked list is the least recently used
        Node deletedNode = cache.removeFirst();
        // also don't forget to delete its key from map
        int deletedKey = deletedNode.key;
        map.remove(deletedKey);
    }
}
```

You can also implement the LRU algorithm with Java's built-in `LinkedHashMap`, or with the `MyLinkedHashMap` implemented in [Implement a Linked Hash Map Step by Step](https://labuladong.online/algo/data-structure-basic/hashtable-with-linked-list/). The logic is exactly the same as before:

```java
class LRUCache {
    int cap;
    LinkedHashMap<Integer, Integer> cache = new LinkedHashMap<>();
    public LRUCache(int capacity) { 
        this.cap = capacity;
    }
    
    public int get(int key) {
        if (!cache.containsKey(key)) {
            return -1;
        }
        // make key the most recently used
        makeRecently(key);
        return cache.get(key);
    }
    
    public void put(int key, int val) {
        if (cache.containsKey(key)) {
            // modify the value of key
            cache.put(key, val);
            // make key the most recently used
            makeRecently(key);
            return;
        }
        
        if (cache.size() >= this.cap) {
            // the head of the linked list is the least recently used key
            int oldestKey = cache.keySet().iterator().next();
            cache.remove(oldestKey);
        }
        // add the new key to the tail of the linked list
        cache.put(key, val);
    }
    
    private void makeRecently(int key) {
        int val = cache.get(key);
        // delete key and reinsert it at the tail
        cache.remove(key);
        cache.put(key, val);
    }
}
```



And with that, there's no mystery left in the LRU algorithm. For more problems on data structure design, see [Classic Data Structure Design Exercises](https://labuladong.online/algo/problem-set/ds-design/).







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Understanding Session and Cookie in One Article](https://labuladong.online/zh/fullstack/auth/session-and-cookie/)
 - [Algorithms Are Like Building LEGO: Implement LFU by Hand](https://labuladong.online/algo/frequency-interview/lfu/)
 - [Tricks for Scoring Points in Algorithm Tests](../tech/problem-solving-tips.md)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| - | [Sword Offer II 031. LRU Cache](https://leetcode.cn/problems/OrIXps/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)