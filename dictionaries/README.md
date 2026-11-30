# 词典索引

`index.json` 是设备端「设置 → 阅读 → 下载词典」读的列表。

**Gitee 和 GitHub 各有一份，内容相同、地址不同**：目录里的 `url` 必须指向
本平台自己的 Release 附件地址。设备选了哪个源，就只会去那个源的地址下载；
两边的目录不能互相引用。

```json
{
  "version": 1,
  "items": [
    {
      "id": "wiktionary_de",
      "name": "德语词典",
      "lang": "de",
      "folder": "wk_de",
      "url": "https://gitee.com/liui001/nightcat-epaper-ota/releases/download/alfada_dict_v1/alfada-dict-de-v1.zip",
      "size": 18356961,
      "sha256": "…64 位十六进制…"
    }
  ]
}
```

| 字段 | 含义 |
|---|---|
| `id` | 唯一标识，发布后不改 |
| `name` | 界面上显示的名字 |
| `lang` | 语言标签（`de`、`zh`、`pt`…）。设备端用它**按书籍语言自动选词典** |
| `folder` | 装到设备上的目录名（TF 卡 `/dictionaries/<folder>/`） |
| `size` | 包字节数 |
| `sha256` | 包的 sha256，**设备端会自己校验**，对不上就丢弃整包 |
| `url` | 包下载地址，必须是本平台的 Release 附件地址 |

`license` / `source` / `origin` / `entries` 是额外字段，设备端忽略，留给人看。

## 词典包的结构

包是**扁平**的 zip（设备端只接受不带路径的成员名），解开后是：

```
dict-<lang>.idx        必需，索引，**无文件头**
dict-<lang>.dict.dz    释义正文（dictzip 压缩）
dict-<lang>.ifo        词典信息，sametypesequence=h 表示释义是 HTML
dict-<lang>.syn        同义词
```

设备端会在词典旁自动生成 `.qidx` / `.sidx` 索引 sidecar，**不用我们打包**。

### 目录里为什么有两种写法

`index.json` 里一个词典有两种写法：

- **`files[]`**：列出词典的**每个文件**和它自己的 sha256。设备端据此知道每个文件
  是不是已经装在卡上、是不是还是目录里那一份——**没变的文件直接复用，只下载缺的
  和变了的那几个**。这是更新省流量的关键。
- **`url`（整包）**：词典整体是一个 zip，设备端下下来解开。**只有一个词典用这种
  写法**：俄语词典的 `.syn` 有 107.5 MB，超过 Gitee 的单附件 100 MB 上限，
  拆不开；它的目录里没有 `files[]`，更新时整包重下。查词不受影响（`.idx` +
  `.dict.dz` 就够，`.syn` 只增加同义词扩展）。

其余词典的成员都单独作为附件发布，附件名带文件内容哈希的前 12 位
（`alfada-dict-zh-v2.zip__dict-zh.idx__fdc0f0bed79c`）——变了的内容不会落在
旧名字上。

Gitee 的**整个 release 附件加起来有 1 GB 配额**，所以词典的整包不再额外上传
（只有成员放不下的那本才用整包）。

### 两个容易踩的坑

1. **`.idx` 必须没有文件头**。设备端从第 0 字节开始读
   `词条 NUL + BE32 偏移 + BE32 长度`，标准 StarDict 的 16 字节头会让它
   从头开始乱读。ECDICT、reader-dict、Vuizur 的包都是无头的。
2. **`.idx` 必须按小写键排序**。设备端查词用的是逐字节小写比较
   （`StringUtils::asciiCaseCmp`），按大小写敏感排的索引会让二分查找落错
   位置。本仓库里的包已经重排过（重排只动 `.idx` 的条目顺序，`.dict` 内容
   不变，因为每条自带绝对偏移）；`.syn` 里的序号同步重映射。

## 词典包从哪来、授权是什么

再分发时的义务：署名（下面每一行即为署名）、指明授权、并把衍生作品按同一许可发布。

* **reader.dict / Wiktionary**（20 种：丹麦语词典、乌克兰语词典、俄语词典、保加利亚语词典、加泰罗尼亚语词典、土耳其语词典、德语词典、意大利语词典、挪威语词典（书面挪威语）、捷克语词典、法语词典、波兰语词典、瑞典语词典、立陶宛语词典、罗马尼亚语词典、芬兰语词典、英语词典、荷兰语词典、葡萄牙语词典、西班牙语词典）：单语词典，释义就是本族语，带词源和同义词，文件格式为 StarDict + dictzip。授权见 <https://www.reader-dict.com/legal-mentions>。 授权：CC BY-SA 4.0。
* **Vuizur / Wiktionary**（12 种：匈牙利语词典、印尼语词典、哈萨克语词典、希伯来语词典、斯洛伐克语词典、斯洛文尼亚语词典、波斯尼亚语词典（塞克罗地亚语维基）、波斯语词典、白俄罗斯语词典、越南语词典、阿塞拜疆语词典、阿拉伯语词典）：词条是本族语，释义是英语，同样带同义词。仓库声明授权与 Wiktionary 一致，即 **CC BY-SA 3.0 与 GFDL 双授权**（<https://github.com/Vuizur/Wiktionary-Dictionaries>）。 授权：CC BY-SA 3.0 / GFDL。
* **chinese-xinhua / CC-CEDICT**（1 种：中文词典（字·词））：汉字 16,142 条、词语 264,434 条、成语 30,895 条、歇后语 14,032 条（<https://github.com/pwxcoo/chinese-xinhua>），加 CC-CEDICT 词条 125,485 条（<https://www.mdbg.net/chinese/export/cedict/>），每条带拼音、字义/词义/出处。**CC-CEDICT 部分是 CC BY-SA 4.0；chinese-xinhua 仓库没有 LICENSE 文件**，README 只写「从网上收集整理、无商业目的」，即许可未声明——公开可下载不等于允许再分发，商用前需要确认。 授权：CC BY-SA 4.0（CC-CEDICT 部分）; chinese-xinhua 未声明许可。
* **chinese-poetry / chinese-poetry**（1 种：中文诗词注释）：唐诗、宋词、元曲、楚辞、四书五经、诗经、论语、蒙学，逐句可查，带读音、篇名、作者与原文；繁体原文同时用简体写法建了别名，简体读者查得到。繁简别名表来自 OpenCC（**Apache-2.0**）。 授权：MIT（chinese-poetry）; 繁简别名表 OpenCC Apache-2.0。

逐个词典：

| 语言 | 词条数 | 来源 | 授权 |
|---|---:|---|---|
| 阿拉伯语词典 | 15428 | Vuizur / Wiktionary | CC BY-SA 3.0 / GFDL |
| 阿塞拜疆语词典 | 7721 | Vuizur / Wiktionary | CC BY-SA 3.0 / GFDL |
| 白俄罗斯语词典 | 3491 | Vuizur / Wiktionary | CC BY-SA 3.0 / GFDL |
| 保加利亚语词典 | 14564 | reader.dict / Wiktionary | CC BY-SA 4.0 |
| 波斯尼亚语词典（塞克罗地亚语维基） | 52373 | Vuizur / Wiktionary | CC BY-SA 3.0 / GFDL |
| 加泰罗尼亚语词典 | 49021 | reader.dict / Wiktionary | CC BY-SA 4.0 |
| 捷克语词典 | 48532 | reader.dict / Wiktionary | CC BY-SA 4.0 |
| 丹麦语词典 | 11697 | reader.dict / Wiktionary | CC BY-SA 4.0 |
| 德语词典 | 185495 | reader.dict / Wiktionary | CC BY-SA 4.0 |
| 英语词典 | 851519 | reader.dict / Wiktionary | CC BY-SA 4.0 |
| 西班牙语词典 | 111228 | reader.dict / Wiktionary | CC BY-SA 4.0 |
| 波斯语词典 | 9962 | Vuizur / Wiktionary | CC BY-SA 3.0 / GFDL |
| 芬兰语词典 | 126824 | reader.dict / Wiktionary | CC BY-SA 4.0 |
| 法语词典 | 520205 | reader.dict / Wiktionary | CC BY-SA 4.0 |
| 希伯来语词典 | 9511 | Vuizur / Wiktionary | CC BY-SA 3.0 / GFDL |
| 匈牙利语词典 | 33579 | Vuizur / Wiktionary | CC BY-SA 3.0 / GFDL |
| 印尼语词典 | 12569 | Vuizur / Wiktionary | CC BY-SA 3.0 / GFDL |
| 意大利语词典 | 74985 | reader.dict / Wiktionary | CC BY-SA 4.0 |
| 哈萨克语词典 | 8148 | Vuizur / Wiktionary | CC BY-SA 3.0 / GFDL |
| 立陶宛语词典 | 30079 | reader.dict / Wiktionary | CC BY-SA 4.0 |
| 挪威语词典（书面挪威语） | 15581 | reader.dict / Wiktionary | CC BY-SA 4.0 |
| 荷兰语词典 | 198682 | reader.dict / Wiktionary | CC BY-SA 4.0 |
| 波兰语词典 | 117257 | reader.dict / Wiktionary | CC BY-SA 4.0 |
| 葡萄牙语词典 | 86999 | reader.dict / Wiktionary | CC BY-SA 4.0 |
| 罗马尼亚语词典 | 73522 | reader.dict / Wiktionary | CC BY-SA 4.0 |
| 俄语词典 | 390248 | reader.dict / Wiktionary | CC BY-SA 4.0 |
| 斯洛伐克语词典 | 5572 | Vuizur / Wiktionary | CC BY-SA 3.0 / GFDL |
| 斯洛文尼亚语词典 | 4043 | Vuizur / Wiktionary | CC BY-SA 3.0 / GFDL |
| 瑞典语词典 | 90794 | reader.dict / Wiktionary | CC BY-SA 4.0 |
| 土耳其语词典 | 164604 | reader.dict / Wiktionary | CC BY-SA 4.0 |
| 乌克兰语词典 | 38929 | reader.dict / Wiktionary | CC BY-SA 4.0 |
| 越南语词典 | 30996 | Vuizur / Wiktionary | CC BY-SA 3.0 / GFDL |
| 中文词典（字·词） | 455811 | chinese-xinhua / CC-CEDICT | CC BY-SA 4.0（CC-CEDICT 部分）; chinese-xinhua 未声明许可 |
| 中文诗词注释 | 1351210 | chinese-poetry / chinese-poetry | MIT（chinese-poetry）; 繁简别名表 OpenCC Apache-2.0 |

## 还没有的

产品固件一共支持 36 种界面语言，上面 34 种有词典。三种语言的情况分别是：

| 语言 | 情况 |
|---|---|
| 波斯尼亚语（bs） | **有词典，但用的是塞克罗地亚语维基词典**：波斯尼亚语自己的维基词典几乎是空的（最新转储去掉命名空间后 0 个词条模板），没有可再分发的现成词典。塞克罗地亚语那份 52 373 条，常用词抽查全部命中 |
| 瓦伦西亚语（ca-valencia） | Wikimedia 没有这个维基词典版本；用**加泰罗尼亚语**词典，里面收了大量瓦伦西亚语词形。设备端按主语言标签匹配，所以 `ca-valencia` 会命中 `ca` |
| 猩猩语（ook） | 上游项目的玩笑语言，没有词典这个东西 |

葡萄牙语的两种界面（`pt-BR` / `pt-PT`）用同一份词典，`lang` 标 `pt`，
设备端按主语言标签匹配，两种都能命中。

## 重新做一遍

```bash
python3 scripts/fetch_sources.py                  # 下载源包
python3 scripts/build_dictionaries.py             # 转成设备格式，重排索引，算 sha256
python3 scripts/verify_dictionaries.py            # 按固件的查词算法逐包仿真验证
python3 scripts/publish_dictionaries.py           # 上传两端、写目录、匿名回读校验
python3 scripts/verify_published_dictionaries.py  # 只读回：两端目录 + 每个包逐字节核对
```

`verify_dictionaries.py` 复刻了固件的 `.idx` 解析、`.qidx` 采样、二分下降、
线性扫描、序号定位和 dictzip 随机读，逐个词条查回来比对，所以“包能用”不是靠眼睛看。
这是**仿真**：脚本按固件的算法重写了一遍，设备上的固件本身要在真机上跑过才算数。
