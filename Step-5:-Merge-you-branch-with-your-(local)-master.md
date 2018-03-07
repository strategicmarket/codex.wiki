Once you're done developing in your branch, you can merge it __into__ your local `master` branch. To do this:

1. Make sure you have commited all your work before switching back to `master`. In
  other words, make sure that there are no _unstaged and uncommited_ files left in your branch, otherwise Git won't let you switch branches.
1. Type `git checkout master` to switch back to `master`.
1. Type `git merge work-item7` (in your case, the name of your branch); this will merge the branch you just worked on into your `master` branch.