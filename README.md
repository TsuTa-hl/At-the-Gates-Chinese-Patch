# At the Gates 简体中文补丁

适用于《Jon Shafer’s At the Gates》Windows Steam 版 1.4.1。

## 默认安装

1. [下载补丁包](https://github.com/TsuTa-hl/At-the-Gates-Chinese-Patch/archive/refs/heads/main.zip)并解压。
2. 退出游戏。在 Steam 库中右键点击游戏，选择「管理」→「浏览本地文件」，打开含有 `At The Gates.exe` 的目录。首次安装前请备份游戏原文件。
3. 将 **`patch` 里面的全部内容**复制到游戏目录，合并文件夹并覆盖同名文件。此步已装好中文、原版 BUG 修复和中文 UI 修复。
4. 从 Steam 启动游戏。

## 分开安装

如需自选功能，按下表从左到右依次复制各目录**里面的内容**。已安装其他中文组合时，先覆盖一次本版的 `modules/Chinese`，再加装需要的修复。

| 想使用的版本 | 复制顺序 |
| --- | --- |
| 仅中文补丁 | `modules/Chinese` |
| 英文原版加 BUG 修复 | 在干净的英文版上覆盖 `modules/BugFix/English` |
| 中文加原版 BUG 修复 | `modules/Chinese` → `modules/BugFix/Chinese` |
| 中文加 UI 修复 | `modules/Chinese` → `modules/UIFix/Chinese` |
| 中文加两项修复 | 直接使用 `patch`，或在「中文加原版 BUG 修复」上覆盖 `modules/UIFix/WithBugFix` |

**注意同名文件。** 两项修复都会更新 `AtTheGatesUI.dll`。已有中文 BUG 修复时，请使用 `WithBugFix`，其中已合并两项改动。请勿混用英文和中文的 BUG 修复文件。

## 三个补丁各自改了什么

- **中文补丁**提供简体中文与字体，校正 7 项职业的贵族要求、训练材料、研究费用标题、数字间距和资源不足提示。
- **原版 BUG 修复补丁**处理地图生成、开局地图提示、季节横幅、采集快捷键、AI 存读档引发的异常，并在商队交易后刷新建造条件。若地图反复无法安排派系起点，会改用游戏自带的逐个选址方式。
- **中文 UI 修复补丁**调整外交姓名和派系间距、训练候选、粮食栏、商队和地图提示。册封费用按所选氏族显示，已购升级标出原职业，军需官的升级效果单独列出。

## 回退

将 `backup` 里面的全部内容覆盖到已装好的默认中文版，即可退回旧汉化版。恢复本版全套修复时，再覆盖 `patch`。如需恢复英文，请使用安装前的原文件备份。
