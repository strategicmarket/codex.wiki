Branches are ideal when you need to work on specific features or fixes of a project in an isolated environment. This allows you to safely experiment with ideas without affecting the `master` branch until your code is ready to be merged. When taking on __work items__ from the marketplace, you will be creating a _descriptively named branch_. In other words, a branch with a name that describes the work you will be doing in it; the feature you might be adding, the bug you might be fixing. 

To create a new branch for your workitem, make sure you're in the directory of your project. Then: 

1. Type `git checkout -b` followed by the name of the branch.
    ```
    $ git checkout -b work-item7
    Switched to a new branch 'work-item7'
    ```
That's it! You're ready to start working on your new branch. For the sake of brevity and to keep these guidelines focus specific, we won't delve deeper into the subject of branching. However, if you want to learn more about it, we reccommend you read [this page](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) from the Git documentation.