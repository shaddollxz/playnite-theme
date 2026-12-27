一套为 [Playnite](https://playnite.link/) 桌面模式编写的自定义主题，使用 WPF + XAML 实现，不包含 C# 代码或插件。

![预览](theme/dark/preview.webp)

> !important
>
> 完全 vibe coding 产出，我只负责看最终实现效果并提出修改建议

## 安装

### 方式一：使用 `.pthm` 安装包

1. 退出 Playnite（若正在运行）。
2. 双击 `Atelier_DesktopTheme_1_0.pthm`，由 Playnite 弹出安装确认并完成安装。
3. 启动 Playnite → **设置 → 外观 → 常规 → 主题** → 选择 **Atelier** → 应用并重启。

### 方式二：手动复制源码目录

1. 退出 Playnite。
2. 将 `theme/dark` 整个目录复制为：
   - 便携版：`<Playnite 安装目录>\Themes\Desktop\Atelier\`
   - 安装版：`%APPDATA%\Playnite\Themes\Desktop\Atelier\`
3. 启动 Playnite → **设置 → 外观 → 常规 → 主题** → 选择 **Atelier** → 应用并重启。

### 启动异常时恢复

主题 XAML 出错可能导致 Playnite 启动失败：

- 用 `--forcedefaulttheme` 参数启动，临时回到官方默认主题；
- 或编辑用户数据目录下的 `config.json`，把 `"Theme"` 改为其他主题 / 清空后重启；
- 然后查看 `playnite.log`（便携版在安装目录，安装版在 `%APPDATA%\Playnite\`）定位报错行并修正。

## 从源码构建安装包

### 环境要求

- Windows + 已安装的 [Playnite](https://playnite.link/) 桌面版（便携版或安装版均可），安装目录下带有 `Toolbox.exe`。
- 不需要 Visual Studio、.NET SDK 或任何编译工具：`Toolbox.exe pack` 只是把主题目录打包成 `.pthm`。
- Playnite 的 `ThemeApiVersion` 需与 `theme/dark/theme.yaml` 中的 `2.10.0` 匹配；若你的 Playnite 版本不同，请将该字段改为本机版本号（不高于本机）后再验证。

### 打包步骤

在命令提示符（`cmd`）中执行：

```cmd
cd /d "<Playnite 安装目录>"
Toolbox.exe pack "<仓库路径>\theme\dark" "<仓库路径>\dist"
```

PowerShell 写法：

```powershell
& "<Playnite 安装目录>\Toolbox.exe" pack "$PWD\theme\dark" "$PWD\dist"
```

产物为 `dist\Atelier_DesktopTheme_1_0.pthm`（文件名由 `theme.yaml` 的 `Id` 与 `Version` 决定，版本号中的 `.` 会替换为 `_`）。`dist/` 与 `*.pthm` 已被忽略，不会进入版本库。

### 开发与调试

1. 修改 `theme/dark/` 下的 XAML 或资源。
2. 把修改同步到 `<Playnite>\Themes\Desktop\Atelier\`（或安装版 `%APPDATA%\Playnite\Themes\Desktop\Atelier\`）。
3. 完全退出并重新启动 Playnite（Playnite 不会热重载主题 XAML），重启后检查 `playnite.log` 是否 0 错误。
4. 确认无误后重新打包。

> - 不要直接修改内置的 `Themes\Desktop\Default`。
> - `theme/dark/Theme.sln` 与 `Theme.csproj` 是 Toolbox 脚手架生成、供 Blend 设计预览用的工程文件，打包与运行主题都不需要它们。
> - 主题切换本身需要重启 Playnite，这是 Playnite 的机制，与主题无关。

## 已知限制

- 仅支持 Desktop 模式，暂无 Fullscreen 主题；目前只有深色版。
- 主题单次只能生效一套配色，主题内不支持明暗切换或跟随系统。
- 自定义字体无法随 `.pthm` 分发，主题只引用系统字体。
- 统计页、编辑游戏窗口等为 Playnite 内置或插件自绘界面，主题只通过全局基础样式间接影响，无法逐一重排。

## 文档

- [`.agents/skills/playnite-theme-authoring/`](.agents/skills/playnite-theme-authoring/SKILL.md)：通用的 Playnite 主题开发指南（技术栈、工程结构、PART\_ 契约、Toolbox 命令、排障速查）。

## 许可

本项目采用 [MIT License](LICENSE) 许可（© 2026 shaddollxz）。

## 致谢

- [Playnite](https://playnite.link/) 与 Toolbox（Josef Nemec）
- [felixkmh/DH_Themes](https://github.com/felixkmh/DH_Themes)
