---
layout: post
title: 用 code --diff 优雅地对比两份文件
date: 2026-12-02 20:30:00 +0800
categories: [misc]
tags: [vscode, diff, tooling]
toc: true
---

在日常写作、代码审查、文档校对的过程中，"两个版本到底改了什么"是一个高频且朴素的需求。过去我们习惯用 `git diff`，但它默认要求文件纳入版本控制；用 `diff` 命令行，又常常需要忍受裸文本对齐带来的视觉噪声。而在安装了 VS Code 的机器上，有一个几乎零成本的图形化方案常常被忽略：**`code --diff`**。

本文记录这个命令的使用方式、适用场景，以及它为什么能成为"编辑轨迹可视化"的最短路径。

## 为什么是 `code --diff`？

先说结论：**它是目前成本最低、开箱即用、中文友好的文件级 diff 可视化方案**。

它同时具备以下几个特性：

- **不需要 Git**：两个文件完全不受版本管理，任意目录下都能比。
- **图形化**：不需要在终端里对着 ANSI 彩色转义字符硬看。
- **字符级高亮**：中文字符不会被拆成字节乱码，改动精确定位到字。
- **零配置**：只要 VS Code 在 `PATH` 里，命令就能跑。
- **跨平台**：Windows / macOS / Linux 行为一致。

相比 `git diff --no-index` 的输出、`diff` 命令的裸文本结果，或者手动写 Python 脚本调 `rapidfuzz` 再渲染，`code --diff` 几乎是"一条命令解决所有问题"的存在。

## 基础用法

假设你有两个文本文件：

```text
old.txt     # 旧版本
new.txt     # 新版本
```

只需要一条命令：

```bash
code --diff old.txt new.txt
```

VS Code 会立刻弹出一个并排的 diff 视图：

- **左侧**：`old.txt`（旧版）
- **右侧**：`new.txt`（新版）
- **红绿高亮**：删改的字符以红底显示，新增的字符以绿底显示
- **行号对齐**：两侧行号联动滚动

如果文件在某一行只改了一个字，高亮会精确到那个字符，而不是整行变色——这正是我们想要的"编辑轨迹"。

> 提示：如果你更习惯单栏内联视图（删除的内容带删除线、新增的内容带绿底），可以在 diff 视图中按 `Ctrl+Shift+P` 执行 `Toggle Inline View`。

## 推荐配置：让效果更接近 GitHub

打开 VS Code 的 `settings.json`（命令面板执行 `Preferences: Open Settings (JSON)`），加入以下配置：

```json
{
  "diffEditor.renderSideBySide": true,
  "diffEditor.ignoreTrimWhitespace": false,
  "diffEditor.wordWrap": "on"
}
```

三条配置的作用分别是：

- `renderSideBySide: true`：默认并排视图，左右对照更直观。
- `ignoreTrimWhitespace: false`：空格和缩进的差异也显示出来，避免"看起来一样但实际不同"的困惑。
- `wordWrap: "on"`：长行折行，处理中文长段落时不会被截断。

如果需要更强对比度（例如在深色主题下），可以再叠加：

```json
{
  "workbench.colorCustomizations": {
    "diffEditor.removedTextBackground": "#3a0f0f",
    "diffEditor.insertedTextBackground": "#0f3a0f"
  }
}
```

## 进阶：与 `git difftool` 联动

如果你偶尔也需要对比**受 Git 管理**的文件，可以让 git 的 `difftool` 指向 VS Code，这样一条命令就能复用同一套图形化视图：

```bash
# 一次性配置
git config --global diff.tool vscode
git config --global difftool.vscode.cmd 'code --wait --diff $LOCAL $REMOTE'
git config --global difftool.prompt false
```

之后：

```bash
# 对比工作区与暂存区（未提交的改动）
git difftool path/to/file

# 对比两个提交之间的某个文件
git difftool HEAD~1 HEAD -- path/to/file

# 对比两个任意文件（不受 Git 管理，走 difftool 入口）
git difftool --no-index -- old.txt new.txt
```

最后一条命令的语义上等价于 `code --diff old.txt new.txt`，只是走了 git 的入口。如果你已经在用 git 工作流，这种统一性会更舒服。

## 底层原理：为什么它这么准？

很多读者可能会好奇：VS Code 的 diff 为什么看起来比 `diff -u` 更"聪明"？

答案在于它底层使用的是 **Myers 差分算法**，并通过一系列工程化手段把"数学上正确"翻译成"阅读上舒适"：

1. **首尾裁剪**：对比前先剔除两文件开头和结尾完全一致的部分，只对中间差异区做计算。
2. **Myers 前向搜索**：在编辑图上以 `O(ND)` 复杂度找到最短编辑脚本，其中 `D` 是差异数量，文件越接近越快。
3. **两轮 diff**：第一轮以行为单位定位差异块，第二轮**仅在差异块内部**对字符做细粒度对齐——这就是行内字符级高亮的来源。
4. **后处理校正**：对空行、单独的大括号等通用符号增加匹配成本，避免算法把它们错配成"锚点"，导致差异块被切碎。

`code --diff` 展示的"编辑轨迹"，本质上是 Myers 算法求解的最优编辑路径，再经过以上流水线渲染后的结果。

## 适用场景速查

| 场景 | 推荐命令 |
|------|----------|
| 对比两个不受版本控制的文件 | `code --diff a.txt b.txt` |
| 对比工作区与暂存区 | `git difftool path/to/file` |
| 对比两次提交之间的文件 | `git difftool HEAD~1 HEAD -- file` |
| 脚本中程序化调用 | `subprocess.run(["code", "--diff", a, b])` |
| 需要拿到结构化编辑轨迹 | Python 调用 `rapidfuzz.distance.Levenshtein.editops` |

## 小贴士

- **中文长文本校对**：`code --diff` 对 CJK 字符按 Unicode 边界对齐，不会出现汉字被拆成两个乱码的情况，比终端里的 `git diff --word-diff` 更省心。
- **超大文件**：VS Code 对超大差异会做降级处理（块级匹配），优先保证不卡顿。如果你要处理几十 MB 级的日志对比，建议用 `git diff --no-index` 或专门的 diff 工具。
- **临时对比后清理**：如果文件是临时生成的，别忘了用完删除，避免污染工作目录。
- **命令行参数补充**：`--diff` 支持 `--wait` 组合（例如 `code --wait --diff a b`），在脚本中调用时加上 `--wait` 可以阻塞等待窗口关闭，便于串行处理。

## 结语

`code --diff` 是一个被严重低估的命令。它把"看两个版本差在哪"这件小事做到了"一条命令、一个窗口、一眼看懂"。不需要 Git 仓库、不需要脚本、不需要额外安装 GUI 工具——只要你装了 VS Code，这条命令就随时可用。

下一次当你面对两份文本、想知道"到底改了什么"的时候，不妨先试试：

```bash
code --diff old.txt new.txt
```

简单，但是够用。

---
