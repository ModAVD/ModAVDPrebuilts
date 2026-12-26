# ModAVDPrebuilts

[简体中文](README.md) | **English**

Builds that the [ModAVD](https://github.com/ModAVD/ModAVD) package needs and GitHub's runners cannot make. A maintainer or contributor builds them on their own machine and uploads them to a [release](https://github.com/ModAVD/ModAVDPrebuilts/releases) here; a workflow in the main repository downloads them and assembles the package.

There is nothing here for everyday use. Download the package from the [ModAVD releases](https://github.com/ModAVD/ModAVD/releases/latest).

## What belongs here

- **Only what CI cannot build.** Components that CI can build are built and released in their own repositories.
- **Not** Google's official engine, system images or SDK, and no keys of any kind.
- The repository holds only documentation. The builds are release assets.

| Build | Tag | Source and how to build |
|---|---|---|
| New engine for Windows | `engine-win-x64-v<version>` | [tools/build/next](https://github.com/ModAVD/ModAVD/blob/main/tools/build/next/README.en.md) |
| Window program for Windows | `window-win-x64-v<version>` | [tools/build](https://github.com/ModAVD/ModAVD/blob/main/tools/build/README.en.md) |
| Window program for Linux and macOS | `window-linux-x64-v<version>`, `window-macos-arm64-v<version>` | None yet, and none if CI can build it |
| Whole package for Linux and macOS | `package-linux-x64-v<version>`, `package-macos-arm64-v<version>` | None yet, and none if CI can build it. What to hand over, how to check it and how to register it: [Linux and macOS packages](https://github.com/ModAVD/ModAVD/blob/main/tools/pubrel/README.en.md#linux-and-macos-packages) |

`<version>` is the package version the build was made for. Without a rebuild there is no new release: later packages keep using the old tag. Whole packages are the exception: `<version>` is the release they ship with, and each release needs one built under its own version.

## What a release contains

1. The build and the manifest generated with it (`build-next-manifest.json` for the engine, `window-runtime-manifest.json` for the window).
2. `SHA256SUMS.txt` with the SHA-256 of each file above.
3. In the notes:
   - the source: public repositories with full commit hashes, and the patch directories in the main repository;
   - how it was built: system, toolchain versions, full commands;
   - the licenses, and where to download the corresponding source.

Someone else must be able to repeat the build from the notes.

A release with a whole package for Linux or macOS holds just two files, the package and its sources, without a manifest or `SHA256SUMS.txt`. The notes are the same.

## How to publish one

1. **Push the source first.** The commits it was built from must already be in the public repositories.
2. **Scan before uploading.** The build and its manifest must not contain user names, email addresses or personal local paths. Check with [`scripts/privacy.py`](https://github.com/ModAVD/ModAVD/blob/main/scripts/privacy.py) from the main repository.
3. **Start with a draft**, and publish once all assets are there and their hashes are checked. Releases here are immutable: assets cannot be changed or added afterwards. If something is wrong, publish again under another version; do not delete and redo.
4. Do not mark it as Latest. Several kinds of builds share this repository, so Latest means nothing here.
5. **Open a pull request in the main repository** that puts the tag and the SHA-256 of each file into `tools/pubrel/config/package-inputs.json`. Only what is listed there goes into a package; a release here alone does not reach users.

Programs for macOS must be signed before they are uploaded. They are not signed again when the package is assembled.

## Licenses

Licenses differ per build and are stated in the notes of each release. The full texts are in the `LICENSES` folder of the build and of the ModAVD package.
