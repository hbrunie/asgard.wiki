
This page describes some tasks that regular developers and maintainers of the
ASGarD codebase may be asked to perform.

# Handling pull requests
Here is an outline of the process:

1. PR comes in for 'develop'
2. CI and Gitlab checks
    - if clean merge or CI failures go unanswered, maintainer asks submitter to
      fix, and eventually rejects PR.
3. maintainer does quick sanity checks
    - patch is reasonably sized (smallest possible complete logical feature)
    - code formatting
    - well commented/documented
4. Submitter addresses comments from maintainer(s)
5. If required, maintainer tags project developer(s) to review and comment
6. Submitter addresses comments from developer(s)
7. At least one reviewer must mark the PR as "approved" on Gitlab, indicating
   they have [reviewed the code](/developing/code-reviews).
7. Once developers, requested reviewers, and maintainers give '+1', thumbsup,
   okay, whatever, maintainer continues with merging the pull request into
   `develop`.

## Code reviews
If you are asked to review a pull request, please try to have your comments or
approval in by the same time (24hrs) of the next business day. This will help to
keep discussion active. Once you are done reviewing, please mark the PR as
approved in the Gitlab web interface.

Please refer to our [code review checklist](/developing/code-reviews).

Note that most of these things should be handled by the PR submitter before
others review the code in order to make their job easier.

Also checkout the [thoughtbot guide to code-reviews](https://github.com/thoughtbot/guides/tree/master/code-review).

## Guidelines for Pull Request approvers

In addition to meeting the technical requirements discussed above, note the
following guidelines:

1. PR approvers should not approve work they have been involved with.
2. In the event of ambiguity or uncertainty, the PR approvers should all discuss
   an appropriate process in advance of any approval.
3. Currently the status check requires the PR up-to-date with the develop
   branch. However, a merge of develop to the PR branch can cause difficulty for
   review. For this reason, unless there is particular concern, delay updating
   the PR from develop until the review process is completed.

### things to be automated
These could be automated on the server side (more robust but more CI resources),
or on the developer/IDE side.

- test coverage
- code formatting

# Release process

1. Create a release candidate branch from develop. Set this branch as protected.
1. Update the version numbers in CMakeLists.txt
1. Update the CHANGELOG.md with major changes since last release.
1. Verify CHANGELOG.md is appropriate with contributors, interested parties.
   Update as needed.
1. Issue a PR to master.
1. PR approver verifies that the tests run on at least two distinct
   architectures, e.g. Intel Xeon, NVIDIA GPU. Rerun the nightlies if source or
   configuration changes are pushed to the release candidate branch.
1. Approve the PR
1. Tag the release with the version number, e.g. 3.0.1
1. Create a release using the Gitlab release tool
1. Issue a PR from master to develop to update the development source with the
   new versions and any patches made on the release candidate.
1. Delete the release candidate branch.
1. Make public announcement
