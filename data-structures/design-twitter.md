# Designing a Moments Timeline Feature



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



After reading this article, you will not only learn the algorithm pattern, but also be able to solve the following problems:

| LeetCode | LeetCode CN | Difficulty |
| :----: | :----: | :----: |
| [355. Design Twitter](https://leetcode.com/problems/design-twitter/) | [355. Design Twitter](https://leetcode.cn/problems/design-twitter/) | 🟠 |

**-----------**



> [!NOTE]
> Before reading this article, you should first learn:
> 
> - [Linked List Basics](https://labuladong.online/algo/data-structure-basic/linkedlist-basic/)
> - [Hash Table Basics](https://labuladong.online/algo/data-structure-basic/hashmap-basic/)
> - [Binary Heap Basics](https://labuladong.online/algo/data-structure-basic/binary-heap-basic/)

LeetCode 355 "Design Twitter" is not only an interesting problem in itself, but also combines the algorithm for merging multiple sorted linked lists with object-oriented design (OO design), which makes it very practical. Let's take a look at this problem in this article.

As for which Twitter feature has anything to do with algorithms, you'll know once we describe the problem requirements.

## 1. The Problem and Its Use Case

Twitter works much like Weibo. We mainly need to implement the following APIs:





```java
class Twitter {

    // user posts a tweet
    public void postTweet(int userId, int tweetId) {}
    
    // return the ids of recent tweets from the people this user follows (including the user)
    // at most 10, and they must be in timeline order from newest to oldest
    public List<Integer> getNewsFeed(int userId) {}
    
    // follower follows followee, create the Id if it does not exist
    public void follow(int followerId, int followeeId) {}
    
    // follower unfollows followee, do nothing if the Id does not exist
    public void unfollow(int followerId, int followeeId) {}
}
```

Here's a concrete example to help you understand how the APIs are used:

```java
Twitter twitter = new Twitter();

twitter.postTweet(1, 5);
// user 1 posts a new tweet 5

twitter.getNewsFeed(1);
// return [5], because you follow yourself

twitter.follow(1, 2);
// user 1 follows user 2

twitter.postTweet(2, 6);
// user 2 posts a new tweet (id = 6)

twitter.getNewsFeed(1);
// return [6, 5]
// explanation: user 1 follows themselves and user 2, so return their recent tweets
// and 6 must come before 5, because 6 was posted more recently

twitter.unfollow(1, 2);
// user 1 unfollows user 2

twitter.getNewsFeed(1);
// return [5]
```



This scenario is very common in real life. Take WeChat Moments as an example. Say I've just added my crush on WeChat and then go refresh my Moments feed. Her posts will show up in my feed, sorted by time along with the other posts. The only difference is that Twitter follows are one-way, while WeChat friends are like a two-way follow. Unless, of course, you've been blocked...

Most of these APIs are easy to implement. The hardest core feature should be `getNewsFeed`, because the returned result must be ordered by time, but the problem is that who a user follows changes dynamically. What do we do?

**This is where algorithms come in**: if we store each user's own tweets in a linked list, where each node stores the tweet `id` and a timestamp `time` (recording the posting time for comparison), and the linked list is ordered by `time`, then if a user follows `k` users, we can use the algorithm for merging `k` sorted linked lists to merge them into an ordered list of tweets and get `getNewsFeed` right!

The specific algorithm will be explained in a moment. However, even if we've mastered the algorithm, how should we represent the user `user` and the tweet `tweet` in code so that the algorithm can be applied smoothly? **This involves some simple object-oriented design**. Let's design it step by step, from easy to hard.

## 2. Object-Oriented Design

Based on the analysis just now, we need a `User` class to store `user` information, and a `Tweet` class to store tweet information and also serve as a linked list node. So let's set up the overall framework first:





```java
class Twitter {
    private static int timestamp = 0;
    private static class Tweet {}
    private static class User {}

    // and the API methods
    public void postTweet(int userId, int tweetId) {}
    public List<Integer> getNewsFeed(int userId) {}
    public void follow(int followerId, int followeeId) {}
    public void unfollow(int followerId, int followeeId) {}
}
```



The reason for putting the `Tweet` and `User` classes inside the `Twitter` class is that the `Tweet` class must use a global timestamp `timestamp`, and the `User` class needs the `Tweet` class to record the tweets a user has sent, so they are both inner classes. For clarity and brevity, though, each inner class and API method will be implemented separately below.

### Implementing the Tweet Class

Based on the earlier analysis, the Tweet class is easy to implement: each Tweet instance needs to record its own tweetId and posting time, and as a linked list node, it needs a next pointer to the next node.





```java
class Tweet {
    private int id;
    private int time;
    private Tweet next;

    // takes the tweet content (id) and the posting time
    public Tweet(int id, int time) {
        this.id = id;
        this.time = time;
        this.next = null;
    }
}
```

![](https://labuladong.online/algo/images/design-twitter/tweet.jpg)



### Implementing the User Class

Thinking about the real scenario, the information a user needs to store includes the userId, the follow list, and the list of tweets the user has posted. The follow list should be stored in a set (Hash Set), because it can't contain duplicates and needs fast lookup. The tweet list should be stored in a linked list, to make ordered merging easy. Here's a diagram to help you understand:

![](https://labuladong.online/algo/images/design-twitter/user.jpg)

Besides that, according to object-oriented design principles, "follow", "unfollow" and "post" should be behaviors of User. Moreover, the follow list and tweet list are also stored in the User class, so we should also add the methods follow, unfollow and post to User:





```java
// static int timestamp = 0
class User {
    private int id;
    public Set<Integer> followed;
    // head node of the linked list of tweets posted by the user
    public Tweet head;

    public User(int userId) {
        followed = new HashSet<>();
        this.id = userId;
        this.head = null;
        // follow yourself
        follow(id);
    }

    public void follow(int userId) {
        followed.add(userId);
    }

    public void unfollow(int userId) {
        // you can't unfollow yourself
        if (userId != this.id)
            followed.remove(userId);
    }

    public void post(int tweetId) {
        Tweet twt = new Tweet(tweetId, timestamp);
        timestamp++;
        // insert the new tweet at the head of the linked list
        // the closer a tweet is to the front, the larger its time value
        twt.next = head;
        head = twt;
    }
}
```

###  Implementing the API Methods

```java
class Twitter {
    private static int timestamp = 0;
    private static class Tweet {...}
    private static class User {...}

    // we need a map from userId to the User object
    private HashMap<Integer, User> userMap = new HashMap<>();

    // user posts a tweet
    public void postTweet(int userId, int tweetId) {
        // create the userId if it does not exist
        if (!userMap.containsKey(userId))
            userMap.put(userId, new User(userId));
        User u = userMap.get(userId);
        u.post(tweetId);
    }
    
    // follower follows followee
    public void follow(int followerId, int followeeId) {
        // create the follower if it does not exist
		if(!userMap.containsKey(followerId)){
			User u = new User(followerId);
			userMap.put(followerId, u);
		}
        // create the followee if it does not exist
		if(!userMap.containsKey(followeeId)){
			User u = new User(followeeId);
			userMap.put(followeeId, u);
		}
		userMap.get(followerId).follow(followeeId);
    }
    
    // follower unfollows followee, do nothing if the Id does not exist
    public void unfollow(int followerId, int followeeId) {
        if (userMap.containsKey(followerId)) {
            User flwer = userMap.get(followerId);
            flwer.unfollow(followeeId);
        }
    }

    // return the ids of recent tweets from the people this user follows (including the user)
    // at most 10, and they must be in timeline order from newest to oldest
    public List<Integer> getNewsFeed(int userId) {
        // requires understanding the algorithm, see below
    }
}
```



## 3. Algorithm Design

The algorithm for merging k sorted linked lists needs a priority queue, a data structure that is the most important application of the binary heap. You can think of it as automatically sorting the inserted elements: unordered elements inserted into it are put in the correct position, and elements can be taken out in order from smallest to largest (or largest to smallest). For details, see [Implement a Priority Queue with a Binary Heap](https://labuladong.online/algo/data-structure-basic/binary-heap-implement/).





```python
PriorityQueue pq
# insert in random order
for i in {2,4,1,9,6}:
    pq.add(i)
while pq not empty:
    # take out the first (smallest) element each time
    print(pq.pop())

# ordered output: 1,2,4,6,9
```



With the support of this awesome data structure, we can easily implement this core feature. Note that we set the priority queue to sort by the `time` attribute in **descending order**, because a larger `time` means more recent, which should come first:





```java
class Twitter {
    // to save space, the code given above is omitted...

    public List<Integer> getNewsFeed(int userId) {
        List<Integer> res = new ArrayList<>();
        if (!userMap.containsKey(userId)) return res;
        // user Ids in the follow list
        Set<Integer> users = userMap.get(userId).followed;
        // automatically sorted by the time attribute from largest to smallest, with capacity equal to the size of users
        PriorityQueue<Tweet> pq = 
            new PriorityQueue<>(users.size(), (a, b)->(b.time - a.time));

        // first insert the head nodes of all linked lists into the priority queue
        for (int id : users) {
            Tweet twt = userMap.get(id).head;
            if (twt == null) continue;
            pq.add(twt);
        }

        while (!pq.isEmpty()) {
            // returning at most 10 is enough
            if (res.size() == 10) break;
            // pop the one with the largest time value (most recently posted)
            Tweet twt = pq.poll();
            res.add(twt.id);
            // insert the next Tweet for sorting
            if (twt.next != null) 
                pq.add(twt.next);
        }
        return res;
    }
}
```



Here's how the process works. Below is a GIF I made to describe the merging of the linked lists. Suppose there are three Tweet linked lists sorted by the time attribute in descending order. We merge them in descending order and add them to res. Note that the numbers in the linked list nodes in the figure are the time attribute, not the id attribute:

![](https://labuladong.online/algo/images/design-twitter/merge.gif)

And with that, an extremely simplified Twitter timeline feature is designed. For more problems on data structure design, see [Classic Data Structure Design Exercises](https://labuladong.online/algo/problem-set/ds-design/).







<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [[Practice] Classic Priority Queue Exercises](https://labuladong.online/algo/problem-set/binary-heap/)

</details><hr>





**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)