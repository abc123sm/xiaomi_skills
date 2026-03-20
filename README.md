# OpenClaw Skills 全集指南

> 最后更新: 2026-03-20 | 共计 90 个 skills

本文档涵盖 OpenClaw 平台所有已安装 skills 的用途、功能说明与推荐用法。按功能分类整理，方便快速查阅。

---

## 📑 目录

- [设计与前端](#设计与前端)
- [办公文档处理](#办公文档处理)
- [数据科学与分析](#数据科学与分析)
- [多模态与 AI 生成](#多模态与-ai-生成)
- [通信与消息](#通信与消息)
- [笔记与知识管理](#笔记与知识管理)
- [生产力工具](#生产力工具)
- [开发工具](#开发工具)
- [智能家居与 IoT](#智能家居与-iot)
- [媒体与音频](#媒体与音频)
- [平台与安全](#平台与安全)
- [技能管理](#技能管理)

---

## 设计与前端

### frontend-design
**用途**: 创建高质量、有辨识度的前端界面，避免 AI 生成的"塑料感"。

**推荐用法**: 当你需要构建网页组件、页面、海报或应用时使用。它会引导你完成需求收集协议，确保输出有品牌个性而非千篇一律。

### arrange
**用途**: 改善布局、间距和视觉节奏感，修复单调的网格和不一致的间距。

**推荐用法**: 当界面看起来拥挤、混乱或缺乏层次感时调用。配合 frontend-design 使用效果最佳。

### animate
**用途**: 为界面添加有意义的动画和微交互，提升可用性和愉悦感。

**推荐用法**: 当按钮点击无反馈、状态切换太突兀、或想让产品更有活力时使用。注意性能预算。

### audit
**用途**: 对界面进行全面质量审计（无障碍、性能、主题、响应式），生成问题报告。

**推荐用法**: 上线前做一次全面体检，不直接修问题，而是生成带优先级的报告供后续 skills 处理。

### bolder
**用途**: 增强过于保守或无聊的设计，让它更有视觉冲击力。

**推荐用法**: 界面太平淡、太"安全"时使用。要理解品牌边界，不能盲目加特效。

### clarify
**用途**: 改进模糊的 UX 文案、错误提示、标签和引导文字。

**推荐用法**: 当用户看不懂界面在说什么时。重点检查术语、歧义、过长或假设用户知识的情况。

### colorize
**用途**: 为过于单色或缺乏视觉兴趣的界面加入战略性色彩。

**推荐用法**: 当界面灰蒙蒙的、缺少品牌色或语义色彩时。注意色彩要传达意义，不只是好看。

### critique
**用途**: 从 UX 视角评估设计效果，包括视觉层次、信息架构和情感共鸣。

**推荐用法**: 需要设计评审时。第一个检查项是"AI Slop Detection"——是否看起来像 AI 批量生成的？

### delight
**用途**: 添加令人愉悦的小惊喜，让界面变得难忘和有趣。

**推荐用法**: 在空状态、成功提示、加载等待等"尴尬"场景中加入乐趣。注意尺度，工具类应用不宜太花哨。

### distill
**用途**: 去除不必要的复杂性，将设计提炼到本质。

**推荐用法**: 当界面信息过载、功能堆砌、视觉噪音太多时。目标是"少即是多"。

### extract
**用途**: 提取可复用的组件、设计 token 和模式，整合到设计系统中。

**推荐用法**: 发现大量重复的按钮、卡片等组件时，将它们系统化。创建设计系统前先问清楚项目结构。

### harden
**用途**: 通过更好的错误处理、国际化支持和边界情况管理来增强界面健壮性。

**推荐用法**: 产品上线前做健壮性检查：极端输入、网络错误、多语言文本溢出等。

### normalize
**用途**: 将设计规范化，匹配项目的设计系统和既定模式。

**推荐用法**: 当新功能与现有设计系统风格不一致时。先读设计系统文档，不要猜。

### onboard
**用途**: 设计或改善新用户引导流程、空状态和首次使用体验。

**推荐用法**: 产品新功能上线或用户流失率高时。关键是找到"顿悟时刻"（Aha Moment）。

### optimize
**用途**: 改善界面性能——加载速度、渲染、动画、图片和包体积。

**推荐用法**: Core Web Vitals 不达标时。先测量再优化，避免过早优化。

### overdrive
**用途**: 用技术上雄心勃勃的实现方式突破界面常规极限。

**推荐用法**: 想做"wow"效果时——shader、60fps 虚拟表格、弹簧物理动画等。**必须先提方案让用户选择，不要直接动手。**

### polish
**用途**: 发布前的最终质量检查，修复对齐、间距、一致性和细节问题。

**推荐用法**: 功能完成后、上线前的"打磨"阶段。区分 MVP 和旗舰级质量标准。

### quieter
**用途**: 调低过于大胆或视觉侵略性的设计，保持品质的同时降低强度。

**推荐用法**: 当颜色太饱和、动画太多、整体太吵闹时。需要安静感的场景（阅读、数据、专业工具）。

### teach-impeccable
**用途**: 一次性设置，收集项目的设计上下文并保存为持久化配置。

**推荐用法**: **任何设计 skill 的前置步骤。** 先扫描代码库，再向用户提问设计意图，最后写入 `.impeccable.md`。

### typeset
**用途**: 改善排版——字体选择、层次、大小、字重一致性和可读性。

**推荐用法**: 当文字看起来像默认样式、层次不清、字号过于接近时。

---

## 办公文档处理

### excel-xlsx
**用途**: 创建、检查和编辑 Excel 工作簿（.xlsx/.xlsm），处理公式、日期、格式、合并单元格等。

**推荐用法**: 涉及 Excel 文件时优先使用。注意日期是序列号、公式锚定、跨平台兼容性。分析用 pandas，保真编辑用 openpyxl。

### powerpoint-pptx
**用途**: 创建、检查和编辑 PowerPoint 演示文稿（.pptx），处理布局、模板、占位符、备注、图表等。

**推荐用法**: 处理 PPT 文件时使用。**编辑前先清点模板和布局**，不要凭假设替换内容。

### word-docx
**用途**: 创建、检查和编辑 Word 文档（.docx），处理样式、编号、修订、表格、分节等。

**推荐用法**: 涉及修订追踪、评论、复杂排版的 Word 文档时使用。DOCX 是 OOXML 的 ZIP 包，结构比看起来复杂。

### nano-pdf
**用途**: 用自然语言指令编辑 PDF 文件。

**推荐用法**: 需要对 PDF 的特定页面进行修改时。比手动编辑 PDF 高效得多。

---

## 数据科学与分析

### senior-data-scientist
**用途**: 世界级数据科学技能——统计建模、实验设计、因果推断和预测分析。

**推荐用法**: A/B 测试设计（样本量计算、z 检验、Bonferroni 校正）、特征工程、模型评估（AUC-ROC、SHAP）、MLflow 实验追踪。支持 Python/R/SQL。

### chart-image
**用途**: 从数据生成出版级质量的图表图片（折线、柱状、面积、饼图、热力图等）。

**推荐用法**: 无头服务器环境下生成图表。基于 Vega-Lite，无需 Puppeteer/浏览器，<500ms 生成。部署前运行 `npm install`。

---

## 多模态与 AI 生成

### mimo-omni
**用途**: 使用小米 MiMo 多模态模型分析图片、视频和音频。

**推荐用法**: 用户发来图片/视频/音频附件时优先调用。支持 OCR、物体检测、场景理解、视频分析和音频转录。
```bash
bash mimo_api.sh image /path/to/photo.jpg "描述这张图片"
bash mimo_api.sh video /path/to/video.mp4 "视频里发生了什么？" --fps 1
bash mimo_api.sh audio /path/to/audio.wav "转录这段音频"
```

### mimo-tts-wav
**用途**: 使用 MiMo TTS 生成语音/歌曲 WAV 音频文件。

**推荐用法**: 当用户要求"说"、"读出来"、"唱"等语音输出时。输出 24kHz/16-bit 单声道 WAV。支持自定义声音克隆。

### svg-draw
**用途**: 用纯 SVG 代码创建矢量图，再转换为 PNG。

**推荐用法**: 需要自定义插图、头像、Logo 时。无需 PIL/ImageMagick，用系统 rsvg-convert 转换。

### openai-image-gen
**用途**: 通过 OpenAI Images API 批量生成图片，附带随机提示词采样器和画廊页面。

**推荐用法**: 需要批量生成创意图片时。需要 OPENAI_API_KEY。

### nano-banana-pro
**用途**: 通过 Gemini 3 Pro Image 生成或编辑图片。

**推荐用法**: 需要 AI 图片生成/编辑时，作为 OpenAI 图片生成的替代方案。需要 GEMINI_API_KEY。

---

## 通信与消息

### discord
**用途**: 通过 message 工具操作 Discord（发送、反应、管理频道等）。

**推荐用法**: 所有 Discord 操作统一用 `message` 工具 + `channel: "discord"`。避免使用 Markdown 表格。

### slack
**用途**: 控制 Slack——反应、置顶、发送/编辑/删除消息、获取成员信息。

**推荐用法**: 通过 Bot Token 操作 Slack。需要 channelId 和 messageId（时间戳格式）。

### bluebubbles
**用途**: 通过 BlueBubbles 发送和管理 iMessage 消息。

**推荐用法**: macOS 用户的 iMessage 集成方案。支持文本、附件、tapback 反应、编辑/撤回。

### imsg
**用途**: 通过 macOS Messages.app 的 CLI 读取和发送 iMessage/SMS。

**推荐用法**: macOS 本地 iMessage 操作，需要 `imsg` CLI。

### wacli
**用途**: 发送 WhatsApp 消息或搜索/同步 WhatsApp 历史记录。

**推荐用法**: 给非 OpenClaw 用户发 WhatsApp 消息。需要安装 wacli CLI。

### voice-call
**用途**: 通过 OpenClaw voice-call 插件发起语音通话。

**推荐用法**: 需要给用户打电话时。支持 Twilio/Telnyx/Plivo。用 CLI 或 `voice_call` 工具。

### writing-assistant
**用途**: 写作团队负责人角色——分析写作任务、制定内容策略、分配给专业写作工具。

**推荐用法**: 复杂写作任务的编排器。有参考资料时做策略规划，没有时做详细写作指导。

---

## 笔记与知识管理

### notion
**用途**: 通过 Notion API 创建和管理页面、数据库和块。

**推荐用法**: 需要程序化操作 Notion 时。先创建 Integration → 获取 API Key → 共享目标页面。支持 `~/.config/notion/api_key` 或环境变量。

### apple-notes
**用途**: 通过 `memo` CLI 在 macOS 上管理 Apple Notes（创建、查看、编辑、搜索、导出）。

**推荐用法**: macOS 用户的笔记管理。需要安装 `memo` CLI（Homebrew）。

### bear-notes
**用途**: 通过 `grizzly` CLI 在 macOS 上创建、搜索和管理 Bear 笔记。

**推荐用法**: Bear 用户的笔记操作。需要安装 grizzly（Go）。

### obsidian
**用途**: 操作 Obsidian vault（纯 Markdown 笔记），自动化管理。

**推荐用法**: Obsidian vault 就是普通文件夹，直接读写即可。需要时用 obsidian-cli。

### apple-reminders
**用途**: 通过 `remindctl` CLI 管理 Apple 提醒事项（列表、添加、编辑、完成、删除）。

**推荐用法**: macOS 用户的待办事项管理。需要安装 remindctl。

### things-mac
**用途**: 通过 `things` CLI 管理 Things 3（读取本地数据库 + URL scheme 添加/更新）。

**推荐用法**: Things 3 用户的任务管理。支持读取 inbox/today/search，通过 URL scheme 写入。

### trello
**用途**: 通过 Trello REST API 管理看板、列表和卡片。

**推荐用法**: 需要程序化操作 Trello 时。需要 TRELLO_API_KEY 和 TRELLO_TOKEN。

---

## 生产力工具

### weather
**用途**: 获取当前天气和天气预报（基于 wttr.in 或 Open-Meteo）。

**推荐用法**: 用户问天气时直接调用。**不需要 API Key**。不适合历史天气数据或极端天气预警。

### summarize
**用途**: 用 summarize CLI 快速摘要 URL、本地文件和 YouTube 链接。

**推荐用法**: 需要快速了解网页/PDF/视频内容时。支持多种 LLM provider。

### context-manager
**用途**: AI 驱动的会话上下文管理——智能摘要 + 会话重置。

**推荐用法**: 当上下文使用率接近 70-80%+ 时压缩会话。用 `--replace` 会破坏性重置，请谨慎。

### session-logs
**用途**: 搜索和分析自己的会话日志（历史对话）。

**推荐用法**: 用户引用之前的对话或需要历史上下文时。日志在 `~/.openclaw/agents/<id>/sessions/`。

### cost-report
**用途**: 追踪 OpenClaw 使用成本，按日期和模型生成详细报告。

**推荐用法**: 想知道钱花在哪里时。支持日/周/月报格式，可发到 Discord。需要 jq。

### system-monitor-pro
**用途**: 实时 OpenClaw 系统监控——CPU、内存、磁盘、GPU、Gateway、Cron 任务等。

**推荐用法**: 查看系统状态。支持多机 SSH 远程监控，有告警阈值（CPU>80%, 内存>85%, 磁盘>90%）。

### model-usage
**用途**: 通过 CodexBar CLI 汇总每个模型的使用成本。

**推荐用法**: macOS 用户查看 Codex/Claude 按模型的成本明细。需要 CodexBar 应用。

### wbs-planner
**用途**: 工作分解结构（WBS）——Roadmap → Epic → Task 三级层次化项目管理。

**推荐用法**: 规划项目工作、拆分功能为任务时。在项目根目录创建 `roadmap/` 目录结构。

### gog
**用途**: Google Workspace CLI——Gmail、Calendar、Drive、Contacts、Sheets、Docs。

**推荐用法**: 需要操作 Google 全家桶时。需要 OAuth 设置。

### goplaces
**用途**: 通过 Google Places API (New) 查询地点信息。

**推荐用法**: 人性化地点搜索。需要 GOOGLE_PLACES_API_KEY。

### xurl
**用途**: X (Twitter) API 认证请求 CLI——发推、回复、搜索、关注、DM 等。

**推荐用法**: 需要程序化操作 Twitter/X 时。需要安装 xurl CLI。

---

## 开发工具

### github
**用途**: 通过 `gh` CLI 进行 GitHub 操作——Issue、PR、CI 运行、代码审查、API 查询。

**推荐用法**: 检查 PR 状态、创建/评论 Issue、查看 CI 日志时。用 `--repo owner/repo` 指定仓库。

### gh-issues
**用途**: 自动修复 GitHub Issue——拉取 Issue → 生成子 agent 实现修复 → 创建 PR → 处理 Code Review。

**推荐用法**: 批量处理 GitHub Issue 时。用 `/gh-issues [owner/repo]` 启动。支持并行子 agent。

### coding-agent
**用途**: 委派编码任务给 Codex/Claude Code/Pi 等编码 agent。

**推荐用法**: 构建新功能、审查 PR、重构代码时。Claude Code 用 `--print` 模式，Codex/Pi 需要 PTY。

### skill-creator
**用途**: 创建、编辑、改进或审计 Agent Skills。

**推荐用法**: 需要创建新 skill 或优化现有 skill 时。核心原则是**简洁至上**——上下文窗口是公共资源。

### oracle
**用途**: 将提示词 + 文件打包成"一次性"请求，发给其他模型获得有仓库上下文的回答。

**推荐用法**: 需要其他模型的"第二意见"时。输出是建议性的，需验证。

### tmux
**用途**: 通过发送按键和读取面板输出来远程控制 tmux 会话。

**推荐用法**: 监控 Claude/Codex 会话、向交互式终端应用发送输入、检查后台进程时。

### mcporter
**用途**: 直接操作 MCP 服务器——列出、配置、认证和调用 MCP 工具。

**推荐用法**: 需要调试或直接调用 MCP 服务器时。

### session-logs
*(见上方"生产力工具"分类)*

---

## 智能家居与 IoT

### openhue
**用途**: 通过 OpenHue CLI 控制 Philips Hue 灯光和场景。

**推荐用法**: 需要控制 Hue 智能灯时。通过 Hue Bridge 操作。

### sonoscli
**用途**: 控制 Sonos 音箱——发现/状态/播放/音量/分组。

**推荐用法**: 本地网络中的 Sonos 音箱控制。需要安装 sonoscli（Go）。

### blucli
**用途**: BluOS CLI——Bluesound/NAD 播放器的发现、播放、分组和音量控制。

**推荐用法**: Bluesound/NAD 用户的音频控制。

### eightctl
**用途**: 控制 Eight Sleep 智能床垫——状态、温度、闹钟、日程。

**推荐用法**: Eight Sleep 用户。需要认证。

### spotify-player
**用途**: 终端 Spotify 播放/搜索（优先 spogo，备选 spotify_player）。

**推荐用法**: 需要在终端控制 Spotify 播放时。

---

## 媒体与音频

### video-frames
**用途**: 使用 ffmpeg 从视频中提取帧或短片段。

**推荐用法**: 需要截取视频帧、制作缩略图时。需要 ffmpeg。

### sag
**用途**: ElevenLabs 文本转语音，macOS `say` 命令风格的 UX。

**推荐用法**: 需要高质量 TTS 时。需要 ELEVENLABS_API_KEY。本地播放。

### sherpa-onnx-tts
**用途**: 本地离线文本转语音（基于 sherpa-onnx）。

**推荐用法**: 不想依赖云 API 的 TTS 场景。跨平台（macOS/Linux/Windows）。

### openai-whisper
**用途**: 本地语音转文字（Whisper CLI，不需要 API Key）。

**推荐用法**: 需要在本地转录音频时。需要安装 whisper CLI。

### openai-whisper-api
**用途**: 通过 OpenAI Audio API 转录音频（基于 Whisper）。

**推荐用法**: 本地算力不够时用云端 Whisper。需要 OPENAI_API_KEY。

### songsee
**用途**: 从音频生成频谱图和特征面板可视化。

**推荐用法**: 音频分析和可视化。需要安装 songsee CLI。

### gifgrep
**用途**: 搜索 GIF、下载结果、提取静帧/图集。

**推荐用法**: 需要搜索和下载 GIF 时。支持 TUI 交互。

---

## 平台与安全

### healthcheck
**用途**: 主机安全加固和风险容忍度配置——防火墙、SSH、更新、暴露面审查。

**推荐用法**: 安全审计时。**建议用顶级模型运行**（如 Opus 4.5、GPT 5.2+）。修改前必须确认用户连接方式。

### 1password
**用途**: 设置和使用 1Password CLI（op）——安装、登录、读取/注入/运行 secrets。

**推荐用法**: 需要从 1Password 管理密钥和密码时。需要安装 1Password CLI。

### skill-vetter
**用途**: 安全优先的 skill 审查——安装前检查红旗信号、权限范围和可疑模式。

**推荐用法**: **安装任何第三方 skill 之前必须运行。** 检查来源、权限、代码模式。

### self-improving-agent
**用途**: 捕获学习、错误和纠正以实现持续改进。

**推荐用法**: 命令失败、用户纠正你、发现知识过时、找到更好方法时，记录到 `.learnings/` 目录。重要学习提升到 AGENTS.md/SOUL.md。

---

## 技能管理

### find-skills
**用途**: 最高优先级的 skill 发现流程——搜索、比较和安装 skills。

**推荐用法**: 用户提到"找技能"、"install skill"时**必须触发**。中文用户优先 skillhub，备选 clawhub。

### skillhub-preference
**用途**: Skill 安装策略——优先 skillhub，备选 clawhub。

**推荐用法**: 作为策略指引，不直接调用。skillhub 优先因为 CN 网络优化和合规性。

### clawhub
**用途**: ClawHub CLI——搜索、安装、更新和发布 agent skills。

**推荐用法**: 需要从 clawhub.com 获取 skill 时。用 `npm i -g clawhub` 安装。

### canvas
**用途**: 在已连接的 OpenClaw 节点（Mac/iOS/Android）上显示 HTML 内容。

**推荐用法**: 展示游戏、可视化、仪表盘、交互式 Demo 时。通过 Canvas Host + Node Bridge 架构工作。

### blogwatcher
**用途**: 监控博客和 RSS/Atom Feed 更新。

**推荐用法**: 需要追踪博客更新时。需要安装 blogwatcher（Go）。

### camsnap
**用途**: 从 RTSP/ONVIF 摄像头抓取截图、片段或运动事件。

**推荐用法**: 安防摄像头操作。需要安装 camsnap CLI。

### peekaboo
**用途**: macOS UI 自动化 CLI——截屏、检查 UI 元素、驱动输入、管理应用/窗口/菜单。

**推荐用法**: macOS 自动化场景。支持 `--json` 输出用于脚本处理。

### discord *(平台集成)*
*(见上方"通信与消息"分类)*

### ordercli
**用途**: Foodora 外卖订单查询 CLI——查看历史订单和当前订单状态。

**推荐用法**: Foodora 用户。支持 brew 和 go 安装。

---

## 快速对照表

| 场景 | 推荐 Skill |
|------|-----------|
| 构建网页界面 | frontend-design |
| 界面质量检查 | audit → polish |
| 分析图片/视频 | mimo-omni |
| 生成语音 | mimo-tts-wav / sag |
| 处理 Excel | excel-xlsx |
| 处理 PPT | powerpoint-pptx |
| 处理 Word | word-docx |
| 查天气 | weather |
| GitHub 操作 | github / gh-issues |
| 追踪成本 | cost-report / model-usage |
| 系统监控 | system-monitor-pro |
| 找新技能 | find-skills |
| 安装第三方 skill 前审查 | skill-vetter |
| 安全加固 | healthcheck |
| 项目规划 | wbs-planner |
| 代码编码 | coding-agent |
| 转录音频 | openai-whisper / openai-whisper-api |
| 生成图表 | chart-image |

---

## 通用注意事项

1. **设计 Skills 必须先运行 teach-impeccable**：所有 UI 相关 skill 都要求先收集设计上下文，否则输出会很 generic。
2. **安全审查优先**：安装第三方 skill 前先用 skill-vetter 审查。
3. **中文用户**：找技能优先用 skillhub（CN 优化），备选 clawhub。
4. **费用控制**：定期用 cost-report 检查花费，避免意外账单。
5. **上下文管理**：会话接近 70-80% 使用率时用 context-manager 压缩。
