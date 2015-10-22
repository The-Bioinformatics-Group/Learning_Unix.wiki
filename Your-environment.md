A number of variables such as the name of your home directory, your username and the default text editor to use are stored in something called environmental variables on a Unix computer. To view these variables you use the command `env`.

```bash
[mtop@albiorix ~]$ env
PDSHROOT=/opt/pdsh
BIOROLL=/opt/bio
HOSTNAME=albiorix.bioenv.gu.se
TERM=xterm
SHELL=/bin/bash
ECLIPSE_HOME=/opt/eclipse
HISTSIZE=1000
HMMER_DB=/home/mtop/bio/hmmer/db
USER=mtop
PWD=/home/mtop
...
[mtop@albiorix ~]$
```

Here we see, for example, that my username is `mtop` and the computer I'm loged into is `albiorix.bioenv.gu.se` (HOSTNAME). We can also retrieve values for specific variables like this:

```bash
[mtop@albiorix ~]$ echo $SHELL
/bin/bash
[mtop@albiorix ~]$
```

`SHELL` is the name of the environmental variable, and `$SHELL` 