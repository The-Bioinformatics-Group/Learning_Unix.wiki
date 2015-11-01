Moving or copying files on a local machine or betweene remote servers is a skill well worth practicing and is an exercise that often causes difficulties in courses like this. But fear not, after you have finished this page you will be fully prepared to move any amount of data in any way you desire.

Most programs for copying files uses the following syntax:

`<Copy-program> <source> <destination>`

where `<Copy-program>` is the name of the program used for copying the data (e.g. `cp`, `scp`, `wget` and `rsync`), `<source>` is the file that should be copied, and `<destination>` is where the data should be copied. 

# cp

This is the standard command for copying files from one paft of a filesystem to another. Even thou you most likely already have used this command extentially, it is well worth checking out the manual pages for `cp` to leadn how to copy files recusively (`cp -R`) or how to preserve file attributes (`cp -p`).

# scp

This command is used for copying files between computers using an encrypted connection (scp = secure copy). The syntax is the same as for `cp` except that `<source>` and `<destination>` may contain a username and address of a remote computer. Concider this example:

```bash
topel@Slartibartfasts:~$ scp alignment.fst mtop@albiorix.bioenv.gu.se:.
```

Here I am copying the source file `alignment.fst` to the destination `mtop@albiorix.bioenv.gu.se:.`. Note the similarity to the username and address of Albiorix you used when connecting using ssh. One small but important difference is the characters `:.` at the end of the address. The string to the left of the `:` character is the address to the computer I am copying the file to, and everything on the left side is the [path](XXXXXXXXXXXXXXXXXXXXX) on the remote filesystem were I want to make the copy. Here, condenced to a single `.` representing my home directory, which his the first place I will end up when loging in to Albiorix.

# rsync

`scp` is a very powerfull and often used command for moving data between computers, but it suffers from one flaw that makes it unsutable for moving large files. If the transfere is interupted (which it is likely to be if large files are moved and/or the network is unstable), `scp` is unable to restart the transfere where it stoped, and will instead start from the beginning again. If you want to move large files it is then better to use the program `rsync` that only sends the differences between a set of files over the network. This also makes `rsync` a very usefull method for crating and updating backups of your data. The main part of your files will only be copied once, and only changes you make to the data will be copied next time you run `rsync`.

########### Exercise ################

Move the data to high_mem


# wget
Sometimes you need to download data from the web and there are several methods for doing this also. The most common method is to direct a regular web browser to a [URL](WIKIPEDIA) and the download starts automatically, of you have to save the content displayed manually (e.g. have a look at [this file](URL), and imagen the steps you need to take to download it to Albiorix). A simpler method is to usre the `wget` program like this:

```bash
[mtop@albiorix files]$ wget URL-XXXXXXXXXXXXXXXXXXXXXXXXX
```
