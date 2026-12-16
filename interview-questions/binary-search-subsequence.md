# Efficiently Check Subsequences with Binary Search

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
| [392. Is Subsequence](https://leetcode.com/problems/is-subsequence/) | [392. Is Subsequence](https://leetcode.cn/problems/is-subsequence/) | 🟢
| [792. Number of Matching Subsequences](https://leetcode.com/problems/number-of-matching-subsequences/) | [792. Number of Matching Subsequences](https://leetcode.cn/problems/number-of-matching-subsequences/) | 🟠

**-----------**

Binary search itself isn't hard to understand. The hard part is applying the binary search technique cleverly.

For some problems, you may find it hard to even think that they are related to binary search. For example, the earlier article [Longest Increasing Subsequence](https://labuladong.online/algo/dynamic-programming/longest-increasing-subsequence/) derived a binary search solution from a card game.

Today let's talk about another algorithm problem that makes clever use of binary search: LeetCode problem 392, "Is Subsequence":

Determine whether the string `s` is a subsequence of the string `t` (you can assume that `s` is fairly short and `t` is very long).

Two examples:

```
s = "abc", t = "**a**h**b**gd**c**", return true.

s = "axc", t = "ahbgdc", return false.
```

The problem is easy to understand and looks simple, but it's hard to think that it has anything to do with binary search, right?

### 1. Problem Analysis

First, here is a very simple solution:

<!-- muliti_language -->
```java
boolean isSubsequence(String s, String t) {
    int i = 0, j = 0;
    while (i < s.length() && j < t.length()) {
        if (s.charAt(i) == t.charAt(j)) {
            i++;
        }
        j++;
    }
    return i == s.length();
}
```

<visual slug='is-subsequence'/>

Its idea is also very simple: use two pointers `i, j` pointing to `s, t` respectively, and match the subsequence while moving forward:

![](https://labuladong.online/algo/images/subsequence/1.gif)

Readers may ask: isn't this already the optimal solution? The time complexity is only O(N), where N is the length of `t`.

Yes, if this were the only question, this solution would be good enough. **But this problem has a follow-up**:

Given a series of strings `s1,s2,...` and a string `t`, you need to determine whether each string `s` is a subsequence of `t` (you can assume that each `s` is short and `t` is very long).

<!-- muliti_language -->
```java
boolean[] isSubsequence(String[] sn, String t);
```

You may ask: isn't that simple? Just add a for loop around the same logic, right?

You can, but the time complexity of handling each `s` with this solution is still O(N). With clever use of binary search, the time complexity can be reduced to about O(MlogN). Since N is much larger than M, the latter is more efficient.

### 2. The Binary Search Idea

The binary search idea is mainly to preprocess `t`: use a dictionary `index` to store, in order, the index positions where each character appears:

<!-- muliti_language -->
```java
int m = s.length(), n = t.length();
ArrayList<Integer>[] index = new ArrayList[256];
// first record the positions where each character appears in t
for (int i = 0; i < n; i++) {
    char c = t.charAt(i);
    if (index[c] == null) 
        index[c] = new ArrayList<>();
    index[c].add(i);
}
```

![](https://labuladong.online/algo/images/subsequence/2.jpg)

For example, in this situation, "ab" has been matched, and now "c" should be matched:

![](https://labuladong.online/algo/images/subsequence/1.jpg)

With the previous solution, we need to move `j` forward linearly to scan for the character "c". But with the information recorded in `index`, **we can binary search in `index[c]` for the index larger than j**. In the example in the figure above, that means searching in `[0,2,6]` for the index larger than 4:

![](https://labuladong.online/algo/images/subsequence/3.jpg)

This way we directly get the index of the next "c". The question now is: how do we use binary search to find the index that is just larger than 4? The answer is that binary search for the left boundary can do it.

### 3. Binary Search Revisited

The earlier article [Binary Search Explained](https://labuladong.online/algo/essential-technique/binary-search-framework/) explained in detail how to write three kinds of binary search correctly. Binary search returns the index of the target value `val`. Binary search for the **left boundary** has a special property:

**When `val` does not exist, the index obtained is exactly the index of the smallest element larger than `val`**.

What does this mean? If you search for the element 2 in the array `[0,1,3,4]`, the algorithm returns index 2, which is the position of element 3, and element 3 is the smallest element in the array larger than 2. So we can use binary search to avoid a linear scan.

<!-- muliti_language -->
```java
// binary search for the left boundary
int left_bound(ArrayList<Integer> arr, int target) {
    int left = 0, right = arr.size();
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (target > arr.get(mid)) {
            left = mid + 1;
        } else {
            right = mid;
        } 
    }
    if (left == arr.size()) {
        return -1;
    }
    return left;
}
```

That is the binary search for the left boundary, which we'll use in a moment. For the details, see the earlier article [Binary Search Explained](https://labuladong.online/algo/essential-technique/binary-search-framework/); I won't repeat them here.

Here we take a single string `s` as an example. For multiple strings `s`, the preprocessing part can be extracted.

<!-- muliti_language -->
```java
boolean isSubsequence(String s, String t) {
    int m = s.length(), n = t.length();
    // preprocess t
    ArrayList<Integer>[] index = new ArrayList[256];
    for (int i = 0; i < n; i++) {
        char c = t.charAt(i);
        if (index[c] == null) 
            index[c] = new ArrayList<>();
        index[c].add(i);
    }
    
    // pointer on string t
    int j = 0;
    // use index to look up s[i]
    for (int i = 0; i < m; i++) {
        char c = s.charAt(i);
        // the whole t doesn't contain character c at all
        if (index[c] == null) return false;
        int pos = left_bound(index[c], j);
        // character c was not found in the binary search interval
        if (pos == -1) return false;
        // move pointer j forward
        j = index[c].get(pos) + 1;
    }
    return true;
}
```

The execution of the algorithm looks like this:

![](https://labuladong.online/algo/images/subsequence/2.gif)

As you can see, with binary search the efficiency of the algorithm can be greatly improved.

With this idea understood, we can directly take down LeetCode problem 792, "Number of Matching Subsequences": given a list of strings `words` and a string `s`, how many strings in `words` are subsequences of `s`?

The function signature is as follows:

<!-- muliti_language -->
```java
int numMatchingSubseq(String s, String[] words)
```

We can solve this problem by slightly modifying the code of the previous one:

<!-- muliti_language -->
```java
int numMatchingSubseq(String s, String[] words) {
    // preprocess s
    // char -> list of indexes of this char
    ArrayList<Integer>[] index = new ArrayList[256];
    for (int i = 0; i < s.length(); i++) {
        char c = s.charAt(i);
        if (index[c] == null) {
            index[c] = new ArrayList<>();
        }
        index[c].add(i);
    }
    
    int res = 0;
    for (String word : words) {
        // pointer on string word
        int i = 0;
        // pointer on string s
        int j = 0;
        // use index to look up the index of each character in word
        for (; i < word.length(); i++) {
            char c = word.charAt(i);
            // the whole s doesn't contain character c at all
            if (index[c] == null) {
                break;
            }
            int pos = left_bound(index[c], j);
            // character c was not found in the binary search interval
            if (pos == -1) {
                break;
            }
            // move pointer j forward
            j = index[c].get(pos) + 1;
        }
        // if word is fully matched, it is a subsequence
        if (i == word.length()) {
            res++;
        }
    }
    
    return res;
}

// binary search for the left boundary
int left_bound(ArrayList<Integer> arr, int target) {
    // see above
}
```





**＿＿＿＿＿＿＿＿＿＿＿＿＿**

***labuladong's Algorithm Notes* has been published. Follow the WeChat account for details, and reply "toolkit" (全家桶) there to download the companion PDF and the problem-solving toolkit**:

![](https://labuladong.online/algo/images/souyisou2.png)

====== Code in other languages ====== 

[392. Is Subsequence](https://leetcode-cn.com/problems/is-subsequence)

### c++

[dekunma](https://www.linkedin.com/in/dekun-ma-036a9b198/) provides the C++ code 
**Solution 1: traversal (two pointers also work):**  

```C++
class Solution {
public:
    bool isSubsequence(string s, string t) {
        // traverse s
        for(int i = 0; i < s.size(); i++) {
            // find the position of character s[i] in t
            size_t pos = t.find(s[i]);
            
            // if character s[i] is not in t, return false
            if(pos == std::string::npos) return false;
            // if s[i] is in t, only look at the substring after pos from now on, to avoid repeated searching
            else t = t.substr(pos + 1);
        }
        return true;
    }
};
```

**Solution 2: binary search:**  
```C++
class Solution {
public:
    bool isSubsequence(string s, string t) {
        int m = s.size(), n = t.size();
        // preprocess t
        vector<int> index[256];
        for (int i = 0; i < n; i++) {
            char c = t[i];
            index[c].push_back(i);
        }
        // pointer on string t
        int j = 0;
        // use index to look up s[i]
        for (int i = 0; i < m; i++) {
            char c = s[i];
            // the whole t doesn't contain character c at all
            if (index[c].empty()) return false;
            int pos = left_bound(index[c], j);
            // character c was not found in the binary search interval
            if (pos == index[c].size()) return false;
            // move pointer j forward
            j = index[c][pos] + 1;
        }
        return true;
    }
    // binary search for the left boundary
    int left_bound(vector<int> arr, int tar) {
        int lo = 0, hi = arr.size();
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (tar > arr[mid]) {
                lo = mid + 1;
            } else {
                hi = mid;
            } 
        }
        return lo;
    }
};
```



### javascript

Two pointers, single pass

```js
/**
 * @param {string} s
 * @param {string} t
 * @return {boolean}
 */
var isSubsequence = function (s, t) {
    let i = 0, j = 0;
    while (i < s.length && j < t.length) {
        if (s[i] === t[j]) i++;
        j++;
    }
    return i === s.length;
};
```



**Upgrade: binary search approach, which can handle multiple s**

```js
var isSubsequence = function (s, t) {
    let m = s.length, n = t.length;
    let index = new Array(256);
    // first record the positions where each character appears in t
    for (let i = 0; i < n; i++) {
        let c = t[i];
        if (index[c] == null) {
            index[c] = [];
        }
        index[c].push(i)
    }

    // pointer on string t
    let j = 0;
    // use index to look up s[i]
    for (let i = 0; i < m; i++) {
        let c = s[i];
        // the whole t doesn't contain character c at all
        if (index[c] == null) return false
        let pos = left_bound(index[c], j);
        // character c was not found in the binary search interval
        if (pos == index[c].length) return false;

        // move pointer j forward
        j = index[c][pos] + 1;
    }
    return true;
};

var left_bound = function (arr, tar) {
    let lo = 0, hi = arr.length;
    while (lo < hi) {

        let mid = lo + Math.floor((hi - lo) / 2);
        if (tar > arr[mid]) {
            lo = mid + 1;
        } else {
            hi = mid;
        }
    }
    return lo;
}
```

