## Working on a Single Story

This page explains the workflow for working on a single story, within PyCharm.

### Pre-checks

1. **_Git_** - Working tree is clean (no outstanding update or un-versioned files.
2. **_Git_** - No branches.
3. **_Git_** - Currently On Master Branch.
4. **_PyCharm_** - No Changelists

### Steps

1. Open a new Pivotal Tracker story using integration.
2. Choose options to:
    - DO Update issue state to ```Started```
    - DO Clear current context
    - DO Create change-list
    - DON'T shelve current changes
    - DO Create new branch from master
3. Add at least the following tasks:
    - Create unit tests (first)
    - Implement code to pass tests.
    - Re-visit tests (ensure they cover appropriate percentage of functionality
4. Work on story, making regular commits.  Use keyword interim to indicate that commit is non-working code (but to separate branch so that's fine).