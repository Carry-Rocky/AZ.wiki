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

If you have a project directory that is currently not under version control and you want to start controlling it with Git, you first need to go to that project’s directory. If you’ve never done this, it looks a little different depending on which system you’re running:

`$ cd /Users/user/my_project`

and type:

`$ git init`

This creates a new subdirectory named .git that contains all of your necessary repository files — a Git repository skeleton. At this point, nothing in your project is tracked yet.