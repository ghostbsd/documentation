GhostBSD AI-Assisted Contribution Policy
========================================

## 1. AI Tools Are Welcome
GhostBSD accepts contributions made with AI tools such as Claude Code, GitHub Copilot, Cursor, or ChatGPT. The project uses them too: maintainers write code with them, and [Sourcery](https://sourcery.ai/) reviews pull requests.

This policy covers every GhostBSD repository on GitHub, including the source tree, ports, and documentation.

You may use AI to:

* write, refactor, or debug code, port Makefiles, and patches
* write tests and documentation
* write or translate pull request descriptions, issues, and comments
* have an agent commit, push, and open pull requests for you

The same rules apply whether a person or a tool wrote the change. What matters is that it is correct, tested, and understood by the person who submits it.

## 2. You Are Responsible
* You are the author of what you submit and answer for every line of it.
* Build and test the change on GhostBSD before opening a pull request. For ports, run `poudriere testport -j <jail> -p <ports-tree> <category/port>`. For documentation, build the docs locally.
* Be able to explain the change and answer review questions.
* Avoid big pull requests. Split a large change into small ones that a reviewer can read in one sitting.
* Check that AI-written documentation matches how GhostBSD actually behaves, with no invented commands, options, or menus.
* Do not paste private keys, passwords, or unpublished security details into an AI tool.
* Reproduce a bug found with AI on GhostBSD before you report it. If you can't safely reproduce a security issue, report it privately to the maintainers and say so.
* Make sure the code can be released under the repository's BSD license. For ports, patches to the ported software follow that software's own license. AI tools can reproduce code from other projects whose license does not allow that.

## 3. Disclosure
We encourage you to mark commits that contain AI-written code with a trailer naming the tool and model:

```
Assisted-by: Claude Code (Sonnet 4.6)
```

The `Co-authored-by:` line that Claude Code adds by default also works. Commits merged from FreeBSD keep their own trailers. A missing trailer is not a reason to close a pull request.

## 4. Review and Enforcement
Sourcery's review comments help reviewers, but maintainers decide whether to merge.

Reviewer time is limited, so maintainers may close a pull request without a full review if it doesn't build, wasn't tested, falls short of the project's code quality, or the author cannot explain it. A closed pull request is not a judgment of you: fix the problems and open a new one.
