---
layout: post
title: "Shell scripting"
date: 2015-01-17 20:00:00
categories: post
---

In the past 20 years or so I've used and played with different computers and operating systems, but for the last 10 years I've almost exclusively used a Mac, both at home, and at work when I can get away with it (and I have).[^1] 

The Mac is a great productiviy tool for my work-related tasks which include software development, application deployment, database management and those sort of things. One big reason the Mac is so productive to me is that the core of the Mac operating system, OS X, is POSIX-compliant and provides a [command-line interface][ref-cli], or CLI for short.  

The CLI is powered by a [Unix shell][ref-shell] that interprets the commands you enter and executes them. There are many different shell interpreters but the default one on OS X is [Bash][ref-bash]. 

Bash provides a lot of powerful features, but I've found that learning just a few simple commands and tricks can go a long way to becoming more productive, especially in automating repeated tasks. 
<!--more-->

## The Basics  

First of all, there are a lot of basic shell commands that are needed to do almost anything useful. Examples include: `ls`, `cp`, `mv`, `more`, `grep`, `tail`, `cat`, `echo`, `wc`, `sleep`.[^2] I will not describe these commands here but it's easy to find examples on the web, or read the documentation using the `man` command, e.g.:

    > man mv

Another useful functionality provided in the shell is "pipes", which is a method to provide the output of one command as the input to another command. This makes it possible to compose commands into more complex structures. A simple example: 

    > cat file.txt | grep "world" | wc -l 

The command above outputs the content of the file `file.txt` to `grep`, which matches lines containing the word "world". These matching lines are then provided as input to `wc` (short for "word count") which counts the lines (the `-l` flag tells `wc` to only count lines). So, the above command answers the question: How many lines in `file.txt` contain the word "world"? 

## Repetition 

It is often useful to execute the same command multiple times for different values. This facilitates automation and batch jobs. The simplest example is the for-loop, common from most programming languages. The command takes a variable name, and a list of entries to iterate over. The simplest example would be: 

    > for i in 1 2 3; do echo $i; done
    1
    2
    3

The variable name given is `i` and it can be referenced using `$i`. The list consist of the three numbers 1, 2, and 3. For each item in the list, we execute the command `echo $i`. As expected, the result is that the shell prints the numbers 1, 2, and 3. 

We can do something slighly more useful: 

    > for i in `ls *`; do echo $i; done

The above command is a complicated way of listing all files in the current directory. The result from the command `ls *` makes up the list we are looping over (notice the back ticks). Then each entry, i.e. each filename, is echoed back. 

There is also a `while` command that loops until a condition is no longer true. An exmaple would look like this: 

    i=1; while [ $i -lt 4 ]; do echo $i; i=$[$i+1]; done

## Processing Data 

There is another set of commands that are useful for processing data during batch operations. We start with `cut`. The `cut` command allows to parse out specific values from a (structured) line of text. Here is an example: 

    > echo "Hello terrible world" | cut -d " " -f 1,3 
    Hello world 

We specify that the delimiter is a space, and that we want the first and third fields (using the `-f` flag). `cut` can also find specific byte or character ranges. 

Another useful command is `read` which can assign variable names to fields in a line of text. 

    > read f1 f2 f3 <<< "Hello terrible world"; echo $f1 $f3
    Hello world 

The `<<<` operator indicates a "here string", which I will not go into here, but essentially it provides a way to specify input to the `read` command *inline*, directly in your script, without necessarily reading the contents from a file. The semi-colon here separtes two commands, executing the second after the first. 

Together, `cut` and `read` allow us to filter through data, and extract data into variables that we can reference in our scripts. Here is a contrived example: 

    > read f1 f2 <<< `echo "Hello terrible world" | cut -d " " -f 1,3`; echo $f1 $f2
    Hello world 

## Example: Images  

Let's put our knowledge to practise. [ImageMagick][ref-imagemagick] is a set of command-line tools for processing images. ImageMagick provides a tool called `identify` that shows details about a particular image. 

    > identify image1.png 
    image1.png PNG 240x135 240x135+0+0 8-bit sRGB 15.3KB 0.000u 0:00.009

We see the image name itself, the image type, the image dimensions and some other metadata, each piece of information separated by a space (good to know, right?). If we are only interested in the image name and the dimension we can do this: 

    > identify image1.png | cut -d " " -f 1,3 
    image1.png 240x135

Need to move things around? 

    > read image type dim <<< `identify image1.png | cut -d " " -f 1,2,3`; echo $type $image $dim
    PNG image1.png 240x135

If you have a directory full of images, you can do this: 

    > for i in `ls *.png`; do identify $i | cut -d " " -f 1,3; done
    image1.png 240x135
    image2.png 240x135

You can perhaps imagine how easy it is to batch-convert a folder full of images using the `convert` tool, also part of ImageMagick. 

Bonus example where we use `printf` to better format the output: 

    > for i in `ls *.png`; do read file size <<< `identify $i | cut -d " " -f 1,3`; printf "%20s, %s\n" "$file" "$size"; done
           image1.png, 240x135
           image2.png, 240x135

### Example: Database

HERE 

    mysql -e "SELECT id,count FROM \`minerva-v085\`.job" > file.txt

### Approach 1: 

    unset IFS
    while read i; do echo $i; done < file.txt 
    while read i; do read id count <<< $i; echo "indexing: $id; count: $count"; done < file.txt

### Approach 2: 

    IFS=$'\n'; for i in `cat file.txt`; do echo $i; done
    IFS=$'\n'; for i in `cat file.txt`; do unset IFS; read -r id count <<< "$i"; echo "indexing: $id, count: $count"; done

### Combined

    mysql -e "SELECT id,count FROM \`minerva-v085\`.job" | while read i; do read id count <<< $i; echo "indexing: $id; count: $count"; done < file.txt


[^1]: Most recently I've stuck with the 13" MacBook Pro, which is a great choice for a lot of situations. 
[^2]: It is also very useful to know a text editor that can be run in the shell, rather than needed a windowing server to display the interface. This is in particular useful in cloud infrastructures and in any kind of remote login scenario where this might be the only option. My current recommendation is [Vim][ref-vim]. 

[ref-cli]: http://en.wikipedia.org/wiki/Command-line_interface "Command-line Interface"
[ref-shell]: http://en.wikipedia.org/wiki/Unix_shell "Unix shell"
[ref-bash]: http://en.wikipedia.org/wiki/Bash_(Unix_shell) "BASH"
[ref-vim]: http://en.wikipedia.org/wiki/Vim "Vim"
[ref-imagemagick]: http://TODO "ImageMagick"
