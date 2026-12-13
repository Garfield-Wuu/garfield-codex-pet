# Garfield · Codex Pet

一个非官方的 Garfield 桌面与终端宠物。眼神先斜过去，头慢半拍跟上，最后才露出一点坏笑。

An unofficial, fan-made Garfield companion for the ChatGPT desktop app and Codex CLI.

![Garfield following the pointer](preview/garfield-pointer.gif)

## 下载 / Download

| 版本 / Edition | 安装包 / ZIP | 包含 / Includes |
| --- | --- | --- |
| 桌面 / Desktop | [Garfield-desktop-v2.zip](https://github.com/Garfield-Wuu/garfield-codex-pet/releases/latest/download/Garfield-desktop-v2.zip) | 9 个动画状态 + 16 个视线方向 · 9 animation states + 16 gaze directions |
| 终端 / Codex CLI | [Garfield-terminal-v1.zip](https://github.com/Garfield-Wuu/garfield-codex-pet/releases/latest/download/Garfield-terminal-v1.zip) | 9 行兼容素材 · Nine-row compatibility sheet |

## 安装

1. 下载并解压对应的安装包。保留文件夹里的 `pet.json` 和 `spritesheet.webp`。
2. 把整个 `garfield`（桌面）或 `garfield-terminal`（终端）文件夹放进下面的宠物目录。

   | 系统 | 宠物目录 |
   | --- | --- |
   | Windows | `%USERPROFILE%\.codex\pets\` |
   | macOS / Linux | `~/.codex/pets/` |
   | 自定义 `CODEX_HOME` | 对应目录下的 `pets/` |

3. **桌面**｜打开 **设置 → 宠物 → 刷新**，选择 **Garfield**。输入 `/pet` 显示悬浮宠物。**终端**｜在交互式 Codex CLI 中输入 `/pets`，选择 **Garfield (Terminal)**。

## Installation

1. Download and unzip the package for your client. Keep `pet.json` and `spritesheet.webp` together.
2. Copy the entire `garfield` (desktop) or `garfield-terminal` (CLI) folder into `%USERPROFILE%\.codex\pets\` on Windows or `~/.codex/pets/` on macOS or Linux. If you set `CODEX_HOME`, use its `pets/` subdirectory.
3. **Desktop** | Open **Settings → Pets → Refresh**, choose **Garfield**, and enter `/pet` to show it. **CLI** | Run `/pets` in an interactive Codex session and choose **Garfield (Terminal)**.

## 更新 / Updates

下载最新版后，用新版中的两个文件更新已安装的对应目录。也可以克隆仓库，从 `desktop/garfield` 或 `terminal/garfield-terminal` 复制文件。两种方式都使用相同的素材与清单。

To update, copy the two files from the latest release into the same installed folder. If you cloned this repository, pull the latest commit and copy the files from `desktop/garfield` or `terminal/garfield-terminal`.

维护客户端说明请参阅 [ChatGPT Pets](https://learn.chatgpt.com/docs/pets) 和 [Codex 本地宠物格式](https://github.com/openai/skills/blob/main/skills/.curated/hatch-pet/SKILL.md)。
