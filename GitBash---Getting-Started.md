**## Source Control**
Github is a developer's tool that holds the code and base assets among other things, allowing for easy and reliable collaboration efforts, and allows you to seamlessly clone and edit repositories, allowing for multiple users to change the innate program.

Gitbash is a software to commit and execute changes to Github, to download it, please click here. https://git-scm.com/downloads

There are several commands you want to do before committing your changes, in case you are new to this side of development.

What you first want to do is to execute this command; "git clone <Repo Name>"
After its finished cloning, the next step is to do CD the directory and the files that lead to that cloned Repository.
If you're not sure on how to get to the file path, you can do LS, which will reveal the file names connected to the most recently CD'd file/folder.
Once you are inside the repository folder, you can do "LS -a" to reveal your files.

Once confirming that this is the correct repository folder, type in "git status" which will show all changes you've made to the base file.
After confirming these are the changes you wish to execute, type "git add *" which will add all changes you've made to the next commit.
After checking, type "git commit", and on the first line, type the title of the commit message, this is incredibly important for documentation purposes, to know what version of the files and what changes were made. After doing so, press ESC and type ":wq" to leave.

Finally after doing so, type in "git push" to push it to github. Refresh the github page just to make sure. If you have any questions, please contact Yingtao Hana#2001 on Discord.