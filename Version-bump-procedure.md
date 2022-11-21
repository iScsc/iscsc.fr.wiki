## The versioning method
iSCSC website versions follows the [Semantic Versioning](https://semver.org/) format.

## The *Version Bump* procedure
> this page is up-to-date with [#27](https://github.com/iScsc/iscsc.fr/pull/27) and [`1087a26`](https://github.com/iScsc/iscsc.fr/commit/1087a26ffe116ebf71eb429d90f771e08697abc3)
 ### Automatic version bump
After the last PR was merged, every other **opened PR** is **blocked**.  
A version is chosen according to [Semantic Versioning](https://semver.org/).

**At the root of the repo**, run 
```shell
./bump.sh vX.Y.Z
```
The script will check your dependencies, check the supplied version semantic, checkout at `origin/main` and create a branch.  
It will then bump `./frontend` and `./backend` versions and commit, and finally bump the root version, commit, tag and **try** to push it to `git@github.com:iScsc/iscsc.fr.git`, you may be prompted for you're `ssh` key passphrase.  
:warning: you need to have cloned the repo with the `ssh` protocol to use `ssh` to push: you can check that `git remote -v` gives you `git@github.com:iScsc/iscsc.fr.git`  
:warning: If the push fails you'll have to push yourself, but the script will echo the required command.

Once you've pushed, go to the [iScsc/iscsc.fr GitHub](https://github.com/iScsc/iscsc.fr/pulls) and create the PR, named `Bump to version X.Y.Z`.

The PR is then reviewed, approved and merged.  
Development process can continue...

### Manual version bump
As for the automatic version bump, after the last PR was merged, every other **opened PR** is **blocked**.  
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

The above commit and tag are pushed on `origin` and a PR is created.

The PR is then reviewed, approved and merged.  
Development process can continue...

## Documentation about versioning, version bump, bumpers

 - [Semantic Versioning](https://semver.org/)
 - Tips for changelog [scripts](https://eridem.net/version-bumping-changelog-script-tips-for-your-ci-cd-pipelines)
 - A successful git branching model, [bump procedure example](https://nvie.com/posts/a-successful-git-branching-model/#creating-a-release-branch)
 - EdgeX DevOps manual bump [example](https://edgexfoundry.github.io/edgex-global-pipelines/html/tutorials/manual-bump/): [video](https://asciinema.org/a/362534)