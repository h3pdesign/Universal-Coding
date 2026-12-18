## Branch protection and signed commits

- `main` is protected by a GitHub ruleset: it can't be deleted or force-pushed.
- Every commit that reaches `main` must be signed (shown as Verified on GitHub).
- If a branch has unsigned commits, open a pull request and squash-merge it on GitHub, which signs the result. Merge commits and rebase merges would bring in unsigned commits and be refused.
