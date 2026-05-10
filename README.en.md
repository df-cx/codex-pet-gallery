# Codex Desktop Pet Gallery

<p align="center">
  <a href="./README.en.md"><strong>English</strong></a> ·
  <a href="./README.zh-CN.md">简体中文</a>
</p>

A curated gallery of Codex-compatible desktop pets, packaged for preview, submission, and public sharing.

This repository contains polished pet assets, preview sheets, and submission-ready packages for the Codex desktop pet ecosystem. Each pet is organized as a standalone work with its own metadata, transparent spritesheet, and visual preview.

## Gallery

| Pet | Concept | Preview |
| --- | --- | --- |
| [Xiao Tian](./xiao-tian) | A dark-hoodie coding companion with a compact chibi silhouette and expressive desktop-friendly actions. | ![Xiao Tian](./xiao-tian/assets/contact-sheet.png) |
| [Xiao Tian Academy](./xiao-tian-academy) | A soft school-uniform companion with cardigan styling, gentle expressions, and a clean toy-like finish. | ![Xiao Tian Academy](./xiao-tian-academy/assets/contact-sheet.png) |
| [Liora](./liora) | A graceful fairy-dress companion with a light fantasy mood, long dark hair, and elegant idle poses. | ![Liora](./liora/assets/contact-sheet.png) |

## Repository Structure

```text
.
|-- xiao-tian/
|   |-- pet.json
|   |-- spritesheet.webp
|   `-- assets/contact-sheet.png
|-- xiao-tian-academy/
|   |-- pet.json
|   |-- spritesheet.webp
|   `-- assets/contact-sheet.png
`-- liora/
    |-- pet.json
    |-- spritesheet.webp
    `-- assets/contact-sheet.png
```

## Format

All pets follow the Codex desktop pet atlas format:

- `pet.json` metadata at the pet folder root
- `spritesheet.webp` transparent animation atlas
- `1536 x 1872` atlas size
- `8` columns by `9` rows
- transparent background for desktop overlay use

## Submission Packages

Submission-ready zip files are available locally in:

```text
../pet-submit-packages-premium
```

Each zip package contains only the files required by the pet submission system:

- `pet.json`
- `spritesheet.webp`

## Notes

These pets are designed for small floating desktop use, so the silhouettes, motion loops, and preview framing are optimized for readability at compact sizes.
