# Nova Browser for Android

Nova Browser is an Android browser fork based on [Titanium Browser](https://github.com/jqssun/android-titanium-browser), which builds on Chromium and GrapheneOS Vanadium.

The goal of Nova is to keep Chromium's modern web compatibility while providing a clean Android experience and extension support. Nova is an independent community project and is not affiliated with Google, GrapheneOS, or the Titanium Browser maintainers.

## Project status

Nova is being prepared from the Titanium source overlay. A successful source build, installation test, and security review are required before any APK can be called a release.

## Features inherited from the upstream base

- Chromium rendering and modern web-platform support.
- Android browser interface and tab management.
- Extension framework inherited from Titanium; compatibility depends on the extension and Chromium version.
- Privacy and security foundations inherited from Chromium and Vanadium, with Nova-specific changes reviewed separately.

Legacy Manifest V2 and broad extension-install bypasses are not enabled by default in Nova. Extension installation should retain Chromium's security checks.

## Building

The project uses the upstream Titanium/Vanadium Chromium build system. A full Android Chromium build requires substantial disk space, memory, and build time. See the workflow under [GitHub Actions](https://github.com/zakaria11ke/android-titanium-browser/actions).

Release builds must be signed with a persistent private signing key. Never commit keystores, passwords, or signing material to this repository. Test builds and release builds must be clearly distinguished.

## Credits and license

Nova retains the upstream project's licensing and notices. The original Titanium Browser, GrapheneOS Vanadium, and Chromium contributors retain their respective copyrights and attribution. See [LICENSE](LICENSE) and the upstream projects for details.

## Automated test builds

Pushes to `nova/**` are configured to produce installable test artifacts through GitHub Actions. These builds use a temporary signing key unless persistent signing secrets are configured; APKs signed with temporary keys cannot be updated by a later differently signed build.
