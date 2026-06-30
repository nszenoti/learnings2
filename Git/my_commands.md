
to get latest commit of branch
`git rev-parse branchname`

is ancestor
`git merge-base --is-ancestor c1 p1   # true`

```bash
# Get the latest commit hash from the "most ahead" branch
git for-each-ref --sort=-committerdate --format='%(refname:short)' --contains=<your-commit> refs/remotes | head -1 | xargs git rev-parse --short
```


get commits of file by date in current branch
```
git log --oneline --date=short -- path/to/file
```

git merge-base prerelease/zma temp/zma
// # Find the point where temp/zma branched off from prerelease/zma
```
git merge-base prerelease/zma temp/zma
```
