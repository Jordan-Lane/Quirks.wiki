### Fork Quirks repo

You do this directly within GitHub, click the 'Fork' button near the top right.

### Prepare your git environment

These are the defaults that are recommended: 

`git config branch.autosetupmerge true`

`git config --global user.name "John Doe"`

`git config --global user.email johndoe@example.com`

### Clone the repo

Ok so now that you have forked the repo, you now need to clone it to your local install where you can then make the changes you need and submit them back.

`cd [path to save project]`

`git clone git@github.com:/yourusername/quirks.git`

### Add Upstream repo

To be able to pull in changes from the master Quirks repo you need to have it setup on your system.

`git remote add upstream https://github.com/CMPUT301F17T12/Quirks.git`

Now you have two configured remotes:

 - origin: This is your repository, you can push and pull changes here.
 - upstream: This is the main Quirks repository and you should only pull changes.

### Workflow guide

As you become more familiar you may find a better workflow that fits your needs, until then this should be a safe workflow for you to follow.

Before you start work on a new branch / feature. Make sure you are up to date.
To update your local master:
`cd [path to the project]`

`git checkout master`

`git pull upstream master`

`git push origin master`

Now, create a new branch to do you work on. It's important that you do this as you are then able to work on more than one feature at a time and submit them as pull requests individually. If you did all your work in the master branch then it gets a bit messy!

You need to give your branch a name. If an issue is open (or closed on GitHub) then you can use that, in this example if the issue number is 123 then we will use issue-123. You're also welcome to use any arbitrary name for your branch but try and make it relevant to what the branch is (e.g. habit-list-ui)

`git checkout -b habit-list-ui`

Now, code away. Make the changes you need, test, change and test again :) When you are ready to submit the updates as a pull request then commit away.

`git add path/to/new/files/or/folders`

`git commit -a -m 'Added feature to do X, Y and Z'`

`git push origin habit-list-ui`

If you need to rebase against master then you can do this with:

`git pull upstream master`

`git push origin habit-list-ui`

If after do this you get some merge conflicts then you need to resolve these before carrying on.

Now you will be ready to submit a pull request from within GitHub. To do this, go to your GitHub page for the Quirks repo. Now select the branch you have just been working on (habit-list-ui) from the drop down to the left and then click 'Pull Request'. Fill in the details to describe the work you have done and click 'Create pull request'.

### Hints and tips
Undo last commit
>git reset --soft 'HEAD^'

Remove specific commit
> git revert <HASH>

Restore deleted file
> git checkout $(git rev-list -n 1 HEAD -- "$file")^ -- "$file"

Merge last two commits

> git rebase --interactive HEAD~2 In the text file that opens, change the last commit to squash from pick then save an exit.

For more tips take a look at [Oh, shit, git!](https://www.ohshitgit.com)

### References: 
*This workflow is taken from [LibreNMS](https://docs.librenms.org/#Developing/Using-Git/)*