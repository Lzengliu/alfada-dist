# OTA 清单

`alfada_s3_latest.txt` 是设备端「在线升级」直接读的清单，**格式固定 4 行，第 5 行起是更新说明**（设备会显示）：

```
v1.2
https://gitee.com/liui001/alfada-dist/releases/download/alfada_ota_v1.2/alfada_ota_v1.2.bin
<64 位十六进制 sha256>
<字节数>
—— 第 5 行起：更新说明，一行一条 ——
```

三条硬规则：

1. **第 2 行的 URL 必须是本平台自己的 Release 附件地址**（Gitee 源指向 Gitee，GitHub 源指向 GitHub）。
2. **第 3 行的 sha256 是对那个具体文件的承诺**，不是对源码的承诺。固件二进制不是字节可复现的（app descriptor 里有链接时刻的时间戳），换包必须重新算哈希。
3. **第 4 行的字节数也要跟着换**。

设备端的校验顺序是：清单 → 下载 → 算 sha256 → 比对 → 比大小 → 查镜像里的 chip_id 与板级 tag → 全部通过才写进另一个 app 分区。任何一项不过，整包丢弃并拒绝升级。

固件包本体作为 Release 附件上传，tag 用 `alfada_ota_v<版本>`，附件名 `alfada_ota_v<版本>.bin`。例如：

```
https://gitee.com/liui001/alfada-dist/releases/download/alfada_ota_v1.2/alfada_ota_v1.2.bin
https://github.com/Lzengliu/alfada-dist/releases/download/alfada_ota_v1.2/alfada_ota_v1.2.bin
```
