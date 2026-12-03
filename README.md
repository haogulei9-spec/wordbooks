# RoamRead 词书仓库

RoamRead（`roamread`）Android App 的词书下载源。App 只读一个文件：`catalog.json`；
每本书是 `books/<id>.json`，格式与 App 内置 asset 完全一致，所以服务端不需要任何逻辑。

```
catalog.json           # 商店目录：id / 标题 / 词数 / 字节 / sha256 / 相对路径
meta.json              # 展示字段（语言、分类、排序、来源、许可），build 时合并进 catalog
books/<id>.json        # 词书本体
```

## 词典包 `dicts/`（v20，104 个）

查词用的 SQLite 词库，按「学习语言 × 释义语言」一个文件：

```
dicts/catalog.json              # {"schema":2,"packs":[{lang,gloss,label,path,bytes,sha256,version,entries}]}
dicts/dict-<l2>-<gloss>-v1.db   # 例：dicts/dict-ja-zh-v1.db = 日语词条 + 中文释义
```

- 学习语言 8 种：`en` `ja` `ko` `fr` `de` `es` `ru` `it`
- 释义语言 13 种：`zh` `en` `ja` `ko` `fr` `de` `es` `ru` `it` `pt` `ar` `vi` `tr`
- 表结构：`entry(term, lang, gloss, pos, phonetic, freq)` + `form(form, term)`；
  `lang` 是释义语言，没有对应译词的行回落成 `lang='en'` 的英文释义
- 包内 `meta` 记录 `schema/l2/gloss/entries/source`，App 侧用它校验语言对

## 当前内容

60 本书，共 **201,230** 词，合计 19.0 MB，分三类：

**1）英语词条 + 8 种语言释义（40 本，185,682 词）** — 给学英语的用户按母语选书，词表取自
App 内置考试词书，释义从英文维基词典的翻译段抽取：

| 语种 | 书 | 词数合计 | 单本范围 |
|---|---|---|---|
| 中文 `zh` | `en-cet4-zh` / `-cet6` / `-ielts-toefl` / `-kaoyan-pets` / `-gre` | 29,072 | 5,177–6,000 |
| 日语 `ja` | 同上 5 本 | 19,412 | 2,890–4,502 |
| 韩语 `ko` | 同上 5 本 | 16,052 | 2,000–4,000 |
| 德语 `de` | 同上 5 本 | 24,459 | 4,107–5,135 |
| 法语 `fr` | 同上 5 本 | 24,150 | 4,082–5,098 |
| 西班牙语 `es` | 同上 5 本 | 24,922 | 4,208–5,242 |
| 俄语 `ru` | 同上 5 本 | 24,195 | 4,104–5,126 |
| 葡萄牙语 `pt` | 同上 5 本 | 23,420 | 4,046–5,043 |

单本 id 规则：`en-<词表>-<语种>`，词表为 `cet4` / `cet6` / `ielts-toefl` / `kaoyan-pets` / `gre`。

**2）19 本「核心词汇」**（TUFS，CC BY 4.0）：每本约 350–410 词，释义为中文对应词，例句为原文例句。

**3）`ja-jlpt` 日语 JLPT N5–N1 共 8,089 词**（openjlpt，CC BY-SA 4.0），释义为英文。

单本体积最大 977 KB（`ja-jlpt`），远低于 App 的 4 MiB 上限；整仓 19 MB，可直接放 GitHub。

| id | 语种 | 词数 |
|---|---|---|
| `arb-core` | 阿拉伯语 | 393 |
| `de-core` | 德语 | 395 |
| `es-core` | 西班牙语 | 394 |
| `fr-core` | 法语 | 396 |
| `id-core` | 印尼语 | 401 |
| `ja-core` | 日语 | 376 |
| `km-core` | 高棉语 | 397 |
| `ko-core` | 韩语 | 412 |
| `lo-core` | 老挝语 | 400 |
| `mn-core` | 蒙古语 | 378 |
| `zsm-core` | 马来语 | 354 |
| `my-core` | 缅甸语 | 355 |
| `pt-br-core` | 葡萄牙语（巴西） | 395 |
| `ru-core` | 俄语 | 399 |
| `th-core` | 泰语 | 401 |
| `fil-core` | 菲律宾语 | 410 |
| `tr-core` | 土耳其语 | 396 |
| `ur-core` | 乌尔都语 | 405 |
| `vi-core` | 越南语 | 402 |

## 词书 JSON 格式

```json
{
  "id": "dict:de-core",
  "title": "德语核心词汇 395",
  "entries": [
    {
      "term": "Abendessen",
      "definition": "晚饭",
      "phonetic": "",
      "example": "Nach dem Abendessen sehe ich einen Film."
    }
  ]
}
```

约束（App 端 `WordBookParser` 会校验）：`id` 必须是 `dict:` 前缀；`entries` 不超过
20,000 条；`term` 不能为空；`definition` 建议不超过 120 字；单文件不超过 8 MiB。

## 重新生成

```bash
# 1) 取词源（25 MB）
curl -LO https://github.com/omwn/tufs/releases/latest/download/tufs.db.gz
gunzip tufs.db.gz

# 2) 生成词书 + meta.json（仓库根目录执行）
python tools/gen_wordbooks_tufs.py --db tufs.db --out .
#    只生成部分语种：--langs de,fr,es,ja

# 3) 重算 catalog.json
python tools/gen_wordbook_catalog.py --build .

# 4) 发布前自检（sha/bytes/words 与文件必须完全一致）
python tools/gen_wordbook_catalog.py --check .
```

## 加一本新书

1. 把书放进 `books/<id>.json`，`id` 字段写 `dict:<id>`；
2. 如果想控制语言/分类/排序，在 `meta.json` 的 `books` 里加一条；
3. `--build` → `--check` → commit。

## 更新已发布的目录

App 端对目录有约 12 小时的缓存，CDN（jsDelivr）也有缓存。**改内容必须打新 tag**
（`v1` → `v2`），只改 `main` 分支用户看不到变化。上传与排错见 [`UPLOAD.md`](UPLOAD.md)。

## 许可

数据 **CC BY 4.0**，来源与署名要求见 [`NOTICE.md`](NOTICE.md)。本仓库的脚本
（`tools/*.py`）随代码库采用与主仓库一致的许可。
