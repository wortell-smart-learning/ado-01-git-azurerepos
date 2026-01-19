# Azure Repos lab

By automating processes such as software builds and releases, you can make a significant contribution to DevOps. It helps eliminate the bottleneck of the release, allowing for more frequent releases and shorter feedback loops. With shorter release cycles, the amount of work in each release, such as testing, is reduced, resulting in even shorter feedback loops.

Microsoft has named its suite of work planning, testing, automation, and version control tools Azure DevOps, with the goal of supporting your DevOps process. In this lab, we will experience how it could work.

With knowledge of Git in mind, we will now work from the graphical interface of Visual Studio.

## Connecting Azure DevOps

Perform the following steps on the "dev" machine (this is the virtual WortellSmartLearning machine).

1. Log in to the Azure DevOps portal at [https://dev.azure.com/](https://dev.azure.com/).
2. Locate the repository "01-git-azurerepos" in the project "01-git-azurerepos."
3. Click on "Clone" (top right, select "Visual Studio" under "IDE" in the dropdown).
   * ![Clone repository](img/clonerepo.png)
4. Visual Studio will open, log in with your Azure DevOps credentials.
5. Clone the repository to a local location.

Now, in the Visual Studio window, you will see the "Folder View" of the Solution Explorer. Feel free to explore and see what's inside the repository.

## Making changes

Perform the following steps on the virtual machine. It may be helpful to switch to the Solution View instead of the Folder View.

### Break the build

1. Open DW.sln.
2. Open the table definition for `Sales.sql`.
3. Delete line 10 (which contains the text `);`).
   If everything goes well, you should see various red blocks and squiggles indicating that something is wrong. This is exactly what we want: we want the build to fail!
4. Save the file and open **Team Explorer**.
5. View the changes via **Changes**.
   * If you don't see the *Changes* button in Team Explorer, first go back to **Home** using the "house" icon at the top.
6. When prompted for Git User Information, enter how you want to be identified in the commit logs. This does not affect logins or authentication.
7. Right-click on **Sales.sql** under the **Changes** section and click **Stage**.
   * Sales.sql is now no longer listed under *Changes* but under *Staged Changes*.
   * What happened in Git behind the scenes?
8. Enter a commit message and click "Commit Staged".
   * With the "commit," you have saved the new code in your local repository but have not pushed it to the blessed repo yet.
   * In Visual Studio, this is called a "Sync": pull first, then push.
   * (In fact, each sync triggers three Git actions: fetch - merge - push.)
9. Ensure that the commit you just made also lands on the server.
10. Verify in the *Azure DevOps Portal* that your changes are actually reflected. You can do this by going to *Repos* in the correct project and checking how the *Sales.sql* file looks.
11. Also, check the "History" tab. You should see the commit you just made there.

![Commit log](img/commit-log-portal.png)

### The build is broken

The expectation is that our "commit" has resulted in a broken build. Open the Azure DevOps portal and see if you can indeed find this.

_Below is a detailed step-by-step plan, but

 you may find it more challenging to figure out where you can find the build pipeline on your own._

1. Open the *Azure DevOps portal*.
2. Navigate to the appropriate *project*.
3. Open *Pipelines*.
4. Regardless of whether the build has already completed, click on the name of the commit.
   * If the build has already completed, you will see all the results here.
   * If the build is still in progress, you will see the results coming in live.
5. Wait for the build to complete and view the results by clicking on the executed (and failed) Job:
   * Which step failed?
   * Can you identify the error messages?
   * Which steps were skipped afterward? Why?
   * Which steps succeeded? Do you find this logical?

#### Skipped steps

Since the build cannot complete successfully, the build agent also does not produce an artifact (the result of a build). Therefore, the following steps are also skipped:

* Copy build artifacts
* Publish Artifact

Since no artifact is generated, there is no trigger for a deployment. Only with a successfully completed build can a deployment process be triggered.

### Fix the build

The easiest way to fix the build is currently to perform a "rollback" of certain changes.

1. Open the solution *DW.sln*.
2. In the *Solution Explorer*, open the folder *dbo* -> *Tables*.
3. Right-click on *Sales.sql* and choose *View History...*.
   * ![Context menu of Sales.sql](img/viewhistory.png)
   * The window "History - Sales.sql" will open. Double-click on a version to see how a file looked at a specific commit.
4. Right-click on the most recent commit (the one where the error first occurred) and click **revert**.
   When you refresh the "History - Sales.sql" window (button in the top left), you will see this new commit appearing in the list of commits.
5. Synchronize the new list of commits to the blessed repo and verify that the build now proceeds correctly.

#### Revert vs. checkout

We have just performed a *revert* here. This is a straightforward and clear action that undoes all changes within a commit and creates a new commit. If you only want to revert specific changes, you can also use `checkout` for a specific version of a file. Unfortunately, this option is not available within the Visual Studio GUI:

1. Make changes to the file `Sales.sql` again, deleting line 10.
2. Add the text `/* UNWANTED CHANGE */` to line 10.
3. Now, also modify the file `SalesViaSSIS.sql` by adding the text `/* DESIRED CHANGE */` on line 2.
4. Save the files and create a commit. *Do not sync here; we are doing this outside the blessed repo.*
5. Right-click on *Sales.sql* and choose *View History...*.
6. Open **Git Bash** or **Git cmd** and navigate to the folder where your repository is located (e.g., `C:\Users\cursist\source\repos\01-git-azurerepos`). You can use the following commands:

|                                        | Bash         | Cmd          |
|----------------------------------------|--------------|--------------|
| Show current directory                 | pwd          | cd           |
| Change directory                       | cd (dirname) | cd (dirname) |
| Separator between parent and child dirs | /            | \            |
| List contents of a directory           | ls           | dir          |

7. Enter the command `git log -3`. This will give you a list of the three latest changes.
8. Note

 the first six characters of the hash of the most recent (top) commit (e.g., `bb371d`).
9. Now, retrieve a single file from a different commit using `git checkout`.
   * It will look like this (note that Git is case-sensitive!):  
   `git checkout bb371d~ src\sqldatabase\DW\DW\dbo\Tables\Sales.sql` (for cmd)  
   `git checkout bb371d~ src/sqldatabase/DW/DW/dbo/Tables/Sales.sql` (for bash)  
      * The **six characters (`bb371d`)** identify the commit.
      * The **tilde (`~`)** indicates that we want to check out the version before the specified commit (so in this case, the commit preceding bb371d).
      * The **path (src/.../.sql)** indicates which file we want to retrieve from that commit.
10. Execute `git status`.
    * Where did the file you just retrieved end up? Is it in your working directory, staging index, or has it already been committed?
11. Open Visual Studio and check if the files `Sales.sql` and `SalesViaSSIS.sql` are correct now.
    * The unwanted change in `Sales.sql` should be gone.
    * The desired change in `SalesViaSSIS.sql` should still be present.
12. Ensure that this corrected modification is pushed to Azure DevOps. You can do this either through the command line or within Visual Studio.

In Visual Studio, you can retrieve a single file from a different commit, but the question is whether this is much simpler than using the command line. A description of this process can be found at [https://stackoverflow.com/questions/38599554/how-do-you-get-a-specific-version-from-git-in-visual-studio-2015](https://stackoverflow.com/questions/38599554/how-do-you-get-a-specific-version-from-git-in-visual-studio-2015).

# What Git commands are available?

Although you can use Git effectively within Visual Studio, you will eventually encounter the limitations of graphical interfaces and need the command-line interface. It may look different from the familiar Visual Studio environment, but it is often surprisingly user-friendly: if you understand the basics of Git and read the instructions, you are often guided on what needs to be done. Below are some examples:

## Push

![Push message](img/git-melding-push.png)

According to the latest Git information, you have one commit locally that is not known to the remote repository. You are advised to use `git push` to publish it.

## Push / reset

![Push reset message](img/git-melding-push-reset.png)

* You have 17 commits locally that are not known to the remote repository. `git push` will publish your new commits.
* You have three changes in your staging index that have not been committed. If you want to remove them from the staging area, you can use `git reset HEAD <filename>`.

## Add / Checkout

![Add checkout message](img/git-melding-add-checkout.png)

There are two modified files that have not been staged.

* You can add these files with `git add`.
* You can discard the changes with `git checkout --` (in this case, you will lose your local changes!).

Additionally, Git recognizes one file that has not been included in version control (`azure-pipelines.yml`). You can add it with `git add`.

Finally, Git detects that nothing is currently in the staging area and gives you a hint on how to add files for a commit (`git add` or `git commit -a`).

## Cheatsheet and a brief overview of commands

There are two widely

 used Git cheatsheets that provide a list of all commands:

* [A (printable) PDF from GitHub](https://github.github.com/training-kit/downloads/github-git-cheat-sheet.pdf)
* [An interactive website that presents commands based on the various tiers of Git](http://ndpsoftware.com/git-cheatsheet.html)

The Git website also provides [a comprehensive overview of available commands](https://git-scm.com/docs).

| Command  | Meaning                                       |
|----------|-----------------------------------------------|
| init     | Initialize new repository                     |
| clone    | Clone a repository into a new directory       |
| add      | Add new files from the working tree to the snapshot   |
| status   | Show the working tree status                  |
| commit   | Record changes in the repository              |
| rm       | Remove files from the working tree and from the index |
| mv       | Move or rename a file                         |
| branch   | List, create, or delete branches               |
| checkout | Switch branches                               |
| merge    | Join two or more branches                     |
| fetch    | Download from another repository              |
| pull     | fetch + merge                                 |
| push     | Upload to another repository                  |
| remote   | Manage a set of tracked repositories            |