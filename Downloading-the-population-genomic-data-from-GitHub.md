In this exercise you'll be using some of the tools we have been talking about previously to make a personal copy of the data that will be used in the coming exercises.

Start by logging in to Albiorix in a new terminal window.

```bash
topel@Slartibartfasts:~$ ssh <USER>@albiorix.bioenv.gu.se
```
Exchange "<USER>" with your username on Albiorix. Also note that you will not need the `-X` or `-Y` flags this time.

Check the status of the queues:

```bash
[mtop@albiorix ~]$ qstat
queuename                      qtype resv/used/tot. load_avg arch          states
---------------------------------------------------------------------------------
high_mem@compute-0-8.local     BIP   0/10/64        6.63     linux-x64     
  16884 0.50500 snapp_ten_ tobias       r     10/28/2015 08:58:19     1        
  16888 0.50500 run_beast. tobias       r     10/28/2015 09:03:04     1        
  17019 0.54786 transrate_ mathias      r     11/01/2015 18:47:12     4        
  17020 0.54786 transrate_ mathias      r     11/01/2015 18:48:27     4        
---------------------------------------------------------------------------------
node0@compute-0-7.local        BIP   0/22/48        19.01    linux-x64     
  16756 0.50500 run_beast. tobias       r     10/23/2015 14:56:46     1        
  16808 0.50500 run_beast. tobias       r     10/26/2015 10:49:57     1        
...
```

Copying the files may take some time so it is a good idea to use a virtual screen:

```bash
[mtop@albiorix ~]$ screen
```

Logon to the "high_mem" server:

```bash
[mtop@albiorix ~]$ qlogin -q high_mem
Requested time [in hours]: 9
Your job 17033 ("QLOGIN") has been submitted
waiting for interactive job to be scheduled ...
Your interactive job 17033 has been successfully scheduled.
Establishing builtin session to host compute-0-8.local ...
[mtop@compute-0-8 ~]$ 
```

Move to the disk where you'll be running the analyses:

```bash
[mtop@compute-0-8 ~]$ cd /state/partition2/
[mtop@compute-0-8 partition2]$ 
```

Create a directory for your analyses and move into it:

```bash
[mtop@compute-0-8 partition2]$ mkdir $USER
[mtop@compute-0-8 partition2]$ cd $USER
[mtop@compute-0-8 mtop]$ 
``` 

Now, we will download all the course data and scripts from GitHub, by "cloning" the entire repository locally:

```bash
[mtop@compute-0-8 mtop]$ git clone git@github.com:DeWitP/Bioinformatic_Pipelines.git
Cloning into 'Bioinformatic_Pipelines'...
Permission denied (publickey).
fatal: The remote end hung up unexpectedly
```

We get an error message. This is because GitHub only allows you to clone repositories if you have a "key" that has a match stored in the repository. Fortunately, we do have a key, it is located in '/nobackup/data10/pierre/'. You can copy it to your personal storage of ssh keys by typing:
```bash
[mtop@compute-0-8 mtop]$ cp /nobackup/data10/pierre/id_rsa.pub ~/.ssh/
```

Now, we can try cloning the repository again, using the passphrase 'pipelines2016' when prompted for a password.

The download will take a little while, when it is done you can explore the subdirectories. There is one for the RAD exercises that we will do today, and one for the RNA-Seq exercises that we will work with on days 2 and 3. In each of these, there is a 'data' and a 'scripts' folder. We will be working in the 'data' folder and call the scripts from there.

Before we can work with the data files, however, we need to decompress them. The file extension .gz means that they have been compressed with the software gzip in order to save space. To decompress them with gunzip, type:

```bash
[mtop@compute-0-8 mtop]$ gunzip *.gz
```
 