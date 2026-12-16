# What Are Processes, Threads and File Descriptors in Linux



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



**-----------**

When it comes to processes, probably the most common interview question is the relationship between threads and processes. Here is the answer first: **in Linux, there is almost no difference between processes and threads**.

A process in Linux is just a data structure. Once you understand it, you can understand how file descriptors, redirection, and pipe commands work under the hood. Finally, we will look from the operating system's perspective at why threads and processes are said to be basically the same.

### 1. What Is a Process

First, in abstract terms, our computer is this thing:

![](https://labuladong.online/algo/images/linuxProcess/1.jpg)

The large rectangle represents the computer's **memory space**, and the small rectangles in it represent **processes**. The circle at the lower left represents the **disk**, and the shape at the lower right represents some **input/output devices**, such as the mouse, keyboard, and monitor. Also note that the memory space is divided into two parts: the upper half represents **user space**, and the lower half represents **kernel space**.

User space holds the resources that user processes need. For example, if you create an array in your program code, this array surely lives in user space. Kernel space holds the system resources that kernel processes need to load, and users are generally not allowed to access these resources. But note that some user processes share some kernel space resources, such as some dynamic link libraries.

Suppose we write a hello program in C and compile it to get an executable file. Running it on the command line prints hello world, and then the program exits. At the operating system level, a new process is created, this process reads our compiled executable file into memory, runs it, and finally exits.

**The executable program you compiled is just a file**, not a process. The executable file must be loaded into memory and wrapped into a process before it can really run. Processes are created by the operating system, and each process has its own inherent attributes, such as the process ID (PID), process state, open files, and so on. After the process is created, it reads in your program, and only then does the system execute your program.

So how does the operating system create a process? **To the operating system, a process is just a data structure**. Let's look directly at the Linux source code:

```cpp
struct task_struct {
	// process state
	long			  state;
	// virtual memory struct
	struct mm_struct  *mm;
	// process ID
	pid_t			  pid;
	// pointer to the parent process
	struct task_struct __rcu  *parent;
	// list of child processes
	struct list_head		children;
	// pointer to the file system information
	struct fs_struct		*fs;
	// an array containing pointers to the files opened by this process
	struct files_struct		*files;
};
```

 `task_struct` is how the Linux kernel describes a process, and it can also be called the "process descriptor". The source code is rather complex, so I have excerpted only a small part that is fairly common.

The interesting ones are the `mm` pointer and the `files` pointer. `mm` points to the process's virtual memory, which is where resources and the executable file are loaded. The `files` pointer points to an array that holds pointers to all the files opened by this process.

### 2. What Is a File Descriptor

Let's start with `files`, which is an array of file pointers. Generally, a process reads input from `files[0]`, writes output to `files[1]`, and writes error messages to `files[2]`.

For example, from our point of view, the `printf` function in C prints characters to the command line, but from the process's point of view, it writes data to `files[1]`. Similarly, the `scanf` function is the process trying to read data from the file `files[0]`.

**When each process is created, the first three entries of `files` are filled with default values, pointing to the standard input stream, the standard output stream, and the standard error stream respectively. What we usually call a "file descriptor" is the index into this array of file pointers**. So by default, among a program's file descriptors, 0 is input, 1 is output, and 2 is error.
 
We can redraw the picture:

![](https://labuladong.online/algo/images/linuxProcess/2.jpg)

For an ordinary computer, the input stream is the keyboard, the output stream is the monitor, and the error stream is also the monitor, so now this process has three lines connected to the kernel. Because hardware is managed by the kernel, our process needs to use "system calls" to have the kernel process access hardware resources.

> [!NOTE]
> Don't forget that in Linux everything is abstracted as a file. Devices are files too, and can be read and written.

If our program needs other resources, such as opening a file for reading and writing, that is also simple. Make a system call to have the kernel open the file, and the file will be put in the 4th position of `files`:

![](https://labuladong.online/algo/images/linuxProcess/3.jpg)

Once you understand this principle, **input redirection** is easy to understand. When the program wants to read data, it reads from `files[0]`, so we only need to point `files[0]` to a file, and the program will read data from this file instead of from the keyboard:

```shell
$ command < file.txt
```

![](https://labuladong.online/algo/images/linuxProcess/5.jpg)

Similarly, **output redirection** points `files[1]` to a file, so the program's output will be written to this file instead of to the monitor:

```shell
$ command > file.txt
```

![](https://labuladong.online/algo/images/linuxProcess/4.jpg)

Error redirection works the same way, so I won't go into it again.

**Pipes** actually work on the same idea. The output stream of one process and the input stream of another process are connected by a "pipe", and data passes through it. I have to say this design idea is really beautiful:

```shell
$ cmd1 | cmd2 | cmd3
```

![](https://labuladong.online/algo/images/linuxProcess/6.jpg)

By now you can probably see how brilliant the design idea "everything is a file in Linux" is. Whether it is a device, another process, a socket, or a real file, they can all be read and written, and they are all put into one simple `files` array. A process accesses the corresponding resource through a simple file descriptor and leaves the details to the operating system. This is effective decoupling, elegant and efficient.

### 3. What Is a Thread

First, it should be clear that multiprocessing and multithreading are both forms of concurrency, and both can improve processor utilization. So the key now is the difference between multithreading and multiprocessing.

Why do we say that threads and processes are basically the same in Linux? Because from the Linux kernel's perspective, threads and processes are not treated differently.

We know that the system call `fork()` can create a child process, and the function `pthread()` can create a thread. **But whether thread or process, both are represented by the `task_struct` structure. The only difference is which data regions are shared**.

In other words, a thread looks no different from a process, except that some of the thread's data regions are shared with its parent process, while a child process gets a copy rather than sharing. For example, the `mm` structure and the `files` structure are both shared in threads. I'll draw two pictures and you will understand:

![](https://labuladong.online/algo/images/linuxProcess/7.jpg)

![](https://labuladong.online/algo/images/linuxProcess/8.jpg)

So our multithreaded programs need to use locks to prevent multiple threads from writing data to the same region at the same time, otherwise the data may be corrupted.

Then you may ask, **since processes and threads are so similar, and multiple processes don't share data, so there is no data corruption problem, why is multithreading much more common than multiprocessing**?

Because in reality, concurrency with shared data is more common. For example, ten people each withdraw ten yuan from one account at the same time. What we want is for the balance of this shared account to decrease correctly by one hundred yuan, not for each person to get a copy of the account, with each copy decreasing by ten yuan.

Of course, it must be noted that only Linux treats threads as processes that share data and gives them no special treatment. Many other operating systems treat threads and processes differently, and threads have their own specific data structures. I personally think this is less clean than the Linux design and increases the complexity of the system.

In Linux, creating threads and creating processes are both very efficient. For the problem of copying memory regions when creating a process, Linux uses the copy-on-write optimization strategy, which means it doesn't really copy the parent process's memory space, but waits until a write operation is needed before copying. **So in Linux, creating a process and creating a thread are both very fast**.



<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Pitfalls of Linux Pipes](https://labuladong.online/zh/fullstack/linux/pipeline/)
 - [Linux Shell Tips](https://labuladong.online/zh/fullstack/linux/shell/)

</details><hr>





**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)