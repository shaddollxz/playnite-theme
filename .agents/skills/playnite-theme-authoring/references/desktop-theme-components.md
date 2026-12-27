# Desktop 模式主题组件清单（基于本机 Playnite 10.x 内置 Default 主题核对）

内置 `D:\Playnite\Themes\Desktop\Default` 共 84 个 XAML 文件 + `DescriptionView.html` + `Images/` + `theme.yaml`。从头重写样式时，按下列分层逐项设计即可，不必拘泥于默认布局，但**文件名与 `PART_` 命名是后端契约**。

## A. 根级资源（3 个）

| 文件 | 职责 | 重写要点 |
| --- | --- | --- |
| `Constants.xaml` | 颜色、画刷、字号、字体、圆角、间距、渐变等设计令牌 | 先定这套令牌，其余所有 XAML 用 `{DynamicResource}` 引用，便于主题选项/热更新 |
| `Common.xaml` | 可被其他 Style `BasedOn` 继承的基础样式 | 统一基础 TextBlock、焦点态、动画曲线 |
| `Media.xaml` | 图标路径、几何图形、矢量资源 | 与 `Images/` 目录配合 |

Toolbox 生成的 Blend 工程还含 `App.xaml`（`x:Class="Playnite.DesktopApp.App"`，合并全部资源字典）、`LocSource.xaml`、`GlobalResources.xaml`、`ControlGalleryView.xaml` —— 这些是设计期脚手架，不是主题运行时加载的文件。

## B. 视图 `Views/`（13 个，决定整体布局）

| 文件 | 对应控件 | 主要 `PART_` 契约 |
| --- | --- | --- |
| `MainWindow.xaml` | `MainWindow` | `PART_Sidebar`、`PART_ContentView`、`PART_Notifications` |
| `Library.xaml` | `Library` | `PART_ImageBackground`、`PART_FilterPanel`、`PART_ViewDetails`、`PART_ViewGrid`、`PART_ViewList` |
| `Sidebar.xaml` | `Sidebar` | `PART_ElemMainMenu`、`PART_PanelMainItems`、`PART_PanelMainPluginItems`、`PART_PanelSideBarItems`、`PART_ButtonLibrary`、`PART_ImageLibraryIcon` |
| `TopPanel.xaml` | `TopPanel` | `PART_ElemSearchHost`、`PART_TextMainSearch`、`PART_ButtonClear`、`PART_ButtonContextAction`、`PART_ButtonEditGame`、`PART_ButtonPlayAction`、`PART_ProgressGlobal`、`PART_ButtonNotifications`、`PART_ToggleNotifications` |
| `FilterPanelView.xaml` | `FilterPanel` | `PART_ToggleFilter`、`PART_ComboFilterPresets`、`PART_SelectFields`、`PART_SelectItems`、`PART_ButtonSaveFilter`、`PART_ButtonDeleteFilter`、`PART_ButtonRenameFilter`、`PART_ButtonClearFilter` |
| `ExplorerPanel.xaml` | `ExplorerPanel` | `PART_ButtonClose`、`PART_PanelItemsHost` |
| `NotificationPanel.xaml` | `NotificationPanel` | `PART_ButtonDismissAll`、`PART_ItemsMessages` |
| `LibraryDetailsView.xaml` | `LibraryDetailsView` | `PART_ControlGameView`、`PART_ScrollViewHost`、`PART_SliderZoom`、`PART_ListGames`、`PART_ItemsPanel` |
| `LibraryGridView.xaml` | `LibraryGridView` | 同上（网格宿主） |
| `LibraryListView.xaml` | `LibraryListView` | 同上（列表宿主） |
| `DetailsViewGameOverview.xaml` | `DetailsViewGameOverview`（游戏详情面板） | `PART_ImageCover`、`PART_TextDisplayName`、`PART_HtmlDescription`、`PART_TextDescription`、`PART_ButtonPlay`、`PART_ItemsLinks`、`PART_ItemsGenres` 等全部 `PART_Elem*` / `PART_Items*` / `PART_Text*` |
| `GridViewGameOverview.xaml` | `GridViewGameOverview`（网格悬浮/详情） | 同上，`PART_ImageCover`、`PART_ButtonPlay`、`PART_ButtonMoreActions` 等 |
| `SearchView.xaml` | `SearchView` | `PART_TextName`、`PART_SearchBox`、`PART_ItemsPanel` 等 |

设计期可用 `d:DataContext="{x:Static DesignMainViewModel.DesignIntance}"` 与 `d:DesignWidth/Height` 获得示例游戏数据预览。

## C. 基础控件 `DefaultControls/`（30 个）

WPF 标准控件样式，决定全局观感：
`Border`、`Button`、`CheckBox`、`ComboBox`、`ContextMenu`、`DataGrid`、`DatePicker`、`Expander`、`GridSplitter`、`GroupBox`、`Hyperlink`、`Label`、`ListBox`、`ListView`、`Menu`、`PasswordBox`、`Popup`、`ProgressBar`、`RadioButton`、`RepeatButton`、`RichTextBox`、`ScrollViewer`、`Slider`、`TabControl`、`TextBlock`、`TextBox`、`Thumb`、`ToggleButton`、`ToolTip`、`TreeView`。

若允许未覆盖文件继承 Default，只需覆盖有视觉改动的部分；完全重写则逐个提供。

## D. 自定义控件 `CustomControls/`（18 个）

Playnite 特有控件，多数需保留 `PART_` 命名才能工作：
`ComboBoxList`、`ExpanderEx`、`ExtendedDataGrid`、`ExtendedListBox`、`ExtendedListView`、`FilterSelectionBox`、`GameGroupMenu`、`GameMenu`、`HotKeyBox`、`HtmlTextView`、`NumericBoxes`、`PathSelectionBox`、`SearchBox`、`SidebarItem`、`SliderEx`、`TopPanelItem`、`TrayContextMenu`、`WindowBase`。

典型 `PART_`：`PART_SearchBox`、`PART_TextFilterInput`、`PART_ToggleSelectedOnly`、`PART_ContentHost`、`PART_Track`、`PART_ProgressStatus`。

## E. 派生样式 `DerivedStyles/`（20 个）

针对具体场景的控件模板：
- 窗口：`MainWindowStyle`、`StandardWindowStyle`、`WindowBarButton`（`PART_ButtonMinimize/Maximize/Close`、`PART_TextTitle`）
- 视图条目：`GridViewItemStyle`、`GridViewItemTemplate`、`GridViewGroupStyle`、`DetailsViewItemStyle`、`DetailsViewItemTemplate`、`DetailsViewGroupStyle`、`ListViewGroupStyle`
- 按钮/反馈：`PlayButton`、`BottomButton`、`SimpleButton`、`ImageHighlightButton`、`PropertyItemButton`、`DetailsHyperlink`、`NotificationMessage`、`HighlightBorder`、`TextBlockGameScore`、`DetailsScrollViewer`

## F. 游戏描述视图 `DescriptionView.html`

仅用于游戏简介区域，支持 HTML/CSS 模板占位符：`{foreground}`、`{font_family}`、`{font_size}`、`{link_foreground}`、`{text}`。这是主题里**唯一**可以使用 Web 技术的地方。

## G. 全量 `PART_` 命名速查（默认主题共 123 个，按语义分组）

- 按钮：`PART_ButtonPlay` / `PlayAction` / `EditGame` / `MoreActions` / `ContextAction` / `InstallDirectory` / `ReleaseDate` / `Version` / `Source` / `CompletionStatus` / `Library` / `ProgressCancel` / `Close` / `Info` / `Minimize` / `Maximize` / `Clear` / `ClearFilter` / `SaveFilter` / `DeleteFilter` / `RenameFilter` / `DirectorySelect` / `FileSelect` / `DismissAll`
- 元素/字段：`PART_Elem*`（Added、AgeRating、Categories、CommunityScore、CompletionStatus、CriticScore、Description、Developers、Features、Genres、HiddenStatus、InstallDirectory、InstallSize、LastPlayed、Library、Links、MainMenu、Notes、Platform、PlayTime、Publishers、RecentActivity、Region、ReleaseDate、Series、Source、Tags、UserScore、Version）
- 文本：`PART_Text*`（DisplayName、Name、Description、Notes、PlayTime、LastActivity、RecentActivity、InstallSize、Added、UserScore、CriticScore、CommunityScore、ProgressText、MainSearch、Title、FilterInput、FilterString、InpuText）
- 列表/集合：`PART_Items*`（Platforms、Developers、Publishers、Categories、Genres、Features、Tags、Links、Regions、Series、AgeRatings、AdditionalInfo、Messages、Panel、PanelHost）
- 容器/其它：`PART_Sidebar`、`PART_ContentView`、`PART_Notifications`、`PART_FilterPanel`、`PART_ViewDetails/Grid/List`、`PART_ListView`、`PART_ListGames`、`PART_ImageBackground/Cover/GameIcon/Icon/LibraryIcon`、`PART_HtmlDescription`、`PART_ProgressGlobal/Status`、`PART_SliderZoom`、`PART_SearchBox`、`PART_ToggleFilter`、`PART_ComboFilterPresets`、`PART_SelectFields/Items`、`PART_ScrollViewHost`、`PART_PanelMainItems/MainPluginItems/SideBarItems/ItemsHost`

重写任何视图时：保留需要的 `PART_` 名称 → 自由改变所在 Grid/StackPanel/DockPanel 结构与样式 → 对 `PART_` 之外的补充控件用 `{Binding ...}` 自行绑定展示。若某 `PART_` 被移除，对应功能需自己用 Binding + Command 恢复。

## H. 常用标记扩展

| 标记 | 用途 |
| --- | --- |
| `{ThemeFile 'Images/xxx.png'}` | 主题内资源路径；Blend 预览不刷新时写 `RelativePath='...'` |
| `{ThemeFileBinding Game.Platforms[0].Name, PathFormat='Platforms/{0}.jpg'}` | 按游戏属性动态取图 |
| `{Settings SidebarPosition}` / `{Settings FilterPanelVisible}` | 读取 Playnite 用户设置（自动类型/Visibility 转换） |
| `{DynamicResource LOC...}` | 本地化字符串与可热更新令牌 |
| `{PluginStatus Plugin=AddonId, Status=Installed}` | 依插件安装状态控制显隐（Visibility 属性自动转换） |
| `{PluginSettings Plugin=SourceName, Path=...}` | 读取插件公开设置 |
| `{PluginConverter Plugin=..., Converter=...}` | 调用插件转换器；缺失时配合 `FallbackValue` |
| `<ContentControl x:Name="SourceName_ElementName" />` | 嵌入插件公开 UI 控件（需插件支持） |
