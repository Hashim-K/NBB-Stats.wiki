# Releases and Publishing

NBB-Stats is published as the unscoped public npm package [`nbb-stats`](https://www.npmjs.com/package/nbb-stats).

## Release artifacts

The package exports:

| Import | Contents |
| --- | --- |
| `nbb-stats` | client, cache backends, parsers, schedule helpers, crawler helpers, and models |
| `nbb-stats/react` | optional React components and component types |
| `nbb-stats/react/styles.css` | responsive light/dark component styles |

Build output contains ESM, CommonJS, and TypeScript declarations.

## Versioning

Follow semantic versioning:

- patch: compatible fixes, parser aliases, styles, and documentation packaged on npm;
- minor: compatible new methods, options, models, or components;
- major: breaking runtime, API, model, engine, or styling-contract changes.

Update both `package.json` and `package-lock.json` to the same version.

## Pre-release verification

```sh
npm ci
npm run check
```

`npm run check` performs:

1. TypeScript checking;
2. Vitest tests;
3. the production build;
4. `npm pack --dry-run` to inspect the publishable package.

Review the dry-run file list. Only `dist`, `README.md`, and `LICENSE` should be shipped through the configured package files.

## Trusted publishing

The repository includes `.github/workflows/publish.yml` for npm OpenID Connect trusted publishing. This avoids a long-lived npm write token in GitHub secrets.

Configure the package on npm under **Settings → Trusted Publisher** with:

| npm field | Value |
| --- | --- |
| Provider | GitHub Actions |
| Organization or user | `Hashim-K` |
| Repository | `NBB-Stats` |
| Workflow filename | `publish.yml` |
| Environment | leave empty unless the workflow is updated to use one |
| Allowed action | `npm publish` |

The filename must be entered without `.github/workflows/`, and its spelling/case must match exactly.

According to the [official npm trusted publishing documentation](https://docs.npmjs.com/trusted-publishers), trusted publishing requires npm CLI 11.5.1 or later and Node 22.14 or later. The workflow uses Node 24 and npm 11.12.1.

The workflow grants:

```yaml
permissions:
  contents: read
  id-token: write
```

and runs on a GitHub-hosted runner, as required for OIDC.

Each npm package can have one trusted publisher configuration at a time.

## Tag-driven workflow

The workflow runs for tags matching `v*` and verifies that the tag exactly matches the package version:

```text
package.json version 0.2.0  →  required tag v0.2.0
```

It then runs:

```text
npm ci
npm run check
npm publish
```

## Release procedure

1. Update the version in `package.json` and `package-lock.json`.
2. Update the changelog/release notes if one exists for the release.
3. Run `npm run check` locally.
4. Commit the release changes and integrate them into `main`.
5. Confirm the `main` CI run passes on Node 22 and 24.
6. Create and push the matching tag:

   ```sh
   git tag v0.2.0
   git push origin v0.2.0
   ```

7. Watch the Publish workflow.
8. Verify the registry:

   ```sh
   npm view nbb-stats version dist-tags.latest
   ```

9. Test a clean install in a temporary project.

> [!IMPORTANT]
> Never create a tag for an already-published version merely to backfill history. The workflow would attempt to republish an immutable npm version and fail.

## Provenance

For a public package built from a public repository, npm trusted publishing automatically creates provenance attestations on supported hosted CI. See the [official npm provenance documentation](https://docs.npmjs.com/generating-provenance-statements).

Users can verify installed package signatures and attestations with a current npm CLI:

```sh
npm audit signatures
```

Provenance proves where and how the artifact was built; it does not prove the code is vulnerability-free.

## Manual publishing fallback

If trusted publishing is temporarily unavailable, an authorized maintainer can publish locally:

```sh
npm login
npm run check
npm publish --access public
```

The npm account's two-factor and token policy must allow the operation. Never store a write token in the repository, shell history, issue tracker, or Wiki.

If a granular token with 2FA bypass is created for a one-off recovery:

1. scope it only to `nbb-stats`;
2. give it the minimum required lifetime;
3. publish from a trusted machine;
4. revoke it immediately after successful verification.

Once trusted publishing works, npm recommends disallowing traditional token publishing and revoking obsolete automation tokens.

## Package metadata checks

The `repository`, `homepage`, and `bugs` URLs must retain the exact GitHub repository casing:

```text
https://github.com/Hashim-K/NBB-Stats
```

Exact repository metadata is important for npm provenance matching.

The package also declares:

```json
{
  "publishConfig": {
    "access": "public",
    "registry": "https://registry.npmjs.org/"
  }
}
```

## After publishing

- Confirm the npm page renders the current README.
- Confirm `latest` points to the intended version.
- Check that ShieldCN badges eventually reflect the release; provider values can be cached.
- Run an ESM import and, if changed, a CommonJS import.
- Test `nbb-stats/react` and the CSS export when component packaging changed.
- Verify the GitHub release commit and CI remain linked to the published source.
- Revoke any temporary publish credential.

## Failed publish

Do not bump the version blindly until the cause is understood.

| Failure | Typical cause | Action |
| --- | --- | --- |
| `E403` about 2FA | account/package publishing policy rejects the credential | configure trusted publishing or use an allowed maintainer credential |
| version already exists | npm versions are immutable | verify whether that version is already correct; otherwise bump deliberately |
| OIDC/trusted publisher mismatch | owner, repo, workflow filename, or environment differs | compare npm settings with the workflow exactly |
| tag/version check fails | tag does not equal `v${package.version}` | create the correct release commit and tag; do not bypass the check |
| build/test failure | release does not satisfy project checks | fix the task-related failure before publishing |
