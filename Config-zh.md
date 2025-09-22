# 🔧 配置汇总

## 通用

### `i18n-mage.general.enable`

启用插件功能。

### `i18n-mage.general.previewChanges`

启用翻译更改预览功能。开启后，在修复或导入翻译时，插件会先显示待更改的词条数据，供您确认或调整修改内容后再应用。

### `i18n-mage.general.displayLanguage`

指定内联翻译提示和信息面板的默认语言来源。

### `i18n-mage.general.fileExtensions`

指定需要扫描的文件扩展名。

### `i18n-mage.general.sortOnExport`

导出翻译为表格时的排序规则。支持按词条键名首字母排序和按词条首次出现的源文件位置排序。

## 国际化特性

### `i18n-mage.i18nFeatures.framework`

选择使用的国际化框架：如 `vue-i18n`、`react-i18next` 等。

### `i18n-mage.i18nFeatures.translationFunctionNames`

指定国际化转换函数名称列表，默认为 `t`。当框架为 `vue-i18n` 时，会强制启用 `t` 和 `tc`。

### `i18n-mage.i18nFeatures.interpolationBrackets`

设置变量插值使用的花括号风格，默认跟随所选国际化框架（如 `vue-i18n` 用{}，`react-i18next` 用 `{{}}` ）

### `i18n-mage.i18nFeatures.namespaceSeparator`

设置国际化命名空间分隔符，默认跟随所选国际化框架（如 `vue-i18n` 用`.`，`react-i18next` 用`:` ）

### `i18n-mage.i18nFeatures.defaultNamespace`

指定默认命名空间，用于简化像 react-i18next 和 i18next 等框架中的 t 函数调用。若未显式指定命名空间，系统将默认使用此命名空间。请确保该命名空间已正确加载。

## 翻译服务

### `i18n-mage.translationServices.referenceLanguage`

设置翻译服务使用的参考语言，支持使用各翻译平台的语言代码或插件可识别的语言名称。

### `i18n-mage.translationServices.deepseekApiKey`

设置 DeepSeek 翻译 API 密钥。

### `i18n-mage.translationServices.baiduAppId`

设置百度翻译开放平台开发者 APP ID。

### `i18n-mage.translationServices.baiduSecretKey`

设置百度翻译开放平台开发者密钥。

### `i18n-mage.translationServices.tencentSecretId`

设置腾讯云平台账号 SecretId。

### `i18n-mage.translationServices.tencentSecretKey`

设置腾讯云平台账号 SecretKey。

### `i18n-mage.translationServices.translateApiPriority`

设置使用的翻译服务及优先级。如果调用某个翻译平台时出现异常，插件会自动切换到下一个可用的翻译平台。

### `i18n-mage.translationServices.langAliasCustomMappings`

自定义语言别名映射配置（格式：{ '语言代码': ['别名 1', '别名 2'] }），用于解决插件语言识别问题，其中：

- 语言代码：必须使用 Google 翻译的标准国家/地区码（如 'zh-CN'）
- 别名：支持设置多个替代名称（如 ['简体中文', '中文简体']）

### `i18n-mage.translationServices.autoTranslateEmptyKey`

修复时是否要翻译空值词条。

### `i18n-mage.translationServices.matchExistingKey`

启用未定义词条自动匹配功能：当修复时检测到未定义的翻译文本（如 `t('未定义')`），插件会在参考语言文件中查找相同文本的现有词条，若找到匹配项，则自动用该词条的 Key（如 'undefined'）替换源文件。匹配成功时将不会触发自动翻译。

### `i18n-mage.translationServices.autoTranslateMissingKey`

启用未定义词条自动翻译功能：当修复时检测到未定义的翻译文本（如 t('未定义')），插件在参考语言文件中未找到匹配的现有词条时（启用了未定义词条自动匹配功能），会自动调用翻译服务完成翻译，生成新词条 Key（如 'undefined'），将新翻译写入语言文件，并自动替换源文件中的文本。

### `i18n-mage.translationServices.validateLanguageBeforeTranslate`

启用翻译前语言校验功能：在对未定义词条进行翻译前，将先使用语言校验方法判断该字符串是否属于参考语言，只有校验通过后才会执行自动翻译。适用于过滤变量名、编码值等非自然语言内容，避免误翻译。

## 检查规则

### `i18n-mage.analysis.languageFileParser`

用于选择语言文件的解析方式，可以根据对安全性和宽松性的需求，在严格安全的 JSON5、宽松但有风险的 eval 以及自动降级三种模式中进行选择。

### `i18n-mage.analysis.onSave`

启用时，每次保存文件都会触发全局词条检查。内置防抖机制，避免频繁触发。

### `i18n-mage.analysis.scanStringLiterals`

在统计词条使用信息时，是否扫描代码中的字符串文本。启用后，将识别文件中字符串类型的值作为可能被使用的 key；关闭则仅分析 t() 等国际化函数的参数。

### `i18n-mage.analysis.ignoreCommentedCode`

在统计词条使用信息时，是否忽略被注释掉的代码。

### `i18n-mage.analysis.syncBasedOnReferredEntries`

配置词条同步的基准来源：启用时，仅以参考语言文件中定义的词条为基准。关闭时，综合所有语言文件中定义的词条为准（适用于需要严格保持与参考语言一致性的项目）。

### `i18n-mage.analysis.fileSizeSkipThresholdKB`

设置文件大小阈值（单位：KB），超过该阈值将跳过分析。

## 写入规则

### `i18n-mage.writeRules.sortRule`

语言文件写入时的排序规则（仅支持扁平结构）。支持按词条键名首字母排序和按词条首次出现的源文件位置排序。

### `i18n-mage.writeRules.sortAfterFix`

修复时是否对词条进行排序。

### `i18n-mage.writeRules.languageFileIndent`

写入语言文件时使用的缩进空格数。若未设置，将自动根据现有文件内容推断缩进大小。

### `i18n-mage.writeRules.quoteStyleForKey`

设置写入时 key 的引号风格。

### `i18n-mage.writeRules.quoteStyleForValue`

设置写入时 value 的引号风格。

### `i18n-mage.writeRules.generatedKeyStyle`

设置生成的翻译键名风格。支持驼峰命名、下划线命名、短横线命名和原始命名。

### `i18n-mage.writeRules.maxGeneratedKeyLength`

生成的 key 的最大长度。超出限制时，将使用“文件名 + Text + 序号”的形式生成 key。若仍超出限制，将截断文件名以满足长度要求。

### `i18n-mage.writeRules.keyPrefix`

用于生成 key 的前缀。可选：使用项目中最常见的前缀、无前缀，或手动指定自定义前缀。

### `i18n-mage.writeRules.stopWords`

停用词列表，用于生成 key 时剔除多余的无效词汇。

### `i18n-mage.writeRules.enableKeyTagRule`

启用未定义词条自动翻译功能时，用以自定义新增的词条名称：通过 `%key%text` 格式的词条命名规则，自动将占位内容作为词条 key。

```html
<div>{{$t("%customEntry%测试")}}</div>
```

例如在修复上面这段代码中，插件会新写入一个名称为 `customEntry` 的词条，并自动翻译为 `测试`。

另外，如果自定义的 key 已存在，插件将会强制覆盖原有词条内容。

### `i18n-mage.writeRules.enablePrefixTagRule`

启用未定义词条自动翻译功能时，用以自定义新增的词条名称前缀：通过 `#prefix#text` 格式的词条命名规则，自动将占位内容作为词条 key 的前缀。

```html
<div>{{$t("#customPrefix#测试")}}</div>
```

例如在修复上面这段代码中，插件可能会新写入一个名称为 `customPrefix.test` 的词条，并自动翻译为 `测试`。

## 翻译内联提示

### `i18n-mage.translationHints.enable`

启用翻译内联提示功能。

### `i18n-mage.translationHints.enableLooseKeyMatch`

启用对动态拼接的词条（如 t(`prefix.${key}.suffix`)）进行模糊匹配装饰。匹配多个翻译时，仅显示第一个匹配结果。建议仅在项目中广泛使用此类写法时开启，可能存在误判。

### `i18n-mage.translationHints.maxLength`

设置内联提示的最大长度。超出长度时，将截断显示。

### `i18n-mage.translationHints.light.fontColor`

设置浅色主题下提示文字颜色（十六进制）。

### `translationHints.light.backgroundColor`

设置浅色主题下提示背景基色（十六进制）。

### `i18n-mage.translationHints.light.backgroundAlpha`

设置浅色主题下提示背景透明度（0-1）。

### `i18n-mage.translationHints.dark.fontColor`

设置深色主题下提示文字颜色（十六进制）。

### `i18n-mage.translationHints.dark.backgroundColor`

设置深色主题下提示背景基色（十六进制）。

### `i18n-mage.translationHints.dark.backgroundAlpha`

设置深色主题下提示背景透明度（0-1）。

## 仅限工作区配置

### `i18n-mage.workspace.projectPath`

设置项目根目录路径。

### `i18n-mage.workspace.languagePath`

设置语言文件存放路径。

### `i18n-mage.workspace.manuallyMarkedUsedEntries`

手动标记为已使用的词条列表。

### `i18n-mage.workspace.ignoredFiles`

设置需要忽略的文件列表。

### `i18n-mage.workspace.ignoredDirectories`

设置需要忽略的目录列表。

### `i18n-mage.workspace.ignoredLanguages`

设置需要忽略的语言文件列表。

### `i18n-mage.workspace.ignoredUndefinedEntries`

设置需要忽略的未定义词条列表。