# Day 4 — Forking and Cloning

## 1. Forking

Forking means creating a personal copy of another developer's repository under our GitHub account.

Example:
- Original: eclipse-sw360/sw360
- My fork: ujjwal-0414/sw360

A fork allows contributors to work independently without requiring write access to the original repository.

## 2. Cloning

Cloning means downloading a remote Git repository to our local computer.

Command:

```bash
git clone https://github.com/ujjwal-0414/sw360.git
```

## 3. Fork vs Clone

| Fork | Clone |
|---|---|
| Creates a GitHub-side copy | Creates a local copy |
| Associated with your GitHub account | Stored on your computer |
| Done through GitHub | Done using git clone |

## 4. Origin vs Upstream

- origin: My personal GitHub fork.
- upstream: Original project's GitHub repository.

Commands:

```bash
git remote -v

git remote add upstream https://github.com/eclipse-sw360/sw360.git
```

## 5. Fetching Upstream Changes

```bash
git fetch upstream
```

This downloads commits and branch information from the original repository without automatically changing working files.

## 6. Synchronizing the Fork

```bash
git switch main
git merge --ff-only upstream/main
git push origin main
```

The first command selects main, the second performs a fast-forward-only update, and the third pushes the updated branch to my fork.

## 7. Practical Learning

- Successfully forked Eclipse SW360.
- Cloned my fork locally.
- Configured origin and upstream remotes.
- Fetched branches from upstream.
- Verified remote branches.
- Synchronized local main with upstream/main.
- Confirmed that the working tree was clean.

## 8. Important Learning

Forking creates a personal remote repository, while cloning creates a local repository. Origin normally points to my fork and upstream points to the original project.