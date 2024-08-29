<a name="readme-top"></a>

# Lab 2: Search and Report
Introduction

Lab 2 is an opportunity to use a select number of UNIX/Linux tools to search subdirectories, report the nature of files found and produce a summary report.
	There is a bit less hand-holding in this lab than in the previous lab. Refer back to the Lab 1 writeup if you have forgotten anything important.
Requirements

Your script shall be named srpt and be marked executable (Remember the chmod command from Lab 1?). Here is how you execute your script:

./srpt FOLDER

Example

    ./srpt ./testfolder

Your script shall inspect the file names of every file and directory in the folder represented by FOLDER and accumulate a count of each of the following file system objects:

    Every subdirectory (excluding FOLDER itself)

    Every file

    Every symbolic link

    Every file that is 365 days old or older (old files)

    Every file that is larger than 500,000 bytes (large files)

    Every graphics file (any file with suffix of .jpg, .gif or .bmp)

    Every temporary file (any file with a suffix of ".o")

    Every executable file (any file executable by the user)

    Total byte count of each file

Your srpt script shall produce a report in this format (note the exact spelling of the labels, the spacing and the commas in the numbers):

SearchReport host FOLDER date
Execution time nnn
Directories n,nnn,nnn
Files n,nnn,nnn
Sym links n,nnn,nnn
Old files n,nnn,nnn
Large files n,nnn,nnn
Graphics files n,nnn,nnn
Temporary files n,nnn,nnn
Executable files n,nnn,nnn
TotalFileSize n,nnn,nnn

	Verify the spelling of labels to the above numbers and watch capitalization. For example, Large Files is incorrect, Large files is correct.

Your srpt script should exit with return code 0 (zero) after producing its report unless the FOLDER was not specified on the commandline. If your script is executed without a FOLDER, issue this usage statement and exit with return code 1:

Usage: srpt FOLDER

Additional Requirements

You are free to use only the following Linux commandline programs: find (only once), date, mkdir, rm, rmdir, wc, cut, awk, printf, echo and exit. Using any other Linux programs may not be found on the Grading server. Please note the following:

    You may only make one pass over the files per execution of your script (meaning no multiple file system searches). The find command is the best utility to obtains all of the required information in a single execution of find. Search the Internet for examples on how to use find to search and count files of a given name or type and save that information in a temporary file.

    You may not modify any file or directory in the requested FOLDER. If you create any temporary files, do so only in a unique folder you create, in /tmp. Create a folder in /tmp with your Linux userID IN YOUR SCRIPT so that its name is unique.

    Example

        mkdir /tmp/$USER at the top of your script will create a folder named /tmp/dj45678 if your Linux userID happened to be dj45678. The $USER variable is always set to the current userID. Create all of your temporary files in this folder.

    At the end of your script, delete whatever folder you placed in /tmp folder with all of your temporary files. Be a good computer citizen, and do not expect that any files or folders in /tmp will still be there the next day. This is why it is called /tmp.

	Do not modify or delete the /tmp folder itself. /tmp is an absolutely critical resource used by the operating system as well as applications. Create a folder in /tmp and create files in this created folder, then delete this created folder at the end of your script.

    Do not "prompt" the user to enter any information. Supply only the name of the folder on the commandline.

    Use self-documenting variables to hold the counts.

    Format counts with commas for readability. Look up the printf command, which can output numbers with commas.

    Output the date in the report header as produced by the date utility. Use the BASH variable $HOSTNAME to print the hostname in the report header. Here is an example output from date:

    Thu Dec 25 07:00:00 MST 2014

    Execution time is calculated from invocation and ends just before printing the summary report.

    Use whitespace and indenting to make your script readable.

    Add comments to your script to document your logic.

	Do not use the sudo command in any script for any assignment in this class.
Hints

    Here is a partial example of some of the parameters you will need to pass to the find program. In this example, the entire find command is all on one line in your script and $1 is the first item on the commandline, the folder to search:


  

mkdir /tmp/$USER

find $1 \( -type f -fprintf /tmp/$USER/numberoffiles "\n" \) , \( -type d -fprintf /tmp/$USER/numberofdirectories "\n" \) , \( -type l -fprintf /tmp/$USER/numberoflinks "\n" \) , \( -type f -fprintf /tmp/$USER/sizeofallfiles "%s\n" \) , \( -type f \( -name '*.jpg' -o -name '*.bmp' -o -name '*.gif' \) -fprintf /tmp/$USER/numberofgraphicsfiles "\n" \) , \( -type f -mtime +365 -fprintf /tmp/$USER/numberofoldfiles "\n" \) , \( -type f -executable -fprintf /tmp/$USER/numberofexecutablefiles) "\n" \)


    Here is a partial example of how to calculate values from the files created by find.


  

fileCnt=$(wc -l /tmp/$USER/numberoffiles | cut -d' ' -f 1)

totalSize=$(awk '{tot=tot+$1} END {print tot}' /tmp/$USER/sizeofallfiles)


    Here is a partial example of how to print out the totals with commas in the numbers.


  

printf "SearchReport %s\n" $HOSTNAME
printf "Execution time %'d\n" $SECONDS
printf "Files %'d\n" $fileCnt
printf "TotalFileSize %'d\n" $totalSize


    The find command counts the topmost directory as one of the directories, which means your directory count will be too high by one and your Cucumber "directory count test" will fail. Here is one way to decrement a variable:


  

(( directoryCount-- ))


    Here is one way to check the number of parameters on the commandline and exit the script with a return code of 1 if needed:

if [ $# -ne 1 ]; then
    echo "Usage: srpt FOLDER"
    exit 1
fi

Clone your private repo on github.com

In the assignment module in Canvas, find the link to the Canvas page entitled "Clone your Lab 2 Repo", click on it and follow the instructions.
Use git to clone (download) a copy of your private repo to your local machine

To obtain a copy of your private repo, log into your Linux system and enter these commands:

 git clone https://github.com/cowancs3030<SEMESTER>/lab2-YOURGITHUBUSERNAME

 cd lab2-YOURGITHUBUSERNAME

Write and test srpt

Fire up your favorite text editor, and begin with your header:

#!/bin/bash
# (Your name)
# Lab 2 - Search and Report
# CS 3030 - Scripting Languages

(Add your great code here)

Be sure to save your script as srpt in the root folder of your repo.

    As you add features, test your script with a folder of file system objects, provided for your convenience, in repo https://github.com/tcowan/cs3030lab2testfiles.git. This example assumes you cloned this repo into your home directory.

	Do not clone https://github.com/tcowan/cs3030lab2testfiles.git into the same folder as your Lab 2 repo. You end up with a subproject if you git commit it. You don’t want that.

In the example below, I have cloned this repo into my home directory and my current working directory is lab2-tcowan, my repo for Lab 2:

Here is an EXAMPLE of what your script might produce (the date of course will be different).

./srpt ~/cs3030lab2testfiles/
SearchReport tedslinux /home/tedcowan/cs3030lab2testfiles/ Wed 01 Jun 2022 08:24:12 PM MDT

Execution time 0
Directories 48
Files 6,018
Sym links 1
Old files 0
Large files 5
Graphics files 8
Temporary files 4
Executable files 27
TotalFileSize 2,819,957

Depending on when you run your srpt script using the test files, the number of Old Files may change.

Your script must successfully complete scanning the bigfiles folder in 30 seconds or less.
Test your program using Cucumber

cucumber

	Cucumber for this lab generates a random set of file system objects to fully test your program.
Submit your assignment code for grading
	Remember, you must push your script in your private repo to github.com to receive any points, for all assignments in this course.

git add srpt
git commit -m"COMMIT MESSAGE"
git push origin master

Files created for this lab: srpt
Grading

Here is how you earn points for this assignment:
FEATURES 	POINTS

Must-Have Features

Script is named correctly and found in its proper place in your repo
	

10

Script is executable
	

10

Required Features

Report header is in the correct format
	

10

Execution time is reported in seconds
	

10

Execution time is always < 5 seconds
	

40

Directory count is correct
	

10

File count is correct
	

10

Sym link count is correct
	

10

Old file count is correct
	

10

Large file count is correct
	

10

Graphics file count is correct
	

10

Temporary file count is correct
	

10

Executable file count is correct
	

10

Total file size is correct
	

10

Exit code is zero for normal execution
	

10

Exit code is 1 if the FOLDER is not specified on the commandline
	

10

A “Usage” statement is printed if the FOLDER is not specified on the commandine
	

10

Grand Total
	

200

--------------------------------------------------------------------------------------------------------------------------
== We're Using GitHub Under Protest ==

This project is currently hosted on GitHub.  This is not ideal; GitHub is a
proprietary, trade-secret system that is not Free and Open Souce Software
(FOSS).  We are deeply concerned about using a proprietary system like GitHub
to develop our FOSS project. I have a [website](https://bellKevin.me) where the
project contributors are actively discussing how we can move away from GitHub
in the long term.  We urge you to read about the [Give up GitHub](https://GiveUpGitHub.org) campaign 
from [the Software Freedom Conservancy](https://sfconservancy.org) to understand some of the reasons why GitHub is not 
a good place to host FOSS projects.

If you are a contributor who personally has already quit using GitHub, please
email me at **bellKevin@pm.me** for how to send us contributions without
using GitHub directly.

Any use of this project's code by GitHub Copilot, past or present, is done
without our permission.  We do not consent to GitHub's use of this project's
code in Copilot.

![Logo of the GiveUpGitHub campaign](https://sfconservancy.org/img/GiveUpGitHub.png)

<p align="right">(<a href="#readme-top">back to top</a>)</p>
