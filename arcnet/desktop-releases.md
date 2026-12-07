# Desktop releases

Desktop release support is installed by ArcNet setup, even before the project has Electron. The managed `.github/workflows/release-desktop.yaml` runs on every push to `main` (and by manual dispatch there) and discovers Electron packages under `apps/*` at runtime. With no apps it succeeds without native builds, signing credentials or publishing. It requires no hosting services.

## Add an Electron app

Follow the FSS Stack Electron extension for the app and its inline electron-builder metadata. The existing workflow discovers it on the next push to `main`; do not copy or edit a per-app release workflow. ArcNet builds signed/notarized macOS arm64 installers, Linux x64 DEB/RPM packages and Windows x64 NSIS installers, then publishes complete per-app releases and updates the feed.

The app needs its real package name/version, app ID, product name, Linux executable name, build/typecheck scripts and electron-builder dependency. Keep the package private. Its default release slug is the project slug for `apps/desktop`, or `<project>-<folder>` for another app. Optional `arcnetDesktop: { slug: "custom-slug" }` in the app's package.json overrides it; `arcnetDesktop: false` holds that app's releases. Duplicate slugs are rejected. `desktop: { enabled: false }` in `.arcnet/arcnet.yaml` holds all managed desktop releases; `desktop.repository` overrides the `mp-lb/releases` destination.

Signing and publishing use built-in `desktop` / `desktopRelease` credential mappings from ArcNet's configured encrypted sources. Explicit consumer mappings take precedence. Missing credentials block actual releases, not projects without desktop apps or ordinary secrets validation. Follow the credential and distribution requirements below. The app-side updater uses the matching feed through the [Electron integration guide](../fssstack/extensions/electron/integration.md).

## When a binary is released

The workflow runs on every push, but builds and publishes an app only when its installer inputs changed since its newest release. The inputs are the app, every workspace package it depends on (directly or indirectly), the root `package.json`, `pnpm-lock.yaml`, `pnpm-workspace.yaml` and `.node-version`, and the workflow itself. ArcNet hashes their committed contents and records the hash in the release notes.

- **Hosted apps** (the default; the window loads the hosted frontend): most pushes change only the hosted frontend, so no binary is built and users get the change from the web deployment. A new binary ships when the desktop shell, its dependencies or the toolchain change.
- **Bundled apps** (the UI is packaged into the app as a workspace dependency, like Simplcode's renderer): the bundled UI is an input, so UI changes release a new binary.

List anything else the installer packages, such as an offline fallback built from another app's files, in the app's package.json as `arcnetDesktop: { inputs: ["apps/web/offline"] }` (repository-relative paths). Manual dispatch with **force** releases even when nothing changed.

## Versions and release runs

Every release publishes a new version without a version commit. The managed workflow sets `ARCNET_DESKTOP_RELEASE_NUMBER` to the workflow run number; ArcNet adds it to the patch version in the app's package.json and stamps the result into every installer and update manifest. For example, package version `0.1.2` in run 15 releases `0.1.17`. Re-running a run keeps its number, so it republishes the same version from the same commit. After a successful publish the run's installer artifacts are deleted, so re-run the whole run (it rebuilds) rather than only a publish job that succeeded; "Re-run failed jobs" after a failed publish still reuses the kept installers. Change major or minor in package.json when needed; leave the patch alone unless versions must jump.

Release runs are serialised. A newer push replaces a release that is still waiting in the queue; a running release finishes so a publication is never cut off midway. Publication refuses to replace a feed that already serves a newer version. After dispatching the feed workflow, ArcNet waits up to ten minutes for `feeds/<app>/release.json` to match, reading it through the GitHub API at the latest commit on `main`; raw.githubusercontent.com caches files and branch resolution for about five minutes and ignores query strings, so it is not used for verification.

## Existing projects

Upgrade the pinned ArcNet package, then run `pnpm exec arcnet desktop setup` (or normal ArcNet setup). Preview with `--dry-run`. Setup upgrades an unedited earlier managed workflow in place (v6, ArcNet 0.7.44 or newer, deletes installer artifacts after a successful publish). It refuses to overwrite an edited or custom desktop release workflow and reports it instead. Every project uses the managed workflow: move custom build steps into the app's `build` script, which ArcNet runs before packaging, then delete the custom workflow and its scripts and run setup.

## Signing credentials

Use `@mp-lb/code-signing` for macOS signing validation. Use Forum and ArcNet only to retrieve credentials and provision repository access. The public signing package has no knowledge of our stores, paths, accounts, or deployment setup. The base Electron extension supplies the app and local packaging. ArcNet owns signing, release publishing, downloads, and update distribution.

1. Complete the shared secrets and variables setup in [ArcNet setup](SETUP.md), using the project slug and repository from `fssstack.yaml`. Minimal ArcNet is sufficient for a desktop-only project; use full ArcNet when also deploying hosted applications.
2. Store reusable company signing credentials in `/admin/standard-secrets.json.enc` in `mp-lb/mp-lb`. Use `/projects/<project-slug>/secrets.json.enc` for project-specific credentials or overrides. Preserve existing values and recipients when editing encrypted files. Do not assume the shared file already contains the signing credentials; if they are missing, have the operator supply them before attempting a signed release.

| Input | Value |
| --- | --- |
| `CSC_LINK` | Base64-encoded Developer ID Application `.p12` certificate, including its private key. |
| `CSC_KEY_PASSWORD` | Password used to export the `.p12` certificate. |
| `APPLE_ID` | Apple account used for notarization. |
| `APPLE_APP_SPECIFIC_PASSWORD` | App-specific password for that Apple account. |
| `APPLE_TEAM_ID` | Apple Developer team that owns the signing certificate. |

The reusable signing credentials are in `mp-lb/mp-lb:/admin/standard-secrets.json.enc`. They were copied once from `/projects/forum/secrets.json.enc`; new projects consume the shared source and do not repeat that transfer. The notarization account is `hi@felixsebastian.dev`, team `CWZKS7THVN`. Certificate backups live under `mp-lb/mp-lb:/admin/certs`; they are encrypted base64 files, not ArcNet JSON secret sources. Reuse the existing Developer ID Application identity rather than creating one per app.

3. Add a `desktop` consumer to the existing `.arcnet/arcnet.yaml`, preserving the other consumers:

   ```yaml
   secrets:
     # Retain the sources provisioned by ArcNet setup.
     consumers:
       desktop:
         CSC_LINK: CSC_LINK
         CSC_KEY_PASSWORD: CSC_KEY_PASSWORD
         APPLE_ID: APPLE_ID
         APPLE_APP_SPECIFIC_PASSWORD: APPLE_APP_SPECIFIC_PASSWORD
         APPLE_TEAM_ID: APPLE_TEAM_ID
   ```

4. Run `pnpm exec arcnet secrets sync` and commit the refreshed encrypted snapshots. Provisioning a new repository recipient changes the encrypted file, so sync again after provisioning its GitHub key. Validate with `pnpm exec arcnet env check --consumer desktop --password` locally, or with the provisioned source keys in CI. Never commit plaintext credentials.
5. The managed workflow calls `arcnet desktop build`, which loads only the signing values, validates the certificate through `@mp-lb/code-signing`, packages, and verifies signing/notarization. ArcNet includes the signing dependency; the application does not need a separate root CLI install. Explicit `desktop` mappings override the built-in mappings above when needed. Never print exported credentials or duplicate signing values as individual GitHub secrets.
6. Test an unsigned local package first, then run the signed release workflow. Verify the packaged application with `codesign --verify --deep --strict` and `spctl --assess --type execute`. Publish the DMG, ZIP, and update manifest together. Verify the actual download and update URLs without authentication before exposing them in the landing page or updater. For private source repositories, publish public downloads in a separate public releases repository with appropriately scoped CI write access.

A successful web deployment does not mean a desktop release exists. Missing signing inputs block the signed release; do not silently publish an unsigned build instead.

## Release distribution and landing page

ArcNet owns distribution; the FSS Stack Electron extension owns application integration.

1. Publish installers to the public `mp-lb/releases` repository. Use an app slug and tag `<app>-desktop-v<version>`, for example `forum-desktop-v1.1.25`. The shared `DESKTOP_RELEASES_GITHUB_TOKEN` must have Contents write on the releases repository. Sync the ArcNet snapshot; the managed publisher maps that secret to `GH_TOKEN` by default. An explicit `desktopRelease` consumer can override the mapping. GitHub repository secrets hold the source decryption keys.
2. Every app uses the managed workflow. Shared build commands configure the generic update feed and consistent installer names (`<app>-arm64.dmg`, `<app>-arm64.zip`, `<app>-linux-amd64.deb`, `<app>-linux-x86_64.rpm`, `<app>-windows-x64.exe`) without rewriting package metadata. App-specific build steps belong in the app's `build` script. Checks on what the app bundles, such as a packaged CLI, belong in an optional `verify-package` script: ArcNet runs it after packaging with `ARCNET_DESKTOP_PLATFORM`, `ARCNET_DESKTOP_OUTPUT` (the installer folder) and `ARCNET_DESKTOP_VERSION`, without credentials. The baseline builds signed/notarized Apple Silicon DMG/ZIP, x86-64 Linux DEB/RPM and unsigned x86-64 Windows NSIS installers on native Blacksmith runners (macOS 6 vCPU, Linux and Windows 4 vCPU; discovery and publishing use 2 vCPU Linux), with the pnpm store cached by `actions/setup-node`.
3. The managed build packages DEB and RPM in separate output directories so each archive carries its own `resources/package-type`, then verifies hashes and combines their update manifests. Check the embedded marker in each extracted package. Upload all installers and both platform manifests to a draft, then publish it and dispatch the shared feed workflow. Build jobs hand installers to the publish job as Actions artifacts. Actions artifact storage is shared across the organisation and each run stores hundreds of megabytes, so once an app's publication succeeds the publish job deletes that app's `desktop-<app>-*` artifacts for the run (the job has `actions: write`). A failed publish keeps them for the one-day retention so a re-run can retry. The workflow writes the app’s release index and manifests under `feeds/<app>/`. Preserve macOS signing and notarization checks.
4. Build the landing page's download links from the app’s public `feeds/<app>/release.json` index, read when the page is viewed, not only at build time, so a release needs no redeploy. Use server revalidation (for example Next.js `fetch(url, { next: { revalidate: 300 } })`) or, for a static page, a client-side fetch; raw.githubusercontent.com allows cross-origin reads. Keep a working fallback link if the index cannot be read. Offer only uploaded assets with stable, allowlisted filenames and link to the release tag named in the index. Keep the web app link available if there is no desktop release. Use [Shad’s Desktop Download](https://shad.mp-lb.dev/docs/components/desktop-download) to recommend the OS package and expose all available formats in a dropdown. The widget supports a React component or static HTML and browser enhancement. Mobile and unknown browsers get the full list. Linux browsers frequently omit their distro, so label DEB and RPM clearly. The optional [Next.js redirect route](templates/desktop-download-route.ts) serves an explicitly requested installer format.
5. After a release, run `pnpm exec arcnet desktop verify --repository mp-lb/releases --tag <app>-desktop-v<version> --linux --windows`, then exercise the homepage links anonymously. Test the installed desktop on the target OS as well as the build artifacts.

## Verification and context

Validate an unsigned local package first, then the configured release workflow. Verify macOS signing/notarization where selected, Linux package markers and manifests, public installer URLs and the feed, and an installed app update on the supported OS. A source build or web deployment does not verify desktop delivery. Report any platform check that could not run.

Record package paths, platforms, repository, feed URL and release tasks in project context, without credentials. Context recompilation is optional for existing projects. Keep the shared ArcNet context import: it points to this capability, including for projects that may add Electron later. Setup itself publishes nothing; the next push to `main` with an enabled Electron app publishes a release.
