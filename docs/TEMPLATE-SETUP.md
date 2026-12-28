# Using the QaribuTech Project Template

This repository is a starting point for QaribuTech projects. It provides documentation, issue and pull-request templates, and example GitHub Actions workflows. It does not impose a framework, replace application code, or require every project to use the same build system.

## 1. Create a project from this template

1. Open the template repository on GitHub.
2. Select **Use this template** → **Create a new repository**.
3. Choose the owner, repository name, visibility, and whether to include all branches.
4. Create the repository.

## 2. Customize the project identity

Update these files in the new repository:

- `README.md`: project name, description, screenshots, installation, features, and badges.
- `LICENSE`: replace the placeholder copyright details and confirm the license is appropriate.
- `CHANGELOG.md`: record the project's actual changes.
- `SUPPORT.md`: add the correct support route.
- `SECURITY.md`: add a private vulnerability-reporting contact if one is available.
- `.github/ISSUE_TEMPLATE/config.yml`: replace template-repository links with the new repository links.

Keep the application's existing name, logo, branding, architecture, source code, and functionality. QaribuTech attribution may be included without replacing the project's own identity.

## 3. Configure continuous integration

The included `.github/workflows/ci.yml` has conditional starter jobs for Node.js, Python, Gradle/Android, and .NET. Jobs run only when matching project files are detected.

Before relying on CI:

- Confirm the detected runtime and version match the project.
- Add project-specific test and build commands where necessary.
- Add required secrets through **Settings → Secrets and variables → Actions**.
- Check the Actions tab after the first push or pull request.

Projects using other stacks should add an appropriate job rather than forcing an unrelated toolchain.

## 4. Configure releases

The release workflow supports version tags and manual dispatch. It does not build every platform automatically.

Before using it:

1. Adapt `scripts/release-build.sh` to build the real application, if a build is needed.
2. Or place already-built, tested release files in `release-assets/`.
3. Supported asset extensions include APK, AAB, EXE, MSI, ZIP, AppImage, DEB, DMG, and TAR.GZ.
4. Review the workflow and test it on a non-production version first.

For a manual release, open **Actions → Build and Publish Release → Run workflow** and enter a version such as `v1.0.0`.

For a tag-triggered release:

```bash
git tag v1.0.0
git push origin v1.0.0
```

The workflow collects the selected assets, creates SHA-256 checksums, and publishes a GitHub Release. It fails with a clear message if no assets are available.

## 5. Protect project quality

- Never commit passwords, API keys, signing keys, keystores, or production credentials.
- Do not publish untested builds.
- Keep dependencies and actions updated.
- Use semantic versioning and maintain the changelog.
- Review the release page after publication.

## 6. Existing repositories

To apply this standard to an existing project, copy only the relevant documentation and `.github/` configuration. Review each file before replacing anything. Merge settings carefully and preserve all application source, architecture, branding, build configuration, and existing workflows.
