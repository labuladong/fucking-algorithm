# Small but Beautiful Algorithm Technique: Difference Array



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [1094. Car Pooling](https://leetcode.com/problems/car-pooling/) | [1094. Car Pooling](https://leetcode.cn/problems/car-pooling/) | 🟠 |
| [1109. Corporate Flight Bookings](https://leetcode.com/problems/corporate-flight-bookings/) | [1109. Corporate Flight Bookings](https://leetcode.cn/problems/corporate-flight-bookings/) | 🟠 |
| [370. Range Addition](https://leetcode.com/problems/range-addition/)🔒 | [370. Range Addition](https://leetcode.cn/problems/range-addition/)🔒 | 🟠 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Array Basics](https://labuladong.online/algo/data-structure-basic/array-basic/)
> - [Prefix Sum Technique](https://labuladong.online/algo/data-structure/prefix-sum/)

The [Prefix Sum Technique](https://labuladong.online/algo/data-structure/prefix-sum/) is mainly suited to scenarios where the original array is not modified and the sum of some interval is queried frequently. The core code is the following:

```java
class PrefixSum {
    // prefix sum array
    private int[] preSum;

    // input an array and construct the prefix sum
    public PrefixSum(int[] nums) {
        // preSum[0] = 0, to make it easier to calculate the cumulative sum
        preSum = new int[nums.length + 1];
        // calculate the cumulative sum of nums
        for (int i = 1; i < preSum.length; i++) {
            preSum[i] = preSum[i - 1] + nums[i - 1];
        }
    }
    
    // query the cumulative sum of the closed interval [left, right]
    public int sumRange(int left, int right) {
        return preSum[right + 1] - preSum[left];
    }
}
```

![](https://labuladong.online/algo/images/difference/1.jpeg)



`preSum[i]` represents the sum of all elements in `nums[0..i-1]`. To get the sum of the interval `nums[i..j]`, we only need to compute `preSum[j+1] - preSum[i]`, instead of traversing the whole interval.

This article covers the "difference array", an algorithm technique very similar in idea to the prefix sum. **The difference array is mainly suited to scenarios where the elements in some interval of the original array are frequently incremented or decremented**.

For example, I give you an array `nums`, and then ask you to add 1 to everything in `nums[2..6]`, subtract 3 from everything in `nums[3..9]`, add 2 to everything in `nums[0..4]`, and so on...

After this fierce flurry of operations, I ask you: what are the final values of the `nums` array?

The usual approach is easy. You want me to add `val` to the interval `nums[i..j]`, so I'll just use a for loop to add it to each of them. What else can I do? The time complexity of this approach is $O(N)$. Since `nums` is modified very frequently in this scenario, the efficiency will be very low.

This is where the difference array technique comes in. Similar to the `preSum` array built in the prefix sum technique, we first build a difference array `diff` for the `nums` array, where **`diff[i]` is the difference between `nums[i]` and `nums[i-1]`**:

```java
int[] diff = new int[nums.length];
// build the difference array
diff[0] = nums[0];
for (int i = 1; i < nums.length; i++) {
    diff[i] = nums[i] - nums[i - 1];
}
```

![](https://labuladong.online/algo/images/difference/2.jpeg)



From this difference array `diff`, we can derive the original array `nums`. The code logic is as follows:

```java
int[] res = new int[diff.length];
// build the result array from the difference array
res[0] = diff[0];
for (int i = 1; i < diff.length; i++) {
    res[i] = res[i - 1] + diff[i];
}
```

**With the difference array `diff` built this way, we can quickly increment or decrement intervals**. If you want to add 3 to all the elements in the interval `nums[i..j]`, you only need `diff[i] += 3` and then `diff[j+1] -= 3`:

![](https://labuladong.online/algo/images/difference/3.jpeg)

**The principle is simple. Recall how the `nums` array is derived from the `diff` array: `diff[i] += 3` means adding 3 to all elements in `nums[i..]`, and then `diff[j+1] -= 3` means subtracting 3 from all elements in `nums[j+1..]`. Taken together, isn't that adding 3 to all elements in `nums[i..j]`**?

Spending just O(1) time to modify the `diff` array is equivalent to modifying a whole interval of `nums`. After modifying `diff` multiple times, we can derive the modified result of `nums` from the `diff` array.

Now let's abstract the difference array into a class with an `increment` method and a `result` method:

```java
// difference array utility class
class Difference {
    // difference array
    private int[] diff;
    
    // takes an initial array; the range operations are performed on this array
    public Difference(int[] nums) {
        assert nums.length > 0;
        diff = new int[nums.length];
        // build the difference array from the initial array
        diff[0] = nums[0];
        for (int i = 1; i < nums.length; i++) {
            diff[i] = nums[i] - nums[i - 1];
        }
    }

    // add val (can be negative) to the closed interval [i, j]
    public void increment(int i, int j, int val) {
        diff[i] += val;
        if (j + 1 < diff.length) {
            diff[j + 1] -= val;
        }
    }

    // return the result array
    public int[] result() {
        int[] res = new int[diff.length];
        // build the result array from the difference array
        res[0] = diff[0];
        for (int i = 1; i < diff.length; i++) {
            res[i] = res[i - 1] + diff[i];
        }
        return res;
    }
}
```

Note the if statement in the `increment` method:

```java
void increment(int i, int j, int val) {
    diff[i] += val;
    if (j + 1 < diff.length) {
        diff[j + 1] -= val;
    }
}
```

When `j+1 >= diff.length`, it means that the whole array from `nums[i]` onward is modified, so there is no need to subtract `val` from the `diff` array.

<visual slug="diff-array-example" >

You can open the visualization panel below and click the line <code type="click">diff[i] = nums[i] - nums[i - 1]</code> several times to see how the `diff` array is built, then click the line <code type="click">df.increment</code> several times to see the operations on the `diff` array:

</visual>

## Algorithm Practice

First, LeetCode problem 370 "Range Addition" directly tests the difference array technique:

<Problem slug="range-addition" />

We can simply reuse the `Difference` class we just implemented to solve this problem:

```java
class Solution {
    public int[] getModifiedArray(int length, int[][] updates) {
        // nums is initialized to all 0
        int[] nums = new int[length];
        // build the difference array solution
        Difference df = new Difference(nums);
        
        for (int[] update : updates) {
            int i = update[0];
            int j = update[1];
            int val = update[2];
            df.increment(i, j, val);
        }
        
        return df.result();
    }
}
```

Of course, real algorithm problems may require us to make connections and abstract the problem. They won't show you so directly that the difference array technique is needed. Let's look at LeetCode problem 1109 "Corporate Flight Bookings":

<Problem slug="corporate-flight-bookings" />

The function signature is as follows:

```java
int[] corpFlightBookings(int[][] bookings, int n)
```

This problem just beats around the bush. It is really a difference array problem. Let me translate it for you:

You are given an array `nums` of length `n`, whose elements are all 0. You are also given `bookings`, which contains a number of triples `(i, j, k)`. Each triple asks you to add `k` to all elements in the closed interval `[i-1,j-1]` of the `nums` array. What is the final `nums` array?

> [!NOTE]
> Because the `n` in the problem is counted from 1 while array indices start from 0, for an input triple `(i, j, k)`, the corresponding array interval should be `[i-1,j-1]`.

Looked at this way, isn't it a standard difference array problem? We can directly reuse the class we just wrote:

```java
class Solution {
    public int[] corpFlightBookings(int[][] bookings, int n) {
        // nums is initialized to all 0
        int[] nums = new int[n];
        // build the difference array solution
        Difference df = new Difference(nums);

        for (int[] booking : bookings) {
            // note: subtract one to convert to an array index
            int i = booking[0] - 1;
            int j = booking[1] - 1;
            int val = booking[2];
            // add val to the range nums[i..j]
            df.increment(i, j, val);
        }
        // return the final result array
        return df.result();
    }
}
```

And the problem is solved.

Another very similar problem is LeetCode problem 1094 "Car Pooling". Let me briefly describe it:

You are a bus driver. The maximum passenger capacity of the bus is `capacity`, and it passes a number of stations along the way. You are given a table of passenger trips `int[][] trips`, where `trips[i] = [num, start, end]` means that `num` passengers want to get on at station `start` and get off at station `end`. Determine whether you can transport all the passengers in one run (without exceeding the maximum capacity `capacity`).

The function signature is as follows:

```java
boolean carPooling(int[][] trips, int capacity);
```

For example, given the input:

```
trips = [[2,1,5],[3,3,7]], capacity = 4
```

This cannot be done in one run, because at most 2 people can get on for `trips[1]`, otherwise the bus would be overloaded.

I believe you can already connect this to the difference array technique: **`trips[i]` represents a set of interval operations, and passengers getting on and off corresponds to adding and subtracting on array intervals. As long as all elements in the result array are less than `capacity`, all passengers can be transported without overloading**.

But the question is, how long should the difference array be (the number of stations)? The problem doesn't give it directly, but it gives the range of the data:

```java
0 <= trips[i][1] < trips[i][2] <= 1000
```

Station numbers start from 0 and go up to 1000 at most, so there are at most 1001 stations. We can simply set the length of the difference array to 1001, so that the indices exactly cover all station numbers:

```java
class Solution {
    public boolean carPooling(int[][] trips, int capacity) {
        // there are at most 1001 stations
        int[] nums = new int[1001];

        // build the difference array solution
        Difference df = new Difference(nums);

        for (int[] trip : trips) {
            // number of passengers
            int val = trip[0];

            // passengers board at station trip[1]
            int i = trip[1];

            // passengers have already gotten off at station trip[2],
            // that is, passengers are on the vehicle during the interval [trip[1], trip[2] - 1]
            int j = trip[2] - 1;

            // perform the range operation
            df.increment(i, j, val);
        }

        int[] res = df.result();

        // the vehicle should never be overloaded at any time
        for (int i = 0; i < res.length; i++) {
            if (capacity < res[i]) {
                return false;
            }
        }
        return true;
    }
}
```

At this point, this problem is solved too.

The difference array and the prefix sum array are both common and clever algorithm techniques, each suited to different scenarios. They are easy once you know them and hard if you don't. So, have you learned how to use the difference array?







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Fancy Traversal Techniques for 2D Arrays](https://labuladong.online/algo/practice-in-action/2d-array-traversal-summary/)
 - [The Framework Thinking for Learning Data Structures and Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/)
 - [Sweep Line Technique: Arranging Meeting Rooms](https://labuladong.online/algo/frequency-interview/scan-line-technique/)
 - [Key Points and Pitfalls of Practicing Algorithms](https://labuladong.online/algo/intro/how-to-learn-algorithms/)

</details><hr>





**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)