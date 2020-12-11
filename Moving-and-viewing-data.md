Moving or copying files on a local machine or between remote servers is a skill well worth practicing.

Many programs for copying files use the following syntax:

`<Copy-program> <source> <destination>`

where `<Copy-program>` is the name of the program used for copying the data (e.g. `cp`, `scp`, `wget` or `rsync`), `<source>` is the file that should be copied, and `<destination>` is where the data should be copied to. 

# cp

This is the standard command for copying files from one part of a filesystem to another. Even though you have most likely used this command before, it is worth checking out the [manual pages](https://github.com/The-Bioinformatics-Group/Learning_Unix/wiki/The-most-important-command-to-learn) for `cp` to learn how to copy files recursively (`cp -R`) or how to preserve file attributes (`cp -p`).

# wget
Downloading data from the web can be done using several different programs. The most common method is to direct a regular web browser to a [URL](https://en.wikipedia.org/wiki/Uniform_Resource_Locator) - from there, the download either starts automatically, or you have to save the content displayed manually. This can sometimes be a complicated procedure and a simpler method is to use the `wget` program, which will download the file to your working directory in a single step. Here is an example:

```bash
[mtop@albiorix files]$ wget --no-check-certificate https://raw.githubusercontent.com/DeWitP/Bioinformatic_Pipelines/master/sequences.fasta
```