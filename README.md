# ModAVDPrebuilts

**简体中文** | [English](README.en.md)

这里放 [ModAVD](https://github.com/ModAVD/ModAVD) 整包要用、但 GitHub 的机器编不了的成品：在维护者或贡献者自己的机器上编好，传到这里的 [Release](https://github.com/ModAVD/ModAVDPrebuilts/releases)，主仓的工作流取去拼整包。

普通用户不用从这里下载，请到 [ModAVD 的 Release](https://github.com/ModAVD/ModAVD/releases/latest) 下整包。

## 放什么

- **只放 CI 编不了的**。CI 能编的组件在各自的仓库里编、发 Release。
- **不放 Google 的官方引擎、系统镜像和 SDK**，也不放任何密钥。
- 仓库里只有说明，成品都在 Release 附件里。

| 成品 | tag | 源码和编法 |
|---|---|---|
| Windows 新引擎 | `engine-win-x64-v<版本>` | [tools/build/next](https://github.com/ModAVD/ModAVD/blob/main/tools/build/next/README.md) |
| Windows 窗口程序 | `window-win-x64-v<版本>` | [tools/build](https://github.com/ModAVD/ModAVD/blob/main/tools/build/README.md) |
| Linux、macOS 窗口程序 | `window-linux-x64-v<版本>`、`window-macos-arm64-v<版本>` | 还没有。CI 编得了就不放这里 |
| Linux、macOS 整包 | `package-linux-x64-v<版本>`、`package-macos-arm64-v<版本>` | 还没有。交什么、怎么自查和登记见 [Linux 和 macOS 整包](https://github.com/ModAVD/ModAVD/blob/main/tools/pubrel/README.md#linux-和-macos-整包)。CI 打得了就不放这里 |

`<版本>` 是编它时对应的整包版本号。没有重编就不发新的，后面的整包接着用旧 tag。整包例外：`<版本>` 就是它要跟着发的那一版，每版按新版本号重打。

## 一个 Release 里有什么

1. 成品，和编译时生成的清单（引擎是 `build-next-manifest.json`，窗口是 `window-runtime-manifest.json`）。
2. `SHA256SUMS.txt`：上面每个文件的 SHA-256。
3. 说明里写清：
   - 源码：公开仓库和完整的提交号，补丁在主仓的哪个目录；
   - 怎么编的：系统、工具链版本、完整命令；
   - 许可证，和对应源码从哪里下载。

别人照着说明要能重新编一遍。

Linux、macOS 整包的 Release 里只放整包和源码包两个文件，不用清单和 `SHA256SUMS.txt`；说明照样写清。

## 怎么发

1. **先推源码。** 编译用的提交要已经在公开仓库里。
2. **上传前先扫一遍。** 成品和清单里不能有用户名、邮箱和本机的个人路径，用主仓的 [`scripts/privacy.py`](https://github.com/ModAVD/ModAVD/blob/main/scripts/privacy.py) 检查。
3. **先建草稿**，附件传齐、核过哈希再发布。这个仓库开了不可变 Release，发布后不能改附件，也不能补。传错了就换一个版本号重发，不要删掉重来。
4. 不要标成 Latest。这里几种成品共用一个仓库，Latest 没有意义。
5. **到主仓开 PR**，在 `tools/pubrel/config/package-inputs.json` 里写上 tag 和每个文件的 SHA-256。只有写进去的才会进整包，光在这里发 Release 不会影响用户。

macOS 的程序要签好名再传，拼包时不重新签。

## 许可证

每个成品的许可证不同，写在各自 Release 的说明里，全文在成品包和 ModAVD 整包的 `LICENSES` 目录里。
