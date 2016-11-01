In this exercise you'll be using some of the tools we have been talking about during the day and make a personal copy of the data that will be used in some of the coming exercise.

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

Now, start copying the files using `rsync`:

```bash
[mtop@compute-0-8 mtop]$ rsync -hav /state/partition2/quiim_data/ .
sending incremental file list
./
OSDJunDec2012Map.txt
OSDJunDec2012Map_corrected.txt
0_raw_data/
0_raw_data/OSDJUNDec2012_R1.fastq
...
```

The file transfer will take some time so you can now continue with the rest of the exercises. Make sure you return to your `rsync` process to check the progress. When it has finished, **make sure** you run the command `rsync -hav /state/partition2/quiim_data/ .` again to confirm that all files have been copied correctly.

Another way to download data that are stored in an online repository, such as Github, is to "clone" the repository in a local folder. 
The data that we will use for the population genomic section of the course is stored on github,at https://github.com/DeWitP/Bioinformatic_Pipelines 
You can clone this whole repository by (while located in your personal user folder), typing:

`git clone git@github.com:DeWitP/Bioinformatic_Pipelines.git`