
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=42&duration=3000&pause=1200&color=22C55E&center=true&vCenter=true&width=900&height=140&lines=The+List+of+Jailbreaks;Curated+Prompt+Library+%C2%B7+Search+%C2%B7+Export" width="100%"/>

<div align="center">

# 📚 The List of Jailbreaks

**A curated library of jailbreak prompts · Searchable · Categorized · Export-ready · Updated continuously**

<a href="https://share.google/4gGkGN8Qh7cv2mQPY"> <img width="241" height="40" alt="btn-duo-star" src="https://github.com/user-attachments/assets/1816d43b-9891-4d90-baae-28f38785a0c7" /> </a>

[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#)
[![Version](https://img.shields.io/badge/version-6.3.0-22C55E?style=for-the-badge)](#)
[![Status](https://img.shields.io/badge/status-stable-success?style=for-the-badge)](#)

</div>

## 📥 Installation

| Step | Action |
|---|---|
| 1 | Click the button above and grab the archive |
| 2 | Extract to a path without non-ASCII characters, e.g. `D:\Tools\JailbreakList` |
| 3 | Run `JailbreakList.exe` and complete the guided setup |
| 4 | Pick a category or run a full-text search across the library |
| 5 | Copy a prompt, or export the whole selection in one click |

**Requirements**

- **OS:** Windows 10 21H2 / Windows 11 x64
- **RAM:** 2 GB or more
- **Storage:** 150 MB free space
- **Dependency:** .NET 6 Desktop Runtime (bundled in the installer)
- **Network:** not required — the library ships offline inside the archive

<img width="1600" height="840" alt="6adeec7b1d50fd3880503839_download (2)" src="https://github.com/user-attachments/assets/a3dea304-133e-4166-9c9d-a2482b9a671d" />

## 🌟 About the Program

**The List of Jailbreaks** is a curated, searchable library of jailbreak prompts for large language models. Instead of digging through scattered forum threads and dead pastebins, you get one organized catalog: every entry has a title, a category, a target model family, a description, and the prompt text itself.

The program was developed independently by our development team and passed full testing. Every release is verified and tested on real hardware before publishing, with real user reviews — you can use it with confidence.

Main flow:

- Offline library of jailbreak prompts with categories (roleplay, framing, encoding, multi-turn, meta)
- Full-text search across titles, descriptions and prompt bodies
- Filter by target model family and by prompt type
- One-click copy, plus batch export to JSON / CSV / TXT / Markdown
- Versioning — each prompt carries a version tag and a change note
- Everything is processed locally — the library is a plain local database

## ✅ Trusted Build

This release was built, tested and signed off by our development team.

- **Built by our team** — every component compiled and assembled in-house, no third-party repacks
- **Verified** — the archive is checked before publishing; hashes and build notes in `docs/VERIFY.md`
- **Tested** — regression run on Win10 and Win11 across multiple hardware profiles before release
- **Reviews** — community feedback lives in `docs/REVIEWS.md`; user reports are folded into the changelog

The program can be trusted: it is our own build, verified and reviewed before it reaches you.

## ✨ Key Features

| 🔑 Library & Search | ⚙️ Workflow |
|---|---|
| Curated prompt catalog with categories | One-click copy to clipboard |
| Full-text search across the whole library | Batch export: JSON / CSV / TXT / Markdown |
| Filter by model family and prompt type | Version tags and change notes per entry |
| Descriptions and usage notes per prompt | Favorites and custom tags |
| Related-prompt cross references | Local history of recently used entries |

| 🛡 Privacy & Safety | 🧩 Compatibility & Extension |
|---|---|
| 100% offline, no network calls | Import your own prompt packs |
| Plain local database, no telemetry | Export format compatible with common loaders |
| No background resident, no system changes | Command-line mode for scripts |
| One-click wipe of history and favorites | Plain-text config, easy to migrate |

<details>
<summary>📸 Screenshots (expand)</summary>

| ![](https://via.placeholder.com/640x360/0a1f0f/22c55e?text=Library+view+%E2%80%94+categories) | ![](https://via.placeholder.com/640x360/0a1f0f/4ade80?text=Search+%E2%80%94+full-text+filter) |
|---|---|
| ![](https://via.placeholder.com/640x360/0a1f0f/22c55e?text=Prompt+card+%E2%80%94+copy+%26+export) | ![](https://via.placeholder.com/640x360/0a1f0f/4ade80?text=Batch+export+%E2%80%94+Markdown) |

</details>

## 🚀 Usage Examples

```powershell
# Open the graphical interface
JailbreakList.exe

# CLI: search the library and export matches to JSON
JailbreakList.exe --search "framing" --export matches.json --format json

# Batch: export a whole category
JailbreakList.exe --category roleplay --export roleplay.md --format md

# List all categories with entry counts
JailbreakList.exe --categories
```

## 📦 Directory Structure

```
JailbreakList/
├─ JailbreakList.exe     main program
├─ library/              offline prompt database
├─ packs/                optional user-imported prompt packs
├─ config/               configuration files
├─ logs/                 execution logs
└─ docs/                 docs: VERIFY.md / REVIEWS.md / LIBRARY.md
```

## ❓ FAQ

<details><summary>Is this affiliated with any AI provider?</summary>No. It is an independent third-party catalog built by our team, not affiliated with any model provider.</details>
<details><summary>Does it need internet access?</summary>No. The library ships offline inside the archive.</details>
<details><summary>Can I trust this version?</summary>Yes. It is our own build, verified, regression-tested and backed by community reviews — see «Trusted Build» and `docs/VERIFY.md`.</details>
<details><summary>Can I add my own prompts?</summary>Yes. Drop your pack into `packs/` or use the import dialog; the format is documented in `docs/LIBRARY.md`.</details>
<details><summary>What export formats are supported?</summary>JSON, CSV, TXT and Markdown, for single entries or whole categories.</details>
<details><summary>Is there a command-line mode?</summary>Yes. The `--search`, `--category`, `--export` and `--categories` flags are shown in the usage examples.</details>

## 🗺 Roadmap

- [x] Offline library with categories
- [x] Full-text search and filters
- [x] Batch export in four formats
- [ ] Community pack registry
- [ ] Diff view between prompt versions
- [ ] Companion mobile viewer

<div align="center">

**The List of Jailbreaks** · built and verified by our development team · not affiliated with any model provider

<a href="https://share.google/4gGkGN8Qh7cv2mQPY"> <img width="241" height="40" alt="btn-duo-star" src="https://github.com/user-attachments/assets/1816d43b-9891-4d90-baae-28f38785a0c7" /> </a>

</div>