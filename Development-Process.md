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

Open up github and browse to ```https://github.com/foundry4/appeal-planning-decision``` and you should see your branch ready to set up a code review.









### Commit Messages

We follow the semantic release commit message format, details of which can be found [here](https://github.com/semantic-release/semantic-release#commit-message-format).