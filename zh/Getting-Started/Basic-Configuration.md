
# ⚙️ 基础配置

## 初始设置

安装 i18n Mage 后，按照以下步骤开始使用：

### 1. 打开 i18n Mage 面板

点击 VS Code 侧边栏中的巫师帽图标 🧙 打开 i18n Mage 面板。

![打开面板](../images/panelView.png)

### 2. 设置语言目录

如果 i18n Mage 没有自动检测到你的语言文件：

1. 在面板中点击"设置语言目录"
2. 选择包含语言文件的文件夹（例如：`locales/`, `i18n/`, `lang/`）

### 3. 配置语言

- 在翻译面板中，“同步情况”区域会显示所有有效的语言文件名称。
- 可右键将某语言设置为“显示语言”或“翻译源语言”。
- 若插件无法识别文件语言，可手动标记语言类型。

![设置语言](../images/setLanguage.png)

## 基础配置

### 翻译服务（推荐）

配置至少一个翻译服务以启用自动翻译：

1. 进入 `设置 > 扩展 > i18n Mage > 翻译服务`
2. 选择你偏好的服务：
   - **谷歌翻译**：无需配置，但可能需要代理
   - **DeepL**：需要 [API 密钥](https://www.deepl.com/pro#developer)
   - **百度翻译**：需要 [APP ID 和密钥](https://fanyi-api.baidu.com/)
   - **腾讯翻译**：需要 [SecretId 和 SecretKey](https://console.cloud.tencent.com/cam)
   - **DeepSeek**：需要 [API Key](https://platform.deepseek.com/)
