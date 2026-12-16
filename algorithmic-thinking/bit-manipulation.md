# Common Bit Manipulations



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [136. Single Number](https://leetcode.com/problems/single-number/) | [136. Single Number](https://leetcode.cn/problems/single-number/) | 🟢 |
| [191. Number of 1 Bits](https://leetcode.com/problems/number-of-1-bits/) | [191. Number of 1 Bits](https://leetcode.cn/problems/number-of-1-bits/) | 🟢 |
| [231. Power of Two](https://leetcode.com/problems/power-of-two/) | [231. Power of Two](https://leetcode.cn/problems/power-of-two/) | 🟢 |
| [268. Missing Number](https://leetcode.com/problems/missing-number/) | [268. Missing Number](https://leetcode.cn/problems/missing-number/) | 🟢 |

**-----------**



There are many tricks in bit manipulation. A website called Bit Twiddling Hacks collects almost all the black-magic tricks of bit manipulation. The URL is:

http://graphics.stanford.edu/~seander/bithacks.html

But most of these tricks are too obscure. I think they can be used as a dictionary for lookup, and there is no need to study every one of them. Still, I believe the interesting and useful bit manipulation techniques are something each of us needs to master.

So this article goes from easy to hard. It first shows a few interesting (but useless) bit manipulation tricks, then collects some bit manipulation techniques commonly used in algorithm problems and engineering.

## 1. Some Interesting Bit Manipulations





```java
// 1. Use the OR operation `|` and a space to convert English letters to lowercase
('a' | ' ') = 'a'
('A' | ' ') = 'a'

// 2. Use the AND operation `&` and an underscore to convert English letters to uppercase
('b' & '_') = 'B'
('B' & '_') = 'B'

// 3. Use the XOR operation `^` and a space to swap the case of English letters
('d' ^ ' ') = 'D'
('D' ^ ' ') = 'd'

// the reason the operations above produce these peculiar effects lies in ASCII encoding
// ASCII characters are really just numbers, and the numbers for the space and underscore happen to change letter case through bit operations
// interested readers can look up the ASCII table and calculate it themselves, I won't go into detail here


// 4. Swap two numbers without a temporary variable
int a = 1, b = 2;
a ^= b;
b ^= a;
a ^= b;
// now a = 2, b = 1


// 5. Add one
int n = 1;
n = -~n;
// now n = 2


// 6. Subtract one
int n = 2;
n = ~-n;
// now n = 1


// 7. Check whether two numbers have opposite signs
int x = -1, y = 2;
boolean f = ((x ^ y) < 0); // true

int x = 3, y = 2;
boolean f = ((x ^ y) < 0); // false
```



While the first 6 tricks aren't of much use, this 7th one is fairly practical. It uses the sign bit of **two's complement encoding**. The highest bit of an integer encoding is the sign bit, which is 1 for negative numbers and 0 for non-negative numbers. Combined with the properties of XOR, this lets us check whether two numbers have opposite signs.

Of course, without bit operations, checking for opposite signs requires if else branches, which is rather troublesome. You may think of using the product to check whether two numbers have opposite signs, but this can easily cause integer overflow and lead to errors.







## Using `index & (arr.length - 1)`

In [Monotonic Stack Problem-Solving Patterns](https://labuladong.online/algo/data-structure/monotonic-stack/) I introduced circular arrays, which use the modulo (remainder) to make an array look as if its head and tail are connected into a ring that never ends:

```java
int[] arr = {1,2,3,4};
int index = 0;
while (true) {
    // go around in circles in the circular array
    print(arr[index % arr.length]);
    index++;
}
// output: 1,2,3,4,1,2,3,4,1,2,3,4...
```

But the modulo operation `%` is actually a rather expensive operation for computers, so we can use the `&` operation to find the remainder:

```java
int[] arr = {1,2,3,4};
int index = 0;
while (true) {
    // go around in circles in the circular array
    print(arr[index & (arr.length - 1)]);
    index++;
}
// output: 1,2,3,4,1,2,3,4,1,2,3,4...
```

> [!IMPORTANT]
> Note that this trick only works when the array length is a power of 2, such as 2, 4, 8, 16, 32, and so on. As for how to expand the array length to a power of 2, there is also a clever bit manipulation algorithm for that. See https://graphics.stanford.edu/~seander/bithacks.html#RoundUpPowerOf2

Simply put, the bit operation `& (arr.length - 1)` can replace the modulo operation `% arr.length`, with somewhat better performance.

Here comes the question. Now you keep doing `index++` and achieve circular traversal. But if you keep doing `index--`, can you still get the effect of a circular array?

The answer is that if you use `%` for the modulo, then once `index` is less than 0, the result of the modulo will also be negative, and you need to handle it specially. But with the `&` AND operation, `index` will not become negative, and it still works normally:

```java
int[] arr = {1,2,3,4};
int index = 0;
while (true) {
    // go around in circles in the circular array
    print(arr[index & (arr.length - 1)]);
    index--;
}
// output: 1,4,3,2,1,4,3,2,1,4,3,2,1...
```

We generally don't use this trick in our own code, but you may see it often when studying other codebases. Just keep it in mind, so you won't be baffled when the time comes.

## Using `n & (n-1)`

**The operation `n & (n-1)` is fairly common in algorithms. Its effect is to eliminate the last 1 in the binary representation of the number `n`**.

A picture makes it easy to understand:

![](https://labuladong.online/algo/images/bit-op/1.png)

The core logic is that `n - 1` always eliminates the last 1 and turns all the 0s after it into 1. Then doing an `&` operation with `n` turns only the last 1 into 0.

### Calculating the Hamming Weight

This is LeetCode problem 191 "Number of 1 Bits":





<Problem slug="number-of-1-bits" />



It asks you to return how many 1s are in the binary representation of `n`. Because `n & (n - 1)` can eliminate the last 1, we can use a loop to keep eliminating 1s while counting, until `n` becomes 0.

```java
int hammingWeight(int n) {
    int res = 0;
    while (n != 0) {
        n = n & (n - 1);
        res++;
    }
    return res;
}
```

### Checking for a Power of 2

LeetCode problem 231 "Power of Two" is exactly this problem.

If a number is a power of 2, its binary representation must contain only one 1:

```java
2^0 = 1 = 0b0001
2^1 = 2 = 0b0010
2^2 = 4 = 0b0100
```



With the `n & (n-1)` trick it is very simple (note the operator precedence, the parentheses can't be omitted):

```java
boolean isPowerOfTwo(int n) {
    if (n <= 0) return false;
    return (n & (n - 1)) == 0;
}
```

## Using `a ^ a = 0`

We need to keep the properties of XOR firmly in mind:

A number XORed with itself gives 0, that is, `a ^ a = 0`; a number XORed with 0 gives itself, that is, `a ^ 0 = a`.

### Finding the Element That Appears Only Once

This is LeetCode problem 136 "Single Number":

<Problem slug="single-number" />

For this problem, we just need to XOR all the numbers. The numbers in pairs become 0, and the single number XORed with 0 is still itself, so the final XOR result is the element that appears only once:

```java
int singleNumber(int[] nums) {
    int res = 0;
    for (int n : nums) {
        res ^= n;
    }
    return res;
}
```

### Finding the Missing Element

This is LeetCode problem 268 "Missing Number":

<Problem slug="missing-number" />

Given an array of length `n`, its indices should be in `[0,n)`. But now you have to put in `n + 1` elements `[0,n]`, so one element surely won't fit. Please find this missing element.

This problem isn't hard. It should be easy to think of sorting the array and traversing it once. Wouldn't that make it easy to find the missing element?

Or, using the properties of data structures, use a HashSet to store all the numbers that appear in the array, then traverse the numbers in `[0,n]` and look them up in the HashSet. This also easily finds the missing element.

The time complexity of the sorting solution is O(NlogN). The time complexity of the HashSet solution is O(N), but it also needs O(N) space to store the HashSet.

There is actually another especially simple solution to this problem: the sum formula for an arithmetic sequence.

The problem can be understood like this: there is an arithmetic sequence `0, 1, 2,..., n` with one number missing, and you need to find it. Isn't that number just `sum(0,1,..n) - sum(nums)`?

```java
int missingNumber(int[] nums) {
    int n = nums.length;
    // although the data range given by the problem is small, use the long type to be rigorous and prevent integer overflow
    // sum formula: (first term + last term) * number of terms / 2
    long expect = (0 + n) * (n + 1) / 2;
    long sum = 0;
    for (int x : nums) {
        sum += x;
    }
    return (int)(expect - sum);
}
```

However, the topic of this article is bit manipulation, so let's talk about how to solve this problem with bit manipulation techniques.

Let's review the properties of XOR again: a number XORed with itself gives 0, and a number XORed with 0 is still itself.

Moreover, XOR satisfies the commutative and associative laws, which means:

```java
2 ^ 3 ^ 2 = 3 ^ (2 ^ 2) = 3 ^ 0 = 3
```

This problem can use these properties to cleverly calculate the missing element. For example, with `nums = [0,3,1,4]`:

![](https://labuladong.online/algo/images/missing-elem/1.jpg)

To make it easier to understand, suppose we first add one more index, then match each element with the index equal to it:

![](https://labuladong.online/algo/images/missing-elem/2.jpg)

After doing this, you can see that apart from the missing element, all the indices and elements form pairs. Now if we find the single index 2, we also find the missing element.

How do we find this single number? **Just XOR all the elements and indices together. The numbers in pairs all cancel out to 0, and only the single element remains**, which achieves our goal:

```java
class Solution {
    public int missingNumber(int[] nums) {
        int n = nums.length;
        int res = 0;
        // first XOR with the newly added index
        res ^= n;
        // XOR with the other elements and indices
        for (int i = 0; i < n; i++)
            res ^= i ^ nums[i];
        return res;
    }
}
```

![](https://labuladong.online/algo/images/missing-elem/3.jpg)



Because XOR satisfies the commutative and associative laws, the numbers in pairs can always be canceled out, leaving the missing element.

That pretty much covers the common bit operations. These tricks are easy if you know them and hard if you don't. There is no need to memorize them by rote; having an impression of them is completely enough.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [[Practice] More Hash Table Exercises](https://labuladong.online/algo/problem-set/hash-table/)
 - [[Practice] Solve Problems with "Traversal" Thinking I](https://labuladong.online/algo/problem-set/binary-tree-traverse-i/)
 - [Solve All Ugly Number Problems in One Article](https://labuladong.online/algo/frequency-interview/ugly-number-summary/)
 - [How to Find the Missing and Duplicate Elements at the Same Time](https://labuladong.online/algo/frequency-interview/mismatch-set/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [1457. Pseudo-Palindromic Paths in a Binary Tree](https://leetcode.com/problems/pseudo-palindromic-paths-in-a-binary-tree/?show=1) | [1457. Pseudo-Palindromic Paths in a Binary Tree](https://leetcode.cn/problems/pseudo-palindromic-paths-in-a-binary-tree/?show=1) | 🟠 |
| [389. Find the Difference](https://leetcode.com/problems/find-the-difference/?show=1) | [389. Find the Difference](https://leetcode.cn/problems/find-the-difference/?show=1) | 🟢 |
| - | [Sword Offer 15. Number of 1s in Binary](https://leetcode.cn/problems/er-jin-zhi-zhong-1de-ge-shu-lcof/?show=1) | 🟢 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)