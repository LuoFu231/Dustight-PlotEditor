# Dustight 剧情编辑器（在线静态版）

「光中尘见」（Dustight）的 `plot.json` 可视化编辑器，纯前端运行，直接在浏览器中使用。

在线地址：<https://luofu231.github.io/Dustight-PlotEditor/>

## 使用方式

1. 首次打开点击「导入 plot.json」，选择本地的 `plot.json`（本仓库不包含游戏剧情数据）。
2. 编辑后点「保存」会存入浏览器本地存储（localStorage），刷新后自动恢复；「导出」可下载 `plot.json`，覆盖回主仓库的 `assets/data/plot.json`。
3. 剧情树、节点编辑、选项 / 条件 / 效果 / 变量、分词与拼音、报错跳转、快速 / 专业模式等功能与本地完整版一致；条件可用「图形化编辑」构建变量比较、道具持有、且 / 或和取反规则，并实时预览表达式；复杂旧表达式会保留原文。条件支持 `has_item(id)` / `!has_item(id)`，旧的带引号语法仍兼容。音乐曲库标签可管理 `music.json` 元数据并生成 `#(msc,id)` 指令。
4. 「道具」标签支持导入 / 编辑 / 导出 `items.json`；类型可选物品、文档、卡牌盒、消耗品，文档全文仅在文档类型显示，消耗品可配置使用效果。静态版只保存在当前浏览器的 localStorage，不会上传道具表。首次使用道具条件或 `get` 时，请先导入游戏的 `assets/data/items.json`。
5. 支持 VS2026 风格标签页自由拖动 / 停靠（左 / 右 / 底部 / 标签 / 浮动）、每个标签页独立缩放（Ctrl+滚轮或 Ctrl+加减号，Ctrl+0 重置），状态栏仅在加载、保存、生成等活动中高亮为紫色。

## 说明

- 分词与拼音使用与本地版完全相同的 Python 代码（`jieba` + `pypinyin`，见 `static/py/tokenizer.py`），通过 Pyodide 在浏览器内运行，结果与本地版逐字节一致；首次使用需联网从 CDN 加载 Pyodide（约 5 秒），依赖 wheel 已随仓库放在 `static/vendor/`。
- 本仓库内容同步自 Dustight 主仓库的 `tools/plot_editor/static`，只包含编辑器静态站点与不含音频文件的 `music.json` 元数据，**不包含 `plot.json`、`items.json`、存档或游戏音频资源**。
- 需要直接读写本地文件、工作区自动备份的完整版本请使用主仓库的 `tools/plot_editor`（`python server.py`）。