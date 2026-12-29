# Repo Standard

How my repos look and read, so that anyone who knows one can find their way around the rest. The UX/UI and consistency reviewer checks pull requests against this page.

[← Back to my profile](README.md)

**The test:** a first-time visitor can tell within 10 seconds what the repo is, what state it is in and where to start.

If a repo's own `CLAUDE.md` or template has a stricter or more specific rule, that rule wins there.

## 1. README layout

Every repo's main `README.md` uses these parts, in this order. Leave out a part that has nothing to say. Never leave it in empty.

| # | Part | Rule |
|---|---|---|
| 1 | **Header** | Centered: one emoji and the title, one bold sentence, then the badges |
| 2 | **Start here** | A quote block with one link to the best first page, and one or two lines on what is there |
| 3 | `## 🎯 What it does` | Bullets that open with a bold phrase. A short intro or table can go with them |
| 4 | **Sections for this repo** | Its main content, such as `🔎 Cases` or `🧪 Test results`. Use `📸` for screenshots and `🏗️` for architecture or how it works. The words can fit the repo |
| 5 | `## 🚀 Quick start` | Commands in code blocks, and where to run them |
| 6 | `## 🔒 Security notes` | What is safe, what is sanitized, and the known limits |
| 7 | `## 🧰 Tech stack` | A `Tool` and `Purpose` table |
| 8 | `## 📁 Repository map` | A `Path` and `What's inside` table that matches the real folders |
| 9 | `## 🔗 Related work` | A `Repo` and `Focus` table, worded as in [section 7](#7-related-work) |
| 10 | **Footer** | Centered: name, certifications and a profile link, the same in every repo |

`## 🧭 Roadmap` is optional and goes right before `🔒 Security notes` or `📁 Repository map`. A `---` line follows the header and comes before the footer.

The profile README is the exception. It keeps the header, Start here, Tech stack and footer, with its own sections between them.

### Copy this

```markdown
<div align="center">

# 🛡️ Repo Name

**One sentence: what this is and why it matters.**

![Status: active](https://img.shields.io/badge/Status-Active-2EA043?style=for-the-badge)
![Language: Python](https://img.shields.io/badge/Language-Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Focus: detection](https://img.shields.io/badge/Focus-Detection-0A7E8C?style=for-the-badge)

</div>

---

> ### 📖 Start here: [**Page name →**](path/to/page.md)
> What the reader finds there.

## 🎯 What it does

## 🔎 Main content of this repo

## 🚀 Quick start

## 🔒 Security notes

## 🧰 Tech stack

| Tool | Purpose |
|---|---|

## 📁 Repository map

| Path | What's inside |
|---|---|

## 🔗 Related work

| Repo | Focus |
|---|---|

---

<div align="center">

**Caleb Santora** · Security+ · CySA+ · SecurityX · Associate of ISC2

[GitHub Profile](https://github.com/caleb57912)

</div>
```

## 2. Badges and status

- Three or four badges, from shields.io, in the `for-the-badge` style: **Status** first, then the main tech, then **Focus**.
- Status color: green `2EA043` for working or done, amber `F2A900` for in progress or planning.
- Alt text gives the label and the value, such as `Status: active`.
- Status emoji in tables: `✅` done or live, `🚧` in progress, `🎯` next up, `🔜` planned, `📐` designed or being planned but not built, `🔒` private. The words after it can be more exact, such as `✅ 14 cases`.
- A status says what is really built today. The badge, the tables and the profile README agree.

## 3. Other pages

- One `#` title, then one or two sentences that say what the page is for.
- A link back up near the top, such as `[← Back to SOC Homelab](../README.md)`, when other pages of that kind have one.
- Pages of the same kind use the same sections in the same order. Start from the repo's template if it has one.
- Headings go down one level at a time. Emoji belong in main README headings and status words, not everywhere.
- A new page gets a row in the index or table that lists its neighbors.

## 4. Names, links and tables

- Folders and files use `lowercase-with-dashes`. Number them only when the order matters, such as `01-first-step.md`. Existing names stay as they are.
- Link with relative Markdown links inside a repo, never `[[wikilinks]]`. Every link opens something.
- Link text says where it goes. Never "click here" or a bare address.
- Tables have two to five columns. A cell holds a phrase, not a paragraph.
- Code blocks name their language, such as `bash` or `powershell`.

## 5. Images

- Every image has alt text that says what it shows, and a caption when the point isn't obvious.
- Text in a screenshot is readable at normal size. Crop to what matters.
- Images live in `images/` or `screenshots/`, named for what they show.
- Private details are covered before the image is added.

## 6. Voice and privacy

- Write as "I" when telling what I did, and speak to "you" in instructions. Use plain words and short sentences.
- Main READMEs explain a term or acronym the first time it appears, unless it is a product name or common in security, such as EDR or DNS. Deeper pages can assume more.
- Use past tense for what was done and present tense for what works now.
- Say only what the repo proves. Planned work is labeled as planned.
- No em dashes. Use a period, comma or colon.
- Replace private values with `<REDACTED>` in evidence, or a placeholder such as `<IP>` in steps. Nothing names a client, employer or internal address, or a person other than me. Impersonated brands and product names are fine.

## 7. Related work

Describe each repo with the same words everywhere. To reword one, change it here first. Leave out the repo you are in. A repo that isn't public is named without a link and marked "not public yet" or "private".

| Repo | Focus |
|---|---|
| [SOC-Homelab](https://github.com/caleb57912/SOC-Homelab) | Detect and respond: a SOC segment defending a real home network |
| [Threat-Triages](https://github.com/caleb57912/Threat-Triages) | Real EDR, email and sign-in alert triages, sanitized, with runbooks |
| [AWS-Migration-Design](https://github.com/caleb57912/AWS-Migration-Design) | Cloud security architecture: a HIPAA-aligned migration in Terraform |
| [AI-Tools](https://github.com/caleb57912/AI-Tools) | Free, offline Windows tools for password hygiene and medical scans |
| [Coding-Projects](https://github.com/caleb57912/Coding-Projects) | Python security tooling, built from real tasks |

## 8. What the reviewer leaves alone

- Taste. If this page has no rule for it and a reader wouldn't be confused, it isn't a finding.
- Text that a pull request doesn't touch, unless the change makes it wrong or leaves two places disagreeing.
- Whether the technical content is right, beyond pages that contradict each other.
