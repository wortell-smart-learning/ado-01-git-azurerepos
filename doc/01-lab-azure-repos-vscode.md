# Azure Repos lab

By automating processes such as software *builds* and *releases*, you can make a significant contribution to DevOps. It eliminates the *bottleneck* of the release, allowing for more frequent releases and shorter feedback loops. With shorter release cycles, the amount of work in each release, such as testing, is reduced, resulting in even shorter feedback loops.

Microsoft has named its suite of work planning, testing, automation, and version control tools *Azure DevOps*. The goal of the suite is to support your DevOps process. In this lab, we will experience how it can work.

With knowledge of Git in mind, we will now work from the graphical interface of Visual Studio Code and Azure DevOps.

## Connecting Azure DevOps

Perform the following steps on the virtual machine provided to you.

1. Log in to the Azure DevOps portal at [https://dev.azure.com/](https://dev.azure.com/).
2. Open the "01-git-azuredevops" project and navigate to **Repos**.
   * At the top of the screen, you can see the Git repository you currently have open (`01-git-azuredevops`).
3. Click on **Clone**, then select **Clone in VS Code**.
   * ![Clone repository](img/clonerepo-vscode.png)
4. Visual Studio Code will open and ask for a location to store the code from the repository. Choose **Select repository location** to accept the current location.
5. Log in to Azure DevOps within Visual Studio Code using your credentials.
6. Visual Studio Code will now ask at the bottom-right of the screen if you want to open the newly cloned repository. Choose **Open**.
   ![Open the newly cloned repository?](img/open-newly-cloned-repo.png)
7. Now, open the "Projects" button on the left side.

![Projects button](img/projects-button-azure-data-studio.png)

You will now see a database project named `DW` in the Visual Studio Code window. Take a look around to see what is in the project.

## Making changes

### Break the build

1. Open the table definition for `Sales.sql`.
   * It is located in the **DW** project, inside the `dbo/Tables` folder.
2. Delete line 10 (which contains the text `);`).
3. Save the file and open **Source Control**.  
   ![Source control in Visual Studio Code](img/git-button-azure-data-studio.png)
4. Review the changes under **Changes**.
5. Enter a description of your changes in the textbox (where it says `Message`).
6. Click the checkmark to stage the changes you made to `Sales.sql` in your *local* version control.  
   ![Perform the commit](img/commit-doen.png)
   When Visual Studio Code asks, *Would you like to stage all your changes and commit them directly?*, select **Yes**.
7. Click the sync button at the bottom of the window to apply the changes to the central server.  
   ![Sync button](img/sync-button.png)
8. Verify in the *Azure DevOps Portal* that your changes are indeed reflected. You can do this by going to the correct project, navigating to *Repos*, and checking how the file *Sales.sql* looks.
9. Also, check the "History" tab in the DevOps portal. You should see the commit you just made.  
   ![Commit log](img/commit-log-portal.png)

### The build is broken

The expectation is that our "commit" has resulted in a broken build. Open the Azure DevOps portal and see if you can find this.

_Below is a detailed step-by-step plan, but you may prefer to explore where you can find the build pipeline yourself._

1. Open the *Azure DevOps portal*.
2. Navigate to the appropriate *project*.
3. Open *Pipelines*.
4. Regardless of whether the build has already completed, click on the name of the commit.
   * If the build has already completed, you will see all the results here.
   * If the build is still in progress, you will see the results appearing here in real-time.
5. Wait for the build to complete and view the results by clicking on the executed (and failed) Job:
   * Which step failed?
   * Can you identify the error messages?
   * Which steps were then skipped? Why?
   * Which steps were successful? Does it make sense to you?

> ### No hosted parallelism
>
> You may encounter the following error message in your new Azure DevOps project:
>
> > No hosted parallelism has been purchased or granted. To request a free parallelism grant, please fill out the following form https://aka.ms/azpipelines-parallelism-request
>
> Since Q3 2021, Microsoft has disabled the "free" pipelines for some new organizations. The reason for this is has to do with crypto miners in Azure Pipelines, and they provide a solution: filling out the form at the link [https://aka.ms/azpipelines-parallelism-request](https://aka.ms/azpipelines-parallelism-request).
>
> For the course, you have already filled out this form in advance and should have received the pipeline minutes. For new organizations, it may take several working days after requesting this "parallelism grant" to receive your free "pipeline minutes."

### Skipped steps

Since the build cannot successfully complete, the build agent does not generate an *artifact* (the result of a build). Therefore, the following steps are also skipped:

* Copy build artifacts
* Publish Artifact

Without an artifact being prepared, no deployment trigger can be activated. A deployment process can only be initiated with a properly completed build.

### Fix the build

The easiest way to fix the build at the moment is to perform a "rollback" of certain changes.

1. In Azure DevOps, go back to **Repos**.
2. Find the file `Sales.sql`.
   * You can use the search bar at the top of **Repos** or manually browse to the file.
3. Click on **History**.
4. Open the latest version (the version where the error was introduced).
   * To undo these changes, perform a **revert**.
   * Below is a brief explanation of what a **revert** does.
   * Following this explanation, there is a step-by-step plan for performing the revert.
   * Choose whether you want to follow the step-by-step plan or explore how to perform a revert yourself.

> ### What does a revert do?
>
> Revert is fundamentally straightforward: it undoes a change. However, in the context of version control, simply "erasing" a version would not be practical. You would be discarding information and development work (What if you made a mistake and reverted the wrong part?). Instead, Git creates a new *commit*: a new version that restores the old state. Following proper Git practices (which we'll cover later), this is done in a separate branch: a *topic branch*. It is then brought back to

 your `main` branch, where the changes you and your colleagues make come together.

5. Step-by-step plan for *revert* in Azure DevOps:
   * With the latest version of the commit on your screen, click on the ellipsis in the top-right corner and choose **Revert...**:  
   ![Choose revert](img/revert-scherm.png)
   * The screen will now explain that a **revert commit** will be created in a **topic branch**. Don't worry if you don't fully understand this yet; we'll dive deeper into Git later!  
   ![Create a topic branch for revert](img/revert-topic-branch.png)
   * Azure DevOps will now prompt you to create a **pull request**. (This is the workflow to bring the changes from the *revert* back without conflicting with your colleagues' work on the same code.) Click on **Create**.  
   ![Create pull request](img/pull-request-revert.png)
   * Azure DevOps will now check if there are no issues between your proposed changes and the current state of the code. Since you're working in this course environment alone, there shouldn't be any issues.
   * Click **Complete** to apply the changes.  
     ![Complete pull request](img/complete-pull-request.png)
   * Finally, Azure DevOps provides some options for handling this *Pull Request*. Leave everything as it is and click **Complete merge** to finish.

## Conclusion

As you can see, version control has an important place and a relatively "heavy" process with rules to follow. As mentioned earlier, we will delve deeper into Git in a few weeks, but for now, it is good to know that it closely aligns with the "third way" of DevOps. With all the "rules":

* What happens where
* Where do you work "alone" (in a topic branch)
* How do you integrate your changes (via a Pull Request)

space is created to experiment safely. And because all changes must be integrated into a central `main` location, one of the best practices is to keep changes small...

> ## What Git commands are there?
>
> Although you can use Git within Visual Studio, you will eventually encounter the limitations of graphical interfaces and need to use the command line. It may look different from the familiar Visual Studio environment, but it is often surprisingly user-friendly: if you understand the basics of Git and read the prompts, it will guide you through the necessary steps. Here are a few examples:
>
> ## Push
>
> ![Push prompt](img/git-melding-push.png)
>
> According to the most recent Git information, you have one commit locally that is not known to the remote repository. You are advised to use `git push` to publish it.
>
> ## Push / reset
>
> ![Push and reset prompt](img/git-melding-push-reset.png)
>
> * You have 17 commits locally that are not known to the remote repository. `git push` will publish your new commits.
> * You have three changes in your staging index that have not been committed. If you want to unstage these changes, you can use `git reset HEAD <filename>`.
>
> ## Add / Checkout
>
> ![Add and checkout prompt](img/git-melding-add-checkout.png)
>
> There are two modified files that have not been staged.
>
> * You can add these files using `git add`.
> * You can discard the changes using `git checkout --` (in this case, you will lose your local modifications!).
>
> Git also recognizes one file that is not yet tracked in version control (`azure-pipelines.yml`). You can add it using `git

 add`.
>
> Finally, Git sees that there is currently nothing in staging and gives you a hint on how to add files for a commit (`git add` or `git commit -a`).
>
> ## Cheatsheet and quick command overview
>
> There are two commonly used Git cheatsheets that provide a complete list of commands:
>
> * [A printable PDF from GitHub](https://github.github.com/training-kit/downloads/github-git-cheat-sheet.pdf)
> * [An interactive website organized by Git "tiers"](http://ndpsoftware.com/git-cheatsheet.html)
>
> The [Git website](https://git-scm.com/docs) also provides a comprehensive overview of available commands.
>
> | Command  | Meaning                                       |
> |----------|-----------------------------------------------|
> | init     | Initialize new repository                     |
> | clone    | Clone a repository into a new directory       |
> | add      | Add new files from working tree to snapshot   |
> | status   | Show the working tree status                  |
> | commit   | Record changes in the repository              |
> | rm       | Remove files from working tree and from index |
> | mv       | Move or rename a file                         |
> | branch   | List, create or delete branches               |
> | checkout | Switch branches                               |
> | merge    | Join two or more branches                     |
> | fetch    | Download from another repository              |
> | pull     | fetch + merge                                 |
> | push     | Upload to another repository                  |
> | remote   | Manage set of tracked repositories            |