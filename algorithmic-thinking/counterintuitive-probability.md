# Some Counterintuitive Probability Problems



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



**-----------**



The previous article, [On Random Algorithms in Games](https://labuladong.online/algo/frequency-interview/random-algorithm/), covered the Monte Carlo method for verifying probability algorithms. Today let's talk about something lighter: a few interesting problems related to probability.

There are two simplest principles for calculating probability:

Principle 1: calculating probability always requires a frame of reference, called the "sample space", which is all the possible outcomes of a random event. The probability of event A = the number of sample points in A / the total number of samples in the sample space.

Principle 2: when calculating probability, you must understand that probability is a continuous whole. You cannot split up continuous probability. This is the so-called conditional probability.

We learned these two principles in high school, but we still make mistakes very easily, and the way we go wrong is always much the same:

First we ignore Principle 2 and get the sample space wrong, and then we use Principle 1 to calculate a wrong answer.

Below I introduce a few simple but confusing problems: the boy or girl problem, the birthday paradox, and the Monty Hall problem. The Monty Hall problem is probably the one you've heard of most, so I'll share some more interesting thoughts about it.







### 1. The Boy or Girl Problem

Suppose a family has two children, and you are told that one of them is a boy. What is the probability that the other one is also a boy?

Many people, myself included, answer without thinking: 1/2, because the other child is either a boy or a girl, with equal probability. But in fact, the answer is 1/3.

Why is the reasoning above wrong? Because the sample space was not calculated correctly, which made the calculation by Principle 1 wrong. With two children, the size of the sample space is 4: older brother and younger sister, older brother and younger brother, older sister and younger sister, older sister and younger brother. Given that one is a boy, the case of older sister and younger sister is ruled out, so the sample space becomes 3. The other child is also a boy only in 1 case, older brother and younger brother, so the probability is 1/3.

Why did we get the sample space wrong? Because we ignored conditional probability, that is, we confused the following two questions:

This family has only one child. What is the probability that the child is a boy?

This family has two children, and one of them is a boy. What is the probability that the other child is a boy?

According to Principle 2, probability problems are continuous, and the two questions above must not be confused. The second question requires conditional probability: given that one child is a boy, find the probability that the other is also a boy. It is easy to calculate with the conditional probability formula, so I won't go into it.

Through this problem, you should understand the relationship between the two principles of probability calculation. The most confusing part is overlooking conditional probability. To avoid being confused, the simplest way is to enumerate all possible outcomes.

Finally, I have seen a really odd objection to this problem: what if the two children are twins, so there is no age difference?

I actually felt it made a tiny bit of sense! But in fact, we only use the age difference to express the independence of the two children. In other words, even if the two children are of the same sex, there are two possibilities. So stop using twins to argue.







### 2. The Birthday Paradox

The birthday paradox comes from this question: how many people does a room need for the probability that at least two of them share a birthday to reach 50%?

The answer is 23 people. That is, if there are 23 people in the room, there is a 50% probability that two of them share a birthday. This conclusion seems incredible, so it is called a paradox. Intuitively, to reach a 50% probability you need at least 183 people, since a year has 365 days, right? Actually not. There are two main misconceptions that make this conclusion seem incredible:

**The first misconception is misunderstanding the meaning of the word "exist"**.

You may think: if the probability of a shared birthday among 23 people can reach 50%, doesn't that mean:

Suppose 22 people are sitting in a room and I walk in. Then I have a 50% probability of finding someone with the same birthday as me. But how is that possible?

That's not the case. Your thinking is self-centered, while the probability in the problem describes the whole group. That is, "exist" refers to any two of the 23 people, which involves permutations and combinations, and most likely has nothing to do with you.

If you insist on calculating the probability that someone shares your birthday, you can do it like this:

1 - P(all 22 people have birthdays different from mine) = 1 -(364/365)^22 = 0.06

Doesn't this result look much more reasonable? The birthday paradox is not computed for one particular person but for a whole group, which includes the permutations and combinations of everyone, so the sum of their probabilities is of course much larger.

**The second misconception is thinking that probability changes linearly**.

You may think: if the probability of a shared birthday among 23 people can reach 50%, doesn't that mean the probability reaches 100% with 46 people?

No. Take a game with a 50% chance of winning: if you play twice, is your chance of winning 100%? Obviously not. Your chance of winning in two plays is 75%:

`P(win in two plays) = P(win the first time) + P(lose the first time but win the second) = 1/2 + 1/2*1/2 = 75%`

The same reasoning applies to the birthday paradox. Probabilities are not simply added up; you have to consider a continuous process. So there is nothing unreasonable about this conclusion.

So why is the probability of a shared birthday greater than 50% with only 23 people? Let's first calculate the probability that all 23 birthdays are unique (no duplicates). With 1 person, the probability that the birthday is unique is `365/365`; with 2 people, the probability that the birthdays are unique is `365/365 × 364/365`; and so on. So the probability that all 23 birthdays are unique is:

![](https://labuladong.online/algo/images/probability/p.png)

The result is about 0.493, so the probability that some people share a birthday is 0.507, which is roughly 50%. In fact, by this calculation, when the number of people reaches 70, the probability that two people share a birthday rises to 99.9%, which can basically be regarded as 100%. So in terms of probability, it is really not surprising for a small group of a few dozen people to include people with the same birthday.







### 3. The Monty Hall Problem

This game is a classic: a contestant faces three doors. Behind two of them are goats, and behind one is a sports car. The contestant just picks any door and gets whatever is behind it (the sports car is of course worth more). But the host decides to help the contestant: after the choice is made, the door isn't opened right away. Instead, the host opens one of the remaining two doors to reveal a goat (the host knows what is behind every door), and then gives the contestant a chance to switch doors. Should the contestant switch or not?

To avoid confusing readers who see this problem for the first time, let me describe it more concretely:

You are the contestant, and there are doors 1, 2 and 3. Suppose you randomly choose door 1, and then the host opens door 3 and shows you that there is a goat behind it. Now, do you stick with your original choice, door 1, or switch to door 2?

![](https://labuladong.online/algo/images/probability/sanmen.png)

The answer is that you should switch. The probability of getting the sports car is 2/3 if you switch and 1/3 if you don't. Counterintuitive again: it feels like the probability of winning should be the same either way, because in the end there are always two doors left, one with a goat and one with a sports car. That's a fact, so isn't the probability 1/2 no matter which one you choose?

As with the boy or girl problem above, the simplest and safest way is to enumerate all possible outcomes:

![](https://labuladong.online/algo/images/probability/tree.png)

It's easy to see that the probability of winning is 2/3 if you switch and 1/3 if you don't.

There is an even simpler way to see this: by opening a door, the host is actually "concentrating" the probability. At the start, the probability that you chose the sports car is of course 1/3, and the probability that the remaining two doors include the sports car is of course 2/3. Nothing to argue about there. But the host rules out one door with a goat for you, which is equivalent to concentrating that 2/3 probability onto the one remaining door. So, would you hold on to your original 1/3 door, or switch to the "concentrated" door with 2/3 probability?

To make it more intuitive: suppose you choose one of three, leaving 2 doors, and then 98 doors with goats are added and these 100 doors are randomly shuffled. Would you switch? Definitely not, right? This clearly dilutes the probability, so holding on to your original door gives the best chance of getting the sports car. Now suppose there are 100 doors at the start and you choose one, and then the host rules out 98 goats among the remaining 99 doors. Would you switch? Definitely, right? Your door has 1% and the other door has 99%. Or you can think of it this way: not switching means choosing only 1 door, while switching is equivalent to choosing 99 doors. The result is obvious then, isn't it?

Some readers may already have thought about the ideas above. Now let's consider this question: suppose that while you are deciding whether to switch, Xiao Ming bursts in and asks to make the choice for you. He knows nothing about what happened before; he only knows that there are two doors in front of him, one with a sports car and one with a goat. What is the probability that he gets the sports car?

It's 1/2, of course, and this is also the root cause of why many people get the Monty Hall problem wrong. As with the birthday paradox, people tend to be self-centered and calculate whether to switch from Xiao Ming's point of view, which obviously leads to a mistake.

It's like having two boxes: box 1 has 4 black balls and 2 red balls, and box 2 has 2 black balls and 4 red balls. Pick a box at random, draw a ball at random, and find the probability of drawing a red ball.

Xiao Ming, who doesn't know the details, picks a box at random and draws a ball at random. His probability of drawing a red ball is: 1/2 × 2/6 + 1/2 × 4/6 = 1/2

You, who know the details, know that the probability is higher with box 2, so you only draw from box 2. Your probability of drawing a red ball is: 0 × 2/6 + 1 × 4/6 = 2/3









**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)