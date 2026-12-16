# How to Schedule Seats for Examinees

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
| [855. Exam Room](https://leetcode.com/problems/exam-room/) | [855. Exam Room](https://leetcode.cn/problems/exam-room/) | 🟠

**-----------**

This article covers LeetCode problem 855 "Exam Room", which is interesting and takes a certain amount of skill. This kind of problem isn't a contest of intelligence like dynamic programming; it tests your understanding of common data structures and your coding ability. Personally I think it deserves attention and study.

A side note: many readers ask how algorithm frameworks are worked out. In fact, frameworks are slowly dug out of the details. I hope that after reading our articles you can find time to do the related problems yourself. As the saying goes, what you learn on paper always feels shallow; to truly understand something, you must do it yourself.

Let me describe the problem first: suppose there is an exam room with a row of `N` seats, indexed `[0..N-1]`. Examinees enter the exam room **one after another** and may leave **at any time**.

As the examiner, you need to arrange seats for the examinees so that: **whenever a student enters, you maximize the distance between them and the nearest other person; if there are several such seats, assign the one with the smallest index**. This matches real life, right?

In other words, please implement a class like this:

<!-- muliti_language -->
```java
class ExamRoom {
    // constructor, takes the total number of seats N
    public ExamRoom(int N);
    // an examinee arrives, return the seat you assign to them
    public int seat();
    // the examinee sitting at position p has left
    // you can assume that there is always an examinee sitting at position p
    public void leave(int p);
}
```

For example, suppose the exam room has 5 seats, `[0..4]`:

When the first examinee enters (`seat()` is called), any position is fine, but you must assign the one with the smallest index, so return position 0.

When the second student enters (`seat()` is called again), they should be as far as possible from the people next to them, so return position 4.

When the third student enters, they should be as far as possible from the people next to them, so they should sit in the middle, seat 2.

If one more student enters, they can sit in seat 1 or 3; take the smaller index, 1.

And so on.

The situation just described didn't call the `leave` function, but you can surely spot the pattern:

**If we treat every two adjacent examinees as the endpoints of a line segment, then seating a new examinee means finding the longest segment and having the examinee "bisect" it in the middle; the midpoint is the seat assigned to them. `leave(p)` simply removes the endpoint `p`, so that the two adjacent segments merge into one**.

The core idea is simple, right? So this problem really tests your understanding of data structures. What data structure would you use to implement the logic above?

### 1. Analysis

Following the idea above, we first need to abstract the students sitting in the room into line segments, which we can simply represent with an array of size 2.

In addition, the idea requires us to find the "longest" segment, and also to remove and add segments.

**Whenever you need to get an extreme value in a dynamic process, you must use an ordered data structure. The ones we commonly use are binary heaps and balanced binary search trees**. A priority queue implemented with a binary heap gets the extreme value in O(logN) time, but it can only delete the maximum. A balanced binary tree can also get the extreme value, and it can modify or delete any value as well, all in O(logN) time.

In summary, a binary heap cannot support the `leave` operation, so we should use a balanced binary tree. So here we will use a Java data structure, `TreeSet`, which is an ordered data structure whose order is maintained by a red-black tree under the hood.

By the way, when sets (Set) or maps (Map) are mentioned, some readers may take it for granted that they are hash sets (HashSet) or hash tables (HashMap). This understanding is a bit off.

Hash sets/maps are implemented with hash functions and arrays under the hood. Their characteristics are that traversal has no fixed order but operations are efficient, with O(1) time complexity.

Sets/maps can also rely on other underlying data structures, commonly the red-black tree (a kind of balanced binary search tree), whose characteristic is that it automatically maintains the order of its elements, with O(logN) operations. These are generally called "ordered sets/maps".

The `TreeSet` we use is an ordered set. Its purpose is to keep the segments ordered by length, so that we can quickly find the longest segment and quickly delete and insert.

### 2. Simplifying the Problem

First, if there are several possible seats, we need to choose the one with the smallest index, right? **Let's simplify the problem and ignore this requirement for now**, and implement the idea above.

This problem also uses a common programming trick: using a "dummy segment" to let the algorithm start correctly. It is the same idea as the "dummy head node" needed in linked list algorithms.

<!-- muliti_language -->
```java
class ExamRoom {
    // map the endpoint p to the segment whose left endpoint is p
    private Map<Integer, int[]> startMap;
    // map the endpoint p to the segment whose right endpoint is p
    private Map<Integer, int[]> endMap;
    // store all segments by length in ascending order
    private TreeSet<int[]> pq;
    private int N;

    public ExamRoom(int N) {
        this.N = N;
        startMap = new HashMap<>();
        endMap = new HashMap<>();
        pq = new TreeSet<>((a, b) -> {
            // calculate the lengths of the two segments
            int distA = distance(a);
            int distB = distance(b);
            // the longer one is greater and goes later
            return distA - distB;
        });
        // first put a virtual segment in the sorted set
        addInterval(new int[] {-1, N});
    }

    /* remove a segment */
    private void removeInterval(int[] intv) {
        pq.remove(intv);
        startMap.remove(intv[0]);
        endMap.remove(intv[1]);
    }

    /* add a segment */
    private void addInterval(int[] intv) {
        pq.add(intv);
        startMap.put(intv[0], intv);
        endMap.put(intv[1], intv);
    }

    /* compute the length of a segment */
    private int distance(int[] intv) {
        return intv[1] - intv[0] - 1;
    }

    // ...
}
```

The "dummy segment" is really just a way to represent all the seats as one segment:

![](https://labuladong.online/algo/images/seat-schedule/1.jpg)

With the groundwork above, we can write the main APIs `seat` and `leave`:

```java
class ExamRoom {
    // ...

    public int seat() {
        // take the longest segment from the sorted set
        int[] longest = pq.last();
        int x = longest[0];
        int y = longest[1];
        int seat;
        if (x == -1) { // case 1
            seat = 0;
        } else if (y == N) { // case 2
            seat = N - 1;
        } else { // case 3
            seat = (y - x) / 2 + x;
        }
        // split the longest segment into two
        int[] left = new int[] {x, seat};
        int[] right = new int[] {seat, y};
        removeInterval(longest);
        addInterval(left);
        addInterval(right);
        return seat;
    }

    public void leave(int p) {
        // find the segments to the left and right of p
        int[] right = startMap.get(p);
        int[] left = endMap.get(p);
        // merge the two segments into one
        int[] merged = new int[] {left[0], right[1]};
        removeInterval(left);
        removeInterval(right);
        addInterval(merged);
    }
}
```

![](https://labuladong.online/algo/images/seat-schedule/2.jpg)

At this point, the algorithm is basically implemented. There is a lot of code, but the idea is simple: find the longest segment and split it into two in the middle, and the midpoint is the return value of `seat()`; find the segments to the left and right of `p` and merge them into one, which is the logic of `leave(p)`.

### 3. The Advanced Problem

However, the problem requires choosing the seat with the smallest index when there are multiple choices, and we ignored this just now. For example, the following case would go wrong:

![](https://labuladong.online/algo/images/seat-schedule/3.jpg)

Now the ordered set contains the segments `[0,4]` and `[4,9]`, so the longest segment `longest` is the latter. Following the logic of `seat`, it would split `[4,9]` and return seat 6. But the correct answer should be seat 2, because both 2 and 6 maximize the distance to the adjacent examinees, and the smaller one should be taken.

![](https://labuladong.online/algo/images/seat-schedule/4.jpg)

**When a problem has a requirement like this, the solution is to change how the ordered data structure sorts**. For this problem, that means changing the logic of the `TreeMap` comparator:

```java
pq = new TreeSet<>((a, b) -> {
    int distA = distance(a);
    int distB = distance(b);
    // if the lengths are equal, compare the indices
    if (distA == distB)
        return b[0] - a[0];
    return distA - distB;
});
```

Besides this, we also need to change the `distance` function. **It can't simply calculate the length between the two endpoints of a segment; instead, it should calculate the length between the midpoint of the segment and an endpoint**.

<!-- muliti_language -->
```java
class ExamRoom {
    // ...

    private int distance(int[] intv) {
        int x = intv[0];
        int y = intv[1];
        if (x == -1) return y;
        if (y == N) return N - 1 - x;
        // the length between the midpoint and the endpoint
        return (y - x) / 2;
    }
}
```

![](https://labuladong.online/algo/images/seat-schedule/5.jpg)

This way, the `distance` values of `[0,4]` and `[4,9]` are equal, and the algorithm compares their indices and splits the segment with the smaller one. With this, the problem is completely solved.

### 4. Summary

The problem in this article isn't really hard, although there seems to be a lot of code. The core is testing the understanding and use of ordered data structures. Let's sort it out.

Dynamic problems generally call for ordered data structures, such as balanced binary search trees and binary heaps. Their time complexities are similar, but the former supports more operations.

Since balanced binary search trees are so handy, why use binary heaps at all? Because the underlying structure of a binary heap is an array, which is simple to implement; see the earlier article [Binary Heap Explained](https://labuladong.online/algo/data-structure-basic/binary-heap-implement/) for details. Try implementing a red-black tree yourself! The operations are complex, and it takes up relatively more space. For each specific problem, you should still choose the appropriate data structure.

I hope this article helps.





**＿＿＿＿＿＿＿＿＿＿＿＿＿**

***labuladong's Algorithm Notes* has been published. Follow the WeChat account for details, and reply "toolkit" (全家桶) there to download the companion PDF and the problem-solving toolkit**:

![](https://labuladong.online/algo/images/souyisou2.png)

====== Code in other languages ======

[855. Exam Room](https://leetcode-cn.com/problems/exam-room)

### javascript

js has no built-in treeset implementation, and implementing one is rather troublesome.

array records the positions that are occupied

the cases for seat are as follows:

- if array is empty, seatNo defaults to 0
- if array has one element, compare the distances to the two ends and choose the farther one
- traverse pairwise and take the sum of the middle value and the initial value

```js
class ExamRoom {
    /**
     * @param {number} N
     */
    constructor(N) {
        this.array = [];
        this.seatNo = 0;
        this.number = N - 1;
    }
    /**
     * @return {number}
     */
    seat() {
        this.seatNo = 0;
        if (this.array.length == 1) {
            if (this.array[0] == 0) {
                this.seatNo = this.number;
            } else if (this.array[0] == this.number) {
                this.seatNo = 0;
            } else {
                let distance1 = this.array[0];
                let distance2 = this.number - this.array[0];
                if (distance1 >= distance2) {
                    this.seatNo = 0 + distance1;
                } else {
                    this.seatNo = distance1 + distance2;
                }
            }
        } else if ((this.array.length > 1)) {
            let maxDistance = this.array[0], start;
            for (let i = 0; i < this.array.length - 1; i++) {
                let distance = Math.floor((this.array[i + 1] - this.array[i] >>> 1));
                if (maxDistance < distance) {
                    maxDistance = distance;
                    start = this.array[i]
                    this.seatNo = start + maxDistance;
                }
            }
            if (this.number - this.array[this.array.length - 1] > maxDistance) {
                this.seatNo = this.number;
            }
        }
        this.array.push(this.seatNo);
        this.array.sort((a, b) => { return a - b })
        return this.seatNo;
    }
    /** 
     * @param {number} p
     * @return {void}
     */
    leave(p) {
        let index = this.array.indexOf(p)
        this.array.splice(index, 1)
    };
}
```

