# The Past and Present of Cryptographic Algorithms



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



**-----------**

When we talk about passwords, the first thing that comes to mind is the password of a login account. But from the point of view of cryptography, that doesn't count as a proper cipher at all.

Why not? Because an account password relies on concealment for its protection: the password is hidden in my head, you don't know it, so you can't log in to my account.

Cryptography, however, takes the view that "secret" information will be dug up sooner or later, so an encryption algorithm should not rely on "keeping things secret" to guarantee confidentiality. Instead, it should achieve this: even if you know the encryption algorithm, there is still nothing you can do. To put it in a more magical way, I tell you my password, and you still don't know my password.
 
The most mystical one is the Diffie-Hellman key exchange algorithm. I was amazed when I first saw it: two people call out a few numbers to each other right in front of you, and they end up with a shared secret that you cannot possibly compute. This algorithm is covered in detail below.

The cryptographic techniques discussed in this article mainly solve the problem of encryption and decryption in information transmission. We assume that the transmission process is insecure and all information is being eavesdropped on, so the sender has to encrypt the information, and the receiver, after getting it, must of course know how to decrypt it. Here is the interesting part: if you can let the receiver know how to decrypt, can't the eavesdropper learn how to decrypt as well?

Below, **we will introduce symmetric encryption algorithms, key exchange algorithms, asymmetric encryption algorithms, digital signatures, and public key certificates**, and see the bumpy road toward solving the problem of secure transmission.

### 1. Symmetric Encryption

A symmetric cipher is also called a shared-key cipher. As the name suggests, this kind of encryption uses the same key for both encryption and decryption.

For example, let me describe one of the simplest symmetric encryption methods. First, we know that any information can be represented as a sequence of 0/1 bits, and that XORing two identical bit sequences gives 0.

So we can generate a random bit sequence of the same length as the original information to use as the key, and XOR it with the original information to produce the ciphertext. Conversely, XORing the ciphertext with the same key once more recovers the original information.

This is a simple example, but it is a bit too simple and has many problems. For example, the key is exactly as long as the original information, so if the original information is large, the key is just as large. Besides, generating a large number of truly random bits is computationally expensive.

Of course, there are many more sophisticated and better symmetric encryption algorithms that solve these problems, such as the Rijndael algorithm, the Triple DES algorithm, and so on. **As algorithms they are unassailable: they have a huge key space, they basically cannot be cracked by brute force, and the encryption process is relatively fast**.

**However, the weak spot of every symmetric encryption algorithm is key distribution**. Encryption and decryption use the same key, so the sender must find a way to send the key to the receiver. If an eavesdropper is able to steal the ciphertext, they can surely steal the key too, and then even the most unassailable algorithm collapses on its own.

So next we introduce the two most common algorithms for solving the key distribution problem: the Diffie-Hellman key exchange algorithm and asymmetric encryption algorithms.

### 2. Key Exchange Algorithm

What we call a key is generally just a very large number, which the algorithm uses to encrypt and decrypt. The problem is that the channel is insecure, and all data sent out will be stolen. In other words, is there a way for two people to exchange a secret openly, in full view of everyone, and get the symmetric key safely into the receiver's hands?

The Diffie-Hellman key exchange algorithm can do this. **To be precise, the algorithm does not safely "hand" a secret to the other party. Instead, through some shared numbers, both parties each "generate" the same secret "in their minds", and this secret is one that a third-party eavesdropper cannot generate**.

Maybe this is the legendary meeting of minds.

The rules of this algorithm are not complicated. You could even find a friend and try sharing a secret. In a moment I'll sketch its basic flow. Before that, one point needs to be clear: **not every operation has an inverse operation**.

The simplest example is the familiar one-way hash function. Given a number `a` and a hash function `f`, you can quickly compute `f(a)`, but given `f(a)` and `f`, deducing `a` is basically impossible. The reason the key exchange algorithm looks so magical is that it makes use of this irreversible property.

Now let's see how the key exchange algorithm works. Following the naming convention, the two parties about to run the key exchange algorithm are called Alice and Bob, and let's call the bad guy on the network who tries to steal their communication Hack.

First, Alice and Bob negotiate two numbers `N` and `G` as generators. Of course, the eavesdropper Hack can steal the negotiation, so I draw these two numbers in the middle to show that all three parties know them:

![](https://labuladong.online/algo/images/cryptography/1.jpg)

Now Alice and Bob each think of a number **in their minds**; let's call them `A` and `B`:

![](https://labuladong.online/algo/images/cryptography/2.jpg)

Now Alice takes the number `A` in her mind and `G`, performs certain operations to get a number `AG`, and sends it to Bob. Bob takes the number `B` in his mind and `G`, performs the same operations to get a number `BG`, and sends it to Alice:

![](https://labuladong.online/algo/images/cryptography/3.jpg)

Now the situation looks like this:

![](https://labuladong.online/algo/images/cryptography/4.jpg)

Note that, similar to the hash function example just now, knowing `AG` and `G` does not let you work backward to find `A`. The same goes for `BG`.

Then Alice can use `BG` and her own `A` to get a number `ABG` through certain operations, and Bob can also use `AG` and his own `B` to get `ABG` through certain operations. This number is the secret shared by Alice and Bob.

As for Hack, he can steal `G`, `AG`, and `BG` during transmission, but because the computation is irreversible, there is no way for him to combine them into the number `ABG`.

![](https://labuladong.online/algo/images/cryptography/5.jpg)

That is the basic flow. There are some requirements on the specific values of the numbers, and the operations are easy to find on Baidu, so I won't write out the details here for lack of space.

With this algorithm, even with a third party eavesdropping, the two can compute a secret that nobody else can compute, use it as the key of a symmetric encryption algorithm, and start communicating with symmetric encryption.

Hack then thinks of another way to break this algorithm. Instead of eavesdropping on the data between Alice and Bob, he directly impersonates both Alice and Bob at the same time, which is what we call a "**man-in-the-middle attack**":

![](https://labuladong.online/algo/images/cryptography/6.jpg)

This way, neither party can notice that they are sharing a secret with Hack, and the consequence is that Hack can decrypt and even modify the data.

**So the key exchange algorithm does not completely solve the key distribution problem either. Its flaw is that it cannot verify the identity of the other party**. That's why the identity of the other party generally has to be verified before running the key exchange algorithm, for example with a digital signature.

### 3. Asymmetric Encryption

The idea of asymmetric encryption is: let's simply stop sneaking the key across. I separate the encryption key from the decryption key: the public key is used for encryption, and the private key is used for decryption. I only send the public key to the other party, they start sending me encrypted data, and I can decrypt it with the private key. As for the eavesdropper, getting the public key and the encrypted data is useless, because only the private key in my hands can decrypt it.

You can think of it this way: **the private key is the key, and the public key is the lock. I can make the lock public and let others lock up their data and send it to me, but the key must stay in my own hands for unlocking**. The common RSA algorithm is a typical asymmetric encryption algorithm. Its implementation is fairly complex, so I won't write about it; there is plenty of material online.

In practice, asymmetric encryption is much slower than symmetric encryption. So when transmitting large amounts of data, we generally don't encrypt the data directly with the public key. Instead, we encrypt the key of the symmetric encryption, send it to the other party, and then both parties use the symmetric encryption algorithm to transmit data.

Note that, like the Diffie-Hellman algorithm, **asymmetric encryption algorithms cannot determine the identities of the communicating parties either, and are still open to man-in-the-middle attacks**. For example, Hack intercepts the public key sent by Bob, then impersonates Bob and sends his own public key to Alice. The unsuspecting Alice will then encrypt her private data with Hack's public key, and Hack can decrypt and steal it with his private key.

So both the Diffie-Hellman algorithm and the RSA asymmetric encryption algorithm can solve the key distribution problem to some extent, and they share the same flaw. How do their use cases differ?

Put simply, you can tell from the basic principles of the two algorithms:

If the two parties have a symmetric encryption scheme, want to communicate in encrypted form, and can't let anyone else get the key, they can use the Diffie-Hellman algorithm to exchange keys.

If you want anyone to be able to encrypt information while only you can decrypt it, then use the RSA asymmetric encryption algorithm and publish your public key.

Next, let's try to solve the problem of authenticating the sender's identity.

### 4. Digital Signatures

We just said that in asymmetric encryption, the public key is published so that others can encrypt data and send it to you, and only the corresponding private key in your hands can decrypt the ciphertext. In fact, **the private key can also be used to encrypt data. For the RSA algorithm, data encrypted with the private key can only be decrypted with the public key**.

Digital signatures also use the properties of asymmetric keys, but completely reverse the process of public key encryption: **you still publish the public key, but you encrypt the data with your private key and then publish the encrypted data. That is a digital signature**.

You may ask: what's the use of this? The public key can decrypt what the private key encrypted, so isn't it pointless to encrypt it before sending it out?

Yes, but **the purpose of a digital signature was never to keep the data confidential. It is to prove your identity**, that is, to prove that the data was indeed sent by you.

Think about it: data encrypted with your private key can only be decrypted with your public key. So if a piece of encrypted data can be decrypted with your public key, doesn't that show that the data was published by you (the holder of the private key)?

Of course, the encrypted data is only a signature, and a signature should be sent together with the data. The specific process should be:

1. Bob generates a public key and a private key, then publishes the public key and keeps the private key to himself.

2. **He encrypts the data with the private key as a signature, and then publishes the data together with the signature**.

3. Alice receives the data and the signature and needs to check whether this data was sent by Bob. So she tries to decrypt the signature with the public key Bob published earlier, and compares the received data with the decrypted signature. If they are exactly the same, the data has not been tampered with and was indeed sent by Bob.

Why is Alice so sure? After all, the data and the signature are two separate parts, and either could be swapped out. The reasons are as follows:

1. If someone modified the data, then after decrypting the signature, Alice will find that the two don't match and notice that something is wrong.

2. If someone replaced the signature, then Alice will only get a string of garbage when decrypting it with Bob's public key, which obviously doesn't match the data.

3. Maybe someone tries to modify the data and then make a signature from the modified data, so that Alice's comparison finds no mismatch. But once the signature has been decrypted, it's impossible to generate Bob's signature again, because they don't have Bob's private key.

In summary, **a digital signature can authenticate the source of data to some extent**. I say "to some extent" because this approach is still open to man-in-the-middle attacks. Whenever a public key has to be published, the receiver may get a fake public key from the man in the middle and perform a wrong authentication. This problem just can't be avoided.

It's a bit laughable: a digital signature is a way to verify the other party's identity, but the precondition is that the other party's identity must be genuine... This seems to fall into an endless chicken-and-egg loop. **To determine the other party's identity, there must be a source of trust. Otherwise, no matter how many steps you add, you are only shifting the problem, not really solving it**.

### 5. Public Key Certificates

**A certificate is really just a public key + a signature, issued by a third-party certificate authority**. Bringing in a trusted third party is a feasible way to end the loop of trust.

The certificate authentication process is roughly as follows:

1. Bob goes to a trusted certificate authority to prove his real identity, and provides his public key.

2. Alice wants to communicate with Bob. She first requests Bob's public key from the certificate authority, and the authority sends Alice a certificate (Bob's public key plus the authority's own signature of that public key).

3. Alice checks the signature and confirms that the public key was indeed sent by this certificate authority and was not tampered with on the way.

4. Alice encrypts data with this public key and starts communicating with Bob.

![](https://labuladong.online/algo/images/cryptography/7.jpg)

> [!NOTE]
> The above is only for illustration. A certificate only needs to be installed once, and there is no need to request it from the certificate authority every time. Usually the server sends the certificate directly to the client, rather than the certificate authority.

Someone may ask: for Alice to verify the certificate through its digital signature, she must first have the authority's (authentication) public key. Doesn't that take us back to the endless loop from before?

The legitimate browsers we install all come with the certificates of legitimate certificate authorities (including their public keys) pre-stored, which are used to confirm the authorities' identities. So certificate authentication is trustworthy.

When Bob provides his public key to the authority, he has to provide a lot of personal information for identity verification. The process is fairly strict, so it can be considered reliable.

Once Alice has Bob's trusted public key, the communication between Alice and Bob is protected by encryption algorithms and is completely unassailable.

Most legitimate websites today use the HTTPS protocol, which adds an SSL/TLS security layer between the HTTP protocol and the TCP protocol. After your browser and the website's server complete the TCP handshake, the SSL layer also performs an SSL handshake to exchange security parameters, including the website's certificate, so that the browser can verify the site's identity. Once the SSL security layer has finished verification, all the content of the HTTP protocol above it is encrypted, which keeps the data transmission secure.

As a result, traditional man-in-the-middle attacks have almost no room left to survive, and attackers can only switch from exploiting technical flaws to swindling and cheating. In fact, this approach is even more effective. For example, I have found that **the browsers offered by many download sites not only contain a mess of navigation pages and bookmarked URLs, but also contain the certificates of some illegitimate certificate authorities. Anyone can apply for a certificate, and these illegitimate certificates may well create security risks**.

### 6. Final Summary

Symmetric encryption algorithms use the same key for encryption and decryption. They are hard to crack and fast to run, but they have the key distribution problem.

The Diffie-Hellman key exchange algorithm lets the two parties reach a "meeting of minds", which solves the key distribution problem to some extent. But it cannot verify the identities of the communicating parties, so it may suffer man-in-the-middle attacks.

Asymmetric encryption algorithms generate a pair of keys, separating the work of encryption from that of decryption.

As a classic asymmetric encryption algorithm, RSA has two uses. If used for encryption, you publish the public key for others to encrypt with, and only your own private key can decrypt, which guarantees the confidentiality of the data. If used for digital signatures, after publishing the public key, you encrypt data with the private key as a signature to prove that the data was sent by the holder of the private key. But in either case, a public key has to be published, so man-in-the-middle attacks cannot be avoided.

A public key certificate is a public key + a signature, issued by a trusted third-party certificate authority. Since legitimate browsers come with the public keys of trusted certificate authorities preinstalled, man-in-the-middle attacks can be effectively prevented.

The SSL/TLS security layer in the HTTPS protocol combines the encryption methods above, **so don't install unofficial browsers, and don't carelessly install certificates from unknown sources**.

Cryptography is only a small part of security. Even an HTTPS site certified by a legitimate authority is not necessarily trustworthy; it only means that its data transmission is secure. Technology can never truly protect you. The most important thing is to raise your own security awareness, stay alert, and handle sensitive data with care.





**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)