> :bulb: Note that formula parser always uses three-segment version numbers: `0.11.0`, `0.11.1`, `0.12.0`, etc.  
For beta releases, we use `0.11.0-beta1`, `0.11.0-beta2`, etc.

To release a new version of formula parser:

1) Put all changes you consider ready for release to `develop` branch.

2) Make sure that you are logged as a valid user by typing:
```bash
npm whoami
```
If you are logged as `handsoncode` then you can generate release.

3) Generate new release:
```bash
npm run release
```

4) Make sure the branches `master`, `develop` and [npmjs](https://www.npmjs.com/package/hot-formula-parser) are all updated with the latest version.

5) Update the release notes at https://github.com/handsontable/formula-parser/releases.

6) Shout about the new release on Twitter: https://twitter.com/handsontable.