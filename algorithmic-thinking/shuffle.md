# Shuffle Algorithm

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
| [384. Shuffle an Array](https://leetcode.com/problems/shuffle-an-array/) | [384. Shuffle an Array](https://leetcode.cn/problems/shuffle-an-array/) | 🟠

**-----------**

I know you can all write all sorts of fancy sorting algorithms, but if you were asked to shuffle an array, could you do it with confidence? Even if you came up with an algorithm off the top of your head, how would you prove that it is correct? A shuffling algorithm is not like a sorting algorithm, whose result is unique and easy to check. There are many ways to be "random", so how can you prove that your algorithm is "truly random"?

So we face two questions:

1. What does "truly random" mean?

2. What kind of algorithm should we design to shuffle an array so that it is "truly random"?

This kind of algorithm is called a "random permutation algorithm" or "shuffle algorithm".

This article has two parts. The first part explains the most commonly used shuffle algorithm in detail. Its details are easy to get wrong, and it has several variants that differ slightly but are all correct, so this article introduces a simple general idea that ensures you write a correct shuffle algorithm. The second part explains how to use the "Monte Carlo method" to check whether our shuffled results are truly random. The idea of the Monte Carlo method is not hard, but its implementations each have their own characteristics.

### 1. The Shuffle Algorithm

This kind of algorithm gets its randomness by randomly picking elements to swap. Let's go straight to the code (pseudo-code). The algorithm has 4 forms, all of them correct:

<!-- muliti_language -->
```java
// get a random integer within the closed interval [min, max]
int randInt(int min, int max);

// first version
void shuffle(int[] arr) {
    int n = arr.length();
    /******** only these two lines differ ********/
    for (int i = 0 ; i < n; i++) {
        // randomly pick an element from i to the end
        int rand = randInt(i, n - 1);
        /*************************/
        swap(arr[i], arr[rand]);
    }
}

// second version
    for (int i = 0 ; i < n - 1; i++)
        int rand = randInt(i, n - 1);

// third version
    for (int i = n - 1 ; i >= 0; i--)
        int rand = randInt(0, i);

// fourth version
    for (int i = n - 1 ; i > 0; i--)
        int rand = randInt(0, i);

```

**The criterion for analyzing the correctness of a shuffle algorithm: there must be n! possible results, otherwise it is wrong**. This is easy to explain: an array of length n has n! permutations, which means there are n! shuffled results in total. The algorithm must reflect this fact to be correct.

Let's first use this criterion to analyze the correctness of the **first version**:

<!-- muliti_language -->
```java
// suppose an arr like this is passed in
int[] arr = {1,3,5,7,9};

void shuffle(int[] arr) {
    int n = arr.length(); // 5
    for (int i = 0 ; i < n; i++) {
        int rand = randInt(i, n - 1);
        swap(arr[i], arr[rand]);
    }
}
```

In the first iteration of the for loop, `i = 0` and the range of `rand` is `[0, 4]`, with 5 possible values.

![](https://labuladong.online/algo/images/shuffle/1.png)

In the second iteration of the for loop, `i = 1` and the range of `rand` is `[1, 4]`, with 4 possible values.

![](https://labuladong.online/algo/images/shuffle/2.png)

And so on, until the last iteration, where `i = 4` and the range of `rand` is `[4, 4]`, with only 1 possible value.

![](https://labuladong.online/algo/images/shuffle/3.png)

As you can see, the whole process produces `n! = 5! = 5*4*3*2*1` possible results, so this algorithm is correct.

Now the **second version**. The earlier iterations are all the same; there is just one iteration fewer. So in the last iteration, `i = 3` and the range of `rand` is `[3, 4]`, with 2 possible values.

```java
// second version
// arr = {1,3,5,7,9}, n = 5
    for (int i = 0 ; i < n - 1; i++)
        int rand = randInt(i, n - 1);
```

So the whole process still produces `5*4*3*2 = 5! = n!` possible results, since multiplying by 1 makes no difference. So this version is correct too.

If you understand everything above, you will see that the **third version** is just the first version iterating over the array from back to front, and the **fourth version** is the second version going from back to front. So they are all correct.

If you have thought about shuffle algorithms, you may have come up with the following one, but **this version is wrong**:

<!-- muliti_language -->
```java
void shuffle(int[] arr) {
    int n = arr.length();
    for (int i = 0 ; i < n; i++) {
        // each time, from the closed interval [0, n-1],
        // randomly pick an element to swap
        int rand = randInt(0, n - 1);
        swap(arr[i], arr[rand]);
    }
}
```

Now you should understand why this version is wrong. It has `n^n` possible results instead of `n!`, and `n^n` cannot be an integer multiple of `n!`.

For example, with `arr = {1,2,3}`, there should be `3!= 6` possible results, but this version has `3^3 = 27` possible results in total. Because 27 is not divisible by 6, some cases must be "favored", meaning that some cases are more likely to appear, so this shuffled result is not "truly random".

Above, we explained the criterion for a correct shuffle algorithm intuitively, without a mathematical proof, and I guess nobody can be bothered to prove it anyway. For probability problems, we can use the "Monte Carlo method" for a simple verification.

### 2. Verifying Correctness with the Monte Carlo Method

The **measure of correctness for a shuffle algorithm, or random permutation algorithm, is that every possible result must appear with equal probability, i.e. it must be random enough**.

If we don't rigorously prove with mathematics that the probabilities are equal, we can use the Monte Carlo method to estimate approximately whether they are equal and whether the results are random enough.

I remember a math problem from high school: random points are thrown into a square that has a circle fitted snugly inside it. Given the total number of points and the number of points that fall inside the circle, compute pi.

![](https://labuladong.online/algo/images/shuffle/4.png)

This actually uses the Monte Carlo method: when there are enough points, the number of points approximately represents the area of the shape. With the area formulas, pi can easily be derived from the ratio of the areas of the square and the circle. Of course, the more points you throw, the more accurate the computed pi is, which fully demonstrates the truth that brute force works miracles.

Similarly, we can shuffle the same array one million times, count how many times each result appears, and use the frequency as the probability. Then it is easy to see whether the shuffle algorithm is correct. The overall idea is simple, but the implementation takes some skill. Below is a brief analysis of several ways to implement it.

**The first idea**: list all the permutations of the array arr and make a histogram (assuming arr = {1,2,3}):

![](https://labuladong.online/algo/images/shuffle/5.jpg)

After each run of the shuffle algorithm, add one to the frequency of the resulting permutation, and repeat this 1 million times. If the total number of appearances of each result is about the same, then each result should appear with equal probability. Here is the pseudo-code for this idea:

<!-- muliti_language -->
```java
void shuffle(int[] arr);

// Monte Carlo
int N = 1000000;
HashMap count; // used as a histogram
for (i = 0; i < N; i++) {
    int[] arr = {1,2,3};
    shuffle(arr);
    // arr has been shuffled at this point
    count[arr] += 1;
}
for (int feq : count.values()) 
    print(feq / N + " "); // frequency
```

This verification scheme is feasible, but some readers may ask: arr has n! permutations (n is the length of arr), so if n is fairly large, won't the space complexity explode?

Yes, but as a verification method, we don't need n to be very large. Trying an arr of length 5 or 6 is generally enough, since we only want to compare the probabilities to verify correctness.

**The second idea**: think of it this way. The array arr is all 0s except for a single 1. We shuffle arr 1 million times and record how many times 1 appears at each index. If the counts for each index are about the same, that also shows that each shuffled result has equal probability.

```java
void shuffle(int[] arr);

// Monte Carlo method
int N = 1000000;    
int[] arr = {1,0,0,0,0};
int[] count = new int[arr.length];
for (int i = 0; i < N; i++) {
    shuffle(arr); // shuffle arr
    for (int j = 0; j < arr.length; j++) 
        if (arr[j] == 1) {
            count[j]++;
            break;
        }
}
for (int feq : count) 
    print(feq / N + " "); // frequency
```

![](https://labuladong.online/algo/images/shuffle/6.png)

This idea is also feasible and avoids the factorial space complexity, but it adds a nested for loop, so the time complexity is a bit higher. However, since our test data won't be very large, these issues can be ignored.

Also, careful readers may notice that the two ideas above declare arr in different places, one inside the for loop and one outside it. The effect is actually the same, because our algorithm always shuffles arr, so the order of arr doesn't matter as long as the elements stay the same.

### 3. Summary

The first part of this article introduced the shuffle algorithm (random permutation algorithm), used a simple analysis technique to prove its four correct forms, and analyzed a common incorrect version. I believe you can now write a correct shuffle algorithm.

The second part covered the measure of correctness for a shuffle algorithm: every random result must appear with equal probability. If we don't use a rigorous mathematical proof, we can let the Monte Carlo method work miracles by brute force and roughly verify the algorithm's correctness. There are different ways to apply the Monte Carlo method, but we don't need to be too strict, because we are only looking for a simple verification.





**＿＿＿＿＿＿＿＿＿＿＿＿＿**

***labuladong's Algorithm Notes* has been published. Follow the WeChat account for details, and reply "toolkit" (全家桶) there to download the companion PDF and the problem-solving toolkit**:

![](https://labuladong.online/algo/images/souyisou2.png)

====== Code in other languages ======

[384. Shuffle an Array](https://leetcode-cn.com/problems/shuffle-an-array)

### javascript

```js
// get a random integer within the closed interval [min, max]
const randInt = function (minNum, maxNum) {
    return parseInt(Math.random() * (maxNum - minNum + 1) + minNum, 10);
};


// first version
let shuffle = function (arr) {
    const swap = (i, j) => {
        let t = arr[i];
        arr[i] = arr[j];
        arr[j] = t;
    }

    let n = arr.length;

    /******** only these two lines differ ********/
    for (let i = 0; i < n; i++) {
        // randomly pick an element from i to the end
        let rand = randInt(i, n - 1);
        /*************************/
        // swap the elements at i and rand
        swap(i, rand);
    }
}

// second version
let shuffle = function (arr) {
    const swap = (i, j) => {
        let t = arr[i];
        arr[i] = arr[j];
        arr[j] = t;
    }

    let n = arr.length;


    /******** only these two lines differ ********/
    for (let i = 0; i < n - 1; i++) {
        let rand = randInt(i, n - 1);
        /*************************/
        // swap the elements at i and rand
        swap(i, rand);
    }
}

// third version
let shuffle = function (arr) {
    const swap = (i, j) => {
        let t = arr[i];
        arr[i] = arr[j];
        arr[j] = t;
    }

    let n = arr.length;


    /******** only these two lines differ ********/
    for (let i = n - 1; i >= 0; i--) {
        let rand = randInt(0, i);

        /*************************/
        // swap the elements at i and rand
        swap(i, rand);
    }
}

// fourth version
let shuffle = function (arr) {
    const swap = (i, j) => {
        let t = arr[i];
        arr[i] = arr[j];
        arr[j] = t;
    }

    let n = arr.length;


    /******** only these two lines differ ********/
    for (let i = n - 1; i > 0; i--) {
        let rand = randInt(0, i);
        /*************************/
        // swap the elements at i and rand
        swap(i, rand);
    }
}
```

