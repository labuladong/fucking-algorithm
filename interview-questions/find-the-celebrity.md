# Searching for Him in the Crowd: The Celebrity Problem



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [277. Find the Celebrity](https://leetcode.com/problems/find-the-celebrity/)🔒 | [277. Find the Celebrity](https://leetcode.cn/problems/find-the-celebrity/)🔒 | 🟠 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Graph Structure Basics and Generic Implementation](https://labuladong.online/algo/data-structure-basic/graph-basic/)

Today let's discuss the classic "celebrity problem":

You are given the social relationships of `n` people (you know whether any two people know each other), and you need to find the "celebrity" among them.

A "celebrity" meets two conditions:

1. Everyone else knows the "celebrity".

2. The "celebrity" doesn't know anyone else.

This is a graph-related algorithm problem. Social relationships can essentially be abstracted as a graph.

If we treat each person as a node in the graph and the relationship "knows" as a directed edge between nodes, then the celebrity is a special node in this graph:

![](https://labuladong.online/algo/images/celebrity/1.jpeg)

**This node has no directed edge pointing to any other node, and every other node has a directed edge pointing to it**.

Or, to put it more professionally, the celebrity node has outdegree 0 and indegree `n - 1`.

So how are the social relationships of these `n` people represented?

The earlier article [Graph Algorithm Basics](https://labuladong.online/algo/data-structure-basic/graph-basic/) said that graphs have two storage forms, the adjacency list and the adjacency matrix. The main advantage of the adjacency list is that it saves storage space; the main advantage of the adjacency matrix is that it can quickly determine whether two nodes are adjacent.

For the celebrity problem, we obviously often need to determine whether two people know each other, that is, whether two nodes are adjacent, so we can use an adjacency matrix to represent the social relationships between people.

Described as an algorithm problem, the celebrity problem looks like this:

You are given a two-dimensional array (adjacency matrix) `graph` of size `n x n` representing a graph with `n` nodes. Each person is a node in the graph, numbered from `0` to `n - 1`.

If `graph[i][j] == 1`, person `i` knows person `j`; if `graph[i][j] == 0`, person `i` does not know person `j`.

Given this graph of the relationships between people, determine whether there is a "celebrity" among these `n` people.

If there is one, the algorithm returns the celebrity's number; if not, it returns -1.

The function signature is as follows:

```java
int findCelebrity(int[][] graph);
```

For example, if the input adjacency matrix looks like this:

![](https://labuladong.online/algo/images/celebrity/2.jpeg)

then the algorithm should return 2.

LeetCode problem 277 "Find the Celebrity" is this classic problem, but instead of passing you the adjacency matrix directly, it only tells you the total number of people `n` and provides an API `knows` to query the social relationships between people:

```java
// can be called directly, returns whether i knows j
boolean knows(int i, int j);

// implement this: return the number of the "celebrity"
int findCelebrity(int n) {
    // todo
}
```

Clearly, the `knows` API is essentially still accessing the adjacency matrix. For simplicity, from here on we'll discuss this classic problem in LeetCode's form.

## Brute-Force Solution

Off the top of our heads, we can write a simple and crude algorithm:

```java
class Solution extends Relation {
    public int findCelebrity(int n) {
        for (int cand = 0; cand < n; cand++) {
            int other;
            for (other = 0; other < n; other++) {
                if (cand == other) continue;
                // make sure everyone else knows cand, and cand doesn't know anyone else
                // otherwise cand cannot be the celebrity
                if (knows(cand, other) || !knows(other, cand)) {
                    break;
                }
            }
            if (other == n) {
                // found the celebrity
                return cand;
            }
        }
        // nobody has the properties of a celebrity
        return -1;
    }
}
```

`cand` is short for candidate. Our brute-force algorithm enumerates from the beginning, treats each person as a candidate, and checks whether they meet the conditions of a "celebrity".

As I just said, the `knows` function accesses a two-dimensional adjacency matrix under the hood, and one call takes O(1) time, so the overall worst-case time complexity of this brute-force solution is O(N^2).

So is there a smarter way to optimize the time complexity? There is indeed room for optimization. Think about it: where are we spending the most time now?

For each candidate `cand`, we use an inner for loop to check whether this `cand` meets the conditions of a "celebrity".

This inner for loop looks dumb. Although determining that a person "is a celebrity" requires a for loop, determining that a person "is not a celebrity" doesn't take that much trouble.

**Because the definition of "celebrity" guarantees that the "celebrity" is unique, we can use elimination: first rule out the people who are obviously not the "celebrity", thereby avoiding nested for loops and reducing the time complexity**.







## Optimized Solution

Let me repeat the definition of a "celebrity":

1. Everyone else knows the celebrity.

2. The celebrity doesn't know anyone else.

This definition is interesting: it guarantees that there is at most one celebrity in the crowd.

That's easy to understand: if two people were both celebrities, the two conditions would contradict each other.

**In other words, by looking at the relationship between any two candidates, I can always determine that one of them is not the celebrity and rule that person out**.

As for whether the other candidate is the celebrity, we certainly can't tell just from the relationship between the two. But that's not important. What matters is that we've ruled out a candidate who is definitely not the celebrity and narrowed the circle.

This is the core of the optimization and also the harder part to understand, so let's first talk about why looking at the relationship between any two candidates lets us rule one out.

Think about it: what can the relationship between two people look like?

There are only four kinds: you know me but I don't know you, I know you but you don't know me, we know each other, or neither of us knows the other.

If we represent people as nodes, with a red directed edge meaning "doesn't know" and a green directed edge meaning "knows", then the relationship between two people can only be one of the following four cases:

![](https://labuladong.online/algo/images/celebrity/3.jpeg)

Let's say the numbers of these two people are `cand` and `other`, and then analyze each case one by one to see how to rule one person out.

In case 1, `cand` knows `other`, so `cand` is definitely not the celebrity and is ruled out, because a celebrity cannot know anyone else.

In case 2, `other` knows `cand`, so `other` is definitely not the celebrity and is ruled out.

In case 3, they know each other, so neither is the celebrity, and we can rule out either one.

In case 4, they don't know each other, so neither is the celebrity, and we can rule out either one, because the celebrity should be known by everyone else.

In summary, just by looking at the relationship between any two people, we can determine that at least one of them is not the celebrity. The checks above can be expressed with the following code:

```java
if (knows(cand, other) || !knows(other, cand)) {
    // cand cannot be the celebrity
} else {
    // other cannot be the celebrity
}
```

If you understand this property, writing the optimized solution is simple.

**We can keep picking two from the candidates and ruling one out, until only one candidate is left, and then use a for loop to check whether this candidate is a genuine "celebrity"**.

The complete code for this idea is as follows:

```java
class Solution extends Relation {
    public int findCelebrity(int n) {
        if (n == 1) return 0;
        // put all candidates into the queue
        LinkedList<Integer> q = new LinkedList<>();
        for (int i = 0; i < n; i++) {
            q.addLast(i);
        }
        // keep ruling out candidates until only one is left, then stop the loop
        while (q.size() >= 2) {
            // take out two candidates each time and rule one out
            int cand = q.removeFirst();
            int other = q.removeFirst();
            if (knows(cand, other) || !knows(other, cand)) {
                // cand cannot be the celebrity, rule it out and put other back in the queue
                q.addFirst(other);
            } else {
                // other cannot be the celebrity, rule it out and put cand back in the queue
                q.addFirst(cand);
            }
        }

        // now only one candidate is left, check whether they really are the celebrity
        int cand = q.removeFirst();
        for (int other = 0; other < n; other++) {
            if (other == cand) {
                continue;
            }
            // make sure everyone else knows cand, and cand doesn't know anyone else
            if (!knows(other, cand) || knows(cand, other)) {
                return -1;
            }
        }
        // cand is the celebrity
        return cand;
    }
}
```

This algorithm avoids nested for loops and reduces the time complexity to O(N). However, it introduces a queue to store the set of candidates, which takes O(N) space.

> [!NOTE]
> The `LinkedList` only serves as a container to hold the candidates. Each time we take out two to compare and eliminate one, but it doesn't matter which two we take. In other words, the order in which candidates return to the queue doesn't matter. We use `addFirst` just to make the later optimization easier; you could use `addLast` instead and the result would be the same.

Can we optimize further and get rid of the space complexity as well?

## Final Solution

If you understand the optimized solution above, you can actually solve this problem without extra space. The code is as follows:

```java
class Solution extends Relation {
    public int findCelebrity(int n) {
        int cand = 0;
        for (int other = 1; other < n; other++) {
            if (!knows(other, cand) || knows(cand, other)) {
                // cand cannot be the celebrity, rule it out
                // assume other is the celebrity
                cand = other;
            } else {
                // other cannot be the celebrity, rule it out
                // nothing to do, keep assuming cand is the celebrity
            }
        }

        // cand is now the final result of the elimination, but it is not guaranteed to be the celebrity
        for (int other = 0; other < n; other++) {
            if (cand == other) continue;
            // need to make sure everyone else knows cand, and cand doesn't know anyone else
            if (!knows(other, cand) || knows(cand, other)) {
                return -1;
            }
        }

        return cand;
    }
}
```

Our previous solution used a `LinkedList` as a queue to store the set of candidates. This optimized solution uses the alternating changes of `other` and `cand` to simulate our earlier queue operations, avoiding the extra storage space.

Now the solution to the celebrity problem has O(N) time complexity and O(1) space complexity, which is already optimal.









**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)