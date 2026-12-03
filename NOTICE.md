# NOTICE — 数据来源与署名

本仓库的 `books/*.json` 是从下列开放数据集转换而来的**衍生数据**，按来源许可要求署名。

## 1. TUFS Basic Vocabulary Wordnets（全部语种）

- 项目：TUFS Basic Vocabulary Wordnets — https://omwn.org/tufs/
- 维护：Open Multilingual Wordnet (OMWN) / 东京外国语大学（TUFS）基础词汇
- 原始数据：TUFS Open Language Resources — https://malindo.aa-ken.jp/TUFSOpenLgResources.html
- 数据库：`tufs.db.gz` — https://github.com/omwn/tufs/releases
- **许可：CC BY 4.0** — https://creativecommons.org/licenses/by/4.0/
- 使用字段：各语言 lemma（`forms`）、中文简体 lemma（`cmn-Hans`）、例句（`examples`）、
  读音（`pronunciations`）
- 转换方式：按 ILI 对齐的 synset，把目标语言 lemma 作为 `term`、中文 lemma 作为
  `definition`；同一词形的多个义项合并为一条，用「；」分隔；例句截断至 160 字符。

同库内还引用了下列上游词网（其数据同样以 CC BY 4.0 汇入 TUFS 数据库）：

- Open English WordNet (OEWN) — https://github.com/globalwordnet/english-wordnet — CC BY 4.0
- Collaborative Interlingual Index (CILI) — https://github.com/globalwordnet/cili — CC BY 4.0
- 各语言 TUFS Basic Wordnet（ja/ko/de/fr/es/ru/…）— CC BY 4.0

## 2. English Wiktionary（`en-*-<lang>` 40 本书中的 7 个非中文语种）

- 来源：English Wiktionary — https://en.wiktionary.org/
- 抓取接口：`https://en.wiktionary.org/w/api.php`（`action=query&prop=revisions&rvslots=main`，
  仅解析词条「Translations」段里的 `{{t|代码|词}}` 模板）
- **许可：CC BY-SA 3.0 / GFDL 双许可** — https://creativecommons.org/licenses/by-sa/3.0/
- 使用字段：语言代码、译词（ja / ko / de / fr / es / ru / pt）
- 转换方式：同一英语词条同一语种最多取 3 个译词，`；` 连接；英语词表本身取自 App 内置词书
  （CET-4 / CET-6 / IELTS / TOEFL / 考研 / PETS-3 / GRE）
- 抓取时间：2026-12-01，覆盖 17,897 个英语词条

说明：`en-*-zh` 五本书的释义直接来自 App 内置词书，未使用维基数据。

## 3. openjlpt（仅 `books/ja-jlpt.json`）

- 项目：openjlpt — https://pypi.org/project/openjlpt/
- **许可：CC BY-SA 4.0** — https://creativecommons.org/licenses/by-sa/4.0/
- 使用字段：词形（`word`）、读音（`reading`）、英文释义（`meanings`）、日语例句（`examples[].ja`）
  以及 JLPT 等级（N5–N1）
- 转换方式：按 N5→N1 顺序合并去重，`definition` 取英文释义前 3 条（`；` 分隔），
  `phonetic` 取读音，`example` 取首条例句
- **注意：该书的释义为英文**（源数据只有英文释义），若你对释义语言有严格中文要求，
  请不要启用这本书
- 该数据集包含 Tatoeba 例句（CC BY 2.0 FR）

由于 `ja-jlpt` 以 CC BY-SA 4.0 分发，**这本书的衍生数据也需以 CC BY-SA 4.0 分发**；
其余基于 TUFS 的书仍是 CC BY 4.0。两种许可并存，请勿把 `ja-jlpt` 的数据混入
以 CC BY 4.0 声明的数据集。

## 4. 词典包 `dicts/`（v20，104 个）

`dicts/*.db` 是查词用的 SQLite 词库，按「学习语言 × 释义语言」拆分，来源与词书不同：

- **词头（学习语言的词表）**
  - `en`：ECDICT（https://github.com/skywind3000/ECDICT）**MIT 许可**，并与 App 内置词书交叉
  - `ja`：JMdict（https://www.edrdg.org/jmdict/）**CC BY-SA 4.0**，经 App 内置 `dict-ja` 词表转换
  - `ko` `fr` `de` `es` `ru` `it`：kaikki.org 的 English Wiktionary 抽取
    （https://kaikki.org/dictionary/）**CC BY-SA 3.0**
- **释义（译词）**
  - `zh`：优先取 ECDICT 的中文释义（经词头对应的英文 lemma 反查），缺失时用下面的维基译词
  - 其余 12 种：English Wiktionary 词条 Translations 段中对应语种的译词
    （CC BY-SA 3.0 / GFDL 双许可）
- **加工方式**：先用英文释义把词头对齐到英文 lemma（按词性、义项筛选），再取该 lemma 在目标
  语种的译词，最多 3 个、`；` 连接；没有译词的行保留英文释义（`lang='en'`）。全部为数据加工，
  没有机器翻译。
- 因为含维基词典衍生内容，**`dicts/` 下的数据同样以 CC BY-SA 3.0 分发**；App 代码闭源，
  但这些数据包是独立文件，可单独复制、修改、再分发。

## 5. 使用与再分发- 你可以自由复制、修改、再分发本仓库的词书数据，**前提是保留本 NOTICE、注明来源为
  TUFS Basic Vocabulary Wordnets 并链接 CC BY 4.0 许可**。
- 若你基于本仓库数据制作衍生数据集，需以 CC BY 4.0 分发该衍生数据。
- 本仓库不包含任何 GPL 系词表（FreeDict / qwerty-learner 等均未使用）。

## 6. 已知限制

- 每个语种仅约 350–410 词：TUFS 只覆盖「基础核心词汇」，且其中约 60–90% 的 synset 能在
  中文词网里找到对应词；未命中的条目不生成。
- `definition` 是**中文对应词**，不是词典释义；一词多义按「；」并列。
- `phonetic` 只在数据源提供时存在（目前仅日语有假名读音，其余多为空）。
- 词形为数据源中的书写形式（德语名词保留首字母大写），App 侧建卡时会额外生成小写 id。
