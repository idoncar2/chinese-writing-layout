# 中文写作排版 · Chinese Writing Layout

**写小说或长文时，让 Obsidian 按你习惯的样子显示正文，不用为了版式改动原稿。**

点一下书本按钮，就能把字号、行距、段首缩进、正文宽度和纸张换成写作时舒服的样子。同一篇笔记仍是原来的 Markdown：不用在段首敲空格，不用为排版加标签，也不用搬出原来的写作库。

写完后，可以先用手机预览读一遍，也可以把散在一个文件夹里的章节按章号合成一份稿子，导出 Word、纯文本、Markdown 或长图。

[安装与上手](#安装与上手) · [试用示例](./examples/小说模式示例.md) · [English](#english)

![中文写作排版全局预览](./assets/screenshots/全局预览.png)

## 安装与上手

支持桌面端和移动端，需要 **Obsidian 1.13.0 或更新版本**。

1. 打开 **设置 → 第三方插件 → 浏览**，搜索 **Chinese Writing Layout**，安装并启用。
2. 打开一篇 Markdown 笔记，点击书本按钮，在「关闭 → 简洁版 → 专业版」之间切换；也可以从命令面板运行「切换当前笔记的写作模式」。
3. 想细调版式，运行「打开写作排版面板」。第一次用可以从「推荐写作版式」开始。

<details>
<summary>从 GitHub Release 手动安装</summary>

1. 从 [Releases](../../releases) 下载 `chinese-writing-layout-版本号.zip`，不要下载 GitHub 自动生成的 `Source code` 压缩包。
2. 解压，把 `chinese-writing-layout` 文件夹放进仓库的 `.obsidian/plugins/`。确认文件夹内直接包含 `main.js`、`manifest.json`、`styles.css`。
3. 重启 Obsidian，在「设置 → 第三方插件」中启用。详见[安装指南](./安装指南.txt)。

</details>

## 写的时候：版式舒服，原稿不动

- **按自己的习惯排正文。** 调整字体、字号、字距、行距、段距、首行缩进、正文宽度和留白；正文宽度可单独固定，之后调字号不必连着重调宽度；标题、引用、粗体和斜体也能单独设字体。纸张可跟随 Obsidian，也可换预设配色或使用仓库里的背景图。
- **只给需要的笔记换版式。** 单篇笔记可以单独开关，也可以按文件夹、标签、文件名或 CSS 类自动套用。比如让「小说」文件夹自动用写作版式，其他笔记照旧。多条规则按设置顺序取第一个匹配项，单篇也可恢复跟随规则。不想改现有主题时，可选「跟随 Obsidian」；调好的版式可以保存为模板，版式调整也有自己的撤回和恢复记录。
- **长文写到哪儿，都不用跟界面较劲。** 打字机模式可以让输入位置保持在指定高度；还有当前行高亮、回到顶部／底部、专注模式、两种字数统计口径，以及对半角标点、重复标点、未配对引号和书名号的提示。
- **可以导入自己常用的字体。** 支持 `.ttf`、`.otf`、`.woff`、`.woff2`，也可选择当前设备上的常见宋体、黑体、楷体和仿宋。导入字体按需加载，启动时不会把未使用的字体文件全部读入；系统字体在不同设备上可能不同。

![推荐写作版式](./assets/screenshots/推荐写作版式.png)

## 整稿的时候：先看变化，再改正文

**写作模式只改显示；一键排版和快捷整理命令会修改原文。**

从网页、聊天或其他地方贴进来的文字，可以用「打开一键排版」先预览，再整理选区或整篇的多余空格、空行、段首、标点、引号、章节标题和部分 Markdown 标记。可保存自己的规则方案，按所选笔记、文件夹或标签批量处理。处理时会保护 frontmatter、代码块、表格等 Markdown 结构。

![一键排版](./assets/screenshots/一键排版.png)

## 读一遍，或交一份稿

- **手机阅读预览**：命令面板运行「打开手机阅读预览」。可切换三种屏幕尺寸、调整字号和底色，边改边看；默认双向同步滚动，也可关掉，独立从头读一遍。
- **单篇或整稿导出**：运行「打开作品导出面板」，选当前笔记或当前文件夹整稿。整稿识别中文章号，也可以用 `01`、`02` 这样的文件名前缀控制顺序。单篇也可以选择在导出正文前加入文件名。
- **预览、复制，或生成新文件**：可导出 TXT、保留语法的 Markdown、DOCX 和 PNG。Word 可加标题页、页眉和页码；长图可以预览分图，并带上当前版式的自定义纸张背景。预览、复制和导出都不改原稿。

桌面端通过系统对话框选择保存位置；移动端文件保存到仓库根目录的 `写作导出/`，不能另选系统文件夹。

![文本导出](./assets/screenshots/文本导出.png)

## 数据与兼容

写作模式、自动规则和模板保存在插件设置里，无需改动笔记的 frontmatter。自定义字体文件存放在 Obsidian 配置目录下的 `chinese-writing-layout/fonts/`；旧字体首次使用时会尝试迁移。旧的 `chinese-novel` 和自定义 CSS 类规则继续兼容。排版与导出在本地处理，不上传正文；卸载插件后，原稿仍可作为普通 Markdown 打开。

## English

**Make long-form Chinese writing comfortable in Obsidian without changing your manuscript.** Tap the book icon to switch on Writing Mode and adjust paragraph indents, line spacing, text width, fonts, or paper style. Your notes stay in the same vault as ordinary Markdown.

- **Write:** Set a layout for a single note or apply it automatically by folder, tag, filename, or CSS class. Save layout presets, import fonts that load on demand, and use typewriter mode, focus mode, or Chinese punctuation hints.
- **Clean up:** Preview one-click formatting for pasted text, chapter headings, punctuation, and spacing. Unlike Writing Mode, applying formatting or running a quick cleanup command edits the source.
- **Read and export:** Check the manuscript in a live phone preview with optional two-way scrolling. Preview, copy, or export one note or a folder of chapter files as TXT, Markdown, DOCX, or PNG. Long PNGs can be split and can include custom paper backgrounds. Export never edits the original notes.

**Install:** In Obsidian 1.13.0 or later, open **Settings → Community plugins → Browse**, search for **Chinese Writing Layout**, then select **Install** and **Enable**. For manual installation, download the plugin ZIP from [Releases](../../releases), place the `chinese-writing-layout` folder containing `main.js`, `manifest.json`, and `styles.css` in `.obsidian/plugins/`, restart Obsidian, and enable the plugin. Both desktop and mobile are supported; mobile exports go to the vault’s `写作导出/` folder.

## License

[MIT License](./LICENSE)
