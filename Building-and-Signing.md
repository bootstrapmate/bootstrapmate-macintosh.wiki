# Building and Signing

How to build BootstrapMate from source, what each `make` target produces, and how signing and
notarization are configured. Read this if you are producing your own installer package, or if
you need to understand why the package published by this repository is unsigned.

## Prerequisites

* Swift 6.0 toolchain (`Package.swift` declares `swift-tools-version:6.0`).
* Xcode Command Line Tools, for `codesign`, `pkgbuild`, `productsign`, `xcrun actool`,
  `xcrun notarytool` and `xcrun stapler`.
* Apple Developer ID Application and Developer ID Installer certificates in a keychain, if you
  intend to sign.

The deployment floor is macOS 14, set in three places that must agree: `platforms:
[.macOS(.v14)]` in `Package.swift`, `LSMinimumSystemVersion` 14.0 in
`packaging/resources/Info.plist.template`, and `MINIMUM_MACOS=14` in `packaging/scripts/preinstall`,
which refuses the install on an older Mac. A unit test fails if the three disagree. The settings
app uses the Observation framework and SwiftUI APIs first shipped in macOS 14; nothing needs
macOS 15. The `actool` icon compile also targets 14.0.

The GitHub Actions runners build on `macos-26` and select the newest installed `Xcode_26*.app`,
so that is the combination the project is known to build under.

## Make targets

`make` with no target runs `all`, which is `build`. Every target below is defined in `Makefile`.

| Target | What it does and produces |
|---|---|
| `help` | Prints the target list and the required variables. |
| `check-signing-config` | Fails the build unless `SIGNING_IDENTITY_APP` and `SIGNING_IDENTITY_PKG` are set, and either `NOTARIZATION_PROFILE` or `NOTARIZATION_APPLE_ID` is set, and either `NOTARIZATION_TEAM_ID` or `NOTARIZATION_PROFILE` is set. |
| `swift-build` | Stamps `VERSION` into `Sources/core/Utilities/BuildVersion.swift`, runs `swift build -c release --arch arm64 --arch x86_64`, then restores the file so the working tree stays clean. Produces the three universal binaries in `.build/apple/Products/Release`. |
| `copy-binary` | Codesigns each binary with `--options runtime --timestamp` under the identifiers `com.github.bootstrapmate.managedbootstrapinstall`, `com.github.bootstrapmate.gui` and `com.github.bootstrapmate.helper`, copies them into the package root's `Contents/MacOS` as `managedbootstrapinstall`, `BootstrapMateGUI` and `BootstrapMateHelper` at mode `755`, and creates `usr/local/bootstrapmate/.placeholder`. |
| `compile-icon` | `xcrun actool` over `resources/BootstrapMate.icon`, producing `Assets.car` and `BootstrapMate.icns` in `build/actool-out`. |
| `create-app-bundle` | Substitutes `{{MARKETING_VERSION}}` and `{{BUILD_NUMBER}}` into `Info.plist.template` to produce the bundle's `Contents/Info.plist`, and copies the two icon artifacts into `Contents/Resources`. |
| `create-launchdaemon` | Copies `com.github.bootstrapmate.plist` into the package root's `/Library/LaunchDaemons`, `com.github.bootstrapmate.helper.plist` into the app bundle's `Contents/Library/LaunchDaemons`, and `packaging/scripts/preinstall` and `postinstall` into `build/scripts` with the executable bit set. |
| `sign-app` | `codesign --force --options runtime --timestamp --deep` over the assembled app bundle. |
| `build-pkg` | Runs `pkgbuild --analyze`, sets `BundleIsRelocatable` and `BundleIsVersionChecked` to `false` with PlistBuddy, then `pkgbuild` with identifier `com.github.bootstrapmate`, the version, and the scripts directory. Produces `build/BootstrapMate-<version>.pkg`. |
| `sign-pkg` | `productsign --sign "$(SIGNING_IDENTITY_PKG)" --timestamp`, replacing the package in place. |
| `notarize-pkg` | `xcrun notarytool submit --wait`, using the keychain profile if set and the Apple ID and password otherwise, then `xcrun stapler staple`. |
| `verify` | `pkgutil --check-signature`, `xcrun stapler validate`, and `spctl --assess --type install`. Each failure aborts. |
| `build` / `all` | The whole chain: `check-signing-config swift-build copy-binary create-app-bundle create-launchdaemon sign-app build-pkg sign-pkg notarize-pkg verify`. |
| `clean` | Removes `build`, makes `.build` writable, removes `.build`. |

The targets are chained by prerequisite, so `make build-pkg` also runs `sign-app`, which needs
`SIGNING_IDENTITY_APP`. `README.md` describes `make build-pkg` as building an unsigned package;
it does not. There is no make target that produces an unsigned package.

## Signing and notarization configuration

The Makefile does `-include .env` and `export`, so any variable set in a `.env` file at the
repository root becomes an environment variable for the build. `.env` is listed in
`.gitignore`. You can also pass the same variables on the `make` command line.

### `SIGNING_IDENTITY_APP`

The Developer ID Application certificate used for `codesign` on the three binaries and on the
app bundle. Use the full identity string as printed by:

```bash
security find-identity -v -p codesigning
```

### `SIGNING_IDENTITY_PKG`

The Developer ID Installer certificate used by `productsign`. It comes from the same
`security find-identity` listing.

### `NOTARIZATION_PROFILE`

The name of a `notarytool` keychain profile. Create one, which stores the credentials in your
keychain rather than in a file:

```bash
xcrun notarytool store-credentials
```

When this is set, `notarize-pkg` submits with `--keychain-profile` and neither the Apple ID nor
the team ID is needed.

### `NOTARIZATION_APPLE_ID` and `NOTARIZATION_PASSWORD`

The alternative to a keychain profile: the Apple ID of the account attached to your Developer
Program membership, and an app-specific password generated for it at `appleid.apple.com`. Both
must be set for this path to work.

### `NOTARIZATION_TEAM_ID`

Your ten-character Apple Developer Team ID, required when notarizing with an Apple ID rather
than a keychain profile. It appears in your Apple Developer account and in the parenthesised
suffix of the certificate names printed by `security find-identity`.

### `VERSION`

Optional. Overrides the timestamp version described below.

`examples/.env.example` is the template: copy it to `.env` at the repository root and fill in
the four variables.

```bash
cp examples/.env.example .env
```

Two other files look like credential templates and are not quite that.
`examples/setup-credentials.sh` exports the same variables plus `BUNDLE_ID`, and mentions a
`SIGNING_KEYCHAIN` variable and a `./build.sh` script; the Makefile reads none of those three,
and there is no `build.sh`, so treat it as a shape reference for the four real variables only.
`resources/setup-notarization.sh` pulls credentials from one organisation's secret store and is
not usable elsewhere as written.

Never commit a `.env`, a certificate, an app-specific password or a Team ID to the repository.

## Unsigned development builds

Nothing about signing is needed to compile, test or run the code:

```bash
swift build
```

```bash
swift test
```

```bash
swift build -c release --arch arm64 --arch x86_64
```

The release build produces `bootstrapmate`, `BootstrapMateApp` and `BootstrapMateHelper` in
`.build/apple/Products/Release`. The CLI can be run straight from there against a test
manifest; see [Command Line Reference](Command-Line-Reference) for the flags and
[Getting Started](Getting-Started) for a dry run.

If you want an unsigned installer package rather than bare binaries, run the release workflow
manually from the Actions tab — see below — or download the package asset from a release and
sign it yourself.

## Where build output lands

| Path | Contents |
|---|---|
| `.build/apple/Products/Release` | The compiled universal binaries. |
| `build/pkg-root` | The staged package payload, including `Applications/Utilities/Managed Bootstrap Install.app`, `Library/LaunchDaemons` and `usr/local/bootstrapmate`. |
| `build/scripts` | The `preinstall` and `postinstall` scripts handed to `pkgbuild --scripts`. |
| `build/actool-out` | `Assets.car`, `BootstrapMate.icns` and the partial Info.plist from `actool`. |
| `build/component.plist` | The analyzed component plist, with relocation and version checking disabled. |
| `build/BootstrapMate-<version>.pkg` | The finished package. |

Both `build/` and `.build/` are ignored by git and removed by `make clean`.

## Versioning

Versions are `YYYY.MM.DD.HHMM`. If `VERSION` is not set, the Makefile evaluates
`date '+%Y.%m.%d.%H%M'` once at parse time. The Makefile then splits it: everything before the
last dot becomes `MARKETING_VERSION`, and the final component becomes `BUILD_NUMBER`.

A worked example. Building with `VERSION=2026.06.10.1430` gives:

| Value | Result |
|---|---|
| `MARKETING_VERSION` | `2026.06.10`, written to `CFBundleShortVersionString` |
| `BUILD_NUMBER` | `1430`, written to `CFBundleVersion` |
| `pkgbuild --version` | `2026.06.10.1430` |
| Package file | `build/BootstrapMate-2026.06.10.1430.pkg` |
| Release tag | `v2026.06.10.1430` |

The split exists so that macOS shows "2026.06.10 (1430)" in the About box rather than repeating
the full string. Because the marketing version has three components and older packages had
four, `BundleIsVersionChecked` is disabled so the installer does not refuse the upgrade on a
version comparison.

At runtime the CLI reads its version back from the bundle that contains it:
`CFBundleShortVersionString` and `CFBundleVersion` from `Info.plist`, joined into the full
`YYYY.MM.DD.HHMM` again. `--version`, the log header, `tool_version` in `session.json` and
`last-run.json`, and the report all give that value. A binary run outside a bundle falls back to
the version the Makefile or release workflow stamped into `BuildVersion.swift`, or `dev` for a
plain `swift build`.

```bash
managedbootstrapinstall --version
```

## What CI and the release workflow do

`.github/workflows/ci.yml` runs on pushes and pull requests to `main`. It resolves
dependencies, builds debug, runs `swift test`, builds the universal release binaries, and then
in a second job assembles a package root and runs `pkgbuild` unsigned as a smoke test. It
publishes no artifacts, and the package it builds is discarded.

`.github/workflows/release.yml` runs on `workflow_dispatch` and on any pushed tag matching
`v*`. It takes the version from the tag with the leading `v` removed (or the current timestamp
for a manual run), stamps it into `BuildVersion.swift`, builds all three binaries universal, compiles the icon, assembles the same app bundle, LaunchDaemon layout and preinstall and
postinstall scripts the Makefile produces, and runs `pkgbuild` with relocation and version checking disabled. It
uploads a workflow artifact named `BootstrapMate-<version>-pkg`, and on a tag it creates a
GitHub release carrying the package.

The workflow deliberately performs **no `codesign`, no `productsign`, no notarization and no
stapling**. This public repository holds no Developer ID, so the released package is unsigned
and un-notarized; the release notes say so. Signing, notarizing and stapling happen in a
separate, private downstream pipeline that pulls the release asset. The Makefile is the local
signed-build tool and is not used by CI at all.

If you deploy from these releases, you must sign the package yourself before it will install
under a Gatekeeper policy that requires it. Sign the app bundle too: the privileged helper accepts
connections only from a client signed by its own Team ID, so the settings app cannot reach the
helper in an unsigned bundle. See [Deployment](Deployment).

## See also

* [Deployment](Deployment)
* [Release Notes](Release-Notes)
* [Contributing](Contributing)
* [Security and Package Verification](Security-and-Package-Verification)
* [Command Line Reference](Command-Line-Reference)
