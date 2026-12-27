# Fullscreen 模式主题组件清单（基于本机内置 Default 核对）

全屏模式面向手柄/大屏，与桌面模式**完全独立**（不同后端程序集 `Playnite.FullscreenApp.exe`、不同视图、不同 `theme.yaml` 的 `Mode: Fullscreen`）。若只重做桌面 UI，可忽略本文件。

内置 `D:\Playnite\Themes\Fullscreen\Default` 文件构成：

## 根级文件
- `theme.yaml`：必须含 `Mode: Fullscreen` 与 `ThemeApiVersion`
- `Constants.xaml`：颜色/字体/尺寸令牌
- `Media.xaml`：图标与图形资源
- `DescriptionView.html`：游戏描述 HTML 模板（同桌面模式占位符）

## Views/（15 个）
`Main.xaml`（主界面骨架）、`GameDetails.xaml`、`GameMenu.xaml`、`GameStatus.xaml`、`MainMenu.xaml`、`MessageBox.xaml`、`NotificationsMenu.xaml`、`SettingsMenus.xaml`、`CustomMenus.xaml`（API 2.8.0 / Playnite 10.36 新增）、`FiltersView.xaml`、`FiltersAdditional.xaml`、`HelpMenu.xaml`、`ItemSelection.xaml`、`TextInput.xaml`、`SettingsMenu.xaml`（部分版本）。

## DefaultControls/（10 个）
`Button`、`CheckBox`、`ComboBox`、`ProgressBar`、`ScrollViewer`、`Slider`、`TextBox`、`ToggleButton`、`ToolTip`。

## CustomControls/（4 个）
`FilterDbItemtSelection`、`FilterEnumListSelection`、`FilterPresetSelector`、`FilterStringListSelection`。

## DerivedStyles/（4 个）
`ButtonBottomMenu`、`ButtonTopMenu`、`ListGameItemStyle`、`ListGameItemTemplate`。

## 全屏特有资源
- `Images/ButtonPrompts/Xbox/Xbox.xaml`、`Images/ButtonPrompts/PlayStation/PlayStation.xaml`：手柄按键提示图标集，按当前手柄类型由后端加载对应目录中的 `{目录名}.xaml`。
- `audio/navigation.wav`、`audio/activation.wav`、`audio/background.mp3`：导航音、确认音、背景音；支持 `wav` / `ogg` / `mp3` / `flac`。
- `Images/applogo*.png`、`custom_cover_background.png` 等。

## 全屏特有注意事项
- 设计尺寸更大、需考虑 10-foot UI 与焦点高亮（FocusVisualStyle / Trigger IsFocused），手柄导航依赖 `PART_` 命名与键盘焦点可达性。
- `--fullscreenwidth` / `--fullscreenheight` 可强制渲染分辨率，便于按固定分辨率校对布局。
- 全屏主题历史上曾出现 `PluginStatus` / `SettingsBinding` 标记不可用问题（Playnite 10.30 起修复），使用较新 ThemeApiVersion 时需注意目标版本。
- `DH_Themes/source/Blur` 是全屏主题示例（API 2.0.0），仅作结构参考，其 `App.xaml` 的 `x:Class` 为 `Playnite.FullscreenApp.App`。
