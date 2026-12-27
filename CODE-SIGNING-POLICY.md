# Code signing policy

## Windows

The installer (the `.msi` inside `aiMusicTools-Setup-<version>-vulkan-win-x64.zip`) and the program it installs (`aimusictools.exe`) are not signed. Windows SmartScreen can show "Windows protected your PC" the first time: choose **More info**, then **Run anyway**. The Microsoft C++ runtime files that come with it carry Microsoft's own signature. Check the file by its SHA-256 below.

## Linux

The `.deb` is not signed. Check it by its SHA-256 below.

## macOS

The app in the `.dmg` is signed with the project's Apple Developer ID and notarized by Apple, with the notarization ticket stapled to the app, so macOS opens it without extra steps. Check the file by its SHA-256 below.

## How a release is made

- The builds are made from the private source by build agents in the owner's own cloud workspace.
- Each finished file is unpacked and checked before it is published.
- The owner approves each release, and the files are then put on the [Releases page](https://github.com/ai4coo/aiMusicTools/releases).

## Checking a download

In PowerShell:

```
Get-FileHash .\aiMusicTools-Setup-<version>-vulkan-win-x64.zip -Algorithm SHA256
```

On a Mac, in Terminal:

```
shasum -a 256 aiMusicTools-<version>-macos-arm64.dmg
```

On Linux:

```
sha256sum aimusictools-vulkan_<version>_amd64.deb
```

Compare the result with the line for that file in `SHA256SUMS` on the release page.

## Roles

- **Authors, reviewers and approvers:** the project owner, Take Two Partners, LLC, currently the only maintainer.

## Privacy

See [PRIVACY.md](PRIVACY.md).

## Reporting a problem

Open an issue at https://github.com/ai4coo/aiMusicTools/issues.
