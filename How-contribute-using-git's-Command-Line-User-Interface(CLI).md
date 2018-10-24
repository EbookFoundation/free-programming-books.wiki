Github provides [github desktop app](https://desktop.github.com/) a GUI actually only for Windows and MacOS users but what about [*nix like](https://en.wikipedia.org/wiki/*nix) Os's(e.g. Linux) users? 
That page include 
* A guide for those users who can  (or want) use git only from [console(shell)](https://en.wikipedia.org/wiki/Shell_%28computing%29). After all git was born(and effectively is) as a Command Line Application and medium-experienced users can exploit all git's  powerful features  trough a console
* A tutorial on how to use git to collaborate your Open/free resources with us in free-programming-books
  

# Guide

## Installation
If you're a *nix user probably git is installed per default in your system if not for sure exist in your distribution's repository so use your distribution's package manager to install it flawlessly. 
For all other users git is available on all major platforms. Consult the official [Git Web](https://desktop.github.com/) site go to Downloads section and choose the package to download in function of your platform

## Configuration
Git comes with a long list of configuration options covering everything from your name to your favorite editor and merge tool. You can set options with 

1. the git config command, or 
1. by manually editing a file called _.gitconfig_ in your [home directory](https://en.wikipedia.org/wiki/Home_directory).

Some of the most common options are presented below.

### User Info
The first thing you’ll want to do with any new Git installation is introduce yourself.
Git records this information with your commits, and third-party services like GitHub use it to identify you.

>     git config --global user.name "John Smith"
>     git config --global user.email john@example.com

The _--global_ flag records options (at your home level) in _~/.gitconfig_, making it the default for all new repositories you create.
Omitting it lets you specify options on a per-repository basis(mean you can specify a different user name and or email for different repositories you create or use).

### Editor
Git’s command-line implementation relies on a text editor for most of its input.
You can force Git to use your editor-of-choice with the _core.editor_ option:

>      git config --global core.editor gvim 

make sure you use the correct parameters required for the specified editor(take a glance on the editor's web page) e.g. for [geany](https://en.wikipedia.org/wiki/Geany) a lightweight GUI text editor you must use _-imnst_ parameters otherwise geany when is called from git not stand open as it would but appears and disappears instantly 

>      git config --global core.editor=geany -imnst

### Aliases
By default, Git doesn’t come with any shortcuts, but you can add your own by aliasing commands.
If you’re coming from an [SVN](https://en.wikipedia.org/wiki/Apache_Subversion) background, you’ll appreciate the following bindings:

>     git config --global alias.st status
>     git config --global alias.ci commit
>     git config --global alias.co checkout
>     git config --global alias.br branch

[Here](https://gist.github.com/mwhite/6887990) you can find some more useful aliases.

Learn more by running the _git help config_ in your git [Bash](https://en.wikipedia.org/wiki/Bash_(Unix_shell)) prompt.

### Initializing Repositories
Git is designed to be as unobtrusive as possible. The only difference between a Git repository and an ordinary project folder is an extra _.git_ directory in the project root (not in every subfolder like SVN).
To turn an ordinary project folder into a full-fledged git repository move into the project folder and  run the following command:

>     git init 

in case we were out of the project directory the argument of _git init_ command should be a path to the repository (leaving it blank will use the current [working directory](https://en.wikipedia.org/wiki/Working_directory)) . After _git init_, you can use all of git’s wonderful version control features.

# Tutorial

Here are two main [collaborative development models](https://help.github.com/articles/about-collaborative-development-models/) we're using the more general _fork and pull_ collaboration model adopted from the majority of the [Open Source](https://en.wikipedia.org/wiki/Open-source_model) projects

## Getting Started

**Ogjective:** Create a free GitHoub account

The best way to get started with GitHub is to open your browser and jump right in. Open your
favorite browser and enter https://github.com/ to open the GitHub main page.
You can sign up for GitHub directly from the home page simply by filling in the requested user
name, email address, and password. The fields are dynamically validated, reporting any issues
as you type.

> Your user name(choose it carefully, see below) will be visible on your public repositories, so be sure to choose one that you don’t mind sharing with other people.

You will be able to change your user name from your profile screen, and GitHub will automatically update your repository information.

> However, if people have links to your old profile page, these will not be redirected to your new name, but rather return a 404 (not found) error. If you do change your user name, be sure to update any public profiles to reference the new name.

### Choosing your plan

Once you’ve filled in your account information, the next step is to choose a GitHub plan. The default plan is the Free plan. This plan allows you to create public repositories and to interact with other repositories as well. That's the plan we have to choose here.

However as you work with GitHub, you may want to use it for your internal or private development work. In this case, the paid plans are reasonably priced.

### Your dashboard

After entering basic account information and choosing a plan, you are taken to your personal
dashboard page. The GitHub Bootcamp banner across the top lets you use a wizard approach
to set up Git and your own repositories.

At this point, you have a GitHub account set up, and you are able to search GitHub, download
code (and other files), and interact with other user’s repositories. 

## Fork free-programming-books's central repository

**Ogjective:** Fork(copy) the central(original) repository to a repository having the same name in our GitHub account

Go to [Free Ebook Foundation](https://github.com/EbookFoundation)'s page click on [free-programming-books](https://github.com/EbookFoundation/free-programming-books)'s page and click on the _Fork_ button up right. 

As result GitHub's system has forked(copied an exact copy -at the fork time-) free-programming-books's (let's call it _central_ for further reference) repository to our GitHub's account. Now we can play on our forked repository without impact/harm the central repository

## Clone the central repository 

**Objective:** transfer our free-programming-books's forked(from the central repository) copy to our local disc. 

You can use either [https](https://en.wikipedia.org/wiki/HTTPS) or [ssh](https://en.wikipedia.org/wiki/Secure_Shell) protocols 

Go where you want to place your local copy and issue:
>** git clone https://github.com/EbookFoundation/free-programming-books.git **

or trough ssh

>** git clone git@github.com:EbookFoundation/free-programming-books.git**

That command create a clone(exact copy) of our forked copy of free-programming-books repository on our local disk mean transfer from our GitHub account the needed files create a new directory named free-programming-books in the place we choose and put the downloaded files into that directory. Also add in there a .git (hidden -because of dot-) directory that represent the very real git's repository of free-programming-books. The output of that command is:

> harrykar@harrysas:~/Desktop/test$ **git clone git@github.com:EbookFoundation/free-programming-books.git**

> Initialized empty Git repository in /home/harrykar/Desktop/test/free-programming-books/.git/

> remote: Enumerating objects: 24, done.

> remote: Counting objects: 100% (24/24), done.

> remote: Compressing objects: 100% (16/16), done.

> remote: Total 13016 (delta 8), reused 19 (delta 8), pack-reused 12992

> Receiving objects: 100% (13016/13016), 4.35 MiB | 97 KiB/s, done.

> Resolving deltas: 100% (7949/7949), done.


## Update our forked repository with a changed central repository

**Objective:** Synchronize our forked repository with the central repository (trough our local repository)

So far we've three repositories
1. Central(original) public repository belongs to EbookFoundation; now on we call it also _remote upstream_
1. Forked public repository belongs to one of us;  now on we call it also _remote origin_
1. Local private repository belongs to one of us 
 
The Central public repository is continuously updated from it's _Integrators_(people with special rights who's sole work is to investigate and finally integrate into the (Central) repository our(we're _Contributors_) proposals on open books). After we forked the central repository one second later probably our forked repository is out of date because of one or more changes(made from integrators) in the Central repository. 

Before we send our proposal on open books to the free-programming-books Central repository we've to be updated with the latest Central's repository status. In other words we must fetch the changes made meanwhile in the Central repository just in case someone else likely has already sent the very same proposal as us themselves 

How can we synchronize our outdated forked repository with the Central repository? We can do it trough our local repository. Let's see how:

Immediately after we did _git clone_ on our forked repository we have in our local repository one remote called(per default) origin:
 
> harrykar@harrysas:~/git_repos/free-programming-books$ **git remote -v**

> origin	git@github.com:harrykar/free-programming-books.git (fetch)

> origin	git@github.com:harrykar/free-programming-books.git (push)

Our aim now is to make a direct connection trough our local repository and our Central(Source) repository(remote upstream) in order to update our local repository to the latest status(changes) of our Central repository and after that update our forked repository(remote origin) with the contents of the (updated to the latest changes) local repository.

To do all that we first have to add to our local repository the reference to our Central(Source) repository(remote upstream):
> harrykar@harrysas:~/git_repos/free-programming-books$ **git remote add upstream** git@github.com:EbookFoundation/free-programming-books.git

now we have in our local repository other than remote origin(Forked repo) also remote upstream(Central repo)

> harrykar@harrysas:~/git_repos/free-programming-books$ **git remote -v**

> origin	git@github.com:harrykar/free-programming-books.git (fetch)

> origin	git@github.com:harrykar/free-programming-books.git (push

> upstream	git@github.com:EbookFoundation/free-programming-books.git (fetch)

> upstream	git@github.com:EbookFoundation/free-programming-books.git (push)

The same info is available also without the -v (verbose) flag 


> harrykar@harrysas:~/git_repos/free-programming-books$ **git remote**

> origin

> upstream 


The following command connect with our remote origin and shows us some info about origin(forked repo).


> harrykar@harrysas:~/git_repos/free-programming-books$ **git remote show origin**

> * remote origin

>   Fetch URL: git@github.com:harrykar/free-programming-books.git

>   Push  URL: git@github.com:harrykar/free-programming-books.git

>   HEAD branch: master

>   Remote branches:
>     close-2491                 tracked

>     deprecate-javascript-pages tracked

>     eshellman-patch-1          tracked

>     how-to                     tracked

>     master                     tracked

>     open-source-ecosystem      tracked

>     reformat-screan-pod-casts  tracked

>     remove-frameworks-pt-BR    tracked

>     requested-emails           tracked

>     standardize-wikibooks      tracked

>   Local branch configured for 'git pull':

>     master merges with remote master

>   Local ref configured for 'git push':

>     master pushes to master (local out of date)


The following command connect with our remote upstream  and shows us some info about upstream(Central repo).


> harrykar@harrysas:~/git_repos/free-programming-books$ **git remote show upstream**

> * remote upstream

>   Fetch URL: git@github.com:EbookFoundation/free-programming-books.git

>   Push  URL: git@github.com:EbookFoundation/free-programming-books.git

>   HEAD branch: master

>   Remote branches:

>     close-2491                 new (next fetch will store in remotes/upstream)

>     deprecate-javascript-pages new (next fetch will store in remotes/upstream)

>     eshellman-patch-1          new (next fetch will store in remotes/upstream)

>     how-to                     new (next fetch will store in remotes/upstream)

>     master                     new (next fetch will store in remotes/upstream)

>     open-source-ecosystem      new (next fetch will store in remotes/upstream)

>     reformat-screan-pod-casts  new (next fetch will store in remotes/upstream)

>     remove-frameworks-pt-BR    new (next fetch will store in remotes/upstream)

>     requested-emails           new (next fetch will store in remotes/upstream)

>     revert-3021-master         new (next fetch will store in remotes/upstream)

>     standardize-wikibooks      new (next fetch will store in remotes/upstream)

>   Local ref configured for 'git push':

>     master pushes to master (local out of date)


After the last two purely informational commands it's time to go operational the following command move us from e.g. our local collaborating(or whatever) branch to local master branch 


> harrykar@harrysas:~/git_repos/free-programming-books$ **git checkout master**

> Switched to branch 'master'


The following command fetch(download) the remote upstream(Central) repo into our local repo. Our local repository becomes a sort of concentration repo


> harrykar@harrysas:~/git_repos/free-programming-books$ **git fetch upstream**

> remote: Enumerating objects: 40, done.

> remote: Counting objects: 100% (40/40), done.

> remote: Compressing objects: 100% (16/16), done.

> remote: Total 44 (delta 27), reused 35 (delta 24), pack-reused 4

> Unpacking objects: 100% (44/44), done.

> From github.com:EbookFoundation/free-programming-books

>  * [new branch]      close-2491 -> upstream/close-2491

>  * [new branch]      deprecate-javascript-pages -> upstream/deprecate-javascript-pages

>  * [new branch]      eshellman-patch-1 -> upstream/eshellman-patch-1

>  * [new branch]      how-to     -> upstream/how-to

>  * [new branch]      master     -> upstream/master

>  * [new branch]      open-source-ecosystem -> upstream/open-source-ecosystem

>  * [new branch]      reformat-screan-pod-casts -> upstream/reformat-screan-pod-casts

>  * [new branch]      remove-frameworks-pt-BR -> upstream/remove-frameworks-pt-BR

>  * [new branch]      requested-emails -> upstream/requested-emails

>  * [new branch]      revert-3021-master -> upstream/revert-3021-master

>  * [new branch]      standardize-wikibooks -> upstream/standardize-wikibooks


The following command is an informational one: indicates us all(local and remotes) the branches that are contained in our local repo


> harrykar@harrysas:~/git_repos/free-programming-books$ **git branch -va**

>   harrykar                                    9ca0f12 issues:add in list #3009,#3010, correction blank in #3011

> * master                                      9ca0f12 issues:add in list #3009,#3010, correction blank in #3011

>   remotes/origin/HEAD                         -> origin/master

>   remotes/origin/close-2491                   5a1a911 add princeton algorithms

>   remotes/origin/deprecate-javascript-pages   6a461e9 deprecate the javascript frameworks pages

>   remotes/origin/eshellman-patch-1            20b37e4 remove js framework link

>   remotes/origin/how-to                       8e35929 add resource titles and delint

>   remotes/origin/master                       9ca0f12 issues:add in list #3009,#3010, correction blank in #3011

>   remotes/origin/open-source-ecosystem        66ad3ec Open source ecosystem

>   remotes/origin/reformat-screan-pod-casts    52c0239 trial and error

>   remotes/origin/remove-frameworks-pt-BR      0b66ec3 move js resources into books or casts as appropriate

>   remotes/origin/requested-emails             6f25b36 remove dead link

>   remotes/origin/standardize-wikibooks        5047c7f Merge branch 'master' into standardize-wikibooks

>   remotes/upstream/close-2491                 5a1a911 add princeton algorithms

>   remotes/upstream/deprecate-javascript-pages 6a461e9 deprecate the javascript frameworks pages

>   remotes/upstream/eshellman-patch-1          20b37e4 remove js framework link

>   remotes/upstream/how-to                     8e35929 add resource titles and delint

>   remotes/upstream/master                     f50175e Revert 3021 master (#3025)

>   remotes/upstream/open-source-ecosystem      66ad3ec Open source ecosystem

>   remotes/upstream/reformat-screan-pod-casts  52c0239 trial and error

>   remotes/upstream/remove-frameworks-pt-BR    0b66ec3 move js resources into books or casts as appropriate

>   remotes/upstream/requested-emails           6f25b36 remove dead link

>   remotes/upstream/revert-3021-master         eaadb3a remove space, readd javajavajava

>   remotes/upstream/standardize-wikibooks      5047c7f Merge branch 'master' into standardize-wikibooks


Time to incorporate the Central(source) repository's changes to our local repository. Notice that in the earlier step (_git fetch_) we had simply  downloaded but not incorporated the Central's repo changes in our local repo
After that operation the two repos are synchronized. Make sure you're in master branch (_git status_)

> harrykar@harrysas:~/Desktop/test/free-programming-books$ **git status **

> '#' On branch master

> nothing to commit (working directory clean)


Notice here one can use _merge_ or _rebase_ command. I use rebase that time because of the more linear history. To recap the following command rebase(integrate) the upstream's(Central) master onto our local master branch

> harrykar@harrysas:~/git_repos/free-programming-books$ **git rebase upstream/master**

> First, rewinding head to replay your work on top of it...

> Applying: issues:add in list #3009,#3010, correction blank in #3011

> Using index info to reconstruct a base tree...

> Falling back to patching base and 3-way merge...

> Auto-merging free-programming-books.md


Now miss only one final step and we're done mean the updating circle is closed: update our forked remote origin repository(that reside into our GitHub account as we know) from our (just updated) local repo


> $ **git push -f origin master**

> Counting objects: 26, done.

> Delta compression using up to 2 threads.

> Compressing objects: 100% (22/22), done.

> Writing objects: 100% (22/22), 3.14 KiB, done.

> Total 22 (delta 16), reused 0 (delta 0)

> remote: Resolving deltas: 100% (16/16), completed with 4 local objects.

> To git@github.com:harrykar/free-programming-books.git


>     46876e2...6807a45 master -> master (forced update)


(to be continued...)