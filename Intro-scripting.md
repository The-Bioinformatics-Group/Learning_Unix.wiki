# What is a script?
There are many programming languages that are used to create programs for the computer to execute. Usually the source code for the program needs to be _compiled_ (transformed into zeros and once that the computer can understand) before they can be used. But programs can also be written as simple text files with code that is compiled when executed, and these are called _scripts_. 

To make a script work you need an _interpreter_ for the script language. An example that most people have encountered is HTML (HyperText Markup Language) which is used for web pages. The interpreter is the web browser itself. That is why different browsers may display pages somewhat different. Below is a simple web page source code example in which you see different tags/codes for title, headline and text, all enclosed by "<  >", and you can see there are starting tags and ending tags, the latter have a '/' before the tag name. The first tag tells the web browser that this is an HTML file to be displayed:  

    <HTML>
       <HEAD>
          <TITLE>A Small Hello</TITLE> 
       </HEAD>
       <BODY>
            <H1>Hi</H1>
            <P>This is very minimal "hello world" HTML document.</P>
       </BODY>
    </HTML>

You can save this as a text file, call it `hello.html`, and then use "Open file" in a web browser to display it. Alternatively you can view the file with the command `firefox hello.html`.

When writing scripts for your own computer to execute, there are three main languages that are used within bioinformatics:

* shell scripts (bash scripts), file suffix is '*.sh'
* Perl scripts, file suffix is '*.pl'
* Python scripts, file suffix is '*.py'
* ... and of course, R scripts, suffix '*.R'

Linux/Unix systems usually have interpreters for these three languages installed by default, and all are free. 

Next we will see how to write bash scripts. 