# Git and GitHub Interview Mastery

## Git Fundamentals

**Q1: What is the difference between Git and GitHub?**

**Answer:**
```
Git:
- Version control system
- Software installed on your computer
- Tracks changes in code locally
- Works offline

GitHub:
- Cloud platform for hosting Git repositories
- Provides remote storage for Git repositories
- Adds collaboration features (pull requests, issues)
- Web-based interface

I use Git locally to track my code changes, and push to GitHub for backup and team collaboration.
```

---

**Q2: Explain Git branching strategy.**

**Answer:**
```
Common branching strategy I follow:

main (or master):
- Production-ready code
- Always stable
- Protected branch

develop:
- Integration branch for features
- Code ready for testing

feature/*:
- Individual feature development
- Branched from develop
- Example: feature/user-login

hotfix/*:
- Critical production bugs
- Branched from main
- Merged back to both main and develop

release/*:
- Preparing for production release
- Bug fixes and release preparations

Workflow:
feature → develop → main
hotfix → main + develop
```

**Memory Hook:** "Git-Flow: main, develop, feature, hotfix, release"

---

**Q3: Merge vs Rebase**

**Answer:**
```
Merge:
- Combines two branches, keeps history of both
- Creates a merge commit
- Preserves complete branch history
- Safer for shared branches

```
git checkout main
git merge feature-branch
```

Rebase:
- Moves branch commits to the tip of another branch
- Rewrites commit history
- Cleaner, linear history
- Use only on local/unshared branches

```
git checkout feature-branch
git rebase main
```

When to use:
- Merge: When merging feature branches to develop/main
- Rebase: When updating local feature branch with latest main

I use merge for team collaboration, rebase for cleaning up my local commits.
```

**Common Follow-up:** "What happens if rebase causes conflicts?"
**Answer:** "I resolve conflicts in each commit as Git stops at each conflicting commit. After fixing, I use git rebase --continue."

---

## Pull Requests

**Q4: What is a Pull Request?**

**Answer:**
```
A Pull Request (PR) is a request to merge code from one branch to another.

PR workflow:
1. Create feature branch from develop
2. Make changes and commit
3. Push branch to GitHub
4. Create Pull Request on GitHub
5. Team members review code
6. Address review comments
7. Merge after approval

Benefits:
- Code review by team
- Discussion and feedback
- Automated tests run before merge
- Documentation of changes
```

---

**Q5: What makes a good Pull Request?**

**Answer:**
```
Good PR checklist:

1. Clear title and description
   - What does this PR do?
   - Why is it needed?
   - How to test?

2. Small and focused
   - One feature or fix per PR
   - Easy to review

3. Passes all CI checks
   - Tests passing
   - Linting clean

4. Self-documenting
   - Clear commit messages
   - Comments in code for complex logic

5. Ready for review
   - No "Work in Progress" without note
   - All changes committed

Example PR description:
```
## Changes
- Added user authentication endpoint
- Created JWT token generation

## Testing
- Unit tests added for auth module
- Tested login with valid/invalid credentials

## Related Issues
Fixes #123
```
```

---

## GitHub Actions

**Q6: What is GitHub Actions?**

**Answer:**
```
GitHub Actions is a CI/CD platform integrated with GitHub.

It allows you to:
- Automate workflows on code changes
- Build, test, and deploy applications
- Run on events like push, pull request, schedule

Basic workflow file (.github/workflows/ci.yml):
```
name: CI Pipeline
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run tests
        run: npm test
```

I use GitHub Actions to run tests and deploy my applications automatically when I push code.
```

---

**Q7: Explain GitHub Actions workflow structure.**

**Answer:**
```
Workflow components:

on:
- Trigger events (push, pull_request, schedule, workflow_dispatch)

jobs:
- Collection of steps that run together
- Can run in parallel or sequentially
- Each job runs on a runner (ubuntu-latest, windows-latest, macos-latest)

steps:
- Individual tasks in a job
- Can use actions (pre-built steps) or shell commands

Example with multiple jobs:
```
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    needs: lint  # Runs after lint job
    steps:
      - uses: actions/checkout@v3
      - run: npm test

  deploy:
    runs-on: ubuntu-latest
    needs: test  # Only runs if test passes
    if: github.ref == 'refs/heads/main'
    steps:
      - run: ./deploy.sh
```
```

---

## Conflict Resolution

**Q: How do you resolve merge conflicts?**

**Answer:**
```
When conflicts occur:

1. Identify conflicted files:
```
git status
```

2. Open conflicted file - look for markers:
```
<<<<<<< HEAD
Your changes
=======
Incoming changes
>>>>>>> branch-name
```

3. Resolve manually:
   - Decide which code to keep
   - Or combine both changes
   - Remove the marker lines

4. Mark as resolved:
```
git add <filename>
```

5. Complete the merge:
```
git commit
# Or for rebase:
git rebase --continue
```

Prevention:
- Communicate with team before working on same files
- Pull latest changes before starting work
- Use smaller, focused commits
```

---

## Common Git Commands

```
# Basic commands
git init                    # Initialize repository
git clone <url>             # Clone repository
git status                  # Check status
git add <file>              # Stage file
git add .                   # Stage all changes
git commit -m "message"     # Commit changes
git push                    # Push to remote
git pull                    # Pull and merge
git fetch                   # Download without merging

# Branching
git branch                  # List branches
git branch <name>           # Create branch
git checkout <branch>       # Switch branch
git checkout -b <name>      # Create and switch
git merge <branch>          # Merge branch
git branch -d <name>        # Delete branch

# History
git log                     # View commit history
git log --oneline           # Compact history
git log --graph --oneline   # Visual branch history
git show <commit>           # Show commit details
git diff                    # Show unstaged changes
git diff --staged           # Show staged changes

# Undoing changes
git checkout -- <file>      # Discard changes
git reset HEAD <file>       # Unstage file
git reset --soft HEAD~1     # Undo commit, keep changes
git reset --hard HEAD~1     # Undo commit and changes (dangerous)
git revert <commit>         # Create revert commit

# Remote operations
git remote -v               # List remotes
git remote add origin <url> # Add remote
git push -u origin main     # Push and set upstream
git push --force            # Force push (use carefully)
git fetch --all             # Fetch all remotes

# Stashing
git stash                   # Stash changes
git stash list              # List stashes
git stash pop               # Apply and remove stash
git stash apply             # Apply without removing
git stash drop              # Delete stash

# Rebasing
git rebase <branch>         # Rebase onto branch
git rebase -i HEAD~3        # Interactive rebase last 3 commits
git rebase --continue       # Continue after conflict
git rebase --abort          # Abort rebase
```

---

## Git Best Practices

```
DO:
- Write clear commit messages
- Commit frequently with logical units
- Pull before pushing
- Use branches for features
- Review code before merging
- Keep main branch stable
- Use .gitignore for unnecessary files

DON'T:
- Commit directly to main
- Force push to shared branches
- Commit large binary files
- Leave broken code in commits
- Ignore merge conflicts
- Commit sensitive information (passwords, keys)

Commit message format:
```
type(scope): description

[optional body]

[optional footer]
```

Types: feat, fix, docs, style, refactor, test, chore

Example:
```
feat(auth): add JWT token validation

- Implement token verification middleware
- Add token expiration handling
- Write unit tests for validation

Closes #42
```
```

---

## GitHub Features

```
Pull Requests:
- Code review process
- Automated checks
- Discussion thread
- Merge options (merge, squash, rebase)

Issues:
- Bug tracking
- Feature requests
- Project management
- Milestones and labels

Actions:
- CI/CD automation
- Custom workflows
- Marketplace actions
- Self-hosted runners

Projects:
- Kanban boards
- Task tracking
- Sprint planning

Wiki:
- Documentation
- Team knowledge base
```

---

## Common Scenarios

**Scenario: "You accidentally committed sensitive information. How do you fix it?"**

**Answer:**
```
If committed but not pushed:

1. Remove the sensitive file from the commit:
```
git rm --cached sensitive-file
git commit --amend --no-edit
```

2. Or amend the commit to remove the content:
```
git reset --soft HEAD~1
git rm sensitive-file
git commit -m "original message"
```

If already pushed to remote:

1. Remove from history (rewrites history):
```
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch sensitive-file" \
  --prune-empty --tag-name-filter cat -- --all
```

2. Force push (WARNING: affects team):
```
git push --force --all
```

3. Better approach - rotate the secret immediately and notify team

Prevention:
- Use .gitignore for sensitive patterns
- Use pre-commit hooks to scan for secrets
- Never commit .env files with real values
```

---

**Scenario: "How do you handle a large file committed by mistake?"**

**Answer:**
```
If not pushed yet:

1. Remove from staging:
```
git reset HEAD large-file.zip
```

2. Remove from working directory or move elsewhere
```
git checkout -- large-file.zip
```

If already pushed:

1. Use BFG Repo-Cleaner (easier than filter-branch):
```
bfg --strip-blobs-bigger-than 100M
git reflog expire --expire=now --all
git gc --prune=now --aggressive
git push --force
```

2. Or use git filter-repo:
```
git filter-repo --strip-blobs-bigger-than 100M
```

After cleanup:
- Notify team members to re-clone or reset
- Add file size limits in pre-commit hooks
- Consider Git LFS for large files going forward

Prevention:
- Configure Git LFS for binary files
- Add pre-commit hooks to reject large files
- Set up CI checks for file sizes
```