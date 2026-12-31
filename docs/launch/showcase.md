**Unofficial community project, independently developed and maintained.**

**Matrix code rain for DeepSeek Harness, with room to read.** Characters from your current session fall along the edges of the window. The rain stays clear of your code, messages, and controls. Matrix Skin **0.3.3** adds support for DSH Web **0.4.0-rc.2** and fixes stale characters after a session switch.

[View the project and installation guide on GitHub](https://github.com/emeryxu1-blip/dsh-matrix-skin)

![Animated Matrix code rain in the real DSH UI with fictional demo content](https://raw.githubusercontent.com/emeryxu1-blip/dsh-matrix-skin/v0.3.1/docs/images/matrix-rain.gif)

## What it does

- Brings back the original renderer's falling characters, trails, glow, motion, color, and intensity, powered by a bounded local text feed from your selected session.
- Keeps the rain running while you type, open menus, navigate, or use settings. Content masks protect text and controls while animation continues around them.
- Preserves native fonts, font-size preferences, layouts, reasoning disclosures, code highlighting, diffs, and warning/error colors.
- Supports dark and native light appearances. Reduced motion and forced colors hide the rain. Background pages pause it.
- Contains no plugin telemetry, credential access, session-content upload, or model-request interception.

![A readable DSH conversation with Matrix Skin enabled](https://raw.githubusercontent.com/emeryxu1-blip/dsh-matrix-skin/v0.3.1/docs/images/matrix-chat.png)

![Native appearance settings with Matrix Skin enabled](https://raw.githubusercontent.com/emeryxu1-blip/dsh-matrix-skin/v0.3.1/docs/images/matrix-settings.png)

[Watch the 24.5-second code-rain recording](https://github.com/emeryxu1-blip/dsh-matrix-skin/releases/download/v0.3.1/matrix-skin-demo.mp4) · [0.3.3 release](https://github.com/emeryxu1-blip/dsh-matrix-skin/releases/tag/v0.3.3) · [Capture details](https://github.com/emeryxu1-blip/dsh-matrix-skin/blob/v0.3.1/docs/images/capture-provenance.json)

## Install in Desktop

1. Open DeepSeek Harness.
2. Choose **Plugins → Add plugin** and paste `github:emeryxu1-blip/dsh-matrix-skin#v0.3.3`.
3. Install and enable it, then restart if requested. Launch the app normally afterward.

Desktop and Web use separate plugin installations. You can disable or uninstall the skin through Plugins. Web installation is documented in the repository README.

The macOS window-drag fix was verified in **DSH Desktop 0.2.2-rc.5**. The preview and recording show Matrix Skin **0.3.1** in DSH Web **0.2.2-rc.3**, using fictional messages in an isolated demo profile.

Try switching sessions and opening a long code block. Can you read it comfortably in both light and dark modes? [Report a problem](https://github.com/emeryxu1-blip/dsh-matrix-skin/issues) with your OS, DSH version, and steps to reproduce it. Please use fictional text in any screenshots.

## 中文

**非官方社区项目，由社区成员独立开发和维护。**

**让会话化作 Matrix 代码雨，也留出清楚阅读的空间。** 当前会话中的字符沿窗口两侧落下，避开正文、代码和控件。Matrix Skin **0.3.3** 新增对 DSH Web **0.4.0-rc.2** 的支持，修复了切换会话后可能残留旧字符的问题。

深色和原生浅色外观中都保留代码雨。系统要求减少动态效果或使用强制颜色时，会隐藏装饰动画，页面进入后台时暂停。

打开桌面应用，选择 **Plugins → Add plugin**，粘贴 `github:emeryxu1-blip/dsh-matrix-skin#v0.3.3`，安装并启用，按提示重启。之后正常打开桌面应用即可，无需终端启动。Desktop 与 Web 各自管理插件安装。

插件不含遥测，不访问凭据、不上传会话内容，也不拦截模型请求。窗口拖动修复已在 macOS 版 DSH Desktop **0.2.2-rc.5** 上验证。预览和录像使用 Matrix Skin **0.3.1** 和 DSH Web **0.2.2-rc.3**，在隔离环境中录制，内容均为虚构。

欢迎切换会话，打开一段较长的代码，看看在浅色和深色下是否都容易阅读。[反馈问题](https://github.com/emeryxu1-blip/dsh-matrix-skin/issues)时，请附上系统、DSH 版本和复现步骤，截图请使用虚构内容。

[观看 24.5 秒代码雨实录](https://github.com/emeryxu1-blip/dsh-matrix-skin/releases/download/v0.3.1/matrix-skin-demo.mp4) · [0.3.3 版本](https://github.com/emeryxu1-blip/dsh-matrix-skin/releases/tag/v0.3.3)
