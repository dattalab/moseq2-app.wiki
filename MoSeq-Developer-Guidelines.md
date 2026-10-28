[![MoSeq Slack Channel](https://img.shields.io/badge/slack-MoSeq-blue.svg?logo=slack)](https://join.slack.com/t/moseqworkspace/shared_invite/zt-151x0shoi-z4J0_g_5rwJDlO1IfCU34A)
# Where the Code Lives
All five MoSeq2 packages live in one repository, [dattalab/moseq2-app](https://github.com/dattalab/moseq2-app): `moseq2-app` at the root, and `moseq2-extract`, `moseq2-pca`, `moseq2-model` and `moseq2-viz` under `packages/`. Each is published to PyPI under its own name, and all five share one version.

[CONTRIBUTING.md](https://github.com/dattalab/moseq2-app/blob/main/CONTRIBUTING.md) covers how changes get merged, how to run the test suite, which Python versions are tested, how the packages are versioned and how a release is published.

# Git Branching Model
`main` is where work lands, and `release` points at the newest published version. All new additions (bug fixes, features, chores, docs, etc.) should branch off `main` and come back to it through a pull request; direct pushes to `main` are blocked. External developers should fork `dattalab/moseq2-app` before making any changes, and keep the fork up to date with `git fetch upstream` followed by `git merge upstream/main`, or by [syncing the fork](https://docs.github.com/en/github/collaborating-with-pull-requests/working-with-forks/syncing-a-fork).

# Branch Naming Conventions
To keep track of the purpose of the branches and accelerate the code review process, it is advised to name the branches with a short description of the task. The words should be joined with hyphens. For example, fix-installation-script, add-scalar-descriptor. You can read more about branch naming conventions [here](https://deepsource.io/blog/git-branch-naming-conventions/).

# Conventional Commits
Developers should follow Conventional Commits to make commits more informative. We normally use tags such as **`fix`, `feat`, `docs`, and `chore`** to signify the purpose of the commits, and use **`!`** in the comment to signify breaking changes. It is recommended to commit frequently so the progress of coding is tracked. For example _**fix: crowd movie comparison key error when reading a bigger data frame**_, _**feat: added duration field to interactive tools**_

# Pull Request (PR) Conventions
The name of the Pull Request should follow Conventional Commits and summarize the purpose of the PR. A PR template is generated automatically when you open one; please fill it in, and name the issue the PR addresses if there is one. **Developers should NEVER use --force to force pushes.** To bring a branch up to date, run `git fetch upstream` and merge `upstream/main` into it. We don't recommend `git rebase`, as it involves a force push.

A PR can be merged once its `tests` check passes. That check runs the test suite on Linux, macOS and Windows, and CONTRIBUTING.md describes how to run it locally. New features must be accompanied by appropriate tests.

# Code Review
We follow the code review process in [Google's Engineering Practices](https://google.github.io/eng-practices/review).

Common Anti-Patterns to Avoid
MoSeq is based on Python and here are some of the common anti-patterns that developers should avoid:
1. Opening file without a context manager
2. `Try… Except…` block with lazy exception handling (`Pass`). All exceptions should be handled with care and users should be notified when the program fails.
3. Returning more than one object type in a function.
4. Not using the get method for dictionaries.
5. Not cleaning debugger code (print statements for debugging purposes)

You can read more about anti-patterns [here](https://deepsource.io/blog/8-new-python-antipatterns).

## GitHub Issues
We encourage users to submit bug reports and feature requests [here](https://github.com/dattalab/moseq2-app/issues/new/choose) when there is a bug or a desired feature that is not implemented. We encourage you to check out the [installation](https://github.com/dattalab/moseq2-app/wiki/Installation-Troubleshooting) and [analysis](https://github.com/dattalab/moseq2-app/wiki/Analysis-Troubleshooting) troubleshooting pages and search your issues in existing issues first.

## Feedback
Please join our Slack channel [![MoSeq Slack Channel](https://img.shields.io/badge/slack-MoSeq-blue.svg?logo=slack)](https://join.slack.com/t/moseqworkspace/shared_invite/zt-151x0shoi-z4J0_g_5rwJDlO1IfCU34A) for more discussion!
