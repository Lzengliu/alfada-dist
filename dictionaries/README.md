# 词典索引

`index.json` 是设备端「设置 → 阅读设置 → 词典 → 下载词典」读的列表。

```json
{
  "version": 1,
  "items": [
    {
      "id": "zh_cn_modern",
      "name": "现代汉语词典",
      "lang": "zh-CN",
      "folder": "zh_cn_modern",
      "size": 12582912,
      "sha256": "…64 位十六进制…",
      "url": "https://gitee.com/liui001/alfada-dist/releases/download/dict_zh_cn_modern/dict_zh_cn_modern.zip"
    }
  ]
}
```

| 字段 | 含义 |
|---|---|
| `id` | 唯一标识，发布后不改 |
| `name` | 界面上显示的名字 |
| `lang` | 语言标签，BCP-47 风格（`zh-CN`、`en`…）。设备端用它**按书籍语言自动选词典** |
| `folder` | 装到设备上的目录名（TF 卡 `/dictionaries/<folder>/`） |
| `size` | 包字节数 |
| `sha256` | 包的 sha256，**设备端会自己校验**，对不上就丢弃 |
| `url` | 包下载地址，必须是本平台的 Release 附件地址 |

## 词典包的结构

包解开后应该是这样（设备端按 StarDict 布局读）：

```
<folder>/
  <stem>.idx        必需，索引，未压缩
  <stem>.dict       释义正文，或 <stem>.dict.dz（dictzip 压缩，更小）
  <stem>.syn        可选，同义词
  <stem>.ifo        可选，词典信息
```

设备端会在词典旁自动生成 `.qidx` / `.sidx` 索引 sidecar，**不用我们打包**。

## 装进去之前必须确认授权

词典条目的版权状况差异极大。**来源或授权没确认的词典不要传到这个仓库**：仓库是公开的，传上去就是公开分发。
