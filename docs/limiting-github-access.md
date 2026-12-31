# Limiting the agent’s GitHub access

The agent needed to propose changes for review. My GitHub login had administrator access across my repositories. I didn’t want a mistake in one project to put the others at risk.

## Separate the push from the review

I replaced the administrator login for routine agent work. The agent now uses a different credential for each task:

- **Send commits.** The agent uses a separate deploy key for each repository. Before a push, it checks which repository GitHub recognizes. Afterward, it reads the remote branch and compares the commit with the one it reviewed.
- **Request review.** I chose a limited token for selected repositories. It can open and close pull requests. It has read-only access to repository contents and GitHub Actions results. I kept merges and repository settings for myself.

A deploy key identifies the repository, not the branch I approved. I still name the destination in the work order and review the change before merging.

## Could the same token merge the change?

On December 28, 2026, I authorized one merge attempt on a test pull request. The agent pushed a harmless text file with the repository’s deploy key, then opened the request with the limited token. The request was mergeable.

GitHub refused the merge with **403 Forbidden** because the token lacked write access to repository contents. The agent verified that the request was still unmerged and the default branch had not moved, then closed the request.

That refusal tested one action with one token. It didn’t test other ways to write to the repository.

## What I couldn’t verify

The agent found no copy of the old login in the locations it could check. I haven’t verified whether older backups contain copies or whether GitHub revoked the old authorization. Signing out locally doesn’t settle either question.
