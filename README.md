# Prussian Ivory — Obsidian 典藏级配色主题

Prussian Ivory pairs Prussian blue and deep red accents with a warm ivory reading surface. It also includes a dark blue mode and optional customization through Style Settings.

![Dark mode preview](./screenshot-dark.png)

基于**经典·高级感**三色体系打造的 Obsidian 主题，以古典精装书册般的版式组织笔记，原生支持**浅色 / 深色双模式**及 **Style Settings** 插件深度定制。

![Prussian Ivory 浅色预览](./screenshot.png)

## 核心色板

| 色彩 | 色值 HEX | 浅色模式「象牙纸本」 | 深色模式「深夜普鲁士」 |
| :--- | :--- | :--- | :--- |
| **普鲁士蓝** Prussian Blue | `#013E75` | 一级标题、加粗、双链、主交互按钮 | 选中项底色、标签胶囊、深夜主色阶源 |
| **卡地亚红** Cartier Red | `#A42423` | 二级标题、外链、行内代码、标签激活条、引用竖线 | 主交互按钮、复选框、引用竖线、焦点高亮 |
| **象牙白** Ivory White | `#FFFBF0` | 主画布纸面、强调按钮文字 | 主标题与柔和暖白正文 |

## 安装方式

1. 找到你的 Obsidian 笔记库（Vault）根目录下的 `.obsidian/themes/` 文件夹（如不存在请手动新建，macOS 按 `Cmd + Shift + .` 显示隐藏目录）。
2. 将整个 **`Prussian Ivory`** 文件夹复制到 `.obsidian/themes/` 中，最终目录结构如下：
   ```text
   <你的 Vault>/
   └── .obsidian/
       └── themes/
           └── Prussian Ivory/
               ├── manifest.json
               └── theme.css
   ```
   > **提示**：文件夹名须与 `manifest.json` 中的 `"name"` 字段保持一致（即 `Prussian Ivory`）。
3. 打开 Obsidian → **设置 (Settings)** → **外观 (Appearance)** → **主题 (Themes)**，在下拉列表中选择 **Prussian Ivory** 即可生效。

## Style Settings 可选定制

安装社区插件 **Style Settings** 后，可在插件面板中一键切换以下风格：

- **浅色模式主强调色切换为「卡地亚红」**：将浅色模式默认普鲁士蓝交互色切换为卡地亚红。
- **深色模式切换为「暗夜黑曜」底色**：从默认深夜普鲁士蓝切换为灵感色卡同款的深黑曜石炭黑底色。
- **普鲁士蓝左侧功能栏 (Prussian Ribbon)**：左侧图标栏采用 `#013E75` 普鲁士蓝底色 + `#FFFBF0` 象牙白图标 + `#A42423` 卡地亚红激活态。
- **字体与装饰细节**：切换衬线/无衬线标题、隐藏/保留卡地亚红菱形分割线 `◆` 与文档标题底部短装饰条、自由调节正文阅读行宽。

## 许可证

[MIT](./LICENSE)
