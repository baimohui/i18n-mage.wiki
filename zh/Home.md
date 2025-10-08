# 🪄 i18n Mage - 前端国际化助手 ![版本](https://img.shields.io/badge/版本-1.1.0-blue.svg)

## 🌟 概述

`i18n Mage` 是一款专为前端开发者设计的 VS Code 插件，旨在全面提升国际化开发体验。它支持 Vue I18n、React I18next 等主流国际化框架，提供翻译补充、内联提示、词条管理、Key 自动补全、Excel 导入导出等一系列实用功能。

## ✨ 核心功能

### 🌳 翻译词条总览
- 可视化查看所有翻译词条
- 实时同步各语言文件状态
- 词条使用情况统计（已使用、未使用、未定义）

### 🧠 翻译内联提示
- 在代码中直接显示实际翻译内容
- 可自定义样式和颜色
- 支持快捷键开关

### ⚡ 智能代码补全
* 在编写国际化函数（如 `t("...")`）时，自动联想已有翻译词条
* 支持按 key、value 或双向匹配进行候选筛选
* 支持中文拼音与首字母匹配，快速检索目标文案
* 自动填充词条 key，提高多语言开发效率

### 🚧 缺漏翻译补充
- 集成 DeepL、谷歌、百度、腾讯、DeepSeek 翻译服务
- 自动补充缺失翻译，支持预览与人工校验

### 🧩 未定义词条提取
- 智能识别未定义词条
- 自动匹配现有词条或提取文案生成新词条
- 支持自定义命名风格

### 🕵️ 未使用词条检测
- 全局分析词条使用情况
- 支持动态拼接 key 的模式匹配
- 可手动标记或批量删除未使用词条

### 📊 Excel 导入导出
- 将翻译词条导出为 Excel 文件，供翻译团队使用
- 从 Excel 导入翻译，自动写入语言文件

### 📋 复制词条数据
- 一键复制当前页词条键值对，便于模块迁移

## 🚀 快速开始

1. **安装插件**：从 [VS Code 市场](https://marketplace.visualstudio.com/items?itemName=jensen-wen.i18n-mage) 安装
2. **打开翻译视图**：点击侧边栏中的巫师帽图标
3. **设置语言目录**：如未自动识别，请手动设置语言文件目录
4. **配置翻译服务**（可选但推荐）

## 📖 文档目录

- [🚀 快速开始](Getting-Started/Installation)
- [✨ 功能详解](Features/Translation-Tree-View)
- [⚙️ 配置详解](Configuration/General-Settings)
- [🔧 高级用法](Advanced-Usage/Auto-translation-with-Variables)
- [❓ 常见问题](FAQ/Translation-Services)

## 🔗 相关链接

- [🐛 报告问题](https://github.com/baimohui/i18n-mage/issues)
- [📦 源代码](https://github.com/baimohui/i18n-mage)
- [⭐ VS Code 市场](https://marketplace.visualstudio.com/items?itemName=jensen-wen.i18n-mage)
- [💜 Open VSX](https://open-vsx.org/extension/jensen-wen/i18n-mage)

## 🤝 贡献指南

```bash
git clone https://github.com/baimohui/i18n-mage.git
cd i18n-mage
npm install
npm run check
npm run build
```

欢迎提交 issue 或 PR！

---

**🌐 语言：** [English](../en/Home) | [中文](../zh/Home)