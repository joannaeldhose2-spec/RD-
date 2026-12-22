# Git Commands Cheat Sheet

## Basic Setup & Syncing
| Command | What it does |
| :--- | :--- |
| `git init -b main` | Start tracking a new folder with Git |
| `git remote add origin <url>` | Connect your local folder to a GitHub repo |
| `git pull` | Download latest changes from GitHub |
| `git status` | Check modified, staged, or untracked files |
| `git add .` | Stage all changed and new files |
| `git commit -m "message"` | Save a snapshot of staged changes |
| `git push` | Upload commits to GitHub |
| `git push -u origin <branch>` | Push a new branch to GitHub for the first time |

## Tracking, Comparing & Renaming
| Command | What it does |
| :--- | :--- |
| `git diff` | Show exact lines added or removed |
| `git mv old.md new.md` | Rename or move a file while keeping Git history |
| `git rm "file.pdf"` | Remove a file from both your folder and Git |
| `git commit --amend` | Update your most recent commit |

## Tagging (Milestones)
| Command | What it does |
| :--- | :--- |
| `git tag` | List all tags in the repository |
| `git tag -a v1.0 -m "note"` | Create an annotated milestone tag |
| `git push origin v1.0` | Upload a specific tag to GitHub |
| `git show v1.0` | View details for a tag |

## Branching & Merging
| Command | What it does |
| :--- | :--- |
| `git branch` | List local branches |
| `git checkout -b <branch>` | Create a new branch and switch to it |
| `git checkout <branch>` | Switch to an existing branch |
| `git merge <branch>` | Merge another branch into your current branch |
| `git branch -d <branch>` | Delete a branch after it has been merged |

## Helpful Links
* [Pro Git Book – Basic Branching and Merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
