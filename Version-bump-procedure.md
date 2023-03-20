## The versioning method
iSCSC website versions follows the [Semantic Versioning](https://semver.org/) format.

## The *Version Bump* procedure
> this page is up-to-date with [#71](https://github.com/iScsc/iscsc.fr/pull/71) and [`5da6c41`](https://github.com/iScsc/iscsc.fr/commit/5da6c41300b710c25c6479f383404737c9be1cf2)
 ### Automatic version bump
After the last PR merged, a version is chosen according to [Semantic Versioning](https://semver.org/).  
*NOTE: other relatively small PRs don't need to be blocked*

**At the root of the repo**, run *(depending on the bump you want in `--patch`, `--minor` and `--major`)*
```shell
./scripts/bump.sh --patch|--minor|--major
```
*NOTE: run `./scripts/bump.sh -h` to see full help* 

The script will check your dependencies, check the consistency of the git tag and site version, checkout at `origin/main` and create a branch.  
It will then bump `./frontend` and `./backend` versions, bump the root version, commit and **try** to push it to the an `iScsc/iscsc.fr` remote, you may be prompted for you're `ssh` key passphrase.

:warning: you must have the `iScsc/iscsc.fr` remote in your git remotes, the script should detect automatically it, please fill in an issue in case of problems  
:warning: If the push fails you'll have to push yourself, but the script will echo the required command.

Once you've pushed, go to the [iScsc/iscsc.fr GitHub](https://github.com/iScsc/iscsc.fr/pulls) and create the PR, named `Bump to version X.Y.Z`.

The PR is then reviewed, approved and merged.

On the `iScsc/iscsc.fr` GitHub [releases](https://github.com/iScsc/iscsc.fr/releases) page click `Draft a new release`.  
**Tag and title** it `vX.Y.Z`, it should enable the `Generate release notes`, click it and `Publish` release.  
Development process can continue...

### Manual version bump
As for the automatic version bump, after the last PR merged, a version is chosen according to [Semantic Versioning](https://semver.org/).  
*NOTE: other relatively small PRs don't need to be blocked*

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

The above commit is pushed on `origin` and a PR is created.

The PR is then reviewed, approved and merged.

On the `iScsc/iscsc.fr` GitHub [releases](https://github.com/iScsc/iscsc.fr/releases) page click `Draft a new release`.  
**Tag and title** it `vX.Y.Z`, it should enable the `Generate release notes`, click it and `Publish` release.  
Development process can continue...

## Documentation about versioning, version bump, bumpers

 - [Semantic Versioning](https://semver.org/)
 - Tips for changelog [scripts](https://eridem.net/version-bumping-changelog-script-tips-for-your-ci-cd-pipelines)
 - A successful git branching model, [bump procedure example](https://nvie.com/posts/a-successful-git-branching-model/#creating-a-release-branch)
 - EdgeX DevOps manual bump [example](https://edgexfoundry.github.io/edgex-global-pipelines/html/tutorials/manual-bump/): [video](https://asciinema.org/a/362534)