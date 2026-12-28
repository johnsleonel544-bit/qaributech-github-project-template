# Release Management

This project supports automated and manual releases. Adapt the workflow to the application's actual build system before enabling automated publishing.

## Versioning

Follow Semantic Versioning:

- MAJOR: Breaking changes.
- MINOR: New backwards-compatible features.
- PATCH: Backwards-compatible fixes.

Examples: `1.0.0`, `1.1.0`, `1.1.1`, `2.0.0`.

## Automated Releases

The included GitHub Actions release workflow is a Node.js web-app starter. It expects a package lockfile, a working `npm run build` script, and a `dist/` output directory. It is not universal.

For Android, desktop, mobile, or other stacks, adapt the workflow to build and package the actual project outputs (such as APK, AAB, EXE, MSI, ZIP, AppImage, or DEB). Never publish placeholder or untested files.

## Creating a Release

After configuring and testing the workflow, create and push a version tag:

```bash
git tag v1.0.0
git push origin v1.0.0
```

## Manual Releases

1. Open the repository.
2. Select **Releases**.
3. Choose **Draft a new release**.
4. Select or create a version tag.
5. Write release notes.
6. Upload tested build files.
7. Publish the release.

## Release Notes

Include what's new, improvements, bug fixes, known issues, installation instructions, and upgrade instructions.
