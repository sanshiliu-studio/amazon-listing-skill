<p align="center">
  <img src="assets/readme-banner.svg" alt="Five Amazon listing fields with separate review notes" width="1200" />
</p>

<h1 align="center">Sanshiliu Amazon Listing Copy Generator</h1>

<p align="center">
  <strong>Draft or refine Amazon listings in Codex from your product details. Copy each language separately.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Codex-Skill-0f766e?style=flat-square" alt="Codex Skill" />
  <img src="https://img.shields.io/badge/Output-5_fields-2563eb?style=flat-square" alt="5 copy fields" />
  <img src="https://img.shields.io/badge/Copy-TXT-16a34a?style=flat-square" alt="Copy as plain text" />
  <img src="https://img.shields.io/badge/Output-Multilingual-7c3aed?style=flat-square" alt="Multilingual output" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL--3.0-0284c7?style=flat-square" alt="License AGPL-3.0-only" /></a>
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#example-output">Example output</a> ·
  <a href="使用说明.md">Usage guide (Chinese)</a> ·
  <a href="#changelog">Changelog</a> ·
  <a href="README.md">中文</a> ·
  <a href="https://sanshiliu.com">Sanshiliu</a>
</p>

<p align="center">Invoke with <code>$sanshiliu-amazon-listing-skill</code></p>

## What you can do

| Task | Result |
| --- | --- |
| Write a listing | Get a title, item highlights, bullet points, a product description and backend search terms, together or individually. |
| Organize search terms | Get one keyword line and a summary of coverage, including reasons for omissions. |
| Localize copy | Copy each language, marketplace or version separately. |
| Edit existing copy | Refine selected fields while preserving specifications, conditions, accessories and keywords. |
| Check a draft | Find formatting issues, length overruns, possible trademark risks and claims that need evidence. |
| Export text | Copy the listing without review notes or request separate UTF-8 text files. |

## Install

[Download the ZIP](https://github.com/sanshiliu-studio/amazon-listing-skill/archive/refs/heads/main.zip) and extract it. Rename the folder that directly contains `SKILL.md` to `sanshiliu-amazon-listing-skill`. Put that folder in one of the following locations.

- **All projects** — `%USERPROFILE%\.agents\skills\` on Windows or `~/.agents/skills/` on macOS and Linux.
- **One project** — `.agents/skills/` under the project root.

For a user-wide Git installation, choose the command for your system.

<details>
<summary><strong>Windows PowerShell</strong></summary>

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.agents\skills" | Out-Null
git clone https://github.com/sanshiliu-studio/amazon-listing-skill.git "$env:USERPROFILE\.agents\skills\sanshiliu-amazon-listing-skill"
```

</details>

<details>
<summary><strong>macOS / Linux</strong></summary>

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/sanshiliu-studio/amazon-listing-skill.git ~/.agents/skills/sanshiliu-amazon-listing-skill
```

</details>

Already installed? [Update in place](#update-an-existing-installation), then rename the old `amazon-listing-skill` directory to `sanshiliu-amazon-listing-skill`. The GitHub repository is still named `amazon-listing-skill`.

If Codex does not find the skill, check that `SKILL.md` sits directly inside the renamed folder and restart Codex. [OpenAI skill locations](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## Quick start

Try this fictional product in Codex, then replace the details with your own.

```text
Use $sanshiliu-amazon-listing-skill to write a complete English listing for Amazon US.

Product: unbranded red polypropylene storage box, open top, no lid
External dimensions: 20 cm long, 15 cm wide, 10 cm high
Contents: one box only, no stationery
Use: holding pens, sticky notes and other stationery on a home office desk
Keywords: storage box, storage bin, desk organizer, desktop organizer,
office organizer, stationery holder, red plastic container, open top box

Include dimensions and package contents. Check keyword coverage.
Ask about missing critical details before drafting.
```

## Example output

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

**Sample review notes** — Title length is 50 characters. Search Terms uses 94 UTF-8 bytes including spaces. All words from the eight supplied phrases are present, with shared words listed once. Verify the measurements, package contents and category limits before publishing.

## Copy each language separately

Ask for just the product description in English and a Chinese translation for review. Each version has its own copy block. You can also request separate UTF-8 `.txt` files by language, marketplace and version.

**US listing · English**

```text
Keep pens, sticky notes and other stationery together on your desk. The open top lets you pick out what you need while you work.

The red polypropylene box measures 20 × 15 × 10 cm (7.9 × 5.9 × 3.9 in). The package includes one box. A lid and stationery are not included.
```

**Chinese translation for review**

```text
把笔、便签和其他文具集中放在桌面上。敞口设计方便你在工作时直接取用。

这款红色聚丙烯收纳盒的尺寸为 20 × 15 × 10 厘米（约 7.9 × 5.9 × 3.9 英寸）。包装内含一个收纳盒，不含盖子和文具。
```

## Keyword behavior

Deduplicate words **inside Search Terms**. Do not exclude a relevant term simply because it appears in a title, bullet, highlight, or description.

For example, `desk organizer`, `desktop organizer`, and `office organizer` can contribute `desk desktop office organizer`. Coverage review checks the final backend field itself; placement in another field does not count as backend coverage. Neither coverage nor a passing validation result guarantees indexing or ranking.

## Edit an existing listing

The skill preserves the details you supplied. It flags conflicting facts, length issues or missing evidence for your decision. If evidence supports a trademark infringement risk, it may revise or remove the affected wording and will explain the change and cite the source.

```text
Use $sanshiliu-amazon-listing-skill to revise only the English bullet points.
Keep all specifications, conditions and package contents.
List proposed cuts separately for my approval.
Original bullets: [paste here]
```

## More prompts

```text
Use $sanshiliu-amazon-listing-skill to write only the product description.
Marketplace and language: [specify]
Verified features, intended use, specifications and buyer concerns: [paste here]
```

```text
Use $sanshiliu-amazon-listing-skill to write only Search Terms.
Marketplace, language and product details: [specify]
Candidate keywords in priority order: [paste here]
Explain any omissions in separate review notes.
```

## Validate a draft

Ask Codex to validate your draft, or run these commands from the skill directory. The validator uses the Python standard library.

```bash
python scripts/validate_listing.py listing.json --require-description
python scripts/validate_listing.py description.json --description-only
python scripts/validate_listing.py --help
```

The default budgets are 75 characters for titles, 125 for highlights and 2,000 for descriptions. Validation expects at least three bullets of 10–255 characters each. Search Terms has a draft budget of 249 UTF-8 bytes including spaces. Five bullets remain a writing preference. Confirm current marketplace and product-type limits rather than treating these defaults as universal policy.

Existing JSON may omit `product_description`. Use `--require-description` for new full listings. See [SKILL.md](SKILL.md) for the schema, options, and manual-review boundaries.

## Scope and review

For Saudi Arabia, Egypt, Türkiye and the UAE, provide local rules or treat the output as a general draft pending local review. **Media products require category-specific title rules before drafting.** Check product facts, packaging, trademark use, compatibility and regulated claims. The seller handles publication on Amazon.

## Changelog

- **December 15, 2026** — Full listing example, bilingual copy blocks and folder migration instructions.
- **December 11, 2026** — New invocation name, separately copyable language versions and editing safeguards. [Full changelog in Chinese](<Update Log.md>)
- **October 2026** — Product descriptions, keyword coverage and configurable validation. [Release notes in Chinese](RELEASE_NOTES.md)

## Update an existing installation

In an installation created with Git, with local changes reviewed and handled first:

```bash
git pull --ff-only
```

For ZIP installations, back up local edits and follow the [migration guidance in Chinese](RELEASE_NOTES.md#如何更新已有安装).

## Development

```bash
python -B -m unittest discover -s tests -v
```

### Protecting work data in releases

Publish only the source files explicitly allowed by `.gitignore`. Product inputs/outputs, task-specific style and correction records, historical working copies, and credentials are excluded. Review the allowlist when adding reusable source files; build releases from a reviewed source tree rather than zipping the whole working directory.

Task-specific records become general rules only on explicit user instruction. Check author and committer metadata before publishing, and use a GitHub `noreply` email. Ignore rules do not remove tracked files or clean earlier commits.

## License

Original skill instructions, code, documentation, and presentation assets in this project are licensed under [GNU AGPL v3.0](LICENSE) (`AGPL-3.0-only`, version 3 only).

Commercial use, modification, and redistribution are permitted subject to the license. Distributing covered works and offering network interaction with a modified version carry corresponding source obligations as specified in the [LICENSE](LICENSE). Referenced third-party materials remain subject to their own terms.

Copyright (C) 2026 三十六 / Sanshiliu.

Created and maintained by **三十六 / Sanshiliu** · [sanshiliu.com](https://sanshiliu.com)

Project identity belongs to the skill documentation and is not added to generated product copy unless explicitly requested.
