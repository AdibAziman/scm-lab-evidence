# Session 1 Reflection

ADIB AZIMAN BIN HOSSEN | Student ID: 97930

## Q1 Why is commit history useful when maintaining software

A commit history makes maintenance easier because it records what changed and lets me compare earlier versions. For example, if the student details in README.md became incorrect, I could inspect commit 56d5c5a, "Add student name to README", to see when those details were introduced. Commit 6930944 contains the original README, while e2df76a adds the ignore rules, so each change has a separate purpose. This makes it easier to investigate a problem and choose the relevant change to correct or revert.

## Q2 What is the difference between Git and GitHub

Git is the version control program that stores commits and manages branches on my computer. My local scm-lab-evidence repository recorded the README, ignore rules and Session 1 notes before those commits were pushed online. GitHub hosts the remote scm-lab-evidence repository and the separate skills-introduction-to-github exercise repository. The Skills repository also uses GitHub pull requests and Actions to guide and check the exercise, which are services beyond Git's local history management.

## Q3 What risk does using a branch and pull request reduce

Using my-first-branch kept the new PROFILE.md file separate from main until it was ready to merge. Pull request #2 showed the proposed change and gave a place to inspect it before accepting it. This reduces the risk of introducing an unchecked or incomplete change directly into the main version. A branch and pull request support review, but they do not automatically guarantee that a change is correct.

## Q4 Which commands changed the computer and which changed GitHub

The commands git init, git add, git commit, git switch, git merge, git branch -d and git restore changed only the local repository or working files. Commands such as git status, git diff and git log inspected local information, while git remote add saved the remote address locally without uploading anything. Git clone and git pull downloaded from GitHub and changed local files or references, but did not change the GitHub repository. Git push uploaded the local commits, including "Add teammate file", and changed the GitHub repository; the GitHub CLI commands that created the exercise branch, file and pull request, and merged the pull request, also changed GitHub.

## Corrected concept table

| Term | Definition |
| --- | --- |
| Repository | A Git repository stores a project's recorded snapshots and the information needed to follow its history. |
| Working tree | The working tree is the set of checked-out project files I can see and edit. |
| Staging area | The staging area holds the selected file content that will go into the next commit. |
| Commit | A commit records a project snapshot together with its message, author, time and parent history. |
| Branch | A branch is a movable name pointing to a commit, allowing a separate line of work. |
| Merge | A merge brings another branch's history into the current branch, sometimes by moving its pointer forward. |
| Remote | A remote is a configured name and address for another repository, such as origin on GitHub. |
| Push | Push sends local commits and reference updates to a remote repository. |
| Pull | Pull fetches remote updates and integrates them into the current branch using the configured method. |
| Clone | Clone creates a local copy of an existing repository with its history and a configured remote. |

## File lifecycle

A new README.md was untracked until git add selected it for the staging area. After the first commit it was tracked and unmodified. Adding the student details made it modified; staging and committing recorded the next snapshot. The later junk line was an unstaged modification, so git restore README.md returned the working file to its committed content.

## Self check answers

1. After git add and before git commit, the selected content is in the staging area; it is not yet a new commit.
2. git switch -c NAME creates NAME at the current commit and switches to it.
3. A commit saves a snapshot locally; push sends commits to the remote.
4. session1/notes.md disappeared on main because main did not contain that branch's commit before the merge.
5. The -u option sets the upstream tracking relationship, allowing later git push and git pull without naming the remote and branch.
6. Git manages version history; GitHub hosts repositories and adds collaboration services such as pull requests and Actions.

## Method and repository links

Method: Git command line for the local lab and push, clone and pull; GitHub CLI for the guided Skills repository operations; browser for evidence capture.

- Skills repository: https://github.com/AdibAziman/skills-introduction-to-github
- Exercise pull request: https://github.com/AdibAziman/skills-introduction-to-github/pull/2
- Evidence repository: https://github.com/AdibAziman/scm-lab-evidence

## References

- Practical Activity 1 Git Fundamentals and Repository Operations, TMA4093, Parts 1 to 5 and Appendix A.
- Pro Git, Recording Changes to the Repository: https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository
- Git learning videos: https://git-scm.com/videos
