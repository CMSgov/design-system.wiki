Both the `docs` and `core` package should reflect the same version number.

To automatically increment the package versions, run:

```
yarn run prerelease
```

By default this does a patch version increment. For example, if the package version was `1.0.0`, it would become `1.0.1`.

To do a minor version increment, run the following: 

```
yarn run prerelease -- --type=minor
```

This would increment `1.0.0` to `1.1.0`

To do a major version increment, run the following: 

```
yarn run prerelease -- --type=major
```

This would increment `1.0.0` to `2.0.0`