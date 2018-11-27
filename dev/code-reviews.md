
If you are assigned to a pull/merge-request or otherwise asked to review some
code, please read all of the changed code and provide useful and specific
feedback about correctness, performance, style, and convention.

All code that gets merged into ASGarD must go through a code review by one or
more developers who are not authors of the proposed changes, and almost all pull
requests are expected to have some number of requested changes.

# Code Review Checklist
- [ ] Structure
    - [ ] single logical feature; < 200 lines
    - [ ] if it is a bugfix
        - [ ] specific test(s) are added that would have caught the bug
        - [ ] all potential locations/occurrences are fixed
    - [ ] physical placement: appropriate component, directory, etc.
    - [ ] dependencies are managed well and minimized as much as possible
- [ ] Correctness
    - [ ] it is const correct
    - [ ] asserts are used for function pre and post conditions
    - [ ] all return values are checked and handled
- [ ] Testing
    - [ ] All code paths are tested
- [ ] Readability
    - [ ] self-documenting code: descriptive variable/function/class names, etc.
    - [ ] clang-formatted
    - [ ] documenting comments

Refer to the [Thoughtbot guide to code reviews](https://github.com/thoughtbot/guides/tree/master/code-review)
