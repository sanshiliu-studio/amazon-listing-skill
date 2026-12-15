<p align="center">
  <img src="assets/readme-banner.svg" alt="三十六亚马逊文案生成器，输出五项文案和独立审核备注" width="1200" />
</p>

<h1 align="center">三十六亚马逊文案生成器</h1>

<p align="center">
  <strong>在 Codex 中提供产品资料，生成或优化亚马逊 Listing。多语言文案可分别复制。</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Codex-Skill-0f766e?style=flat-square" alt="Codex Skill" />
  <img src="https://img.shields.io/badge/Output-5_fields-2563eb?style=flat-square" alt="5 copy fields" />
  <img src="https://img.shields.io/badge/Copy-TXT-16a34a?style=flat-square" alt="TXT 纯文本复制" />
  <img src="https://img.shields.io/badge/Output-Multilingual-7c3aed?style=flat-square" alt="多语言输出" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL--3.0-0284c7?style=flat-square" alt="License AGPL-3.0-only" /></a>
</p>

<p align="center">
  <a href="#快速安装">快速安装</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#完整输出示例">效果展示</a> ·
  <a href="使用说明.md">使用说明</a> ·
  <a href="Update%20Log.md">更新日志</a> ·
  <a href="README.en.md">English</a> ·
  <a href="https://sanshiliu.com">作者网站</a>
</p>

<p align="center">调用名　<code>$sanshiliu-amazon-listing-skill</code></p>

## 核心功能

| 任务 | 你会得到什么 |
| --- | --- |
| 生成完整 Listing | 标题、商品要点、五点、产品描述和后台搜索词，也能单独生成任一字段 |
| 整理 Search Terms | 一行用空格分隔的关键词，附关键词覆盖情况和未采用原因 |
| 多语言本地化 | 每个站点、语言和版本各自成块，方便分别复制和校对 |
| 优化已有文案 | 按指定范围润色，保留原有规格、配件、适用条件和关键词 |
| 审核文案 | 检查长度、重复词及格式，标出商标风险和需要补充证据的说法 |
| 复制或下载 TXT | 正文放在可复制的纯文本块中，审核备注放在块外，也可要求提供 UTF-8 文件 |

## 快速安装

首次安装可直接[下载 ZIP](https://github.com/sanshiliu-studio/amazon-listing-skill/archive/refs/heads/main.zip)。解压后，将直接包含 `SKILL.md` 的文件夹改名为 `sanshiliu-amazon-listing-skill`，放到以下任一位置。

| 使用范围 | 安装目录 |
| --- | --- |
| 当前用户的所有项目 | Windows 用 `%USERPROFILE%\.agents\skills\`，macOS 和 Linux 用 `~/.agents/skills/` |
| 仅当前项目 | 项目根目录下的 `.agents/skills/` |

也可以用 Git 安装。下面的命令适用于当前用户的所有项目。

<details>
<summary><strong>Windows PowerShell 安装</strong></summary>

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.agents\skills" | Out-Null
git clone https://github.com/sanshiliu-studio/amazon-listing-skill.git "$env:USERPROFILE\.agents\skills\sanshiliu-amazon-listing-skill"
```

</details>

<details>
<summary><strong>macOS / Linux 安装</strong></summary>

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/sanshiliu-studio/amazon-listing-skill.git ~/.agents/skills/sanshiliu-amazon-listing-skill
```

</details>

**已有安装**请先[更新原目录](#更新已有安装)。如果仍在使用旧目录名 `amazon-listing-skill`，更新后将它改为 `sanshiliu-amazon-listing-skill`。仓库地址仍是 `sanshiliu-studio/amazon-listing-skill`。

找不到技能时，确认新目录下能直接看到 `SKILL.md`，再重启 Codex。也可以[按完整路径调用](使用说明.md#一-快速开始)。[OpenAI 技能安装位置](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## 快速开始

将下面的示例复制到 Codex 即可试用。示例使用虚构商品，实际使用时请替换成已确认的产品资料。

```text
使用 $sanshiliu-amazon-listing-skill，生成美国站英文完整 Listing。

产品：无品牌红色聚丙烯收纳盒，敞口无盖
外部尺寸：长 20 cm，宽 15 cm，高 10 cm
包装：仅含一个收纳盒，不含文具
用途：在家庭办公室的桌面上收纳笔、便签等文具
关键词：storage box, storage bin, desk organizer, desktop organizer,
office organizer, stationery holder, red plastic container, open top box

请说明尺寸和包装内容，核对关键词覆盖情况。缺少关键资料时先问我。
```

还可以附上图片、规格表、包装或已有文案。资料不全时，技能会优先询问一至三个关键问题。[查看资料模板](使用说明.md#二-准备哪些产品资料)

## 完整输出示例

以下为上面这款收纳盒的英文示例。复制整块即可取得五个字段。

```text
Title:
Red Open-Top Storage Box for Desk Supplies, 1 Pack

Item Highlights:
Polypropylene, 20 × 15 × 10 cm (7.9 × 5.9 × 3.9 in), Home Office Stationery Organizer

Bullet Points:
1. Open top: Reach for pens and sticky notes without lifting a lid
2. Desk space: Compare the 20 × 15 cm (7.9 × 5.9 in) footprint with the space beside your keyboard
3. Height: Check the 10 cm (3.9 in) height against the space under your desk shelf
4. Material: Red polypropylene body for keeping stationery together in one spot
5. Package contents: One storage box supplied without a lid or stationery

Product Description:
Keep pens, sticky notes and other stationery together on your desk. The open top lets you pick out what you need while you work.

The red polypropylene box measures 20 × 15 × 10 cm (7.9 × 5.9 × 3.9 in). The package includes one box. A lid and stationery are not included.

Search Terms:
storage box bin desk desktop office organizer stationery holder red plastic container open top
```

**审核备注示例**　标题 50 个字符，Search Terms 共 94 个 UTF-8 字节，含空格。8 组候选短语中的单词均已覆盖，共享词只保留一次。上架前请核对实物尺寸、包装内容和目标类目的字段限制。

## 多语言分开复制

在请求中加上「只写产品描述，提供英文和中文校对稿，分别输出」。每个版本都能单独复制。需要下载时，可要求按语言、站点和版本分别提供 UTF-8 `.txt` 文件。

**美国站 · 英文描述**

```text
Keep pens, sticky notes and other stationery together on your desk. The open top lets you pick out what you need while you work.

The red polypropylene box measures 20 × 15 × 10 cm (7.9 × 5.9 × 3.9 in). The package includes one box. A lid and stationery are not included.
```

**中文校对稿**

```text
把笔、便签和其他文具集中放在桌面上。敞口设计方便你在工作时直接取用。

这款红色聚丙烯收纳盒的尺寸为 20 × 15 × 10 厘米（约 7.9 × 5.9 × 3.9 英寸）。包装内含一个收纳盒，不含盖子和文具。
```

## Search Terms 怎么去重

**去重只在 Search Terms 内部进行。** 标题、五点、商品要点或产品描述中已有的相关关键词，仍可放进 Search Terms，不因跨字段重复而被删除或降低优先级。

例如 `desk organizer`、`desktop organizer`、`office organizer` 可以整理为：

```text
desk desktop office organizer
```

共享词只出现一次，各条短语中的有效词仍会保留。关键词覆盖不等于已经被 Amazon 索引，也不保证排名。

## 优化已有 Listing

默认只修改你指定的字段，并保留原有信息和细节。遇到超限、证据不足或事实冲突时，先在正文外标出问题，由你决定如何取舍。有具体证据支持商标侵权风险时，可改写或移除相关表述，并说明原文、处理方式、理由和来源。[查看原文保留规则](使用说明.md#txt-输出与原文保留)

```text
使用 $sanshiliu-amazon-listing-skill，只优化下面的英文五点。
保留所有规格、适用条件和包装内容。把需要我决定的修改列在正文外。
原文：（粘贴五点）
```

## 常用指令

### 只写产品描述

```text
使用 $sanshiliu-amazon-listing-skill，只生成英文产品描述。
产品事实：（填写已确认的产品资料）
目标站点：（填写）
消费者最关注的问题及已确认答案：（填写）
请用纯文本自然段，不新增没有依据的卖点。
```

描述围绕四个方向自然展开：**功能与特性 → 使用场景 → 材质与规格 → 消费者关注点**。信息不足时会询问或省略，不会将五点简单拼成一段。Product Description 与 A+ 内容是不同交付项。

### 只整理 Search Terms

```text
使用 $sanshiliu-amazon-listing-skill，只生成 Search Terms 和简短审核备注。
产品事实：（填写）
目标站点和语言：（填写）
候选关键词及优先级：（粘贴）
请核对关键词覆盖情况，说明未采用关键词的具体原因。
```

更多模板见[使用说明](使用说明.md#四-常用请求模板)。专项规则见[产品描述](references/amazon-description-rules.md)、[搜索词](references/amazon-search-terms.md)和[审核清单](references/compliance-checklist.md)。

## 校验与审核

日常可以直接说“请运行这个技能的校验，并告诉我仍需确认什么”。卖家无需自己操作脚本。

<details>
<summary><strong>查看默认预算和手动校验方法</strong></summary>

| 字段 | 默认设置 |
| --- | --- |
| 标题 | 75 字符，含空格 |
| Item Highlights | 125 字符，含标点和空格 |
| 五点 | 默认生成五条；校验至少三条，每条 10–255 字符 |
| 产品描述 | 2,000 字符写作预算，含空格和换行 |
| Search Terms | 美国站草稿保守使用最多 249 UTF-8 字节，计入空格 |

上述设置不替代站点与产品类型的当前要求。五条是写作偏好，五点长度需要按产品类型确认。搜索词按字节计算，中文、日文和部分重音字符会占多个字节。

从技能目录运行以下命令；在其他目录运行时使用完整路径。脚本只依赖 Python 标准库。

```bash
python scripts/validate_listing.py listing.json --require-description
python scripts/validate_listing.py description.json --description-only
python scripts/validate_listing.py --help
```

`product_description` 提供时必须是非空字符串。旧 JSON 可以省略它；新完整 Listing 可用 `--require-description` 确认描述存在，独立描述使用 `--description-only`。

预算参数包括 `--title-max-chars`、`--min-bullets`、`--bullet-min-chars`、`--bullet-max-chars`、`--description-max-chars`、`--search-max-bytes`。数值必须是正整数，五点最小长度不能大于最大长度。放宽参数不会自动建立合规性。

描述采用纯文本格式，因此脚本会拒绝 `<br>` 等 HTML 标签；这是本技能的格式选择。完整 JSON 结构见 [SKILL.md](SKILL.md)。

</details>

`PASSED` 表示选定设置下的机械检查通过。来源关键词覆盖、商标、兼容性、受监管声明、单位换算及当前站点规则仍需审核；中文、日文未分词文本的重复概念也需要人工检查。

## 适用范围

一般商品可按目标站点和语言起草。沙特阿拉伯、埃及、土耳其和阿拉伯联合酋长国需要当地规则，资料不足时只能提供待核对的通用草稿。**媒体类商品需先提供该类目的标题规则，才能生成文案。**

涉及第三方品牌时，联网检索可辅助识别商标和兼容性风险。卖家仍需核对使用依据、实物和包装。商品上架由卖家完成。

## 更新日志

- **2026 年 12 月 15 日**　新增完整 Listing 示例、双语复制示例和旧版目录改名指引。
- **2026 年 12 月 11 日**　启用新调用名 `$sanshiliu-amazon-listing-skill`，支持多语言分块复制、按范围优化及独立审核备注。[查看完整更新日志](<Update Log.md>)
- **2026 年 10 月**　新增产品描述，完善搜索词覆盖检查和校验参数。[查看大版本更新说明](RELEASE_NOTES.md)

## 更新已有安装

通过 Git 安装的用户，在实际技能目录中处理好自己的改动后执行：

```bash
git pull --ff-only
```

通过 ZIP 安装的用户，先备份自定义规则，再把新版技能文件更新到原目录，保留自己的商品资料和输出。使用旧目录名的用户还需按[快速安装](#快速安装)中的说明改名。完整升级步骤见[更新说明](RELEASE_NOTES.md#如何更新已有安装)。

## 开发与维护

```bash
python -B -m unittest discover -s tests -v
```

[SKILL.md](SKILL.md) 为入口；`references/` 为专项规则；`scripts/` 为校验工具；`tests/` 为回归测试；`assets/` 为项目展示资源。

### 发布时保护工作资料

源码使用 `.gitignore` 明确列出的文件清单；商品资料、生成文案、单次风格和修改记录、历史工作副本及凭据不属于发布内容。新增可复用源码文件时需同步核对清单。发布应从审核过的源码树生成，不要把整个工作目录直接压缩上传。

工作目录中的单次要求只用于对应任务，只有用户明确要求推广时才成为通用规则。公开提交应使用 GitHub `noreply` 邮箱，并在推送前核对作者和提交者身份。忽略文件不会自动清理已跟踪文件或历史提交。

## 开源许可证

本项目原创的技能规则、代码、文档与展示资源采用 [GNU AGPL v3.0](LICENSE)（`AGPL-3.0-only`，仅第 3 版）发布。

允许商业使用、修改和再分发，须遵守许可证中的相应义务。分发受许可覆盖的作品，以及通过网络向用户提供修改版本的交互服务时，应按许可证要求提供对应源代码。完整条件以 [LICENSE](LICENSE) 为准；引用的第三方资料遵循其原有条款。

Copyright (C) 2026 三十六 / Sanshiliu.

由 **三十六 / Sanshiliu** 创建与维护 · [sanshiliu.com](https://sanshiliu.com)

项目名称和来源只用于识别技能，不会自动加入生成的商品文案。
