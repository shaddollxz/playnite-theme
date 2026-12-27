---
name: playnite-theme-authoring
description: 为 Playnite 从头编写或重构自定义 UI 主题（WPF/XAML）的通用指南。涵盖技术栈选型、主题工程结构、视图与控件清单、PART_ 契约与后端绑定机制、本机测试与应用方法、打包分发与能力边界。当用户涉及 Playnite 主题、换肤、重做界面、ThemeApiVersion、.pthm 或 Toolbox.exe 时使用。
---

# Playnite 主题开发指南

> 本 Skill 是**通用知识**，不包含任何具体主题项目的设计决策、配色或规格。项目专属的落地规则请另写实现文档。

## 1. 结论速览：用什么写

Playnite 的 UI 不是 Web 应用，主题也不能用 HTML/CSS/JS 或 React/Vue 重写整个外壳。

| 层面 | 技术 | 说明 |
| --- | --- | --- |
| 主界面（必选） | **WPF + XAML**（.NET Framework 4.6.2，x86 进程） | Playnite 本体用 WPF 实现，主题本质是覆盖视图/控件的 `ControlTemplate` 与 `Style` 资源字典；无需写业务 C# 代码 |
| 主题元数据 | **YAML**（`theme.yaml`） | 声明 Id / Name / Author / Version / Mode / ThemeApiVersion |
| 游戏描述面板 | **HTML + CSS**（`DescriptionView.html`） | 唯一允许写 Web 样式的地方，仅渲染游戏简介，使用 `{text}` `{foreground}` `{font_family}` `{font_size}` `{link_foreground}` 占位符 |
| 可选配置项 UI | 社区扩展 ThemeModifier / Theme Forge | Playnite 原生不提供主题设置页；若主题要暴露可调选项，需额外适配第三方扩展 |
| 需要新增业务逻辑时 | **C# 插件**（Playnite SDK） | 主题文件本身不能带可分发的新程序集；不可用 NuGet 包随 `.pthm` 分发 |

**关键取舍**：可以完全重做视觉与布局（换 ControlTemplate、重排 Grid、改动画、改全部控件样式），但必须保留 Playnite 后端用来挂钩功能的 `PART_*` 元素命名与类型，否则按钮/筛选/列表等会失去行为。

**模式选择**：`Desktop`（键鼠、窗口化）与 `Fullscreen`（手柄、客厅大屏）是两套**完全独立**的主题与后端代码。建议先只做 Desktop，确认后再决定是否做 Fullscreen。

## 2. 环境核查（写任何主题前执行）

不要假定路径或 API 版本，按下面的方法核实当前机器：

1. **定位 Playnite 安装目录**：常见为 `C:\Program Files\Playnite`（安装版）或任意便携目录如 `D:\Playnite`，标志文件是 `Playnite.DesktopApp.exe` 与 `Toolbox.exe`。
2. **核实 ThemeApiVersion**：从 `Playnite.dll` / `Playnite.DesktopApp.exe` 的程序集字符串或 Playnite「关于 Playnite」菜单查看；`theme.yaml` 的主版本必须与之匹配，不能高于本机版本。
3. **定位用户数据与配置**：安装版在 `%APPDATA%\Playnite\`，便携版在安装目录；`config.json` 的 `"Theme"` 字段记录当前激活的 Desktop 主题。
4. **以内置默认主题为权威参考**：`<Playnite>\Themes\Desktop\Default\` 与 `<Playnite>\Themes\Fullscreen\Default\` 是对应 API 版本的完整基准，包含所有视图、控件、样式键与 `PART_` 契约。第三方主题源码只能作工程组织与实现手法参考，**不要照搬其布局或沿用旧 API 版本**。
5. **语言与布局**：默认主题含 `LocSource` 本地化资源；Playnite 10.59+ 支持在 `theme.yaml` 中声明 `ForceLTRLayout: true` 强制左到右布局。

## 3. 开发工作流

### 步骤 1：用 Toolbox 生成脚手架（不要手写全部文件，也不要改内置 Default）

```cmd
cd /d <Playnite安装目录>
Toolbox.exe new desktoptheme "<ThemeName>"
```

- 产物在 `<Playnite>\Themes\Desktop\<ThemeName>\`（含 `Theme.sln` / `Theme.csproj` / `theme.yaml` / 完整默认 XAML 副本）。
- **不要移动该目录**，Blend 的 `ThemeFile` 相对路径解析依赖 Toolbox 生成的位置；后续可把源码同步到自己的代码仓库做版本管理。
- 若要配合 Blend 设计预览：安装 **Visual Studio 2019 或 2017 Community**（`.NET Desktop development` 工作负载），官方明确说明 **VS 2022 的实时预览不可用**；右键 `Theme.sln` → 打开方式 → `Blend for Visual Studio`。

### 步骤 2：改 `theme.yaml`

必填字段：`Id`（全局唯一，不含 `.`，建议 `<author>_<name>`）、`Name`、`Author`、`Version`（合法 .NET 版本串）、`ThemeApiVersion`（填本机核实值，向下不兼容旧主版本）、`Mode: Desktop`（桌面模式可省略，全屏必须写 `Fullscreen`）。可选 `Links`、`ForceLTRLayout: true`。

### 步骤 3：建立设计令牌层

`Constants.xaml` 定义颜色/画刷/字号/圆角/间距/字体；`Common.xaml` 放可继承的基础 Style；`Media.xaml` 放图标与几何资源。
- 颜色支持 `#RRGGBB` 与 `#AARRGGBB`（前两位为 Alpha）。
- 动态换色/主题选项必须走 `{DynamicResource ...}`；`{StaticResource ...}` 在运行时不可热更新。经 StaticResource 传递的圆角等常量同样无法热更新，应暴露派生键。
- 自定义字体：官方建议安装到 Windows 字体库后按系统字体名引用；自定义字体文件与第三方 DLL 无法随 `.pthm` 分发。

### 步骤 4：按层实现组件

顺序建议：`DefaultControls` → `CustomControls` → `DerivedStyles` → `Views` → `DescriptionView.html` → 图片/音频资源。
完整文件清单与 `PART_` 契约见 [references/desktop-theme-components.md](references/desktop-theme-components.md)（全屏见 [references/fullscreen-theme-components.md](references/fullscreen-theme-components.md)）。

### 步骤 5：接线 Playnite 标记扩展与插件集成

- `{ThemeFile 'Images/xxx.png'}` 引用主题内资源；按游戏属性取图用 `{ThemeFileBinding Game.Platforms[0].Name, PathFormat='Platforms/{0}.jpg'}`。Blend 预览不刷新时显式写 `RelativePath='...'`。
- `{Settings ...}` 读取 Playnite 设置（如 `SidebarPosition`、`FilterPanelVisible`）；后端绑定可用 `DesignMainViewModel.DesignIntance` 做设计期数据。
- 插件集成：`<ContentControl x:Name="SourceName_ElementName" />`；`{PluginStatus Plugin=AddonId, Status=Installed}` 控制显隐；`{PluginSettings Plugin=SourceName, Path=...}`；`{PluginConverter Plugin=..., Converter=...}`（缺失时配合 `FallbackValue`）。
- 本地化字符串用 `{DynamicResource LOC...}`，文本资源字典放 `Localization/{locale}.xaml`（`en_US.xaml` 为基线）。

### 步骤 6：测试、应用、迭代（见第 5 节）

### 步骤 7：打包与发布（见第 6 节）

## 4. 增量覆盖机制（决定文件组织方式）

Playnite 加载主题时：先加载内置 Default 主题，再用自定义主题中**同名文件整体覆盖**；主题目录里没有的文件沿用 Default。因此：

- 只分发你真正改过的文件 —— 这样 Playnite 升级新增的视图/功能才能继续生效。
- 从头重做视觉可以覆盖全部文件，但必须同步跟进官方变更（订阅 [Built-in theme change tracker #1259](https://github.com/JosefNemec/Playnite/issues/1259)）。
- 安装/更新主题会**整目录替换**，用户放在主题目录里的自定义文件会丢失。

## 5. 测试与应用

### 本地应用（最快路径）

1. 关闭 Playnite，把主题目录放到 `<Playnite>\Themes\Desktop\<Id>\`，确保 `theme.yaml` 存在且 `ThemeApiVersion <= 本机版本`、主版本一致。
2. 启动 Playnite（桌面模式）：`主菜单 → 设置 → 外观 → 常规 → 主题` 选择 `<Name>`，应用并重启。
3. 全屏模式：`设置 → 外观(Visuals) → 主题`。切换主题后需重启才完全生效。
4. 纯文本编辑方案每次改 XAML 都要重启 Playnite；Blend 2019 提供设计期预览（`Design` 面板 → 选中 `<Style TargetType=...` → `Style` 下拉 → `Edit Template` → `Edit Current`）。

### 调试技巧

- `Toolbox.exe new` 生成的 `Theme.csproj.user` 可配置以 `--nolibupdate --hidesplashscreen` 启动调试，避免每次更新库。
- 常用命令行参数：`--startdesktop` / `--startfullscreen` / `--forcedefaulttheme` / `--safestartup` / `--nolibupdate` / `--hidesplashscreen` / `--userdatadir <dir>` / `--fullscreenwidth` / `--fullscreenheight` / `--forcesoftrender` / `--shutdown`。
- 启动崩溃或主题不应用时，用 `--safestartup` 或 `--forcedefaulttheme` 恢复，再查日志：`%APPDATA%\Playnite\playnite.log`（便携版在安装目录的 `playnite.log`），`Toolbox.log` 在安装目录。
- XAML 语法错误、缺失 `PART_` 引用、错误 `ThemeApiVersion` 均可能导致主题加载失败或启动崩溃；优先用 `Toolbox.exe verify` 与日志定位。

命令与排障速查见 [references/toolbox-and-testing.md](references/toolbox-and-testing.md)。

## 6. 打包与分发

```cmd
Toolbox.exe pack "<Playnite>\Themes\Desktop\<ThemeId>" "<dist目录>"
Toolbox.exe verify addon "<path>\AddonManifest\<Id>.yaml"
Toolbox.exe verify installer "<path>\InstallerManifest\<Id>.yaml"
Toolbox.exe update "<Playnite>\Themes\Desktop\<ThemeId>"
```

- `pack` 生成 `.pthm`，双击安装或从 Playnite 的 `主菜单 → 附加组件 → 浏览 → Themes Desktop` 安装。
- 发布到官方插件库需按 `AddonManifest` 与 `InstallerManifest` 格式提供 YAML 清单（含 `AddonId`、`Type: ThemeDesktop`、`RequiredApiVersion`、`.pthm` 下载地址、截图等），提交到 [PlayniteAddonDatabase](https://github.com/JosefNemec/PlayniteAddonDatabase)。
- 主题 API 主版本变更（如 2.x → 3.0）会导致旧主题无法加载，需随 Playnite 升级同步更新。

## 7. 高频坑位

1. **不要用 HTML/CSS/JS 重写主界面**：Playnite 没有 WebView 主题模式；`DescriptionView.html` 只影响游戏简介区。
2. **不要随意删改 `PART_` 名称或元素类型**：这是主题与后端行为之间的契约，改名或换类型等于功能失效。
3. **不要改内置 Default 主题**：会破坏启动，且升级会被覆盖。
4. **不要分发全部未修改文件**：会阻断 Playnite 新功能的自动继承。
5. **VS 2022 无 Blend 实时预览**：需要预览请用 VS 2019/2017。
6. **`Name` 不要带 `.`**、第三方 DLL/字体不能随 `.pthm` 分发、全屏主题音效仅支持 `wav/ogg/mp3/flac`、自定义鼠标光标仅支持根目录的 `cursor.cur` / `cursor.ani`。
7. **RTL 语言下布局可能镜像**：必要时在 `theme.yaml` 声明 `ForceLTRLayout: true`。
8. **XAML 静态检查无法替代实际启动**：XML 合语法、资源键齐全、PART_ 完整都可能仍然导致启动崩溃。常见运行时错误：
   - `FadeImage` 是 `UserControl`，只有 `Source` / `Stretch` / `ImageOpacityMask` / `ImageDarkeningBrush` / `IsBlurEnabled` / `BlurAmount` / `HighQualityBlur` 等属性，**没有 `StretchDirection`**；
   - `Border` 只能有一个直接 `Child`，放多层图片必须包一层 `Grid`；
   - `ControlTemplate.Triggers` 中带 `TargetName` 的 `Setter` 在 `XamlReader.Load` 运行时加载主题时可能把 `Property` 解析为 null，抛 `ArgumentNullException: 参数名 property`（`初始化 System.Windows.Setter 时引发了异常`）。即使把 `Property` 换成目标元素确实拥有的依赖属性也可能继续报错。稳妥做法：把状态切换逻辑放到 `Style.Triggers`（改 `Foreground` 等目标类型自身属性），**避免在 `ControlTemplate.Triggers` 里使用 `TargetName` Setter**；确实需要改模板内子元素时，优先照抄内置默认主题的既有写法。
   改完主题务必实际启动一次，并查看 `D:\Playnite\playnite.log` 中 `XamlParseException`；崩溃时把 `config.json` 的 `"Theme"` 改回旧主题即可恢复（安全模式不会绕过主题加载）。

## 8. 能力边界与零 IDE 开发路径（决策前必读）

### 8.1 "CSS 能做到的，WPF/XAML 都能做到吗？"

**不能保证 1:1 等价**。WPF 与浏览器是两套渲染引擎，多数视觉设计可实现，但存在明确差异：

| CSS 能力 | WPF/XAML 情况 |
| --- | --- |
| 布局、圆角、渐变、Opacity、矢量 Path、Storyboard 动画 | 支持；WPF 在矢量与数据绑定上更强 |
| `backdrop-filter`（实时毛玻璃） | **无原生支持**；用"模糊背景层 + 半透明遮罩"近似（Playnite 中背景通常就是游戏封面/背景图，故视觉上可接近玻璃拟态）。`BlurEffect` 在部分核显上有性能问题，官方 Known Issues 有记录 |
| `mix-blend-mode`、内阴影、多重 `box-shadow` | 纯 XAML 不支持真混合模式与 inset shadow；`DropShadowEffect` 仅单一外阴影；真实现需自定义 ShaderEffect（要 C# DLL，无法随 `.pthm` 分发），通常用叠加层/渐变近似 |
| `letter-spacing`、`background-clip:text`、文字描边 | 无原生属性，需拆 `Run`、`VisualBrush`+`OpacityMask`、双层文字等技巧近似 |
| flexbox / grid `gap` / `aspect-ratio` / `clamp()` / `:has()` | 无对应语法，用 `Grid` 星号列、`StackPanel`、Trigger 组合替代，书写更冗长 |
| `scroll-snap`、平滑滚动 | 无原生支持 |
| SVG 文件 | 不原生加载 SVG；可把 SVG 路径转成 XAML `Path` 数据，或用 Windows 已安装图标字体 |

另外两条硬边界：
- **纯 XAML 只管样式与排布**：新增交互逻辑、自定义行为或新数据源需要 C# 插件（Playnite SDK），不属于主题范畴。
- **`DescriptionView.html` 是静态模板**（`HtmlRenderer` 渲染），不能执行 JS，不能把 Web App 嵌进游戏简介区。

### 8.2 是否需要安装 C# / Visual Studio 开发环境？

**不需要**。官方提供"手动编辑 XAML"路径：任意文本编辑器 + 本机 `Toolbox.exe` 即可完成新建、测试与打包，全程不编译 C# 代码。

- `Toolbox.exe new desktoptheme "<Name>"` 生成的 `Theme.sln` / `Theme.csproj` 仅供 Blend 设计期预览与补全，运行时不加载、`.pthm` 也不含编译产物。
- 零负担工具链：VS Code（或任意编辑器，开 XAML 语法高亮）+ `Toolbox.exe` + Playnite 本体；改完重启 Playnite 并在设置中切换主题即可验证。
- 代价：无实时预览、无自动补全与语法检查、每次改动需重启 Playnite（官方明确列出这三点）。
- 只有想要可视化设计预览时才装 VS/Blend，且官方注明 **VS 2022 不支持实时预览，需 VS 2019/2017**；主题可调选项可直接安装社区插件 Theme Forge / ThemeModifier，无需自行开发。

### 8.3 主题切换与"日间 / 夜间"多配色组织方式

**应用内可以切换主题，但不能热切换**：

- Desktop 模式：`主菜单 → 设置 → 外观 → 常规 → 主题*` 下拉选择 → `保存` → **按提示重启 Playnite** 才生效。
- Fullscreen 模式：`菜单 → 设置 → 视觉(Visuals) → 主题*` → 退出菜单并重启。
- Desktop 与 Fullscreen 各自独立记录当前激活主题（便携版在安装目录 `config.json` 的 `"Theme"` 字段；安装版在 `%APPDATA%\Playnite\config.json`）。
- Playnite 没有内置浅色/深色主题，也不跟随 Windows 系统明暗；社区里单独的 "Light Mode" 主题本质仍是一个独立主题包。

**单个主题内无法原生实现一键明暗/跟随系统**，因为主题只是静态资源字典，没有条件表达式、配置页或代码后台。三种可选路径：

| 方案 | 做法 | 是否需重启 | 是否需 C# 环境 |
| --- | --- | --- | --- |
| **A. 两个主题条目（推荐）** | 同一套布局源码，生成两个 `ThemeId` 目录，仅 `Constants.xaml`（及少量背景/遮罩资源）不同 | 是 | 否 |
| **B. 单主题 + ThemeModifier / Theme Forge** | 主题按约定暴露 `Constants.yml` 变量，用户在扩展设置里调色/导入导出配色方案；更偏"可调参数"而非一键明暗 | 部分改动需重启 | 否（装现成扩展） |
| **C. 单主题 + 配套 Helper 插件** | 如 Fluent 11 + Fluent 11 Helper，可监听 Windows 明暗与强调色并实时更新 `DynamicResource`，无需重启 | 否 | **是**（Helper 是 C# 插件，需编译） |

**推荐工程约定（配合零 IDE 路线）**：从一开始就让所有 XAML 只引用 `Constants.xaml` 中的语义令牌（如 `SurfaceBrush`、`TextBrush`、`AccentBrush`），并统一用 `{DynamicResource ...}`。外观定稿后，复制主题目录、改 `theme.yaml` 的 `Id`/`Name`、替换 `Constants.xaml` 即可得到日间版，无需维护两份布局；发布时按两个独立主题条目打包（`.pthm`）——或用构建脚本从同一源码生成两套产物。

### 8.4 数据可得性与 `PART_` 契约机制

**后端如何给主题供数**：以详情视图为例，视图的 DataContext 是 `GameDetailsViewModel`（其中 `Game` 为 `GamesCollectionViewEntry`，继承游戏模型）。`GameOverview.OnApplyTemplate()` 用 `Template.FindName("PART_xxx", this)` 找到模板里的元素，再用 `BindingTools.SetBinding` 挂上绑定或 Command，例如：

```csharp
// 文本 + 显隐：Text -> Game.<Field>，Visibility -> <Field>Visibility
SetGameItemTextBinding(ref TextDisplayName, "PART_TextDisplayName",
    nameof(GameDetailsViewModel.Game.DisplayName), nameof(GameDetailsViewModel.NameVisibility));
// 按钮：Command / Content / Visibility
BindingTools.SetBinding(ButtonPlayAction, Button.CommandProperty, nameof(GameDetailsViewModel.PlayCommand));
```

由此得到两条重要推论：

1. **不要试图在主题 XAML 里改写 `PART_` 元素上已被后端绑定的属性**（例如给 `PART_TextCriticScore` 写 `Visibility="Visible"`），运行时绑定会覆盖 XAML 设定。
2. **主题可以新增任意自己的元素直接绑定 DataContext**，例如 `{Binding Game.CriticScore, TargetNullValue='-'}`、`{Binding CriticScoreVisibility}`。这是绕过默认显隐策略、自定义占位符的标准做法。

**数据边界清单**：

- **原生可得**：游戏标题、图标/封面/背景图、游玩时间、最后游玩、完成状态、占用空间、库/开发者/发行商/发行日期、类型(`Genres`)、功能特色(`Features`)、年龄分级、系列、来源、地区、版本、媒体评分(`CriticScore`)、用户评分(`UserScore`)、社区评分(`CommunityScore`)、描述(`PART_HtmlDescription`)、搜索框(`PART_TextMainSearch`)、筛选与通知开关。
- **容器由后端/插件动态填充**：`PART_PanelSideBarItems`、`PART_PanelMainItems`、`PART_PanelMainPluginItems`、游戏列表 `PART_ListGames`、筛选面板 `PART_PanelItemsHost`（筛选分组/复选框/条目计数如「已安装 (14)」由后端生成）——主题只能定义其容器与条目样式，不能指定具体图标或按钮集合；筛选面板可用样式键 `FilterPanelCheckBox` / `FilterPanelLabel` / `FilterPanelFilterSearchBox` / `FilterPanelFilterSelectionBox` 等，位置由 `{Settings FilterPanelPosition}` 决定（Left/Right）。
- **无原生数据源**：游戏总数 / 已安装数等全局统计数字（默认主题中仅有 `{Api Notifications.Count}` 一处计数绑定），纯 XAML 拿不到，需另写扩展。
- **依赖社区插件**：成就进度与解锁率来自 SuccessStory（`<ContentControl x:Name="SuccessStory_PluginCompactList"/>`、`{PluginSettings Plugin=SuccessStory, Path=Unlocked/Total/Percent}`），未安装插件时必须隐藏或留白；游戏截图/视频来自 Extra Metadata Loader。
- **主题不控制**：内置「编辑游戏详情」等对话框，以及**统计页**（`Playnite.DesktopApp.Controls.LibraryStatistics`，一个 `UserControl`，不在主题目录、无 `PART_` 契约、无 ControlTemplate 可替换）均由 Playnite 程序硬编码，主题只能间接影响全局基础控件样式，不能重排布局或添加图表。图表化统计属于插件范畴。

### 8.5 把筛选面板做成不占宽的浮动 Drawer

默认 `Views/Library.xaml` 把 `PART_FilterPanel` 放进 `DockPanel` 并按 `{Settings FilterPanelPosition}` 停靠，所以打开时会挤压主内容区。主题可完全重写 `Library.xaml` 的 `ControlTemplate` 来改变这一点：

```xml
<Grid Grid.Row="1">
    <Grid x:Name="MainContentHost" ... />
    <FilterPanel x:Name="PART_FilterPanel"
                 HorizontalAlignment="Right"
                 VerticalAlignment="Stretch"
                 Panel.ZIndex="10"
                 Width="{Settings FilterPanelWitdh}"
                 Visibility="{Settings FilterPanelVisible}" />
</Grid>
```

- 开关完全由后端驱动：顶栏 `PART_ToggleFilter`（`CheckBox`）切换 `FilterPanelVisible`，面板内 `PART_ButtonClose` 也可关闭；**不需要写 C#**。
- 注意官方设置键拼写是 `FilterPanelWitdh`（少一个 `h`），照抄默认主题即可。
- 浮层要给 `FilterPanelView.xaml` 的根 Border 加半透明背景与侧向投影（替掉原来的分隔线），否则与下方内容难以区分。
- 纯 XAML 边界：「点击抽屉外部关闭」和「滑入滑出动画」没有可靠原生命令/触发机制，若必须实现需辅助扩展；只靠 `PART_ToggleFilter` 与 `PART_ButtonClose` 关闭则零代码可行。

### 8.6 吸顶工具栏与滚动视差（纯 XAML 可做）

WPF 没有 CSS 的 `position: sticky`，但**不需要写 C# 也能实现等价效果**，核心是把工具栏移出滚动容器：

- 官方 `Views/GridViewGameOverview.xaml` 已是现成范例：`DockPanel` 下先放标题行与 `PART_ButtonPlayAction` / `PART_ButtonContextAction` / `PART_ButtonMoreActions` / `PART_ButtonEditGame` 一行，再放 `<ScrollViewer x:Name="PART_ScrollViewHost">`。即**游玩按钮在滚动区之外、永久吸顶**，后端仍能通过 `PART_` 名找到并挂钩按钮。
- `Views/DetailsViewGameOverview.xaml` 默认把按钮放在 `PART_ScrollViewHost` 内；若要吸顶，重写其 `ControlTemplate`，把根改为 `DockPanel` 或 `Grid`，将按钮行置于 `ScrollViewer` 之外，保留全部 `PART_` 命名与 `PART_ScrollViewHost` 即可。
- 滚动视差同样**可纯 XAML 实现**：社区主题已有 `<TranslateTransform Y="{Binding ElementName=ScrollViewer, Path=ContentVerticalOffset}" />` 让背景层随滚动位移，并用 `Height="{Binding ElementName=ScrollViewer, Path=VerticalOffset}"` 控制遮罩高度。因此背景/前景分层滚动无需附加行为代码。

### 8.7 Hero / 标题可读性与混合文字排版

- **标题可读性（纯 XAML 可解）**：游戏背景图颜色不可控，白色标题在亮图上会失效。稳妥做法是在背景之上、标题之下叠一层**固定深色渐变托底**（`LinearGradientBrush` 从下往上由不透明深色过渡到透明，不随明暗主题切换成浅色，因为标题恒为白色），配合 `DropShadowEffect` 文字阴影。参考 `Night` 主题的 `TopFadingBrush`、Helium Nova 的 `DetailsViewSectionScrimBrush`。动态采样图片主色需要代码，不建议。
- **按分隔符拆成两种字号（纯 XAML 做不到）**：`PART_TextDisplayName` 的 `Text` 由后端绑定到 `Game.DisplayName`，WPF 没有字符串 split 绑定或正则 Trigger，主题无法把一段字符串拆成两个不同字号的 `Run`。
  - 零代码降级：`PART_TextDisplayName` 设 `TextWrapping="Wrap"`，整串显示，靠渐变托底保证可读；长名可正常换行。
  - 精确拆分：需 C# 插件提供 `IValueConverter` 或在选中游戏变化时改写 `PART_TextDisplayName.Inlines`（可预编译交付 `.pext`，用户无需装 IDE）。PowerShell 脚本扩展无「游戏选择变化」事件，不能用于此场景。
- **排版注意**：标题容器需允许换行且不被挤压，状态胶囊设不收缩；`ScrollViewer` 设 `HorizontalScrollBarVisibility="Disabled"`，防止超长内容出现横向滚动条。

### 8.8 非标准尺寸图片的自适应策略

游戏库常缺标准尺寸素材，需保证任意比例不变形、不裁掉主体、不留硬边。参考主题常见做法：

- 内置 `DetailsViewGameOverview.xaml`：`FadeImage x:Name="PART_ImageBackground" Stretch="Uniform"` + `ImageOpacityMask` 径向淡出；`PART_ImageCover` 用 `Stretch="Uniform" StretchDirection="Both" RenderOptions.BitmapScalingMode="Fant"`；网格列表项用 `Stretch="{Settings CoverArtStretch}"` 遵循用户设置。
- 双层模糊背景：`DH_Themes` 的 Night / Blur 等用底层 `UniformToFill` + `BlurEffect`（Radius 40）+ 暗化铺满，上层放清晰主图，再叠渐变遮罩。
- `DH_Themes/DH_Dawn`：`Stretch="Uniform"` + 径向淡出，并在特定条件下用 Trigger 切到 `UniformToFill`。

**通用融合方案**：底层同图 `UniformToFill` + `BlurEffect` + 压暗填满画幅；上层 `PART_ImageBackground` / `PART_ImageCover` 保持 `Uniform` + `StretchDirection="Both"` 居中完整显示。标准尺寸时两层完全重合、呈现最佳效果；非标准比例时主图完整显示，留白由模糊延展补足。图标用 `MaxHeight/MaxWidth` + `Uniform` + `Fant`，不裁切。

### 8.9 插件 UI 的样式可控边界

插件提供的组件分三类，主题能控制的范围不同：

| 插件提供的东西 | 主题能控制什么 | 依据 |
| --- | --- | --- |
| **数据 / 设置**（`{PluginSettings}`、`{PluginStatus}`、`{PluginConverter}`） | **100% 可控**：主题用自己的 XAML 元素绑定这些值，样式、布局、动画全由主题决定 | 插件调用 `AddSettingsSupport` / `AddConvertersSupport`；如 Night 主题用 `TextBlock Text="{PluginSettings Plugin=SuccessStory, Path=Unlocked}"` |
| **自定义 WPF 控件**（`<ContentControl x:Name="Source_Element"/>`） | **只能控外层容器**：`Margin`、`MaxHeight`、`HorizontalAlignment`、`Visibility`、`RenderOptions` 等；**不能改控件内部视觉树**。内部是否跟随主题配色取决于插件是否引用了 `TextBrush` / `FontFamily` 等主题资源键，由插件作者决定 | 插件通过 `AddCustomElementSupport` + `GetGameViewControl` 返回编译好的 `PluginUserControl`，如 `SuccessStory_PluginCompactList`、`ExtraMetadataLoader_VideoLoaderControl`、`HowLongToBeat_PluginProgressBar`；Night 主题对它们只设容器尺寸与位置 |
| **塞进 `PART_PanelMainPluginItems` / `PART_PanelSideBarItems` 的按钮** | 只能通过 `DefaultControls` 里的全局基础控件样式间接影响，不能单独指定某个插件按钮 | 按钮由插件创建并动态注入 |

**实践建议**：汇总数字走 `PluginSettings` 主题自绘，可获得完整样式控制权；插件控件只套外层容器，并在插件未安装时用 `{PluginStatus ...}` 折叠。

### 8.10 滚动条样式可直接复用参考主题（纯 XAML，零 C#）

内置 Default 与常见社区主题的滚动条都是规范的 WPF 资源字典，可整份复制到 `DefaultControls/`，无需编译、无需 C#：

| 文件 | 作用 | 参考参数 |
| --- | --- | --- |
| `DefaultControls/ScrollViewer.xaml` | `ScrollBarTrackButton`（透明轨道按钮）、`ScrollBar` 模板（Track + Thumb + 上下翻页 RepeatButton，横向靠 `RotateTransform -90` 复用）、`ScrollViewer` 模板（`PART_HorizontalScrollBar` / `PART_VerticalScrollBar`） | `DH_Dawn`：`Track Width=12` + `Thumb Width=6`，按钮高度 `42`；`Night`：`Track Width=7`，按钮高度 `20`；内置 Default：`Track Width=17` + `Thumb Width=8` |
| `DefaultControls/Thumb.xaml` | 滑块圆角矩形与悬停/焦点变色（`IsMouseOver` → `GlyphBrush`） | `DH_Dawn` 用 `HighlightGlyphBrush` / `GlyphBrush`；`Night` 用 `NormalBrush` / `GlyphBrush` + Storyboard 缩放动画 |
| `DerivedStyles/DetailsScrollViewer.xaml`（可选） | 详情视图专用：竖直滚动条负边距浮在内容之上、不占内容宽度，`DataContext={x:Null}` 时折叠 | `Width=17`、`Margin=-17,0,0,0` |

**依赖资源键**（在 `Constants.xaml` 中提供即可）：`BaseStyle`（`Common.xaml` 中定义）、`ControlBackgroundBrush`、`HighlightGlyphBrush` 或 `NormalBrush`、`GlyphBrush`。复制时可删掉未使用的 `xmlns:i` 引用。

### 8.11 空字段折叠与评分占位（数据绑定实操）

- **空字段整行隐藏**：`GameDetailsViewModel` 为每个档案字段提供 `<Field>Visibility`（同时综合 `settings.DetailsVisibility.<Field>` 与数据是否为空），后端会把它绑定到 `PART_Elem*`（标签）与 `PART_Text*` / `PART_Button*`（值）。只要成对保留这些 `PART_` 元素并放在同一个可折叠行容器中，空字段即自动整体折叠；避免用固定行高或把标签/值拆到两个独立列表。
- **缺失评分显示占位符**：`CriticScore` / `UserScore` / `CommunityScore` 类型均为 `int?`，但原生 `PART_Text*Score` 的 `Visibility` 被后端绑定到 `<Score>Visibility`，值为 `null` 时必然折叠，无法靠 XAML 强制显示。若需始终显示格子、缺失用 `-` 占位，应新增自己的元素绑定 `{Binding Game.CriticScore, TargetNullValue='-'}`（DataContext 为 `GameDetailsViewModel`），并可同时绑定 `Tag="{Binding Game.CriticScoreRating}"` 复用 `TextBlockGameScore` 样式的评分配色。

### 8.12 把 Grid 详情侧栏改为不占宽的浮层

`Views/LibraryGridView.xaml` 默认用 `DockPanel` 停靠 `GridViewGameOverview x:Name="PART_ControlGameView"`（宽 `{Settings GrdiDetailsWitdh}`，官方拼写少一个 `h`；左右由 `{Settings GridViewDetailsPosition}` 决定），展开时会挤压封面墙。主题可重写该模板为 `Grid`，让 `PART_ListGames` 占满整格，`PART_ControlGameView` 在同一格内靠左/右覆盖并设 `Panel.ZIndex`，配一层半透明遮罩即可，零 C#：

- 显隐由后端状态 `{Settings GridViewSideBarVisible}` 驱动（`LibraryGridView.OnApplyTemplate()` 会为 `PART_ControlGameView` 挂上 `BooleanToVisibilityConverter` 绑定；`ShowGameSideBarCommand` 打开，`CloseGameSideBarCommand` 关闭）。
- 关闭按钮可复用 `GridViewGameOverview.xaml` 里的 `Command="{MainViewModel CloseGameSideBarCommand}"`；遮罩同样绑该命令即可实现「点外部关闭」。
- 保留 `PART_ControlGameView` 的名称与 `GridViewGameOverview` 类型：`BaseGamesView.OnApplyTemplate()` 依赖它挂 `DataContext = SelectedGameDetails`，插件控件注入也依赖模板扫描。
- 注意 `LibraryGridView.OnApplyTemplate()` 会用代码生成的 `VirtualizingWrapPanel` 覆盖 `PART_ListGames.ItemsPanel`，因此不能纯 XAML 更换排列面板；封面尺寸与间距仍可通过 `{Settings GridItemWidth}` / `{Settings GridItemMargin}` / `{Settings ItemSpacingMargin}` 等设置项控制。

## 9. 参考索引

- [references/desktop-theme-components.md](references/desktop-theme-components.md)：桌面模式组件/视图/控件完整清单、PART 契约与绑定速查
- [references/fullscreen-theme-components.md](references/fullscreen-theme-components.md)：全屏模式文件清单与手柄/音频特化
- [references/toolbox-and-testing.md](references/toolbox-and-testing.md)：命令、路径、测试应用与排障速查
- 官方文档：<https://playnite.link/docs/tutorials/themes/introduction.html>、<https://playnite.link/docs/tutorials/themes/usingBlend.html>、<https://playnite.link/docs/tutorials/themes/various.html>、<https://playnite.link/docs/tutorials/themes/extensionIntegration.html>、<https://playnite.link/docs/tutorials/themes/distributionAndUpdates.html>
