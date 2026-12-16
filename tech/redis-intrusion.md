# Redis Intrusion



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



**-----------**

OK, I admit I used a clickbait title this time. How could someone as careful as me let a server get hacked?

Here's what happened. Yesterday I was chatting with a friend. He said he had a cloud server running a Redis database, and one day he suddenly found that **all the data was gone** from the database, leaving only one strange key-value pair, whose value looked like an RSA public key string. He thought he had deleted the database by mistake. Luckily there was no important data on his server, so he didn't pay it much attention.

After a heart-to-heart chat, I learned that he was running a rather old open source project that was no longer maintained, with an old version of Redis installed, and that he wasn't very skilled with Linux. I knew right away that his server had been compromised. It occurred to me that there may be quite a few people like this friend, who don't take operating system permissions, firewall settings and database protection seriously. So I'm writing this article for a brief look at why this happens and how to prevent it.

> [!NOTE]
> This technique no longer works, because newer versions of Redis have added protect mode, which improves security. We can only do a simple simulation locally, so don't go trying it out.

### What happened

This attack technique actually dates back to 2015. Back then, Redis's security protections were fairly weak, and the safety of the database relied entirely on operations staff configuring it properly. For a while, tens of thousands of Redis nodes around the world were attacked and showed the strange phenomenon above: all the data was wiped, leaving only one key called `crackit`, whose value was a string resembling an RSA public key.

It was later verified that the attackers used Redis's features for setting configuration dynamically and persisting data to write their own RSA public key to the file `/root/.ssh/authored_keys` on the attacked server. They could then use their private key to log in directly as the root user and break into the system.

The compromised servers had very poor security, specifically:

1. Redis was on the default port, which was accessible from the public internet.

2. Redis had no password set.

3. The Redis process was started by the root user.

Each of these points is fairly dangerous, and together they are truly fatal. Never mind someone writing a public key into your system; just connecting to your database and deleting it would be a big enough loss. So what exactly is the process? Below I'll give a simple demonstration on the local loopback address.

### Local demonstration

The default port Redis listens on is 6379. We set it to accept connections on the network interface 127.0.0.1, so I can certainly connect to Redis locally. This simulates the condition that "Redis is accessible from the public internet".

Now I'm an ordinary user named fdl, and I want to log in to the root user on my system with ssh. I need to enter root's password, which I don't know, so I can't log in.

Besides logging in with a password, you can also log in with an RSA key pair, but my public key must be stored in root's home directory, in `/root/.ssh/authored_keys`. We know that the permissions of the `/root` directory don't allow any other user to break in and read or write:

![](https://labuladong.online/algo/images/redis/1.png)

However, I find that I can actually access Redis directly:

![](https://labuladong.online/algo/images/redis/2.png)

If Redis is running as root, then by operating Redis I can make it write my public key into root's home directory. One of Redis's persistence methods is generating an RDB file, which contains the raw data.

With an evil smile, I first wipe all the data in Redis, then write my RSA public key into the database. The newlines added at the beginning and end are there to avoid damaging the public key string while the RDB file is generated:

![](https://labuladong.online/algo/images/redis/3.png)

Tell Redis to save the generated data file to the `authored_keys` file in `/root/.ssh/`:

![](https://labuladong.online/algo/images/redis/4.png)

Now root's home directory contains our RSA public key, and we can log in as root with the key pair:

![](https://labuladong.online/algo/images/redis/5.png)

Let's look at the public key we just wrote into root's home:

![](https://labuladong.online/algo/images/redis/6.png)

The garbled text is probably some encoding of the GDB file, but the public key in the middle was saved intact, and the ssh login program actually recognized this public key surrounded by garbage!

At this point, with root privileges, you can do whatever you want...

### Lessons learned

Although you basically won't suffer this kind of attack today (new versions of Redis are not open to the external network by default when there is no password), system security is something everyone should take seriously.

When we tinker with our own stuff on a low-spec cloud server, we generally don't bother to configure the firewall properly, and we leave the database without a password or set a simple one like admin or root, since there's no data on it anyway. This is definitely not a good habit.

Our computer systems are getting more and more refined, and every mature project is maintained by a group of the best people. Technically they should be just about unassailable, so the only place where things can go wrong is the people who use them.

For example, you often see someone's QQ account get stolen. I'm sure the thieves didn't go into Tencent's database to steal it. It must be that the QQ owner had poor security awareness and entered their account and password on some phishing site. I've hardly ever seen a WeChat account get stolen, perhaps because WeChat plays down password login and uses QR code login instead. This is probably a security consideration too, since WeChat has payment features.

For technical people, scams like this are easy to recognize by looking at the url or analyzing the network packets in the browser. But believe it or not, ordinary people really can't figure out how to tell a phishing site from an official one. Likewise, I really didn't expect that in 2020 there would still be people looking for this Redis vulnerability, and still people falling victim to it...

Back to using the Redis database. The official website clearly gives recommendations for security protection, which I'll briefly summarize:

1. Don't start Redis Server as the root user, always set a password, and don't make the password too short, otherwise it can easily be cracked by brute force.

2. Configure the server firewall and Redis's config file, and try not to expose Redis to the outside world.

3. Use the rename feature to disguise dangerous commands like flushall, to prevent someone from wiping the database and losing your data.





**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)