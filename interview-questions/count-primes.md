# How to Find Prime Numbers Efficiently



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [204. Count Primes](https://leetcode.com/problems/count-primes/) | [204. Count Primes](https://leetcode.cn/problems/count-primes/) | 🟠 |

**-----------**



The definition of a prime number looks simple: if a number can only be divided evenly by 1 and itself, then it is a prime number.

Although the definition of prime numbers isn't complicated, I'm afraid not many people can really write efficient prime-related algorithms.

For example, LeetCode 204 "Count Primes" asks you to write a function like this:

```java
// returns the number of primes in the interval [2, n) 
int countPrimes(int n)

// for example, countPrimes(10) returns 4
// because 2,3,5,7 are primes
```

How would you write this function? I think most people would write it like this:

```java
int countPrimes(int n) {
    int count = 0;
    for (int i = 2; i < n; i++)
        if (isPrime(i)) count++;
    return count;
}

// determine whether the integer n is prime
boolean isPrime(int n) {
    for (int i = 2; i < n; i++)
        if (n % i == 0)
            // there is another divisor
            return false;
    return true;
}
```

Written this way, the time complexity is O(n^2), which is a big problem. **First, the idea of using a helper function `isPrime` isn't efficient enough; and even if you do want to use `isPrime`, writing the algorithm like this involves redundant computation**.

Let's first talk about **how to write the algorithm if you want to determine whether a number is prime**. Just slightly modify the for loop condition in the `isPrime` code above:

```java
boolean isPrime(int n) {
    for (int i = 2; i * i <= n; i++)
        ...
}
```

In other words, `i` doesn't need to go all the way to `n`, only to `sqrt(n)`. Why? Let's take an example and suppose `n = 12`.





```java
12 = 2 × 6
12 = 3 × 4
12 = sqrt(12) × sqrt(12)
12 = 4 × 3
12 = 6 × 2
```



As you can see, the last two products are just the first two reversed, and the tipping point of the reversal is at `sqrt(n)`.

In other words, if no divisor is found in the interval `[2,sqrt(n)]`, we can directly conclude that `n` is prime, because no divisor will be found in the interval `[sqrt(n),n]` either.

Now the time complexity of the `isPrime` function drops to $O(sqrt(N))$, **but we don't actually need this function to implement `countPrimes`**. The above is just to help readers understand the meaning of `sqrt(n)`, because we'll use it again in a moment.

## Implementing `countPrimes` Efficiently

The method introduced next is called the "prime sieve". It was invented by a great ancient Greek named Eratosthenes. We've seen his name in our middle school textbooks, because he was the first person to correctly calculate the circumference of the Earth from the shadows of objects, and he is honored as the "father of geography".

Back to the topic. The core idea of the prime sieve is the reverse of the conventional idea above:

Start from 2. We know 2 is a prime, so 2 × 2 = 4, 3 × 2 = 6, 4 × 2 = 8... can't be primes.

Then we find that 3 is also a prime, so 3 × 2 = 6, 3 × 3 = 9, 3 × 4 = 12... can't be primes either.

This GIF from Wikipedia is very vivid:

![](https://labuladong.online/algo/images/prime/1.gif)

At this point, are you starting to understand the logic of this elimination method? Let's look at the first version of our code:

```java
class Solution {
    public int countPrimes(int n) {
        boolean[] isPrime = new boolean[n];
        // initialize the whole array to true
        Arrays.fill(isPrime, true);

        for (int i = 2; i < n; i++) {
            if (isPrime[i]) {
                // multiples of i can't be primes
                for (int j = 2 * i; j < n; j += i) {
                    isPrime[j] = false;
                }
            }
        }
        
        int count = 0;
        for (int i = 2; i < n; i++) {
            if (isPrime[i]) count++;
        }
        
        return count;
    }
}
```

If you can understand the code above, you've already grasped the overall idea, but there are still two subtle places that can be optimized.

First, recall the `isPrime` function introduced at the beginning of this article. Due to the symmetry of divisors, its for loop only needs to traverse `[2,sqrt(n)]`. It's similar here: our outer for loop also only needs to go up to `sqrt(n)`:

```java
for (int i = 2; i * i < n; i++) 
    if (isPrime[i]) 
        ...
```

Besides that, it's easy to miss that the inner for loop can be optimized too. What we did before was:

```java
for (int j = 2 * i; j < n; j += i) 
    isPrime[j] = false;
```

This marks all integer multiples of `i` as `false`, but there is still redundant computation.

For example, when `n = 25` and `i = 5`, the algorithm marks numbers such as 5 × 2 = 10 and 5 × 3 = 15, but these two numbers have already been marked by 2 × 5 and 3 × 5 when `i = 2` and `i = 3`.

We can optimize slightly by letting `j` start from `i * i` instead of `2 * i`:

```java
for (int j = i * i; j < n; j += i) 
    isPrime[j] = false;
```

Now the prime counting algorithm is implemented efficiently. This algorithm actually has a name: the Sieve of Eratosthenes. Here's the complete final code:

```java
class Solution {
    public int countPrimes(int n) {
        boolean[] isPrime = new boolean[n];
        Arrays.fill(isPrime, true);
        for (int i = 2; i * i < n; i++) {
            if (isPrime[i]) {
                for (int j = i * i; j < n; j += i) {
                    isPrime[j] = false;
                }
            }
        }
        
        int count = 0;
        for (int i = 2; i < n; i++) {
            if (isPrime[i]) count++;
        }
        
        return count;
    }
}
```


<hr/>
<a href="https://labuladong.online/algo-visualize/leetcode/count-primes/" target="_blank">
<details style="max-width:90%;max-height:400px">
<summary>
<strong>🌈 Code Visualization 🌈</strong>
</summary>
</details>
</a>
<hr/>



**The time complexity of this algorithm is rather hard to calculate**. Obviously, the time is related to the two nested for loops, and the number of operations should be:

  n/2 + n/3 + n/5 + n/7 + ...
= n × (1/2 + 1/3 + 1/5 + 1/7...)

In the parentheses are the reciprocals of the primes. The final result is $O(N * loglogN)$. Interested readers can look up the proof of this algorithm's time complexity.

That's everything about the prime number algorithm. So, doesn't a seemingly simple problem have quite a few details to polish?







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [[Practice] Classic Two Pointer Exercises on Linked Lists](https://labuladong.online/algo/problem-set/linkedlist-two-pointers/)
 - [Solve All Ugly Number Problems in One Article](https://labuladong.online/algo/frequency-interview/ugly-number-summary/)

</details><hr>




<hr>
<details class="hint-container details">
<summary><strong>Problems that reference this article</strong></summary>

<strong>Install [my Chrome extension](https://labuladong.online/algo/intro/chrome/) and open the problems below to view the solution ideas directly:</strong>

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [264. Ugly Number II](https://leetcode.com/problems/ugly-number-ii/?show=1) | [264. Ugly Number II](https://leetcode.cn/problems/ugly-number-ii/?show=1) | 🟠 |
| - | [Sword Offer 49. Ugly Number](https://leetcode.cn/problems/chou-shu-lcof/?show=1) | 🟠 |

</details>
<hr>



**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)