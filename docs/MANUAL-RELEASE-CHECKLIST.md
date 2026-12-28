# Manual Release Checklist

## Before Building

- [ ] Review outstanding issues.
- [ ] Update CHANGELOG.md.
- [ ] Update the application version.
- [ ] Check dependencies.
- [ ] Run tests.
- [ ] Review security-sensitive changes.

## Build

- [ ] Build the application for each supported platform.
- [ ] Verify build output and platform architecture.
- [ ] Test the production build and installation.
- [ ] Confirm supported platforms.
- [ ] Place final, tested release files in `release-assets/` if using the release workflow.

## Release

- [ ] Confirm the release workflow matches this project's build process.
- [ ] Create a version tag or use the manual workflow.
- [ ] Create the GitHub Release.
- [ ] Add a clear title and release notes.
- [ ] Upload platform-specific assets.
- [ ] Include and verify SHA-256 checksums.

## After Publishing

- [ ] Verify download links.
- [ ] Test installation from the published assets.
- [ ] Check the release page.
- [ ] Announce the release.
- [ ] Update documentation.
