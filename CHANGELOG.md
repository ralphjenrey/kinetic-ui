# Changelog

All notable changes are listed here. Versions follow [Semantic Versioning](https://semver.org/).

## Unreleased

- Add release automation: pushing a version tag creates the GitHub release with a `.skill` file and can publish to npm.
- `npm version` now syncs the Claude Code and Codex plugin versions and the changelog, and `npm run check` fails if they drift.
- Add screenshots of the three demos to the README.

## 0.1.1

- Make the Skills CLI the primary agent installation method.
- Add Claude Code and Codex plugin manifests and marketplaces.
- Add a clone-based installer with guarded symlink creation and removal.

## 0.1.0

- Package the kinetic-ui agent skill, component recipes, UX guidance, and scroll-motion reference.
- Export CSS tokens and browser interaction helpers through npm subpaths.
- Include Archivo fonts with their SIL Open Font License notice.
- Correct CSS font paths to resolve the bundled assets.
- Document installation, theming, interaction usage, and publishing.
