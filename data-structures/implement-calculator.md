# Extension: How to Implement a Calculator



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [224. Basic Calculator](https://leetcode.com/problems/basic-calculator/) | [224. Basic Calculator](https://leetcode.cn/problems/basic-calculator/) | 🔴 |
| [227. Basic Calculator II](https://leetcode.com/problems/basic-calculator-ii/) | [227. Basic Calculator II](https://leetcode.cn/problems/basic-calculator-ii/) | 🟠 |
| [772. Basic Calculator III](https://leetcode.com/problems/basic-calculator-iii/)🔒 | [772. Basic Calculator III](https://leetcode.cn/problems/basic-calculator-iii/)🔒 | 🔴 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Queue/Stack Principles](https://labuladong.online/algo/data-structure-basic/queue-stack-basic/)

The calculator we will finally implement has the following features:

1. Input a string that may contain `+ - * /`, digits, parentheses, and spaces, and your algorithm returns the result of the calculation.

2. It must follow the rules of arithmetic: parentheses have the highest priority, and multiplication and division come before addition and subtraction.

3. The division sign means integer division, rounding toward 0 for both positive and negative numbers (5/2=2, -5/2=-2).

4. You can assume the input expression is always valid, that there is no integer overflow during the calculation, and that there is no unexpected division by 0.

For example, given the following string, the algorithm returns 9:

```java
  3 * (2 - 6 / (3 - 7))
= 3 * (2 - 6 / (-4))
= 3 * (2 - (-1))
= 9
```

As you can see, this is already very close to the calculators we use in real life. Although we have all used a calculator, if you think briefly about how to implement it as an algorithm, you will be shocked:

1. To handle parentheses the usual way, you have to compute the innermost parentheses first and then slowly simplify outward. We easily make mistakes in this process even by hand, let alone when writing it as an algorithm!

2. Multiplication and division must come before addition and subtraction. Teaching this to a child is not too hard, but teaching it to a computer may be a bit difficult.

3. Spaces must be handled. For readability, we habitually put a space between numbers and operators, but we have to find a way to ignore these spaces during the calculation.

I remember that many university data structure textbooks use a calculator as the example when explaining stacks. But to be honest, they explain it terribly. Who knows how many future computer scientists have been scared off by this simple data structure.

So this article talks about how to implement the full-featured calculator described above. **The key is to break the problem down layer by layer, split the whole into parts, and tackle them one by one**. A few simple algorithm rules can handle extremely complex calculations. I believe this way of thinking can help you solve all kinds of complex problems.

Let's break it down, starting from the simplest problem.

## 1. Converting a String to an Integer

Yes, it's such a simple problem. First tell me: how do you convert a **positive** integer in string form to an int?

```java
String s = "458";

int n = 0;
for (int i = 0; i < s.length(); i++) {
    char c = s.charAt(i);
    n = 10 * n + (c - '0');
}
// n is now equal to 458
```

This is pretty simple, right? It's an old trick. But even something this simple has a pitfall: **the parentheses in `(c - '0')` cannot be omitted, otherwise integer overflow may occur**.

Because the variable `c` is an ASCII code, without the parentheses the addition would happen before the subtraction. Imagine that `s` is close to INT_MAX: it would overflow. So we need the parentheses to make sure the subtraction happens before the addition.

## 2. Handling Addition and Subtraction

Now let's go further. **If the input expression contains only addition and subtraction, and no spaces**, how do you compute the result? Let's take the string expression `1-12+3` as an example and describe a very simple idea:

1. First give the first number a default sign `+`, so it becomes `+1-12+3`.

2. Combine each operator and number into a pair, giving three pairs `+1`, `-12`, `+3`. Convert them to numbers and put them on a stack.

3. Sum all the numbers on the stack, and that is the result of the original expression.

Let's go straight to the code. Together with a picture, it will be clear:

```java
int calculate(String s) {
    Stack<Integer> stk = new Stack<>();
    // records the number in the expression
    int num = 0;
    // records the sign before num, initialized to +
    char sign = '+';
    for (int i = 0; i < s.length(); i++) {
        char c = s.charAt(i);
        // if it is a digit, keep reading it into num
        if (Character.isDigit(c)) {
            num = 10 * num + (c - '0');
        }
        // if it is not a digit, we have met the next sign or the end of the expression
        // then the previous number and sign must be pushed onto the stack
        if (c == '+' || c == '-' || i == s.length() - 1) {
            switch (sign) {
                case '+':
                    stk.push(num); break;
                case '-':
                    stk.push(-num); break;
            }
            // update the sign to the current sign, reset the number to zero
            sign = c;
            num = 0;
        }
    }
    // the sum of all results on the stack is the answer
    int res = 0;
    while (!stk.isEmpty()) {
        res += stk.pop();
    }
    return res;
}
```

I guess the part in the middle with the `switch` statement is a bit hard to understand. `i` scans from left to right, with `sign` and `num` following behind it. When `s[i]` meets an operator, the situation looks like this:

![](https://labuladong.online/algo/images/calculator/1.jpg)

So at this point, we need to choose the sign of `nums` according to the case of `sign`, push it onto the stack, and then update `sign` and reset `nums` to record the next pair of sign and number.

Also note that meeting a new sign is not the only thing that triggers a push. When `i` reaches the end of the expression (`i == s.size() - 1`), the preceding number should also be pushed onto the stack, so that the final result can be computed later.

![](https://labuladong.online/algo/images/calculator/2.jpg)

At this point, the algorithm that handles only compact strings of additions and subtractions is complete. Please make sure you understand the above, because everything that follows is just small modifications to this framework.

## 3. Handling Multiplication and Division

Actually, the idea is no different from handling only addition and subtraction. Take the string `2-3*4+5` as an example. The core idea is still to break the string into combinations of signs and numbers.

For example, the expression above can be broken into the pairs `+2`, `-3`, `*4`, `+5`. We didn't handle the multiplication and division signs before, right? It's simple. **Nothing else needs to change**; just add the corresponding cases in the `switch` part:

```java
int calculate(String s) {
    Stack<Integer> stk = new Stack<>();
    // records the number in the expression
    int num = 0;
    // records the sign before num, initialized to +
    char sign = '+';
    for (int i = 0; i < s.length(); i++) {
        char c = s.charAt(i);
        if (Character.isDigit(c)) {
            num = 10 * num + (c - '0');
        }

        if (c == '+' || c == '-' || c == '/' || c == '*' || i == s.length() - 1) {
            int pre;
            switch (sign) {
                case '+':
                    stk.push(num); break;
                case '-':
                    stk.push(-num); break;
                // just take out the previous number and do the corresponding operation
                case '*':
                    pre = stk.pop();
                    stk.push(pre * num);
                    break;
                case '/':
                    pre = stk.pop();
                    stk.push(pre / num);
                    break;
            }
            // update the sign to the current sign, reset the number to zero
            sign = c;
            num = 0;
        }
    }
    // the sum of all results on the stack is the answer
    int res = 0;
    while (!stk.isEmpty()) {
        res += stk.pop();
    }
    return res;
}
```

![](https://labuladong.online/algo/images/calculator/3.jpg)



**Multiplication and division take priority over addition and subtraction in that they can combine with the number on top of the stack, while addition and subtraction can only push themselves onto the stack**.

Now let's think about how to handle the space characters that may appear in the string. Actually, with the current code, we don't need to treat spaces specially at all. Look at the if conditions: when the character `c` is a space, nothing is done with it and it is simply skipped.

OK, our algorithm can now compute addition, subtraction, multiplication, and division by the correct rules, and it automatically ignores spaces. What's left is how to make the algorithm recognize parentheses correctly.







## 4. Handling Parentheses

Handling parentheses in the expression looks like the hardest part, but it's really not as hard as it looks. Let's first modify the code above slightly:

```java
int calculate(String s) {
    return _calculate(s, 0, s.length() - 1);
}

// definition: return the result of the expression within s[start..end]
int _calculate(String s, int start, int end) {
    // convert the string to a deque for easier operation
    Stack<Integer> stk = new Stack<>();
    // records the number in the expression
    int num = 0;
    // records the sign before num, initialized to +
    char sign = '+';
    for (int i = start; i <= end; i++) {
        char c = s.charAt(i);
        if (Character.isDigit(c)) {
            num = 10 * num + (c - '0');
        }

        if (c == '+' || c == '-' || c == '/' || c == '*' || i == s.length() - 1) {
            int pre;
            switch (sign) {
                case '+':
                    stk.push(num);
                    break;
                case '-':
                    stk.push(-num);
                    break;
                // just take out the previous number and do the corresponding operation
                case '*':
                    pre = stk.pop();
                    stk.push(pre * num);
                    break;
                case '/':
                    pre = stk.pop();
                    stk.push(pre / num);
                    break;
            }
            // update the sign to the current sign, reset the number to zero
            sign = c;
            num = 0;
        }
    }
    // the sum of all results on the stack is the answer
    int res = 0;
    while (!stk.isEmpty()) {
        res += stk.pop();
    }
    return res;
}
```

Here we define a new function `_calculate`, which takes three parameters: the string `s`, and the left and right boundaries `start` and `end` of the string. This way we can compute the value of any subexpression in `s`.

So why do I say that handling parentheses is not as hard as it looks? **Because parentheses are recursive in nature**. Take the string `3*(4-5/2)-6` as an example:

```java
calculate(3 * (4 - 5/2) - 6)
= 3 * calculate(4 - 5/2) - 6
= 3 * 2 - 6
= 0
```

Picture it in your mind: no matter how many levels of parentheses are nested, by having the `_calculate` function call itself recursively, the expression inside the parentheses can be computed. **In other words, we can simply treat an expression enclosed in parentheses as a number**.

So the question now is, if I meet a left parenthesis `(`, how do I know where its matching right parenthesis `)` is? This again calls for a stack. We can preprocess `s` to find the position of the right parenthesis matching each left parenthesis in advance.

Let's look at the code. Based on the `_calculate` function above, we add some more logic:

```java
class Solution {
    public int calculate(String s) {
        // key is the index of a left parenthesis, value is the index of the matching right parenthesis
        Map<Integer, Integer> rightIndex = new HashMap<>();
        // use a stack to find the matching parentheses
        Stack<Integer> stack = new Stack<>();
        for (int i = 0; i < s.length(); i++) {
            if (s.charAt(i) == '(') {
                stack.push(i);
            } else if (s.charAt(i) == ')') {
                rightIndex.put(stack.pop(), i);
            }
        }
        return _calculate(s, 0, s.length() - 1, rightIndex);
    }

    // definition: return the result of the expression within s[start..end]
    private int _calculate(String s, int start, int end, Map<Integer, Integer> rightIndex) {
        // convert the string to a deque for easier operation
        Stack<Integer> stk = new Stack<>();
        // records the number in the expression
        int num = 0;
        // records the sign before num, initialized to +
        char sign = '+';
        for (int i = start; i <= end; i++) {
            char c = s.charAt(i);
            if (Character.isDigit(c)) {
                num = 10 * num + (c - '0');
            }
            if (c == '(') {
                // recursively compute the expression inside the parentheses
                num = _calculate(s, i + 1, rightIndex.get(i) - 1, rightIndex);
                i = rightIndex.get(i);
            }
            if (c == '+' || c == '-' || c == '*' || c == '/' || i == end) {
                int pre;
                switch (sign) {
                    case '+':
                        stk.push(num);
                        break;
                    case '-':
                        stk.push(-num);
                        break;
                    // just take out the previous number and do the corresponding operation
                    case '*':
                        pre = stk.pop();
                        stk.push(pre * num);
                        break;
                    case '/':
                        pre = stk.pop();
                        stk.push(pre / num);
                        break;
                }
                // update the sign to the current sign, reset the number to zero
                sign = c;
                num = 0;
            }
        }
        // the sum of all results on the stack is the answer
        int res = 0;
        while (!stk.isEmpty()) {
            res += stk.pop();
        }
        return res;
    }
}
```

![](https://labuladong.online/algo/images/calculator/4.jpg)

![](https://labuladong.online/algo/images/calculator/5.jpg)

![](https://labuladong.online/algo/images/calculator/6.jpg)



See, with just two or three more lines of code, we can handle parentheses. That's the charm of recursion. At this point, all the features of the calculator are implemented. After breaking the problem down layer by layer into small parts, looking back, it doesn't seem that complex after all.

## 5. Final Summary

Through the problem of implementing a calculator, this article mainly wants to convey a way of dealing with complex problems.

We started from the simple problem of converting a string to a number, then handled expressions with only addition and subtraction, then expressions with all four operations, then space characters, and then expressions with parentheses.

As you can see, for harder problems, the solution isn't reached in one go, but advances step by step in an upward spiral. If you were given the original problem at the start, it would be normal not to be able to solve it, or even not to understand the answer. The key is how we simplify the problem ourselves and take a step back in order to move forward.

Once you understand how the calculator algorithm works, **you can save the code of the all-round calculator we ended up with**. Some other algorithm problems may ask you to evaluate an expression, and then you can take this class out and use it directly, without writing it from scratch.







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Tricks for Scoring Points in Algorithm Tests](../tech/problem-solving-tips.md)

</details><hr>





**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)