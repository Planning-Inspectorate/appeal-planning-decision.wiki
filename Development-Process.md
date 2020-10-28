### Version Control Workflow
Ok, so we're doing trunk-based development on this project.  A nice little overview can be found [here](https://trunkbaseddevelopment.com/) and here's a step-by-step guide on how we use git on the command line for this.

So, let's work on a feature from a made up ticket in Jira called **UCD-700 - Make a Widget** .  First, open up your terminal and clone our repository from github.

```git clone git@github.com:foundry4/appeal-planning-decision.git```

Next, we should be on the master branch by default but, ensure we're on the master branch.

```git checkout master``` or ```gco master```

I then tend to change **origin** to something more understandable, in this case I've changed it to **f4** for **foundry4**.

```git remote rename origin f4```

Right, so now we can create our feature branch.  We use a prefix of 'feature' or 'fix' depending on what we're working on (a feature or a bug fix), in this case it'll be a feature so..

```git checkout -b feature/ucd-700-make-a-widget```

We're now in a good state to start working! :-)  Do your awesome coding stuff.  You can check the status of your local repo using...

```git status```

When you're done and want to add new files and commit any changed files, do this...

```git add .```

This will add any new files to staging.  We can now commit changes and add a comment to the commit...

```git commit -am "feature(make-a-widget) - I've done my codes and made a widget!"```

You should now have everything ready on staging to push to the branch to the remote repository on github.  You can push with...

```git push f4 feature/ucd-700-make-a-widget```

Open up github and browse to ```https://github.com/foundry4/appeal-planning-decision``` and you should see your branch ready to set up a code review.  Once you're code review is setup other developers should then review your changes and make comments.  If there are changes required, make your changes. We'll go through the process of making a change, committing locally, making another change and then squashing those changes using rebase to make a nice clean single commit to github.  So, make a change and then..

```git commit -am "change 1"```

Make another change and then...

```git commit -am "change 2"```

If you now do a ```git log``` your history should look something like:

```
commit d6af50c2af6022c25b87045d2f861ed32e6e95b6 (HEAD -> feature/ucd-700-make-a-widget)
Author: Jon Morgan <morgz.dev74@gmail.com>
Date:   Wed Oct 28 11:16:27 2020 +0000

    change 2

commit cebc283c1a2a9aa5b1a91753d7dfc245567ccc22
Author: Jon Morgan <morgz.dev74@gmail.com>
Date:   Wed Oct 28 11:10:25 2020 +0000

    change 1

commit c829bbbd9ccec3f36285ef126f4a8b8e8dcf35af
Author: Jon Morgan <morgz.dev74@gmail.com>
Date:   Wed Oct 28 11:10:09 2020 +0000

    feature(make-a-widget) - I've done my codes and made a widget!
```

What we now want to do is squash change1 and change2 into our initial commit.  Now, there's probably a nicer way to do this but this is how I do it.  You get the commit hash of the commit you want to squash into, in this case **c829bbbd9ccec3f36285ef126f4a8b8e8dcf35af** and, using that, use interactive rebase as follows:

```git rebase -i c829bbbd9ccec3f36285ef126f4a8b8e8dcf35af~1```











### Commit Messages

We follow the semantic release commit message format, details of which can be found [here](https://github.com/semantic-release/semantic-release#commit-message-format).