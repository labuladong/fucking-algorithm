# Tricks for Scoring Points in Algorithm Tests



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



**-----------**



First, let me answer a question: is it better to solve LeetCode problems directly on the web page or in a local IDE?

If it is the judging format used in Nowcoder written tests, where you handle input and output yourself, you must write in an IDE, no question about that. But **for LeetCode's judging format, I personally prefer solving problems directly on the web page**, for two reasons:

**1. Convenience**

Some of the data structures LeetCode uses are custom, such as `TreeNode` and `ListNode`, so locally you would have to copy these classes over.

Also, you can't test in the IDE. After writing the code you still have to paste it into the web page to run the test data, so you might as well write it directly on the web page.

Algorithms are not engineering code. The amount of code is small, so the benefit of IDE auto-completion is basically negligible.

**2. Practicality**

When it comes to interviews, the interviewer will mostly want you to complete the algorithm problems directly on a web page, ideally explaining your thinking as you write.

If in your daily practice you get used to having no IDE auto-completion, writing code by hand and compiling in your head, you will write code faster and more calmly in interviews.

When I interviewed at Kuaishou, one interviewer asked me to [implement the LRU algorithm](https://labuladong.online/algo/data-structure/lru-cache/). I wrote out the whole implementation of the doubly linked list and the linked hash map right on the web page, and it ran bug-free the first time. I could see the surprised look on the interviewer's face 😂

I was able to rake in offers during autumn recruitment largely because my hand-written algorithms exceeded the interviewers' expectations, and that all came from practicing problems on the web page.

Of course, if you really don't want to solve problems on the web page, you can also use my VS Code plugin or JetBrains plugin for solving problems. The plugins are perfectly integrated with the content of my website.

Next I will introduce a few very practical "opportunistic" methods and debugging techniques to improve your chances of passing written tests in every way.







## Dodge the Hard Parts

As you know, most written test problems require you to handle the input data yourself and then have the program print the output. Under the hood, the judge writes your program's output to a file with the Linux redirection operator `>`, then compares whether your output is the same as the correct answer.

So the difficulty of some problems exists in name only, and we can cut corners. Here is a simplified example. Suppose the problem gives you a string of characters separated by spaces, tells you it represents a singly linked list, asks you to reverse this list, and stresses that you must convert the input numbers into a singly linked list before reversing it!

So what do you do? Do you really define a `ListNode` class yourself, write code to convert the input into a singly linked list, and then dutifully reverse it with dizzying pointer operations?

Let's be clear: we are here to get AC, not to learn algorithmic thinking. The judge can't accurately check the logic of your algorithm; it can only check whether your output is correct. So the clever way is to store the input directly in an array, reverse it with a few lines of code using the [two-pointer technique](https://labuladong.online/algo/essential-technique/array-two-pointers-summary/), print it out, and you're done.

I have seen quite a few problems like this. For example, one problem said the input was a singly linked list and asked me to reverse it in groups, specifically stressing that it had to be implemented with recursion. That is the algorithm from my earlier article [Reverse Nodes in k-Group](https://labuladong.online/algo/data-structure/reverse-linked-list-recursion/). Well, if you reverse with an array, you can write it in two minutes, hehe.
 
There is also the problem from my earlier article [Flatten Nested List](https://labuladong.online/algo/data-structure/flatten-nested-list-iterator/). The idea is very clever, but when you meet it in a written test, the input is a string like `[1,[4,[6]]]`. Then just extract the numbers with a regular expression, and you have a flattened list...







## Choosing a Programming Language

Purely from the perspective of solving algorithm problems, I personally suggest using Java for written tests, because IntelliJ from JetBrains is just so good. Compared with editors for other languages, it not only has shortcuts like `psvm` and `sout` (if you don't even know these, go face the wall and reflect right now), but can also catch many slips for you, such as careless mistakes like forgetting to increment a variable in a `while` loop or misplacing a `return` statement inside a loop.

C++ is also OK, but I don't find it as handy as Java. As I recall, C++ doesn't even have a `split` function for splitting strings, and that alone makes me not want to use C++...

Another point is that C++ code has stricter time limits. Other languages get a 4000ms limit while C++ gets 2000ms, which I think is quite a disadvantage. No wonder people who write algorithms in C++ avoid the standard library's `vector` container for speed and insist on using raw `int[]` arrays. It gives me a headache just looking at it.

As for Python, I don't use it much for solving problems, because I don't really like dynamic languages; they are hard to debug. However, this language does provide many practical features, and if you know Python's tricks well, you can take shortcuts at times. For example, the [expression evaluation algorithm](https://labuladong.online/algo/data-structure/implement-calculator/) from an earlier article is a hard-level algorithm, but with Python's built-in `exec` function you can calculate the answer directly.

This is definitely a big advantage in written tests, because as I said before, what we want is the result, and nobody cares how you got it.







## Layering the Solution Code

Layering your code is a rather good habit. It can speed up writing code and make debugging easier.

Simply put, don't write all the code in the `main` function. The pattern I always use is that the `main` function is responsible for receiving data, a `solution` function is responsible for processing the data and printing the answer, and then a function such as `backtrack` handles the specific algorithm logic.

For example, if I decide to solve a problem using dynamic programming with a memo, the rough structure of the code looks like this:





```java
public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        // mainly responsible for receiving data
        int N = scanner.nextInt();
        int[][] orders = new int[N][2];
        for (int i = 0; i < N; i++) {
            orders[i][0] = scanner.nextInt();
            orders[i][1] = scanner.nextInt();
        }
        // delegate to solution to solve it
        solution(orders);
    }

    static void solution(int[][] orders) {
        // rule out some basic edge cases
        if (orders.length == 0) {
            System.out.println("None");
            return;
        }
        // delegate to the dp function to run the specific algorithm logic
        int res = dp(orders, 0);
        // responsible for printing the result
        System.out.println(res);
    }

    // memo
    static HashMap<String, Integer> memo = new HashMap<>();
    static int dp(int[][] orders, int start) {
        // the specific algorithm logic
    }
}
```



See how clear this layering is? Each function has its own main task, and if something goes wrong somewhere, it is easy to debug.

I'm not saying the code has to be very well standardized. Constraints like `private` can be skipped, and naming variables in pinyin is OK too. The key is not to write all the code directly in the `main` function. It really gets messy. If nothing goes wrong, fine, but once something does, you will probably have to spend a lot of effort debugging, and failing to find the problem and panicking is something to avoid as much as possible.

## How to Debug Algorithms

Errors in code are unavoidable. Sometimes the whole approach may be wrong, and sometimes it may be a detail, such as mixing up `i` and `j`. How do you track down this kind of problem?

I think ordinary algorithm problems are surely not hard to troubleshoot. Checking by eye should be enough, and if that fails, use `print` to print the values of some key variables, and you can always find the problem.

**What is more of a headache is troubleshooting recursive algorithms**.

Without some experience, it is hard to correctly understand the process of function recursion, so here I will focus on how to debug recursive algorithms efficiently.

Some readers may say, can't you just copy the algorithm into an IDE, set breakpoints, and follow along step by step?

This method certainly works, but as I have said many times in earlier articles, recursive functions are best understood from a global perspective, without jumping into the specific details.

If you are not yet familiar with recursion and don't have a global perspective, stepping through with breakpoints can easily get you lost.

**My suggestion is to print key values directly inside the recursive function, together with indentation, to observe intuitively how the recursive function executes**.

What improves our debugging efficiency the most is indentation. Besides the solution function, we define a new function `printIndent` and a global variable `count`:





```java
// global variable, records the recursion depth of the recursive function
int count = 0;

// input n, print n tabs of indentation
void printIndent(int n) {
    for (int i = 0; i < n; i++) {
        printf("   ");
    }
}
```



Next, here comes the pattern:

**At the beginning of the recursive function, call `printIndent(count++)` and print the key variables; then before every `return` statement, call `printIndent(--count)` and print the return value**.

Here is a concrete example. The previous article [Dynamic Programming in Fallout 4](https://labuladong.online/algo/dynamic-programming/freedom-trail/) implemented a recursive `dp` function, whose rough structure is as follows:





```java
int dp(String ring, int i, String key, int j) {
    // base case
    if (j == key.length()) {
        return 0;
    }
    
    // state transition
    for (int k : charToIndex.get(key.charAt(j))) {
        int subProblem = dp(ring, k, key, j + 1);
    }
    
    return res;
}
```



After I added debugging to it, this recursive `dp` function became:





```java
int count = 0;
void printIndent(int n) {
    for (int i = 0; i < n; i++) {
        System.out.print("   ");
    }
}

int dp(String ring, int i, String key, int j) {
    // printIndent(count++);
    // printf("i = %d, j = %d\n", i, j);
    
    if (j == key.length()) {
        // printIndent(--count);
        // printf("return 0\n");
        return 0;
    }
    

    for (int k : charToIndex.get(key.charAt(j))) {
        int subProblem = dp(ring, k, key, j + 1);
    }
    
    // printIndent(--count);
    // printf("return %d\n", res);
    return res;
}
```



**That is, add some printing code at the beginning of the function and at every `return` statement**.

If you uncomment the code and run a test case, the output is as follows:

![](https://labuladong.online/algo/images/algo-debug-tech/1.jpg)

This way, by comparing the matching indentation, we can know the values of the key parameters `i, j` passed in at each recursion, and what result each recursive call returns.

**Most importantly, this lets you see the recursion process fairly intuitively. Have you noticed that this is just a recursion tree**?

![](https://labuladong.online/algo/images/algo-debug-tech/2.jpg)

The earlier article [Dynamic Programming Framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/) said that the most important thing for understanding a recursive function is to draw the recursion tree. With printing like this, you don't even need to draw the recursion tree yourself, and you can also clearly see the return value of each recursion.

**You could say this is the small trick that most improves the "happiness" of solving problems, and it is more efficient than setting breakpoints in an IDE**.

I have built this feature directly into the visualization panel. Values printed in a recursive function are automatically indented. For details, see [How to Use the Visualization Panel](https://labuladong.online/algo/intro/visualize/).







## Review Strategy Before the Test

Before the test, don't get stuck fighting with one particular algorithm problem. It isn't worth it.

You should look at as many different problems as possible. Think for five minutes, and if you can't come up with a solution, just read someone else's answer. Understanding the approach is enough. You don't even need to write it yourself, because that takes too much time.

In a written test, the worst thing is having no idea, so skim through all kinds of problem types. At least you won't panic, and as long as you have an approach, finishing a problem in twenty or thirty minutes on average is not hard.

Didn't I say before that there is no problem that can't be solved by brute-force enumeration? Just go at it with the [backtracking algorithm framework](https://labuladong.online/algo/essential-technique/backtrack-framework/). At worst, add a memo, and doesn't it become the [dynamic programming framework](https://labuladong.online/algo/essential-technique/dynamic-programming-framework/)? At the very worst, I skip this problem, right? Passing 60% of the cases by brute force is also quite OK.

I won't say much more. Patterns are simple to explain: one hint and you get it. But the problem is that without the hint, you don't get it. In this article I briefly introduced a few techniques for written algorithm tests. Take your time to savor them~







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Weighted Random Selection Algorithm](https://labuladong.online/algo/frequency-interview/random-pick-with-weight/)

</details><hr>





**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)