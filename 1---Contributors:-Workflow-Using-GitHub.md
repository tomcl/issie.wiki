Developers should, where possible, follow the same Git workflow when contributing to Issie to ensure changes are easy to follow and keep track of. This includes commit messages, the use of pull requests (PRs) and how PRs are merged.

We follow the rebase-and-squash style suggested by github:
https://github.com/MakingSense/development-guidelines/blob/main/git-workflow/README.md

NB - if you are working on a feature with a lot of independent parts you may want to do less squashing. 
* The rationale for squash is when you have a lot of commits it makes finding a specific change more difficult. In addition (see below) troublesome commits that resolve merge conflicts (and might have done this wrong) can be seen easily if features are always squashed down to one commit and then added.
* The rationale for not squashing is that if a commit contains different things it is less easy to identify and correct them when there is a problem.



# Contributing
Developers should work off either a private branch, or a fork of the Issie repo. Most developers will not have write access to the Issie repo and will therefore need to use a fork. In either case, developers should create a branch off of `master`. It is suggested that the branch be named according to the feature that the developer is implementing.

Each branch should be used only for the development of a single feature: once this feature is complete, a PR should be used to integrate this change into the `master` branch, the development branch deleted, and a new branch created for the next feature.

It is recommended that while working on new features, development branches are regularly rebased onto the `master` branch. This will ensure that the branch stays up-to-date with new code, making it easier to integrate new features with the `master` version of Issie.

# Commits

Commits should reflect the progress of a feature: think of a commit as a milestone in the implementation of a new feature.

Each commit should have a concise and informative message that states what the commit should do.

A useful explanation of what makes a good commit message can be found [here](https://reflectoring.io/meaningful-commit-messages/).

In particular, the following points:
* Commits should be atomic (i.e. one commit per change).
* Messages should be short
* Use of imperative present tense.

# Pull Requests

The preference for Pull Requests is that they are rebased. Prior to opening a new PR, the development branch should first be rebased on top of the `master` branch. During the rebase, developers should use `squash` and `fixup` to remove any unnecessary commits from the history. This will make it easier for future developers to read through history.

Once a Pull Request has been opened, reviewed, and can be merged into `master`, the PR should be **rebased**, rather than merged or squashed. The use of rebase preserves a linear history so it is easier to understand how Issie has been developed, and also does not 'pollute' the commit history with merge commits. The use of rebase over squash preserves the commit history of large changes in a way that makes it easier to see how these changes were implemented. Squashing does not preserve this history, and reduces large changes down to a single commit.

It is accepted that the use of rebase instead of merge is more complicated, and that many Issie developers will not be familiar with the practice, especially given that Imperial EE does not teach students how to use Git properly. That being said, learning how to rebase is a very valuable skill, and is commonly used in industry.

An interactive rebase (`git rebase -i master) can be used to see how a git history will be changed, as well as allow the developer to choose which commits should be picked, dropped, squashed, or fixed up, as well as allow commits to be reordered.

Finally, following a rebase, a `force push` will be required, since a rebase rewrites history. Developers should use `git push --force-with-lease --force-if-includes` when pushing work upstream. This provides some protection from overwriting other people's work when using a force push.

For a good guide on merging vs rebasing, see [here](https://www.atlassian.com/git/tutorials/merging-vs-rebasing).

## Code Review

In an ideal world, all PRs would be small (think one PR per feature). This makes PRs easier to review, and for changes to be focused. However, Issie is a special case: most of the developers are students, many of whom will be working on Issie for their Final Year Project. FYP students need to demo their projects; because of the need to have a good project, it is easier to gain credit for analysis, evaluation, and features, rather than for good code. Therefore, requiring industry-standard code from FYP students is unreasonable.

Therefore, this section is less strict on the processes developers use, though where possible, they should be followed:
* PRs should be small and focused: one PR per feature.
* Code should be reviewed by the developer who wrote the code prior to the PR being opened.
* Code should _ideally_ be reviewed by another developer prior to being merged. This may not be possible in all cases.
* Code should follow the [Issie Coding Guidelines](https://github.com/tomcl/issie/wiki/Coding-guidelines-for-ISSIE).