This page will walk through how to resolve a merge conflict.

### What is a merge conflict?

A Git merge conflict occurs when different changes, made to the same line of a file, or when one person edits a file while another deletes the same file, are attempted to be merged. Git cannot auto-resolve this and needs user intervention to decide which changes to incorporate, causing a conflict.

### How do you resolve them?

To resolve a Git merge conflict, you first need to identify where the conflict is, typically indicated by <<<<<<, ======, and >>>>>> in the file. You have two main strategies (see a comparison [here](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)):

- Rebase: This involves replaying your changes onto another branch. Use git rebase and manually resolve conflicts for each commit being rebased. Once resolved, use git add to stage the resolved files, then git rebase --continue to move to the next conflict.

- Merge commit: Here, you'd perform a git merge, resolve the conflicts manually, then git add the resolved files, and commit the changes using git commit. This retains all of the commit history.

In both cases, the conflict is resolved by choosing which changes to keep.