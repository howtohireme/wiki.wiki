Clean Git workflow
===============

Setup your name and email

    git config --global user.name "Your Name Comes Here"
    git config --global user.email you@yourdomain.example.com


Setup your shell to display the current branch or event install `zsh`, `oh-my-zsh` and enable its `git` plugin.
All following examples assume that you use `oh-my-zsh`.

Work on tickets
===================

After accepting ticket you should create a branch for it (don't commit directly to master!) 
named `<ticket number>-<title>`, e.g. `22-messages` or `73-votes`

    $ gco master 
    $ gco -b 22-messages

After this command, you are located at the separate branch, which is equal to master at the moment.
All job should be done in this branch.
When you have done something useful, you should commit it.

    $ gc -am "(#22) feature is done"
    $ ggpush

If `ggpush` returns an error, then most probably your local branch is outdated (someone has changed the remote branch), to resolve that you should update your local branch.
  
    $ gup
    $ ggpush

Syncronization with master
======================

Every time when you start work, of before leaving you should update your branch.
  
    $ gcm
    $ gup
    $ gco my_branch
    $ g rebase master

if you have some conflicts - you should fix them.

rebase master and conflicts
===========================

git rebase is required for keeping your local branch up to date. 
Lots of people may work on the same application, so if you don't update your branch, it becomes outdated.
You may get conflicts when you try to update. To fix them follow the next steps:

get the latest data from the server:
    
    $ gup

run rebase:

    $ g rebase master

and got a conflict at some file

open this file in the editor, and look for the following text

    <<<<<<< HEAD
    client
    =======
    upstream
    >>>>>>> d918d23958841041e2f75b9cbfafc93e9a9a1321

modify it to have only `client` or `upstream`,  everything like `<<<<<HEAD` and `>>> some hash` should be removed, 
fix all conflicts in such way and save changes to file

run command:
  
    $ ga filename_with_conflicts

proceed the rebase with help of:

    $ g rebase --continue

you may receive some more conflicts, fix them, and run again

... 

repeat that until you fix all conflicts

After synchronization with the master, you *should* do:

    $ ggpush --force-with-lease

You may also get some conflicts when you get the latest changes from the server via `gup`.
They can be fixed in the same way:

    $ gup
    ... conflict
    $ vim file_with_conflicts
    ... fix and save file
    $ ga file_with_conflicts
    $ g rebase --continue
    ...
    $ ggpush

Userful commands
================

* `git stash` - hides all uncommitted changes, to return then back use `git stash apply`
* `git diff` - displays uncommitted changes
* `git cherry branch1 branch2 -v` - shows the difference between branches
* `git show` - shows changes at the last commit
* `git show commitId` - shows changes at commit with hash `commitId`
* `git push origin :branch1` - removes `branch1` branch from server