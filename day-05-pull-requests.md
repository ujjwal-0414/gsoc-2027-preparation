# Day 5 — Pull Requests, Issues and Code Review

## 1. Pull Request

A Pull Request (PR) is a request to maintainers to review proposed changes and potentially merge them into the target branch.

## 2. GitHub Issues

GitHub Issues are used to:
- Report bugs.
- Suggest enhancements.
- Discuss project requirements.
- Track development tasks.

## 3. Code Review

Code review is the process of examining proposed code changes for:
- Correctness.
- Readability.
- Maintainability.
- Testing.
- Security.
- Performance.

## 4. Open-Source Contribution Workflow

1. Fork the original repository.
2. Clone your fork.
3. Add the original repository as upstream.
4. Create a feature branch.
5. Make focused changes.
6. Commit and push changes to origin.
7. Create a Pull Request.
8. Respond to maintainer feedback.
9. Merge after approval.

## 5. Important Commands

```bash
git switch -c feature/my-change
git status
git add .
git commit -m "Describe the change"
git push -u origin feature/my-change
```

## 6. Important Learnings

- A PR is a review request, not an automatic merge.
- Issues help contributors understand project requirements.
- Code review improves software quality.
- Pushing additional commits to an existing PR branch updates that PR.
- Good PR descriptions explain what changed and why.