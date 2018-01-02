TOC
* R environment
* Workspace and working directory
* Scripts (using them, saving them, loading them)
* Help files
* Comments

## R environment

## Workspace and working directory

### Working directory
When importing or exporting data into R, it needs to know where to find files on your computer, this is called the working directory. Any thing that you want to import/export outside your working directory needs the entire pathway specified, or you need to change the working directory first.

```R
# To print your current working directory
getwd()

# To change your working directory
setwd("/Users/Lucy/RWorkshop2017")
```

### Workspace

Your workspace is the collection of all the variables you've defined.  You can easily see what those are in R Studio's "Environment" window.  You have the option to save all your variables using `save.image()` or specific objects using `save()`.  Remember, unless you tell it otherwise, anything you save will go into your current working directory.


### Exercise

1. Make a folder somewhere on your computer for this workshop.

2. Set that folder as your working directory.

## Scripts (using them, saving them, loading them)
A script is a series of commands that is executed by R to achieve author's goals.
* In R, scripts are saved as .R files
* You can open and save them like any other file on your computer
* You can access other scripts within a script by using the `source()` command
* You can add comments, text in your script that R will not run, using a #

### Running your script

There are two ways to run lines of script you've written: using the "run" button in the menu or pressing Ctrl+Enter (Cmd+Enter). If nothing is highlighted, doing either action will automatically run only the line of code your cursor is on. You can also highlight any amount of code and it will run only what is highlighted.

### ANNOTATE, ANNOTATE, ANNOTATE

> Your biggest collaborator is you six months ago, and you no longer answer emails.

You will learn the hard way that you can never annotate your code enough.  No matter how much you think you will remember what you wrote, you will never remember it as well as you did the moment you wrote it - so save yourself some time and leave comments that make it easier for you and others to reproduce your work.

You can add comments using the `#` symbol.  R does not run anything in a line that comes after at least one pound symbol.

```R
# By starting a line with a, #, R treats it as a comment and will ignore the text
# This is the method for making notes to yourself or other users of the script

# run me:
2 + 2 # will all this text mess up R's arithmetic?

```

## Scripting best practices
Scripts are the foundation of R, and you want them to be interpretable to yourself and others. This will make your results easily reproducible and interpretable. Like any language, it is important to learn the "grammar" and establish good habits early.

Google's R style guide is a good place to start, but there are also other blogs and websites to give you tips.
[https://google.github.io/styleguide/Rguide.xml](https://google.github.io/styleguide/Rguide.xml)

**Commenting Guidelines**
Comment your code. Entire commented lines should begin with # and one space.
Short comments can be placed after code preceded by two spaces, #, and then one space.
Again, comment your code. This is essential to remember what a script does, especially when you have not used it in a year and to make your scripts interpretable to other people.

### Comments
### Help files / stackoverflow