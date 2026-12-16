# Sweep Line Technique: Arranging Meeting Rooms



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [253. Meeting Rooms II](https://leetcode.com/problems/meeting-rooms-ii/)🔒 | [253. Meeting Rooms II](https://leetcode.cn/problems/meeting-rooms-ii/)🔒 | 🟠 |

**-----------**



In an interview a while ago, I was asked a very classic and very practical algorithm problem: the meeting room scheduling problem.

The similar problems on LeetCode are premium problems, so you may not be able to do them, but for a classic algorithm problem like this, it's still necessary to know the idea.

First, the problem. LeetCode 253 "Meeting Rooms II":

You are given several intervals of the form `[begin, end]`, representing the start and end times of several meetings. Compute the minimum number of meeting rooms you need to request.

The function signature is as follows:

```java
// returns the number of meeting rooms needed
int minMeetingRooms(int[][] meetings);
```

For example, given `meetings = [[0,30],[5,10],[15,20]]`, the algorithm should return 2, because the last two meetings conflict with the first one, and at least two meeting rooms are needed for all the meetings to go smoothly.

If meetings overlap in time, you have to request extra meeting rooms. So finding the minimum number of meeting rooms means computing the maximum number of meetings going on at the same moment.

In other words, **if you treat the time of each meeting as a line segment interval, the problem asks for the maximum number of overlapping intervals**, and that's all.

We've studied interval-related algorithms before. If you remember the [difference array technique](https://labuladong.online/algo/data-structure/diff-array/), it should be the first thing that comes to mind for this problem.

This problem is equivalent to the following: given an array that is initially all 0 and several intervals, add 1 to every element in each interval, and find the maximum value in the whole array at the end. This is a classic use case for the difference array, right? Just apply the `Difference` class given in the earlier article and the problem is solved.

But the difference array technique has one issue: you must actually construct that initial array of all 0s. Since we use array indices to represent time, the length of this array depends on the maximum value of the time intervals.

For example, for the input `meetings = [[0,30],[5,10],[15,20]]`, you have to construct an array of length 30. And if the input is `meetings = [[0,30],[5,10],[10^8,10^9]]`, you'd have to construct an array of length 10^9, which is obviously a problem. However, the data scale of this problem says time values are at most 10^6, which isn't particularly large, so the difference array method should pass.

But this article will teach you another technique for handling intervals, which solves this problem cleverly without constructing such a large array.







## Extensions of the Problem

We've written many articles about interval scheduling before, so let me take the opportunity to sort out the ideas for this type of problem:

**Scenario one**: suppose there is only one meeting room and several meetings. How do you fit as many meetings as possible into this room?

This problem requires sorting the meetings (intervals) by end time (right endpoint) and then processing them. See the earlier article [Time Management with Greedy Algorithms](https://labuladong.online/algo/frequency-interview/interval-scheduling/) for details.

**Scenario two**: you are given several short video clips and one longer video clip. Pick as few of the short clips as possible to splice together the longer clip.

This problem requires sorting the video clips (intervals) by start time (left endpoint) and then processing them. See the earlier article [A Greedy Algorithm from Video Stitching](https://labuladong.online/algo/frequency-interview/cut-video/) for details.

**Scenario three**: you are given several intervals, some of which may be short and completely covered by other intervals. Delete these covered intervals.

This problem requires sorting the intervals by left endpoint, after which you can find and delete the completely covered ones. See the earlier article [Remove Covered Intervals](https://labuladong.online/algo/practice-in-action/interval-problem-summary/) for details.

**Scenario four**: you are given several intervals. Merge all intervals that overlap.

This problem requires sorting the intervals by left endpoint, which makes it easy to find the overlapping ones. See the earlier article [Merge Overlapping Intervals](https://labuladong.online/algo/practice-in-action/interval-problem-summary/) for details.

**Scenario five**: two departments have booked several time slots in the same meeting room at the same time. Compute the conflicting time slots of the meeting room.

This problem gives you two lists of intervals and asks you to find their intersections. It requires sorting the intervals by left endpoint. See the earlier article [Interval Intersection Problem](https://labuladong.online/algo/practice-in-action/interval-problem-summary/) for details.

**Scenario six**: suppose there is only one meeting room and several meetings. How should the meetings be arranged to minimize the room's idle time?

This one takes some thought. Put plainly, it's a variation of the 0-1 knapsack problem:

The meeting room can be seen as a knapsack, and each meeting as an item whose value is the length of the meeting. How do you choose items (meetings) to maximize the value in the knapsack (the time the room is in use)?

Of course, the constraint of the knapsack here isn't a maximum weight, but that the items (meetings) can't conflict with each other. Sort the meetings by end time, then solve it with the idea from the earlier article [0-1 Knapsack Problem Explained](https://labuladong.online/algo/dynamic-programming/knapsack1/) plus a TreeMap.

LeetCode 1235 "Maximum Profit in Job Scheduling" is a similar problem. I've given a detailed solution in the plugin's explanations. You can install my [Chrome extension](https://labuladong.online/algo/intro/chrome/) to view it, so I won't spend space on it here.

**Scenario seven** is the one this article is about: given several meetings, minimize the number of meeting rooms requested.

OK, after so many examples, let's see how to solve today's problem.







## Problem Analysis

Let me repeat the essence of the problem:

**Given several time intervals, compute the "maximum" number of intervals overlapping at the same moment**.

The key point is: given any moment, can you tell how many meetings are going on at that moment?

If you can, then I traverse all the moments and find the maximum, which is the number of meeting rooms needed.

Is there a data structure or algorithm that, given several intervals, tells me how many intervals overlap at each position?

Long-time readers will surely recall an algorithm technique I've covered before: the [difference array technique](https://labuladong.online/algo/data-structure/diff-array/).

Imagine the timeline as an array with initial values of 0. Each time interval `[i, j]` is equivalent to a subarray. There is a meeting during this interval, so I add one to every element in this subarray.

In the end, don't I know how many meetings there are at each moment? And by traversing the whole array, don't I know the minimum number of meeting rooms needed?

For example, if the input is `meetings = [[0,30],[5,10],[15,20]]`, we add one to each of the index intervals `[0,30],[5,10],[15,20]` in the array, and finally traverse the array and take the maximum.

Remember? The difference array technique can add to or subtract from all the elements of an interval in O(1) time, so it can be used to solve this problem.

However, this solution isn't very efficient, so I'm not going to write out the difference array solution here. Interested readers can refer to the principle of the [difference array technique](https://labuladong.online/algo/data-structure/diff-array/) and try implementing it themselves.







**Building on the idea of the difference array, we can derive a more efficient and more elegant solution**.

First, let's project the time intervals of these meetings:

![](https://labuladong.online/algo/images/arrange-room/1.jpeg)

The red dots represent the start time of each meeting, and the green dots represent the end time of each meeting.

Now imagine a line with a counter sweeping across the timeline from left to right. Each time it meets a red dot, the counter `count` increases by one; each time it meets a green dot, the counter `count` decreases by one:

![](https://labuladong.online/algo/images/arrange-room/2.jpeg)

**This way, the number of meetings going on at each moment is the value of the counter `count`, and the maximum value of `count` is the number of meeting rooms needed**.

Readers familiar with the difference array technique can see at a glance that this sweep line is really the traversal of the difference array, which is why we say this solution is derived from the difference array technique.

## Code Implementation

So how do we write code to implement this sweeping process?

First, projecting the intervals is equivalent to sorting the start points and the end points of the intervals separately:

![](https://labuladong.online/algo/images/arrange-room/3.jpeg)

```java
int minMeetingRooms(int[][] meetings) {
    int n = meetings.length;
    int[] begin = new int[n];
    int[] end = new int[n];
    // take out the left endpoints and the right endpoints separately
    for(int i = 0; i < n; i++) {
        begin[i] = meetings[i][0];
        end[i] = meetings[i][1];
    }
    // after sorting, these are the red dots in the figure
    Arrays.sort(begin);
    // after sorting, these are the green dots in the figure
    Arrays.sort(end);

    // ...
}
```

Then it's simple. The sweep line moves from left to right, adding one to the counter on a red dot and subtracting one on a green dot. The maximum value of the counter `count` is the answer:

```java
class Solution {
    public int minMeetingRooms(int[][] meetings) {
        int n = meetings.length;
        int[] begin = new int[n];
        int[] end = new int[n];
        for(int i = 0; i < n; i++) {
            begin[i] = meetings[i][0];
            end[i] = meetings[i][1];
        }
        Arrays.sort(begin);
        Arrays.sort(end);

        // counter during the sweep
        int count = 0;
        // two pointer technique
        int res = 0, i = 0, j = 0;
        while (i < n && j < n) {
            if (begin[i] < end[j]) {
                // swept to a red dot
                count++;
                i++;
            } else {
                // swept to a green dot
                count--;
                j++;
            }
            // record the maximum value during the sweep
            res = Math.max(res, count);
        }
        
        return res;
    }
}
```

Here we use the [two pointer technique](https://labuladong.online/algo/essential-technique/array-two-pointers-summary/), simulating the advance of the sweep line based on the relative positions of `i, j`.

And with that, this problem is done. Of course, the problem can also be varied, such as giving you several meetings and asking whether `k` meeting rooms are enough. You can solve that easily too by applying the solution code in this article.








<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [1235. Maximum Profit in Job Scheduling](https://leetcode.com/problems/maximum-profit-in-job-scheduling/?show=1) | [1235. Maximum Profit in Job Scheduling](https://leetcode.cn/problems/maximum-profit-in-job-scheduling/?show=1) | 🔴 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)