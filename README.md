# CET-6 写作 + 翻译真题站（单文件）

2025—2026 六级真题：9 套写作（英文原题 · 题目翻译 · 参考范文 · 范文翻译 · 审题要点）
+ 6 篇汉译英（原文 · 参考译文 · 扣分点）+ 22 条可套句型 + 通用骨架。

- **在线**：https://shangmaster.github.io/cet6-writing/
- **单文件**：`index.html`（105 KB，零外部依赖，`file://` 双击即开，断网可用）

## 四个标签

| 标签 | 内容 |
|---|---|
| 真题九套 | 9 套写作，可关译文默写、抄首句、标记已背 |
| 段落翻译 | 6 篇汉译英，中英对照，可关译文先自己翻 |
| 句型库 | 22 条范文里抽出来的句式，按功能分组 |
| 背诵骨架 | 三段写法 + 时间分配 + 必查项 |

## 改内容

数据全在 `build.py`（`DATA` / `TRANS` / `PATTERNS` / `FRAME` / `CHECKS`），改完重新生成：

```bash
python build.py     # → index.html（复用 ../cet6-vocab/assets/style.css 的设计系统）
python deploy.py    # → 推到 GitHub Pages: shangmaster/cet6-writing
```

## 快捷键

`/` 搜索 · `Esc` 清空 · `T` 切主题 · `#trans` / `#patterns` / `#frame` 直达视图
