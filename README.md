How to install
	`brew install jj`

- Git compatibility
	- init on git a git repo
```bash
jj git init --colocate
```
- `jj st`
Shows working copy
Create files and show how they are already commited
This means that code is always saved
- `jj describe`, `jj new`, and `jj commit`
- `undo`
- The operation log `jj op log`, restore with `jj op restore`
- `jj split` and `jj squash`
- `jj edit`
- Rebasing and merging
	- Rebase `jj rebase -s xx -d xx`
	- Merge `jj new xx xx`
- Fixing conflicts
- branches or, no branch
	1. Create a bookmark on a revision
	2. Moving between branches
- Working with Github ([doc](https://jj-vcs.github.io/jj/latest/github/))
	- Fetch `jj git fetch`
	- Track a remote `jj bookmark track main@origin`
	- Push `jj git push` if there is already a bookmark, `jj git push -c @`
- Pros
	1. More saved state
	2. Easy undo
	3. Simpler to understand
	4. Conflicts do not block working
- Cons
	1. Readability of log in a big repo
	2. Maybe a bit less useful now that we have lazygit
- Tips
	- Use new everywhere
- Config
	- Add your email and username
	- Setup editor
	- Automatically push bookmarks without --allow-new
```toml
[git]
push-new-bookmarks = true
```
- More
  - `jj absorb`