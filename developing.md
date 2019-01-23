These are some pages to help developers get familiar with the workflow that is
used in the ASGarD project; anyone who intends to contribute code to ASGarD is
assumed to be familiar with the pages in this section of the wiki.

## [Structural Overview of ASGarD](/developing/structure-overview)

A short explanation of the layout of the ASGarD C++ code repository and how the
code is generally structured.

## [Contributing code workflow](/developing/contributing-workflow)

This page is for developers who wish to contribute code to the main ASGarD codebase.
It explains our process and expectations.

## [Making tests for your code](/developing/making-tests)

We require that all C++ code is unit tested, so here are some hints and
guidelines about how to contribute tests along with your code.

## [ASGarD project coding standards and conventions](/developing/coding-standards)

A quick summary of our coding standards and references to general materials
about C++ and development best practices.

## [Code reviews checklist](/developing/code-reviews)

All code in the ASGarD undergoes peer review. This summarizes the process and
contains a checklist of things that reviewers should be looking for.

## Forked repo workflows

For an explanation of working in a forked git repo while keeping up to date
with upstream work, see [this page about repo configuration variants](/developing/forked-repo-workflows)

## [A page for maintainers](/developing/for-maintainers)

How to handle pull requests, make versioned releases, etc.

## Using Issues

For developers, when using issues remember to:
- label all issues; try to use existing label(s) to avoid over-proliferation
- reference issues in PR comments and git commits, and vice versa
    - "This [PR|commit] attempts to address the problem described in #36"
    - "This issue is closed by the fix in PR !103"
    - "That is some dodgy code in cb5cfe97"

## Miscellaneous

- [general notes about using git](/git)
- [functional diagram of the pre-ASGarD code](/developing/pre-asgard)
- [setting up code.ornl.gov Gitlab CI](/developing/gitlab-ci)
- [installing and using clang-format](/developing/c++-formatting)
