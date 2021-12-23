https://git-scm.com/ is a great place to learn Git. And Pro Git https://git-scm.com/book/en/v2 is a good reference book.  

Here are some notes about the usage of Git commands:  

**# Download for macOS:**  
`$ brew install git`  
Homebrew installs the stuff you need that Apple (or your Linux system) didn’t. https://brew.sh/  

**# Your Identity**  
The first thing you should do when you install Git is to set your user name and email address. This is important because every Git commit uses this information, and it’s immutably baked into the commits you start creating:  
`$ git config --global user.name "John Doe"`  
`$ git config --global user.email johndoe@example.com`  
Again, you need to do this only once if you pass the --global option, because then Git will always use that information for anything you do on that system. If you want to override this with a different name or email address for specific projects, you can run the command without the --global option when you’re in that project.

**# Checking Your Settings**  
If you want to check your configuration settings, you can use the git config --list command to list all the settings Git can find at that point:  
`$ git config --list`  
`user.name=John Doe`  
`user.email=johndoe@example.com`  
`color.status=auto`  
`color.branch=auto`  
`color.interactive=auto`  
`color.diff=auto`  
`...`  
You can also check what Git thinks a specific key’s value is by typing git config <key>:  
`$ git config user.name`  
`John Doe`

**Initializing a Repository in an Existing Directory**  
If you have a project directory that is currently not under version control and you want to start controlling it with Git, you first need to go to that project’s directory:  
`$ cd /Users/user/my_project`  
and type:  
`$ git init`  
This creates a new subdirectory named .git that contains all of your necessary repository files — a Git repository skeleton. At this point, nothing in your project is tracked yet.

**Cloning an Existing Repository**  
You clone a repository with git clone <url>. For example, if you want to clone the Git linkable library called libgit2, you can do so like this:  
`$ git clone https://github.com/libgit2/libgit2`  
That creates a directory named libgit2, initializes a .git directory inside it, pulls down all the data for that repository, and checks out a working copy of the latest version. If you go into the new libgit2 directory that was just created, you’ll see the project files in there, ready to be worked on or used.
If you want to clone the repository into a directory named something other than libgit2, you can specify the new directory name as an additional argument:  
`$ git clone https://github.com/libgit2/libgit2 mylibgit`  
That command does the same thing as the previous one, but the target directory is called mylibgit.

**Recording Changes to the Repository**  
https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository

**Undoing Things**  
https://git-scm.com/book/en/v2/Git-Basics-Undoing-Things

**Basic Branching and Merging**  
https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging

**Remote Branches**  
https://git-scm.com/book/en/v2/Git-Branching-Remote-Branches

**Rebasing**  
https://git-scm.com/book/en/v2/Git-Branching-Rebasing

**Stashing and Cleaning**  
https://git-scm.com/book/en/v2/Git-Tools-Stashing-and-Cleaning

**Reset Demystified**  
https://git-scm.com/book/en/v2/Git-Tools-Reset-Demystified

**Advanced Merging**  
https://git-scm.com/book/en/v2/Git-Tools-Advanced-Merging

**Generating Your SSH Public Key**  
https://git-scm.com/book/en/v2/Git-on-the-Server-Generating-Your-SSH-Public-Key