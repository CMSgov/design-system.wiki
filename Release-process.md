# Steps for creating a new release

## Create a release commit

#### Increment package versions:

```
yarn run bump -- --type=prerelease
```

(See ["Versioning"](versioning) for more info) 

#### Build documentation and bundle assets:

```
yarn run build
```

#### Commit and push to `staging` branch:

```
git commit -a -m "Prepare release v[1.1.0]"
```

## Create a GitHub release

#### Create and merge a pull request against `master`

1. For the pull request title, use the version (ie. `v1.1.0`)
2. Merge using GitHub's "merge commit" option
   - For the commit **title**, use the version (ie. `v1.1.0`)
   - For the commit **description**, enter the pull request's number. (You can simply move the default merge commit title to the description).

#### Create a release

1. Draft a new release on GitHub
2. For the tag, use the format `v*` (ie. `v1.1.0`)
3. For the title, use the release number (ie. `1.1.0`)
4. Publish the release

## Publish to NPM

From the root of your local git repo, run the following to publish the release to NPM.

```
./scripts/publish.sh
```