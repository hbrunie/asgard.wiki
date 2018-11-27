
# Contributing code

We use the [gitflow model](/git/git-workflow) of development with forked
repositories. This allows new code to undergo review and testing in an effort to
increase quality and maintainability, a better release process, and protection
of the main shared repository.

The overview of a typical way to contribute code to the ASGarD project goes
like:

1. [Open an Issue](https://code.ornl.gov/asgard/asgard/issues/new) with the
   `code` label before starting work. Describe the proposed changes.
    - This lets others know what you intend to do and offer discussion and
      feedback early on.

## Code documentation
New code in pull requests should be thoroughly documented using Doxygen. Here is
a checklist to consider:
- Do comments exist and describe the _intent_ of the code?
- Are all functions commented?
- Is any unusual behavior or edge-case handling described?
- Is the use and function of third-party libraries documented?
- Are data structures and units of measurement explained?
- Is there any incomplete code? If so, should it be removed or flagged with a
  suitable marker like ‘TODO’?

# Workflow process

This section will first describe how to set up a git environment to use Gitlab
for asgard development, and then how to use that environment to develop new
features and contribute them back to the asgard project.

Once your git-asgard development environment is set up, day-to-day development
can commence. This is a cyclic process that starts with creating a new branch
for a feature, and ends when that feature branch gets merged into the public
asgard repository via a pull request.

Note that there are various (equally valid) ways to organize your own
repositories, clones, remotes, etc. [This page](/dev/forked-repo-workflows)
compares two common variants; see that page to decide which is preferable to
you. This page currently assumes the preferred [variant #1](/dev/forked-repo-workflows#variant1).

## Workflow summary
**Note: Just reading this summary won't be enough the first time. Read the whole document!.**

(Using variant #1 as described in [this page](/dev/forked-repo-workflows#variant1).)

1. Setup your environment and fork the project on Gitlab from asgard/asgard to
   create your copy userid/asgard
2. Clone the code from userid/asgard: `git clone <repo_url>`
3. Create a new branch from 'develop' for your bugfix, feature, or enhancement,
   and checkout this new branch: `git checkout -b <feature_branch>`
4. Commit your changes: `git commit` (be sure your [environment is correctly configured for committing]())
5. Push the changes in your branch to your copy userid/asgard : `git push -u origin <feature_branch>`.
6. Submit your change to asgard/asgard by opening a pull request. After
   submitting the PR, the code is reviewed by the reviewers/maintainers
   according to the [Code review checklist](/dev/code-reviews)
   Once the reviewers and PR author reach an agreement, the author asks a
   maintainer to merge the changes.
7. After the PR is merged, delete the local branch `git branch -d <feature_branch>`
   and/or remote branch in your fork: `git push origin :<feature_branch>`
