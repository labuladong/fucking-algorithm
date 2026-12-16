# Understanding Session and Cookie in One Article



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



**-----------**

Everyone is probably familiar with cookies. For example, some websites ask you to log in again some time after you logged in. Or some people love playing with web crawlers, and sometimes a website just manages to block your crawler. These are all related to cookies. Once you understand how the server backend handles cookies and sessions, you can explain these things, and even exploit some loopholes to get endless freebies. Let me explain it bit by bit.

### 1. Introduction to Session and Cookie

Cookies exist because HTTP is a stateless protocol. In other words, the server can't remember you, so you might have to enter your account and password again every time you refresh a page. This is obviously unacceptable. A cookie is like a label the server sticks on you; every time you send another request to the server, the server can recognize you by the cookie.

To put it abstractly: **a cookie can be regarded as a "variable" of the form `name=value`, stored in the browser; a session can be understood as a data structure, in most cases a "map" (key-value pairs), stored on the server**.

Note that I said "a" cookie can be regarded as a variable, but the server can set multiple cookies at once. So sometimes people say cookies are "a set of" key-value pairs, which also makes sense.

Cookies can be set on the server side through the SetCookie field of HTTP. For example, here is a simple service I wrote in Go:

```go
func cookie(w http.ResponseWriter, r *http.Request) {
    // set two cookies 
	http.SetCookie(w, &http.Cookie{
		Name:       "name1",
		Value:      "value1",
	})

	http.SetCookie(w, &http.Cookie{
		Name:  "name2",
		Value: "value2",
	})
    // write a string to the web page
	fmt.Fprintln(w, "page content")
}
```

When the browser visits the corresponding URL, look at the details of this HTTP communication in the browser's developer tools, and you can see that the server's response issued two `SetCookie` commands:

![](https://labuladong.online/algo/images/session/1.png)

After that, the `Cookie` field in the browser's requests carries these two cookies:

![](https://labuladong.online/algo/images/session/2.png)

**The function of a cookie is really that simple: it's just a label the server puts on each client (browser)** so that the server can recognize it. Of course, HTTP has many other parameters for setting cookies, such as the expiration time, or making a cookie usable only under a specific path, and so on.

But the problem is that many websites today have complex features and involve a lot of data exchange. Take the shopping cart of an e-commerce site: it has a lot of information with a fairly complex structure, and that much information can't be passed through the simple cookie mechanism. Besides, the cookie field is stored in the HTTP header, so even if it could carry all this information, it would consume a lot of bandwidth and network resources.

Sessions can work with cookies to solve this problem. For example, a cookie stores a variable like `sessionID=xxxx`, and only this one cookie is sent to the server. The server then uses this ID to find the corresponding session. This session is a data structure that stores the user's detailed information, such as the shopping cart. With this information the server can return a web page customized for that user, which effectively solves the problem of tracking users.

**A session is a data structure designed by the website's developers, so it can carry all kinds of data**. As long as the client's cookie sends a unique session ID, the server can find the corresponding session and recognize the client.

Of course, since sessions are stored on the server, they certainly consume server resources. So a session generally has an expiration time, and the server generally checks for and deletes expired sessions regularly. If the user visits the server again later, they may have to log in again or the like; the server then creates a new session and sends the session ID to the client in the form of a cookie.

So, what are the practical benefits of knowing how cookies and sessions work? **Besides handling interviews, let me tell you a sneaky use: you can freeload on certain services**.

Some websites let you try their service for free the first time you use it, but after one use, they ask you to log in and pay to keep using it. And you find that the website seems to remember your computer by some means, so you can't freeload again unless you switch to another computer or another browser.

So here is the question: you weren't logged in during the trial, so how did the website's server remember you? The answer is obvious: the server must have set a cookie in your browser and created a corresponding session in the backend to record your state. Every time your browser visits the website, it obediently brings the cookie along. The server checks the session and knows that this browser has already used the free trial, so it must be made to log in and pay, and can't be allowed to keep freeloading.

Then if I stop the browser from sending the cookie and pretend to be a newbie trying it for the first time every time, can't I keep freeloading? The browser stores the website's cookies as files somewhere (different browsers are configured differently), and you can just find them and delete them. But for the Firefox and Chrome browsers, there are many extensions that can edit cookies directly. For example, in my Chrome browser I use an extension called EditThisCookie. This is their website:

![](https://labuladong.online/algo/images/session/3.png)

This kind of extension can read the browser's cookies for the current page, and after opening it you can edit and delete cookies at will. **Of course, freeloading once or twice now and then is okay, but I don't encourage doing it frequently. If you want to use a service regularly, please pay for it. Otherwise, the website can't make money and will have to drop the free trial**.

That's a brief introduction to cookies and sessions. Cookies are part of the HTTP protocol and not complicated, while sessions can be customized. So let's take a detailed look at the code architecture for implementing session management.

### 2. Implementing Session

The principle of sessions isn't hard, but implementing them takes quite some skill. It generally requires three components working together: the three classes (interfaces) `Manager`, `Provider`, and `Session`.

![](https://labuladong.online/algo/images/session/4.jpg)

1. The browser requests the web page resource at path `/content` from the server over HTTP. A Handler function on that path receives the request, parses the cookie in the HTTP header to get the sessionID stored in it, and then sends this ID to the `Manager`.

2. The `Manager` acts as a session manager. It mainly stores some configuration information, such as the lifetime of sessions and the name of the cookie. All the sessions are stored in a `Provider` inside the `Manager`. So the `Manager` passes the `sid` (sessionID) to the `Provider` and lets it find which session this ID corresponds to.

3. The `Provider` is just a container, most commonly a hash table that maps each `sid` to its session one by one. After receiving the `sid` passed by the `Manager`, it finds the session structure corresponding to the `sid`, i.e. the `Session` structure, and returns it.

4. The `Session` stores the user's specific information. The logic in the Handler function takes this information out, generates the user's HTML page, and returns it to the client.

You may ask: why make it so complicated? Couldn't we just create a hash table in the Handler function and store the mapping from `sid` to the `Session` structure?

**That's where the design skill comes in**. Let's talk about why it is split into `Manager`, `Provider`, and `Session`.

Let's start from `Session` at the bottom. Since a session is just key-value pairs, why not use a hash table directly instead of abstracting out such a data structure?

First, because the `Session` structure may store more than just a hash table. It can also store some auxiliary data, such as the `sid`, the number of visits, the expiration time, or the last access time, which makes it easier to implement algorithms like LRU and LFU.

Second, because sessions can be stored in different ways. If we use the hash table built into the programming language, the session data is stored in memory. If there is a lot of data, the program can easily crash, and once the program ends, all the session data is lost. So there are many ways to store sessions, such as storing them in the cache database Redis, or in MySQL, and so on.

Therefore, the `Session` structure provides a layer of abstraction that hides the differences between storage methods. It only needs to provide a set of common interfaces for manipulating key-value pairs:

```go
type Session interface {
    // set a key-value pair
    Set(key, val interface{})
    // get the value corresponding to key
    Get(key interface{}) interface{}
    // delete the key
    Delete(key interface{})
}
```

Now let's talk about why `Provider` is abstracted out. The `Provider` in our figure above is a hash table that saves the mapping from `sid` to `Session`, but in practice it will certainly be more complex. Don't we need to delete some sessions from time to time? Besides setting a lifetime, we can also adopt other strategies, such as the LRU cache eviction algorithm, in which case the `Provider` needs to use a data structure like a linked hash map internally to store sessions.

> [!TIP]
> For the secrets of the LRU algorithm, see the earlier article [LRU Algorithm Explained](https://labuladong.online/algo/data-structure/lru-cache/).

Therefore, the `Provider`, as a container, is there to hide the algorithm details and organize the mapping between `sid` and `Session` with reasonable data structures and algorithms. It only needs to implement the following methods to add, delete, look up, and update sessions:

```go
type Provider interface {
    // create and return a session
    SessionCreate(sid string) (Session, error)
    // delete a session
    SessionDestroy(sid string)
    // look up a session
    SessionRead(sid string) (Session, error)
    // update a session
    SessionUpdate(sid string)
    // reclaim expired sessions with an LRU-like algorithm
    SessionGC(maxLifeTime int64)
}
```

Finally, the `Manager`. Most of the actual work is delegated to `Session` and `Provider`, so the `Manager` is mainly a collection of parameters, such as the lifetime of sessions, the strategy for cleaning up expired sessions, and the available storage methods for sessions. The `Manager` hides the specific details of the operations, and we can configure the session mechanism flexibly through the `Manager`.

In summary, the main reason for splitting the session mechanism into several parts is decoupling, which allows customization. I have seen several session services implemented in Go on Github, and their source code is very simple. If you are interested, you can study them:

https://github.com/alexedwards/scs

https://github.com/astaxie/build-web-application-with-golang





**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)