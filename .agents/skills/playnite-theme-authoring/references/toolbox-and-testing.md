# Toolbox 命令、测试应用与排障速查

## 1. 路径速查（示例为便携版安装，写其他主题时请按实际安装位置核实）

| 项 | 路径 |
| --- | --- |
| Playnite 安装目录（便携版） | `D:\Playnite` |
| Toolbox | `D:\Playnite\Toolbox.exe` |
| 桌面主题根目录 | `D:\Playnite\Themes\Desktop\<ThemeId>\` |
| 全屏主题根目录 | `D:\Playnite\Themes\Fullscreen\<ThemeId>\` |
| 内置默认主题 | `D:\Playnite\Themes\Desktop\Default`、`D:\Playnite\Themes\Fullscreen\Default` |
| 当前配置（便携版） | `D:\Playnite\config.json`（`"Theme": "<ThemeId>"`）；安装版位于 `%APPDATA%\Playnite\config.json` |
| 运行日志 | `%APPDATA%\Playnite\playnite.log`（安装版）或 `D:\Playnite\playnite.log`（便携版） |
| Toolbox 日志 | `D:\Playnite\Toolbox.log` |
| 本机 ThemeApiVersion | `2.10.0` |

## 2. Toolbox 命令

```cmd
cd /d D:\Playnite

:: 创建桌面/全屏主题脚手架（从内置默认主题完整复制 + 生成 Theme.sln/Theme.csproj）
Toolbox.exe new desktoptheme "<ThemeName>"
Toolbox.exe new fullscreentheme "<ThemeName> FS"

:: 打包为可分发的 .pthm
Toolbox.exe pack "D:\Playnite\Themes\Desktop\<ThemeId>" "D:\dist"

:: 将 Blend 主题文件同步更新到当前 API 版本
Toolbox.exe update "D:\Playnite\Themes\Desktop\<ThemeId>"

:: 校验发布清单（addon 会自动校验其关联的 installer manifest）
Toolbox.exe verify addon "D:\path\AddonManifest\<Id>.yaml"
Toolbox.exe verify installer "D:\path\InstallerManifest\<Id>.yaml"
```

`Toolbox.exe new` 必须在 Playnite 安装目录下执行；若安装目录是 `C:\Program Files` 需要管理员权限，推荐便携版或非系统盘安装。

## 3. 应用与测试主题

1. 退出 Playnite（正在运行时不会可靠重载 XAML）。
2. 把开发中的主题目录放入 `D:\Playnite\Themes\Desktop\<ThemeId>\`，核对 `theme.yaml` 的 `Id`、`Mode`、`ThemeApiVersion`。
3. 启动 Playnite 桌面模式 → `主菜单 → 设置 → 外观 → 常规 → 主题` → 选中主题 → 应用并重启。
4. 全屏模式：`设置 → 外观(Visuals) → 主题`；也可用 `--startfullscreen` 直接启动全屏模式。
5. 想快速回到官方外观：`--forcedefaulttheme`；想排除所有第三方插件/主题干扰：`--safestartup`（安全模式）。

### 常用命令行参数

| 参数 | 用途 |
| --- | --- |
| `--startdesktop` / `--startfullscreen` | 强制以指定模式启动 |
| `--forcedefaulttheme` | 强制使用内置默认主题 |
| `--safestartup` | 安全模式：仅内置插件与默认主题 |
| `--nolibupdate` | 跳过库同步，加快调试启动 |
| `--hidesplashscreen` | 隐藏启动画面 |
| `--userdatadir <dir>` | 重定向用户数据目录，便于隔离测试 |
| `--fullscreenwidth` / `--fullscreenheight` | 指定全屏渲染分辨率 |
| `--forcesoftrender` | 禁用 GPU 加速（排查渲染异常） |
| `--shutdown` | 关闭已运行的 Playnite 实例 |
| `--clearwebcache` | 清理 CEF 缓存 |

Blend 工程 `Theme.csproj.user` 可配置调试启动参数，例如 `--nolibupdate --hidesplashscreen`。

## 4. Blend 设计期预览要点

- 使用 **Visual Studio 2019 / 2017 Community**（`.NET Desktop development`）；VS 2022 的实时预览不工作。
- 通过右键 `Theme.sln` → `Open with` → `Blend for Visual Studio` 打开，且不要移动 Toolbox 生成的目录。
- 预览步骤：打开具体 Style 的 XAML → 切到 `Design` 视图 → 在文本编辑器选中 `<Style TargetType=...` 行 → 设计面板 `Style` → `Edit Template` → `Edit Current`。
- 资源未加载：改动一下样式或切换文件标签强制刷新；`ThemeFile` 预览不刷新时显式写 `RelativePath='...'`。
- 首次进入设计视图可用 `d:DataContext="{x:Static DesignMainViewModel.DesignIntance}"` 查看示例数据。

## 5. 打包与发布

- `Toolbox.exe pack` 输出 `.pthm`，用户双击即可安装；或在 Playnite `主菜单 → 附加组件 → 浏览 → Themes Desktop` 安装。
- 发布到官方插件数据库需提供两份 YAML（可参考社区主题仓库的 `AddonManifest/` 与 `InstallerManifest/` 目录）：
  - `AddonManifest`：AddonId、Type（`ThemeDesktop` / `ThemeFullscreen`）、Name、Author、ShortDescription、InstallerManifestUrl、SourceUrl、Tags、Links、IconUrl、Screenshots、Description
  - `InstallerManifest`：AddonId、Packages 列表（Version、RequiredApiVersion、ReleaseDate、PackageUrl、Changelog）
- 仅分发相对 Default 修改过的文件，便于继承 Playnite 后续新增功能；订阅官方 issue #1259 跟踪主题 API 破坏性变更。

## 6. 排障对照

| 现象 | 排查方向 |
| --- | --- |
| 主题不出现在下拉列表 | `theme.yaml` 缺失；`Id` 含 `.`；`ThemeApiVersion` 主版本不匹配；目录放错 Desktop/Fullscreen |
| 启动崩溃 / 白屏 | XAML 语法错误；引用了不存在的 `StaticResource`/`ThemeFile`；用 `--forcedefaulttheme` 或 `--safestartup` 恢复后看 `playnite.log` |
| 按钮/筛选/列表点不动 | 对应 `PART_` 元素改名、删除或类型不对，后端无法挂钩 |
| 颜色/圆角改了不生效 | 用了 `StaticResource` 而非 `DynamicResource`；被更高优先级资源覆盖；`App.xaml` 未合并该字典 |
| 图片不显示 | 路径未用 `{ThemeFile}` / `{ThemeFileBinding}`；大小写或相对路径错 |
| 插件控件不显示 | 未在主题里放 `SourceName_ElementName` 的 `ContentControl`；插件不支持主题集成 |
| Blend 预览空白 | 目录被移动；VS 2022；未执行 `Edit Template → Edit Current` |
