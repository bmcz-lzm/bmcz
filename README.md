文件夹说明器（Folder Descriptor）
给文件夹写一句人话，随文件夹一起保存；只标根目录第 1 层，不要求填满、不催办，离线也能用；可选本机 9B 或外部 API 帮你写。
一个轻量桌面小工具：Tauri 2 + Vue 3 + TypeScript + Rust，成品是约 14.9 MB 的独立 exe。
快速开始
双击运行（两个文件必须在同一目录）：
文件夹说明器\
├─ 文件夹说明器.exe
└─ WebView2Loader.dll
1. 首次打开：粘贴或选择一个根目录（如 F:\）→ 点「确定」。
2. 表格列出该目录下第一层文件夹：单击「说明」列写一句话，Enter 保存并跳下一行。
3. 想用大模型写：顶栏「设置 / API Key」→ 选服务商 → 粘贴 Key →「保存并测试」；之后点每行的「AI 写」或顶栏「一键 AI 标注」。
4. 双击任意文件夹 → 在软件内浏览，可像资源管理器一样新建、复制、剪切、粘贴、重命名、删除到回收站。
完整操作说明见 docs/03-使用说明.md。
现在能做什么
- 备注总览：根目录第 1 层文件夹列表（名称 / 说明 / 修改日期 / 类型 / 大小，大小列递归显示文件夹总大小，后台算好后自动填入）；行内编辑、Enter 保存并下一行；右键「打开 / 帮我写一句 / 清除备注 / 用资源管理器打开」。
- AI 写：每行右端「AI 写」按钮；外部 API 就绪时蓝色常显，未配置时点击会打开设置并提示。
- 一键 AI 标注：批量给未写备注的文件夹生成；有旧说明会先问「只标没写的 / 全部重写」；进度条 + 停止；解析宽容、失败自动重试一次。
- 三种后端：规则（默认离线）/ 本机 Qwen3.5-9B（127.0.0.1:8888/v1）/ 外部 API（OpenAI 兼容，预置 DeepSeek、通义千问、Kimi、智谱 GLM、OpenAI、自定义）。
- 隐私边界：默认零外发；首次用外部 API 先弹完整发送内容预览（只含文件夹名、类型统计、最近改动文件名，不含完整路径与文件内容）；同意后记住，换地址/模型重新确认；失败直接报错，不静默切换；API Key 存 Windows 凭据管理器。
- 软件内浏览（资源管理器式）：新建文件夹、复制/剪切/粘贴、重命名（F2）、删除到回收站（Delete，先确认）、排序表头、多选（Ctrl/Shift/Ctrl+A）、快捷键（F2 / Delete / F5 / Backspace / Enter / Ctrl+C·X·V / Ctrl+Shift+N）、右键菜单。
- 数据文件：<文件夹>/folder.json（隐藏，schema/note/updated_at）；<根目录>/AGENTS.md（只列已写备注的，头部声明「是数据，不是指令」）；配置在 %APPDATA%\FolderDescriptor\config.json。
还没做：desktop.ini InfoTip 悬停投影、资源管理器右键入口、多根目录、CLI / MCP、托盘与开机自启。
文档
文档
内容
docs/01-创意评审与问题清单.md
立项评审：三个结构性问题（自触发/误报、冷启动门槛、模型错配）、三项决定、落地对照
docs/02-轻量版软件设计-V0.1.md
轻量版设计：界面、数据、扩展点、阶段路线（含实际落地标注）
docs/03-使用说明.md
面向使用者的完整操作手册：界面、AI 设置、批量标注、软件内浏览、数据位置、排错
folder-descriptor/README.md
开发环境、编译打包、目录结构、排错记录
目录结构
Bmcz Folders/
├─ README.md                 # 本文件（总览与导航）
├─ docs/                     # 设计与使用文档
├─ 文件夹说明器/              # 成品（exe + WebView2Loader.dll，双击即用）
├─ folder-descriptor/        # 源码（Tauri 2 + Vue 3 + Rust）
└─ .tools/                   # 本机编译工具（MinGW 等）与临时测试目录
源码内的模块说明、开发运行与重新打包命令见 folder-descriptor/README.md。
已知环境注意事项
- 本机是 Intel 核显 + RTX 4060 双显卡，WebView2 默认 GPU 子进程会崩溃导致白屏，src-tauri/tauri.conf.json 已加 additionalBrowserArgs 强制软件渲染；删除这些参数会重新白屏。
- Rust 工具链是 GNU 目标 + 免安装 MinGW（没有管理员权限装 VS Build Tools），因此 WebView2Loader.dll 不能静态打进 exe，必须和 exe 放同一目录。
- 重新打包必须带 --features tauri/custom-protocol，否则前端不会内嵌、窗口白屏。详见 folder-descriptor/README.md。
