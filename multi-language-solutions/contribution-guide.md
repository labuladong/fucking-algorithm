# Fixing Errors in the labuladong Problem-Solving Plugins

## Background

To help everyone learn algorithms better, I have written many algorithm tutorials and developed a series of problem-solving plugins, collectively called *labuladong's Problem-Solving Toolkit*. See [here](https://labuladong.github.io/article/fname.html?fname=全家桶简介) for details.

The solutions in my tutorials and plugins are mainly written in Java, because Java is a conventional language whose logic is fairly easy to follow even if you have never used it. But now that chatGPT has burst onto the scene, I used it to rewrite my solutions in multiple languages, hoping to be friendlier to people with different technical backgrounds.

chatGPT does a very good job of rewriting, but some errors are inevitable, so I hope to work with everyone to fix them.

## How to Report Errors

If you find that some solution code cannot pass all of LeetCode's test cases (this generally happens with code rewritten by chatGPT; my own solution code is only published after passing the tests), you can [click here](https://github.com/labuladong/fucking-algorithm/issues/new?assignees=&labels=code+bug&template=bug_report.yml&title=%5Bbug%5D%5B%7Breplace+with+the+language+that+has+the+error%7D%5D+%7Breplace+with+the+identifier+of+the+LeetCode+problem%7D+) to submit an issue following the template, and other contributors and I will submit PRs to fix these errors.

## How to Fix Errors

First of all, thank you for being willing to correct the solution code provided by my plugins. After you submit a PR to this repo to fix an error, you will become a contributor and appear in the contributor list on the repo's home page. This repo has 115k stars, so your contribution will be seen by many people.

Fixing code is simple. All multi-language solution code is stored in [多语言解法代码/solution_code.md](https://github.com/labuladong/fucking-algorithm/blob/master/%E5%A4%9A%E8%AF%AD%E8%A8%80%E8%A7%A3%E6%B3%95%E4%BB%A3%E7%A0%81/solution_code.md), and that is the only file you need to modify. Its content is organized as follows:


    Multi-language solutions for https://leetcode.cn/problems/xxx 👇

    ```cpp
    class Solution {
    public:
        int xxx() {
            // ...
        }
    };
    ```

    ```java
    class Solution {
        public int xxx() {
            // ...
        }
    }
    ```

    ```python
    class Solution:
        def xxx(self):
            # ...
    ```

    ```javascript
    var xxx = function() {
        // ...
    }
    ```

    ```go
    func xxx() {
        // ...
    }
    ```

    Multi-language solutions for https://leetcode.cn/problems/xxx 👆


For example, if you want to modify the JavaScript solution of [https://leetcode-cn.com/problems/longest-palindromic-substring/](https://leetcode-cn.com/problems/longest-palindromic-substring/), search for the keyword `longest-palindromic-substring` in [多语言解法代码/solution_code.md](https://github.com/labuladong/fucking-algorithm/blob/master/%E5%A4%9A%E8%AF%AD%E8%A8%80%E8%A7%A3%E6%B3%95%E4%BB%A3%E7%A0%81/solution_code.md) to find the multi-language solutions for this problem, then modify the corresponding JavaScript code and submit a PR.

My plugins automatically pull the latest content of this file, so once your PR is merged into the master branch, your changes will also take effect in the plugins.

## PR Requirements

1. Your PR must only modify the code in [多语言解法代码/solution_code.md](https://github.com/labuladong/fucking-algorithm/blob/master/%E5%A4%9A%E8%AF%AD%E8%A8%80%E8%A7%A3%E6%B3%95%E4%BB%A3%E7%A0%81/solution_code.md). Do not modify other files or other content.

2. The purpose of translating my solutions into multiple languages is to help people with different backgrounds understand algorithmic thinking, so the code you modify does not have to be the most efficient, but it should stay as close as possible to the approach of my solution and include all the comments from my solution.

3. Your PR description must include a screenshot of the code passing all test cases. The PR title format is `[fix][{lang}] {slug}`, where `{lang}` should be replaced with the language of the solution you fixed, e.g. `[fix][cpp]`, and `{slug}` should be replaced with the identifier of the problem you fixed (the last part of the problem URL). For example, the identifier of [https://leetcode.cn/problems/search-a-2d-matrix/](https://leetcode.cn/problems/search-a-2d-matrix/) is `search-a-2d-matrix`.

**You can refer to this PR as an example**: https://github.com/labuladong/fucking-algorithm/pull/1112