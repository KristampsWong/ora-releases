# ora-releases

Ora 的构建产物。**源码不在这里** —— 在私有的 `KristampsWong/ora`。

这个仓库只有一个用途：托管 release 资产，并因此成为已安装的 app 读取的
**自动更新源**。它必须是公开的 —— app 拉更新时不带任何凭据，私有仓库的
release 资产无 token 不可达。

每个版本的资产：

| 文件 | 谁用 |
|---|---|
| `Ora-<版本>-arm64.dmg` | 新用户下载安装 |
| `Ora-<版本>-arm64-mac.zip` | **老用户自动更新真正下载的那个**（Squirrel.Mac 只认 zip） |
| `latest-mac.yml` | 更新源清单，app 每 6 小时拉一次 |

发版由源码仓库的 `scripts/release.sh` 完成（本地跑，签名和公证都在开发机上），
不要手工在这里创建 release —— 手工建的 release 不会有 `latest-mac.yml`，
表现是所有已装用户静默地永远收不到更新。
