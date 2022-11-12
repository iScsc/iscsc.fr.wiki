## Versioning
iSCSC website versions follows the [Semantic Versioning](https://semver.org/) format.

## Version Bump procedure

### Automatic version bump

**TO BE IMPLEMENTED**
> waiting for [#27](https://github.com/iScsc/iscsc.fr/pull/27) to be merge!

### Manual version bump

After the last PR being merged, every other **merging** is **blocked**.

A version is chosen according to [Semantic Versioning](https://semver.org/).

From `main` a `X.Y.Z-version-bump` branch is created and switched on.  
*local repo copy must be up-to-date.*

Version is updated to `X.Y.Z` in `package.json` at repo root as well as `./frontend/package.json` and `./backend/package.json`.
```json
{
...
    "version" : "X.Y.Z"
...
}
```

A single commit is created including the above changes and titled `Bump to version X.Y.Z`.

The commit is tagged `vX.Y.Z` by using `git tag vX.Y.Z` no body is required.

The above commit and tag are pushed on `origin` and a PR is creatad.

The PR is review, approved and merged.

Development process can continue...

## Documentation about versioning, version bump, bumpers

 - [Semantic Versioning](https://semver.org/)
 - Tips for changelog [scripts](https://eridem.net/version-bumping-changelog-script-tips-for-your-ci-cd-pipelines)
 - A successful git branching model, [bump procedure example](https://nvie.com/posts/a-successful-git-branching-model/#creating-a-release-branch)
 - EdgeX DevOps manual bump [example](https://edgexfoundry.github.io/edgex-global-pipelines/html/tutorials/manual-bump/) : [video](https://asciinema.org/a/362534)