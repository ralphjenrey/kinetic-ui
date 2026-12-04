# Publishing

Publish from the repository root with Node.js and npm installed. GitHub access must
allow pushes to `ralphjenrey/kinetic-ui`, and the npm account must have publish access
to `@ralphjenrey/kinetic-ui`.

## Check the release

```sh
git status --short
npm run check
npm pack --dry-run
bash -n install.sh
```

Review the tarball file list. It should contain the skill, agent metadata, references,
assets, documentation, package metadata, and license notices. Local caches, credentials,
and `node_modules` must stay out of the release. The `files` allowlist in `package.json`
controls package contents; npm also includes standard package files such as the README.
The release also includes `install.sh` and both plugin manifests and marketplaces.

Before changing prose, read the current document in full and check examples against
the source. Keep documented behavior consistent with the shipped helpers.

## Publish a version

1. Add release notes under `## Unreleased` at the top of `CHANGELOG.md`.
2. Bump the version with `npm version patch`, `minor` or `major`. The `version` script
   (`scripts/version.mjs`) renames `Unreleased` to the new version and copies it into
   `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json`. npm then commits and tags.
   `npm run check` fails if the manifests and `package.json` ever disagree.
3. Push with `git push --follow-tags`.

The tag starts `.github/workflows/release.yml`. It checks that the tag matches
`package.json`, runs `npm run check`, builds `kinetic-ui.skill` and creates the GitHub
release with the changelog section as its notes.

### npm

Publishing from the workflow is off until you turn it on:

1. On npmjs.com, open `@ralphjenrey/kinetic-ui` → Settings → Trusted publishing, and add
   GitHub Actions with repository `ralphjenrey/kinetic-ui` and workflow `release.yml`.
2. In the GitHub repository settings, add the variable `NPM_PUBLISH` with the value `true`.

The workflow then publishes with provenance, using the `next` dist-tag for pre-releases
such as `0.2.0-beta.1`. Until it is on, publish by hand after the release:

```sh
npm login
npm whoami
npm publish --access public
```

Complete any browser authentication or two-factor challenge npm requests. Never commit
an npm token. `prepublishOnly` runs the checks before publication.
An existing name and version cannot be published again; fixes require a new version.

## Verify publication

```sh
npm view @ralphjenrey/kinetic-ui version dist-tags repository.url
```

If npm reports a staged release, a successful publish means the submission was accepted.
It does not confirm that users can install that version yet. A `0.0.0-stage` holding
version means the operational package is still awaiting release. Wait until the requested
version appears in the registry before announcing availability.

Install the published version in a temporary project and confirm these imports resolve:

```js
import { seededLayout } from '@ralphjenrey/kinetic-ui/interactions';
```

```js
import '@ralphjenrey/kinetic-ui/tokens.css';
```

The CSS import requires a bundler with CSS support. Confirm its emitted font URLs load
in a browser. Review [CHANGELOG.md](../CHANGELOG.md) when preparing the next release.
