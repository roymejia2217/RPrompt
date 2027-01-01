# Chocolatey Packaging

This directory contains the Chocolatey package source for RPrompt.
The package downloads the official MSI from GitHub Releases and verifies it
with the published SHA256 checksum.

Before pushing a new version to the Chocolatey Community Repository:

1. Publish the GitHub Release and verify that the MSI and `SHA256SUMS` assets are present.
2. Update `rprompt.nuspec`, `tools/chocolateyInstall.ps1`, and release notes to the new version.
3. Confirm that the MSI URL points to the official RPrompt GitHub Release.
4. Confirm that the checksum matches the release `SHA256SUMS` entry for the MSI.
5. Run `choco pack packaging/chocolatey/rprompt.nuspec`.
6. Test in a clean Windows environment with `choco install rprompt --source <local-package-directory>`.

Do not push the package until silent install and uninstall have been verified.
