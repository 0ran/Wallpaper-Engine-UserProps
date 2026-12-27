[![简体中文](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-167D68?style=for-the-badge)](README.md)  [![English](https://img.shields.io/badge/English-475569?style=for-the-badge)](README.en.md)

# 麻匪 · Wallpaper Engine 属性编辑器

两款面向壁纸作者的浏览器工具，分别用于整理用户属性和制作署名卡。无需安装依赖或构建。

## 快速开始

**[在线使用](https://0ran.github.io/Wallpaper-Engine-UserProps/)** · [属性面板编辑器](https://0ran.github.io/Wallpaper-Engine-UserProps/inspector/property-inspector.html) · [属性卡编辑器](https://0ran.github.io/Wallpaper-Engine-UserProps/cards/画师卡编辑器.html)

**离线使用**　在 GitHub 仓库首页选择 **Code → Download ZIP**，解压后双击 **index.html**。建议使用新版 Edge 或 Chrome。请先备份工程，避免在两个编辑器中同时修改同一份配置。

| 工具 | 可以做什么 | 离线使用所需文件 |
| --- | --- | --- |
| 属性面板编辑器 | 拖拽排序、修改默认值、编辑翻译、筛查问题、预览面板 | [property-inspector.html](inspector/property-inspector.html) |
| 属性卡编辑器 | 制作署名卡、创意工坊横幅和赞助卡，导出 PNG 或 ZIP | 保留 [cards](cards/) 文件夹内两个 HTML 的原名和相对位置 |

### 整理属性面板

1. 打开属性面板编辑器，拖入工程的 `project.json`。
2. 修改标题和默认值，拖动行调整顺序，在预览区核对结果。
3. 点击「导出」，先另存一份配置，确认后再替换工程文件。

页面内置中文词条快照。需要更多语言时，可在「语言包」中手动导入自己的 `ui_*.json`。浏览器限制直接写入或访问剪贴板时，使用文件导入和下载导出。

### 制作署名卡

1. 打开属性卡编辑器，选择角色和样式，填写姓名、主页并替换头像。
2. 只需要图片时，点击「下载当前卡片」。需要配套配置时，从「属性栏预览」下载模板并解压，选择模板中的 `project.json` 后打包。
3. 关闭页面前保存成果。发布前检查署名、主页和赞助码，模板含示例收款码，请替换后扫码核对。

更多操作见[画师卡使用说明](cards/使用说明.md)。请勿用试用工程的配置直接覆盖自己的工程。

## 反馈

提交 Issue 时请注明工具名称、浏览器版本、打开方式和复现步骤。截图或示例配置请先移除私人路径、收款码和未公开素材。

## 声明

本项目是独立制作的辅助工具。Wallpaper Engine 及相关标识归各自权利人所有。使用或分发模板中的头像、图标、语言资源等素材前，请确认相应授权。
