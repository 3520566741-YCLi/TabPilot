# 更新记录 / Changelog

本项目的所有重要变更都记录在这里。格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)：

- 修订号（第三位，0.1.**x**）：修复问题、小改动；
- 次版本号（第二位，0.**x**.0）：较大的更新、新功能；
- 主版本号（第一位，**x**.0.0）：大版本，可能有不兼容的变化。

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.3.6] - 2026-12-05

### 修复 / Fixed

- 助手按 ⌘A、⌘C 这类组合键时，“关于 TabPilot”窗口会自己弹出来，盖在 Tableau 上。
  The "About TabPilot" window no longer pops up over Tableau when the assistant presses shortcuts such as ⌘A or ⌘C.

## [0.3.5] - 2026-12-05

### 改进 / Changed

- 去掉所有自动停止：不再有步数上限、“没有进展就暂停”和重复动作拦截。任务会一直做到完成，只有你点停止才停，中途不用点“继续”。
  No more automatic stops: no step limit, no pause on "no progress", no blocking of repeated actions. A task runs until it's done and only stops when you press Stop; no need to press "Continue" along the way.
- 单次回复的长度上限提到服务商允许的最大值；回复被截断时自动接着写。
  The per-reply length limit is raised to the maximum the provider allows, and a cut-off reply is continued automatically.
- 网络中断或服务繁忙时一直自动重试，直到恢复。
  Network drops and busy servers are retried until they recover.

### 修复 / Fixed

- 不再出现“回复超出长度上限，已停止”。
  "The reply hit its length limit. Stopped." no longer appears.

## [0.3.4] - 2026-12-04

### 新增 / Added

- 草稿还有没保存的改动、闲置 15 分钟时，左侧提醒你保存（Tableau 网页版的草稿闲置太久会被服务器断开）。
  When a draft with unsaved changes sits idle for 15 minutes, you get a reminder to save (Tableau drops idle web drafts after a while).

### 修复 / Fixed

- 工作表显示“工作表不可用 / 此数据连接当前不支持编辑”时，会说明草稿已经断开、不用点右上角的 ×，并提供“按记录重新做一遍”。
  When sheets show "Sheet unavailable" or "this data connection does not currently support editing", the app explains that the draft was disconnected, tells you not to bother with the × at the top right, and offers to rebuild from the record.

## [0.3.3] - 2026-11-30

### 新增 / Added

- 做到一半可以接着做：步数分段计算，用完或连续没进展会暂停并记下进度，点“继续”从记录的地方接着做。
  Pick up where it left off: work is budgeted in segments; when the budget runs out or progress stalls, it pauses and records progress, and "Continue" resumes from there.
- 仪表板：会读出每个图块的位置和大小，检查超出画布、互相遮挡、显示不全，并可按图块名字调整位置和大小。
  Dashboards: reads each tile's position and size, checks for tiles that run off the canvas, overlap or get cut off, and can place a tile by name.
- 每次运行结束显示用时、操作步数和模型调用次数。
  Each run ends with a summary of time, actions and model calls.

### 改进 / Changed

- 更少重复：每次点击、拖动、输入都会核对页面有没有真的变化，同一个无效动作不会反复做。
  Fewer repeats: every click, drag and keystroke is checked against what actually changed, and an action that has no effect is not repeated over and over.
- 省用量：不再每步截图，压缩较早的截图和长结果。
  Lower usage: no screenshot at every step, and older screenshots and long results are compacted.
- 模型请求断网会自动重试两次；适配 Tableau 网页新的页面结构；登录过期或数据断开时会停下来说明。
  Network drops are retried twice; works with Tableau's updated page structure; stops and explains when the sign-in expires or the data connection breaks.

### 修复 / Fixed

- 新建工作表没成功时明确报错，不会把字段放进旧工作表；会丢草稿的刷新、关闭类按键一律不按。
  A failed "new worksheet" is reported instead of placing fields on the old sheet; reload and close shortcuts that could lose a draft are never pressed.
- 安全：检查导出图片时，只能打开 TabPilot 的导出文件夹和项目文件夹里的图片。
  Security: image checks can only open files in TabPilot's export and project folders.

## [0.2.1] - 2026-11-06

### 新增 / Added

- 中英文全局切换：第一次打开先选“简体中文”或 “English”，设置里随时切换，立即全局生效。
  Language switch: choose 简体中文 or English the first time you open the app, and switch any time in Settings; it takes effect everywhere right away.

### 改进 / Changed

- 英文模式下全部英文：界面、助手回复、教学提示、发布确认、权限说明、报错、菜单和服务商名称；右侧 Tableau 网页的语言也跟着切换。
  English mode is English throughout: interface, assistant replies, teaching hints, publish confirmation, permission texts, errors, menus and provider names; the Tableau page on the right follows the chosen language too.
- 语音识别按所选语言识别；macOS 麦克风和语音识别权限说明提供中英文。
  Voice input recognizes the chosen language; the macOS microphone and speech-recognition prompts come in English and Chinese.

### 修复 / Fixed

- 换过语言后重新打开，界面有时退回中文。
  After switching language, reopening the app sometimes fell back to Chinese.

## [0.2.0] - 2026-11-05

### 新增 / Added

- 保存：一键发布到你自己的 Tableau Public 并设为不在个人主页显示，之后再保存覆盖同一个作品；重新打开项目直接进入已保存的作品继续编辑；可选下载 .twbx 到项目文件夹。
  Save: publish to your own Tableau Public in one click, hidden from your profile; later saves overwrite the same workbook, reopening a project goes straight back to editing it, and you can optionally download a .twbx into the project folder.
- 项目文件夹：在首次引导或设置里选择存放位置，每个项目保存数据副本、建图步骤和导出文件。
  Project folders: choose a location during setup or in Settings; each project keeps data copies, chart steps and exports.
- “教我做”改为一步一步带你自己动手：高亮位置、讲清原因、做完自动检查；可以“慢一点”“这步帮我做”“剩下的直接做”。
  Teach-me mode now has you do each step yourself: it highlights where to click, explains why and checks your work; ask it to slow down, do a step for you, or finish the rest.
- 问“能做什么图”时先看右侧：没有数据先建议上传，有数据给出可多选的图表卡片，选好再做。
  Asking "what charts can I make?" now checks the page first: it suggests uploading data if there is none, otherwise offers chart cards to pick from.
- 项目主页：最近 7 天的项目、收藏、归档（不会自动删除）、复制、右键改名。
  Project home: projects from the last 7 days, favorites, archive (never auto-deleted), duplicate and rename.
- 运行中可以插话引导或排队；回到主页时任务在后台继续；退出或关闭项目前提醒未保存的改动；旧草稿失效时可以按记录重做。
  Steer or queue messages while a task runs; tasks keep running in the background from the home page; reminders about unsaved changes before quitting or closing; expired drafts can be rebuilt from recorded steps.
- 首次使用的权限引导：数据去向说明、文档位置、文件夹访问、钥匙串、语音输入。
  First-run permissions guide: how data is used, project folder, folder access, Keychain and voice input.

### 变更 / Changed

- 执行过程每一步显示一句易懂的说明；截图时右侧画面不再闪烁。
  Each step is described in plain language; taking screenshots no longer makes the Tableau pane flicker.
- 应用内部名称、数据目录和钥匙串条目统一为 TabPilot。0.1.0 的“Tableau AI”数据不会迁移，需要重新填写密钥、重新登录 Tableau。
  The internal name, data folder and Keychain entry are now TabPilot. Data from 0.1.0 ("Tableau AI") is not migrated: enter your key and sign in to Tableau again.
- 安装包文件名按芯片区分（mac-apple-silicon / mac-intel / windows-x64 / windows-arm64）。
  Installer names now say which chip they are for.

### 修复 / Fixed

- 项目编号严格校验，避免误删全部项目资料；按记录重建只重放建图步骤。
  Strict project ID checks prevent deleting all project data by mistake; rebuilding only replays chart-building steps.
- 设置接口不能再绕过保存前的同意步骤。
  The settings interface can no longer skip the consent step before saving.
- 主页打开项目卡住、确认框被右侧网页挡住、只有一个项目时无法关闭、发布按钮被提示条挡住等问题。
  Fixed projects hanging when opened from home, dialogs hidden behind the web page, being unable to close the only project, and the publish button being covered by a banner.

## [0.1.0] - 2026-11-04

首个公开版本。First public release.

### 新增 / Added

- 左侧对话、右侧 Tableau Public 网页版的双栏界面，用真实鼠标和键盘建图。
  Two-pane window: chat on the left, Tableau Public web app on the right, charts built with real mouse and keyboard input.
- “教我做”模式：边做边讲每一步的手动操作方法。
  Teach-me mode that explains how to do each step by hand.
- 新建 Web 制作工作簿、上传本地 Excel / CSV、键入表达式和拖拽字段、切换标记类型、工作表管理。
  Create Web Authoring workbooks, upload local Excel / CSV, type expressions and drag fields, change mark types, manage sheets.
- 导出 PNG / PDF / Excel / PowerPoint，保存到“下载/TabPilot”。
  Export to PNG / PDF / Excel / PowerPoint into Downloads/TabPilot.
- 读取 .twb / .twbx 并逐张复刻图表。
  Read .twb / .twbx files and recreate their charts one by one.
- 多项目标签、协作光标、主动改进建议、确认卡与撤销。
  Project tabs, on-screen collaboration cursor, improvement suggestions, confirmation cards and undo.
- 支持 10 家模型服务商，首次使用时检测密钥并推荐模型。
  Ten model providers, with key testing and model recommendation on first run.
- 本机语音输入（macOS 语音识别 / Windows 语音识别）。
  On-device voice input (macOS and Windows speech recognition).
- 中文 / 英文界面，浅色 / 深色主题。
  Chinese / English UI, light / dark theme.
- 登录与注册的实时引导；启动时提示清理旧版本（移到废纸篓，不动设置和登录）。
  Live sign-in / sign-up guidance; offers to move old copies of the app to the Trash on launch without touching settings or sign-in.
- Mac（Apple 芯片、英特尔）和 Windows（x64、Arm64）安装包。
  Installers for Mac (Apple silicon, Intel) and Windows (x64, Arm64).

[Unreleased]: https://github.com/3520566741-YCLi/TabPilot/compare/v0.3.6...HEAD
[0.3.6]: https://github.com/3520566741-YCLi/TabPilot/compare/v0.3.5...v0.3.6
[0.3.5]: https://github.com/3520566741-YCLi/TabPilot/compare/v0.3.4...v0.3.5
[0.3.4]: https://github.com/3520566741-YCLi/TabPilot/compare/v0.3.3...v0.3.4
[0.3.3]: https://github.com/3520566741-YCLi/TabPilot/compare/v0.2.1...v0.3.3
[0.2.1]: https://github.com/3520566741-YCLi/TabPilot/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/3520566741-YCLi/TabPilot/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/3520566741-YCLi/TabPilot/releases/tag/v0.1.0
