Not all files are created equal. Some are more important then others and needs to be protected (e.g. the file `/etc/passwd` that contains information about usercommands). Let's have a look at `/etc/passwd` to see how it is protected:

```bash
[mtop@albiorix ~]$ ls -l /etc/passwd
-rw-r--r-- 1 root root 10275 Oct 20 11:42 /etc/passwd
[mtop@albiorix ~]$ 
```

The first part of the output (`-rw-r--r-- 1`) indicates the permissions for this file. The output also tells us that the file is own by the user "root" (first occurrence of "root" in the output) and the group "root" (second occurrence)

The weird looking permission string holds the following informations:

This is a regular file
`**-**</style>rw-r--r-- 1` 


 