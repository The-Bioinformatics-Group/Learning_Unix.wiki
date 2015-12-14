Sometimes you might wonder where a particular program is installed on the computer. Wouldn't it be great if there where a command that could **locate** any program on the system? Or something that could **find** a particular file in a subdirectory? You're in luck, there are actually programs that can do these things and in this exercise you will learn how to find programs, files and directories. 


# Finding programs
When you type a command in your shell, the computer will start looking for a program with that name in the directories stored in the `PATH` variable (the path for short). Return to the exercise about [your environment](https://github.com/The-Bioinformatics-Group/Learning_Unix/wiki/Your-environment) if you need to refresh your memory on environmental variables. While we are at it, let's have a look at what the `PATH` variable have in store:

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

This means that there is no program called `hello` located in any of the directories in the path. Such a program might be located somewhere else, but you shell can't find it right now.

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
Finding regular files and directories is just as easy as finding a program. On Albiorix, move over to the directory `/usr/local/files` to see if there are any PDF files located there (if you are working on your local machine or on another remote server you can instead move to e.g. the directory `/tmp` or `/`). 

```bash
[mtop@albiorix ~]$ cd /usr/local/files/
[mtop@albiorix files]$ 
```

Notice how the prompt (`[mtop@albiorix ~]$`) changed to indicate that you moved from your home directory `~` to a directory called `files`. Now, search for PDF files like this:

```bash
[mtop@albiorix files]$ find -name *.pdf
./Albiorix/Using_Albiorix_v.3.pdf
./species_trees_phylogenetics/Edwards_material/Proofs_Castillo_etal_BEST_Knowles_book.pdf
./species_trees_phylogenetics/Edwards_material/Using_Albiorix_v.2.pdf
./species_trees_phylogenetics/Edwards_material/Edwards_species_tree_labs_2014.pdf
./species_trees_phylogenetics/Polyploidy.pdf
./species_trees_phylogenetics/Degnan_material/DegnanHybrid.pdf
./species_trees_phylogenetics/Degnan_material/DegnanPopStructure.pdf
./species_trees_phylogenetics/Sagitov.pdf
./species_trees_phylogenetics/DISSECT/MSCSD.pdf
./species_trees_phylogenetics/DISSECT/DISSECT_tutorial.pdf
./species_trees_phylogenetics/DISSECT/Oxelman2014.pdf
./qiime/5_taxa/taxa_summary_plots/charts/oMHpiwkZf2lYAi1xbcUrEjpDtyRPp7_legend.pdf
./qiime/5_taxa/taxa_summary_plots/charts/280ZPmBAfOXPxfgoLDymAZU74p17Cb.pdf
./qiime/5_taxa/taxa_summary_plots/charts/nRCHSnqqqIXTZDWQlpRhuWHEfphjSq.pdf
./qiime/5_taxa/taxa_summary_plots/charts/PkgLOci6JrOxcKggjzebXyrrWfE8aR_legend.pdf
./qiime/5_taxa/taxa_summary_plots/charts/9hZk4E7fqd7mjryMjGoXkW7ju2DzIL.pdf
./qiime/5_taxa/taxa_summary_plots/charts/0TFaGMEZ14PpufbOpX4LpgtL1WFNaT_legend.pdf
./qiime/5_taxa/taxa_summary_plots/charts/yIrD4s6d2iuWlIMF5x50SKZbrQD1c1_legend.pdf
./qiime/5_taxa/taxa_summary_plots/charts/8DiJXXgTnQhEO8lbnEcTF7OfRz5d4U.pdf
./qiime/5_taxa/taxa_summary_plots/charts/ieM2igrfMQndi9anoPhpBT155Kheaw_legend.pdf
./qiime/5_taxa/taxa_summary_plots/charts/uNMBfZN00jWRJJBZnHTazIWpiGsufR_legend.pdf
./qiime/5_taxa/taxa_summary_plots/charts/oiKz5tDx4qix9hqppOiYIo2lBF1IDi_legend.pdf
./qiime/5_taxa/taxa_summary_plots/charts/rlDUdJ9OHZCwWg0QrCA4UzmKOI47tO.pdf
./qiime/5_taxa/taxa_summary_plots/charts/sot54ZOKZ8EJ4eIOA480lMGl2qr5f5_legend.pdf
./qiime/5_taxa/taxa_summary_plots/charts/z4MgL00dt1PkItiNz07rrG1xfzz6wl.pdf
./qiime/5_taxa/taxa_summary_plots/charts/JONXjtpqkkWf0uZdizMajkq06g07cL.pdf
./qiime/5_taxa/taxa_summary_plots/charts/pNh9HyiibMaWlHOzfK7QnmY2BXZ9n3.pdf
./qiime/5_taxa/taxa_summary_plots/charts/7IYRj6MR56qnG0c9KROJKupdtZlilC_legend.pdf
./qiime/5_taxa/taxa_summary_plots/charts/PHWpfrj9C7FpTULRZpHcKxdURmXZsN.pdf
./qiime/5_taxa/taxa_summary_plots/charts/TfAGdjXzIu62Sz1idOzPnkNgoyyPjE.pdf
./qiime/5_taxa/taxa_summary_plots/charts/DAYRtL7j0L40hjjr6jGnwfRE1yGFYG_legend.pdf
```

Note how we used the string `*.pdf` to indicate "files of any name that ends with .pdf". The character \* is a [wildcard character](https://en.wikipedia.org/wiki/Wildcard_character) that here represents "any number of any type of character". Each line contains the path to a PDF files in this directory (or a subdirectory). Also note that each path begins with the character `.`. This character has a special meaning in Unix and here represents the current working directory (e.g. `/usr/local/files`). 

You can have a look at one of the files like this:

```bash
[mtop@albiorix files]$ gnome-open Albiorix/Using_Albiorix_v.3.pdf
```
(Note: The command `gnome-terminal` can be exchanged for `open` if you run this exercise on a local file system using ModiXterm or MacOSX)   
In bioinformatics you'll often create very many, and very large files. These files may cause problems by filling up your filesystem and increasing you backup costs, so it is a good idea to keep an eye on them so that you can compress them or simply remove them after an analysis is finished. You can find files that are larger then, say, 100M like this ...

```bash
[mtop@albiorix files]$ find -size +100M
./outlier_practical/salto_RAD.tgz
./step2_done.zip
./MothurDBs/silva.bacteria/silva.bacteria.pcr.fasta
./MothurDBs/silva.bacteria/silva.bacteria.fasta
./qiime/3_split_libraries/seqs.qual
./qiime/3_split_libraries/seqs.fna
./qiime/0_raw_data/OSDJUNDec2012_R1.fastq.gz
./qiime/0_raw_data/OSDJUNDec2012_R2.fastq.gz
./qiime/0_raw_data/OSDJUNDec2012_bar.fastq.gz
./qiime/1_fastq-join_joined/fastqjoin.un1.fastq
./qiime/1_fastq-join_joined/fastqjoin.join.fastq
./qiime/1_fastq-join_joined/fastqjoin.join_barcodes.fastq
./qiime/1_fastq-join_joined/fastqjoin.un2.fastq
./sample_files_scripts.zip
[mtop@albiorix files]$ 
```

... and you'll find empty files like this:

```bash
[mtop@albiorix files]$ find -empty
./empty_file.txt
[mtop@albiorix files]$ 
```

You can read more about the find command [here.](https://www.linux.com/learn/tutorials/316404-10-tips-for-using-gnu-find)

# Find things fast
The find command can sometimes be a bit slow if you for example are searching directories with lots of files. There is a (sometimes) faster way of finding files called `locate`. The computer will on a regular basis go over all the files on the system and store their location in a database. Searching this database is much faster then searching the whole filesystem for a particular file. Here we try to locate a file called "beagle_optimiser":

```bash
[mtop@albiorix files]$ locate beagle_optimiser
/state/partition1/home/local/bin/beagle_optimiser
/state/partition1/home/local/git/beagle_optimiser
/state/partition1/home/local/git/beagle_optimiser/.git
/state/partition1/home/local/git/beagle_optimiser/README
/state/partition1/home/local/git/beagle_optimiser/beagle_optimiser
[mtop@albiorix files]$
```

Note how it also found the files `.git` and `README`. The reason for that is that they have the word "beagle_optimiser" in their path. The downside with the `locate` command is that it may take some time before a file is incorporated in the database, making this command less useful for newly created files. 