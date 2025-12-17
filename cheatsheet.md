# Git and Github Cheatsheet
This documentation/cheatsheet is created based on a tutorial on freecodecamp: https://www.freecodecamp.org/news/git-and-github-for-beginners/.

## Table of Contents
- [Installation & Setup](#installation--setup)
- [Configuration](#configuration)
- [Initialization](#initialization)

## Installation & Setup
The instructions are provided at the official website of git.
- Linux (Debian/Ubuntu)
```bash
sudo apt install git
```

- Arch Linux
```bash
sudo pacman -S git
```

- macOS
```bash
brew install git
```

- Windows

The installer is available on https://git-scm.com/install/windows.

## Configuration
It is possible to verify the installation by running the following command.
```bash
git --version
git --help # To see common git commands
```

A username and email address should be set using the following commands.
```bash
git config --global user.name "USERNAME"
git config --global user.email "example@domain.com"
```

These user's information are accessible by running the same command
```bash
git config --global user.name
git config --global user.email
# Or
git config --global --list
```

## Initialization
This means to make git ready to observe changes accross a project.
```bash
cd /project-directory
git init
```

## The Three Trees / States of Git
A file is tracked by git in three states as shown in the following table.

| **State** | **Common Term** | **Technical Name** | **Description** |
| :-: | :-: | :-: | :-: |
| 1 | Modified | Working Directory (Working Tree) | Files changed but not staged |
| 2 | Staged | Staging Area (Index) | Files ready to be committed |
| 3 | Committed| Repository (Git Directory) | Changes safely stored in repository |

### File Status Life Cylce
```text
Working Directory → Staging Area → Repository
(Modified) → (Staged) → (Committed)
```

## Adding Files
After initialization, in order for the git to track the files, the `add` command is used.
```bash
# Adding all of the files in the working directory
git add .

# Adding a specific file
git add specific_file
```
The files are in the staging area and their state can be observed.
```bash
git status
```