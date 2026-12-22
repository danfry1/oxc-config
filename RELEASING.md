# Releasing @danfry/oxc-config

A tag publishes the package from CI through npm trusted publishing. No npm token
exists, and nothing is installable until a maintainer approves it with 2FA.

## The first version

npm can only trust a workflow for a package that already exists, so the first
version is published by hand, once, with 2FA. After that, in the package's
settings on npmjs.com:

- Add a trusted publisher: repository `danfry1/oxc-config`, workflow
  `release.yml`, environment `npm`, with only `npm stage publish` allowed.
- Set publishing access to "Require two-factor authentication and disallow
  tokens".

## Every later version

1. Bump `version` in `package.json` and merge it to `main` with CI passing.
2. Tag that commit:

   ```sh
   git tag vX.Y.Z
   git push origin vX.Y.Z
   ```

3. `release.yml` checks the tag, runs the checks, stages the package under the
   `next` dist-tag and creates the GitHub release.
4. Inspect and approve the staged version:

   ```sh
   npm stage list @danfry/oxc-config
   npm stage download <id>
   npm stage approve <id>
   ```

5. Once it has soaked, promote it:

   ```sh
   npm dist-tag add @danfry/oxc-config@X.Y.Z latest
   ```

Releases are immutable: once published, the tag cannot move or be reused. Fix a
bad release with a new patch version.
