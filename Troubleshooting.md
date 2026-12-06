Errors a missing or wrong prerequisite gives, and their fixes. For errors from `grw.py` itself, see [Errors and edge cases](Errors-and-Edge-Cases).

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`SyntaxError` when `grw.py` starts.** The Python is older than 3.9. Install a newer one.

## Git

- **`'git' is not recognized`** or **`git: command not found`.** See [Install Git](Install-Git), then open a new terminal.
- **`fatal: not a git repository`.** Run the grind in the game's folder, or run `git init` there first.

## GitHub CLI

- **`gh is not installed or not on PATH`.** Issue and pull request steps need `gh`. See [Install the GitHub CLI](Install-GitHub-CLI), or keep going without them.
- **`gh ... failed:` with an authentication message.** Run `gh auth login` ([Sign in](Install-GitHub-CLI#sign-in)).

## Lanes

- **`doctor` lists a lane under `closed_lanes`.** The plugin for that lane is not installed. Install it (see [Works with](Works-With)) or leave the lane closed; the others carry on.
