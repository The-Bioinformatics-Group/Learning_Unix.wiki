Using `grep` in combination with other commands can be a very powerful tool. Below, we will work through some exercises that will highlight the utility of these commands for working with large text files such as fastq files. 

### 1. `cat` can  be very useful in combination with `grep`.

Use `cat` piped together with `grep` to pull out all the identifier lines from the files FR32_ATCACG_before.fastq and FR82_GGCTAC_after.fastq and redirect them into a new file called “identifiers_combined.txt”

(The fastq files can be found [here](https://github.com/DeWitP/pipelines_2015/tree/master/RNA-Seq_materials/data). Download them using `wget`, then unpack them using `gunzip`)


### 2. After this, try to pull out all of the identifiers belonging to sample FR32 from identifiers_combined.txt, using the barcode sequence at the end of the identifier.

### 3. The FASTA sequence format is standard for regular sequence data. The format looks like this:

`>Identifier`

`ATATCATCAGAGAC… `
 
We want to convert our fastq files to one big FASTA file. 

a. Step one is to get rid of the quality score and “+” lines in the fastq files.

Hint: Using `grep`, you can print any number of lines after the line matching the argument. Use the manual page to find out how. 

b. Step two is to insert a > at the beginning of the identifier lines.

Hint: Finding and Replacing in the bash shell can be done using the `sed` command. The syntax for this command is as follows: 

`sed –i ‘s/[TEXT TO BE REPLACED]/[REPLACEMENT TEXT]/g’ FILENAME`


### 4. From all of the fastq files, pull out the reads containing the sequence ATTTTGCGC and, using an ASCII table from the Internet, make sure that the quality score of the last base of each read is more than 30 (99.9% probability to be correct, ASCII character number 64 for standard Illumina data). 
