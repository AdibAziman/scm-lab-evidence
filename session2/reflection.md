# Session 2 reflection

ADIB AZIMAN BIN HOSSEN | Student ID: 97930

## Q1 How do Issues and pull requests together support change control

An Issue records why a change is needed and the acceptance criteria used to check it. In Issue #1, the requested change was a traceability note with seven required fields. Pull request #2 linked the implementation to that request using Closes #1 and preserved the solo review comment, response and follow-up commit. Merging the PR closed the Issue automatically, so the reason, implementation, review and completion can be followed as one chain.

## Q2 Why did the local conflict happen and how could a team reduce such conflicts

Both branch-a and branch-b started from the same base file and changed its deployment target line differently. After branch-a set main to staging, merging branch-b could not automatically choose between staging and production. I resolved the content as staging first, with production only after approval, and committed the two-parent merge a5f7f3f. A team can reduce conflicts by agreeing who owns overlapping work, using small focused branches and integrating changes frequently, although pulling often cannot prevent every conflict.

## Q3 What would be lost by merging straight into main without a pull request

Direct changes to main would lose the dedicated place to inspect the diff and discuss feedback before integration. For this change, the review prompted explicit date-format and timezone guidance that the initial template did not contain. A direct commit could still reference an Issue and remain in Git history, but it would not provide this PR's review thread and controlled merge record. The solo Comment route documented a check without claiming independent approval, which GitHub does not allow authors to give their own PRs.

## Method

Git and GitHub CLI were used for repository operations and the guided exercise steps. Browser screenshots capture the bot completion messages, review discussion and closed Issue. The activity used the manual's solo-review route; no classmate review or approval is claimed.
