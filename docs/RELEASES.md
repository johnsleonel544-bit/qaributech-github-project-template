# Release Management

This template supports manual GitHub Releases and tag- or manually-triggered release automation.

## Versioning

Follow Semantic Versioning:

- MAJOR: Breaking changes.
- MINOR: New backwards-compatible features.
- PATCH: Backwards-compatible fixes.

Examples: `1.0.0`, `1.1.0`, `1.1.1`, `2.0.0`.

## Automated Releases

The workflow at `.github/workflows/release.yml`:

- Runs when a `vX.Y.Z`-style version tag is pushed.
- Can also be started from **Actions → Build and Publish Release → Run workflow**.
- Optionally runs `scripts/release-build.sh` when that script exists.
- Collects supported release files from `release-assets/`, `dist/`, `out/`, and common Android release output folders.
- Generates `SHA256SUMS.txt`.
- Publishes the files as a GitHub Release.

It does not magically compile every application or cross-build Windows and Android binaries on its own. Configure a project-specific build script or supply already-built and tested assets in `release-assets/`. Review the workflow before enabling it on a production project.

## Supported Release Asset Types

The workflow collects APK, AAB, EXE, MSI, ZIP, AppImage, DEB, DMG, and TAR.GZ files. Only publish assets that have actually been built and tested.

## Tag-triggered Release

After configuring the build and verifying the assets, create and push a version tag:

```bash
git tag v1.0.0
git push origin v1.0.0
```

## Manual Workflow Release

1. Open the repository's **Actions** tab.
2. Select **Build and Publish Release**.
3. Choose **Run workflow**.
4. Enter a version such as `v1.0.0`.
5. Start the workflow and inspect its logs.
6. Verify the published assets and checksums.

## Manual GitHub Release

You can also publish without Actions:

1. Open **Releases**.
2. Choose **Draft a new release**.
3. Select or create a version tag.
4. Write release notes.
5. Upload tested build files.
6. Publish the release.

## Release Notes

Include what's new, improvements, bug fixes, known issues, installation instructions, and upgrade instructions.
