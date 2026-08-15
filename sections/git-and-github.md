# Git and GitHub: Practical Notes and Workflow

## Introduction

This document describes the practical workflow I use to turn an idea, a note, or an article into a version-controlled Markdown document and finally into a published web page.

The purpose is not to provide a complete Git manual. Git and GitHub already have extensive documentation. Instead, these notes focus on practical use: how I work with Git, how I work with GitHub, how I preview a website locally, and how cooperation with another person fits into the process.

The central idea is:

```text
idea
  ↓
Markdown
  ↓
local files
  ↓
Git
  ↓
GitHub
  ↓
GitHub Pages
  ↓
published website
```

For me, Git is not only a tool for programmers. It is also a way of keeping a history of technical writing and other files while making the work recoverable, reviewable, and shareable.

## 1. Git and GitHub

Git is a distributed version control system used to track changes in files and coordinate development between multiple people.

GitHub is a cloud platform that hosts Git repositories and provides additional collaboration features such as remote repositories, pull requests, issue tracking, code review, project management, and release management.

A basic local-to-remote workflow is:

```text
Working Directory
      │
      │ git add
      ▼
Staging Area
      │
      │ git commit
      ▼
Local Repository
      │
      │ git push
      ▼
GitHub / Remote Repository
```

### Variables used in examples

To keep commands safe and reusable, these notes use placeholders:

```text
<YOUR_NAME>
<YOUR_EMAIL>
<YOUR_TOKEN>
<YOUR_GITHUB_USERNAME>
<USERNAME>
<REPOSITORY>
<COMMIT_HASH>
<BRANCH_NAME>
```

A real GitHub token should never be published in notes, source code, scripts, or a repository.

## 2. Initial Git Configuration

First check the installed Git version:

```bash
git --version
```

Configure the name and email that Git stores in commit metadata:

```bash
git config --global user.name "<YOUR_NAME>"
git config --global user.email "<YOUR_EMAIL>"
```

View the configuration:

```bash
git config --global --list
```

or:

```bash
git config --list --show-origin
```

The second command also shows where each configuration value comes from.

Edit the global configuration:

```bash
git config --global -e
```

On Windows, Notepad can be configured as the default editor:

```bash
git config --global core.editor notepad
```

For a convenient graphical commit-history view, I use an alias:

```bash
git config --global alias.ll "log --oneline --graph --decorate --all"
```

After that:

```bash
git ll
```

## 3. Creating a Local Repository

Navigate to the project directory and initialize Git:

```bash
git init
```

Check the current state:

```bash
git status
```

`git status` is one of the most useful commands because it shows the current branch, modified files, staged files, untracked files, and information about local changes that need to be synchronized.

## 4. Staging and Committing Changes

Git separates modifying files from creating commits.

```text
Working Directory
      │
      │ git add
      ▼
Staging Area
      │
      │ git commit
      ▼
Local Repository
```

Add all changes:

```bash
git add .
```

Add a specific file:

```bash
git add <file>
```

Remove changes from the staging area without normally deleting the modifications from the working directory:

```bash
git reset
```

Create a commit:

```bash
git commit -m "Description of the changes"
```

For example:

```bash
git commit -m "Add calculation of planetary distance"
```

A commit represents a saved version of the project in the local Git history.

## 5. Viewing Commit History

View the complete log:

```bash
git log
```

Use a compact form:

```bash
git log --oneline
```

A useful graphical view is:

```bash
git log --oneline --graph --decorate --all
```

With the `ll` alias configured earlier, the same view can be obtained with:

```bash
git ll
```

## 6. Connecting a Local Repository to GitHub

A local Git repository can be connected to a remote repository hosted on GitHub.

Add the remote:

```bash
git remote add origin https://github.com/<USERNAME>/<REPOSITORY>.git
```

`origin` is the conventional name for the main remote repository.

Check configured remotes:

```bash
git remote -v
```

If `origin` already exists and its address needs to be changed:

```bash
git remote set-url origin https://github.com/<USERNAME>/<REPOSITORY>.git
```

## 7. Pushing Changes to GitHub

Upload the current branch:

```bash
git push origin <BRANCH_NAME>
```

For example:

```bash
git push origin main
```

When pushing a new branch, it is useful to establish its upstream relationship:

```bash
git push -u origin feature-planets
```

After that, future pushes from the same branch can usually be performed with:

```bash
git push
```

## 8. Cloning a Repository

To create a local copy of an existing GitHub repository:

```bash
git clone https://github.com/<USERNAME>/<REPOSITORY>.git
```

Cloning downloads the repository, including its history.

After cloning:

```bash
cd <REPOSITORY>
git status
```

## 9. GitHub Authentication

GitHub no longer supports using a normal account password for Git operations over HTTPS. A Personal Access Token (PAT) can be used for authentication.

### Creating a Personal Access Token

On GitHub:

1. Log in to GitHub.
2. Open **Settings**.
3. Open **Developer settings**.
4. Select **Personal access tokens**.
5. Choose either **Fine-grained tokens** or **Tokens (classic)**.
6. Configure the required permissions.
7. Generate the token.
8. Copy the token immediately because GitHub displays it only once.

The exact permissions should be limited to what is required.

### Token security

Never put a real token directly into a command, script, README, or Git repository.

In particular, avoid storing credentials in a remote URL such as:

```text
https://<YOUR_TOKEN>@github.com/<USERNAME>/<REPOSITORY>.git
```

Instead, use Git's credential manager or another secure authentication mechanism.

Git Credential Manager can be configured with:

```bash
git config --global credential.helper manager-core
```

When Git asks for credentials, the GitHub username is entered as the username and the token is used instead of the GitHub account password.

## 10. Local Website Preview

For my website workflow, the Markdown files are part of a local website project. If Ruby and Bundler are available, the GitHub Pages dependencies can be installed and the site served locally.

A common setup is:

```bash
gem install bundler
bundle install
bundle exec jekyll serve
```

The local preview makes it possible to check the website before committing and publishing changes.

## 11. Branches

Branches allow different lines of development to exist independently.

A typical project might look like:

```text
main
 ├── feature-planets
 ├── feature-stars
 └── bugfix-calculation
```

Create a new branch:

```bash
git checkout -b <BRANCH_NAME>
```

For example:

```bash
git checkout -b feature-planets
```

Switch to an existing branch:

```bash
git checkout <BRANCH_NAME>
```

For example:

```bash
git checkout main
```

Newer Git versions also support:

```bash
git switch <BRANCH_NAME>
```

List branches:

```bash
git branch
```

Delete a local branch after it has been merged:

```bash
git branch -d <BRANCH_NAME>
```

## 12. Fetch vs. Pull

These two commands are important when working with a remote repository.

### `git fetch`

```bash
git fetch origin
```

`fetch` downloads information about changes from the remote repository but does not modify the current working branch.

It is useful when I want to inspect remote changes before deciding what to do with them.

Conceptually:

```text
GitHub
  │
  │ fetch
  ▼
Local repository
```

### `git pull`

```bash
git pull origin main
```

`pull` downloads changes and integrates them into the current branch.

A simple rule is:

```text
git fetch = download changes and inspect them
git pull  = download changes and integrate them
```

## 13. Merging Branches

Suppose two developers are working on different branches:

```text
main
 ├── feature-planets
 └── feature-stars
```

After `feature-planets` is finished, it can be merged into `main`.

First switch to `main`:

```bash
git checkout main
```

Update it:

```bash
git pull origin main
```

Merge the feature branch:

```bash
git merge feature-planets
```

Then push the result:

```bash
git push origin main
```

A merge combines the histories of two branches.

## 14. Rebase

`git rebase` moves or replays commits from one branch on top of another branch.

For example:

```text
Before rebase:

A---B---C---D main
 \
  E---F feature
```

If the feature branch is rebased onto `main`:

```bash
git checkout feature
git rebase main
```

the result is conceptually:

```text
A---B---C---D main
             \
              E'---F' feature
```

The feature commits are replayed on top of the latest `main`.

### Why use rebase?

Rebase is useful when I want a clean, linear project history.

For example, if `main` has advanced while I have been developing a feature:

```text
A---B---C---F---G main
 \
  D---E feature
```

I can update the feature branch with:

```bash
git checkout feature
git fetch origin
git rebase origin/main
```

The history then becomes approximately:

```text
A---B---C---F---G---D'---E' feature
```

The feature is now based on the latest version of `main`.

### Important rebase rule

Rebase rewrites commit history. Therefore, I do not normally rebase commits that other developers are already using from a shared branch.

Rebase is especially suitable for my own local feature branch before it is shared or merged.

### Resolving a rebase conflict

If Git reports a conflict during rebase:

1. Open the conflicting file.
2. Resolve the conflict.
3. Stage the resolved file:

```bash
git add <file>
```

4. Continue the rebase:

```bash
git rebase --continue
```

To cancel the entire rebase:

```bash
git rebase --abort
```

## 15. Squashing Commits

During development, one feature can generate many small commits:

```text
Add planets page
Fix typo
Fix CSS
Fix another typo
Update heading
Final fix
```

These commits can be useful during development but unnecessary in the final project history.

Squashing combines several commits into one logical commit.

### Interactive rebase

For example, to edit the last four commits:

```bash
git rebase -i HEAD~4
```

Git opens an editor containing something similar to:

```text
pick a123456 Add planets page
pick b234567 Fix typo
pick c345678 Fix CSS
pick d456789 Update heading
```

This can be changed to:

```text
pick a123456 Add planets page
squash b234567 Fix typo
squash c345678 Fix CSS
squash d456789 Update heading
```

Git then combines the commits and allows creation of one final commit message.

### Practical use case

A feature branch might contain:

```text
commit 1: Add planets HTML
commit 2: Correct HTML
commit 3: Add CSS
commit 4: Fix CSS
commit 5: Correct spelling
```

Before creating a pull request, I may want the history to contain one meaningful commit such as:

```text
Add planets feature
```

The command is:

```bash
git rebase -i HEAD~5
```

and the unnecessary intermediate commits can be squashed.

A common workflow is:

1. Create a feature branch.
2. Make several commits.
3. Update the feature branch from `main` using rebase.
4. Squash development commits when appropriate.
5. Push the cleaned-up branch.
6. Create a Pull Request.

This produces a cleaner and easier-to-understand project history.

## 16. Stash

`git stash` temporarily saves uncommitted changes so that I can work on something else without committing incomplete work.

It is useful when I need to:

- switch branches;
- pull updates;
- investigate another problem;
- temporarily put unfinished work aside.

Save current changes:

```bash
git stash
```

This normally stashes changes to tracked files.

To include untracked files:

```bash
git stash -u
```

List stashes:

```bash
git stash list
```

Show the latest stash:

```bash
git stash show
```

Restore the latest stash and remove it from the stash list:

```bash
git stash pop
```

Restore a stash but keep it in the stash list:

```bash
git stash apply
```

Delete a stash:

```bash
git stash drop
```

Delete all stashes:

```bash
git stash clear
```

### Stash workflow example

Suppose I have unfinished local changes but need to update the branch:

```bash
git stash
git pull origin main
git stash pop
```

Conceptually:

```text
Unfinished work
      │
      │ git stash
      ▼
Clean working directory
      │
      │ git pull
      ▼
Updated project
      │
      │ git stash pop
      ▼
Unfinished work restored
```

## 17. Tags and Versions

Tags are used to mark specific commits, often to identify releases:

```text
v1.0
v1.1
v2.0
```

Create a lightweight tag:

```bash
git tag v1.0
```

Create an annotated tag, which is recommended for releases:

```bash
git tag -a v1.0 -m "Release version 1.0"
```

Tag a specific commit:

```bash
git tag -a v1.0 <COMMIT_HASH> -m "Tagging commit"
```

List tags:

```bash
git tag
```

Push tags to GitHub:

```bash
git push origin --tags
```

### Inspect a specific version

To see the repository as it was at a tag:

```bash
git checkout tags/v1.0
```

This normally puts Git into a detached HEAD state.

I can use this state to inspect files, run the program, compare an old version, or investigate historical code. I should avoid making normal development commits while in detached HEAD.

### Create a branch from a tag

If I want to modify an old version:

```bash
git checkout -b fix-from-v1.0 tags/v1.0
```

### Compare tags

To compare two versions:

```bash
git diff v1.0 v2.0
```

This shows the differences between the two tagged versions.

## 18. Cooperation Using GitHub

A typical cooperation scenario can involve several developers working from one GitHub repository:

```text
                 GitHub
                    │
              main repository
                    │
          ┌─────────┼─────────┐
          │         │         │
     Developer A Developer B Developer C
          │         │         │
         main    feature-A  feature-B
```

### Typical cooperation workflow

#### Step 1 — Clone the repository

Each developer obtains a local copy:

```bash
git clone https://github.com/<USERNAME>/<REPOSITORY>.git
```

#### Step 2 — Update `main`

```bash
git checkout main
git pull origin main
```

#### Step 3 — Create a feature branch

```bash
git checkout -b feature-planets
```

#### Step 4 — Make changes

Edit the required files and check the status:

```bash
git status
```

#### Step 5 — Commit changes

```bash
git add .
git commit -m "Add planets page"
```

#### Step 6 — Update the feature branch

Before submitting the work, update the branch from `main`:

```bash
git fetch origin
git rebase origin/main
```

Resolve any conflicts if necessary.

#### Step 7 — Push the feature branch

```bash
git push -u origin feature-planets
```

#### Step 8 — Create a Pull Request

On GitHub, create a Pull Request from:

```text
feature-planets
      ↓
main
```

Other developers can review the changes.

#### Step 9 — Merge the Pull Request

After the review is complete, the feature branch can be merged into `main`.

#### Step 10 — Update local `main`

After the merge:

```bash
git checkout main
git pull origin main
```

## 19. My Practical Feature-Branch Workflow

A practical workflow for individual development is:

```bash
git checkout main
git pull origin main

git checkout -b feature-new-function

# Work on the feature

git add .
git commit -m "Add new function"

# Update the branch before submitting

git fetch origin
git rebase origin/main

# If necessary, squash several development commits

git rebase -i HEAD~N

git push -u origin feature-new-function
```

Then I create a Pull Request on GitHub.

For a website, the local preview can be part of the cycle before committing and publishing:

```text
Edit Markdown / website files
          ↓
Preview locally
          ↓
git status
          ↓
git add
          ↓
git commit
          ↓
git fetch / git rebase
          ↓
git push
          ↓
Pull Request / merge when appropriate
          ↓
GitHub Pages
```

## 20. Git Workflow — The Big Picture

The main Git concepts can be summarized as:

```text
GitHub
   ▲
   │ push
   │
┌──┴─────────────┐
│ Local Git      │
│ Repository     │
└──▲─────────────┘
   │ commit
┌──┴─────────────┐
│ Staging Area   │
└──▲─────────────┘
   │ add
┌──┴─────────────┐
│ Working        │
│ Directory      │
└────────────────┘
```

A typical development cycle is:

```text
Update main
    ↓
Create feature branch
    ↓
Modify files
    ↓
git add
    ↓
git commit
    ↓
git fetch / git rebase
    ↓
Squash commits if appropriate
    ↓
git push
    ↓
Pull Request
    ↓
Code review
    ↓
Merge into main
    ↓
Update local main
```

The key distinction between the main commands is:

```text
git add    → prepare changes for a commit
git commit → save changes in local history
git push   → upload commits to GitHub
git fetch  → download remote information
git pull   → download and integrate remote changes
git merge  → combine branch histories
git rebase → replay commits on a new base
git stash  → temporarily store unfinished changes
git tag    → mark a particular version
```

A useful rule of thumb is:

- Use **merge** when preserving the exact branch history is important.
- Use **rebase** when updating a feature branch and maintaining a cleaner linear history is more useful.
- Use **squash** when several small development commits should become one meaningful commit.
- Avoid rebasing shared or public history unless the whole team agrees.

## 21. Quick Reference

### Repository

```bash
git init
git clone <URL>
git status
```

### Configuration

```bash
git config --global user.name "<YOUR_NAME>"
git config --global user.email "<YOUR_EMAIL>"
git config --global --list
git config --list --show-origin
git config --global -e
```

### Changes

```bash
git add .
git reset
git commit -m "message"
```

### History

```bash
git log
git log --oneline
git log --oneline --graph --decorate --all
```

### Branches

```bash
git branch
git checkout -b <BRANCH_NAME>
git checkout <BRANCH_NAME>
git branch -d <BRANCH_NAME>
```

### Remote repository

```bash
git remote -v
git remote add origin <URL>
git remote set-url origin <URL>
```

### Synchronization

```bash
git fetch origin
git pull origin main
git push origin main
```

### Merge and rebase

```bash
git merge <BRANCH_NAME>
git rebase <BRANCH_NAME>
git rebase origin/main
git rebase --continue
git rebase --abort
```

### Squashing

```bash
git rebase -i HEAD~N
```

Then change the selected commits from `pick` to `squash` where appropriate.

### Stash

```bash
git stash
git stash -u
git stash list
git stash show
git stash pop
git stash apply
git stash drop
git stash clear
```

### Tags

```bash
git tag
git tag v1.0
git tag -a v1.0 -m "Release version 1.0"
git push origin --tags
git checkout tags/v1.0
git diff v1.0 v2.0
```

## 22. Source and Scope

These notes are consolidated from three successive versions of my Git/GitHub notes.

The earlier versions contain practical command examples and notes from my own experiments. The later versions develop the material into a more structured explanation of Git concepts, branching, synchronization, rebasing, squashing, stashing, tags, cooperation, and the practical workflow.

The resulting document deliberately avoids reproducing credentials or personal access tokens that appeared in the earlier notes. Commands that require authentication use placeholders instead.

The document also keeps the website-publishing workflow at the level supported by the source notes: Markdown and local files are version-controlled with Git, pushed to GitHub, and can be previewed locally with Jekyll before publication through GitHub Pages.
