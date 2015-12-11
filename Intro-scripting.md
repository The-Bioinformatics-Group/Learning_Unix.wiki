# What is a script?
There are many programming languages that are used to create programs for the computer to execute. Usually the source code for the program needs to be _compiled_ before they can be used. But programs can also be written as simple text files to be executed directly without compiling, and these are called _scripts_. To make a script work you need an _interpreter_ for the script language. An example that most people have encountered is HTML (HyperText Markup Language) which is used for web pages. The interpreter is the web browser itself. That is why different browsers may display pages somewhat different. A simple web page source code example in which you see different tags/codes for title, headline and text, as you can see there are staring tags and ending tags, the latter have a '/' before the tag name:  

`    <HTML>`

       `<HEAD>`
    
      `<TITLE>`
    
         `A Small Hello `
    
    
      `</TITLE>`
   
    `</HEAD>`

    `<BODY>`
   
    `<H1>Hi</H1>`
   
    `<P>This is very minimal "hello world" HTML document.</P> `

    `</BODY>`

    `</HTML>`

When writing scripts for your own computer to execute, there are three main languages that are used within bioinformatics:

* shell scripts (bash scripts), file suffix is '*.sh'
* Perl scripts, file suffix is '*.pl'
* Python scripts, file suffix is '*.py'

Linux/Unix systems usually have interpreters for these three. 

Next we will see how to write bash scripts. 