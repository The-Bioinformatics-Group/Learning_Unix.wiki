After you have loged in to a computer, your current working directory will be your home directory. Look at your prompt to figure out your user name, the name of the computer you are loged into and your location in the file system.

```bash
[mtop@albiorix ~]$
```
In this example, user `mtop` is loged into a computer called `Albiorix` and the current working directory is `~`, which is a shorter name for your home directory.

We can now list the files in the home directory using the command `ls` like this.

```bash
[mtop@albiorix ~]$ ls
bin  Desktop  ncbi
[mtop@albiorix ~]$
````

It can be a little difficult to view the information in this format, and e.g. the difference between files a directories can be hard to see. To make the viewing easier, add the option `-l` to the command above.

```bash
[mtop@albiorix ~]$ ls -l
total 12
drwxr-xr-x 2 mtop diatom 4096 Dec  7 08:23 bin
drwxr-xr-x 2 mtop diatom 4096 Dec  7 08:24 Desktop
drwxr-xr-x 2 mtop diatom 4096 Dec  7 08:23 ncbi
```

The meaning of the additional information was presented during the lecture earlier today but ask for help if you would like a more in depth explanation.

We can also add the option `-a` to see if there are any 'hidden' files in this directory.

```bash
[mtop@albiorix ~]$ ls -la
total 28
drwxr-xr-x  5 mtop diatom  4096 Dec  7 08:24 .
drwxr-xr-x 30 mtop diatom 12288 Dec  7 08:23 ..
drwxr-xr-x  2 mtop diatom  4096 Dec  7 08:23 bin
drwxr-xr-x  2 mtop diatom  4096 Dec  7 08:24 Desktop
drwxr-xr-x  2 mtop diatom  4096 Dec  7 08:23 ncbi
```

Two more files where found. The `.` is a shortcut that represents the current working directory (where you are located in the file system), and the `..` is a shortcut for the parent directory (one level up in the file system).  

Let's create a new directory.

```bash
[mtop@albiorix ~]$ mkdir course
[mtop@albiorix ~]$ ls -l
total 16
drwxr-xr-x 2 mtop diatom 4096 Dec  7 08:23 bin
drwxr-xr-x 2 mtop diatom 4096 Dec  7 08:52 course
drwxr-xr-x 2 mtop diatom 4096 Dec  7 08:24 Desktop
drwxr-xr-x 2 mtop diatom 4096 Dec  7 08:23 ncbi
```
Now we can move into that directory (making it our current working directory) with the following command.

```bash
[mtop@albiorix ~]$ cd course/
[mtop@albiorix course]$
``` 
Notice that the prompt has changed to indicate the the current working directory now is `course`.
For the purpose of this exercise we will create a few empty files to practice on.

```bash
[mtop@albiorix course]$ touch file1.txt
[mtop@albiorix course]$ touch file2.txt
[mtop@albiorix course]$ ls -l
total 0
-rw-r--r-- 1 mtop diatom 0 Dec  7 09:10 file1.txt
-rw-r--r-- 1 mtop diatom 0 Dec  7 09:12 file2.txt
```
We can create several directories at the same time by providing two or more directory names to `mkdir`.

```bash
[mtop@albiorix course]$ mkdir data scripts
[mtop@albiorix course]$ ls -l
total 4
drwxr-xr-x 2 mtop diatom 4096 Dec  7 09:14 data
-rw-r--r-- 1 mtop diatom    0 Dec  7 09:10 file1.txt
-rw-r--r-- 1 mtop diatom    0 Dec  7 09:12 file2.txt
drwxr-xr-x 2 mtop diatom 4096 Dec  7 09:14 scripts
``` 


We can move files around using the command `mv`. The following command will move `file1.txt` into the directory `data`.

```bash
[mtop@albiorix course]$ mv file1.txt data
[mtop@albiorix course]$ ls -l
total 4
drwxr-xr-x 2 mtop diatom 4096 Dec  7 09:15 data
-rw-r--r-- 1 mtop diatom    0 Dec  7 09:12 file2.txt
drwxr-xr-x 2 mtop diatom 4096 Dec  7 09:14 scripts
```
We can also have a look at the files in other directories then the current working directory. The following command will list the files inside the directory `data`.

```bash
[mtop@albiorix course]$ ls -l data/
total 0
-rw-r--r-- 1 mtop diatom 0 Dec  7 09:10 file1.txt
```

The command `mv` can also be used for renaming files like this.

```bash
[mtop@albiorix course]$ mv file2.txt new.txt
[mtop@albiorix course]$ ls -l
total 4
drwxr-xr-x 2 mtop diatom 4096 Dec  7 09:15 data
-rw-r--r-- 1 mtop diatom    0 Dec  7 09:12 new.txt
drwxr-xr-x 2 mtop diatom 4096 Dec  7 09:14 scripts
``` 
Empty directories can be removed like this:

```bash
[mtop@albiorix course]$ rmdir scripts/
[mtop@albiorix course]$ ls -l
total 4
drwxr-xr-x 2 mtop diatom 4096 Dec  7 09:15 data
-rw-r--r-- 1 mtop diatom    0 Dec  7 09:12 new.txt
```

Directories that contains files or other directories can not be removed using `rmdir`. Instead the command `rm` with the options `-r` (recursively remove) has to be used. Always be careful when removing files, and make sure you are not accidentally removing data you want to keep.

```bash
[mtop@albiorix course]$ rm -r data/
[mtop@albiorix course]$ ls -l
total 0
-rw-r--r-- 1 mtop diatom 0 Dec  7 09:12 new.txt
[mtop@albiorix course]$
```

