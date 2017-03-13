Both the `docs` and `core` package should reflect the same version number.

## Semantic Versioning

#### Patch release

Bug fixes and other minor changes: Increment the last number, e.g. `1.0.1`

Example changes:

- Backwards compatible Sass bug fixes
- Tiny visual changes to make the UI more consistent

#### Minor release
Backwards compatible new functionality, newly deprecated APIs, or substantial new functionality/improvements to private code: Increment the middle number, e.g. `1.1.0`

Example changes: 

- Addition of a new component
- New classes, global variables, mixins, functions, or deprecated code
- Minor visual changes to existing components

#### Major release

Changes which break backwards compatibility: Increment the first number, e.g. `2.0.0` 

Example changes: 

- Renamed or removed classes, mixins, functions, placeholders, or global variables. 
- Major visual changes to existing components


## Auto-increment package versions

```
yarn run bump
```

By default this does a patch version increment. For example, if the package version was `1.0.0`, it would become `1.0.1`.

To do a minor version increment, run the following: 

```
yarn run bump -- --type=minor
```

This would increment `1.0.0` to `1.1.0`

To do a major version increment, run the following: 

```
yarn run bump -- --type=major
```

This would increment `1.0.0` to `2.0.0`

To do a prerelease version increment, run the following:

```
yarn run bump -- --type=prerelease
```

This would increment `1.0.0-alpha.1` to `1.0.0-alpha.2`