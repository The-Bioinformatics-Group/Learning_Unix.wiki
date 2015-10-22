# [Work in progress]
Sometimes you might wonder where a particular program is installed on the computer. Wouldn't it be great if there where a command that could **locate** any program on the system? Or something that could **find** a particular file in a subdirectory? You're in luck, there are actually programs that can do these things and in this exercise you will learn how to find fils, directories and programs. 


# Finding programs
When you type a command in your shell, the computer will start looking for a program with that name in the directories stored in the `PATH` variable (your path, for short). Return to the exercise about [your environment](https://github.com/The-Bioinformatics-Group/Learning_Unix/wiki/Your-environment) if you need to refresh your memory on environmental variables. While we are at it, let's have a look at what the `PATH` variable have in store:

```bash
[mtop@albiorix ~]$ echo $PATH
/home/mtop/bin:/opt/openmpi/bin:/usr/lib64/qt-3.3/bin:/usr/local/bin:/bin:/usr/bin:/usr/local/sbin:/usr/sbin:/sbin:/usr/local/bin:/opt/bio/ncbi/bin:/opt/bio/mpiblast/bin:/opt/bio/EMBOSS/bin:/opt/bio/clustalw/bin:/opt/bio/tcoffee/bin:/opt/bio/hmmer/bin:/opt/bio/phylip/exe:/opt/bio/mrbayes:/opt/bio/fasta:/opt/bio/glimmer/bin:/opt/bio/glimmer/scripts:/opt/bio/gromacs/bin:/opt/bio/gmap/bin:/opt/bio/tigr/bin:/opt/bio/autodocksuite/bin:/opt/bio/wgs/bin:/opt/eclipse:/opt/ganglia/bin:/opt/ganglia/sbin:/usr/java/latest/bin:/opt/maven/bin:/opt/pdsh/bin:/opt/rocks/bin:/opt/rocks/sbin:/opt/gridengine/bin/linux-x64:/home/mtop/bin:/usr/local/sge/userspecific:/usr/local/bin/wgs-8.1/Linux-amd64/bin:/usr/local/bin/amos-3.1.0/bin:/usr/local/bin:/usr/local/bin/prokka-1.11/bin:/usr/local/bin/barrnap-0.6/bin:/usr/local/sge/userspecific:/usr/local/bin/wgs-8.1/Linux-amd64/bin:/usr/local/bin/amos-3.1.0/bin
[mtop@albiorix ~]$
````

The output is a list of directories separated by colons (:). The computer will search each of them, in the order they occur, for a program with the name of the command typed and then run that program. This is what you'll see if no program with that name exists:

```bash
[mtop@albiorix ~]$ hello
-bash: hello: command not found
[mtop@albiorix ~]$ 
```

Sometimes a program is installed in many different locations in your path. You can find then using the command `whereis`:

```bash
[mtop@albiorix ~]$ whereis vim
vim: /usr/bin/vim /usr/local/bin/vim /usr/share/vim /usr/share/man/man1/vim.1.gz
[mtop@albiorix ~]$
```

In this example we're looking for the text editor `VIM` and found both the binary program (`/usr/bin/vim` and `/usr/local/bin/vim`) the source files (`/usr/share/vim`) and the manual pages (`/usr/share/man/man1/vim.1.gz`) for the program. Alright, so we have two binaries to chose from. Which one is first found when searching the directories in the `PATH` variable? Let's find out:

```bash
[mtop@albiorix ~]$ which vim
/usr/local/bin/vim
[mtop@albiorix ~]$
```

OK, so when typing `vim` in the shell it is the version of the program installed in `/usr/local/bin` that will be executed.

# Finding files
Finding a particular file in a subdirectory is just as easy as finding a program. In your home directory, do this:


#####
find -size 100k
https://www.linux.com/learn/tutorials/316404-10-tips-for-using-gnu-find
#####

 

### Commands that will be used
`whereis <program>` Will give you a list of locations for a particular program.

`locate <program, file or directory>` Usually gives a lot of output since it lists all files in directories with matching names.

`find -name <filename>` Finds files with the right name in subdirectories of your working directory.