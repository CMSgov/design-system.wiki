### Compile distribution assets

```
yarn run build
```

TODO: This can be moved to a CI once that's setup.

### Create a release commit

Increment package versions:

(See ["Versioning"](versioning) for more info) 

```
yarn run prerelease
```

Commit the release

```
git commit -a -m "Prepare release v[1.1.0]"
```

### Create a release

1. Draft a new release on GitHub
2. For the tag, use the format `v*` (ie. `v1.1.0`)
3. For the title, use the release number (ie. `1.1.0`)
4. Publish the release

### Publish to NPM

From the root of your git repo, run the following:

```
./scripts/publish.sh
```