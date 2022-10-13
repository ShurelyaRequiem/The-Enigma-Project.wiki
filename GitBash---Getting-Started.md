## Source Control

Github is a developer's tool that holds the code and base assets among other things, allowing for easy and reliable collaboration efforts, and allows you to seamlessly clone and edit repositories, allowing for multiple users to change the innate program.

Gitbash is a software to commit and execute changes to Github, to download it, please click here. https://git-scm.com/downloads

There are several commands you want to do before committing your changes, in case you are new to this side of development. To start, you will want to copy the HTTPL of the Github Repository, shown under the Code drop down button in the <> Code tab.

What you first want to do is to execute this command; "git clone <HTTPL C&P>"
After its finished cloning, the next step is to do CD the directory and the files that lead to that cloned Repository.
If you're not sure on how to get to the file path, you can do LS, which will reveal the file names connected to the most recently CD'd file/folder.
Once you are inside the repository folder, you can do "LS -a" to reveal your files.

Once confirming that this is the correct repository folder, type in "git status" which will show all changes you've made to the base file.
After confirming these are the changes you wish to execute, type "git add *" which will add all changes you've made to the next commit.
After checking, type "git commit", and on the first line, type the title of the commit message, this is incredibly important for documentation purposes, to know what version of the files and what changes were made. After doing so, press ESC and type ":wq" to leave.

Finally after doing so, type in "git push" to push it to github. Refresh the github page just to make sure. 
## Recovery

Before starting to fix your broken or corrupted files, please log into GitBash and head into the directory of the Github Repository. To delete the directory and all the sub-directories and files that it contains, use the command rm -r followed by the name of the directory you want to delete, "rm -r "The-Enigma-Project". This will also delete the files from your computer, much like using File manager.

In the event that your files have been corrupted or that the current version is unable to be cloned and edited, please click on the rightmost button at the top of the Code Tab, it should look like an arrow going counter-clockwise around a clock. Here you can browse the History of all Github commits, and actions. At this point, you should go to the most recent commit you had no issues with and click "Browse this Repository at this point in the History". When not hovering over the button, it should look like a button like <>. This should allow the repository to only display the assets and code in the exact state it was during that point in time. Then you'd want to follow the steps as shown in "Github, Source Control." Well done, your files are no longer corrupted.

If you have any questions, please feel free to contact Yingtao Hana#2001 on Discord,