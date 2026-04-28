Language: English | [Português (Brasil)](Publishing.pt-BR)

# Publishing

This wiki now keeps release and publishing details out of the main user journey.

Use these pages instead:

- [Maintainer Resources](Maintainer-Resources)
- [Repository publishing guide](https://github.com/christianulson/DbSqlLikeMem/blob/main/docs/publishing.md)
- [Release changelog](https://github.com/christianulson/DbSqlLikeMem/blob/main/CHANGELOG.md)

## Release workflow references

The GitHub Actions baselines live in `.github/workflows/nuget-publish.yml`, `.github/workflows/vsix-publish.yml`, and `.github/workflows/vscode-extension-publish.yml`.
The release checklist uses `scripts/check_release_readiness.py` and `scripts/check_nuget_package_metadata.py`.
Versioning comes from `src/code/Directory.Build.props`, and extension packaging depends on `src/extensions/DbSqlLikeMem.VisualStudioExtension/source.extension.vsixmanifest` plus `src/extensions/DbSqlLikeMem.VsCodeExtension/package.json`.
Tags follow `v*`, `vsix-v*`, and `vscode-v*`, with the publishing strategy tracked alongside the docs strategy.

## Release communication notes

Changelog summaries must keep the "Known limitations still open" section visible before release notes.
Ensure the `v*`, `vsix-v*`, and `vscode-v*` tags line up with the documented release strategy.
