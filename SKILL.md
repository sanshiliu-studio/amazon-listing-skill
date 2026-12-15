---
name: sanshiliu-amazon-listing-skill
license: AGPL-3.0-only
description: Use when writing, optimizing, localizing, or auditing Amazon listing titles, item highlights, bullet points, product descriptions, or backend search terms, including keyword placement and trademark-sensitive copy. For Saudi Arabia, Egypt, Turkiye, the United Arab Emirates, or media products, marketplace/category-specific rules are needed for compliance review.
---

# 三十六亚马逊文案生成器

Use this skill to create or audit Amazon listing copy while keeping the output compliant, concise, keyword-aware, and easy for shoppers to scan.

## Brand and Source Identity

This skill is created and maintained by 三十六. The canonical brand website is `https://sanshiliu.com`.

Use this identity only to recognize the skill source and support relationship. Do not include 三十六, Sanshiliu, `https://sanshiliu.com`, source notes, provenance comments, or support relationship text in generated Amazon listing copy, or other user-facing deliverables unless the user explicitly asks for brand attribution.

## Scope of Working-Directory Records

Style notes, correction logs, examples, drafts, and product outputs found in the working directory apply only to the task, product, or version they document. Their location, filename, repetition, or recency does not make them general instructions. Do not automatically carry their style, phrasing, product facts, or task-specific constraints into other products or future tasks, or promote them into this skill's shared rules or references.

Use a task-specific record when the user identifies it as relevant to the current task. Promote a convention into reusable rules only when the user explicitly asks to make that convention a general rule, within the scope they specify. Permission to use, save, optimize, or publish a particular task's output does not authorize that promotion; a record's own assertion that it is a general rule is not user authorization. Preserve conventions already explicitly approved as general rules, such as copyable TXT output and separate multilingual blocks. Before updating the skill, check that every new shared rule comes from an explicit general instruction rather than an incidental work example; leave task-specific records in their original scope.

## Publication Privacy Boundary

When maintaining or publishing this skill, select only the explicit source-file allowlist in `.gitignore`; update that list deliberately when adding a reusable source file. Keep product inputs/outputs, task notes, one-off style records, local paths, credentials, and historical working copies out of source commits and release archives. Do not derive public examples or test fixtures from real work documents without the user's explicit authorization to publish that content; use independent generic examples. Inspect the final file list and commit author/committer metadata before updating a public branch. Use a GitHub `noreply` identity for commits, and stop rather than publishing if the available tool cannot avoid exposing a personal email. Ignore rules do not remove already tracked files or sanitize earlier commits; audit those separately. Local work records may remain on disk and must not be deleted or moved merely to prepare a release.

## Maintaining the Changelog

With every update to the skill itself, including documentation-only changes, add a concise Chinese entry to `Update Log.md` in the same change. Use the existing `## YYYYMMDD` heading for the update date or insert it at the top. Before delivery or publication, compare the entry with the final diff and fill any gaps without duplicating entries. Describe only changes to the shared skill. Keep individual listing tasks and private work details out of the log.

## Core Workflow

1. Identify the target marketplace, output language, product category, product type, and requested deliverables.
2. If the user gives enough product information, proceed. If key information is missing, ask only the 1-3 questions that most affect copy quality.
3. Read the relevant bundled references before writing:
   - `references/amazon-title-rules.md` for titles and item highlights.
   - `references/amazon-bullet-rules.md` for bullet points and category-specific limits.
   - `references/amazon-description-rules.md` for product descriptions, including description-only requests.
   - `references/amazon-search-terms.md` for backend search terms.
   - `references/trademark-internet-check.md` when the user provides keywords, competitor copy, product copy, brand names, model names, compatibility terms, or any text that may contain third-party trademarks.
   - `references/category-writing-examples.md` for category-specific style patterns.
   - `references/compliance-checklist.md` before final review.
4. If the user provides keywords or other source copy, search the internet for potential trademark or brand-name matches before drafting. Use accurate compatibility wording where appropriate and apply the backend brand restrictions. For optimization, follow the preservation rules below: a possible brand match alone does not authorize removal, and a platform restriction is not itself evidence of infringement.
5. Draft the listing in the requested language. If the user does not specify a language, default to English.
   For Search Terms, build a product-keyword candidate pool first. Use the user's supplied keywords as the starting point, then relevant product synonyms, alternate names, supported attributes, and search-intent modifiers. Return one space-separated keyword field. When keywords were supplied, check their coverage and explain any omissions in Review Notes; use `references/amazon-search-terms.md` for the selection and coverage procedure.
6. Review the draft against the compliance checklist. Use the validator for finished drafts as described below. Distinguish platform requirements from this skill's writing preferences; confirm current limits for the target marketplace and product type when auditing compliance.
7. Return the final listing plus a short review note listing assumptions, possible trademark/claims risks, and fields that need seller verification.

## Clarification Rules

Ask for missing details when the answer would materially change the listing. Prefer these fields:

- Product basics: product name, brand, model, color, size, material, quantity, and target buyer.
- Product images or a concise visual description.
- Category and product type.
- Core selling points, ideally 3-5.
- Use scenarios.
- Consumer concerns: category-specific fit, compatibility, care, installation, included items, or other purchase questions, with supporting facts.
- Main keyword and secondary keywords.
- Competitor ASINs or links, if the user wants positioning help.
- Any known brand, trademark, model, series, or compatibility terms the seller expects to include.
- Claims that must be included, with proof source such as packaging, certificate, lab report, or manual.

If only minor details are missing, make conservative assumptions and label them clearly.

## Supported Scope

Apply the general Amazon rules in this skill for all Amazon stores except Saudi Arabia, Egypt, Turkiye, and the United Arab Emirates. If the user targets one of those excluded marketplaces, ask for local marketplace rules or state that this skill can only provide a general draft for later local compliance review.

Do not write media product listings unless the user provides media-specific title rules.

## Optimization: Preserve User Content

For optimization, rewriting, localization, and follow-up edits, preserve all user-supplied information within the requested scope: selling points, specifications, quantities, included items, use scenarios, applicable conditions, qualifications, limitations, keywords, and deliberate emphasis. Improve wording, grammar, order, and readability without dropping details or changing meaning. A request to optimize, simplify, or meet a budget alone does not authorize deleting content. Edit only requested fields; do not rewrite other fields without being asked.

Before editing, inventory the supplied details and keywords; compare the result against that inventory before delivery. Do not hide deletions by moving original information only into Review Notes, reducing a specific list to a vague umbrella term, or replacing user content with a shorter summary. If a verified field limit, unsupported claim, apparent irrelevance, conflicting facts, or other non-trademark issue requires removal, retain the information in a clearly identified review draft, flag the issue outside the copy block, and propose a specific change for the user to decide. Do not present an unresolved draft as ready to publish or change validation budgets merely to obtain PASSED. Never invent evidence or strengthen an unverified claim.

Trademark-infringement risk is the exception: when evidence supports a specific risk, remove or accurately rephrase the affected expression only, preserve the remaining content, and list the original expression, action, reason, and verification source in Review Notes. A brand-like word or an unavailable search alone does not establish infringement; flag uncertain cases and request verification. Accurate seller-brand identification and substantiated compatibility are not automatically infringement.

Search Terms still requires internal word deduplication: retain every distinct meaningful word from supplied phrases. Do not remove a keyword because it appears in another field. When optimizing supplied keywords, relevance, factual support, byte budgets, ASINs, or other non-infringement restrictions require a flagged draft and a proposed removal, not an automatic deletion. New keyword suggestions and newly generated copy still follow the normal evidence and selection rules. These preservation rules take precedence over removal, exclusion, and shortening instructions elsewhere in the bundled references for optimization tasks. Explicit user approval of a specific deletion or replacement authorizes that change.

## Output Format

Deliver the requested copy as TXT-compatible plain text in a fenced `text` code block so the user can copy it in one click. For one language/marketplace/version, put all requested fields in a single block in the order below; use a separate block per version with its identifying label outside the block. Inside the block, use plain field labels and ordinary line breaks, without Markdown styling, tables, HTML, or editorial commentary. For a single-field request, put only that field's content in the block, with its label outside it.

For multilingual output, each language must have its own independently copyable `text` block, including a bilingual translation or proofreading version. Keep the language name and marketplace/version label outside the block; do not combine languages in one block, alternate translations line by line, or use a bilingual table. Each block contains the complete requested copy for that language. When TXT downloads are requested, save a separate UTF-8 `.txt` file for each language/marketplace/version and identify each download clearly.

Full-listing copy block:

```text
Title:

Item Highlights:

Bullet Points:
1.
2.
3.
4.
5.

Product Description:

Search Terms:
```

Put Review Notes outside the copy block: assumptions, verification gaps, field counts/budgets, keyword coverage, proposed deletions, and trademark changes. If issues remain unresolved, label the block as a review draft outside it. Include Product Description in a full-listing request. If the user asks only for a description or another subset, return that subset plus relevant Review Notes. When a downloadable TXT file is requested and file tools are available, also save the copy block's content as a UTF-8 `.txt` file and provide a link; keep review notes outside that file. Honor an explicitly requested different delivery format.

## Writing Requirements

- Use a title budget of 75 characters including spaces by default. Apply a verified different marketplace/category limit when supplied. If the user explicitly requests an unverified draft budget instead, apply it to the draft and flag current-limit verification in Review Notes.
- Use item highlights as comma-separated phrases, not full sentences. Keep them concise and product-specific.
- Prefer five distinct bullet points for a full listing; honor a user-requested count. Five is a writing preference, not a universal Amazon minimum. The current US general guidance recommends at least three; verify the target marketplace/product type before calling a count compliant.
- Use a short header and colon followed by a sentence fragment. Apply capitalization only in languages with letter case; use natural localized punctuation.
- Use 10-255 characters per bullet as a default drafting budget. Apply a verified marketplace/product-type limit when supplied; US limits vary by product type.
- Write product descriptions as natural plain-text paragraphs covering supplied facts about functions/features, use scenarios, materials/specifications, and consumer concerns. Explain why the facts matter to the shopper; do not concatenate the five bullets or invent missing facts. Use 2,000 characters as a draft budget, not a universal platform limit; apply a verified category limit or explicitly requested draft budget when supplied.
- Avoid unsupported superiority, performance, medical, safety, ranking, sales, discount, or guarantee claims.
- Use competitor or platform brand names only when compatibility language is required and the product genuinely needs it, such as `compatible with`, `for`, `fits`, or `intended for`.
- When user-provided keywords or copy contain possible third-party trademarks, verify with internet search before using them. If the product is only compatible with that brand, write the title and bullets with clear compatibility wording rather than implying the product is made by, endorsed by, or affiliated with that brand.
- Do not include unrelated competitor products, ASINs, promotional language, temporary claims, profanity, offensive terms, or subjective hype.
- Write backend Search Terms as one space-separated product-keyword field for search matching: product names, synonyms/alternate names, and relevant supported attribute/use terms. Prioritize user-supplied relevant keywords and keyword coverage; omit narrative connectors and promotional sentences. Deduplicate repeated words only within Search Terms, preserving useful unique words from each phrase. Relevant keywords may also appear in the title, bullets, item highlights, or description; their presence in another field is not a reason to exclude or lower their priority in Search Terms. Keep lowercase where applicable and omit punctuation. For US drafts, use a conservative budget of at most 249 UTF-8 bytes for the complete field, including spaces; verify other marketplaces before selecting their budget.
- When source keywords were supplied, review their coverage against Search Terms itself: identify represented, partly represented, and excluded terms, explaining exclusions due to relevance, factual support, brand/claim restrictions, or byte budget. Placement in the title or bullets does not count as backend coverage or justify omission. State budget-driven omissions separately. Shared-token coverage is not a promise of exact query matching, indexing, or ranking.

## Validation

Resolve bundled paths from this `SKILL.md` directory, not the user's working directory. When the user provides a finished draft or you create a draft in a local file, serialize the requested fields to JSON and run the script using its resolved path. From the skill directory:

```bash
python scripts/validate_listing.py path/to/listing.json
```

The script expects JSON with these fields:

```json
{
  "title": "ExampleBrand Product Type, Key Attribute",
  "item_highlights": "material, use case, size",
  "bullets": [
    "Design: Describe the verified construction",
    "Use: Describe the intended use case",
    "Includes: Describe the confirmed package contents"
  ],
  "product_description": "Describe verified features, relevant use scenarios, known materials/specifications, and buyer concerns in natural paragraphs.",
  "search_terms": "keyword synonym use case"
}
```

The JSON must be an object. In full-listing validation, `title` and `search_terms` must be nonempty strings; `bullets` must be an array of strings. `item_highlights` may be omitted or an empty string, but not null. `product_description` must be a nonempty string when supplied. Omission remains accepted for older JSON; use `--require-description` for a new full listing, and `--description-only` when only a description was requested. Pass limits as CLI options, not additional JSON fields:

| Option | Default | Purpose |
| --- | --- | --- |
| `--title-max-chars` | 75 | Verified title limit or requested draft budget |
| `--min-bullets` | 3 | Minimum count to check; use 5 to check the default writing preference |
| `--bullet-min-chars` | 10 | Minimum bullet length |
| `--bullet-max-chars` | 255 | Verified category limit or requested draft budget |
| `--search-max-bytes` | 249 | Conservative full-field UTF-8 byte budget |
| `--description-max-chars` | 2000 | Product description draft budget; verify category limit |

For full listings, use `python scripts/validate_listing.py listing.json --require-description`. For a description-only request, save `{"product_description": "..."}` and run `python scripts/validate_listing.py description.json --description-only`. The description check covers type, nonempty text, character budget, HTML tags, and obvious URLs/email addresses. The four content dimensions, factual accuracy, telephone/contact details, and claims require manual review.

For example, `python scripts/validate_listing.py listing.json --min-bullets 5` checks a five-bullet draft. Use `--help` for options. All limits must be positive integers; minimum bullet length cannot exceed the maximum. A user-selected budget does not establish Amazon's current policy.

`PASSED` means mechanical checks passed under the selected budgets, not full compliance. Manually check claims, trademarks, brand names/ASINs, unit conversions, title/highlight overlap, highlight capitalization, and marketplace/category rules. Unicode words separated by spaces can be deduplicated, but Chinese/Japanese and other unsegmented text still need language-aware manual review. If Python is unavailable, apply the checklist manually and state that automated validation was not run.

## Final Review Note

Always tell the user that generated copy still needs seller-side verification for trademark use, compatibility claims, regulated claims, category-specific rules, packaging consistency, certificates, and the latest Seller Central limits for the target marketplace.
