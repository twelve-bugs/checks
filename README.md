# Twelve Bugs checks

The reusable GitHub Actions workflow that every fork of the [Santa portal](https://github.com/twelve-bugs/santa-portal) runs on push. It runs the portal's tests and reports which parts of each bug pass to [twelvebugs.dev](https://twelvebugs.dev), so your progress updates.

It lives here, not in your fork, so the results can be trusted: twelvebugs.dev only accepts results that GitHub confirms came from this workflow.

You don't need to do anything with this repo. If your fork's checks aren't running, make sure **Actions** are enabled on your fork (the Actions tab, then "I understand my workflows, go ahead and enable them").
