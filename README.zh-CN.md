# Codex 桌宠画廊

<p align="center">
  <a href="./README.en.md">English</a> ·
  <a href="./README.zh-CN.md"><strong>简体中文</strong></a>
</p>

这是一个面向 Codex 桌面宠物生态整理的原创桌宠画廊，包含可预览、可提交、可公开分享的桌宠资源。

本仓库收录了已经整理好的桌宠作品、动作预览图和提交版本。每个桌宠都作为独立作品存放，包含自己的元数据、透明背景动作图集和展示用预览图。

## 作品展示

| 作品 | 设定 | 预览 |
| --- | --- | --- |
| [小天](./xiao-tian) | 深色连帽衫风格的编程伙伴，拥有紧凑的 Q 版轮廓和富有表现力的桌面友好动作。 | ![小天](./xiao-tian/assets/contact-sheet.png) |
| [小天校服](./xiao-tian-academy) | 校服开衫风格桌宠，整体气质柔和可爱，带有干净精致的玩偶感。 | ![小天校服](./xiao-tian-academy/assets/contact-sheet.png) |
| [Liora](./liora) | 浅色仙气裙装桌宠，长黑发、轻幻想气质，动作以优雅安静为主。 | ![Liora](./liora/assets/contact-sheet.png) |

## 仓库结构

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

## 资源格式

所有桌宠均遵循 Codex 桌宠图集格式：

- 桌宠目录根部包含 `pet.json`
- 动作图集文件为 `spritesheet.webp`
- 图集尺寸为 `1536 x 1872`
- 图集排列为 `8` 列 x `9` 行
- 使用透明背景，适配桌面悬浮显示

## 提交包

可直接提交的 zip 文件保存在本地目录：

```text
../pet-submit-packages-premium
```

每个提交包只包含提交系统需要的两个文件：

- `pet.json`
- `spritesheet.webp`

## 说明

这些桌宠主要面向小尺寸桌面悬浮场景设计，因此在轮廓、动作循环和预览构图上都优先考虑紧凑尺寸下的辨识度与观感。
