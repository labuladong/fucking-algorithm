# String Multiplication



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [43. Multiply Strings](https://leetcode.com/problems/multiply-strings/) | [43. Multiply Strings](https://leetcode.cn/problems/multiply-strings/) | 🟠 |

**-----------**



For relatively small numbers, you can compute directly with the operators provided by the programming language. But if the two factors are very large, the data types provided by the language may overflow. An alternative is to take the operands as strings, imitate the multiplication procedure we learned in primary school to compute the result, and represent the result as a string too.

Look at LeetCode problem 43, "Multiply Strings":

<Problem slug="multiply-strings" />

Note that `num1` and `num2` can be very long, so you can't convert them directly to integers and compute. The only way is to imitate multiplication by hand.

For example, to compute `123 × 45` by hand, we would do it like this:

![](https://labuladong.online/algo/images/string-multiply/1.jpg)

Compute `123 × 5`, then compute `123 × 4`, and finally add them shifted by one digit. Even primary school students can probably do this procedure fluently. But can you **mechanize this computation further**, and write it as a set of algorithm instructions for a computer with no intelligence at all to execute?

Look at this simple process. It involves carries in multiplication, shifted addition, and carries in addition. There are also some less noticeable issues. For example, a two-digit number times a two-digit number may give a four-digit number or a three-digit number. How do you come up with a standardized way to handle it? This is the charm of algorithms: without computational thinking, you may not be able to automate even a simple problem.

First, this way of computing by hand is still too "high-level". We need to go a bit more "low-level": the processes of `123 × 5` and `123 × 4` can be broken down further, and added up at the end:

![](https://labuladong.online/algo/images/string-multiply/2.jpg)

`123` isn't large, but if it were a very large number, the product couldn't be computed directly. We can use an array at the bottom to receive the sums:

![](https://labuladong.online/algo/images/string-multiply/3.jpg)

The whole computation goes roughly like this: **two pointers `i, j` move along `num1` and `num2`, compute the products, and add each product to the correct position in `res`**, as shown in the GIF below:

![](https://labuladong.online/algo/images/string-multiply/4.gif)

Now there's one more key question: how do we add the product to the correct position in `res`? In other words, how do we compute the corresponding index in `res` from `i, j`?

If you look carefully, you'll find that **the product of `num1[i]` and `num2[j]` corresponds to the two positions `res[i+j]` and `res[i+j+1]`**.

![](https://labuladong.online/algo/images/string-multiply/6.jpg)

With this clear, we can imitate the computation in code:

```java
class Solution {
    public String multiply(String num1, String num2) {
        int m = num1.length(), n = num2.length();
        // the result has at most m + n digits
        int[] res = new int[m + n];
        // multiply digit by digit, starting from the ones place
        for (int i = m - 1; i >= 0; i--) {
            for (int j = n - 1; j >= 0; j--) {
                int mul = (num1.charAt(i) - '0') * (num2.charAt(j) - '0');
                // the index positions in res that the product corresponds to
                int p1 = i + j, p2 = i + j + 1;
                // add to res
                int sum = mul + res[p2];
                res[p2] = sum % 10;
                res[p1] += sum / 10;
            }
        }
        // the result may have leading 0s (unused positions)
        int i = 0;
        while (i < res.length && res[i] == 0)
            i++;
        // convert the result to a string
        StringBuilder str = new StringBuilder();
        for (; i < res.length; i++)
            str.append(res[i]);
        
        return str.length() == 0 ? "0" : str.toString();
    }
}
```

With this, the string multiplication algorithm is complete.

**To sum up**, some ways of thinking that we take for granted are very hard for a computer. For example, the arithmetic procedure we're used to isn't complicated, but taking it one step further and translating it into code logic is not simple. The algorithm needs to simplify the procedure further, getting the result by adding up while computing.

Conventional wisdom tells us not to fall into fixed patterns of thinking, not to be procedural, but to think divergently and innovate. But I don't think being procedural is a bad thing: it can greatly improve efficiency and reduce mistakes. Isn't an algorithm just a set of procedural thinking? Only by being procedural can we get computers to help us solve complex problems!

Perhaps algorithms are a kind of **thinking that looks for fixed patterns of thinking**. I hope this article helps you.









**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)