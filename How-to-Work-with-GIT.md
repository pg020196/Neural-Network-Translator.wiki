This wiki page covers some basic git commands.

**Clone Git-repository:**

`git clone https://github.com/pg020196/Neural-Network-Translator.git`

**Show changed files:**

`git status`

**Add modified files to your commit:** 

`git add /Path/to/modified/file`

**Perform commit:**

 `git commit -m "Commit message with #Issue"`

**Push commits to remote host:** 

`git push`

**Change to specific branch:**

 `git checkout SprintXX`

**Process to upload new changes:**

1. `git pull`
2. `git status`
3. `git add`
4. `git status`
5. `git commit`
6. `git push`

**Merge branches:**

Checkout the branch in which you want to merge (`TARGETBRANCH` (Mostly master- or development-branch):

`git checkout master`

Pull desired branch from the online repository. This type of merge keeps the commit history:

`git pull https://github.com/pg020196/Neural-Network-Translator.git BRANCH_NAME`

Solve conflicts.

Commit the merge and verify the changes.

Push the merge to the github repository.

`git push origin TARGETBRANCH`