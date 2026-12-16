# Algorithm Problems You Can Solve with One Line of Code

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
| [292. Nim Game](https://leetcode.com/problems/nim-game/) | [292. Nim Game](https://leetcode.cn/problems/nim-game/) | 🟢
| [319. Bulb Switcher](https://leetcode.com/problems/bulb-switcher/) | [319. Bulb Switcher](https://leetcode.cn/problems/bulb-switcher/) | 🟠
| [877. Stone Game](https://leetcode.com/problems/stone-game/) | [877. Stone Game](https://leetcode.cn/problems/stone-game/) | 🟠

**-----------**

Below are three interesting "brain teaser" problems that I collected while solving problems. They can be solved with algorithmic programming, but with a little thought you can find the pattern and come up with the answer directly.

### 1. Nim Game

LeetCode problem 292 "Nim Game" gives the following game rules:

You and your friend have a pile of stones in front of you. You take turns removing stones, at least one and at most three at a time. Whoever takes the last stone wins.

Assume you are both very smart and you go first. Please write an algorithm that takes a positive integer `n` as input and returns whether you can win (true or false).

For example, if there are 4 stones, the algorithm should return false. Because no matter whether you take 1, 2 or 3 stones, your opponent can take all the rest at once, including the last stone, so you are sure to lose.

First, this problem can certainly be solved with dynamic programming, because the original problem obviously has subproblems, and the subproblems overlap. But because you are both very smart and it involves a game between you and your opponent, dynamic programming would be rather complex.

**The way we solve this kind of problem is generally to think backward**:

If I can win, then when it's finally my turn to take stones, there must be 1~3 stones left, so that I can take them all in one go.

How do we create such a situation? Obviously, if there are only 4 stones left when the opponent takes, then no matter how he takes, there will always be 1~3 stones left, and I can win.

How do we force the opponent to face 4 stones? We need to find a way to have 5~7 stones left when it's my turn to choose, so that I can be sure to make the opponent face 4 stones.

How do we create a situation with 5~7 stones? Let the opponent face 8 stones. No matter how he takes, he will leave me 5~7 stones, and I can win.

Continuing this loop, we find that as soon as you step on a multiple of 4, you fall into the trap, can never escape the multiples of 4, and are sure to lose. So the solution to this problem is very simple:

<!-- muliti_language -->
```java
boolean canWinNim(int n) {
    // if you land on a multiple of 4 right at the start, just admit defeat
    // otherwise, you can keep the opponent on multiples of 4 and are sure to win
    return n % 4 != 0;
}
```

### 2. Stone Game

The rules of LeetCode problem 877 "Stone Game" are as follows:

You and your friend have a row of stone piles in front of you, represented by an array `piles`, where `piles[i]` is the number of stones in the `i`-th pile. You take turns taking stones, one pile at a time, but you can only take the leftmost or the rightmost pile. After all the stones are taken, whoever has more stones wins.

**Assume you are both very smart** and you go first. Please write an algorithm that takes an array `piles` as input and returns whether you can win (true or false).

Note that the number of piles is even, so the two of you always take the same number of piles. The total number of stones is odd, so you can't end up with the same number of stones, and there must be a winner and a loser.

For example, `piles=[2, 1, 9, 5]`. You go first and can take 2 or 5. You choose 2.

`piles=[1, 9, 5]`, it's the opponent's turn. He can take 1 or 5, and he chooses 5.

`piles=[1, 9]`, it's your turn, and you take 9.

Finally, your opponent can only take 1.

In this way, you have `2 + 9 = 11` stones in total and your opponent has `5 + 1 = 6` stones. You can win, so the algorithm should return true.

As you can see, it's not simply a matter of picking the larger number. Why choose 2 instead of 5 the first time? Because behind 5 is 9. If you are greedy for the immediate gain, you expose the pile of 9 to your opponent, and then you will lose.

This is also why it's emphasized that both sides are very smart. The algorithm also asks whether you can win under the optimal decision process.

This problem again involves a game between two people. You could also use dynamic programming to try everything by brute force, which is rather troublesome. But if we think deeply about the rules, we will be astonished: as long as you are smart enough, you are bound to win, because you go first.

<!-- muliti_language -->
```java
boolean stoneGame(int[] piles) {
    return true;
}
```

Why is that? Because two conditions in the problem are very important: there is an even number of piles, and the total number of stones is odd. These two conditions seem to make the game fairer, but they actually turn it into a game for fleecing suckers. Let's explain with `piles=[2, 1, 9, 5]`, and suppose the indexes of these four piles from left to right are 1, 2, 3, 4.

If we divide these four piles into two groups by the parity of their indexes, that is, piles 1 and 3 and piles 2 and 4, then the numbers of stones in the two groups must be different, meaning one group has more and the other has fewer. Because the total number of stones is odd and cannot be split evenly.

And as the first person to take stones, you can control whether you get all the even piles or all the odd piles.

At the beginning you can choose pile 1 or pile 4. If you want the even piles, take pile 4, which leaves the opponent only piles 1 and 3 to choose from. No matter how he takes, pile 2 will be exposed and you can take it. Similarly, if you want the odd piles, take pile 1, which leaves the opponent only piles 2 and 4. No matter how he takes, pile 3 will be exposed to you.

In other words, you can observe at the very first step whether the odd piles or the even piles have more stones in total, then proceed step by step, and everything is under your control. Now that you know this loophole, you can go tease your classmates who don't know about it.

### 3. Bulb Switcher

The rules of LeetCode problem 319 "Bulb Switcher" are as follows:

There are `n` bulbs, all off at the beginning. Now `n` rounds of operations are performed:

In round 1, the switch of every bulb is pressed once (all turned on).

In round 2, the switch of every second bulb is pressed once (that is, the switches of bulbs 2, 4, 6... are pressed, and they are turned off).

In round 3, the switch of every third bulb is pressed once (that is, the switches of bulbs 3, 6, 9... are pressed. Some are turned off, such as 3, and some are turned on, such as 6)...

And so on, until round `n`, in which only the switch of the `n`-th bulb is pressed.

Now you are given a positive integer `n` representing the number of bulbs. After `n` rounds of operations, how many of these bulbs are on?

Of course, we can use a boolean array to represent the on/off state of these bulbs, then simulate the operations, and finally count to get the result. But that lacks inspiration. The best solution is this:

<!-- muliti_language -->
```java
int bulbSwitch(int n) {
    return (int)Math.sqrt(n);
}
```

What? What does this problem have to do with square roots? Actually this solution is quite ingenious, and if nobody tells you, it's really not easy to figure out.

First, since the bulbs are all off at the beginning, if a bulb is on in the end, its switch must have been pressed an odd number of times.

Let's suppose there are only 6 bulbs, and we only look at bulb 6. There will be 6 rounds of operations, right? How many times will the switch of bulb 6 be pressed? It's not hard to see: it will be pressed in round 1, round 2, round 3 and round 6.

Why is it pressed in rounds 1, 2, 3 and 6? Because `6=1*6=2*3`. In general, factors come in pairs, which means the number of times a switch is pressed is usually even. But there are special cases. For example, if there are 16 bulbs in total, how many times will bulb 16 be pressed? 

`16 = 1*16 = 2*8 = 4*4`

Here the factor 4 is repeated, so bulb 16 will be pressed 5 times, an odd number. Now you should understand why this problem is related to square roots, right?

But aren't we supposed to compute how many bulbs are on in the end? What does it mean to directly take the square root? A little thought makes it clear.

Suppose there are 16 bulbs in total. We take the square root of 16, which equals 4. This means that 4 bulbs will be on in the end. They are bulb `1*1=1`, bulb `2*2=4`, bulb `3*3=9` and bulb `4*4=16`.

Even if the square root of some `n` is a decimal, casting it to int gives a maximum integer upper bound. For all integers no larger than this bound, their squares are the indexes of the bulbs that are on in the end. So directly converting the square root to an integer gives the answer to this problem.



<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Solve All Ugly Number Problems in One Article](https://labuladong.online/algo/frequency-interview/ugly-number-summary/)
 - [My Takeaways from Problem Solving: The Essence of Algorithms](https://labuladong.online/algo/essential-technique/algorithm-summary/)
 - [Classic Dynamic Programming: Game Theory Problems](https://labuladong.online/algo/dynamic-programming/game-theory/)

</details><hr>





**＿＿＿＿＿＿＿＿＿＿＿＿＿**

***labuladong's Algorithm Notes* has been published. Follow the WeChat account for details, and reply "toolkit" (全家桶) there to download the companion PDF and the problem-solving toolkit**:

![](https://labuladong.online/algo/images/souyisou2.png)

====== Code in other languages ======

[292. Nim Game](https://leetcode-cn.com/problems/nim-game)

[877. Stone Game](https://leetcode-cn.com/problems/stone-game)

[319. Bulb Switcher](https://leetcode-cn.com/problems/bulb-switcher)



### python

[JodyZ0203](https://github.com/JodyZ0203) provided the Python3 solution code for 292. Nim Game:

```Python
class Solution:
    def canWinNim(self, n: int) -> bool:
        # if the remainder is 0, it is a multiple of 4, so you are sure to lose
        # otherwise the remainder is not 0, so it is not a multiple of 4 and you are sure to win
        return n % 4 != 0  
```

[JodyZ0203](https://github.com/JodyZ0203) provided the Python3 solution code for 877. Stone Game:

```Python
class Solution:
    def stoneGame(self, piles: List[int]) -> bool:
        # given that both sides are very smart, the first player is bound to win
        # the first player can observe in advance whether the even piles or the odd piles have more stones in total
        return True
```


[JodyZ0203](https://github.com/JodyZ0203) provided the Python3 solution code for 319. Bulb Switcher:

```Python
class Solution:
    def bulbSwitch(self, n: int) -> int:
        # just take the square root of the number of bulbs and round down
        return floor(sqrt (n))       
```



### c++

[JodyZ0203](https://github.com/JodyZ0203) provided the C++ solution code for 877. Stone Game:

```cpp
class Solution {
public:
    bool stoneGame(vector<int>& piles) {
       // given that both sides are very smart, the first player is bound to win
       return true;
    }
};
```




[JodyZ0203](https://github.com/JodyZ0203) provided the C++ solution code for 319. Bulb Switcher:

```cpp
class Solution {
public:
    int bulbSwitch(int n) {
        // just take the square root of the number of bulbs and round down
        return floor(sqrt (n));
    }
};
```



### javascript

[292. Nim Game](https://leetcode-cn.com/problems/nim-game)

```js
/**
 * @param {number} n
 * @return {boolean}
 */
var canWinNim = function(n) {
    // if you land on a multiple of 4 right at the start, just admit defeat
    // otherwise, you can keep the opponent on multiples of 4 and are sure to win
    return n % 4 !== 0;
};
```

[877. Stone Game](https://leetcode-cn.com/problems/stone-game)

```js
var stoneGame = function(piles) {
    return true;
};
```

[319. Bulb Switcher](https://leetcode-cn.com/problems/bulb-switcher)

```js
/**
 * @param {number} n
 * @return {number}
 */
var bulbSwitch = function(n) {
    return Math.floor(Math.sqrt(n));
};
```

