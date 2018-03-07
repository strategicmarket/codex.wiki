Remember that forking a repository makes a personal copy of the original. The original repository is called the _upstream_. Over time, the upstream will change; new files will be added (or removed), bugs will get fixed, updates will be made. Sooner or later you will, more than likely, need to update your fork in order to bring in changes from the upstream (it may be said that [regularly syncing your fork](https://help.github.com/articles/fork-a-repo/#keep-your-fork-synced) with the upstream repository is a good habit). Git can be configured [to pull changes](https://help.github.com/articles/fork-a-repo/#step-3-configure-git-to-sync-your-fork-with-the-original-spoon-knife-repository) from the upstream repository into the local clone of your fork.

After you're done cloning your fork:

1. Go to the original repository on GitHub.
1. Under the repository name, click __Clone or Download__.
1. Copy the clone URL
1. In the terminal, go to the directory of your project.
1. Inside the project's folder, type `git remote -v` and press __Enter__. This will show you the repository that is currently set as the remote source for your fork.
    ```
    $ git remote -v
    origin  https://github.com/YOUR_USERNAME/YOUR_FORK.git (fetch)
    origin  https://github.com/YOUR_USERNAME/YOUR_FORK.git (push)
    ```
1. Type `git remote add upstream`, paste the URL copied in bullet point 3 of this section and press __Enter__. It should look like this:
    - `git remote add upstream https://github.com/ORIGINAL-OWNER/ORIGINAL-REPOSITORY.git`
1. Type `git remote -v` again. You should now see the URL for your fork as `origin`, and the URL for the original repository as `upstream`.
    ```
    $ git remote -v
    origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (fetch)
    origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (push)
    upstream  https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (fetch)
    upstream  https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (push)
    ```
You've successfully specified an upstream repository for your fork. If, at any point, you need to _sync your fork with the upstream repository_, all you need to do is run [a few Git commands](https://help.github.com/articles/syncing-a-fork/)

#### 3.1 Pulling changes from the original repository into your fork.

Before syncing your fork with the upstream, __make sure you've completed the previous steps in this section__. When you're ready, go to the Terminal and:

1. Make sure you're in the directory of your local project.
    - To check your _present working directory_ by entering `pwd`.
1. Type `git checkout master`. If you aren't in it already, this command will switch you to the `master` branch of your local clone.
    - To check which branch you're currently on, type `git branch`.
1. Type `git fetch upstream`
    - This will [fetch the branches and their respective commits from the upstream repository](https://help.github.com/articles/syncing-a-fork/). 
1. Type `git merge upstream/master`
    - This will merge the changes from the `upstream/master` branch into your local `master` branch. By doing this, your clone's `master` branch will be synced with the upstream repository and you __won't lose local changes__.