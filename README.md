# alfada-dist

阿尔法蛋电子阅读器的**统一分发仓库**。OTA 固件包、词典包、字体包都放在这里。

**GitHub 与 Gitee 各有一份镜像，目录结构与清单格式完全一致。** 设备端「设置 → 在线升级 / 下载词典」里的**下载源**就是在两者之间切换：

| 源 | 仓库 | 清单地址 |
|---|---|---|
| Gitee（国内） | `gitee.com/liui001/alfada-dist` | `https://gitee.com/liui001/alfada-dist/raw/master/ota/alfada_s3_latest.txt` |
| GitHub（国外） | `github.com/Lzengliu/alfada-dist` | `https://raw.githubusercontent.com/Lzengliu/alfada-dist/main/ota/alfada_s3_latest.txt` |

## 目录

| 路径 | 内容 | 谁来读 |
|---|---|---|
| `ota/alfada_s3_latest.txt` | OTA 清单：4 行 + 更新说明 | 设备端「在线升级」 |
| `dictionaries/index.json` | 词典索引（语言、名字、大小、sha256、下载地址） | 设备端「设置 → 阅读设置 → 词典 → 下载词典」 |
| `fonts/index.json` | 字体索引 | 设备端「设置 → 阅读设置 → 字体」 |
| Releases 的附件 | 固件 / 词典 / 字体**包本体** | 上面几个清单里的 URL 指向它 |

包本体一律放 **Release 附件**，不放仓库文件里 —— 仓库只放清单和索引。清单里的 URL 必须是**该平台自己的附件地址**：设备用 Gitee 源时只能从 Gitee 下载，用 GitHub 源时只能从 GitHub 下载，这样在境外不会去连 Gitee、在国内不会去连 GitHub。

## 不要手改清单

清单和索引由 `alfada-reader` 仓库里的脚本生成（`scripts/gen_dist_manifests.py`），手改会在下一次发布时被覆盖。

## 许可

**放进这个仓库的每一个包，都必须是可以公开再分发的。** 词典条目的版权状况差异极大（现代汉语词典、牛津系列等都有版权），**来源与授权没确认的词典不要传上来**。字体同理：SIL OFL 之类明确允许再分发的可以放，来源不明的不要放。

包本体一律放 Release 附件，不放仓库文件里。
