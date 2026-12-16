# Linux Shell Tips You Must Know



![](https://labuladong.online/algo/images/souyisou1.png)

**Notice: To meet readers' needs, the website now offers a [Quick Course](https://labuladong.online/algo/intro/quick-learning-plan/). Take a look if you need it. Thank you all for your support~ I also recommend reading the articles on my [website](https://labuladong.online/algo/) for a better experience.**



**-----------**

I personally like using Linux a lot. Although the graphical interface of Windows is indeed better than that of Linux, its support for scripts is just too poor. At first I was a bit uncomfortable with the command line, but once I got familiar with it, I found that moving the mouse around and clicking is the real time waster...

**So for the Linux command line, this article doesn't introduce the usage of particular commands. Instead, it uses real scenarios to explain some details that easily confuse people and some small tips that can improve your efficiency**.

1. The difference between standard input and command arguments.

2. Commands running in the background all exit after you exit the terminal.

3. The difference between single-quoted and double-quoted strings.

4. Some commands give "command not found" when used with `sudo`.

5. Ways to avoid typing repeated file names, repeated paths, and repeated commands, plus some other small tips.

### 1. The Difference Between Standard Input and Arguments

This is surely the most confusing question. Specifically, people can't figure out when to use the pipe `|` and file redirection `>`, `<`, and when to use the variable symbol `$`.

For example, I have a shell script `connect.sh` that automatically connects to broadband, stored in my home directory:

```shell
$ where connect.sh
/home/fdl/bin/connect.sh
```

If I want to delete this script with as few keystrokes as possible, what should I do? I once tried this:

```shell
$ where connect.sh | rm
```

Actually, this is wrong. The correct way is:

```shell
$ rm $(where connect.sh)
```

The former tries to connect the result of `where` to the standard input of `rm`; the latter tries to pass the result in as a command-line argument.

**Standard input is what commands like `scanf` or `readline` read in programming languages, while arguments are the `args` character array passed into the program's `main` function**.

As mentioned in the earlier article [Linux File Descriptors](https://labuladong.online/zh/fullstack/linux/process/), pipes and redirection symbols feed data to the program as standard input, while `$(cmd)` reads the output of the `cmd` command and uses it as arguments.

Using the example above, the source code of the `rm` command certainly doesn't accept standard input; it accepts command-line arguments and deletes the corresponding files. By comparison, the `cat` command accepts both standard input and command-line arguments:

```shell
$ cat filename
...file text...

$ cat < filename
...file text...

$ echo 'hello world' | cat
hello world
```

**If a command can block the terminal, it accepts standard input; otherwise, it doesn't**. For example, if you just run the `cat` command without any arguments, the terminal will block, wait for you to type a string, and echo the same string back.

### 2. Running Programs in the Background

For example, you log in to a server remotely and run a Django web program:

```shell
$ python manager.py runserver 0.0.0.0
Listening on 0.0.0.0:8080...
```

Now you can test the Django service through the server's IP address, but the terminal is blocked at this point. It doesn't respond to anything you type unless you press Ctrl-C or Ctrl-/ to terminate the python process.

You can add an `&` after the command. This way the command line won't block and can respond to the commands you type afterward, but if you log out of the server, you can no longer access the web page.

If you want to still be able to access the web service after logging out of the server, you should write the command like this: `(cmd &)`:

```shell
$ (python manager.py runserver 0.0.0.0 &)
Listening on 0.0.0.0:8080...

$ logout
```

**The underlying principle is as follows**:

Every command-line terminal is a shell process, and the programs you run in this terminal are actually child processes forked from this shell process. Normally, the shell process blocks and waits for the child process to exit before accepting a new command from you. Adding `&` just makes the shell process stop blocking, so it can go on responding to your new commands. But in any case, if you close this shell terminal, all the child processes attached to it will exit.

Running a command like `(cmd &)`, on the other hand, hangs the `cmd` command under the `systemd` system daemon and takes `systemd` as its daddy. So when you exit the current terminal, the `cmd` command is not affected at all.

Similarly, another common way to run things in the background is this:

```shell
$ nohup some_cmd &
```

The `nohup` command works on a similar principle, but according to my tests, the `(cmd &)` form is more stable.

### 3. The Difference Between Single and Double Quotes

Different shells behave slightly differently, but one thing is certain: **for the symbols `$`, `(`, and `)`, strings in single quotes are not interpreted in any way, while strings in double quotes are**.

You can test the shell's behavior. The `set -x` command turns on command echoing in the shell, and by watching the echo you can see exactly what commands the shell is executing:

![](https://labuladong.online/algo/images/linuxshell/1.png)

As you can see, `echo $(cmd)` and `echo "$(cmd)"` give similar results, but there is still a difference. Look carefully: the result expanded inside double quotes automatically gets single quotes added, while the former does not.

**In other words, if the argument string read by `$` contains spaces, you should wrap it in double quotes, otherwise there will be an error**.

### 4. sudo Can't Find the Command

Sometimes a command that a normal user can use reports "command not found" after we add permissions with `sudo`:

```shell
$ connect.sh
network-manager: Permission denied

$ sudo connect.sh
sudo: command not found
```

The reason is that the script `connect.sh` exists only in this user's environment variables:

```shell
$ where connect.sh 
/home/fdl/bin/connect.sh
```

**When you use `sudo`, the system uses the permissions and environment variables specified for that user in the `/etc/sudoers` file**, and of course this script can't be found in the environment variable directories of `/etc/sudoers`.

The solution is to use the path of the script file, rather than just the script name:

```shell
$ sudo /home/fdl/bin/connect.sh
```

### 5. Typing Similar File Names Is Too Much Trouble

Strings separated by commas inside curly braces are expanded automatically. This is very useful; just look at the examples:

```shell
$ echo {one,two,three}file
onefile twofile threefile

$ echo {one,two,three}{1,2,3}
one1 one2 one3 two1 two2 two3 three1 three2 three3
```

You see, each item in the curly braces can be combined with the string after (or before) it. **Note that the curly braces and the commas inside them can't be separated by spaces, otherwise they will be treated as an ordinary string**.

What practical use does this trick have? The simplest and most useful one is expanding arguments for commands such as `cp`, `mv`, and `rm`:

```shell
$ cp /very/long/path/file{,.bak}
# make a copy of file called file.bak

$ rm file{1,3,5}.txt
# delete file1.txt file3.txt file5.txt

$ mv *.{c,cpp} src/
# move all files with the suffix .c or .cpp into the src folder
```

### 6. Typing Path Names Is Too Much Trouble

**Use `cd -` to return to the directory you were just in**. Let's look at an example:

```shell
$ pwd
/very/long/path
# go back to the home directory to take a look
$ cd
$ pwd
/home/labuladong
# then return to the previous directory
$ cd -
$ pwd
/very/long/path
```

**The special command `!$` is replaced with the last path of the previous command**. Let's look at an example:

```shell
# no execute permission
$ /usr/bin/script.sh
zsh: permission denied: /usr/bin/script.sh

$ chmod +x !$
chmod +x /usr/bin/script.sh
```

**The special command `!*` is replaced with all the file paths entered in the previous command**. Let's look at an example:

```shell
# created three script files
$ file script1.sh script2.sh script3.sh

# add execute permission to all of them
$ chmod +x !*
chmod +x script1.sh script2.sh script3.sh
```

**You can add your frequently used working directories to the environment variable `CDPATH`**. When the `cd` command can't find the file/directory you specified in the current directory, it automatically looks in the directories in `CDPATH`.

For example, I often go to the `/var/log` directory to look for logs, so I can run the following command:

```shell
$ export CDPATH='~:/var/log'
# the cd command will extend its search to the ~ directory and the /var/log directory

$ pwd
/home/labuladong/musics
$ cd mysql
cd /var/log/mysql
$ pwd
/var/log/mysql
$ cd my_pictures
cd /home/labuladong/my_pictures
```

This trick is really handy. It saves you from often writing out full path names, and saves quite a lot of time.

Note that the above is supported by bash. Other mainstream shells certainly also support extending the search directories of the `cd` command, but perhaps not by modifying the `CDPATH` variable. You can search for the specific setup yourself.

### 7. Typing Repeated Commands Is Too Much Trouble

**The special command `!!` is automatically replaced with the last command you used**:

```shell
$ apt install net-tools
E: Could not open lock file - open (13: Permission denied)

$ sudo !!
sudo apt install net-tools
[sudo] password for fdl:
```

Some commands are very long. What if you can't remember the exact arguments for the moment?

**In a bash terminal, you can use the `Ctrl+R` shortcut to search your command history in reverse**. It's called a reverse search because it searches for the most recently entered command.

For example, after pressing `Ctrl+R`, type `sudo`, and bash will find the most recent command containing `sudo`. Press Enter to run that command:

```shell
(reverse-i-search)`sudo': sudo apt install git
```

But this method has drawbacks. First, it seems only bash supports this feature; I use zsh as my shell, so I can't use it. Second, it can only find one (the most recent) command, so if I want to find some earlier command, there's no way to do it.

In this case, **the most common method is to use the `history` command together with a pipe and the `grep` command to find a command in the history**:

```shell
# filter out all history commands containing the word config
$ history | grep 'config'
 7352  ./configure
 7434  git config --global --unset https.proxy
 9609  ifconfig
 9985  clip -o | sed -z 's/\n/,\n/g' | clip
10433  cd ~/.config
```
All the shell commands you use are recorded, and the number in front shows which command it is. After finding the command you want to reuse, you don't need to copy and paste it. **Just use `!` + the number of the command you want to reuse to run it**.

Taking the example above, if I want to rerun the `git config` command, I can do this:

```shell
$ !7434
git config --global --unset https.proxy
# done running
```

I think `history` plus a pipe plus `grep` is still too much typing. You can write a function like this in your shell configuration file (`.bashrc`, `.zshrc`, etc.):

```shell
his()
{
    history | grep "$@"
}
```

This way you don't have to type so much; just `his 'some_keyword'` will search the command history.

I generally don't use bash as my terminal. I recommend a very handy shell called zsh, which is also the shell I use myself. It can also be extended with all kinds of plugins and is very nice to use. You can search for how to configure it yourself.

### Other Small Tips

**1. The `yes` command automatically types the character `y` to confirm**:

When we install some software, there may be interactive questions:

```shell
$ sudo apt install XXX
...
XXX will use 996 MB disk space, continue? [y/n]
```

Usually we just press y all the way through, but if we want to automate the installation of some software, this is annoying: it gets stuck at such interactive questions and has to be handled manually.

The `yes` command can help us:

```shell
$ yes | your_cmd
```

This way it will automatically answer `y` all the way through, without stopping for our input.

If you have read the earlier article [Linux File Descriptors](https://labuladong.online/zh/fullstack/linux/process/), you'll know that the principle is simple:

If you run the `yes` command on its own, you'll find that it just prints a whole lot of y characters. The pipe connects this output to the standard input of `your_cmd`. If `your_cmd` asks another boring question, it reads data from standard input and gets a y and a newline, which has the same effect as you typing y to confirm.

**2. The special variable `$?` records the return value of the last command**.

The Linux shell follows the convention of C: a return value of 0 means the program exited normally, and a non-zero value means it exited abnormally. Reading the return value of the last command doesn't seem useful in everyday command-line use, but if you want to write some shell scripts, knowing the return value is very useful.

**Here is a practical example**. In my Github repository fucking-algorithm, I need to add three footer links (previous, next, and table of contents) at the bottom of all the markdown files. Some articles already have the footer, but most don't.

To avoid adding it twice, I must know whether the footer has already been added to the bottom of an md file. This can be done with the `$?` variable together with the `grep` command:

```shell
#!/bin/bash
filename=$1
# check whether the end of the file contains the keyword
tail | grep 'next article' $filename
# grep returns 0 if it finds a match, and a non-zero value if it doesn't
[ $? -ne 0 ] && { add footer; }
```

**3. The special variable `$$` records the PID of the current process**.

You may not use this feature much in everyday use either, but it is also very useful when writing shell scripts. For example, you want to create temporary files in `/tmp`. Naming files has always been a real headache, so you can use the `$$` variable, which expands to the PID of the current process, as the temporary file name. PIDs are unique on a computer, so the name will never be repeated, and you don't need to remember the name of the temporary file either.

OK, that's all the tips for today. If you are interested in Linux, feel free to tap "Wow" and share this article. If the numbers look good, I'll write more next time.



<hr>
<details class="hint-container details">
<summary><strong>Articles that reference this article</strong></summary>

 - [Pitfalls of Linux Pipes](https://labuladong.online/zh/fullstack/linux/pipeline/)

</details><hr>





**＿＿＿＿＿＿＿＿＿＿＿＿＿**



![](https://labuladong.online/algo/images/souyisou2.png)