# Git in Depth

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** basic Git (clone, commit, push, pull, branch), file 02 (CI/CD)

## Why it matters

Everyone uses Git. Few people **understand** it. When something goes wrong (a bad merge, a lost
commit, a secret pushed by mistake, a bug that appeared "sometime last month"), the person who
understands Git's model fixes it in minutes. Others lose a day or make it worse.

Seniors also shape **how the team uses Git**: branching strategy, commit messages, PR size,
protected branches. These decisions affect review speed and release safety.

---

## 1. The model: snapshots, not diffs

Git stores **objects** in `.git/objects`, each identified by a hash of its content:
- **blob:** a file's content (no name).
- **tree:** a directory, listing names → blobs / trees.
- **commit:** a pointer to a **tree** (the full snapshot), parent commit(s), the author, the
  committer and the message.
- **tag (annotated):** a named, signed pointer to a commit.

**Refs** are names that point to commits:
- `refs/heads/main` (a branch),
- `refs/remotes/origin/main` (the last known state of the remote),
- `refs/tags/v2.3.0`.
- `HEAD` points to the current branch (or directly to a commit, called "detached HEAD").

```bash
git cat-file -p HEAD            # see the commit object: tree, parent, author, message
git cat-file -p HEAD^{tree}     # see the tree
git log --oneline --graph --all --decorate   # the whole history as a graph
```

**Key consequences:**
- A **branch is just a movable pointer**. Creating one is free.
- A commit is **immutable**. "Changing" a commit (amend, rebase) creates **new** commits with new
  hashes. The old ones still exist until garbage collection, which is why you can recover them.
- **Three areas:** the working tree (your files), the **index / staging area** (the next
  snapshot), and the repository (commits). `git add -p` stages parts of files, so you can make
  clean commits.

---

## 2. Merge vs rebase

**Merge:** creates a merge commit with two parents. History shows exactly what happened.
**Rebase:** replays your commits on top of another base, so history is linear. It creates new
commits.

```bash
# update your feature branch with main
git fetch origin
git rebase origin/main          # linear; resolve conflicts commit by commit
# or
git merge origin/main           # one merge commit; conflicts resolved once
```

**The golden rule:** **don't rebase commits that others have based work on** (shared branches,
`main`). Rebasing your own feature branch before review is fine. Then push with
`git push --force-with-lease` (never plain `--force`: `--force-with-lease` refuses to push if
someone else pushed meanwhile).

**PR merge strategies (GitHub):**
- **Squash and merge:** one commit per PR on `main`. Clean history, but loses the inner commits.
  Common in app teams.
- **Rebase and merge:** keeps each commit, linear.
- **Merge commit:** keeps everything, including the merge structure.
Choose one per repository and configure it in the branch settings.

---

## 3. Rewriting your own history (before you share it)

```bash
git commit --amend                 # fix the last commit (message or content)
git add -p && git commit --fixup=<sha>   # a fix for an earlier commit
git rebase -i --autosquash origin/main   # squashes fixups into their targets automatically
```

**Interactive rebase** (`git rebase -i`) lets you `pick`, `reword`, `edit`, `squash`, `fixup`,
`drop` and reorder commits. Use it to turn "wip", "fix", "fix again" into a few meaningful commits
before review.

**Other tools:**
- `git cherry-pick <sha>`: copy a commit to another branch, for example a hotfix from `main` to
  `release/2.3`. Use `-x` to record the origin in the message.
- `git revert <sha>`: create a new commit that undoes an old one. This is the **safe way to undo
  on shared branches**.
- `git reset`:
  - `--soft <sha>`: move the branch, keep the changes staged.
  - `--mixed <sha>` (the default): move the branch, keep the changes unstaged.
  - `--hard <sha>`: move the branch and **discard** the changes. Dangerous. Check `git status`
    and `git stash` first.
- `git restore <file>` / `git restore --staged <file>`: the clearer modern commands for
  discarding or unstaging (instead of `checkout --`).
- `git switch <branch>` / `git switch -c <new>`: the clearer modern commands for branches.

---

## 4. Recovering from mistakes

### reflog: your safety net
Every time `HEAD` moves, Git writes it to the **reflog** (local only, kept for about 90 days by
default).

```bash
git reflog
# a1b2c3d HEAD@{0}: reset: moving to HEAD~3      ← the mistake
# 9f8e7d6 HEAD@{1}: commit: Add appointment filters ← what you lost
git branch rescue 9f8e7d6          # or: git reset --hard 9f8e7d6
```

**Common rescues:**

| Problem | Fix |
|---|---|
| "I reset --hard and lost commits" | `git reflog`, then branch or reset to the old sha |
| "I committed on main instead of a branch" | `git branch feature` → `git reset --hard origin/main` (on main) → `git switch feature` |
| "My rebase went wrong" | `git rebase --abort` during it, or `git reset --hard ORIG_HEAD` / reflog afterwards |
| "I deleted a branch" | find its last sha in `git reflog`, then `git branch name <sha>` |
| "Bad commit already on main" | `git revert <sha>` (never rewrite shared history) |
| "Merge conflict mess" | `git merge --abort`; try again with `git mergetool` or by hand |
| Lost stash | `git fsck --unreachable | grep commit` and look for the stash commit |

### A secret was committed (API key, keystore password, `google-services.json` with private data)
1. **Rotate the secret immediately.** Assume it's compromised the moment it was pushed. Bots
   scan GitHub in minutes.
2. Then remove it from history with **`git filter-repo`** (the recommended replacement for
   `filter-branch` / BFG), force-push, and ask everyone to re-clone.
3. Turn on **secret scanning and push protection** (GitHub), and add a pre-commit hook such as
   gitleaks.
Rewriting history without rotating is **not** a fix. Forks, clones and caches still have it.

---

## 5. Finding bugs with `git bisect`

"The appointment list became slow sometime in the last 200 commits." Bisect does a binary search
(about 8 steps for 200 commits).

```bash
git bisect start
git bisect bad                 # current commit is bad
git bisect good v2.1.0         # this tag was fine
# Git checks out a middle commit → test it → then:
git bisect good   # or: git bisect bad
# … repeat until Git prints the first bad commit
git bisect reset

# Fully automatic with a script that exits 0 = good, 1 = bad (125 = skip, e.g. doesn't compile):
git bisect run ./gradlew :feature:appointments:testDebugUnitTest --tests "*SortingTest*"
```

Bisect works best when **every commit builds**. That's another reason for small, clean commits.

**Other investigation tools:**
- `git log -S "functionName"` (the "pickaxe"): commits that added or removed that string.
- `git log -G "regex"`: commits whose diff matches a regex.
- `git log -L :functionName:path/File.kt`: the history of one function.
- `git blame -w -C -C -C file`: who last changed each line, ignoring whitespace and following
  moved code. Use `.git-blame-ignore-revs` to skip big formatting commits.
- `git log --follow file`: history across renames.

---

## 6. Useful everyday tools

- `git stash push -m "wip filters" -- path/` / `git stash list` / `git stash pop`: put work aside
  (prefer a WIP commit on a branch for anything longer than a few minutes).
- **`git worktree add ../medica-hotfix release/2.3`**: a second working directory on another
  branch, without stashing. Great for reviewing a PR or making a hotfix while a long Gradle build
  runs in the main folder.
- `git rerere` (`git config rerere.enabled true`): remembers how you resolved a conflict and
  reuses it. Helpful with long-lived branches and repeated rebases.
- `git range-diff`: compare two versions of a rebased branch ("what changed between review
  rounds?").
- `git switch -` : go back to the previous branch.
- `git commit --allow-empty -m "chore: trigger CI"`: re-run CI without changes (or better, use
  the CI's re-run button).
- **Aliases** in `~/.gitconfig`, for example `lg = log --oneline --graph --decorate --all`.

---

## 7. Team conventions

### Branching strategy
- **Trunk-based development** (recommended for most app teams): short-lived branches (1–3 days)
  merged into `main` often, with unfinished features behind **feature flags** (file 03, Phase 16
  file 04). Releases are cut from `main` as `release/x.y` branches or tags.
- **GitFlow** (develop, release, hotfix branches): heavier. It fits rare, scheduled releases, but
  it causes big merges and slow integration. Most mobile teams have moved away from it.
- **Release branches for mobile:** because app store releases are slow and staged, teams often
  cut `release/2.3`, stabilize there, and **cherry-pick** fixes from `main`, never the other way
  around without merging back.

### Commits and PRs
- **Commit messages:** a short imperative subject (≤ 50–72 characters), a blank line, then **why**
  in the body. Many teams use **Conventional Commits** (`feat:`, `fix:`, `refactor:`, `chore:`,
  `test:`) to generate changelogs and version numbers automatically.
- **Small PRs** (ideally < 400 changed lines) get reviewed faster and better (Phase 15 file 02).
  Split refactors from behavior changes.
- **Protected `main`:** required reviews, required CI checks, no force pushes, linear history if
  you squash. Use **CODEOWNERS** for the modules that need specific reviewers.
- **Signed commits** (GPG or SSH signing), so the "Verified" badge proves authorship. Some
  companies require it.
- **Tags for releases:** `v2.3.0` annotated tags matching `versionName`. CI builds the release
  from the tag (file 02).

### Repository hygiene
- A good `.gitignore` (`local.properties`, `/build`, `.idea/` except shared configs, `*.jks`,
  `google-services.json` if it's environment-specific).
- `.gitattributes` for line endings (`* text=auto`). This matters on Windows teams, where CRLF vs
  LF causes huge diffs.
- **Git LFS** for large binaries (design files, big test assets). Never commit APKs or build
  outputs.
- **Hooks:** pre-commit (ktlint / detekt format, gitleaks), commit-msg (Conventional Commits
  check). Share them with a tool or a Gradle task, since `.git/hooks` isn't versioned.
- **Big repositories:** `git clone --filter=blob:none` (partial clone), `sparse-checkout` for
  monorepos, and `git maintenance start` for background optimization.

---

## Pitfalls

- `git push --force` on a shared branch (use `--force-with-lease`, and only on your own branches).
- Rebasing `main` or another shared branch.
- `git reset --hard` without checking for uncommitted work.
- Only removing a leaked secret from history without rotating it.
- Huge PRs mixing formatting, refactoring and features.
- Long-lived feature branches that diverge for weeks.
- Commit messages like "fix", "update", "wip" on `main`.
- Committing build outputs, keystores, or `local.properties`.
- CRLF/LF chaos without `.gitattributes`.

---

## Interview questions

1. What are blobs, trees and commits? Why is a branch "cheap"?
2. Merge vs rebase: when do you use each, and what's the golden rule?
3. How do you recover commits after `git reset --hard`?
4. How do you find which commit introduced a bug among 500 commits?
5. Revert vs reset: when do you use each one?
6. A teammate pushed an API key. What do you do, in order?
7. Trunk-based development vs GitFlow for a mobile team?
8. What makes a good commit message and a good PR?
9. Why is `--force-with-lease` safer than `--force`?

---

## Exercises

1. **Explore objects.** In a test repo, use `git cat-file -p` to walk from `HEAD` to a tree to a
   blob. Draw the graph.
2. **Clean history.** Make 6 messy commits on a branch, then use `--fixup` + `rebase -i
   --autosquash` to turn them into 2 good commits. Compare with `git range-diff`.
3. **Disaster drills.** Practice each rescue from the table in section 4: reset --hard recovery,
   commit on the wrong branch, deleted branch, broken rebase.
4. **Bisect.** Introduce a failing test 30 commits back in a test repo, and find it with
   `git bisect run`.
5. **Team setup.** For MedicaProf: write a `CONTRIBUTING.md` with the branching strategy,
   Conventional Commits, PR size guidance, and protected-branch settings. Add `.gitattributes`,
   a gitleaks pre-commit hook, and `.git-blame-ignore-revs`.
6. **Worktree.** Use `git worktree` to review a PR in a second folder while your main branch
   builds.

---

## Resources (with what you'll learn there)

### Official documentation and books
- **Pro Git (Scott Chacon, Ben Straub), free online**: https://git-scm.com/book/en/v2
  - The complete reference. Chapters 3 (branching), 7 (tools: rewriting history, reset
    demystified, rerere, debugging with bisect) and 10 (Git internals: objects, refs, packfiles)
    are essential.
- **Git reference documentation**: https://git-scm.com/docs
  - Every command's options (`rebase`, `reflog`, `bisect`, `worktree`, `range-diff`).
- **GitHub Docs: About protected branches / rulesets / CODEOWNERS**: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository
  - Required reviews and checks, merge methods, and code owners.
- **GitHub Docs: Removing sensitive data from a repository**: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository
  - Rotating first, then `git filter-repo`, and what GitHub support must clear.
- **GitHub: Secret scanning and push protection**: https://docs.github.com/en/code-security/secret-scanning
  - Blocking secrets before they're pushed.
- **git-filter-repo**: https://github.com/newren/git-filter-repo
  - The recommended tool for rewriting history (removing files and secrets).
- **Conventional Commits specification**: https://www.conventionalcommits.org/
  - The commit message format and how it maps to semantic versioning.
- **trunkbaseddevelopment.com**: https://trunkbaseddevelopment.com/
  - Trunk-based development explained, with branch-for-release and feature flag practices.

### Articles and talks (search by exact title)
- **"How to Write a Git Commit Message"** (Chris Beams)
  - The seven rules of a great commit message, with examples.
- **"Commits are snapshots, not diffs"** (Derrick Stolee, GitHub blog, part of the "Git's database internals" series)
  - Why Git's object model works the way it does, and how it affects performance.
- **"Oh Shit, Git!?!"**: https://ohshitgit.com/
  - Short recipes for the most common Git mistakes.
- **"Git from the Bottom Up"** (John Wiegley)
  - Builds Git understanding from blobs and trees upward.
- **"Think Like (a) Git"**: https://think-like-a-git.net/
  - A visual guide to branches, reachability, and why rebase works the way it does.
- **Julia Evans's Git zines and blog posts** (jvns.ca, for example "Inside .git", "git rebase: what can go wrong?")
  - Clear, illustrated explanations of confusing Git behavior.
- **"A successful Git branching model"** (Vincent Driessen, with his 2020 note of reflection)
  - The original GitFlow article. Its author's note explains why it doesn't fit continuously
    delivered software.
- **"Stacked diffs / stacked PRs"** (Graphite blog, "Stacked diffs versus trunk-based development")
  - A workflow for splitting big features into small dependent PRs.

---

## Checklist

- [ ] I can explain Git's object model and why branches are cheap
- [ ] I rebase my own branches cleanly and never rewrite shared history
- [ ] I can recover lost work with reflog and fix common mistakes
- [ ] I can find a regression with `git bisect run`
- [ ] I know the right response to a leaked secret
- [ ] My team has written conventions for branches, commits, PRs and protection rules

## My notes

_Write your 5-line summary here after finishing the file._
