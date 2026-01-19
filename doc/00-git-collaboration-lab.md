# Git Collaboration

## Before you begin

**Important**: In order for this lab to work, you'll need to be able to run Pipelines. This can be done by applying for *pipeline parallellism* (as you've done in preparation for this e-learning). If you have not yet applied for the free pipeline minutes from Microsoft, you cannot do this lab right now: it takes several days for your request to be processed.

## Setup and Objective of the Demo

In this demo, we will show you how Git works. Here's what you will see:

* The decentralized nature of Git. Changes made in one place are not visible everywhere.
* The lightweight nature of a repository: anyone can create them, clone them, and continue working with them.
* The structure of a repository: working directory, staging index, and repository.

## Working with Git - part 1

> In this demo, we will show you how to work with multiple people in a single repository.
>
> Besides introducing Git, this is also an introduction to command-line Git. By using `git status` frequently before each step, you can see how Git guides you through the process.
>
> Step 3 includes `git commit -m`. Normally, if you don't provide a commit message, Git opens `vi`, `vim`, or `Nano` as an editor. [Read here how to change that](https://stackoverflow.com/questions/2596805/how-do-i-make-git-use-the-editor-of-my-choice-for-commits).

1. Clone the repository from Azure DevOps within VS Code
1. Make sure Visual Studio Code has the cloned folder opened in the explorer.
1. Add a new file to the folder where you've just cloned the repository. Call it `README.md`
1. Write some text inside the new file, and store it.
1. Go to the **Source control** area of VS Code
1. Add the file to staging
1. Commit your staging changes
1. View your commits in the timeline
1. Feel free to add and commit as much as you like. 
1. If you're ready to move to the next part, change the number in the file `currentstep.txt` from `0` to `1`, add, and commit.

> ### Three-tier Architecture
>
> ![Three-tier architecture](img/three-tier-architecture.png)
>
> Recall that you're working in Git with the so-called "three-tier architecture":
>
> 1. You work in your "working directory" - the folder where we just created the file README.md
> 2. When you perform a `git add`, the data is staged.
> 3. With a `commit`, the data is permanently versioned and stored in a repository.
>
> ### The "Blessed Repo"
>
> Git is essentially decentralized: each repository exists independently, and there is no central server with the "truth".
>
> However, it is useful to agree on what we consider the "truth." Within Git, this is referred to as a "blessed repo": a repository that the team agrees to treat as central.
>
> This is exactly how Azure DevOps works: Azure DevOps Repos are the "blessed repos" where the "true version" resides, and everyone integrates with it.

## Working with Git - part 2 - co-workers and collaboration (the happy flow)

Now, in the source control tab, do a 'Sync Changes'.

11. Check that your new file really appears in Azure DevOps Repos

Within a minute after your new change arrived, you will see someone else adding a file as well!

> ### Why are you meddling in my repository?
>
> I'm not. I've added a DevOps Pipeline that executes as soon as you commit something to the *main* branch. It will imitate a change, so it's just like if a colleague is working with you on this. BTW: that's also why you needed to have this pipeline grant.

12. Compare your repository on Azure DevOps with your local clone. Notice that a new file has been added on Azure DevOps that's not yet on your local clone.

> ### Git is decentralized
>
> As we've said before: Git is decentralized. 
>
> * This means you can work with full version control regardless whether you have an internet connection or not.
> * The flip side is that you don't automatically see changes on the server on your local machine!

13. Do a new "Sync" from the "source control" tab in VS Code. You will see the change that was made on the remote appear in your local working directory
13. View the timeline as well. As you can see, not only your own commits are here now, but also the commits Koos has made.
13. Update the file `currentstep.txt` from `1` to `2`, and save the file.
13. Add, commit and push to continue to the next part

## Working with Git - part 3 - co-workers and collaboration (the almost happy flow)

Once again, a colleague has made a change that we don't have local. But this time, we will not pull the change. Instead, we will simulate that we were both working on the same repository simultaneously, and have both committed. How will Git handle this?

Important: **DO NOT PULL changes** unless asked explicitly

> ### Help, I've accidentally pulled too early!
> 
> This isn't a real-world problem of course, but it makes the next exercise unclear. In order to fix this, change `currentstep.txt` to `reset-3`, add, commit, and push.
> This will reset the repository to step 15.

17. Create a new file with a random name (`my-change-in-part-3.txt` will do)
17. Add and commit the file

Now, you have a local repository with a new commit, a remote repository with a new commit, but both commits are different. Let's act as if you don't know your colleague has done work, and try to push:

19. Synchronize the changes
20. Review the timeline ("source control graph"). As you can see, both commits are retained as separate paths ("branches"), which are then merged together.
21. Update the file `currentstep.txt` from `2` to `3`, and save the file.
22. Add, commit and push to continue to the next part

## Working with Git - part 4 - co-workers and conflicts

Your co-worker has added the file `apiconnector.py` in an earlier commit, which you will see locally by now. On Azure DevOps, he has made even more changes, by renaming the method `get_products` to `get_all_products`. Let's see what happens if your co-worker and you are making simultaneous changes *in the same file*.

23. Open `apiconnector.py`
23. Rename the method `get_products` to `get_things_to_sell`
23. Save and close the file
23. Add and commit
23. Synchronize, and take a close look at the messages returned by Git.

### Conflict!

Git will notice you that you have a **conflict**. You can see this by the red exclamation mark besides the file that have a conflict.
This means basically that Git cannot automatically merge the changes that were done remotely with the changes that were done locally.

26. Open the file `apiconnector.py`
26. Locate the lines where the conflict is.
26. Notice the way the conflict is visualized:
   * `<<<<<<< HEAD` indicates the beginning of the conflict.
   * The text until "======" represents what exists in the repository you're trying to push to.
   * The text from "======" to `>>>>>>> refs/remotes/origin/main` represents your version of the truth.
   * Various editors (including Visual Studio Code), diff and merge tools have built-in support to read and choose between two versions.  
   ![Merge view in Visual Studio Code](img/merge-vscode.png)

> ### Why al these <<<<<<<=======>>>>>>> ????????
>
> On first glance, it seems a little bit strange to annotate the conflict with seven `<` signs, seven `=` signs, and seven `>` signs.
>
> The good news: no programming language ever uses this as a syntax.
>
> That means that basically every editor in the world can easily implement some logic to highlight, visualize and help you resolve conflicts.

29. Choose what version to keep, and save the file
29. Execute the steps needed in to resolve the conflict (add, commit)
29. Push the resolved conflict to Azure DevOps Repos
29. Check out the commit timeline of your repository to see everything that was added there.

