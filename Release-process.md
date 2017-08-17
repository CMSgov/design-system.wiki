Below are the steps for creating a new release and publishing it to NPM.

## 1) Create a release commit

#### Run prepublish script

From the root of your local git repo, run the following to bump the [version](versioning), build the documentation, and transpile + bundle `dist` assets.

```
./scripts/prepublish.sh
```

#### Commit and push to `staging` branch:

```
git commit -a -m "Prepare release v[1.1.0]"
```

## 2) Create a GitHub release

#### Create and merge a pull request against `master`

1. For the pull request title, use the version (ie. `v1.1.0`)
2. Merge using GitHub's **merge commit** option
   - For the commit **title**, use the version (ie. `v1.1.0`)
   - For the commit **description**, enter the pull request's number. (You can simply move the default merge commit title to the description).

#### Create a release

1. Draft a new release on GitHub
1. For the tag, use the format `v*` (ie. `v1.1.0`)
1. For the title, use the release number (ie. `1.1.0`)
1. Follow the format below for the release notes, then publish.

  ```
  ## 🚀 Added
  ## 🚨 Breaking changes
  ## 💅 Changes
  ## 🛠 Fixed
  ## 📦 Internal
  ```

## 3) Publish to NPM

From the root of your local git repo, run the following to publish the release to NPM. This will run `npm publish` for each public package in `packages/`. 

You should only ever publish the `master` branch to NPM. The script mentioned below will checkout the `master` branch if it isn't currently the `HEAD`.

```
./scripts/publish.sh
```

## 4) Update the documentation website

Visit the "Docs site deploy process" page in Confluence for these instructions.