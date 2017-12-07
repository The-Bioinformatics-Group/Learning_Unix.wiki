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

It can be a little difficult to view the information in this format, and e.g. the difference between files a directories can be hard to see. To make the viewing easier, ad the option `-l` to the command above.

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
Now we cam move into that directory (making our current working directory) with the following command.

```bash
[mtop@albiorix ~]$ cd course/
[mtop@albiorix course]$
``` 
Notice that the prompt has changed to indicate the the current working directory now is `course`.
